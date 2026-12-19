---
name: playful-sticker-editorial
description: >-
  Vibrant, playful editorial landing page with pastel card blocks, tilted sticker layouts,
  spring overshoot physics, split-character headlines, and pure-CSS atan2/tan proportional
  motion stages (Archivo + Figtree — distilled from aylistcle.com). Auto-use when building
  landing pages for creator tools, social/growth platforms, consumer web apps, or modern brands
  seeking joyful, colorful personality without looking childish. Do not use for serious enterprise
  agencies (use swiss-authority-agency) or technical developer tools (use botanical-dev-saas).
---

# Playful Sticker-Editorial Landing Page

Build an energetic, high-craft editorial website that stands out from sterile SaaS templates using **bold condensed display typography (`Archivo`)**, **friendly geometric body type (`Figtree`)**, **soft pastel card blocks**, **slightly tilted sticker geometry (`--rot`)**, **spring overshoot physics**, and **pure-CSS trigonometric responsive motion stages (`atan2` + `tan`)**.

## Core Aesthetic Philosophy

1. **Pastel surfaces + crisp ink + electric accents**: Keep typography razor-sharp (`#111` ink + `#5e5e66` secondary) on bright white (`#fff`) and light mist (`#f3f3f6`), then punctuate sections with generous pastel containers — ice blue (`#dce6fb`), lilac (`#f1eafb`), butter yellow (`#fbf7cf`), and warm peach (`#f8dccb`) — anchored by electric cobalt (`#2449f0`), marigold (`#f9d84a`), and tangerine (`#f06a3b`).
2. **Tactile print-zine geometry**: Give stacked showcase cards deliberate, slight physical tilt (`-2deg`, `1.5deg`, `-1.5deg`) and staggered horizontal offsets (`margin-left: 16%`, `margin-right: 16%`) so the page feels hand-composed like a modern editorial magazine.
3. **Spring physics with real overshoot**: Pair a silky deceleration curve (`--out: cubic-bezier(.16, 1, .3, 1)`) for entrances with a joyful spring overshoot curve (`--spring: cubic-bezier(.34, 1.45, .64, 1)`) for interactive pills, cards, and hover snaps.
4. **Pure-CSS proportional motion stages**: Scale fixed-canvas animated product illustrations (`dw × dh`) smoothly to any viewport width using modern CSS `atan2()` + `tan()` container math — zero JS `ResizeObserver` required.

---

## 1. Design Tokens (`:root`)

```css
:root {
  /* Core Ink & Neutrals */
  --k: #111111;
  --ink2: #4a4a52;
  --g: #5e5e66;
  --mist: #f3f3f6;
  --rule: #e7e7ed;

  /* Electric Accents */
  --blue: #2449f0;
  --yel: #f9d84a;
  --org: #f06a3b;
  --lil: #a98bd8;

  /* Editorial Pastel Surfaces (2-step tint pairs) */
  --pb: #dce6fb;      /* Pastel Blue */
  --pb2: #afc3f5;
  --lilac: #f1eafb;   /* Pastel Lilac */
  --lilac2: #e2d4f6;
  --butter: #fbf7cf;  /* Pastel Butter */
  --peach: #f8dccb;   /* Pastel Peach */

  /* Typography */
  --fd: var(--font-archivo), "Arial Narrow", sans-serif;
  --fb: var(--font-figtree), ui-sans-serif, system-ui, sans-serif;

  /* Motion Curves (Note: --spring overshoots > 1.0!) */
  --ease: cubic-bezier(.2, .75, .2, 1);
  --spring: cubic-bezier(.34, 1.45, .64, 1);
  --out: cubic-bezier(.16, 1, .3, 1);

  /* Master Loop Duration for Choreographed CSS Scenes */
  --T: 10s;
}
```

### Next.js Font Setup
```ts
import { Archivo, Figtree } from 'next/font/google';

export const archivo = Archivo({ subsets: ['latin'], variable: '--font-archivo', display: 'swap' });
export const figtree = Figtree({ subsets: ['latin'], variable: '--font-figtree', display: 'swap' });
```

---

## 2. Signature CSS Engineering Techniques

### A. Pure-CSS `atan2()` + `tan()` Unitless Stage Scaling
When you author a fixed-pixel animated illustration or UI diorama (`--dw: 840; --dh: 364; --cap: 1.12;`) inside a container-query wrapper (`container-type: inline-size`), compute the exact unitless scale factor in **2 lines of pure CSS** without JavaScript:

