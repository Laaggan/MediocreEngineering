---
# Everything between the two --- lines is "front matter". Only `title` is required.
title: "Example post: everything a post can do"
description: A tour of the Markdown features this blog supports. Copy it, delete what you don't need, write your own.
tags: [example, markdown, jekyll]
# Optional cover image shown under the title (and its alt text for screen readers).
image: /assets/img/example/landing-page.jpg
image_alt: The Mediocre Engineering landing page, a single quote on a dark sea-blue background.
---

This is a **draft**: files in `_drafts/` never show up on the live site. To publish a post,
save it as `_posts/YYYY-MM-DD-short-title.md` (for example `_posts/2026-12-01-my-project.md`),
then commit and push. The date in the file name becomes the post's date and part of its URL.

The first paragraph is used as the summary in the blog list, unless you set `description`
in the front matter, as this post does.

## Text formatting

Plain paragraphs, **bold**, *italic*, ~~strikethrough~~, `inline code`, [a link](https://jekyllrb.com/docs/posts/),
a keyboard shortcut like <kbd>Ctrl</kbd> + <kbd>C</kbd>, and a <mark>highlighted phrase</mark>.
HTML works anywhere in Markdown when Markdown runs out.

> A blockquote, for quoting someone else. Or yourself.
> It can run over several lines.

## Code

Fenced code blocks get syntax highlighting when you name the language after the backticks:

```python
from dataclasses import dataclass


@dataclass
class Measurement:
    sensor: str
    value: float

    def is_mediocre(self, threshold: float = 0.5) -> bool:
        """Good enough is good enough."""
        return abs(self.value - threshold) < 0.1


readings = [Measurement("temp", 0.47), Measurement("humidity", 0.92)]
print([r.sensor for r in readings if r.is_mediocre()])  # ['temp']
```

Shell commands:

```bash
git add docs/_posts/2026-12-01-my-project.md
git commit -m "New post"
git push
```

A diff, handy for "here's what I changed":

```diff
- timeout = 30
+ timeout = 300  # it was never going to finish in 30
```

And JavaScript, C#, YAML, JSON, SQL, Rust… [most languages](https://rouge-ruby.github.io/docs/file.Languages.html) work.

```csharp
var slogan = slogans[Random.Shared.Next(slogans.Length)];
Console.WriteLine($"\"{slogan}\"");
```

## Images

The simplest form. Put the file in `assets/img/` (a folder per post keeps things tidy):

![Flow from a Markdown file to the live site](/assets/img/example/how-it-works.svg)

With a caption, use a little HTML:

<figure>
  <img src="/assets/img/example/landing-page.jpg" alt="The landing page with a quote and the Nästa button">
  <figcaption>The landing page. Screenshots work well as JPG, diagrams as SVG or PNG.</figcaption>
</figure>

Keep images under roughly 500 KB each; phone photos are often 3–5 MB, so shrink them first.

## Lists

1. Numbered lists
2. count themselves
   - and can nest
   - bullet lists inside

A to-do list:

- [x] Build the thing
- [ ] Write the blog post
- [ ] Pretend it was planned all along

## Tables

| Approach      | Effort | Result        |
|---------------|:------:|---------------|
| Do it right   | High   | Good          |
| Do it fast    | Low    | Mediocre      |
| Do it our way | Medium | Good enough   |

Wide tables scroll sideways on phones instead of breaking the layout.

## Notes, asides and extras

Footnotes are handy for side remarks.[^1] They collect at the bottom of the post.

<div class="callout" markdown="1">
**Note:** a callout box for warnings or tips. The `markdown="1"` bit lets you keep writing Markdown inside HTML.
</div>

<details markdown="1">
<summary>Click to expand: a collapsible section for long logs or optional detail</summary>

```text
[12:00:01] Starting build...
[12:00:42] Build finished with 0 errors and an acceptable number of warnings
```

</details>

A YouTube video (swap `VIDEO_ID` for the part after `v=` in the video's URL):

<!--
<div class="video">
  <iframe src="https://www.youtube-nocookie.com/embed/VIDEO_ID" title="Video title"
          allow="accelerometer; encrypted-media; picture-in-picture" allowfullscreen loading="lazy"></iframe>
</div>
-->

That one is commented out (`<!-- … -->`) so this example doesn't embed a random video;
remove the comment markers to use it.

---

A horizontal rule (`---` on its own line) separates sections, like above.

At the bottom of every post you get "Older/Newer" links to neighbouring posts, and new posts
show up in the RSS feed at `/feed.xml` automatically.

[^1]: Like this one.
