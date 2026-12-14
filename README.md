# RutzStories — Google Web Stories

English movie facts & hidden stories, published as Google Web Stories (AMP)
for Google Discover. Static site, designed for free hosting on GitHub Pages.

Planned base URL: https://jadhavruturaj51-maker.github.io/rutzstories/

## Niche rationale

- **Fresh & viral:** list-style movie facts ("banned movies", "unscripted
  moments", "one-location films") are proven Discover/Search click magnets
  and completely different from the RutzDecor home-decor blog.
- **English** for the widest Discover audience (US/UK/India English feed).
- **Copyright-safe by design:** every visual is an AI-generated illustration.
  No movie clips, posters, stills, logos, or actor likenesses anywhere.
  All text is original, written in our own words. Movie titles/years are
  factual references only.
- **Evergreen:** facts don't expire, so stories can keep surfacing in
  Discover for months.

## Structure

```
index.html                  Landing page listing all stories
sitemap.xml                 For Google Search Console
robots.txt
assets/logo.png             Publisher logo (512x512)
stories/
  banned-movies/            7 Movies That Were Banned Around the World (10 slides)
  one-location-movies/      8 Famous Movies Shot in Just One Location (11 slides)
  unscripted-moments/       7 Legendary Movie Moments That Were Never Scripted (10 slides)
    index.html              The AMP Web Story
    img/slide-01.jpg ...    720x1280 AI images, one per slide
```

## Adding a new story

1. Copy an existing story folder, e.g. `stories/banned-movies/` →
   `stories/<new-slug>/`.
2. Replace images in `img/` (portrait 720x1280 JPG, keep each under ~400KB).
   AI-generated only — no posters, stills, actor faces, logos, or text.
3. Edit `index.html`: title, meta description, canonical URL, JSON-LD,
   `amp-story` title/posters, and each slide's heading + text.
   Keep 8–12 slides: hook first, one fact per slide, engagement question,
   CTA last.
4. Add a card for it in the root `index.html` and a `<url>` in `sitemap.xml`.
5. Validate: `npx amphtml-validator stories/<new-slug>/index.html` → must PASS.
6. Commit & push (GitHub Pages redeploys automatically), then request
   indexing in Google Search Console.

## AdSense note

No AdSense account yet, so ads are **not active**. Each story contains a
commented-out `amp-story-auto-ads` placeholder (script in `<head>`, element
in `<body>`) with `ca-pub-XXXXXXXXXXXXXXXX`. After AdSense approval:

1. Create a Display ad unit for Web Stories in AdSense.
2. Uncomment both blocks in each story and replace the placeholder
   publisher/slot IDs with the real ones.
3. Re-validate with the AMP validator before pushing.

Note: AdSense approval generally needs the site live with enough original
content and standard pages (About/Privacy/Contact) — add those before
applying.

## Validation

All three stories pass the official AMP validator
(`npx amphtml-validator`, checked 15 Dec 2026): PASS × 3.
