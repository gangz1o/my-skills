# Typography, Motion & Engineering Architecture — Swiss Authority Agency

Deep technical reference for `swiss-authority-agency` (distilled from `ayrank.com`).

---

## 1. Typography System & Zero-CLS Loading

High-authority Swiss layouts rely on **dramatic size contrast** (huge crisp display H1 vs. tight, disciplined metadata) and **pure monochrome legibility**:

| Role | Token | EN Stack | ZH / Bilingual Stack | Scale & Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Authority H1** | `--font-display` | `Plus Jakarta Sans` | `Plus Jakarta Sans` + `Source Han Sans SC` / `Noto Sans SC` | `clamp(48px, 32px + 3.4vw, 84px)` / `0.98` / `-0.04em` | `700` |
| **Thesis H2** | `--font-display` | `Plus Jakarta Sans` | Same | `clamp(30px, 24px + 1.6vw, 48px)` / `1.08` / `-0.03em` | `600` |
| **Executive Copy** | `--font-body` | `Inter` | Same | `16px–18px` / `1.6`, max-width `60ch` | `400` / `500` |
| **Indices & Metrics** | `--font-mono` | `Geist Mono` / System Mono | Same | `12px–14px`, `tabular-nums`, uppercase labels `0.08em` | `500` / `600` |

---

## 2. Motion Choreography & Conversion Interactions

Every animation signals **momentum, authority, and proof** — zero bouncy or playful overshoot:

### Viewport-Triggered Citation & Reveal Observer
Use a single shared `IntersectionObserver` (`threshold: 0.2`, `once: true`) to trigger `.is-visible` on `fade-up` blocks and `.is-active` on the `cq-travel` + `cq-cited` citation proof badge:

```js
const io = new IntersectionObserver((entries) => {
  for (const e of entries) {
    if (!e.isIntersecting) continue;
    e.target.classList.add('is-visible');
    io.unobserve(e.target); // Cleanly release observer after one-shot reveal
  }
}, { threshold: 0.2, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('[data-reveal]').forEach(el => io.observe(el));
```

### Complete Motion Set
```css
[data-reveal] { opacity: 0; transform: translateY(22px); }
[data-reveal].is-visible { animation: fade-up .65s var(--ease-swiss) both; }

/* Staggered sibling indices via inline --stagger: 0, 1, 2... */
[data-reveal].is-visible { animation-delay: calc(var(--stagger, 0) * 70ms); }

@media (prefers-reduced-motion: reduce) {
  [data-reveal], .hero-showcase, .citation-badge {
    opacity: 1 !important;
    transform: none !important;
    translate: none !important;
    animation: none !important;
  }
  .marquee-track { animation: none !important; }
}
```

---

## 3. Production Engineering Architecture

### Recommended Structure (Next.js App Router + Tailwind v4 + GEO/SEO)
```text
src/
├── app/
│   ├── layout.tsx              # Fonts, Organization + Service JSON-LD, analytics
│   ├── page.tsx                # 9-section conversion funnel (RSC)
│   └── [service|case]/page.tsx # Proof case studies & programmatic GEO pages
├── styles/
│   ├── theme.css               # Monochrome stone ladder + single #ed0d00 vermilion
│   └── motion.css              # hero-card-rise, cq-travel, cq-cited, fade-up, marquee
└── components/
    ├── CitationProofCard.tsx   # Client island: animated AI shortlist & citation pulse
    ├── WeekByWeekTimeline.tsx  # Server-rendered structured deliverable roadmap
    ├── TacticalTenGrid.tsx     # 01–10 monospace-indexed execution grid
    └── DiagnosticCta.tsx       # High-intent audit/domain input form
```

### Engineering & Conversion Guardrails
1. **Color restraint lint rule**: Audit CSS/components so `#ed0d00` appears ONLY on primary CTAs, active citation pulses, and critical emphasis rules — never as large background walls.
2. **Fast LCP Hero**: Render the Hero headline and proof card structure in SSR HTML so the browser paints immediately, with `hero-card-rise` running on the GPU compositor (`translate` + `opacity`).
3. **Verifiable trust architecture**: Pair `Organization`, `Service`, and `FAQPage` JSON-LD schemas with real methodology dates and measurable client metrics in `tabular-nums`.
4. **Responsive breakpoints**:
   - `<= 1024px`: Stack the binary contrast block and 10-point grid from 2/5 columns into clean 1/2-column grids.
   - `<= 767px`: Keep primary vermilion CTA full-width in Hero and Final CTA; make Week-by-Week timeline vertically scannable with sticky week labels.
