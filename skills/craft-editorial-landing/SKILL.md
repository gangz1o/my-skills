---
name: craft-editorial-landing
description: >-
  Default editorial-grade product landing page system (warm paper #fcfbf8, deep navy ink,
  Geist + Newsreader + Geist Mono, squircle cards, blueprint registration dots, interactive
  cqw+em simulated OS/app demo, GEO /llms.txt — distilled from freefall.run). Auto-use when
  building marketing websites for desktop/Mac apps, open-source tools, consumer tech, or when
  the user wants a refined Apple/editorial-style homepage with zero generic AI aesthetics.
  For interactive B2B playable-sandbox SaaS use tactile-playable-saas; for developer/API/MCP
  tools use botanical-dev-saas; for playful consumer/creator brands use playful-sticker-editorial;
  for high-ticket agencies/consultancies use swiss-authority-agency; for admin dashboards use
  craft-admin-workspace or ai-studio-workbench.
---

# Craft Editorial Landing Page

Build high-craft, editorial-grade product websites using a **warm-paper design system**, **blueprint frame geometry**, **semantic hand-crafted CSS**, and **zero-bloat vanilla JS interactive DOM demos** (no Tailwind bloat, no heavy animation frameworks, no blurry screen-recording videos).

## Core Philosophy (Anti-AI-Slop Rules)

Never fall into generic AI landing-page clichés. Enforce these hard constraints from line 1:

1. **No default dark-mode neon purple**: Use a warm-paper light canvas (`#fcfbf8`), tinted deep-ink typography (`#071a31`, never `#000`), and tinted multi-layer shadows (`#5f6d77` hue, never muddy pure-black shadows). Reserve deep ink strictly for contrast anchors (primary CTA button and the full-width dark rounded footer card).
2. **Domain-rooted color & visual storytelling**: Anchor the palette in a real physical metaphor tied to the product (e.g., sky/altitude/safety-orange, paper/ink/vermilion, studio/ceramic/cobalt). Name semantic tokens after that domain rather than generic `blue-500`.
3. **Interactive DOM Mockups over MP4/GIF**: For the Hero and Use-Case product demos, build **live HTML/CSS simulated app interfaces** scaled proportionally via `container-type: inline-size` + `cqw` + `em`, driven by a declarative `<25KB` JS playback engine with Bézier cursor trails, live typing, click ripples, and confirmation popovers.
4. **Restrained motion budget**: Zero Framer Motion, zero GSAP, zero Three.js, zero scroll-jacking. Concentrate animation craft into **3 memorable focal stages**: (a) the Hero/Use-Case interactive mockup engine, (b) a signature brand/mascot stage, and (c) one bespoke card showcase (e.g., 5-slot morphing carousel or flex-grow accordion).
5. **Human, crisp copy**: Short declarative headlines (*"Talk. It clicks."*), zero buzzword soup (*"Revolutionary AI-Powered Autonomous Synergy"*), paired with real-world human scenarios.

## Execution Workflow

Follow these 5 phases in order when building or redesigning a landing page:

### Phase 1: Brand, Typography & Design Token Lock-in
Before writing components, establish the semantic CSS token layer (`tokens.css` / `:root`) and lock in an intentional custom typography system (**never default to bare `system-ui` / Inter-only AI templates**):
- **4-Role Font Architecture**:
  1. **Display & UI Sans (Variable Font)**: `Geist` (`100 900`), or bespoke alternatives like `Plus Jakarta Sans` / `Instrument Sans` / `Satoshi`. Use `font-weight: 500` for headings (never clunky `700`/`800`) and fine intermediate weights (`550`, `650`) on badges/chart titles.
  2. **Editorial Accent Serif (Variable Font)**: `Newsreader` (`200 800`) or `Instrument Serif` — used sparingly (2–4 key moments like human story pull-quotes or editorial callouts) to inject warmth and magazine craft.
  3. **Precision Mono (Variable Font)**: `Geist Mono` (`100 900`) — used not just for code blocks, but for **all telemetry, counters, step badges (`1 of 5`), timers, star counts, and `<kbd>` hints** (+ `font-variant-numeric: tabular-nums` on chart axes).
  4. **Diegetic Mockup Isolation**: Inside simulated OS/app demos, explicitly switch to authentic native UI stacks (`--font-mac` SF Pro for macOS chrome, `--font-gm` Roboto for web apps like Gmail/YouTube) so the viewer's eye immediately separates the brand site from the "live screen" inside it.
