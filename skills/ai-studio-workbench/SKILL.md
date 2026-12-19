---
name: ai-studio-workbench
description: >-
  Approachable, high-craft AI creation studio, document/data ingestion workbench, and guided
  multi-step SaaS app (independent-scroll 3-pane studio: quiet sidebar + Build/Chat toggle +
  numbered 01/02 steps + 3x3 card picker + live WYSIWYG preview pane with v1/N version stack,
  AI boost micro-cards, frosted floating action dock, and dual-path AI-vs-manual onboarding —
  distilled from ViralBrain SaaS & Ordrix AI). Auto-use when building AI content/code generators,
  copilot studios, invoice/PDF/document AI parsers, or complex multi-step creator/agent consoles.
  For traditional CRUD tables, ops portals, and admin dashboards, use craft-admin-workspace instead.
---

# AI Studio Workbench & Guided SaaS Console

Design complex AI-powered applications that feel **effortless and approachable without hiding power**. Instead of dumping users into a blank chat box or an intimidating 40-field settings page, pair **structured numbered controls on the left** with a **live WYSIWYG output canvas on the right**, anchored by quick AI enhancement cards and a floating action dock.

## Core Design Principles

1. **Dual-Mode Creation (`Build` vs. `Chat`)**: Give users a prominent top segmented switch between structured guided creation (`Build`) and freeform conversation (`Chat`), so beginners aren't paralyzed by a blank prompt and power users aren't boxed in.
2. **Numbered Progressive Sections (`01`, `02`, `03`)**: Break dense AI configuration into collapsible numbered steps with crisp circular tint badges (`01 Pick a Starting Point` → `02 Add Context` → `03 Refine Output`).
3. **3×3 Visual Source Picker Grid over Boring Dropdowns**: Replace `<select>` dropdowns for input sources/templates with a tactile `3×3` square card grid — each card carrying a clean icon, bold 2-word title, and 1-line subtitle, with an active brand ring (`border: 1.5px solid var(--brand)`).
4. **Live Split-Pane Preview + Top Version Bar + Bottom Floating Dock**:
   - **Top micro-toolbar**: Version arrows (`< > v1/3`), live telemetry (`Length: 318`), and instant actions (`Copy`, `Edit`, `New`).
   - **AI Enhancement Micro-Cards**: Two horizontal white pill-cards directly above the preview (*"Suggestions → Boost"*, *"Generate Image → Generate"*) with subtle colored circular icon badges.
   - **Center WYSIWYG Preview**: Renders the output inside an authentic, realistic frame (social post, email, invoice record, or structured JSON/preview) with inline drag-and-drop media upload.
   - **Bottom Floating Action Dock**: A centered row of distinct high-intent pill buttons (`Publish` in brand primary, `Schedule` in warm amber/orange, `Re-Analyze` in deep navy, `Save Draft` in charcoal) pinned smoothly at the bottom of the right pane.
5. **Dual-Path AI-First Onboarding (Ordrix Pattern)**: For setup/import screens, use a vertical numbered pill stepper on the far left (`✓ → 2 → 3 → 4 → 5`) and present **2 generous side-by-side choice cards**:
   - **Left (`Recommended` pill badge)**: AI automated ingestion (*"Upload an invoice/file and we'll extract & pre-fill automatically"*), illustrated with a subtle floating UI mini-diagram.
   - **Right**: Clean manual fallback (*"Prefer to do it yourself? Enter details manually"*).

---

## 1. Studio Workbench Design Tokens (`:root`)

```css
:root {
  /* Cool-Neutral Studio Surfaces */
  --shell: #eff1f4;           /* Outer application canvas & preview well */
  --sidebar: #f6f7f9;         /* Quiet left navigation rail */
  --panel: #ffffff;           /* Active form column & preview cards */
  --field: #f3f4f6;           /* Soft recessed inputs & unselected controls */
  --line: #e5e8ee;
  --line-hover: #cfd5df;

  /* Ink */
  --ink: #0f172a;
  --ink-2: #475569;
  --muted: #7c8799;

  /* Action Palette (Clear functional separation in Floating Dock) */
  --brand: #0b6bcb;           /* Primary Publish / Active Selection */
  --brand-wash: #edf5ff;
  --accent-warm: #e06b00;     /* Schedule / Secondary High-Priority */
  --accent-deep: #0b3b66;     /* Re-Analyze / AI Re-run */
  --accent-dark: #111827;     /* Save Draft / Neutral Commit */
  --accent-ai: #7c3aed;       /* AI Magic / Image Generation icon badge */

  /* Radii & Depth */
  --r-pane: 20px;
  --r-card: 14px;
  --r-pill: 999px;
  --sh-float: 0 8px 24px -10px rgb(15 23 42 / 0.14), 0 0 0 1px var(--line);
  --sh-preview: 0 12px 32px -16px rgb(15 23 42 / 0.12), 0 0 0 1px var(--line);

  /* Typography */
  --font-sans: "Geist", "Plus Jakarta Sans", system-ui, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, SFMono-Regular, monospace;
}
```

---

## 2. Core Workbench Architecture CSS

