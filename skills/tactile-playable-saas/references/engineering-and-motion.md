# Typography, Motion & Engineering Architecture — Tactile Playable SaaS

Deep technical reference for `tactile-playable-saas` (distilled from `ayinbox.com`).

---

## 1. Typography System & Zero-CLS Loading

`ayinbox` achieves its calm Cursor-like authority by **avoiding heavy bold weights (`700/800`)** and letting spacing, warm ink hierarchy, and subtle mono metadata do the work.

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display H1** | `--f-sans` | `Geist` (Variable) | `Geist` + `HarmonyOS Sans SC` / `Noto Sans SC` | `clamp(38px, 28px + 2.4vw, 60px)` / `1.06` / `-0.035em` | `500` (never `700`) |
| **Section H2** | `--f-sans` | `Geist` | Same | `clamp(26px, 22px + 1.1vw, 38px)` / `1.15` / `-0.025em` | `500` |
| **Body / UI** | `--f-sans` | `Geist` | Same | `16px/1.55` (marketing), `13px/1.45` (inside sandbox app) | `400` / `500` |
| **Agent / Metrics** | `--f-mono` | `Geist Mono` | `Geist Mono` / `JetBrains Mono` | `11.5px–13px`, `font-variant-numeric: tabular-nums` | `400` / `500` |

### Zero-CLS Loading Rule
- Self-host `Geist` and `Geist Mono` WOFF2 variable subsets (via `next/font/google` or `@font-face` with `font-display: swap` + `<link rel="preload" as="font" crossorigin>`).
- Set `text-rendering: optimizeLegibility; -webkit-font-smoothing: antialiased;` and `h1, h2, h3 { text-wrap: balance; }`.

---

## 2. Complete Motion Library & Physics

Every motion reinforces **tactile physical feedback** (arriving messages, booked slots snapping in, metric counters bumping) — never decorative floating parallax:

```css
/* Complete 9-keyframe tactile vocabulary */
@keyframes arrive  { from { opacity: 0; transform: translateY(-6px); } to { opacity: 1; transform: none; } }
@keyframes pop     { 0% { transform: scale(.6); opacity: 0; } 60% { transform: scale(1.08); opacity: 1; } 100% { transform: none; } }
@keyframes bump    { 40% { transform: scale(1.12); } }
@keyframes flash   { 0% { background: var(--brand-wash); } 100% { background: transparent; } }
@keyframes page-in { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: none; } }
@keyframes tr-in   { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
@keyframes shake   { 20%, 60% { transform: translateX(-3px); } 40%, 80% { transform: translateX(3px); } }
@keyframes blink   { 50% { opacity: 0; } }
@keyframes spin    { to { transform: rotate(360deg); } }

/* Floating companion calendar tucks smoothly out of the way when switching tabs */
.cal { transition: transform 0.5s var(--ease); }
.cal.tucked { transform: translateY(calc(100% - 96px)); }
```

### Interactive Chart Scrubbing with `setPointerCapture`
For interactive ramp/warmup/analytics charts inside the landing page, capture pointer movement cleanly across desktop mouse and mobile touch:
```js
let pressed = false;
chart.addEventListener('pointerdown', (e) => {
  pressed = true;
  chart.setPointerCapture?.(e.pointerId);
  updateAt(e.clientX);
});
chart.addEventListener('pointermove', (e) => {
  if (!pressed && e.pointerType !== 'mouse') return;
  updateAt(e.clientX);
});
chart.addEventListener('pointerup', () => { pressed = false; });
```

### Accessible Keyboard + Pointer Kanban State Machine
- Cards carry `tabindex="0"` and full descriptive `aria-label` (Name, Value, Owner, Stage).
- `ArrowLeft` / `ArrowRight` moves the focused card to the adjacent column, recomputes column counts and dollar totals immediately, triggers a `.landed` micro-animation, and announces the move via an `aria-live="polite"` status node.

---

## 3. Production Engineering Architecture

### Recommended Zero-Bloat Project Structure
Works either as **pure static HTML + vanilla ES modules** (like `ayinbox.com`) or **Next.js App Router with minimal Client Islands**:
```text
src/
├── styles/
│   ├── tokens.css        # Warm paper, 6-hue badges, warm-tinted shadows
│   ├── chrome.css        # Flat→floating pill nav, announcement pill, footer
│   └── sandbox.css       # Playable mini-app, dotted brain diagram, mini kanban
├── scripts/ (or islands/)
│   ├── nav-scroll.ts     # Passive scroll listener toggling .top.scrolled
│   ├── hero-sandbox.ts   # Unified in-memory state + autopilot→human handoff
│   ├── brain-diagram.ts  # Dual-source context streaming + hover explanations
│   └── mini-kanban.ts    # Pointer drag + arrow-key column transfer
└── index.html (or page.tsx)
```

### Engineering Guardrails
1. **Static-first HTML**: Render the first realistic state of the inbox/calendar/brain directly in SSR/HTML so LCP is instant and no-JS visitors see a finished interface.
2. **Zero external UI/animation runtime**: Keep total interactive JS `< 65 KB` raw (or split per viewport-visible island via `IntersectionObserver` / `requestIdleCallback`).
3. **Scroll listener hygiene**: Use `{ passive: true }` on scroll for `.top.scrolled` and throttle via `requestAnimationFrame`.
4. **Responsive degradation**:
   - `<= 1024px`: Tuck or stack the floating calendar panel below the main sandbox window; collapse 3-column `.bstage` brain diagram into vertical flow.
   - `<= 767px`: Keep header full-width compact pill, allow horizontal scroll on sandbox tabs, disable pointer autopilot if viewport `< 640px`.
5. **Reduced motion**: Short-circuit `sleep(ms)` to `0` when `prefers-reduced-motion: reduce`, skip `.bump`/`.pop` reflows, and show a static interactive initial state.