- **Zero-CLS Font Loading**: Self-host WOFF2 variable subsets via `next/font` (or `@font-face` with `font-display: swap` + metric overrides `ascent-override` / `descent-override` / `size-adjust`) and `<link rel="preload" as="font" crossorigin>` for primary Latin subsets.
- **Color Palette**: Warm canvas `--bg`, pure white `--surface`, warm muted `--panel`, deep tinted `--ink`, secondary/muted inks, 10%/16% hairlines, 1 high-saturation primary `--accent` + semantic status hues.
- **Geometry & Depth**: 6-step radius ladder (`8px` → `40px`), progressive `@supports (corner-shape: squircle)` super-ellipses on hero/stage/footer cards, 3-layer tinted elevation shadows, and `0.5px` hardware-like glass/window borders.

> Read [references/design-system-tokens.md](./references/design-system-tokens.md) for the exact CSS variables, typography pairing matrix (EN + ZH), multi-layer shadow math, squircle rules, blueprint grid-dot borders, and all 17 reusable `@keyframes`.

### Phase 2: Page Architecture & Visual Rhythm
Structure the landing page inside a centered architectural frame (`width: min(1392px, 100% - 2 * var(--edge))`) with hairline dividers and `8px` corner registration dots at every section intersection.

Recommended 10–11 section narrative arc:
1. **Sticky Nav**: Transparent/canvas bar that gains subtle `--sh-sm` elevation after scroll; centered links, pill CTA + star/metric badge on right.
2. **Hero Card (`.hero-card.sq`)**: Full-bleed atmospheric backdrop (subtle top fade into `--bg` + photography/sky gradient), brand visual anchor, tight H1 (`clamp(44px, 30px + 2.9vw, 72px)`, `-0.045em` tracking), concise lede, single primary pill CTA, and the **Live Interactive Product Stage**.
3. **Trust / Ecosystem Strip**: Minimal centered strip showing model/integration compatibility.
4. **How It Works (4-Step Horizontal Flex Accordion)**: Desktop cards smoothly expand active card (`flex-grow: 1` → `1.548`) with auto-advance clock + hover/click/focus override.
5. **Signature Companion / Product State Stage**: Split layout with atmospheric multi-radial gradient stage on one side (scroll-triggered entrance + interactive state switcher with dedicated per-state micro-FX) and state selector list on the other.
6. **Use Cases Reel**: Interactive tab list on the left paired with the live declarative DOM Mockup stage on the right; step progress bar tracks playback in real time.
7. **Human Stories (5-Slot Morphing Card Carousel)**: Centered featured card flanked by 2 progressively narrower photo-only preview slices on each side (`l2 / l1 / c / r1 / r2`).
8. **Comparison / Benchmark**: Clean side-by-side table or horizontal bar chart inside a hairline card with `--sh-lg`.
9. **Open / Trust / Architecture Proof**: Concrete technical guarantees or open-source proof.
10. **FAQ Accordion**: Pure CSS Grid `grid-template-rows: 0fr -> 1fr` smooth disclosure with rotating `+` icon.
11. **Final CTA + Dark Squircle Footer Card**: Reprise the Hero atmospheric backdrop for bookend closure, followed by a deep-ink (`--ink`) `.foot-card.sq` rounded footer.

> Read [references/section-patterns-and-copy.md](./references/section-patterns-and-copy.md) for exact CSS/HTML patterns for the 5-slot carousel, flex accordion, mascot drop-in stage, FAQ grid animation, SVG sprite setup, and copywriting rules.

