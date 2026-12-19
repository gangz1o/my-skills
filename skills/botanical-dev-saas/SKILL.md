---
name: botanical-dev-saas
description: >-
  Fresh, high-trust developer tool and technical SaaS landing page using deep forest-green ink
  and mint-paper surfaces instead of generic dark-mode neon (Plus Jakarta Sans + Inter + Geist
  Mono, CSS @property timeline clocks, cross-fading mega-menus, live vertical signal feeds,
  dual "For agents / For engineers" tracks — distilled from ayhire.com). Auto-use when building
  websites for dev tools, AI coding/recruiting/code-analysis platforms, CLI/MCP/API infrastructure,
  or technical B2B products. Do not use for consumer desktop apps (use craft-editorial-landing)
  or high-ticket agencies (use swiss-authority-agency).
---

# Botanical Developer SaaS Landing Page

Break away from generic dark-mode-purple developer sites with a **crisp botanical palette** — replacing harsh black with **deep forest-pine ink (`#13261b`)**, pure white paper (`#fff`), cool mint surfaces (`#eaf8ef` / `#d9f1e2`), and rich emerald primary actions (`#15834d`) — paired with `Plus Jakarta Sans + Inter + Geist Mono` and modern zero-JS CSS state animations.

## Core Aesthetic Philosophy

1. **Deep forest ink, never `#000`**: Derive the entire grayscale/border hierarchy from `#13261b` with exact alpha stops (`#13261b`, `bd`, `a8`, `4d`, `1a`, `29`). Even neutral borders and muted captions subtly harmonize with the emerald brand hue.
2. **Mint architectural zoning**: Alternate pure `#fff` sections with soft mint bands (`--surface: #eaf8ef`, `--surface-2: #d9f1e2`) and subtle botanical mesh gradients (`--g0: #e1f2e7` → `--g1: #c6edd4`).
3. **Dual-Track Developer + AI Agent Narrative**: Modern dev tools serve both humans and coding agents. Dedicate parallel, concrete sections to **"For agents"** (MCP server config, CLI snippets, JSON outputs) and **"For engineers"** (interactive self-check / live preview), showing real artifacts instead of abstract claims.
4. **Zero-JS CSS `@property` Clock Choreography**: Animate registered CSS custom properties (`@property --clock-t { syntax: "<number>"; inherits: true; }`) so complex multi-part visual demos stay synchronized on the compositor thread without JS timers.

---

## 1. Design Tokens (`:root`)

```css
:root {
  /* Forest-Ink Hierarchy (Replaces Generic Grayscale) */
  --ink: #13261b;          /* Primary headings & dark accents */
  --ink-2: #13261bbd;      /* 74% — Body copy */
  --ink-3: #13261ba8;      /* 66% — Captions / secondary labels */
  --ink-4: #13261b4d;      /* 30% — Placeholders / subtle ticks */
  --line: #13261b1a;       /* 10% — Standard hairline border */
  --line-2: #13261b29;     /* 16% — Emphasized divider / button outline */

  /* Paper & Mint Surfaces */
  --paper: #ffffff;
  --surface: #eaf8ef;      /* Soft mint card / section tint */
  --surface-2: #d9f1e2;    /* Deeper mint hover / highlight surface */
  --g0: #e1f2e7;           /* Soft botanical gradient start */
  --g1: #c6edd4;           /* Soft botanical gradient end */

  /* Emerald Brand Actions */
  --brand: #15834d;        /* Primary button / active badge */
  --brand-hover: #116e40;
  --brand-deep: #0d5232;
  --accent: #116e40;
  --accent-soft: #8eddad;  /* Glow / highlight pill */
  --accent-wash: #2bb67329;

  /* Typography */
  --font-display: var(--font-jakarta), system-ui, sans-serif;
  --font-sans: var(--font-inter), system-ui, sans-serif;
  --font-mono: var(--font-geist-mono), ui-monospace, SFMono-Regular, monospace;

  /* Motion */
  --ease: cubic-bezier(.4, 0, .2, 1);
}
```

### Next.js Font Setup
```ts
import { Plus_Jakarta_Sans, Inter, Geist_Mono } from 'next/font/google';

export const jakarta = Plus_Jakarta_Sans({ subsets: ['latin'], variable: '--font-jakarta', display: 'swap' });
export const inter = Inter({ subsets: ['latin'], variable: '--font-inter', display: 'swap' });
export const geistMono = Geist_Mono({ subsets: ['latin'], variable: '--font-geist-mono', display: 'swap' });
```

