---
name: craft-admin-workspace
description: >-
  Build calm, Apple/Linear-grade admin dashboards, operational portals, and B2B SaaS workspaces
  (distilled from AYTalent, Irth Studio, and AY Inbox). Eliminates generic heavy-bordered admin
  templates using nested neutral-canvas elevation, floating icon rails, pill sub-navigation,
  low-saturation 6-hue semantic badges, tabular-nums tables/KPIs, and accessible kanban/swimlanes.
  Use when building admin consoles, back-office dashboards, CRM/ops portals, or multi-tenant panels.
---

# Craft Admin Workspace

Build operational admin consoles and SaaS dashboards that feel like bespoke, calm consumer-grade software rather than cluttered default component-library tables.

## Core Aesthetic & Anti-Bloat Rules

1. **Nested Neutral Elevation (Zero Heavy Borders / Muddy Shadows)**:
   Never stack `1px solid #d1d5db` boxes everywhere on pure white. Establish a **3-tier tonal hierarchy** with ultra-subtle neutral shifts:
   - **Tier 0 (App Shell)**: Soft warm/cool neutral `#f3f3f1` (or `#f6f4f0`).
   - **Tier 1 (Main Workspace Canvas)**: Pure `#ffffff` rounded container (`border-radius: 20px–24px`, hairline `1px solid rgb(27 25 21 / 0.06)`).
   - **Tier 2 (Recessed Content Wells / Swimlanes / KPI Tiles)**: Soft recessed tint `#f6f5f2` (`border-radius: 12px–16px`), housing crisp `#ffffff` interactive item cards (`border-radius: 10px`, micro-shadow `0 1px 2px rgb(43 31 18 / 0.06)`).
2. **Replace Bloated 240px Dark Sidebars with Modern Navigation Shells**:
   Choose one of two clean shells based on navigation depth:
   - **Floating Icon Rail + Top Pill Sub-Nav** *(best for <= 6 top domains)*: A detached `56px` floating white pill rail on the left (primary icons top, settings/avatar bottom) + a crisp top context bar (`Section / [Pill Tab 1] [Pill Tab 2] [Active Pill]`) with search capsule on the right.
   - **Quiet Editorial Sidebar** *(best for multi-section ops)*: `220px` light neutral rail with understated uppercase group headers (`MAIN`, `WORKSPACE`), clean icon+label rows, and a crisp white elevated pill with hairline stroke for the active item (never loud full-bleed blue bars).
3. **Quiet Inline Summaries over Loud Rainbow KPI Boxes**:
   Keep page headers crisp (`32px–36px`, `font-weight: 500`, tight tracking `-0.03em`) with a compact inline status line directly below (`4 This Week · 3 approved · 1 pending · 1 in-review`) or 4 recessed neutral KPI tiles (`--soft` background, `22px` medium `tabular-nums` figures).
4. **Low-Saturation Semantic Pill Badges**:
   Never paint entire cards red/green/orange. Restrict status color to compact `20px–24px` pill badges pairing **pastel wash backgrounds with high-contrast dark same-hue text** (AA compliant).
5. **Quiet Empty States & Keyboard-First Density**:
   Empty swimlanes/tables stay calm: a soft recessed rounded well with centered muted copy (*"No items yet"*) or CSS `:empty::before` dashed drop zones — never oversized cartoon clipart. Support `Cmd+K` command search, keyboard row navigation, and `tabular-nums` alignment on all numeric/date/currency columns.

---

## 1. Admin Design Tokens (`:root`)

