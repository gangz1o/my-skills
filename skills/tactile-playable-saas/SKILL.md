---
name: tactile-playable-saas
description: >-
  Ultra-restrained warm stone-paper B2B SaaS landing page centered on a real, interactive
  "playable" in-browser mini-app sandbox (autopilot demo with instant human takeover, flat-to-pill
  glass nav, dotted-paper agent bar, keyboard Kanban — distilled from ayinbox.com & Cursor
  restraint). Auto-use when building marketing sites for B2B SaaS, email/CRM, workflow,
  or productivity tools where visitors should interact with a live product sandbox in the hero.
  Do not use for back-office admin panels themselves (use craft-admin-workspace) or playful
  consumer brands (use playful-sticker-editorial).
---

# Tactile Playable SaaS Landing Page

Build a calm, tactile, zero-framework-bloat B2B SaaS website structured around **real play**: warm stone-paper surfaces, near-square flat hairline containers, regular-weight restraint, a scroll-morphing floating glass pill header, and a **hero product window that auto-plays until the visitor touches it — then hands over full live control**.

## Core Aesthetic Philosophy

1. **Cursor-style tactile restraint**: Warm stone-paper canvas (`#f8f6f2`), crisp white elevated panels (`#fff`), muted flat warm-grey boxes (`#f2efe9`) with `1px` warm hairlines (`#e6e1d8`) and nearly square corners (`4px–10px` on product stages, never overly bubbly).
2. **Warm charcoal ink + single ember accent**: Deep espresso-charcoal ink (`#1b1915`, never `#000`), paired with one high-energy ember orange (`#ef5a24`) and warm-brown tinted window shadows (`rgb(43 31 18 / 0.36)`).
3. **Playable Hero Sandbox (Auto-Demo → Instant Human Takeover)**: Do not ship a static screenshot or passive video. Build a miniature working in-memory app in the Hero (e.g., inbox + AI draft + calendar booking + pipeline sync). While untouched, a virtual pointer loops through a real end-to-end flow; the instant the user triggers `pointerdown`, `keydown`, `wheel`, `touchstart`, or `focusin`, permanently stop the autopilot and let them click, type, and drag for real.
4. **Progressive enhancement**: Ship complete, readable static HTML of the product window so it remains a crisp picture even with JS disabled or `prefers-reduced-motion: reduce`.
5. **Agent-first touches**: Pair the calm UI with a dotted-paper technical panel (`radial-gradient` dots + `Geist Mono` labels) and a dark high-contrast *"Give this to your agent"* copy bar.

---

## 1. Design Tokens (`:root`)

```css
:root {
  /* Warm Stone Paper & Espresso Ink */
  --page: #f8f6f2;
  --panel: #ffffff;
  --box: #f2efe9;
  --box-line: #e6e1d8;
  --soft: #f6f4f0;
  --soft-2: #ece9e2;
  --soft-3: #dbd7cd;
  --ink: #1b1915;
  --ink-2: #5e5a51;
  --quiet: #8a857b;
  --faint: #aaa59a;
  --line: #e6e2da;
  --line-2: #f0ede7;
  --act-hover: #34312b;

  /* Single Ember Accent */
  --focus: #f0652f;
  --brand: #ef5a24;
  --brand-ink: #c2410c;
  --brand-wash: #fff1ea;
  --brand-line: #ffd3bf;

  /* 6-Hue Semantic Status Badge System (for real app realism) */
  --g-tx: #0f6b3e; --g-bg: #e9f7ee; --g-dot: #1a9558; /* Interested / Positive */
  --a-tx: #8a4b08; --a-bg: #fff4e0;                   /* Pending / Warmup */
  --w-tx: #b54708; --w-bg: #fff3ea;                   /* Attention */
  --v-tx: #5b2db8; --v-bg: #f3efff;                   /* AI / Draft */
  --t-tx: #0f6b66; --t-bg: #e3f5f3; --t-dot: #14a39a; /* Booked / Synced */
  --s-tx: #5e5a51; --s-bg: #f1eee8;                   /* Neutral */

  /* Typography */
  --f-sans: "Geist", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --f-mono: "Geist Mono", ui-monospace, "SF Mono", Menlo, monospace;

  /* Layout & Warm-Tinted Window Elevation */
  --wrap: 1240px;
  --gutter: max(16px, env(safe-area-inset-left, 0px));
  --ease: cubic-bezier(0.2, 0.7, 0.2, 1);
  --shadow-window:
    0 30px 60px -28px rgb(43 31 18 / 0.36),
    0 10px 22px -12px rgb(43 31 18 / 0.18),
    0 0 0 1px rgb(43 31 18 / 0.05);
}

::selection { background-color: rgb(239 90 36 / 0.2); }
:focus-visible { outline: 2px solid var(--focus); outline-offset: 3px; border-radius: 6px; }
```

---

## 2. Signature Components & CSS Mechanics

### A. Flat-to-Floating-Pill Morphing Header
Starts full-width and transparent at `scrollY === 0`, then contracts smoothly into a frosted floating capsule (`max-width: 1060px`) on scroll:

