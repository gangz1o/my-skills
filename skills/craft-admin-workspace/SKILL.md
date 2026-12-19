---
name: craft-admin-workspace
description: >-
  Calm, Apple/Linear-grade operational admin dashboard, back-office console, and B2B client
  portal (airy cloud-canvas + pure-white elevated cards, floating 56px icon rail + pill sub-nav,
  6-hue low-saturation semantic badges, tabular-nums tables/KPIs, URL-synced slide-over inspector
  drawer, accessible swimlanes/kanban — distilled from AYTalent, Irth Studio & AY Inbox).
  Auto-use whenever building or redesigning admin consoles, management backends, CRM/ops portals,
  approval/ticketing systems, or multi-tenant SaaS dashboards. For 3-pane AI content generators
  or AI document-parsing studios, use ai-studio-workbench instead; for marketing sites, use one
  of the landing-page skills.
---

# Craft Admin Workspace

Build operational admin consoles and SaaS dashboards that feel like bespoke, calm consumer-grade software rather than cluttered default component-library tables.

## Core Aesthetic & Anti-Bloat Rules

1. **Crisp Neutral Elevation (Airy Cloud Canvas + Pure-White Elevated Cards — Zero Muddy Grey Boxes)**:
   Never stack harsh `1px solid #d1d5db` boxes everywhere, and **never invert elevation by painting large KPI tiles or chart panels with dingy warm-grey (`#f6f5f1`) on top of pure white (`#ffffff`)** — inverted grey blocks look sunken and muddy (especially alongside colorful product/platform icons or on narrow viewports). Establish a **crisp light-on-mist hierarchy**:
   - **Tier 0 (Workspace Canvas `--shell`)**: Airy, zero-cast cool-neutral cloud mist `#f7f8fa` (dark mode `#0b0d10`) — consistent across desktop, tablet, and mobile.
   - **Tier 1 (Elevated Chrome & Content Cards `--card` / `--canvas`)**: Pure crisp `#ffffff` (dark mode `#13161b`) for floating icon rails, sticky context bars, KPI cards, chart panels, tables, and drawers, edged with ultra-fine hairlines (`1px solid rgb(15 23 42 / 0.075)`) and whisper-light shadows (`0 1px 2px rgb(15 23 42 / 0.04)`).
   - **Tier 2 (Small Recessed Chrome `--well`)**: Clean cool-neutral `#f2f4f7` (dark mode `#1a1e25`) reserved **strictly for small UI pockets** — segmented control tracks, input wells, table hover rows, code blocks, and Kanban column troughs that house crisp `#ffffff` item cards.
2. **Replace Bloated 240px Dark Sidebars with Modern Navigation Shells**:
   Choose one of two clean shells based on navigation depth:
   - **Floating Icon Rail + Top Pill Sub-Nav** *(best for <= 6 top domains)*: A detached `56px` floating pure-white pill rail on the left (primary icons top, utilities/avatar bottom) + a floating pure-white top context bar (`Section / [Pill Tab 1] [Pill Tab 2] [Active Pill]`) with a `⌘K` search capsule on the right.
   - **Quiet Editorial Sidebar** *(best for multi-section ops)*: `220px` light neutral rail with understated uppercase group headers (`MAIN`, `WORKSPACE`), clean icon+label rows, and a crisp white elevated pill with hairline stroke for the active item (never loud full-bleed blue bars).
3. **Quiet Inline Summaries over Loud Rainbow KPI Boxes**:
   Keep page headers crisp (`26px–32px`, `font-weight: 500`, tight tracking `-0.03em`) with a compact inline status line directly below (`4 This Week · 3 approved · 1 pending · 1 in-review`) and 4 crisp pure-white KPI cards (`26px` medium `tabular-nums` figures, whisper-light elevation).
4. **Low-Saturation Semantic Pill Badges**:
   Never paint entire cards red/green/orange. Restrict status color to compact `20px–24px` pill badges pairing **clean pastel wash backgrounds with high-contrast dark same-hue text** (AA compliant).
5. **Quiet Empty States & Keyboard-First Density**:
   Empty swimlanes/tables stay calm: a crisp white card with dashed hairline border (`--line-strong`) and centered muted copy (*"No items yet"*) or CSS `:empty::before` drop zones — never oversized cartoon clipart. Support `Cmd+K` command search, `/` search focus, keyboard row navigation (`j`/`k` + `Enter`), and `tabular-nums` alignment on all numeric/date/currency columns.