---

## 2. Signature CSS & Component Patterns

### A. Pure-CSS `@property` Timeline Clock
Register numeric custom properties with `inherits: true` on a parent stage so child elements can compute synchronized opacity/translate/progress from a single shared `@keyframes` clock:

```css
@property --stage-t {
  syntax: "<number>";
  inherits: true;
  initial-value: 0;
}

@keyframes stageClock {
  0%   { --stage-t: 0; }
  100% { --stage-t: 1; }
}

.sync-stage {
  container-type: inline-size;
  animation: stageClock 12s linear infinite;
}
```

### B. Cross-Fading Full-Bleed Mega-Menu Sheet
When a developer SaaS has multiple workflows (Watch, Engage, Agents, Integrations), use a silky 2-layer cross-fading mega-menu with `overscroll-behavior: contain` so scrolling the dropdown never leaks to the page behind it:

```css
.mega-sheet {
  position: absolute;
  top: calc(100% + 1px);
  left: 0;
  right: 0;
  max-height: calc(100dvh - 100% - 1px);
  overflow-y: auto;
  overscroll-behavior: contain;
  background: var(--paper);
  border-bottom: 1px solid var(--line);
  animation: megaSheet .18s var(--ease) both;
}
.mega-layer.is-top   { z-index: 1; animation: megaIn  .16s var(--ease) both; }
.mega-layer.is-under {             animation: megaOut .16s var(--ease) both; }

@keyframes megaSheet { 0% { opacity: 0; transform: translateY(-4px); } to { opacity: 1; transform: none; } }
@keyframes megaIn    { 0% { opacity: 0; } to { opacity: 1; } }
@keyframes megaOut   { 0% { opacity: 1; } to { opacity: 0; } }
```

### C. Seamless Vertical Live Activity Feed + Horizontal Integration Marquee
Duplicate the list items once (`aria-hidden="true"` on the second copy) and translate exactly `-50%` for butter-smooth infinite loops with top/bottom gradient edge masks:

```css
.feed-window {
  overflow: hidden;
  mask-image: linear-gradient(to bottom, transparent, #000 14%, #000 86%, transparent);
}
.feed-track {
  display: flex;
  flex-direction: column;
  gap: 10px;
  animation: feed 26s linear infinite;
}
.feed-window:hover .feed-track { animation-play-state: paused; }

@keyframes feed { to { transform: translateY(-50%); } }
@keyframes mq   { to { transform: translateX(-50%); } }
```

---

## 3. Recommended Page Narrative Arc

1. **Clean Nav + Cross-Fading Mega-Menu**: Product pillars, Docs/MCP, Pricing, Primary Emerald CTA.
2. **Hero**: Direct evidence-first headline (*"Hire engineers from the work they shipped."*), single-input or instant-try prompt bar, and a `cqw`-responsive live evidence preview showing real GitHub commits / PRs / signals in `Geist Mono`.
3. **Capability Grid**: Mint-surface bento cards explaining core modules (*Read → Watch → Engage*).
4. **Live Signal Feed Section**: Vertical scrolling signal cards showing real-time triggers with emerald pulsing status dots (`breathe` keyframe).
5. **Dual Audience Tracks**:
   - **For agents**: Terminal card showing exact `claude mcp add` / CLI integration with one-click copy.
   - **For engineers / end-users**: Self-service preview showing transparency and trust.
6. **Zero-Friction Integrations Strip**: *"Works with the tools you already use. Nothing new to learn."* + horizontal `mq` marquee.
7. **Direct Try-It CTA Band**: Mint gradient band (`--g0` → `--g1`) echoing the hero headline.

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH `Plus Jakarta Sans` + `Inter` + `Geist Mono` type scale, synchronized `@property` CSS clock recipes, Mega-Menu hover-intent & keyboard focus management, and production Next.js architecture.

## 5. Verification Checklist
- [ ] All grays and hairlines derive from forest ink `#13261b` with alpha transparency (zero cold generic Tailwind gray clashes).
- [ ] `Plus Jakarta Sans` (display) + `Inter` (body) + `Geist Mono` (code/metrics/timestamps) properly paired.
- [ ] Vertical `feed` and horizontal `mq` tracks pause on hover and stop under `prefers-reduced-motion: reduce`.
- [ ] Mega-menu supports keyboard `Escape`, click-outside close, and `overscroll-behavior: contain`.