```css
.mstage {
  container-type: inline-size;
  position: relative;
  overflow: hidden;
}

.mstage > .ab {
  --dw: 840;
  --dh: 364;
  --cap: 1.12;
  /* atan2(100cqw, dw * 1px) yields angle whose tangent equals (100cqw / dw) unitlessly! */
  --lpm-ang: atan2(100cqw, calc(var(--dw) * 1px));
  --s: min(tan(var(--lpm-ang)), var(--cap));

  width: calc(var(--dw) * 1px);
  height: calc(var(--dh) * 1px);
  transform-origin: 0 0;
  transform: translateX(calc((100cqw - var(--dw) * var(--s) * 1px) / 2)) scale(var(--s));
}
```
Why this beats manual media queries: one artboard automatically scales smoothly and centers horizontally at every container width while respecting `--cap` so it never balloons on ultrawide monitors.

### B. Staggered Tilted Sticker Card Stack (`--rot`)
Stack feature/benefit cards with gentle alternating rotations and horizontal offsets that straighten on hover/reveal:

```css
.bc {
  --rot: 0deg;
  isolation: isolate;
  min-height: 300px;
  border-radius: 26px;
  padding: 26px 26px 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  position: relative;
  overflow: hidden;
  transform: rotate(var(--rot));
  transition: transform 1.15s var(--out), opacity .7s ease;
}
.bc:hover {
  transform: rotate(0deg) translateY(-4px);
  transition-timing-function: var(--spring);
}
.bc:nth-child(1) { background: var(--peach); z-index: 1; --rot: -2deg;   margin-left: 16%; }
.bc:nth-child(2) { background: #e8eefc;      z-index: 2; --rot:  1.5deg; margin-right: 16%; }
.bc:nth-child(3) { background: var(--lilac); z-index: 3; --rot: -1.5deg; margin-left: 6%; }

@media (max-width: 767px) {
  .bc { grid-template-columns: 1fr; margin-inline: 0 !important; --rot: 0deg !important; }
}
```

### C. Split-Character Blur-Rise Editorial Headlines
Wrap each word in `.wd` (so lines never break mid-word) and each character in `.ch` with a staggered `--d` delay variable (`calc(var(--i) * 18ms)`), keeping the original full string in `aria-label` on the heading for screen readers and SEO:

```css
.split .wd {
  white-space: nowrap;
  display: inline-block;
}
.split .ch {
  display: inline-block;
  opacity: 0;
  transform: translateY(0.35em);
  filter: blur(4px);
  transition:
    opacity .5s ease var(--d),
    transform .75s var(--out) var(--d),
    filter .5s ease var(--d);
}
.split.in .ch {
  opacity: 1;
  transform: none;
  filter: none;
}
```

### D. Choreographed Pure-CSS Loop Stages (`--T: 10s`)
Drive looping product mini-illustrations (cards swapping, badges pulsing, match lines lighting up, subtle sway) on one shared master CSS cycle `--T: 10s` so every sub-element stays permanently phase-locked without JS timers. Pause cleanly via `animation-play-state: paused` when scrolled off-screen or hovered.

---

## 3. Recommended Page Architecture

1. **Crisp Minimal Header**: Bold wordmark, 3–4 links, electric blue pill CTA (`--blue`).
2. **Hero**: Split-character `Archivo` H1, concise punchy lede, dual CTAs, and an `atan2`-scaled animated product diorama on a pastel blue (`--pb`) rounded stage.
3. **Why Now / Proof Strip**: Punchy visual stat or 3 pastel pills (`--pb`, `--butter`, `--lilac`).
4. **3-Step / 3-Way Staggered Tilted Sticker Stack**: Alternating peach/blue/lilac `.bc` cards with `--rot`.
5. **Interactive "How the Engine Works" Bento**: Choreographed `--T: 10s` CSS micro-illustrations in each card.
6. **Honest Pricing + Matching Proof + FAQ + Warm Final CTA**.

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH `Archivo` + `Figtree` type scale, accessible `SplitHeading` React helper, `--T: 10s` pure-CSS diorama choreography with off-screen pause observer, `atan2()` fallback, and Next.js project architecture.

## 5. Verification Checklist
- [ ] `Archivo` + `Figtree` loaded via `next/font` / WOFF2 (no default system fallback).
- [ ] Every split-character heading includes `aria-label` (with `aria-hidden="true"` on inner spans) so accessibility and copy-paste stay clean.
- [ ] Tilted cards reset `--rot: 0deg` and remove horizontal margins on `< 768px` mobile viewports.
- [ ] `@media (prefers-reduced-motion: reduce)` immediately shows `.split .ch` at full opacity/zero blur and pauses looping `--T` keyframes.
