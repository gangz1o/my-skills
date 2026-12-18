# Design System & CSS Engineering Reference

Distilled from the semantic, zero-Tailwind CSS architecture of `freefall.run`. Copy and adapt the tokens to your product's brand metaphor while preserving the structural math, elevation layering, typography rhythm, and modern CSS techniques.

---

## 1. Semantic Design Tokens (`:root`)

Key principles:
- **Warm paper canvas** (`#fcfbf8`) + **deep tinted ink** (`#071a31`) instead of stark `#fff` / `#000`.
- **3-layer hue-tinted elevation shadows** (`#5f6d77` cool slate-blue tint) instead of heavy black drop-shadows.
- **Hardware-like `0.5px` window/glass borders** combining an inner highlight (`inset 0 0 0 1px`) and hairline outer stroke (`0 0 0 .5px`).
- **Fluid spacing tokens** that step down cleanly at `1279px` and `767px`.

```css
:root {
  color-scheme: light;

  /* 1. Warm Paper Surfaces & Tinted Ink */
  --bg: #fcfbf8;           /* Warm off-white page canvas */
  --surface: #ffffff;      /* Elevated card surface */
  --panel: #f5f3ee;        /* Recessed subtle panel / code chip */
  --ink: #071a31;          /* Primary deep navy ink (never pure #000) */
  --ink-2: #3d464e;        /* Secondary body ink */
  --muted: #5f6d77;        /* Lede / caption / inactive controls */
  --faint: #93a0aa;        /* Metadata / timestamps */

  /* 2. Hairlines & Architectural Dots */
  --line: #071a311a;       /* 10% ink hairline border */
  --line-2: #071a3129;     /* 16% ink emphasized divider */
  --line-strong: #c6ccd2;
  --dot: #071a31;          /* Registration dots at section corners */

  /* 3. Brand Accent & Domain Status Palette (adapt per product) */
  --link: #1e5ea7;
  --focus: #1e5ea7;
  --accent: #ff6233;       /* Primary vibrant accent */
  --accent-hi: #ff8f61;
  --accent-lo: #e34a1c;
  --accent-text: #b83e12;  /* AA-accessible accent text on light bg */
  --accent-wash: #fff0e9;

  /* Semantic states */
  --hold: #f2a600;         /* Amber / paused / waiting confirmation */
  --hold-text: #8f5300;
  --landed: #1fa971;       /* Green / completed */
  --ok-text: #17804f;
  --cutaway: #e3365a;      /* Crimson / error / emergency stop */

  /* Atmospheric gradient stops (Sky -> Dusk) */
  --sky-200: #c1defe;
  --sky-100: #edf5ff;
  --alt-1: #8db3ec;
  --alt-2: #c9d3ea;
  --alt-3: #f6c9a8;
  --alt-4: #f4a27c;

  /* Contrast Anchors (Primary Button & Dark Footer) */
  --primary: #071a31;
  --primary-hover: #0e396a;
  --on-primary: #fcfbf8;
  --night-ink: #fcfbf8;
  --night-ink-2: #fcfbf8b8;

  /* 4. Multi-Layer Tinted Shadows */
  --sh-sm: 0 4px 5px #5f6d770a, 0 6px 10px #5f6d770d;
  --sh-md: 0 4px 5px #5f6d770a, 0 4px 10px #5f6d7708, 0 10px 20px #5f6d770d;
  --sh-lg: 0 4px 5px #5f6d770a, 0 8px 15px #5f6d7708, 0 15px 30px #5f6d770f;
  --sh-2xl: 0 4px 5px #5f6d770a, 0 10px 15px #5f6d770a, 0 40px 50px #5f6d771a;
  --sh-active: 0 20px 48px -12px #0c385729;

  /* Precision 0.5px Hardware / Glass / OS Window Shadows */
  --sh-fragment: 0 0 0 .5px #00000017, 0 3px 6px -2px #00000005, 0 1px 1px #0000000a;
  --sh-glass: inset 0 0 0 1px #fffc, 0 0 0 .5px #0a0a0a33, 0 20px 25px -5px #0000001a, 0 8px 10px -6px #0000001a;
  --sh-win: 0 0 0 .5px #00000038, 0 1px 2px #00000014, 0 22px 44px -14px #10182857;

  /* 5. Typography System */
  --font-sans: var(--nf-geist), system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-serif: var(--nf-newsreader), Georgia, "Times New Roman", serif;
  --font-mono: var(--nf-geist-mono), ui-monospace, SFMono-Regular, Menlo, monospace;
  --font-mac: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", "Segoe UI", Roboto, Arial, sans-serif;

  /* 6. Radius Ladder */
  --r-xs: 8px;
  --r-sm: 12px;
  --r-md: 16px;
  --r-lg: 24px;
  --r-xl: 32px;
  --r-2xl: 40px;

  /* 7. Layout Rhythm */
  --edge: 24px;
  --section-y: 120px;
  --pad-x: 96px;
  --head-gap: 64px;

  /* 8. Motion Easing */
  --ease-out: cubic-bezier(.22, 1, .36, 1);
  --ease-std: cubic-bezier(.4, 0, .2, 1);
}

@media (max-width: 1279px) {
  :root {
    --section-y: 96px;
    --pad-x: 40px;
  }
}

@media (max-width: 767px) {
  :root {
    --edge: 8px;
    --section-y: 64px;
    --pad-x: 16px;
    --head-gap: 40px;
  }
}
```

