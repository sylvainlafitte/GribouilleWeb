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
  demo-poster.jpg     Poster shown in the phone until the video is added
  demo.mp4            ← YOU ADD THIS (see below)
  Download_on_the_App_Store_Badge_US-UK_RGB_blk_092917.svg   Official Apple badge
  scribbles/          Decorative accents behind the phone (a.svg, b.svg, c.svg)
robots.txt, sitemap.xml, .nojekyll, .gitignore
```

The iPhone screen is built by layering `iphone-frame.png` (which has a transparent screen
cutout) over a `<video>`; the video is inset to the measured cutout (5.33% sides, 2.5%
top/bottom) and clipped to it. Scribbles are static (no animation).

## To finish before launch

1. **Demo video** — drop a portrait screen recording at `assets/demo.mp4`
   (tall ~9:19.5, H.264, muted, a few seconds, looping). It autoplays in the phone
   automatically. Keep it small (ideally < 5 MB) for fast load. Optionally also add
   `assets/demo.webm` and a matching `<source>` in `index.html`.
2. **Domain** — find/replace `https://REPLACE_WITH_YOUR_DOMAIN` in `index.html`,
   `robots.txt`, and `sitemap.xml` with your real URL (used for canonical, Open Graph,
   sitemap). On a custom domain, also add a `CNAME` file containing the bare domain.
3. **Copy** — edit the headline / description in `index.html` to taste.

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
