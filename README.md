# Lumara Web Stack — a Claude skill for premium client websites

The open version of the system **[Lumara Studio](https://lumarastudio.agency)** uses to build websites that don't look like templates.
Creative direction, motion and 3D, local SEO, conversion, accessibility, QA and handover — in one skill for Claude.

See the results in **[lumara-showcase](https://github.com/lumarasrl-rgb/lumara-showcase)**.

---

## What it makes Claude do

- **Research first** — verified facts about the business, never invented prices or reviews
- **Creative direction in 10 steps** — positioning, competitors, references, one concept, type, palette, hero, signature moment
- **An anti-"made with AI" checklist** — the 14 tells that make a site look generated, and what to do instead
- **Motion & 3D with rules** — one signature 3D moment tied to the client, a consistent motion system, posters as LCP, reduced-motion support
- **Industry playbooks** — restaurants, hotels, beauty, medical & dental, wellness, car dealers, car service, real estate, e-commerce, professional services, construction
- **Local SEO** — JSON-LD, NAP consistency, titles, one page per service, 301s on rebuilds
- **Conversion** — WhatsApp, click-to-call, mobile action bar, forms that never fake success
- **Romanian legal layer** — company footer, GDPR pages, ANPC for shops (pointers, not legal advice)
- **QA & handover** — performance budget, accessibility, final visual review, client guide

## Install

**Claude (web / desktop app)**
1. Download this repo as ZIP (green **Code** button → **Download ZIP**) and unzip it
2. Zip only the `lumara-web-stack` folder
3. In Claude: **Customize → Skills → + → Upload a skill**, choose that ZIP

**Claude Code**
```bash
git clone https://github.com/lumarasrl-rgb/lumara-web-stack
cp -r lumara-web-stack/lumara-web-stack ~/.claude/skills/
```

## Use

> Build a full website for a dental clinic in Bucharest. Here's their Google Maps link: …

or call it by name: `/lumara-web-stack`.

## Structure

```
lumara-web-stack/
  SKILL.md
  references/
    creative-direction.md      anti-ai-checklist.md     motion-3d.md
    stack-and-libraries.md     conversion.md            seo-local-romania.md
    legal-romania.md           accessibility-performance.md
    qa-checklist.md            deploy-handover.md       workflow.md
    industries/                11 industry playbooks
```

Simpler start: [local-business-website-skill](https://github.com/lumarasrl-rgb/local-business-website-skill).

## Want it built for you?

Lumara Studio builds premium websites for businesses worldwide.
📩 lumarasrl@gmail.com · 🌐 [lumarastudio.agency](https://lumarastudio.agency)

## License

MIT