---

## 1. Admin Design Tokens (`:root`)

```css
:root,
[data-theme="light"] {
  /* Crisp Cool-Neutral Elevation (Zero Yellow/Muddy Cast) */
  --shell: #f7f8fa;            /* Tier 0: Airy cloud-mist workspace background */
  --canvas: #ffffff;           /* Tier 1: Pure-white floating chrome & drawers */
  --card: #ffffff;             /* Tier 1: Pure-white elevated KPI, chart & table cards */
  --well: #f2f4f7;             /* Tier 2: Small tracks, inputs, row hover, code blocks */
  --well-hover: #e7ebf0;

  /* Crisp Slate-Charcoal Ink & Hairlines */
  --ink: #0f172a;
  --ink-2: #525866;
  --quiet: #86909c;
  --faint: #cbd2dc;
  --line: rgb(15 23 42 / 0.075);
  --line-strong: rgb(15 23 42 / 0.14);

  /* Single Brand Primary Action (Adapt per product: emerald / ember / indigo / ink) */
  --brand: #107c4e;
  --brand-hover: #0d6841;
  --brand-wash: #ecfdf5;
  --brand-ink: #047857;
  --brand-fg: #ffffff;

  /* 6-Hue Low-Saturation Semantic Badge Tokens (AA Compliant) */
  --st-ok-bg: #ecfdf5;   --st-ok-tx: #047857;   /* Approved / Active / Paid */
  --st-warn-bg: #fffbeb; --st-warn-tx: #b45309; /* Pending / Expiring */
  --st-err-bg: #fef2f2;  --st-err-tx: #b91c1c;  /* Failed / Overdue / Revoked */
  --st-info-bg: #eff6ff; --st-info-tx: #1d4ed8; /* Synced / Scheduled */
  --st-ai-bg: #f5f3ff;   --st-ai-tx: #6d28d9;   /* In-Review / AI / Sandbox */
  --st-mute-bg: #f3f4f6; --st-mute-tx: #4b5563; /* Draft / Archived */

  /* Whisper-Light Crisp Elevation Shadows */
  --sh-card: 0 1px 2px rgb(15 23 42 / 0.04), 0 1px 1px rgb(15 23 42 / 0.02);
  --sh-card-hover: 0 8px 20px -10px rgb(15 23 42 / 0.14), 0 2px 6px -2px rgb(15 23 42 / 0.05);
  --sh-rail: 0 2px 10px -2px rgb(15 23 42 / 0.07), 0 0 0 1px var(--line);
  --sh-drawer: -12px 0 36px -14px rgb(15 23 42 / 0.16), 0 0 0 1px var(--line);

  /* Typography */
  --font-sans: "Geist", "Inter", -apple-system, BlinkMacSystemFont, "HarmonyOS Sans SC", "PingFang SC", sans-serif;
  --font-mono: "Geist Mono", "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;

  /* Radii & Motion */
  --r-canvas: 20px;
  --r-well: 16px;
  --r-card: 12px;
  --ease: cubic-bezier(0.2, 0.7, 0.2, 1);
}

[data-theme="dark"] {
  --shell: #0b0d10;
  --canvas: #13161b;
  --card: #13161b;
  --well: #1a1e25;
  --well-hover: #222832;

  --ink: #f1f5f9;
  --ink-2: #94a3b8;
  --quiet: #64748b;
  --faint: #334155;
  --line: rgb(255 255 255 / 0.08);
  --line-strong: rgb(255 255 255 / 0.15);

  --brand: #34d399;
  --brand-hover: #4ade80;
  --brand-wash: rgb(52 211 153 / 0.14);
  --brand-ink: #6ee7b7;
  --brand-fg: #052e1c;
}
```

---

## 2. Core Layout & Component Patterns

> **Tailwind CSS v4 Guardrail**: Always wrap custom component patterns (`.admin-shell`, `.icon-rail`, `.kpi`, etc.) inside `@layer components { ... }` so Tailwind responsive utility classes (`hidden lg:flex`) are never overridden by unlayered custom CSS.

