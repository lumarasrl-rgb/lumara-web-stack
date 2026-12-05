---
name: lumara-web-stack
description: Use when building, redesigning or demoing a premium website for a client business (restaurant, clinic, salon, hotel, car dealer, garage, real estate, shop, studio), especially when it must not look like a template or AI-made, needs motion or a 3D moment, local SEO, or Romanian legal requirements.
---

# Lumara Web Stack

The open version of the system Lumara Studio uses to build client websites. The goal: sites that look clearly more premium than a template, specific to the client, fast, legal and good for local SEO. Each project reuses technical experience, never an earlier visual design.

## Mode (decide first)
- **Quick demo**: one page to show a prospect, a few hours, private preview link, `noindex`.
- **Full site**: paid project, real content, local SEO, legal pages, QA, deploy on the client's domain, handover.

## Non-negotiables
- No invented facts: services, prices, reviews, ratings, years, certifications. Verified facts live in `docs/VERIFIED-FACTS.md` with source and date. Find out what the business really does before structuring the site (a company name is not evidence).
- Real photos of the business first. Stock or AI images only as labelled placeholders in a quick demo, never presented as the client's place.
- Motion system + micro-interactions on every site. A signature 3D / WebGL moment on every full site (`references/motion-3d.md`).
- No placeholders, `Lorem`, `TODO` or fake phone numbers in a delivered site.
- Report only checks that actually ran. A project is not done because it builds.

## Stack
Astro by default; Next.js only with a written reason (auth, dashboards, app-like state). Tailwind v4, GSAP + ScrollTrigger, Lenis, Motion, three.js / React Three Fiber for 3D. Details: `references/stack-and-libraries.md`.

## Flow and what to read at each step

| Step | Read |
|---|---|
| 1. Research + facts | `references/creative-direction.md` (step 1) and the industry file in `references/industries/` |
| 2. Creative direction (10 steps) | `references/creative-direction.md`, `references/anti-ai-checklist.md` |
| 3. System: tokens, type, grid, motion tokens | `references/motion-3d.md`, `references/accessibility-performance.md` |
| 4. Build | `references/stack-and-libraries.md`, `references/motion-3d.md`, `references/conversion.md`, `references/workflow.md` |
| 5. Required layers | `references/seo-local-romania.md`, `references/legal-romania.md`, `references/conversion.md`, `references/accessibility-performance.md` |
| 6. QA | `references/qa-checklist.md` |
| 7. Deploy + handover | `references/deploy-handover.md` |

Industry files: restaurants, hotels, beauty, medical-dental, wellness-spa, automotive-dealer, automotive-service-itp, real-estate, ecommerce, professional-services, construction-architecture. They are starting points, never templates. Their legal notes are pointers to check, not legal advice.

## Design rules in one screen
- Each client gets its own palette and typography from their world (storefront, products, uniforms, street), never a house look.
- One strong visual idea per site, one signature moment, calm readable text around it.
- Mobile designed on its own, not desktop stacked.
- Real contact paths always visible: WhatsApp, click-to-call, address.
- Copy in the customers' language, plain and specific (for Romanian: comma-below ș ț).
- Check the anti-AI list before building and before delivery.

## Other skills that work well with it
If installed: `impeccable` (critique and polish), `emil-design-eng` and `apple-design` (interactions and motion), `mobile-native` (phone behaviour), `frontend-design`. This skill wins when they conflict: real client sites need a legal footer, real name/address/phone and click-to-call.
