# Stack and libraries

Pin exact versions in `package.json` and upgrade on purpose, after a test build — never build client sites on `latest`.

**Default: Astro.** Use Next.js only when the project needs authentication, dashboards, app-like client state or server actions everywhere; write the reason in the brief.

## Base stack (always)

| Need | Library |
|---|---|
| Framework | Astro (static, fast, SEO), React islands only where interaction is needed |
| Styling | Tailwind v4 + shadcn/ui components (`npx shadcn@latest add ...`) |
| Scroll animations | GSAP + ScrollTrigger (all plugins are free: SplitText, ScrambleText, DrawSVG, MorphSVG, Flip) |
| Smooth scroll | Lenis, synced with ScrollTrigger |
| UI micro-interactions | Motion (`motion/react`) |
| Sitemap / SEO | `@astrojs/sitemap`, a real meta description, `lang="ro"` |

## Practical features by industry

Added only when the client needs them. Check each library's current docs before using it.

| Feature | Library | Good for |
|---|---|---|
| Online bookings | Cal.com embed | clinics, salons, car services |
| Before / after slider | img-comparison-slider | dentists, beauty, detailing, renovations |
| Fullscreen photo gallery with zoom and swipe | photoswipe | restaurants, guesthouses, car stock, portfolios |
| 360° virtual tour | pannellum | guesthouses, restaurants, showrooms |
| Map with no Google API key | maplibre-gl | any local business |
| Animated numbers and prices | @number-flow/react | price lists, stats, configurators |
| Typing headline | typed.js | heroes with several services |
| Designer-made vector animations | @lottiefiles/dotlottie-web, @rive-app/react-canvas | animated icons, illustrations |
| Page transitions without a white flash | Astro View Transitions (built-in `<ClientRouter />`), or swup + @swup/astro | multi-page sites |
| Autoplay carousel | embla-carousel-autoplay | testimonials (real ones only), logos |
| Mobile bottom sheet / toasts | vaul, sonner | mobile menus, "Message sent" confirmations |
| Online store | Medusa | e-commerce |
| Client edits their own text | Decap CMS / Keystatic / Payload | any site the client updates |
| Analytics without a cookie banner | Umami | any site |

## Always on every client site

- **GDPR cookie banner**: vanilla-cookieconsent, only when the site sets non-essential cookies or loads third parties (Google Maps embed, YouTube embed, Meta/TikTok Pixel, GA). Umami alone, or maplibre-gl with free tiles, needs no banner. When there is a banner: third-party scripts stay blocked until consent (`type="text/plain" data-category="analytics"`), and "Refuz" is as visible as "Accept".
- **SEO meta and Open Graph**: astro-seo (title, description, OG image for WhatsApp and Facebook previews).
- **Local fonts**: @fontsource-variable/* instead of Google Fonts. Faster, and no visitor IP is sent to Google, which also helps with GDPR.
- **Icons**: lucide-react, or @iconify/react when you need brand icons (WhatsApp, Instagram, TikTok).
- **Third-party scripts** (Meta Pixel, TikTok Pixel, Google Analytics): @astrojs/partytown, so they don't slow the page down.
- **Images**: Astro's `<Image />` (astro:assets) for automatic WebP/AVIF and correct sizes.
- **Basics people forget**: favicon + apple-touch-icon, OG image 1200x630, a styled 404 page, `site` set in `astro.config` to the final domain (sitemap and canonical depend on it).

## Basics
- Hydration in Astro: `client:only="react"` for anything using WebGL/WebGPU or `window`, `client:visible` for below-the-fold sections.
- Always respect `prefers-reduced-motion`.
- Romanian diacritics: use comma-below ș ț (U+0219, U+021B), not cedilla ş ţ; test fonts with "Știință, Țară, înșiși, ăâî" and load the `latin-ext` subset.
- Search the project for `TODO`, `Lorem`, `XXX` and placeholder phone numbers before delivery.
