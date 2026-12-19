---
name: swiss-authority-agency
description: >-
  High-contrast Swiss-internationalist authority landing page built for high-ticket conversion
  (95% black/white/stone monochrome + 5% Swiss vermilion #ed0d00, Plus Jakarta Sans + Inter,
  rising hero proof cards, AI-citation pulse animations, week-by-week delivery roadmap —
  distilled from ayrank.com). Auto-use when building websites for B2B agencies, consultancies,
  studios, GEO/SEO/growth services, or executive enterprise offers where authority and conversion
  funnel proof matter most. Do not use for software product sandboxes (use tactile-playable-saas).
---

# Swiss Authority & B2B Conversion Landing Page

Build an unmistakable, high-authority B2B website grounded in **Swiss International Typographic Style**: stark black-and-white clarity, disciplined stone neutrals, a single unapologetic **Swiss Vermilion accent (`#ed0d00`)**, punchy 3-word headlines, kinetic "signal cited" proof animations, and a concrete week-by-week delivery roadmap built to convert executive buyers.

## Core Aesthetic Philosophy

1. **Extreme visual discipline (95% monochrome, 5% Swiss Red)**: Resist adding secondary brand colors. Let pure white (`#fff`), light stone (`#f5f5f4`), deep charcoal (`#1c1917`), and pure black (`#000`) carry 95% of the visual weight so every single touch of Swiss Vermilion (`#ed0d00`) acts like a laser pointer for attention and CTAs.
2. **Thesis-driven copywriting**: Write short, declarative executive arguments — *"Cited by AI."*, *"Google lists ten links. AI names a shortlist."*, *"See Where Your Business Stands. Then Move."* — every H2 should make a standalone business claim.
3. **Proof over promises**: Replace vague agency fluff with concrete visual proof mechanisms: an animated **AI Citation Pulse** showing your brand being cited in real time, a **Week-by-Week Execution Timeline**, a numbered **10-Point Tactical Breakdown**, and verified client metric cards.
4. **Confident entrance choreography**: Elevate the Hero proof showcase with a crisp upward rise (`hero-card-rise`) and reveal subsequent sections with tight, disciplined `fade-up` motion (no bouncy/cartoonish easing).

---

## 1. Design Tokens (`:root`)

```css
:root {
  /* Swiss Monochrome & Warm Stone Neutrals */
  --bg: #ffffff;
  --surface-stone: #f5f5f4;    /* Stone 100 — Subtle section contrast */
  --border-stone: #e7e5e4;     /* Stone 200 — Crisp architectural divider */
  --ink: #000000;              /* High-authority pure black headlines */
  --ink-strong: #1c1917;       /* Stone 900 — Primary dark surfaces */
  --ink-body: #4a5565;         /* Readable slate/stone body */
  --color-ink-muted: #00000094;/* 58% black — Secondary labels & metadata */

  /* Single Swiss Vermilion Accent */
  --color-primary-fill: #ed0d00;
  --color-primary-fill-hover: #c90b00;
  --color-primary-ink: #c91d12; /* AA-accessible red for text on white */
  --color-primary-wash: #fef2f2;

  /* Verification / Positive Status Only (Used strictly inside data cards) */
  --ok-fill: #00a544;
  --ok-wash: #ecfdf5;

  /* Typography */
  --font-display: var(--font-jakarta), system-ui, sans-serif;
  --font-body: var(--font-inter), system-ui, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;

  /* Crisp Swiss Motion */
  --ease-swiss: cubic-bezier(.16, 1, .3, 1);
}
```

### Next.js Font Setup
```ts
import { Plus_Jakarta_Sans, Inter } from 'next/font/google';

export const jakarta = Plus_Jakarta_Sans({ subsets: ['latin'], variable: '--font-jakarta', display: 'swap' });
export const inter = Inter({ subsets: ['latin'], variable: '--font-inter', display: 'swap' });
```

---

## 2. Signature Motion & Proof Components

### A. AI Citation Travel & Highlight Pulse (`cq-travel` + `cq-cited`)
Dramatize the exact moment a brand gets selected/cited (in an AI answer, search shortlist, or benchmark): an incoming badge swoops down into place (`cq-travel`) and triggers a vermilion halo pulse (`cq-cited`) that settles into a crisp red-on-white citation pill:

