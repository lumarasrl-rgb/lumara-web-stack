# Motion and 3D


**Policy:**
- **Motion system + micro-interactions: required on every site**, demos included.
- **Signature 3D / WebGL / shader moment: required on every full, paid site** (paid). On a quick demo it is optional; if there is no time, ship the motion system and write the 3D idea into the brief for the paid version.
- This overrides any lighter "Wow" suggestion in the industry recipes and any rule from another skill that bans 3D for local businesses. What changes per client is which effect and why.

Every site has three layers:
1. **Signature 3D moment** (required on full sites, optional on quick demos): one 3D, WebGL or shader scene tied to the client's world, usually in the hero or one storytelling section. Examples: the client's product or car as a real 3D model, a dish or cake on a slowly rotating plate, depth parallax built from their own photo (depth map), a shader texture made from their materials (marble, fabric, metal, coffee), a 3D logo or sign, a scroll-driven camera move through a scene. It must say something about the business, not be a floating abstract blob.
2. **Motion system** (required): one consistent motion language across the site: headline reveals (SplitText), scroll-driven sections (ScrollTrigger), page transitions (View Transitions), one set of easings and durations defined as tokens. Vary the choreography between sections instead of fading everything up the same way.
3. **Micro-interactions** (required): buttons, links, cards, menu, form feedback (Motion, following emil-design-eng and apple-design).

Rules that keep it premium, not heavy:
- Different signature 3D from your last 3 projects.
- The 3D scene never blocks content: static poster image as LCP, scene lazy-loaded after first paint, a lighter version on weak phones (see Performance budget). Lighthouse mobile still at least 90.
- `prefers-reduced-motion`: keep the poster and simple fades, drop camera moves and scroll scenes.
- No real 3D model available: use depth-map parallax from a real photo, a shader from their materials, or a 3D logo, rather than a generic stock model.

Libraries and where they fit:

| Effect | Library | Good for |
|---|---|---|
| Real 3D object, glass and reflections | three.js + @react-three/fiber + @react-three/drei | tech, premium brands, hero. Heavy: lazy-load it and show a static poster image first (see Performance budget) |
| Fluid color background | @paper-design/shaders-react (MeshGradient) | clinics, beauty, wellness |
| Liquid glass over content | @ybouane/liquidglass | premium cards, menus. **Experimental**: test on iPhone Safari and a mid-range Android before promising it |
| 200+ composable GPU effects | `shaders` (shaders/react), WebGPU only | brands that want something unique. **Experimental**: always ship a CSS gradient fallback, many phones have no WebGPU |
| 3D tilt cards with depth layers | atropos | car dealers, products |
| Physics: labels that fall and get thrown | matter-js | playful brands, industry lists |
| Grid rearranging smoothly on filter | GSAP Flip | portfolios, menus, car stock |
| Text split/decode, SVG draw and morph | GSAP SplitText, ScrambleText, DrawSVG, MorphSVG | headlines, logos |
| Draggable carousel with momentum | embla-carousel-react | galleries, rooms, services |
| Ctrl+K quick search | cmdk | larger sites |
| Hand-drawn highlights | rough-notation | offers, prices, key arguments |
| Lists that animate themselves | @formkit/auto-animate | services, menus, cart |
| Snow, confetti, particles | @tsparticles/react + slim, @tsparticles/confetti | seasonal campaigns, order confirmation |

## Choosing the technique (decision tree)

1. Does the client have a real object worth showing (car, product, dish, cake, bottle, stone)? → real 3D model or procedural geometry (three.js / R3F). Poster = render of the same scene.
2. Real photos but no object? → depth-map parallax from their best photo, or a scroll-driven camera through layered photos.
3. A material defines the brand (marble, fabric, lacquer, metal, coffee, water)? → a shader made from that material (MeshGradient for soft colour fields; custom GLSL for texture).
4. Only a logo / sign? → 3D logo or sign, lit like the real storefront.
5. None of the above makes sense → motion system only, and say so in the brief (quick demos only; for a full site go back to creative direction).

Never: abstract blobs, generic spheres, particle clouds with no meaning, or the same 3D moment as one of the last 3 projects (`project-memory.md`).

## Tools, from lightest to heaviest

| Need | Tool | Loading in Astro |
|---|---|---|
| Simple reveals, hovers, page transitions | CSS + View Transitions (`<ClientRouter />`) | no JS / built-in |
| UI micro-interactions | Motion (`motion/react`) | island, `client:visible` |
| Timelines, SplitText, scroll-scrub, Flip | GSAP + ScrollTrigger | `<script>`; import ScrollTrigger lazily (see below) |
| Smooth scroll | Lenis | only when the page has scroll-driven scenes; skip with reduced motion |
| 3D | three.js + R3F + drei | `client:only="react"` + dynamic import after first paint, behind a poster |
| Custom shaders | GLSL in R3F `shaderMaterial` or raw three | same as 3D |
| WebGPU effects (`shaders`) | experimental | always with a CSS fallback |

## Motion tokens (put in `global.css`)

```css
--ease-out: cubic-bezier(.22,1,.36,1);   /* entrances */
--ease-in-out: cubic-bezier(.65,0,.35,1); /* moves on screen */
--dur-1: .2s;  /* hovers, presses */
--dur-2: .45s; /* reveals, menus */
--dur-3: .9s;  /* hero, scene changes */
```
Vary choreography between sections (mask rise, clip reveal, fill on scroll, Flip), never fade-up everything.

## Lazy loading pattern

- `motion.ts` reveals above-the-fold content with CSS (`data-rise`), and imports `gsap/ScrollTrigger` only when the first `[data-scroll]` element nears the viewport (a small `getScrollTrigger()` helper).
- The 3D island mounts after `requestIdleCallback` on desktop and after the **first touch / scroll** on phones; until then the poster (`public/<scene>.avif|webp`, rendered from the running scene) is the LCP.
- Pause `useFrame` loops when the canvas is off-screen (IntersectionObserver) and on `visibilitychange`.

## 3D QA (automated where possible)

- Poster present and used as LCP; canvas `aria-hidden="true"`.
- Canvas is not black / empty after mount (sample a few pixels in a screenshot).
- 3D area does not overlap the headline on 360px wide screens.
- Reduced motion: poster only, no camera moves.
- Smooth on a mid-range Android (manual).