---

## 2. Editorial Typography Architecture & Zero-CLS Loading

Never default to bare `system-ui` for the marketing site itself. Distinguish the page through **4 deliberate typographic roles** and **Variable Font intermediate weights (`400 / 500 / 550 / 600 / 650`)**:

| Role | Token | Default Pairing (EN) | Recommended Pairing (ZH / Bilingual) | Exact Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Display & UI Sans** | `--font-sans` | `Geist` (Variable `100–900`) | `Geist` + `HarmonyOS Sans SC` / `MiSans` / `Noto Sans SC` | Headings (`500`, tight negative tracking), body (`400`), nav & pills (`500`), sub-headers (`550`–`650`) |
| **Editorial Serif** | `--font-serif` | `Newsreader` (Variable `200–800`) | `Newsreader` + `Noto Serif SC` / `Source Han Serif SC` | Used **sparingly** (2–4 moments): human story pull-quotes, editorial callouts, poetic sub-lines |
| **Telemetry & Code Mono** | `--font-mono` | `Geist Mono` (Variable `100–900`) | `Geist Mono` / `JetBrains Mono` | Not only `<pre>/<code>`: GitHub star counts, step counters (`1 of 5`), timers, latency tags (`0.9 s`), `<kbd>` keys |
| **Diegetic Mockup UI** | `--font-mac`, `--font-gm` | `SF Pro Text` (macOS chrome) + `Roboto` (Gmail/YouTube) | Same native OS fonts | Strictly **inside** simulated OS/app windows so the brain visually separates the brand site from the live screen |

### Next.js `next/font` Zero-CLS Setup Pattern
Using `next/font/google` automatically self-hosts WOFF2 unicode-range subsets and computes `ascent-override`, `descent-override`, and `size-adjust` fallback metrics so font swap causes **zero layout shift**:

```ts
import { Geist, Geist_Mono, Newsreader, Roboto } from 'next/font/google';

export const geist = Geist({ subsets: ['latin'], variable: '--nf-geist', display: 'swap' });
export const geistMono = Geist_Mono({ subsets: ['latin'], variable: '--nf-geist-mono', display: 'swap' });
export const newsreader = Newsreader({ subsets: ['latin'], variable: '--nf-newsreader', display: 'swap' });
export const roboto = Roboto({ subsets: ['latin'], weight: ['400', '500', '700'], variable: '--nf-roboto', display: 'swap' });
```

### Base Reset & Fluid Type Scale

