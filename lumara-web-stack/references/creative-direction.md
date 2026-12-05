# Creative direction

## Design rules

- Each client gets its own palette and typography from their industry, not the same dark-and-gold look every time.
- One signature 3D moment plus a consistent motion system (see Motion and 3D); text stays calm and readable around it.
- Mobile first. Test that every effect works on a phone or has a fallback.
- Real contact paths always visible: WhatsApp button, click-to-call phone, address.
- Copy in the customers' language (Romanian for Romanian clients), plain and specific. No invented testimonials or stats; use placeholders the client fills in.
- Before handing over: run the full checklist in `qa-checklist.md`.

## Creative direction (before any code)

Generic sites come from a generic brief, not from weak code. Order: strategy, art direction, architecture, code.

**Projects log**: keep a `projects-log.md` with every past project's direction, fonts, palette, hero composition, 3D moment and layout idea. Read it first. Don't repeat a font pair, 3D moment or hero composition from the last 3 projects. If there is no log, ask which fonts, hero and 3D the last projects used.

**Each concept defines** (5-8 lines each):
- the one visual idea, in a sentence, tied to this client's world
- layout and page architecture (what replaces hero + three cards + testimonials + contact)
- typography (max 2 families, tested with the language's special characters, e.g. ș ț)
- color strategy, taken from their place, products or brand
- image direction (what to shoot or ask for), decided before sourcing images
- navigation concept
- signature 3D moment and motion philosophy: what moves, why, and what stays still
- why it fits this audience

**Exploration territories** (combine or bend them, never use as templates):

| Direction | Character | Fits |
|---|---|---|
| Editorial / Brutalist | bold type, asymmetry, strong contrast | creative brands, fashion, independent shops |
| Luxury Minimal | restraint, generous space, precise type, great photos | hospitality, premium services, clinics |
| Swiss / Modernist | strict grid, disciplined type, clarity | professional services, dealers, institutions |
| Magazine / Art direction | image-led, editorial pacing, layered composition | restaurants, beauty, lifestyle |
| Immersive | spatial storytelling, 3D or WebGL carrying the story | launches, tech, campaigns, flagship clients |
| Experimental | unusual navigation, expressive motion | innovation brands, studio portfolios |

Premium means fewer, better decisions executed precisely: one strong 3D idea beats five decorative ones.

## The mandatory 10 steps (output: `docs/CREATIVE-BRIEF.md`)

1. **Business research**: verified facts only, each with source and date in `docs/VERIFIED-FACTS.md`. Determine what the business really does (do not trust the company name: e.g. "... Cars Auto SRL" can be an ITP station, not a dealer). Check CAEN code, Google Maps category, posts, photos.
2. **Audience**: who, which device, what they search, their worries.
3. **Positioning**: one sentence + 3 provable differentiators.
4. **Competitors**: 3-5 local ones; what they do well and badly; where the visual opening is.
5. **Visual research**: at least 5 references (2 in a quick demo), inside and outside the industry, each with what we borrow. Never copy a layout.
6. **Creative concept**: one idea that generates every visual decision. Also list 1-2 concepts considered and set aside, with why.
7. **Typography**: max 2 families, tested with "Știință, Țară, înșiși, ăâî", free commercial licence.
8. **Palette**: tokens taken from the client's world, contrast checked (AA).
9. **Hero composition**: described in words + why it serves the concept.
10. **Signature interaction / 3D moment**: one, tied to the concept, with fallback (see `motion-3d.md`).

Then compare the brief with the last 3 projects in your log: if concept, hero, navigation, typography pair and 3D moment mostly match one of them, go back to step 6. No UI code before the brief is different enough.

## A good brief contains
One idea; a references table with "what we borrow"; the system (palette, type, grid, shape, images, layout, navigation, signature 3D, motion); honesty rules (what is real, what is a placeholder); and "considered and set aside".