```css
.top {
  position: sticky;
  top: 0;
  z-index: 30;
  padding: 0 var(--gutter);
  height: 68px;
  display: flex;
  align-items: center;
}
.top .bar {
  width: 100%;
  max-width: var(--wrap);
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 28px;
  height: 52px;
  padding: 0 4px;
  border: 1px solid transparent;
  border-radius: 999px;
  transition:
    max-width 0.35s var(--ease),
    padding 0.35s var(--ease),
    background 0.25s ease,
    border-color 0.25s ease,
    box-shadow 0.25s ease;
}
.top.scrolled .bar {
  max-width: 1060px;
  padding: 0 8px 0 18px;
  background: color-mix(in srgb, var(--panel) 84%, transparent);
  -webkit-backdrop-filter: saturate(1.4) blur(14px);
  backdrop-filter: saturate(1.4) blur(14px);
  border-color: var(--line);
  box-shadow: 0 10px 30px -18px rgb(43 31 18 / 0.35);
}
```

### B. Dotted-Paper Technical / Agent Panel
Use subtle tactile dot-grid paper for architectural diagrams, data-flow brains, or CLI/MCP agent sections:

```css
.dotted-panel {
  background-color: var(--box);
  background-image: radial-gradient(rgb(27 25 21 / 0.1) 1px, transparent 1.2px);
  background-size: 16px 16px;
  border: 1px solid var(--box-line);
  border-radius: 12px;
}
```

### C. Big Product Window Framed on a Painted Landscape Stage
Place the interactive app window (`--shadow-window`, `background: var(--panel)`) centered inside a crisp, near-square framed stage (`.stage { border-radius: 4px; height: 672px; overflow: hidden; }`) backed by a soft atmospheric painted landscape or warm gradient backdrop.

---

## 3. Interactive Sandbox Engineering Patterns (Vanilla JS)

### Pattern 1: Autopilot-to-Human Instant Handoff
```js
let demoStopped = false;
let demoActing = false;

// Screen readers announce real user actions, but stay silent during autopilot demo
const say = (text) => {
  if (demoActing) return;
  liveRegion.textContent = '';
  setTimeout(() => { liveRegion.textContent = text; }, 40);
};

// Stop autopilot permanently on any human interaction with the sandbox
['pointerdown', 'keydown', 'wheel', 'touchstart', 'focusin'].forEach((type) => {
  appEl.addEventListener(type, () => {
    if (!demoActing) {
      demoStopped = true;
      pointerEl.hidden = true;
    }
  }, { passive: true, capture: true });
});
```

### Pattern 2: Unified In-Memory State Across Multiple Mini-App Views
When the visitor completes one action inside the hero sandbox (e.g., sends a reply or books a slot), update **all** adjacent views in the same window (thread, calendar grid, pipeline board, summary counter) and pulse changed metrics with a `bump` reflow micro-animation (`el.classList.remove('bump'); void el.offsetWidth; el.classList.add('bump');`).

### Pattern 3: Dual-Source "Brain" Node Diagram (`.bstage`)
Arrange a 3-column CSS Grid (`minmax(0, 320px) minmax(0, 1fr) minmax(0, 320px)`):
- Left column: inputs about the customer/context.
- Right column: inputs about your product/rules.
- Center: AI processor + live typed output below.
Hovering or focusing any source pill displays a crisp one-line explanation of what real data that source contributes.

### Pattern 4: Accessible Drag-and-Drop + Arrow-Key Mini Kanban (`board.js`)
Let visitors drag deal/task cards across columns **or** move them with keyboard arrow keys, dynamically recomputing column counts and dollar/metric totals in real time while announcing moves to an `aria-live="polite"` region.

---

## 4. Recommended Page Narrative Arc

1. **Flat → Floating Pill Header** + concise top announcement pill.
2. **Hero**: Crisp verb-first headline (*"Enter your website. Get demos in your calendar."*), single-line subcopy, primary CTA, and the **Playable Multi-View Product Window** on a painted backdrop.
3. **3-Step Core Loop** (one sentence per step, zero fluff).
4. **36-Second Live Flow / Brain Diagram** (show *how* the AI uses real context, not magic).
5. **Interactive Secondary Mini-Demos** (e.g., interactive warmup/ramp chart with `setPointerCapture` scrubbing, draggable mini Kanban board).
6. **Dark "Give This to Your Agent" Bar**: High-contrast charcoal strip with copyable CLI/MCP/prompt snippet.
7. **Transparent Pricing + Clean FAQ + Grounded Footer**.

## 5. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH typography scale & Zero-CLS loading, full 9-keyframe tactile motion library, `setPointerCapture` chart scrubbing, accessible keyboard Kanban state machine, and zero-bloat project directory architecture.

## 6. Verification Checklist
- [ ] Warm paper `#f8f6f2` + charcoal `#1b1915` + warm-brown shadows verified (no pure `#000` or generic blue/purple AI gradients).
- [ ] Header transitions cleanly from full-width flat bar to `1060px` frosted glass pill on scroll.
- [ ] Hero sandbox auto-plays cleanly, stops immediately on first human touch/key/wheel, and remains genuinely usable across multiple tabs/views.
- [ ] Zero heavy animation frameworks; page remains legible and intact with `prefers-reduced-motion: reduce` and without JS.
