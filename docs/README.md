# Project page source

This folder is the source of the [WorldSmith project page](https://gkgo14.github.io/worldsmith/), served by GitHub
Pages from `main` / `docs`. It is a static site with no build step and no external requests (fonts are
self-hosted in `assets/fonts`).

```
index.html              page structure and all text
assets/css/style.css    night palette, one colour per task, hand-drawn frames, tickets, wheel
assets/js/main.js       fireworks sky, string lights, marquee bulbs, loop wheel, light switch,
                        flip-book cast, wipe sliders, film canvases, bars, lightbox
assets/img, assets/video   images and videos (teaser / pipeline as WebP; reel.mp4 for playback, reel_hq.mp4 for download)
assets/fonts            Fraunces (display), Figtree (text), JetBrains Mono (labels); all OFL
googlee9807486bfb22992.html   Google Search Console ownership file; keep it, or verification lapses
```

## Links, authors and citation
- Hero buttons: Paper → `https://arxiv.org/pdf/2611.38609`, arXiv → `https://arxiv.org/abs/2611.38609`,
  Code → this repository.
- The author list under the tagline (`.authors`) and the BibTeX block follow the arXiv listing of 2611.38609;
  update both together if the author list changes.

## Things that depend on the media
- Reel chapters: `data-s` / `data-e` on the `.chap` buttons (seconds in `reel.mp4`).
- `reel.mp4` (played on the page): `demo/worldsmith_demo_v6.mp4` at 1920×1080 with its audio, x264 crf 25,
  AAC 128k, ~3 Mbps / 24 MB, `+faststart` so it plays while downloading. Kept light so it starts quickly on slow links.
- `reel_hq.mp4` (the player's download button): the same video at crf 20, ~7.5 Mbps / 63 MB
  (GitHub rejects files over 100 MB; the original is 126 MB).
- `reel.webp` is the hero poster and is preloaded; `reel.jpg` stays for social-media previews (`og:image`).
- The player (seek bar, volume, speed, PiP, download, full screen) is in `main.js`; the reel starts muted so it can autoplay.
- Loading order: only the hero (fonts, CSS, JS, poster, reel) loads with the page. Lower video posters
  (`data-poster`), the cast strips and film thumbnails (`data-bg`) are filled in by `main.js` when they come within
  600 px of the screen; lower images use `loading="lazy"`; lower videos load on scroll (`data-src`).
- Flip-book cast: each `cast_<name>.jpg` is a strip of 6 equal frames; the CSS steps through them.
- Films: `film_90X.mp4` is [input | ours | orbit]; the page draws the first two panels into the wipe.
- Emission and scene images are shown no larger than their native size (300 px and 508 px).
