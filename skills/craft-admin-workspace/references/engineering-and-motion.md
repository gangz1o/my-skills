# Typography, Motion & Engineering Architecture — Craft Admin Workspace

Deep technical reference for `craft-admin-workspace` (distilled from AYTalent, Irth Studio, and AY Inbox).

---

## 1. Admin Typography System & Zero-CLS Loading

Operational UIs are stared at for hours. Prioritize **optical legibility at `12px–14px`**, **medium `500` page titles** (never loud `700`/`800` headers), and **strict `tabular-nums` alignment** across every metric and table column:

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Page Title** | `--font-sans` | `Geist` / `Inter` | `Geist` + `HarmonyOS Sans SC` / `PingFang SC` | `28px–34px` / `1.15` / `-0.03em` | `500` |
| **Section / Card Title** | `--font-sans` | `Geist` / `Inter` | Same | `15px–18px` / `1.3` / `-0.015em` | `500` / `600` |
| **Table & Controls** | `--font-sans` | `Geist` / `Inter` | Same | `13px–14px` / `1.45` | `400` / `500` |
| **KPI Numbers** | `--font-sans` | `Geist` (`tabular-nums`) | Same | `22px–26px` / `1.1` / `-0.03em` | `500` |
| **IDs / Timestamps / Money** | `--font-mono` | `Geist Mono` | `Geist Mono` / `JetBrains Mono` | `12px–13px`, `font-variant-numeric: tabular-nums` | `400` / `500` |

### Next.js Font Setup
```ts
import { Geist, Geist_Mono } from 'next/font/google';

export const geist = Geist({ subsets: ['latin'], variable: '--font-sans', display: 'swap' });
export const geistMono = Geist_Mono({ subsets: ['latin'], variable: '--font-mono', display: 'swap' });
```

---

## 2. Subtle Workspace Motion & Feedback Mechanics

Admin motion must feel **instant (`120ms–220ms`) and informative**, never sluggish or theatrical:

```css
/* Slide-over inspector drawer */
@keyframes drawer-in  { from { opacity: 0; transform: translateX(24px); } to { opacity: 1; transform: none; } }
/* Row / card status update confirmation */
@keyframes row-flash  { 0% { background: var(--brand-wash); } 100% { background: transparent; } }
/* Optimistic badge pop */
@keyframes badge-pop  { 0% { transform: scale(.82); opacity: 0; } 65% { transform: scale(1.06); opacity: 1; } 100% { transform: none; } }
/* Warm neutral skeleton shimmer (matches exact row heights to avoid CLS) */
@keyframes skel-pulse { 0%, 100% { opacity: .55; } 50% { opacity: 1; } }

.inspector-drawer { animation: drawer-in .2s var(--ease) both; }
.skeleton-bar     { background: var(--well-hover); border-radius: 6px; animation: skel-pulse 1.4s ease-in-out infinite; }

@media (prefers-reduced-motion: reduce) {
  .inspector-drawer, .skeleton-bar, .badge.pop { animation: none !important; transition: none !important; }
}
```

### Accessible Inspector Drawer Pattern (Focus Management)
1. Save `document.activeElement` before opening the drawer; restore focus to it on close.
2. Bind `Escape` to close and render a subtle dimmed click-outside scrim (`rgb(27 25 21 / 0.14)`).
3. Sync selected record ID to the URL query (`?item=del_104`) so links to specific tickets/deliveries are directly shareable and browser Back closes the drawer cleanly.

---

## 3. Production Engineering Architecture

### Recommended App Architecture (Next.js App Router / Vite + TanStack)
```text
src/
├── styles/
│   ├── tokens.css              # 3-tier neutral nesting + 6-hue semantic pills
│   └── workspace.css           # Icon rail, pill subnav, tables, swimlanes, drawers
├── components/
│   ├── shell/
│   │   ├── AdminShell.tsx      # Detached 56px floating icon rail + responsive drawer
│   │   ├── TopPillNav.tsx      # Context breadcrumb + pill tabs + Cmd+K search trigger
│   │   └── CommandPalette.tsx  # Keyboard-first jump/filter modal (Cmd+K / /)
│   ├── data/
│   │   ├── KpiStrip.tsx        # 4 recessed neutral KPI wells (tabular-nums)
│   │   ├── FilterToolbar.tsx   # Search + Type + Date Range + Primary CTA aligned row
│   │   ├── DataTable.tsx       # Sticky header, tabular numeric columns, skeleton rows
│   │   └── SwimlaneBoard.tsx   # Pointer drag + ArrowLeft/Right keyboard kanban
│   └── overlays/
│       ├── InspectorDrawer.tsx # URL-synced slide-over detail editor
│       └── ToastStack.tsx      # Non-blocking bottom-right optimistic feedback
└── hooks/
    └── useUrlFilters.ts        # Keep search, status pill, sort, page, and drawer ID in URL
```

### Engineering Guardrails
1. **URL as Source of Truth for Filters & Deep Links**: Persist search query, active tab, status filter, date range, sort column, and selected drawer item in `URLSearchParams` so refreshes and shared links preserve exact workspace state. **Important**: Capture the initial `?item=` param in a `ref` before mount and hold off on writing/deleting it from the URL until async list data has finished loading and restored the drawer, otherwise initial render with `selected === null` will strip deep-link query params.
2. **Single-Layer GPU Motion (No Duplicate Transform Drivers)**: When using Headless UI `<Transition>` or Framer Motion on drawers/modals, do not also attach a CSS `@keyframes` animation that mutates `transform` on the same element; keep sticky headers at light `backdrop-filter: blur(6px)` with `96%` opacity to avoid scroll jank over `<canvas>` charts.
3. **Optimistic UI with Rollback**: Status transitions (e.g., *Pending → Approved*, moving a Kanban card) update local state immediately with a `.badge-pop` micro-feedback and revert cleanly with a clear error toast if the API fails.
4. **Zero-Jank Virtualization**: For tables > 200 rows, virtualize rows (e.g., `@tanstack/react-virtual`) while keeping fixed row heights (`48px`) and sticky column headers.
5. **Responsive Breakpoints**:
   - `<= 1279px`: KPI strip wraps to `2×2`; swimlanes scroll horizontally with `scroll-snap-type: x proximity`.
   - `<= 1023px`: Collapse left floating icon rail into top header menu trigger; inspector drawer expands to full-width sheet (`100vw`).
   - `<= 767px`: Stack filter toolbar controls cleanly; pin table first column sticky on horizontal scroll.