```css
:root {
  /* 3-Tier Nested Surface Hierarchy (Warm-Neutral Default) */
  --shell: #f3f2ee;           /* Tier 0: Outer app frame / chrome */
  --canvas: #ffffff;          /* Tier 1: Main rounded workspace sheet */
  --well: #f6f5f1;            /* Tier 2: Recessed KPI tiles, kanban columns, filter trays */
  --well-hover: #eceae3;
  --card: #ffffff;            /* Tier 3: Draggable / clickable inner cards */

  /* Tinted Ink & Hairlines (Never pure #000 or harsh gray) */
  --ink: #1b1915;
  --ink-2: #5e5a51;
  --quiet: #8a857b;
  --faint: #aaa59a;
  --line: rgb(27 25 21 / 0.08);
  --line-strong: rgb(27 25 21 / 0.16);

  /* Single Brand Primary Action (Adapt per product: emerald / ember / indigo / ink) */
  --brand: #15834d;
  --brand-hover: #116e40;
  --brand-wash: #e9f7ee;
  --brand-ink: #0f6b3e;

  /* 6-Hue Low-Saturation Semantic Badge Tokens */
  --st-ok-bg: #e9f7ee;   --st-ok-tx: #0f6b3e;   /* Approved / Active / Paid */
  --st-warn-bg: #fff4e0; --st-warn-tx: #8a4b08; /* Pending / Expiring */
  --st-err-bg: #fef2f2;  --st-err-tx: #b91c1c;  /* Failed / Overdue / Revoked */
  --st-info-bg: #eef4ff; --st-info-tx: #1e40af; /* Synced / Scheduled */
  --st-ai-bg: #f3efff;   --st-ai-tx: #5b2db8;   /* In-Review / AI Drafted */
  --st-mute-bg: #f1eee8; --st-mute-tx: #5e5a51; /* Draft / Archived */

  /* Subtle Warm Micro-Shadows */
  --sh-card: 0 1px 2px rgb(43 31 18 / 0.06);
  --sh-card-hover: 0 6px 14px -8px rgb(43 31 18 / 0.28);
  --sh-rail: 0 2px 8px -2px rgb(43 31 18 / 0.08), 0 0 0 1px var(--line);
  --sh-drawer: -12px 0 36px -16px rgb(43 31 18 / 0.18), 0 0 0 1px var(--line);

  /* Typography */
  --font-sans: "Geist", "Inter", system-ui, -apple-system, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;

  /* Radii & Motion */
  --r-canvas: 22px;
  --r-well: 14px;
  --r-card: 10px;
  --ease: cubic-bezier(0.2, 0.7, 0.2, 1);
}
```

---

## 2. Core Layout & Component Patterns

### A. Floating Icon Rail + Top Pill Context Bar
```css
.admin-shell {
  min-height: 100dvh;
  background: var(--shell);
  display: grid;
  grid-template-columns: 76px minmax(0, 1fr);
  padding: 14px 16px 14px 10px;
  gap: 10px;
}

.icon-rail {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  padding: 6px 0;
}

.rail-pill {
  background: var(--canvas);
  border-radius: 999px;
  padding: 6px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  box-shadow: var(--sh-rail);
}

.rail-btn {
  width: 40px;
  height: 40px;
  border-radius: 999px;
  border: 0;
  background: transparent;
  color: var(--ink-2);
  display: grid;
  place-items: center;
  cursor: pointer;
  transition: background .15s var(--ease), color .15s var(--ease);
}
.rail-btn.is-active { background: var(--brand-wash); color: var(--brand-ink); }

.top-subnav {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.subnav-pill {
  height: 34px;
  padding: 0 14px;
  border-radius: 999px;
  border: 1px solid var(--line);
  background: transparent;
  color: var(--ink-2);
  font-size: 13.5px;
  font-weight: 500;
  cursor: pointer;
}
.subnav-pill[aria-current="page"] {
  background: var(--canvas);
  color: var(--ink);
  border-color: var(--ink);
}
```

### B. Segmented Control, Pill Filter Bar & Status Badges
```css
.seg {
  display: inline-flex;
  gap: 2px;
  padding: 3px;
  border-radius: 999px;
  background: var(--well);
}
.seg button {
  height: 28px;
  padding: 0 12px;
  border: 0;
  border-radius: 999px;
  background: transparent;
  color: var(--ink-2);
  font-size: 12.5px;
  font-weight: 500;
  cursor: pointer;
}
.seg button[aria-checked="true"] {
  background: var(--ink);
  color: #fff;
}
/* Soft light variant for secondary toggles */
.seg-soft button[aria-checked="true"] {
  background: var(--card);
  color: var(--ink);
  box-shadow: var(--sh-card);
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 22px;
  padding: 0 9px;
  border-radius: 999px;
  font-size: 11.5px;
  font-weight: 500;
  white-space: nowrap;
}
```

