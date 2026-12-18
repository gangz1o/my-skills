# GEO / Programmatic SEO, Responsive Architecture & Privacy Analytics Reference

Deep-mined production growth, discoverability, responsive degradation, and zero-cookie telemetry patterns from `freefall.run`.

---

## 1. GEO (Generative Engine Optimization) & AI Crawler Readiness

Modern product sites must serve both humans and AI search engines (ChatGPT Search, Perplexity, Claude, Google AI Overviews) without polluting the brand voice.

### A. Explicit AI Crawler Allow-List (`robots.txt`)
Explicitly welcome major search and AI retrieval bots:
```txt
User-Agent: Googlebot
User-Agent: Bingbot
User-Agent: OAI-SearchBot
User-Agent: ChatGPT-User
User-Agent: GPTBot
User-Agent: PerplexityBot
User-Agent: ClaudeBot
User-Agent: Claude-User
User-Agent: Claude-SearchBot
User-Agent: Google-Extended
User-Agent: Applebot
User-Agent: Applebot-Extended
Allow: /

User-Agent: *
Allow: /

Host: https://yourdomain.com
Sitemap: https://yourdomain.com/sitemap.xml
```

### B. Citation-Grade `/llms.txt`
Do **not** dump raw marketing copy into `/llms.txt`. Structure it as an objective, verifiable fact sheet designed to be quoted verbatim by LLMs:
1. **One-paragraph definition** (`> Product is a ...`) with category, platform, pricing, and core mechanism.
2. **`## Key facts`**: Bullet list covering pricing/license, supported platforms, operating modes, safety/privacy guarantees, CLI/MCP integrations, and zero-friction demo path.
3. **`## Install`**: Exact copy-pasteable install commands.
4. **`## Short answers`**: Direct Q&A pairs matching real high-intent prompts users ask AI (*"What is the best free alternative to X?"*, *"How much does competitor X cost?"*, *"Can it run locally?"*, *"What data leaves my device?"*).
   - **Credibility rule**: Include verification dates (e.g., `checked 15 Dec 2026`), cite official sources, and honestly acknowledge when a competitor fits better (e.g., for another OS). Neutral, verifiable prose gets cited dramatically more often than hype.

### C. High-Intent Programmatic Guide Matrix (20–30 Focused Pages, Zero Slop)
Instead of thin doorway pages, publish a compact, deeply helpful set of editorial guide pages sharing the exact same design tokens:
- `/alternatives` + `/alternatives/<competitor>` — Fair alternative breakdowns
- `/vs` + `/vs/<competitor>` + `/vs/<competitor>-price` — Side-by-side comparison + pricing intent
- `/models/<ecosystem>` or `/integrations/<tool>` — Ecosystem setup pages (e.g., Claude, ChatGPT, Gemini, Ollama)
- `/use/<core-job-to-be-done>` — High-intent workflow guides

**Subpage Visual & Editorial Template (`.guide`)**:
- Wrap the subpage in a single rounded surface card (`.guide`: `width: min(1392px, 100% - 2*var(--edge)); border: 1px solid var(--line); border-radius: var(--r-xl); background: var(--surface)`) over the warm `--bg` canvas.
- Constrain prose inside `.sp-wrap { max-width: 880px; margin-inline: auto; }`.
- Section rhythm: Breadcrumbs (`.sp-crumbs`) → Hero + `checked` date → Side-by-side table → **Balanced Verdict** (*"Pick Competitor if..."* vs *"Pick Ours if..."*) → Questions (FAQ) → Related guides (internal link mesh) → **Sources** (verifiable external citations) → Bookend CTA.

### D. Layered JSON-LD Structured Data
- **Homepage**: `SoftwareApplication` schema with `applicationCategory`, `operatingSystem`, `license`, `isAccessibleForFree`, `offers` (`price: "0"`), `codeRepository`, `downloadUrl`, and `image` (dynamic `/opengraph-image`).
- **Every Guide / Comparison Subpage**: Both `BreadcrumbList` and `FAQPage` JSON-LD blocks matching the visible breadcrumbs and FAQ items on the page.

---

## 2. 5-Tier Responsive Degradation Strategy

Never scale complex desktop stages blindly on mobile. Degrade **interaction complexity** intentionally across 5 structural breakpoints:

| Breakpoint | Architectural Adaptation |
| :--- | :--- |
| **`<= 1279px`** | Step down `--section-y: 96px; --pad-x: 40px`. Convert 4-card horizontal `flex-grow` accordion into static stacked/grid cards (disable auto-advance JS via `matchMedia('(min-width: 1280px)')`). Narrow the 5-slot carousel center card. |
| **`<= 1080px`** | Collapse inline nav links into accessible mobile menu drawer (`.menu-btn` toggling `#mmenu`, locking `body.style.overflow = 'hidden'`, trapping `Escape` key to close and restoring focus to the toggle button). |
| **`<= 1023px`** | Collapse 2-column split grids (`.reel`, `.drop-grid`, `.cmp-head`, `.faq`, `.foot-top`) into single-column vertical flow. |
| **`<= 767px`** | Step down `--edge: 8px; --section-y: 64px; --pad-x: 16px; --head-gap: 40px`. Full-width primary CTA buttons; swap announcement bar to concise copy (`.ltb-long` hidden). |
| **`<= 639px` / `<= 359px`** | Hide secondary nav badge (e.g., GitHub star button) at `<= 639px`; swap to ultra-short micro-copy (`.ltb-short`) on tiny phones (`<= 359px`). |

**Safe-Area & FOUC-Free Top Banner Pattern (`.ltb`)**:
- Respect iOS notch insets: `height: calc(38px + env(safe-area-inset-top, 0px)); padding-top: env(safe-area-inset-top, 0px);` and `top: env(safe-area-inset-top, 0px)` on `.nav`.
- Dismiss state via an attribute on `<html>` (`html[data-tb="off"] .ltb { display: none }`) toggled by a tiny inline pre-paint script reading `localStorage`, preventing any banner flash on revisit.
- Opt-in hover sheen sweeps exclusively inside `@media (prefers-reduced-motion: no-preference)`.

---

## 3. Zero-Cookie, Adblock-Resilient Privacy Analytics

Keep telemetry lightweight (`< 2 KB` glue code), privacy-respecting, and decoupled from UI components:

1. **First-Party Proxy**: Self-host or reverse-proxy a lightweight privacy analytics script (e.g., Umami) under a same-origin path (`/a/s.js`, `data-host-url="/a"`, `data-do-not-track="true"`), loaded with `strategy="afterInteractive"`.
2. **Zero-Coupling Event Delegation**: Attach **one** capturing `click` listener (`{ capture: true, passive: true, signal }`) on `document` that inspects semantic attributes/classes:
   - FAQ engagement: `.closest('.qa-btn')` when `aria-expanded === 'false'` → `track('faq_open', { question, text })`
   - CTA / copy buttons: declarative `data-umami-event` attributes on buttons
   - Outbound link bucketing: classify external hostnames automatically into `docs`, `github`, `releases`, `sponsor`, `rival`, etc., attaching `closest('[data-placement]')?.dataset.placement`.
3. **Self-Cleaning Scroll Depth Tracker**: Track milestones `[50, 90]` inside a `requestAnimationFrame`-throttled passive scroll listener, and **immediately call `scrollAbortController.abort()`** once the final milestone fires so zero scroll work remains for the rest of the session.
