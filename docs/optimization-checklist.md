# Optimisation Checklist (Sample)

Sample / concept checklist by Saad Solutions, companion to the fictional Harbor & Pine audit.
Order matters: quick wins first, measure again after each stage, change one thing at a time.

## Stage 1 — Quick wins
- [ ] Compress and resize images to the size they are actually displayed at; serve modern formats (WebP/AVIF) where supported
- [ ] Lazy-load images below the fold; preload the hero image
- [ ] Enable page caching (host-level or a well-maintained caching plugin)
- [ ] Enable compression (gzip/Brotli) and keep-alive via host settings
- [ ] Remove unused themes, plugins and media-library duplicates

## Stage 2 — Script and style diet
- [ ] Audit every plugin: what loads, on which pages, and whether it earns its place
- [ ] Defer non-essential JavaScript; delay third-party widgets until interaction where safe
- [ ] Trim font weights; self-host fonts with `font-display: swap`
- [ ] Minify/combine CSS and JS only where testing shows it helps (HTTP/2 changed the maths)

## Stage 3 — Layout stability (CLS)
- [ ] Set width/height (or aspect-ratio) on every image and embed
- [ ] Reserve space for banners, cookie notices and late-loading blocks
- [ ] Test on a mid-range Android phone on a throttled connection, not just desktop

## Stage 4 — Measure honestly
- [ ] Re-run the same tests on the same pages (mobile + desktop) and compare like with like
- [ ] Record Core Web Vitals (LCP, INP, CLS) before/after — including anything that did not improve
- [ ] Note hosting limits plainly if they cap further gains, with upgrade options and costs

No score is guaranteed: results depend on hosting, theme, plugins and content.
