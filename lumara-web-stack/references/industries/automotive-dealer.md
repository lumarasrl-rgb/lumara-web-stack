# Car dealers (used and new)

Industry recipes (starting points, adapt to each client). These save decisions, they are not templates. Never reuse the same font pair or wow effect on two consecutive clients. Hero composition and 3D moment are checked the same way (`../project-memory.md`).

## Recipe


- Feel: the cars are the design. Dark only if their photos are shot that way; otherwise neutral and light.
- Fonts: technical grotesk (Cabinet Grotesk, Clash Grotesk, Space Grotesk).
- Wow: atropos tilt cards on the stock, or GSAP Flip filtering by brand, price, fuel. 3D: a real car model when one exists; otherwise depth parallax from their best car photo or a 3D logo/showroom scene.
- Features: stock page with filters (marcă, an, km, preț, combustibil), detail page per car with photoswipe gallery, WhatsApp prefilled with model and ID, financing/leasing info, trade-in form, warranty and vehicle-history notes.
- Data: stock as an Astro content collection (or CMS), so adding a car takes two minutes. Detail pages get `Car` schema with `offers` (price, `priceCurrency` EUR).

## The real customer
Researches for weeks, compares the same model across dealers; phone first, then desktop. Wants: stock with real photos, price, km, history, financing. Worries: rolled-back km, hidden damage, pushy sellers.

## Content structure
Hero (the stock, or their best car) → stock with filters → detail page per car → financing / leasing → trade-in → warranty and checks → about the dealership → contact and location.

## Conversion
Primary: WhatsApp prefilled with model + ID, call. Secondary: financing request, trade-in form, test drive. Trust: VIN/history report links, warranty terms, real yard photos, years in business only if verified.

## Visual: clichés to avoid
Black + red racing look on every dealer; stock car renders. Directions: the showroom as a gallery; a technical spec-sheet language; light daylight yard photography; tilt/depth on the stock cards.

## SEO
`AutoDealer`, `Car` with `offers` (price, `priceCurrency` EUR), `vehicleIdentificationNumber` only if the client agrees.

## Legal / sensitive
Prices with TVA status stated (TVA deductibil / marjă); no "accident-free" claims without proof; ANPC pictograms if they sell online.
