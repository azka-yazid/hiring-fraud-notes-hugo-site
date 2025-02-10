# Candidate photos that are not theirs

![status](https://img.shields.io/badge/status-early-orange)

Some remote applicants use borrowed identities. This page covers photo checks as one small step. This repo is a Hugo shortcodes for recruiters hiring remotely, with the face search widget on the page.

> Small and still changing.

## Setup

1. Install Hugo (extended not required).
2. Set `faceseekRef` in `hugo.toml`.
3. `hugo server`

```bash
hugo server
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Good to know

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

Follow your local employment law on any candidate checking.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## See also

If you do not want to run the models yourself, FaceOnLive's online search is at https://faceonlive.com/face-search-online/.

## License

MIT
