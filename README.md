# CTP Magazine Images

Public-domain image store for [CTP Magazine](https://ctp-magazine.github.io/).

Images here are matched to CTP Magazine article titles and served to the
Magazine's article pages. They live in this repo — not in the Magazine repo —
because GitHub Pages sites have a 1 GB cap and the Magazine repo must stay
light.

## Sources — public domain / CC0 only

- **Wikimedia Commons** files whose file page confirms Public domain or CC0.
  Every file's licence is verified on its Commons file page before it is
  stored here; the per-image log records the file-page URL, licence, credit
  line and date checked.
- **NASA's own images** (public domain in the US), used only when Commons has
  nothing suitable, and only NASA's own material (no third-party notice).

Nothing from source-site RSS feeds, nothing AI-generated, nothing under
CC BY / CC BY-SA / GFDL or any other licence.

## Layout

```
images/<article-slug>/<filename>.jpg
```

Images are downscaled to max 1200 px wide. Each article's image is recorded
in the Magazine's `tools/image-log.json` (article slug, Commons file-page
URL, licence, credit line, date checked).

## Serving

Published as project Pages from `main`:

https://ctp-magazine.github.io/ctp-magazine-images/images/<article-slug>/<filename>.jpg
