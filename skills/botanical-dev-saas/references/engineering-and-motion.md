# Typography, Motion & Engineering Architecture — Botanical Dev SaaS

Deep technical reference for `botanical-dev-saas` (distilled from `ayhire.com`).

---

## 1. Typography System & Zero-CLS Loading

Pairs approachable geometric precision (`Plus Jakarta Sans`) for headings with neutral high-legibility `Inter` for dense product copy and `Geist Mono` for real code/GitHub/API evidence:

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display H1** | `--font-display` | `Plus Jakarta Sans` | `Plus Jakarta Sans` + `HarmonyOS Sans SC` / `Noto Sans SC` | `clamp(40px, 28px + 2.6vw, 64px)` / `1.06` / `-0.035em` | `600` |
| **Section H2** | `--font-display` | `Plus Jakarta Sans` | Same | `clamp(28px, 22px + 1.4vw, 44px)` / `1.12` / `-0.025em` | `600` |
| **Body & Nav** | `--font-sans` | `Inter` | Same | `15.5px–17px` / `1.55` | `400` / `500` |
| **Code / Signals / CLI** | `--font-mono` | `Geist Mono` | `Geist Mono` / `JetBrains Mono` | `12px–13.5px`, `tabular-nums` | `400` / `500` |

---

## 2. CSS `@property` Clock & Motion Mechanics

### Synchronized Zero-JS Stage Clocks
Instead of coordinating 6 `setTimeout` chains in JS, register inherited CSS numeric properties and drive children directly via `calc()`:

```css
@property --ah-mg-t { syntax: "<number>"; inherits: true; initial-value: 1; }
@property --ah-mg-x { syntax: "<number>"; inherits: true; initial-value: 0; }

@keyframes ahMgClock {
  0%   { --ah-mg-t: 1; --ah-mg-x: 0; }
  4%   { --ah-mg-t: 1; --ah-mg-x: 1; }
  4.6% { --ah-mg-t: 0; --ah-mg-x: 1; }
  8%   { --ah-mg-t: 0; --ah-mg-x: 0; }
  70%  { --ah-mg-t: 1; --ah-mg-x: 0; }
  100% { --ah-mg-t: 1; --ah-mg-x: 0; }
}

.signal-stage {
  container-type: inline-size;
  animation: ahMgClock 14s linear infinite;
}
/* Child elements smoothly react to the parent's clock variables */
.signal-card-a { opacity: var(--ah-mg-t); transform: translateX(calc(var(--ah-mg-x) * 12px)); }
```

### Micro-Motion Vocabulary
```css
@keyframes egg-in   { 0% { opacity: 0; translate: 0 6px; } }
@keyframes ahIn     { 0% { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: none; } }
@keyframes breathe  { 0%, 100% { opacity: 1; } 50% { opacity: .45; } }
@keyframes blink    { 50% { opacity: 0; } }
@keyframes feed     { to { transform: translateY(-50%); } }
@keyframes mq       { to { transform: translateX(-50%); } }
```

### Mega-Menu Accessibility & Focus Engineering
- Hover intent delay (`80ms–120ms`) prevents accidental flicker when moving diagonally from nav link to panel.
- Keep previous layer rendered as `.is-under` (`ahMegaOut .16s`) while incoming tab mounts as `.is-top` (`ahMegaIn .16s`) for zero blank-frame cross-fades.
- Close on `Escape`, outside click, or route navigation; enforce `overscroll-behavior: contain` on `.mega-sheet`.

---

## 3. Production Engineering Architecture

### Recommended Structure (Next.js App Router + Tailwind v4 Semantic Layer)
```text
src/
├── app/
│   ├── layout.tsx            # Plus Jakarta Sans + Inter + Geist Mono via next/font
│   └── page.tsx              # Server-rendered sections + JSON-LD
├── styles/
│   ├── tokens.css            # Forest-ink alpha ladder + mint surfaces + emerald brand
│   └── motion.css            # @property clocks, mega-menu layers, feed/mq keyframes
└── components/
    ├── MegaNav.tsx           # Client island: cross-fading mega-menu + mobile drawer
    ├── LiveEvidenceDemo.tsx  # cqw container demo showing real code/PR/MCP cards
    ├── SignalFeed.tsx        # Seamless duplicated vertical stream (hover-paused)
    └── AgentCliSnippet.tsx   # Copy-to-clipboard MCP/CLI block with instant feedback
```

### Engineering Guardrails
1. **Forest-ink consistency**: Configure Tailwind v4 `@theme` (or CSS tokens) so every border, muted text, and icon inherits from `#13261b` alpha steps rather than raw `#6b7280` gray.
2. **Real evidence over fake placeholders**: In the Hero and *"For agents"* blocks, render authentic JSON/CLI/PR diff typography (`Geist Mono` + `tabular-nums`) with one-click copy.
3. **Responsive breakpoints**:
   - `<= 1024px`: Switch Mega-Menu to accordion mobile drawer; stack dual *"For agents / For engineers"* tracks vertically.
   - `<= 767px`: Clamp vertical feed height (`260px`) and slow marquee duration slightly for comfortable mobile reading.
4. **Reduced motion**: Freeze `@property` clock animations at resting frame (`animation: none`), pause `feed`/`mq`, and disable `breathe`.
