# Typography, Motion & Engineering Architecture — AI Studio Workbench

Deep technical reference for `ai-studio-workbench` (distilled from ViralBrain SaaS and Ordrix AI).

---

## 1. Studio Typography System & Zero-CLS Loading

Balances crisp structured control labels on the left pane with authentic WYSIWYG content typography on the right canvas and mono telemetry at the top:

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Studio Header** | `--font-sans` | `Geist` / `Plus Jakarta Sans` | `Geist` + `HarmonyOS Sans SC` / `PingFang SC` | `20px–24px` / `1.2` / `-0.025em` | `600` |
| **Step & Card Titles** | `--font-sans` | `Geist` / `Plus Jakarta Sans` | Same | `13px–14.5px` / `1.3` / `-0.01em` | `600` |
| **Form Inputs & Preview** | `--font-sans` | `Geist` / `Inter` | Same | `13.5px–14.5px` / `1.55` | `400` / `500` |
| **Step Badges & Telemetry** | `--font-mono` | `Geist Mono` | `Geist Mono` / `JetBrains Mono` | `11px–12.5px`, `tabular-nums` (`01`, `v1/3`, `318`) | `500` / `600` |

### Next.js Font Setup
```ts
import { Geist, Geist_Mono, Plus_Jakarta_Sans } from 'next/font/google';

export const geist = Geist({ subsets: ['latin'], variable: '--font-sans', display: 'swap' });
export const jakarta = Plus_Jakarta_Sans({ subsets: ['latin'], variable: '--font-display', display: 'swap' });
export const geistMono = Geist_Mono({ subsets: ['latin'], variable: '--font-mono', display: 'swap' });
```

---

## 2. AI Studio Motion & Streaming Feedback Mechanics

AI workbenches must make latency feel alive, transparent, and interruptible:

```css
/* Collapsible numbered step section using CSS Grid 0fr -> 1fr */
.step-body {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transition: grid-template-rows .24s cubic-bezier(.4, 0, .2, 1), opacity .2s ease;
}
.step-body > div { overflow: hidden; }
.step-section.is-open .step-body { grid-template-rows: 1fr; opacity: 1; }

/* Live AI streaming caret inside preview canvas */
@keyframes caret-blink { 50% { opacity: 0; } }
.stream-caret {
  display: inline-block;
  width: 2px;
  height: 1.05em;
  vertical-align: -0.15em;
  background: var(--brand);
  margin-left: 2px;
  animation: caret-blink .85s steps(1) infinite;
}

/* AI boost / image generation shimmer sweep */
@keyframes ai-shimmer {
  0%   { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
.is-generating {
  background: linear-gradient(90deg, var(--field) 25%, var(--brand-wash) 50%, var(--field) 75%);
  background-size: 200% 100%;
  animation: ai-shimmer 1.6s linear infinite;
}

/* Floating action dock entrance */
@keyframes dock-up { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
.action-dock { animation: dock-up .28s cubic-bezier(.22, 1, .36, 1) both; }

@media (prefers-reduced-motion: reduce) {
  .step-body, .stream-caret, .is-generating, .action-dock { animation: none !important; transition: none !important; }
}
```

---

## 3. Studio State Machine & Engineering Architecture

### Recommended 3-Pane Modular Structure
```text
src/
├── styles/
│   ├── tokens.css                  # Cool-neutral studio surfaces + dock action palette
│   └── studio.css                  # 3-pane independent scroll grid, 3x3 picker, sticky dock
├── store/
│   └── useStudioStore.ts           # Mode (build|chat), sourceType, versions[], activeVersionIdx, streamStatus
├── components/
│   ├── TopModeBar.tsx              # Centered pill mode switcher + upgrade/search
│   ├── StudioSidebar.tsx           # Collapsible quiet nav + bottom quick-access circles
│   ├── ConfigPane/
│   │   ├── ModeToggle.tsx          # Build vs Chat segmented pill
│   │   ├── StepAccordion.tsx       # Numbered 01/02/03 collapsible sections
│   │   └── SourcePickerGrid.tsx    # 3x3 visual radio card grid (aria-pressed)
│   ├── PreviewPane/
│   │   ├── VersionToolbar.tsx      # < > v1/N · Length: 318 · Copy / Edit / New
│   │   ├── AiBoostCards.tsx        # Companion one-click Boost / Generate Image pills
│   │   ├── WysiwygCanvas.tsx       # Authentic live preview + drag-drop media upload
│   │   └── FloatingActionDock.tsx  # Sticky frosted pill dock (Publish/Schedule/Re-Analyze/Draft)
│   └── Onboarding/
│       ├── VerticalPillStepper.tsx # Far-left 1..5 vertical oval progress rail
│       └── DualPathChoice.tsx      # AI Automated (Recommended) vs Manual Entry cards
└── lib/
    └── streamController.ts         # AbortController-backed SSE/stream parser with clean Cancel
```

### Core Engineering Patterns
1. **Non-Destructive Version Stack (`versions[]`)**: Every *Generate*, *Boost*, or *Re-Analyze* appends a new snapshot (`{ id, content, mediaUrl, createdAt, promptMeta }`) instead of overwriting `v1`. Users freely scrub `< > v2/3` without fear.
2. **Interruptible Streaming (`AbortController`)**: Always expose a live *Stop generating* button during SSE/token streaming and keep the partial output intact as an editable draft on abort.
3. **Independent Scroll Discipline**: Lock `.studio-app { height: 100dvh }` and set `min-height: 0; overflow-y: auto;` on each pane individually so scrolling long form controls never shifts the top mode bar or right-hand preview canvas.
4. **Dual-Path Document Ingestion State Machine (Ordrix Pattern)**:
   `idle` → `uploading` → `extracting` (animated progress + preview of uploaded PDF/image on left) → `review` (editable extracted fields on right with confidence badges) → `confirmed`.
5. **Responsive Collapse**:
   - `<= 1180px`: Collapse left `220px` sidebar into toggleable slide-over drawer.
   - `<= 860px`: Replace 2-column Config + Preview split with a sticky top segmented control (`Configure` | `Preview`) and shrink the floating dock to icon + short labels.
