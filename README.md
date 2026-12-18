# my-skills

Personal collection of high-craft AI agent skills — distilled from real production design systems and zero-bloat frontend architectures (compatible with `npx skills`, Antigravity, Claude Code, Cursor, Codex).

## Quick Install

Install **all 7 skills** (5 landing-page archetypes + 2 admin/workspace architectures) globally on any machine:

```bash
npx skills add gangz1o/my-skills -g
```

Install a specific skill globally:

```bash
# Landing Pages
npx skills add gangz1o/my-skills --skill craft-editorial-landing -g
npx skills add gangz1o/my-skills --skill tactile-playable-saas -g
npx skills add gangz1o/my-skills --skill playful-sticker-editorial -g
npx skills add gangz1o/my-skills --skill botanical-dev-saas -g
npx skills add gangz1o/my-skills --skill swiss-authority-agency -g

# Admin Dashboards & AI Workbenches
npx skills add gangz1o/my-skills --skill craft-admin-workspace -g
npx skills add gangz1o/my-skills --skill ai-studio-workbench -g
```

List available skills without installing:

```bash
npx skills add gangz1o/my-skills --list
```

### Antigravity Direct Global Sync (No Node Required)

```bash
git clone --depth 1 https://github.com/gangz1o/my-skills.git /tmp/my-skills && \
  mkdir -p ~/.gemini/config/skills && \
  cp -R /tmp/my-skills/skills/* ~/.gemini/config/skills/ && \
  rm -rf /tmp/my-skills
```

## 1. Marketing Website Skill Matrix (5 Archetypes)

| Skill | Visual Archetype | Palette & Fonts | Signature Engineering | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[`craft-editorial-landing`](./skills/craft-editorial-landing/SKILL.md)** | Warm-Paper Sky Editorial *(freefall.run)* | `#fcfbf8` paper, `#071a31` deep navy ink, `#ff6233` orange · `Geist` + `Newsreader` + `Geist Mono` | `cqw+em` simulated macOS stage, Bézier dotted trails, Ramanujan SVG callouts, `@supports (corner-shape: squircle)`, blueprint registration dots, GEO `/llms.txt` | Desktop/Mac apps, open-source AI tools, consumer tech |
| **[`tactile-playable-saas`](./skills/tactile-playable-saas/SKILL.md)** | Cursor-Restrained Playable Sandbox *(ayinbox.com)* | `#f8f6f2` stone paper, `#1b1915` espresso ink, `#ef5a24` ember · `Geist` + `Geist Mono` | Live playable hero mini-app with instant autopilot→human takeover, flat→floating glass pill nav, dotted-paper agent bar, accessible drag+arrow-key Kanban | B2B SaaS, email/CRM, workflow & productivity apps |
| **[`playful-sticker-editorial`](./skills/playful-sticker-editorial/SKILL.md)** | Pastel Sticker-Zine & Spring Physics *(aylistcle.com)* | `#dce6fb` / `#f1eafb` / `#fbf7cf` / `#f8dccb` pastels, `#2449f0` cobalt · `Archivo` + `Figtree` | Pure-CSS `atan2(100cqw, dw*1px)` + `tan()` unitless scaling, tilted `--rot` sticker stack, overshoot `--spring` easing, split-character blur-rise headlines | Creator tools, growth apps, modern consumer web brands |
| **[`botanical-dev-saas`](./skills/botanical-dev-saas/SKILL.md)** | Forest-Ink & Mint Technical SaaS *(ayhire.com)* | `#13261b` forest ink, `#eaf8ef` / `#d9f1e2` mint, `#15834d` emerald · `Plus Jakarta Sans` + `Inter` + `Geist Mono` | Pure-CSS `@property` timeline clocks, 2-layer cross-fading mega-menu, seamless vertical live signal feed, dual *"For agents / For engineers"* tracks | Dev tools, AI recruiting/code platforms, API & MCP infra |
| **[`swiss-authority-agency`](./skills/swiss-authority-agency/SKILL.md)** | Swiss Vermilion High-Contrast Authority *(ayrank.com)* | 95% `#fff`/`#f5f5f4`/`#000` monochrome + 5% `#ed0d00` Swiss red · `Plus Jakarta Sans` + `Inter` + Mono | `cq-travel` + `cq-cited` citation highlight pulse, `hero-card-rise`, binary paradigm contrast, week-by-week delivery roadmap & 10-point tactical grid | High-ticket B2B agencies, GEO/SEO platforms, enterprise services |

## 2. Admin Dashboard & SaaS Workbench Matrix (2 Archetypes)

| Skill | Visual Archetype | Layout & Elevation | Signature Patterns | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[`craft-admin-workspace`](./skills/craft-admin-workspace/SKILL.md)** | Calm Nested-Canvas Admin & Portal *(AYTalent / Irth Studio / AY Inbox)* | 3-tier neutral nesting (`#f3f2ee` shell → `#fff` rounded canvas → `#f6f5f1` recessed wells), zero heavy borders | Detached `56px` floating icon rail + top pill sub-nav, inline status summaries, 6-hue low-saturation semantic pills, `tabular-nums` tables, slide-over inspector drawer, `:empty::before` swimlanes | Back-office consoles, CRM, multi-tenant admin panels, ops & client portals |
| **[`ai-studio-workbench`](./skills/ai-studio-workbench/SKILL.md)** | 3-Pane AI Creator & Guided Workbench *(ViralBrain SaaS / Ordrix AI)* | Independent-scroll 3-pane studio (quiet sidebar + numbered config + live WYSIWYG preview) | `Build` vs `Chat` toggle, `01`/`02` numbered step sections, `3×3` visual source card picker, `v1/N` version + telemetry bar, AI boost micro-cards, frosted floating action dock, dual-path AI-vs-manual onboarding | AI generators, copilot studios, invoice/doc AI parsers, complex config SaaS |

## Repository Structure

```text
my-skills/
├── README.md
├── LICENSE
└── skills/
    ├── craft-editorial-landing/
    │   ├── SKILL.md
    │   └── references/
    │       ├── design-system-tokens.md
    │       ├── interactive-mockup-engine.md
    │       ├── section-patterns-and-copy.md
    │       └── geo-seo-analytics-and-responsive.md
    ├── tactile-playable-saas/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    ├── playful-sticker-editorial/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    ├── botanical-dev-saas/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    ├── swiss-authority-agency/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    ├── craft-admin-workspace/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    └── ai-studio-workbench/
        ├── SKILL.md
        └── references/engineering-and-motion.md
```

## License

MIT
