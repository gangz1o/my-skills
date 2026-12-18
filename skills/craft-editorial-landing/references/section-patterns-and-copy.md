# Signature Section Patterns & Copywriting Playbook

Reusable component mechanics and narrative principles extracted from `freefall.run`.

---

## 1. 4-Step Horizontal Flex Accordion (`#how`)

On desktop (`>= 1280px`), 4 equal cards sit side by side (`flex: 1 1 0`). The active card smoothly expands to `flex-grow: 1.548`, elevates with `--sh-active`, and advances automatically every `5s` via the pause-aware rAF clock (pausing on hover/focus).

```css
.steps {
  height: 500px;
  margin-top: var(--head-gap);
  display: flex;
  gap: 24px;
}
.step {
  cursor: pointer;
  flex: 1 1 0;
  min-width: 0;
  position: relative;
  transition: flex-grow .5s ease-in-out;
}
.step.is-active {
  cursor: default;
  flex-grow: 1.548;
}
.step-in {
  background: var(--surface);
  border-radius: 28px;
  height: 100%;
  padding: 32px 28px 0;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
  transition: box-shadow .18s ease-out;
}
.step.is-active .step-in { box-shadow: var(--sh-active); }

/* Accessible full-card click area via button pseudo-element */
.step-btn {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  text-align: left;
  cursor: inherit;
  background: none;
  border: 0;
  margin: 0;
  padding: 0;
}
.step-btn:after {
  content: "";
  z-index: 3;
  position: absolute;
  inset: 0;
}
```

---

## 2. Mascot / Companion Scroll Drop-in & Multi-State Stage (`#companion`)

A signature brand stage that feels alive without 3D/WebGL overhead:
1. **Scroll-triggered entrance (`pre` → `flying` → `landed`)**:
   - Before entering viewport, add `.pre` (`transform: translate(-128%, -142%) rotate(-12deg) scale(.6)`).
   - On `IntersectionObserver` (`threshold: 0.35`), add `.flying`, wait **double `requestAnimationFrame`** so the browser commits the start frame, then remove `.pre`.
   - Meanwhile, an SVG dashed flight path (`.ds-path path`) animates `stroke-dashoffset: 100px -> 0` over `1.15s`.
   - After `1250ms`, add `.landed` (fades out the flight path, fades in ground shadow `.ds-glow` + caption pill, and enables auto-cycling across states).
2. **State-specific CSS micro-FX** driven solely by `data-s="idle|listening|thinking|pointing|paused|error|done"`:
   - `listening`: concentric pulsing `.ds-rings`
   - `thinking`: animated light sheen
   - `pointing`: click ripple `.ds-ripple`
   - `done`: radial burst lines `.ds-burst` + emerald ground glow
   - `paused`: amber ground glow
   - `error`: crimson ground glow + horizontal `.shake` keyframe (`void el.offsetWidth` to retrigger on repeated clicks)

```css
.drop-stage.pre .ds-fly { transform: translate(-128%, -142%) rotate(-12deg) scale(.6); }
.drop-stage.pre .ds-glow,
.drop-stage.pre .ds-cap { opacity: 0; }

.drop-stage.flying .ds-fly { transition: transform 1.15s cubic-bezier(.45, .05, .2, 1); }
.drop-stage.flying .ds-path path {
  opacity: .75;
  stroke-dashoffset: 0;
  animation: 1.15s ease-out both dspath;
}
.drop-stage.landed .ds-path path { opacity: 0; transition: opacity .6s; }
.drop-stage.landed .ds-glow,
.drop-stage.landed .ds-cap { transition: opacity .4s; }

/* Cross-fade preloaded WebP mascot poses with subtle scale-in */
.ds-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  transform: scale(.94);
  transition: opacity .45s var(--ease-std), transform .6s var(--ease-out);
}
.ds-img.on { opacity: 1; transform: none; }
```

---

## 3. 5-Slot Morphing Story Carousel (`#accessibility`)

No Swiper, no Embla, no external carousel library. Every card sits absolutely centered and morphs between 5 named geometric slots (`l2`, `l1`, `c`, `r1`, `r2`, plus hidden `h`) driven by 5 CSS custom properties (`--w`, `--h`, `--x`, `--rr`, `--pl`):

```css
.story {
  --w: 74px;
  --h: 205px;
  --x: 0px;
  --rr: 24px;
  --pl: 16px;
  position: absolute;
  top: 50%;
  left: 50%;
  width: var(--w);
  height: var(--h);
  border-radius: var(--rr);
  transform: translate(calc(-50% + var(--x)), -50%);
  background: #fff;
  cursor: pointer;
  overflow: hidden;
  box-shadow: 0 30px 60px -30px #28285a59;
  transition:
    transform .7s cubic-bezier(.65, 0, .35, 1),
    width .7s cubic-bezier(.65, 0, .35, 1),
    height .7s cubic-bezier(.65, 0, .35, 1),
    border-radius .7s,
    opacity .45s;
}

.story[data-slot="c"]  { --w: 760px; --h: 512px; --rr: 40px; --pl: 378px; z-index: 3; cursor: default; }
.story[data-slot="r1"] { --w: 104px; --h: 344px; --x:  456px; --rr: 28px; z-index: 2; }
.story[data-slot="l1"] { --w: 104px; --h: 344px; --x: -456px; --rr: 28px; z-index: 2; }
.story[data-slot="r2"] { --x:  569px; z-index: 1; }
.story[data-slot="l2"] { --x: -569px; z-index: 1; }
.story[data-slot="h"]  { opacity: 0; z-index: 0; pointer-events: none; }

/* Photo automatically fills narrow side slices (--pl: 16px) and slides right on active center card (--pl: 378px) */
.story-photo {
  position: absolute;
  top: 16px;
  bottom: 16px;
  right: 16px;
  left: var(--pl);
  border-radius: calc(var(--rr) - 10px);
  overflow: hidden;
  transition: left .7s cubic-bezier(.65, 0, .35, 1), border-radius .7s;
}

/* Delay text fade-in (.35s) so typography never squishes mid-morph */
.story-text {
  position: absolute;
  top: 16px;
  bottom: 16px;
  left: 16px;
  width: 346px;
  padding: 16px 8px 8px 16px;
  display: flex;
  flex-direction: column;
  opacity: 0;
  pointer-events: none;
  transition: opacity .25s;
}
.story[data-slot="c"] .story-text {
  opacity: 1;
  pointer-events: auto;
  transition: opacity .35s .35s;
}
```