```css
*, :before, :after { box-sizing: border-box; }
html {
  -webkit-text-size-adjust: 100%;
  scroll-behavior: smooth;
  scroll-padding-top: 80px;
}
body {
  background: var(--bg);
  color: var(--ink);
  font: 400 16px/1.5 var(--font-sans);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
  margin: 0;
  overflow-x: clip; /* Prefer clip over hidden so position:sticky works! */
}

h1, h2, h3, h4 {
  font-family: var(--font-sans);
  color: var(--ink);
  text-wrap: balance; /* Prevents awkward single-word orphans */
  margin: 0;
  font-weight: 500;   /* Medium 500 looks far more refined than 700/800 bold */
}

.overline {
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--ink);
  font-size: 12px;
  font-weight: 600;
  line-height: 1;
}

.h1 { letter-spacing: -.045em; font-size: clamp(44px, 30px + 2.9vw, 72px); line-height: 1.04; }
.h2 { letter-spacing: -.03em;  font-size: clamp(32px, 26.06px + 1.524vw, 48px); line-height: 1.1; }
.h3 { letter-spacing: -.025em; font-size: clamp(26px, 21px + .9vw, 36px); line-height: 1.12; }
.lede { color: var(--muted); max-width: 560px; font-size: clamp(16px, 15px + .3vw, 19px); line-height: 1.55; }

/* Pull-quotes / human lines use the editorial serif */
.editorial-quote {
  font-family: var(--font-serif);
  letter-spacing: -.01em;
  font-size: 24px;
  font-weight: 500;
  line-height: 1.22;
}

/* Data axes & live numbers must not jitter */
.chart-axis,
.telemetry-num {
  font-variant-numeric: tabular-nums;
}

:focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }
```

---

## 3. Progressive Apple Squircle Corners

Use continuous-curvature super-ellipses on large hero, stage, and footer cards, falling back cleanly to `border-radius`:

```css
.sq {
  border-radius: var(--r);
}
@supports (corner-shape: squircle) {
  .sq {
    corner-shape: squircle;
    border-radius: calc(var(--r) * 1.6);
  }
}
```

---

## 4. Blueprint Architectural Frame & Registration Dots

Creates Swiss-editorial structure across sections without heavy boxes:

```css
.frame {
  width: min(1392px, 100% - 2 * var(--edge));
  margin-inline: auto;
  border-inline: 1px solid var(--line);
}

.fs {
  border-bottom: 1px solid var(--line);
  padding: var(--section-y) var(--pad-x);
  position: relative;
}

/* 8px circular registration dots sitting precisely on border intersections */
.fs:before,
.fs:after {
  content: "";
  background: var(--dot);
  z-index: 2;
  border-radius: 50%;
  width: 8px;
  height: 8px;
  position: absolute;
  bottom: -4.5px;
}
.fs:before { left: -4.5px; }
.fs:after  { right: -4.5px; }

.fs-first { border-top: 1px solid var(--line); }
/* Optional top corner dots via <i class="dt l"> / <i class="dt r"> */
.dt {
  background: var(--dot);
  z-index: 2;
  border-radius: 50%;
  width: 8px;
  height: 8px;
  position: absolute;
  top: -4.5px;
}
.dt.l { left: -4.5px; }
.dt.r { right: -4.5px; }
```

---

## 5. Atmospheric Multi-Radial Stage Backgrounds

Instead of flat gray cards or harsh neon linear gradients, layer **2–3 soft radial glow anchors over a subtle pastel diagonal base** (or blend a photographic sky backdrop softly into `--bg` at the top edge):

```css
/* Hero Card with Photography Blended into Warm Canvas */
.hero-card {
  --r: var(--r-2xl);
  isolation: isolate;
  width: min(1392px, 100% - 2 * var(--edge));
  background:
    linear-gradient(#fcfbf86b 0%, #fcfbf81f 34%, #fcfbf800 55%),
    url(/assets/sky.webp) 50% 82% / cover no-repeat,
    #c9d6f2;
  margin-inline: auto;
  padding: 112px 24px 48px;
  position: relative;
  overflow: hidden;
}

/* Pure-CSS Atmospheric Stage (for Mascot / Demo Container) */
.atmosphere-stage {
  --r: var(--r-2xl);
  isolation: isolate;
  background:
    radial-gradient(55% 45% at 50% 54%, #ffffffbf, #fff0 70%),
    radial-gradient(80% 70% at 100% 100%, #f4a27c8c, #0000 70%),
    radial-gradient(70% 60% at 0 0, #8db3ecb3, #0000 70%),
    linear-gradient(165deg, #c9d3ea, #ece6ee 55%, #f6d3be);
  position: relative;
  overflow: hidden;
}
```