### C. Recessed KPI Strip & Data Table Discipline
```css
.kpis {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
}
.kpi {
  background: var(--well);
  border-radius: var(--r-well);
  padding: 14px 16px;
  display: grid;
  gap: 4px;
}
.kpi .label { color: var(--ink-2); font-size: 12px; font-weight: 500; }
.kpi .val   { font-size: 26px; font-weight: 500; letter-spacing: -.03em; font-variant-numeric: tabular-nums; }
.kpi .meta  { color: var(--quiet); font-size: 11.5px; font-variant-numeric: tabular-nums; }

/* High-craft Data Table */
.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13.5px;
}
.data-table th {
  text-align: left;
  font-size: 11.5px;
  font-weight: 500;
  letter-spacing: .02em;
  color: var(--quiet);
  padding: 10px 14px;
  border-bottom: 1px solid var(--line);
  white-space: nowrap;
}
.data-table td {
  padding: 12px 14px;
  border-bottom: 1px solid var(--line);
  color: var(--ink);
  vertical-align: middle;
}
.data-table tbody tr:hover { background: var(--well); }
.data-table .num,
.data-table .mono {
  font-family: var(--font-mono);
  font-variant-numeric: tabular-nums;
}
.data-table .num { text-align: right; }
```

### D. Swimlane / Kanban Wells with Pure-CSS Empty Drop Zones
```css
.swimlane {
  background: var(--well);
  border-radius: var(--r-well);
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.swimlane.is-over {
  background: var(--brand-wash);
  box-shadow: inset 0 0 0 1.5px var(--brand);
}
.swimlane-cards:empty::before {
  content: attr(data-empty);
  display: grid;
  place-items: center;
  height: 76px;
  border: 1px dashed var(--line-strong);
  border-radius: var(--r-card);
  color: var(--quiet);
  font-size: 12.5px;
}
.item-card {
  background: var(--card);
  border-radius: var(--r-card);
  padding: 12px 14px;
  box-shadow: var(--sh-card);
  transition: box-shadow .15s var(--ease), transform .15s var(--ease);
}
.item-card:hover { box-shadow: var(--sh-card-hover); }
```

---

## 3. Operational UX Essentials

1. **Slide-Over Inspector Drawer (Keep Context)**: Clicking a table row or delivery card opens a right-hand slide-over drawer (`--sh-drawer`, `440px–560px`) instead of navigating away and losing scroll/filter state.
2. **Inline Toolbar Cohesion**: Put Search input + Type dropdown + Date-range pill + Primary CTA on one aligned row inside the top of the workspace canvas (`border-radius: 999px` or `10px` uniform heights `36px`).
3. **Zero-Jitter Loading & Optimistic Actions**: Use subtle warm skeleton bars matching exact row heights, optimistic toggles for status changes, and non-blocking bottom-right toast confirmations.
4. **Responsive Collapse**: Below `1024px`, convert the icon rail into a bottom tab bar or top hamburger drawer, stack KPI grids to `2×2`, and wrap wide tables in horizontal scroll containers with a sticky first column.

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH operational typography & `next/font` setup, sub-220ms workspace micro-motion & skeleton CSS, URL-synced inspector drawer & filter architecture, optimistic rollback patterns, and responsive breakpoints.

## 5. Verification Checklist
- [ ] Clear 3-tier neutral contrast (`--shell` → `--canvas` → `--well` → `--card`) without ugly default borders on every element.
- [ ] Every numeric metric, ID, timestamp, and currency column uses `font-variant-numeric: tabular-nums` (and right alignment in tables).
- [ ] Status badges use low-saturation wash backgrounds + AA-contrast dark text (never glaring neon fills).
- [ ] Row/card details open smoothly in a slide-over drawer or split view without breaking list filters.
- [ ] Empty states, hover states, focus-visible rings, and keyboard shortcuts (`/` or `Cmd+K` search, `Escape` to close drawers) all work cleanly.