Slot index calculation in JS (handles circular wrapping for any number of cards `d`):
```js
const offset = ((index - activeIndex) % d + d) % d;
const slot =
  offset === 0 ? 'c' :
  offset === 1 ? 'r1' :
  offset === 2 ? 'r2' :
  offset === d - 1 ? 'l1' :
  offset === d - 2 ? 'l2' : 'h';
```

---

## 4. Pure-CSS Grid FAQ Accordion

Zero height measurement, zero `max-height` hacks:

```css
.qa { border-bottom: 1px solid var(--line); }
.qa-btn {
  width: 100%;
  min-height: 72px;
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px 2px;
  font: 500 19px/1.4 var(--font-sans);
  letter-spacing: -.01em;
  color: var(--ink);
  background: none;
  border: 0;
  text-align: left;
  cursor: pointer;
}
.qa-btn .pm {
  margin-left: auto;
  width: 32px;
  height: 32px;
  border-radius: var(--r-xs);
  background: #071a310d;
  display: grid;
  place-items: center;
}
.qa-btn[aria-expanded="true"] .pm .i { transform: rotate(45deg); }

.qa-a {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  visibility: hidden;
  transition: grid-template-rows .3s var(--ease-std), opacity .3s var(--ease-std), visibility 0s linear .3s;
}
.qa-a > div { overflow: hidden; }
.qa.open .qa-a {
  grid-template-rows: 1fr;
  opacity: 1;
  visibility: visible;
  transition: grid-template-rows .3s var(--ease-std), opacity .3s var(--ease-std), visibility 0s;
}
```

---

## 5. Pure-CSS Editorial Benchmark Bar Chart (`.chart-plot`)

Avoid pulling in Recharts/Chart.js just to show a 3–5 row comparison chart. Build a crisp editorial horizontal bar chart in ~20 lines of CSS Grid with dashed vertical gridlines and `tabular-nums`:

```css
.chart {
  background: var(--surface);
  border-radius: var(--r-lg);
  box-shadow: 0 0 0 1px var(--line), var(--sh-lg);
  padding: 26px 28px 22px;
}
.chart-plot {
  --nw: 112px;
  display: grid;
  gap: 14px;
  margin-top: 22px;
  position: relative;
}
/* Background dashed guide lines aligned strictly with bar tracks */
.chart-grid {
  position: absolute;
  top: 0;
  bottom: 26px;
  left: calc(var(--nw) + 14px);
  right: 64px;
  display: flex;
  justify-content: space-between;
  pointer-events: none;
}
.chart-grid i { border-left: 1px dashed var(--line-strong); width: 0; }

.crow {
  display: grid;
  grid-template-columns: var(--nw) minmax(0, 1fr);
  align-items: center;
  gap: 14px;
  position: relative;
}
.chart-axis {
  height: 16px;
  margin: 2px 64px 0 calc(var(--nw) + 14px);
  color: var(--muted);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}
```

---

## 6. Bookend Closure: Final CTA + Dark Squircle Footer

Re-use the Hero's sky/atmosphere visual in `.fs-cta` to signal completion, layer frosted glass install cards (`.inst-card`: `background: #ffffffd1; backdrop-filter: blur(10px); border: 1px solid #ffffffe6; border-radius: 20px`) directly over the sky, then ground the bottom of the page with a high-contrast deep-ink rounded card:

```css
.foot-card {
  --r: var(--r-2xl);
  width: min(1392px, 100% - 2 * var(--edge));
  margin-inline: auto;
  background: var(--ink);
  color: var(--night-ink);
  padding: 96px 96px 56px;
}
```

---

## 7. Copywriting & Unified SVG Sprite Rules

1. **Punchy, verb-first headlines** (3–8 words): *"Talk. It clicks."*, *"Always know what it's doing"*, *"Built in the open"*, *"Questions, answered"*.
2. **Concrete over abstract**: Replace *"Autonomous multi-modal workflow orchestration"* with *"Say what you want and it clicks, types and scrolls in your apps."*
3. **Radical honesty builds instant luxury trust**: Explicitly state what your product does *not* do, date-stamp competitor pricing checks, and include fair *"Pick Competitor if..."* verdicts.
4. **Human elevation section**: Dedicate one showcase section with authentic photography and editorial-serif pull quotes showing *who* benefits in real life — this separates memorable brands from generic developer tools.
5. **Single unified inline SVG sprite (UI icons + partner logos)**: Consolidate **every** UI icon (`1.8px` stroke, `linecap: round`, `linejoin: round`) **and** partner/ecosystem brand logo (`lg-*` symbols) into one `<svg hidden>` sprite rendered via `<svg class="i" aria-hidden="true"><use href="#i-name" /></svg>` — zero icon-library JS bundle overhead and zero extra network requests.
6. **Preload & WebP discipline**: Convert all hero/mascot/card imagery to `.webp`, specify explicit `width`/`height` to guarantee zero CLS, and preload LCP assets with `fetchPriority="high"`.