### A. Floating Icon Rail + Top Pill Context Bar
```css
@layer components {
  .admin-shell {
    min-height: 100dvh;
    background: var(--shell);
  }
  .icon-rail { display: none; }

  @media (min-width: 1024px) {
    .admin-shell {
      display: grid;
      grid-template-columns: 74px minmax(0, 1fr);
      padding: 12px 16px 12px 10px;
      gap: 10px;
      align-items: start;
    }
    .icon-rail {
      position: sticky;
      top: 12px;
      height: calc(100dvh - 24px);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      padding: 4px 0;
    }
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

  .workspace-topbar {
    background: color-mix(in srgb, var(--canvas) 96%, transparent);
    border: 1px solid var(--line);
    border-radius: 16px;
    box-shadow: var(--sh-card);
    backdrop-filter: blur(6px);
  }

  .top-subnav {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-wrap: wrap;
  }
  .subnav-pill {
    height: 32px;
    padding: 0 13px;
    border-radius: 999px;
    border: 1px solid transparent;
    background: transparent;
    color: var(--ink-2);
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
  }
  .subnav-pill[aria-current="page"] {
    background: var(--ink);
    color: var(--canvas);
    border-color: var(--ink);
  }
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
  color: var(--canvas);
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

### C. Elevated Pure-White KPI Strip & Data Table Discipline
```css
.kpis {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}
.kpi {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: var(--r-well);
  box-shadow: var(--sh-card);
  padding: 16px 18px;
  display: grid;
  gap: 6px;
}
.kpi .label { color: var(--ink-2); font-size: 12.5px; font-weight: 500; }
.kpi .val   { font-size: 26px; font-weight: 500; letter-spacing: -.03em; font-variant-numeric: tabular-nums; }
.kpi .meta  { color: var(--quiet); font-size: 11.5px; font-variant-numeric: tabular-nums; }

/* High-craft Data Table (sits inside a pure-white --card panel) */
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
  padding: 11px 14px;
  border-bottom: 1px solid var(--line);
  white-space: nowrap;
}
.data-table td {
  padding: 12px 14px;
  border-bottom: 1px solid var(--line);
  color: var(--ink);
  vertical-align: middle;
}
.data-table tbody tr:hover { background: var(--shell); }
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
  border: 1px solid var(--line);
  border-radius: var(--r-card);
  padding: 12px 14px;
  box-shadow: var(--sh-card);
  transition: box-shadow .15s var(--ease), border-color .15s var(--ease);
}
.item-card:hover { border-color: var(--line-strong); box-shadow: var(--sh-card-hover); }
```

---

## 3. Operational UX Essentials

1. **Slide-Over Inspector Drawer (Keep Context)**: Clicking a table row or delivery card opens a right-hand slide-over drawer (`--sh-drawer`, `440px–560px`) instead of navigating away and losing scroll/filter state. Drive the slide-in with a **single** GPU-composited transition (`will-change-transform`) — never layer a keyframe animation on top of a framework `Transition` on the same element.
2. **Inline Toolbar Cohesion**: Put Search input + Type dropdown + Date-range pill + Primary CTA on one aligned row (`border-radius: 999px` or `10px`, uniform heights `36px`).
3. **Zero-Jitter Loading & Optimistic Actions**: Use subtle skeleton bars matching exact row heights, optimistic toggles for status changes, and non-blocking bottom-right toast confirmations.
4. **Responsive Collapse**: Below `1024px`, hide the icon rail cleanly (`display: none` inside `@layer components`) and switch to a top hamburger drawer + fixed bottom tab bar, stack KPI grids to `2×2`, and wrap wide tables in horizontal scroll containers.

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH operational typography & `next/font` setup, sub-220ms workspace micro-motion & skeleton CSS, URL-synced inspector drawer & filter architecture, optimistic rollback patterns, and responsive breakpoints.

## 5. Verification Checklist
- [ ] Crisp airy cloud canvas (`--shell: #f7f8fa`) with pure-white elevated cards (`--card: #ffffff`) — zero dingy grey KPI/chart blocks on white.
- [ ] All custom CSS classes are wrapped in `@layer components` so Tailwind responsive utilities (`hidden lg:flex`) work reliably below `1024px`.
- [ ] Every numeric metric, ID, timestamp, and currency column uses `font-variant-numeric: tabular-nums` (and right alignment in tables).
- [ ] Status badges use low-saturation wash backgrounds + AA-contrast dark text (never glaring neon fills).
- [ ] Row/card details open smoothly in a slide-over drawer without breaking list filters, and URL deep links (`?item=...`) survive initial async data loads.
- [ ] Empty states, hover states, focus-visible rings, and keyboard shortcuts (`/` or `Cmd+K` search, `Escape` to close drawers) all work cleanly.