### Phase 3: Interactive DOM Mockup Engine
Build live simulated product interfaces inside a `container-type: inline-size` stage where every internal dimension is expressed in `em` relative to `clamp(10.5px, 1.08cqw, 13.5px)`:
- Use `data-v` attributes on mockup containers to switch sub-views purely via CSS (`inbox` → `read` → `compose` → `sent`).
- Use `data-k` attributes to target clickable/typeable UI elements for coordinate calculation (`getBoundingClientRect()`).
- Implement a single unified runtime controller (`useEffect` + `requestIdleCallback` + `AbortController`) housing:
  - Pause-aware rAF auto-advance clock (pauses on hover, focus, off-screen `IntersectionObserver`, `document.hidden`, and `prefers-reduced-motion`).
  - Declarative scene runner (`to`, `click`, `type`, `confirm`, `carry`, `point`, `wait`, `then`) with `runId` cancellation, SVG quadratic Bézier dotted cursor trail, click ripple, collision-aware confirmation popover, and static `rest` keyframe rendering for reduced-motion users.

> Read [references/interactive-mockup-engine.md](./references/interactive-mockup-engine.md) for the complete architecture, math formulas, and production-ready JS/CSS implementation patterns.

### Phase 4: Performance, Responsive, GEO/SEO & Privacy Polish
Apply every production polish detail before finishing:
- **Preload critical LCP media**: `<link rel="preload" as="image" fetchPriority="high">` for hero background and hero focal artwork; serve all raster art as optimized `.webp` with explicit `width` and `height`.
- **Unified Inline SVG Sprite**: Consolidate all UI icons and partner/ecosystem logos (`i-*` + `lg-*`) into one hidden `<svg>` symbol sprite referenced via `<use href="#...">` instead of bundling heavy icon JS packages.
- **Off-screen render virtualization**: Apply `content-visibility: auto; contain-intrinsic-size: auto 900px;` to below-the-fold sections.
- **5-Tier Responsive Degradation**: Intentionally simplify interaction models across `1279px / 1080px / 1023px / 767px / 359px` (disable horizontal flex-accordion auto-advance below `1280px`, support `env(safe-area-inset-top)`, prevent dismissible top-banner FOUC via `html[data-tb="off"]`).
- **GEO & Programmatic SEO Readiness**: Ship an explicit AI-crawler-friendly `robots.txt`, a verifiable citation-grade `/llms.txt` (`Key facts` + `Short answers` with checked dates), `SoftwareApplication` / `BreadcrumbList` / `FAQPage` JSON-LD schemas, and optional high-intent `/vs/*`, `/alternatives/*`, `/models/*`, `/use/*` guide pages wrapped in the same `.guide` editorial design system.
- **Zero-Cookie Delegated Analytics**: Proxy lightweight privacy analytics (e.g., Umami) on a first-party path (`/a/s.js`) with a single capturing click delegator and self-aborting scroll-depth tracker (`50%`, `90%`).
- **Real accessibility**: Skip-to-content link, `:focus-visible` `3px` offset outline, `aria-live="polite"` announcements for interactive stages/carousels, `aria-expanded` / `aria-pressed` sync, and a global `@media (prefers-reduced-motion: reduce)` override plus JS static fallback.

> Read [references/geo-seo-analytics-and-responsive.md](./references/geo-seo-analytics-and-responsive.md) for the exact `robots.txt`, `/llms.txt`, JSON-LD, 5-tier responsive rules, and privacy-first analytics delegation patterns.

### Phase 5: Verification Checklist
Before presenting the finished site, verify every item:
- [ ] Zero pure `#000000` text or harsh black box-shadows; warm canvas and tinted ink verified.
- [ ] Intentional 4-role custom variable typography (`500` headings, intermediate `550/650` accents, `tabular-nums`, native mockup font isolation) — zero bare `system-ui` laziness.
- [ ] Headlines use tight negative tracking, `clamp()` fluid sizing, and `text-wrap: balance`.
- [ ] Hero / Use-Case mockup scales smoothly from `375px` mobile to `1440px+` desktop without clipping or `transform: scale()` blur.
- [ ] Hovering or scrolling past any animated stage cleanly pauses its rAF clock; switching tabs or clicking items cancels in-flight async steps with zero race conditions.
- [ ] Toggling `prefers-reduced-motion: reduce` disables animations and displays clean static resting frames in every demo.
- [ ] Total custom JS stays lightweight (no unnecessary animation/UI frameworks added), and `robots.txt`, `/llms.txt`, and JSON-LD schemas are valid.
