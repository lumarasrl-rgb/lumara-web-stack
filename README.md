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

## Example: a demo built with this skill

A one-page demo for **Terasa L'avion**, a neighbourhood terrace in Bucharest, made by following the skill in quick-demo mode. Every fact comes from public sources (Google Maps, their listing) — no invented prices or reviews. It is a demo, not the restaurant's official site.

- Brief: [`examples/terasa-lavion/CREATIVE-BRIEF.md`](examples/terasa-lavion/CREATIVE-BRIEF.md) — concept "Avionul de hârtie": a paper plane flies through the page on scroll
- Facts with sources: [`examples/terasa-lavion/VERIFIED-FACTS.md`](examples/terasa-lavion/VERIFIED-FACTS.md)
- Result: Astro, GSAP (SplitText + MotionPath), ~57 KB JS gzipped, open-now status, sticky call bar on mobile, `Restaurant` JSON-LD

<p>
  <img src="examples/terasa-lavion/desktop-hero.jpg" width="66%" alt="Desktop hero of the Terasa L'avion demo">
  <img src="examples/terasa-lavion/mobile-hero.jpg" width="24%" alt="Mobile hero with sticky call bar">
</p>
<img src="examples/terasa-lavion/desktop-menu.jpg" width="66%" alt="Menu section with dishes guests mention in reviews">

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

## Author

Made by [Lumara Studio](https://lumarastudio.agency) · more work in [lumara-showcase](https://github.com/lumarasrl-rgb/lumara-showcase)

## License

MIT
