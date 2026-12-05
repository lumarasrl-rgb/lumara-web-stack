# Accessibility and performance

## Accessibility

- Contrast at least 4.5:1 for body text, 3:1 for large text and UI. If the client's brand color fails, adjust its shade, not its hue.
- Visible focus states (`focus-visible:`); never remove the outline without a replacement.
- Alt text in the site's language describing the image; decorative images get `alt=""`.
- `<button>` for actions, `<a>` for navigation, tap targets at least 44px, one `h1` per page, correct `lang` attribute.
- WebGL/canvas effects get `aria-hidden="true"`; the real text stays in the DOM.
- Lighthouse Accessibility at least 95.

## Performance budget

- Targets, Lighthouse mobile: Performance at least 90, LCP under 2.5s, CLS under 0.1, INP under 200ms.
- JavaScript without the wow effect: under ~100 KB gzipped.
- Heavy effects (three.js, shaders, matter-js) load after first paint: `client:visible` or `client:idle` plus dynamic import. The LCP element is a static poster (a screenshot of the scene), swapped for the canvas when ready.
- On weak devices (`navigator.hardwareConcurrency <= 4`, `navigator.connection?.saveData`) keep the poster or a lighter version. In R3F cap `dpr={[1, 1.5]}`.
- Hero image `loading="eager"` + `fetchpriority="high"`; everything else lazy.
- Preload one variable font file; max 2 families.
- Hero video: muted autoplay MP4 H.264, max ~3 MB, with a poster. No YouTube iframe in the hero; use a lite-youtube facade elsewhere.
- Pause canvases and loops when off-screen (IntersectionObserver) and on `visibilitychange`.

Budget per page, excluding a lazy 3D chunk: **≤ 100 KB gz without React islands, ≤ 160 KB gz with islands**. Measure it; do not claim the budget is met without a number.
