---
title: "Djupfisk #1: Can a foundation model help me count fish?"
description: Using Segment Anything to grow a fish dataset, and training a YOLO model to count fish. With mediocre results.
tags: [computer-vision, yolo, sam, fish]
---

## Background

So I have been working on an intentionally over engineered computer vision project for detecting deers in the family summer house (to save the precious flowers from becoming dinner). Then my girlfriend mentioned this to her friend who works with fish conservation efforts and that he had similar use cases for counting fish and that there are commercial solutions for this but they are too expensive to deploy in every case. So I set aside the deer project for a while and put some time into investigating the feasibility of the fish counting.

As a baseline it is of course interesting to see what off the shelve models can do. I started to see what an ultralytics YOLO model could do. Which expectedly performed horribly since the ultralytics YOLO models are trained on the [COCO dataset](https://cocodataset.org/) [[1]](#references), which does not contain fish as a label.

Then I found out about [YOLO-World](https://docs.ultralytics.com/models/yolo-world/) [[2]](#references) which is a model which can be used for open vocabulary object detection. Just giving the label fish it does quite a remarkable job detecting fish without previous knowledge of it (if that is the truth? Have not read the YOLO-World paper, yet…)

```python
from ultralytics import YOLO
from google.colab.patches import cv2_imshow
from ultralytics import YOLOWorld

# Initialize a YOLO-World model
model = YOLOWorld("yolov8m-worldv2.pt")
# Define the custom classes to detect
model.set_classes(["fish"])

for i, r in enumerate(model.track(source=path_to_video, stream=True)):
    cv2_imshow(r.plot())
```

![YOLO-World detecting "fish" in a frame from a Swedish fish counter video](/assets/img/djup-fisk-1/yolo-world-inference.png)

```text
video 1/1 (frame 121/300) fiskdata-eman-emsfors-20261030-1626.mp4: 384x640 3 fishs, 1073.7ms
```

But in this video we can see that it over-detects the fin of the fish and some plant as a fish and it also misses the fish in the background.

## Increasing the dataset

So can we do better?

After some discussions with Claude and googling, I found the [DeepFish dataset](https://alzayats.github.io/DeepFish/) [[3]](#references) which contains a mix of binary classification, localization (center point of the fish in the image) and pixel wise segmentations. Where there are a lot of binary classification labels, fewer localization and fewest segmentation labels. Which makes sense when it comes to the amount of effort when it comes to human labeling.

In 2023 the [Segment Anything Model (SAM)](https://segment-anything.com/) [[4]](#references) was launched by Meta, which is a foundational model for image segmentation and their value proposition is literally that they can segment anything.

*So can it also segment fish?*

Since the DeepFish dataset contains 1600 localization labels where 310 of these also contain segmentations. As a feasibility investigation I segmented the 310 segmentation labels again using their localization point label and calculated Intersection over Union (IoU) to get an understanding of SAM capabilities on this kind of data. Where if results looked promising we could progress to segmenting the 1290 localization labels to increase the dataset for this task.

From all of these segmentations I would then calculate the bounding boxes to then finetune a pretrained "vanilla" YOLO model.

Doing this we find that we get a median IoU of 0.89 which at least to my naive little mind looks really promising. Looking at some actual segmentations it looks quite good as well. I think some of the worst segmentations can be due to data handling since I took the long way of calculating the centerpoint of the segmentation, not realizing that all segmentations existed in the localization labels and had a ground truth center point… I couldn't be bothered to redo it for this blog post.

![Histogram of IoU between SAM segmentations and human annotated DeepFish masks. Mean 0.804, median 0.890, n = 390 instances](/assets/img/djup-fisk-1/sam-iou-histogram.png)

![The four best (IoU ≈ 0.98) and four worst (IoU = 0) SAM segmentations compared to the ground truth](/assets/img/djup-fisk-1/sam-best-worst.png)

So I segmented all the images that had localization labels.

## Training a fish bounding box model

So with the successful segmentation test run I confidently continue on this quest to train a fish bounding box model! A small annoying and interesting hiccup in the road was that Claude noticed that all image filenames suggest that they are from only a handful of videos, and performing an ocular investigation of the images that seems to be true. This means that images from the same video are highly correlated, and you can get artificially high performance if you don't make sure that each video only occurs in one of the train, test and validation sets [[5]](#references). I chose to sort the videos by number of frames and then put one in each set of train, test and validation until the test and validation set was sufficiently filled and then put the rest in the training set. I chose this approach since some of the videos were longer than the number of frames in total in the test and validation set, my hypothesis being larger variance in the test set will give more true metrics.

![Number of frames with fish and empty frames per DeepFish video ID](/assets/img/djup-fisk-1/video-frame-imbalance.png)

So the model was trained with a simple training scheme using a pretrained YOLO model and early stopping with patience 20 for a maximum of 100 epochs.

```python
model = YOLO("yolov5su.pt")
results = model.train(
    data="path_to_my_drive/fish.yaml",
    epochs=100,
    patience=20,  # stop early after 20 epochs without improvement
    imgsz=640,
    project="path_to_my_drive/runs",
    name="yolov5su_100ep",
)
```

### Results

Unfortunately the results are not too promising. On the validation set about half of the 218 labeled fish get an IoU close to zero, meaning they are not detected at all, and the median IoU is only 0.059. Which is not good enough for deploying in a fish counting scenario, which most probably also has a quite different data distribution as well.

![Histogram of box IoU on the validation set. Mean 0.390, median 0.059, n = 218 fish](/assets/img/djup-fisk-1/yolo-validation-iou-histogram.png)

![The four best and four worst YOLO predictions on the validation set](/assets/img/djup-fisk-1/yolo-validation-best-worst.png)

## Out of sample data

So how do we perform on something more similar to what would be interesting to our use case? I got an example video from the Swedish service [fiskdata.se](https://fiskdata.se/) containing some migrating fish in a Swedish setting. Unfortunately the custom model performs worse than YOLO-World here: after the full training run it only detects the fin of the fish in the foreground and misses the fish in the background completely. The one upside is the inference time, 20.7 ms per frame compared to 1073.7 ms for YOLO-World, which is about 50 times faster and a lot closer to being able to do real time fish tracking.

This was the model when I had only trained it for 10 epochs:

![Djupfisk model after 10 epochs on the same frame](/assets/img/djup-fisk-1/djupfisk-10-epochs.png)

```text
video 1/1 (frame 121/300) fiskdata-eman-emsfors-20261030-1626.mp4: 384x640 4 fishs, 11.1ms
```

And this is the actual run with early stopping:

![Djupfisk model trained with early stopping on the same frame](/assets/img/djup-fisk-1/djupfisk-early-stopping.png)

```text
video 1/1 (frame 121/300) fiskdata-eman-emsfors-20261030-1626.mp4: 384x640 1 fish, 20.7ms
```

## Conclusion

SAM is great at segmenting things. If you do more research you can probably find better starting points for training a model of this type. It's probably better to take data from the actual data distribution you want to make inference on. This was a fun exercise for me.

### Possible future blog posts?

Can I somehow leverage the remaining binary classification data points doing something analogous of what I did to get an even bigger dataset? Computer vision transformers are the new big thing? Are they better than YOLO?

## References

1. Lin, T.-Y. et al. (2014). *Microsoft COCO: Common Objects in Context.* ECCV 2014. [arXiv:1405.0312](https://arxiv.org/abs/1405.0312)
2. Cheng, T. et al. (2024). *YOLO-World: Real-Time Open-Vocabulary Object Detection.* CVPR 2024. [arXiv:2401.17270](https://arxiv.org/abs/2401.17270)
3. Saleh, A. et al. (2020). *A realistic fish-habitat dataset to evaluate algorithms for underwater visual analysis.* Scientific Reports 10, 14671. [arXiv:2008.12603](https://arxiv.org/abs/2008.12603)
4. Kirillov, A. et al. (2023). *Segment Anything.* ICCV 2023. [arXiv:2304.02643](https://arxiv.org/abs/2304.02643)
5. Roberts, D. R. et al. (2017). *Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure.* Ecography 40(8), 913–929. [doi:10.1111/ecog.02881](https://doi.org/10.1111/ecog.02881) — see also scikit-learn's [`GroupKFold`](https://scikit-learn.org/stable/modules/cross_validation.html#group-k-fold) for the practical version.

*Example video frames courtesy of [fiskdata.se](https://fiskdata.se/) / TiVA.se.*