```css
@keyframes cq-travel {
  0%   { opacity: 0; transform: translate(-28px, -56px) scale(1.6); }
  60%  { opacity: 1; }
  100% { opacity: 1; transform: translate(0) scale(1); }
}

@keyframes cq-cited {
  0% {
    color: var(--color-ink-muted);
    background-color: #eaeaea;
    box-shadow: 0 0 0 0 #ff322600;
  }
  55% {
    color: #ffffff;
    background-color: var(--color-primary-fill);
    box-shadow: 0 0 0 6px #ed0d0038;
  }
  100% {
    color: #ffffff;
    background-color: var(--color-primary-fill);
    box-shadow: 0 0 0 0 #ed0d0000;
  }
}

.citation-badge.is-active {
  animation:
    cq-travel .55s var(--ease-swiss) both,
    cq-cited .9s ease .45s both;
}
```

### B. Hero Card Rise & Disciplined Section Reveals
```css
@keyframes hero-card-rise {
  0%   { opacity: 0; translate: 0 56px; }
  100% { opacity: 1; translate: 0; }
}

@keyframes fade-up {
  0%   { opacity: 0; transform: translateY(22px); }
  100% { opacity: 1; transform: translateY(0); }
}

@keyframes marquee {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

.hero-showcase {
  animation: hero-card-rise .85s var(--ease-swiss) .1s both;
}
```

### C. Binary Contrast Block ("Old World vs. New World")
Use a 2-column side-by-side comparison card (`1px solid var(--border-stone)`):
- **Left (Old World)**: Stone-tinted muted surface (`--surface-stone`), struck-through or dimmed bullets (*"Google lists ten links"*).
- **Right (New World)**: Crisp white or `#1c1917` dark ink card with a vermilion top accent rule (`border-top: 3px solid var(--color-primary-fill)`) and live citation pulse (*"AI names a shortlist"*).

---

## 3. High-Conversion B2B Funnel Architecture

Follow this exact 9-section executive conversion sequence:

1. **Ultra-Clean Sticky Nav**: Crisp monochrome wordmark, 4 anchors, single vermilion CTA button (`#ed0d00`).
2. **Authority Hero**: Massive 2–4 word H1 (*"Cited by AI."*), sharp value-proposition subtitle, primary audit/diagnostic CTA + secondary proof CTA, and a **Hero Proof Card** (`hero-card-rise`) displaying a live simulated AI answer citing the client with `cq-cited` pulse.
3. **Problem Agitation Banner**: High-contrast dark (`#1c1917`) or stone strip stating the commercial cost of inaction (*"If AI cannot find you, your buyers cannot either."*).
4. **How the Programme Works**: 3–4 crisp numbered phases turning technical work into pipeline/leads.
5. **Verified Results Strip**: Hard numbers with monospace metrics (`tabular-nums`) and subtle emerald delta pills (`--ok-fill` / `--ok-wash`).
6. **Binary Paradigm Contrast**: Side-by-side Old vs. New reality card.
7. **Week-by-Week Delivery Roadmap**: *"What you get, week by week."* — concrete Week 1 / Week 2 / Week 3 / Ongoing deliverables table so buyers know exactly what they are paying for.
8. **10-Point Tactical Grid**: Numbered `01`–`10` monospace-indexed grid of specific levers executed.
9. **Client Proof Marquee + Diagnostic Final CTA**: Infinite logo/result marquee (`marquee`) leading into a decisive action block (*"See Where Your Business Stands. Then Move."*).

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH Swiss typography contrast scale, one-shot `IntersectionObserver` stagger reveals, citation pulse rules, JSON-LD proof schemas, and production Next.js architecture.

## 5. Verification Checklist
- [ ] Swiss Vermilion (`#ed0d00`) is strictly reserved for primary CTAs, active citation highlights, and critical markers — never diluted across decorative gradients.
- [ ] Text red uses AA-compliant `--color-primary-ink: #c91d12` on light surfaces.
- [ ] Every metric and index (`01`–`10`, `%`, week counters) uses monospace / `tabular-nums`.
- [ ] All entrances (`hero-card-rise`, `fade-up`, `cq-travel`, `marquee`) degrade cleanly under `@media (prefers-reduced-motion: reduce)`.
