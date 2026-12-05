# QA and final visual review

Run the automated checks first (build, type check, Lighthouse, axe, link check), then this review **while looking at full-page screenshots** at 375 / 768 / 1280 / 1440. Report only what was actually checked.

### QA before delivery

- `npm run build` and `npx astro check` with no errors.
- Lighthouse mobile within the Performance budget; Accessibility at least 95.
- Test on a real iPhone (Safari) and Android (Chrome); no horizontal scroll at 360px width; every effect works or falls back.
- `prefers-reduced-motion` tested.
- Every `tel:`, `wa.me` and `mailto:` link works; a test form message arrives.
- Rich Results Test passes; OG preview checked by sending the link to yourself on WhatsApp.
- 404 page, favicon, OG image present.
- `noindex` removed; no `TODO`, `Lorem` or placeholder phone numbers left.
- Anti-AI checklist: every answer is "no".
- Signature 3D moment and motion system present, poster fallback works, smooth on a mid-range Android.
- Final quality gate: Could this be mistaken for one of our previous sites? Is the visual idea specific to this client? Does every page have a clear purpose and hierarchy? Does mobile feel designed? If it feels generic, go back to the creative direction instead of polishing code.
- Add the project to your projects log (direction, fonts, palette, hero, 3D moment) so the next site is different.

### Final visual review (manual, on screenshots at 375 / 768 / 1280 / 1440)
Note: screenshots are full-page, so fixed elements (header, mobile contact bar) appear once at the first-screen position, over whatever is there. That is a capture artefact, not a bug; check fixed elements on a real viewport.
- Typographic hierarchy consistent across pages; correct diacritics (for Romanian: comma-below ș ț); no widows in headings (`text-wrap: balance`).
- Spacing from tokens; vertical rhythm; content edges equal left and right.
- Images: one colour treatment, good mobile crops, no distortion, no stock posing as the client.
- Every button state: hover, focus-visible, active, disabled, loading.
- Mobile: sticky CTA never covers content; tap targets ≥ 44px; menu with focus trap and Esc.
- Motion purposeful and varied; reduced motion respected.
- 3D: poster works, not black, does not block scroll or cover the headline.
- Copy: natural, in the customers' language, specific, no clichés, no placeholders.
- "Would a client pay €10,000 for this?": list honestly what is still weak, fix it, re-shoot.