---

## 6. Pill Buttons & Sticky Nav Elevation

```css
.nav {
  position: sticky;
  top: env(safe-area-inset-top, 0px);
  z-index: 60;
  background: var(--bg);
  transition: box-shadow .2s var(--ease-std);
}
.nav.is-scrolled { box-shadow: var(--sh-sm); }

.btn {
  min-height: 48px;
  font: 500 16px/1 var(--font-sans);
  white-space: nowrap;
  cursor: pointer;
  border: 1px solid transparent;
  border-radius: 999px;
  display: inline-flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding: 0 22px;
  text-decoration: none;
  transition: background-color .15s var(--ease-std), border-color .15s var(--ease-std), color .15s var(--ease-std);
}
.btn-primary { background: var(--primary); color: var(--on-primary); border-color: #00000026; }
.btn-primary:hover { background: var(--primary-hover); }
.btn-line { color: var(--ink); border-color: var(--ink); background: transparent; }
.btn-line:hover { background: #071a310d; }
.btn .count {
  font: 500 13px/1 var(--font-mono);
  color: var(--muted);
  border-left: 1px solid var(--line-2);
  padding-left: 10px;
}
```

---

## 7. Complete Micro-Animation Keyframe Library

All motion runs on GPU-composited properties (`transform`, `opacity`, `stroke-dashoffset`):

```css
@keyframes breathe  { 50% { transform: translateY(-6px) scale(1.02); } }
@keyframes dsfloat  { 50% { transform: translateY(-2.2%); } }
@keyframes dsglow   { 50% { opacity: .75; transform: translate(-50%) scale(.86); } }
@keyframes dsring   { 0% { opacity: .9; transform: scale(.9); } to { opacity: 0; transform: scale(2.1); } }
@keyframes dsrip    { 0% { opacity: 1; transform: scale(.3); } to { opacity: 0; transform: scale(1.9); } }
@keyframes dsburst  {
  0%  { opacity: 0; transform: rotate(var(--a)) translateY(-200%) scaleY(.4); }
  35% { opacity: 1; }
  to  { opacity: 0; transform: rotate(var(--a)) translateY(-430%) scaleY(1); }
}
@keyframes dsshake  {
  20% { transform: translate(-2.4%); }
  40% { transform: translate(2.4%); }
  60% { transform: translate(-1.4%); }
  80% { transform: translate(1%); }
}
@keyframes dspath   { 0% { stroke-dashoffset: 100px; } to { stroke-dashoffset: 0; } }
@keyframes blink    { 50% { opacity: 0; } }
@keyframes bump     { 40% { transform: scale(1.12); } }
@keyframes wave     { 0%, to { transform: scaleY(.45); } 50% { transform: scaleY(1); } }
@keyframes ring     { 0% { opacity: .9; transform: scale(.6); } to { opacity: 0; transform: scale(1.5); } }
@keyframes ping     { 0% { opacity: .9; transform: scale(.3); } to { opacity: 0; transform: scale(1.25); } }
@keyframes draw     { to { stroke-dashoffset: 0; } }
@keyframes sweep    { 0% { opacity: 1; transform: skew(-20deg) translate(0); } to { opacity: 1; transform: skew(-20deg) translate(650%); } }
```

---

## 8. Performance & Reduced-Motion Overrides

```css
/* Native off-screen layout/paint virtualization for heavy landing pages */
main .fs:not(.trust),
main .stories {
  content-visibility: auto;
  contain-intrinsic-size: auto 900px;
}

/* Global reduced-motion kill switch */
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, :before, :after {
    transition-duration: .01ms !important;
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```
