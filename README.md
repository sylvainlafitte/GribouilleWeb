# Gribouille — landing page

A single static page (plain HTML + CSS, no build step) that promotes the **Gribouille**
iOS app and drives App Store downloads. Built to be hosted on GitHub Pages.

## Files

```
index.html        The whole page (markup + SEO head + structured data)
styles.css        Styles
assets/
  favicon.svg         App-icon mark (SVG, used for the header logo + favicon)
  logo.png            App-icon raster (PNG favicon fallback)
  apple-touch-icon.png Home-screen icon
  og-image.png        Social-share image (1200×630)
  iphone-frame.png    iPhone device frame (transparent screen cutout)
  demo-poster.jpg     Poster shown while the video loads
  demo.mp4            Demo video (H.264, ~2 MB; transcoded from video.mov)
  video.mov           Source recording (gitignored — not published)
  Download_on_the_App_Store_Badge_US-UK_RGB_blk_092917.svg   Official Apple badge
  scribbles/          Decorative accents behind the phone (a.svg, b.svg, c.svg)
robots.txt, sitemap.xml, .nojekyll, .gitignore
```

The iPhone screen is built by layering `iphone-frame.png` (which has a transparent screen
cutout) over a `<video>`; the video is inset to the measured cutout (5.33% sides, 2.5%
top/bottom) and clipped to it. Scribbles are static (no animation).

## To finish before launch

1. **Domain** — find/replace `https://REPLACE_WITH_YOUR_DOMAIN` in `index.html`,
   `robots.txt`, and `sitemap.xml` with your real URL (used for canonical, Open Graph,
   sitemap). On a custom domain, also add a `CNAME` file containing the bare domain.
2. **Copy** — edit the headline / description in `index.html` to taste.

## Demo video

`assets/demo.mp4` is the web-optimized H.264 (~2 MB) used in the phone. It was transcoded
from `assets/video.mov` (the original 81 MB HEVC source, kept locally but gitignored).
To regenerate after swapping the source, with `ffmpeg` installed:

```sh
ffmpeg -y -i assets/video.mov -vf "scale=640:-2" -c:v libx264 -profile:v high \
  -pix_fmt yuv420p -crf 30 -preset slow -movflags +faststart -an assets/demo.mp4
```

Lower `-crf` (e.g. 26) for higher quality / larger file. HEVC `.mov` plays only in Safari,
so always ship the H.264 `.mp4`.

The App Store link (App ID `6762358574`) is already wired in, region-agnostic.

If you change the tagline or swap the poster/frame, regenerate `og-image.png` and
`apple-touch-icon.png` (they were rendered headlessly from the page assets).

## Preview locally

```sh
python3 -m http.server -d . 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

```sh
git init && git add -A && git commit -m "Gribouille landing page"
# create the repo on GitHub, then:
git remote add origin git@github.com:<you>/<repo>.git
git push -u origin main
```

In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**,
pick `main` / `/ (root)`. `.nojekyll` makes Pages serve `assets/` verbatim.