### A. 3-Pane Studio Shell (Top Nav + Left Sidebar + Config Column + Live Preview)
```css
.studio-app {
  height: 100dvh;
  display: grid;
  grid-template-rows: 60px minmax(0, 1fr);
  background: var(--shell);
  color: var(--ink);
  font-family: var(--font-sans);
}

.studio-topbar {
  display: grid;
  grid-template-columns: 220px 1fr auto;
  align-items: center;
  padding: 0 18px;
  gap: 16px;
}

/* Centered 3-tab primary mode switcher: Dashboard / Studio / Calendar */
.mode-tabs {
  justify-self: center;
  background: var(--panel);
  padding: 4px;
  border-radius: var(--r-pill);
  display: inline-flex;
  gap: 4px;
  box-shadow: 0 1px 3px rgb(15 23 42 / 0.06);
}
.mode-tab {
  height: 34px;
  padding: 0 16px;
  border-radius: var(--r-pill);
  border: 0;
  background: transparent;
  color: var(--ink-2);
  font-size: 13.5px;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}
.mode-tab.is-active { background: var(--brand); color: #fff; }

/* Main 3-column body: Sidebar | Scrollable Form | Fixed Preview Canvas */
.studio-body {
  display: grid;
  grid-template-columns: 220px minmax(340px, 440px) minmax(0, 1fr);
  min-height: 0;
  gap: 0;
}

.studio-sidebar {
  padding: 16px 14px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow-y: auto;
}

.studio-controls {
  background: var(--panel);
  border-radius: var(--r-pane) var(--r-pane) 0 0;
  padding: 22px 20px;
  overflow-y: auto;
  border: 1px solid var(--line);
  border-bottom: 0;
}

.studio-preview-pane {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 14px 24px 86px; /* Reserve bottom space for floating dock */
  overflow-y: auto;
  gap: 14px;
}
```

### B. Numbered Step Headers & 3×3 Source Picker Grid
```css
.step-head {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 20px 0 12px;
  font-size: 14px;
  font-weight: 600;
}
.step-num {
  width: 24px;
  height: 24px;
  border-radius: 999px;
  background: var(--brand-wash);
  color: var(--brand);
  font: 600 11px/1 var(--font-mono);
  display: grid;
  place-items: center;
}

.picker-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}
.picker-card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--r-card);
  padding: 14px 10px;
  text-align: center;
  display: grid;
  justify-items: center;
  gap: 6px;
  cursor: pointer;
  transition: border-color .15s ease, box-shadow .15s ease, background .15s ease;
}
.picker-card:hover { border-color: var(--line-hover); }
.picker-card[aria-pressed="true"] {
  border: 1.5px solid var(--brand);
  background: var(--brand-wash);
}
.picker-card b { font-size: 12.5px; font-weight: 600; }
.picker-card small { font-size: 11px; color: var(--muted); line-height: 1.3; }
```

### C. Floating Multi-Action Dock (Pinned to Preview Pane)
```css
.action-dock {
  position: sticky;
  bottom: 16px;
  margin: auto auto 0;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px;
  border-radius: var(--r-pill);
  background: color-mix(in srgb, var(--panel) 88%, transparent);
  backdrop-filter: blur(12px);
  box-shadow: var(--sh-float);
}
.dock-btn {
  height: 38px;
  padding: 0 16px;
  border-radius: var(--r-pill);
  border: 0;
  color: #fff;
  font-size: 13px;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 7px;
  cursor: pointer;
}
```

### D. Dual-Path AI-First Onboarding Card & Vertical Pill Stepper (Ordrix Pattern)
- **Far-left vertical pill rail**: Stacked `40px × 64px` oval pills — completed steps filled with subtle brand gradient + check icon, current step outlined in brand hue with bold number, future steps muted on `#f7f7f9`.
- **Two centered choice cards**: Equal `1fr 1fr` grid on recessed `#f7f7f9` (`border-radius: 20px`, `padding: 20px`), each containing a subtle illustration top, title + optional `Recommended` pill, 2-line description, and an inner white action card (`border-radius: 14px`) at the bottom.

---

## 3. AI-Specific UX Micro-Patterns

1. **Always Show Version History & Character/Token Telemetry**: Display `v1/3 · Length: 318` in `tabular-nums` mono so users never fear losing a good generation when clicking *Re-Analyze* or *Boost*.
2. **Inline AI Suggestions Without Overwriting**: Place one-click enhancement pills (*Boost*, *Shorten*, *Change Tone*, *Generate Image*) as companion cards above the preview, streaming edits cleanly or creating `v2`.
3. **Transparent Extraction Review (Document / Invoice AI)**: Whenever AI parses uploaded files (PDFs, receipts, CSVs), render the source file on the left and editable extracted fields on the right with subtle confidence pills — never make AI output a black box.
4. **Responsive Collapse**: Below `1180px`, collapse the left sidebar into a slide-over drawer; below `860px`, replace the 2-column split with a top segmented switcher (`Configure` | `Preview`).

## 4. Deep Typography, Motion & Engineering Reference
> Read [references/engineering-and-motion.md](./references/engineering-and-motion.md) for the complete EN/ZH studio typography scale, CSS Grid `0fr -> 1fr` step accordions, streaming caret & AI shimmer keyframes, non-destructive `versions[]` + `AbortController` SSE state machine, and 3-pane project architecture.

## 5. Verification Checklist
- [ ] Left control column and right preview canvas scroll independently (`min-height: 0; overflow-y: auto`) without whole-page layout jank.
- [ ] Numbered step headers (`01`, `02`), `3×3` source card picker, and `Build / Chat` mode toggle keep complexity structured.
- [ ] Version counter (`v1/N`) and character/token counts use monospace `tabular-nums`.
- [ ] Bottom floating action dock uses frosted backdrop blur and distinct semantic button hierarchy (primary publish vs. schedule vs. re-run vs. draft).
- [ ] Onboarding / import flows offer a clear AI-automated `Recommended` path beside a frictionless manual fallback.
