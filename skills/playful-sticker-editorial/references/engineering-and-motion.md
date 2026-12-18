# Typography, Motion & Engineering Architecture — Playful Sticker-Editorial

Deep technical reference for `playful-sticker-editorial` (distilled from `aylistcle.com`).

---

## 1. Typography System & Zero-CLS Loading

The magic of this style comes from the **tension between punchy condensed headlines (`Archivo`) and warm rounded-geometric body copy (`Figtree`)**:

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display H1** | `--fd` | `Archivo` (Variable) | `Archivo` + `Alibaba PuHuiTi` / `Noto Sans SC` | `clamp(42px, 28px + 3vw, 76px)` / `1.02` / `-0.03em` | `700` / `800` |
| **Section H2** | `--fd` | `Archivo` | Same | `clamp(30px, 22px + 1.8vw, 52px)` / `1.06` / `-0.025em` | `700` |
| **Body & Cards** | `--fb` | `Figtree` (Variable) | `Figtree` + `PingFang SC` / `Noto Sans SC` | `16px–18px` / `1.55` | `400` / `500` |
| **Sticker Badges / Tags** | `--fb` | `Figtree` | Same | `12px–13.5px` / `1` | `600` |

### Accessible Split-Character Heading Helper
Never break screen readers or SEO when splitting headlines for staggered animation:
```tsx
export function SplitHeading({ as: Tag = 'h1', text, className = '' }: { as?: 'h1'|'h2'; text: string; className?: string }) {
  let idx = 0;
  return (
    <Tag className={`split ${className}`} aria-label={text}>
      {text.split(' ').map((word, wi) => (
        <span key={wi} className="wd" aria-hidden="true">
          {[...word].map((ch, ci) => (
            <span key={ci} className="ch" style={{ '--d': `${idx++ * 18}ms` } as React.CSSProperties}>
              {ch}
            </span>
          ))}
          {'\u00A0'}
        </span>
      ))}
    </Tag>
  );
}
```

---

## 2. Motion Choreography & Pure-CSS Master Clock

### Curve Vocabulary
- `--out: cubic-bezier(.16, 1, .3, 1)` — silky exponential deceleration for headlines and card reveals.
- `--spring: cubic-bezier(.34, 1.45, .64, 1)` — intentional `1.45` overshoot for playful sticker snaps, hover lifts, and pill clicks.
- `--ease: cubic-bezier(.2, .75, .2, 1)` — balanced transition for stage elements.

### Choreographing 10s Looping Dioramas Without JS Timers
Keep all animated elements inside a diorama locked to one master duration `--T: 10s`:
- Assign percentage windows across the `0%–100%` cycle (e.g. `16%–30%` card arc-in, `35%–60%` match ring pulse, `70%–85%` badge confirm, `92%–100%` clean reset).
- Use `IntersectionObserver` to toggle `.is-playing` on each `.mstage` so off-screen looping keyframes pause (`animation-play-state: paused`) and save GPU/battery:

```css
.mstage * { animation-play-state: paused; }
.mstage.is-playing * { animation-play-state: running; }
.mstage:hover * { animation-play-state: paused; }

@media (prefers-reduced-motion: reduce) {
  .mstage * { animation: none !important; }
  .split .ch { opacity: 1 !important; transform: none !important; filter: none !important; transition: none !important; }
}
```

---

## 3. Production Engineering Architecture

### Recommended Structure (Next.js App Router + Tailwind v4 / Modular CSS)
```text
src/
├── app/
│   ├── layout.tsx          # next/font Archivo + Figtree variables on <html>
│   └── page.tsx            # Server Component assembling sections
├── styles/
│   ├── tokens.css          # Pastel surfaces, electric accents, spring curves
│   ├── stages.css          # atan2/tan .mstage scaling + --T: 10s keyframes
│   └── stickers.css        # --rot alternating tilted cards + split text
└── components/
    ├── SplitHeading.tsx    # Minimal client IntersectionObserver reveal
    ├── MotionStage.tsx     # Wrapper pausing CSS animations when off-screen
    └── StickerStack.tsx    # Responsive tilted card showcase
```

### Engineering Guardrails
1. **`atan2()` fallback**: Modern Chrome/Safari/Firefox support CSS `atan2()`/`tan()`. Provide a graceful fallback (`@supports not (width: calc(1px * tan(45deg))) { .mstage > .ab { width: 100%; height: auto; transform: none; } }`) so older engines never break.
2. **Strict GPU compositing**: Animate only `transform`, `opacity`, and `filter` (blur only on short one-shot headline entrances, never on infinite loops).
3. **Responsive breakpoints**:
   - `<= 1024px`: Reduce tilted card horizontal offsets (`margin-inline: 4%`).
   - `<= 767px`: Reset `--rot: 0deg`, stack `.bc` to 1 column, cap `.mstage` height cleanly.
4. **Paste-safe typography**: Because split-character spans carry `aria-hidden="true"` and the parent carries `aria-label`, always ensure headings remain selectable or replace spans cleanly after reveal if copy-pasting matters.
