# my-skills

Personal collection of high-craft UI & frontend engineering skills — distilled from real production design systems, zero-bloat interactive engines, and modern admin workspaces. Compatible with `npx skills` (**Antigravity**, **Claude Code**, **Cursor**, **Codex**, etc.).

---

## Quick Install

Install **all 7 skills** globally on any machine:

```bash
npx skills add gangz1o/my-skills -g
```

Install a specific skill globally:

```bash
# Marketing Websites (5 archetypes)
npx skills add gangz1o/my-skills --skill craft-editorial-landing -g
npx skills add gangz1o/my-skills --skill tactile-playable-saas -g
npx skills add gangz1o/my-skills --skill playful-sticker-editorial -g
npx skills add gangz1o/my-skills --skill botanical-dev-saas -g
npx skills add gangz1o/my-skills --skill swiss-authority-agency -g

# Admin Dashboards & AI Workbenches (2 archetypes)
npx skills add gangz1o/my-skills --skill craft-admin-workspace -g
npx skills add gangz1o/my-skills --skill ai-studio-workbench -g
```

### Antigravity Direct Global Sync (No Node Required)

```bash
git clone --depth 1 https://github.com/gangz1o/my-skills.git /tmp/my-skills && \
  mkdir -p ~/.gemini/config/skills && \
  cp -R /tmp/my-skills/skills/* ~/.gemini/config/skills/ && \
  rm -rf /tmp/my-skills
```

---

## Which Skill Fits Which Scenario? (Decision Router)

Every skill in this repo has **mutually exclusive trigger criteria** baked directly into its `SKILL.md` YAML `description`, so AI agents automatically pick the right one without you naming it manually.

```text
What are you building?
│
├── 🌐 Public Marketing Website / Landing Page
│   ├── Desktop / Mac app, open-source tool, or Apple-editorial product showcase
│   │     └── ▶ craft-editorial-landing          (Default choice for polished product sites)
│   ├── B2B SaaS / CRM / email / workflow tool with a live "try it in the hero" mini-app
│   │     └── ▶ tactile-playable-saas            (Cursor-restraint warm paper + playable sandbox)
│   ├── Developer tool, API / MCP platform, code analysis, or technical recruiting SaaS
│   │     └── ▶ botanical-dev-saas               (Forest-green ink + mint surfaces + Agent/Dev tracks)
│   ├── Consumer web app, creator/social growth tool, or playful modern brand
│   │     └── ▶ playful-sticker-editorial        (Pastel blocks + tilted stickers + spring physics)
│   └── High-ticket B2B agency, consultancy, studio, or GEO/SEO authority funnel
│         └── ▶ swiss-authority-agency           (95% monochrome + 5% Swiss red #ed0d00)
│
└── 🖥️ Logged-In Web App / Admin Backend / Workspace
    ├── CRUD tables, ops console, CRM, approval/delivery portal, or multi-tenant admin
    │     └── ▶ craft-admin-workspace            (3-tier nested neutral canvas + floating icon rail)
    └── AI content/code generator, copilot studio, PDF/invoice AI parser, or guided wizard
          └── ▶ ai-studio-workbench              (3-pane studio + 3×3 picker + live preview + dock)
```

---

## Detailed Scenario & Prompt Guide

### Part A — Marketing Websites (5 Archetypes)

| Skill | Best Scenarios | Do NOT Use For | Example Natural Prompt (Auto-Triggers) |
| :--- | :--- | :--- | :--- |
| **[`craft-editorial-landing`](./skills/craft-editorial-landing/SKILL.md)** | Mac/desktop apps, open-source AI tools, hardware/consumer tech, any product needing an Apple-editorial homepage, live simulated OS demo, or GEO `/llms.txt` | Logged-in admin dashboards; playful cartoon brands | *"Build an editorial-grade official website for my macOS app with a live simulated desktop demo and clean light typography."* |
| **[`tactile-playable-saas`](./skills/tactile-playable-saas/SKILL.md)** | B2B SaaS, email/inbox, CRM, scheduling, or workflow tools where visitors should **play with a real mini-app** inside the Hero before signing up | Back-office CRUD panels; heavy agency sales funnels | *"Design a Cursor-style restrained B2B SaaS landing page with an interactive inbox/workflow sandbox users can actually click in the hero."* |
| **[`botanical-dev-saas`](./skills/botanical-dev-saas/SKILL.md)** | Dev tools, AI coding/recruiting tools, CLI/MCP/API infra that want a crisp, trustworthy light aesthetic (forest ink + mint) instead of cliché dark purple | Consumer lifestyle apps; playful creator platforms | *"Build a fresh, light-mode developer tool homepage with MCP/CLI agent integration docs and a live activity signal feed."* |
| **[`playful-sticker-editorial`](./skills/playful-sticker-editorial/SKILL.md)** | Creator economy tools, social growth platforms, consumer apps, modern brands wanting energetic pastel blocks, tilted sticker cards, and spring overshoot motion | Serious enterprise/financial consulting; dev CLIs | *"Create a playful, colorful editorial landing page with pastel sections, tilted sticker cards, and punchy spring animations."* |
| **[`swiss-authority-agency`](./skills/swiss-authority-agency/SKILL.md)** | High-ticket B2B agencies, GEO/SEO services, consultancies, studios needing stark executive authority, citation proof pulses, and week-by-week conversion funnels | Interactive SaaS product playgrounds | *"Build a high-contrast Swiss-style B2B agency website in monochrome + red with proof metrics and a week-by-week delivery roadmap."* |

### Part B — Admin Dashboards & AI Workbenches (2 Archetypes)

| Skill | Best Scenarios | Do NOT Use For | Example Natural Prompt (Auto-Triggers) |
| :--- | :--- | :--- | :--- |
| **[`craft-admin-workspace`](./skills/craft-admin-workspace/SKILL.md)** | Admin backends, multi-tenant consoles, CRM/ops portals, ticketing/delivery approvals, KPI + table + kanban/swimlane dashboards (anti-bloated-Ant-Design) | Public marketing sites; 3-pane AI content creation studios | *"Redesign our admin dashboard to feel calm and Linear/Apple-grade — floating icon rail, clean tables with tabular numbers, and a slide-over detail drawer."* |
| **[`ai-studio-workbench`](./skills/ai-studio-workbench/SKILL.md)** | AI writing/design/code studios, copilot consoles, invoice/PDF/receipt AI extraction apps, complex multi-step creation SaaS | Simple CRUD tables or static marketing homepages | *"Build a 3-pane AI creator studio with Build/Chat switch, numbered config steps, 3×3 source picker, live preview with version history, and a floating action dock."* |

### Multi-Skill Combinations (Full Product Suites)

You can combine a **Landing Page Skill** + an **Admin/Workbench Skill** in the same product:
- **Desktop/Mac App + License/Admin Backend**: `craft-editorial-landing` (marketing site) + `craft-admin-workspace` (admin console)
- **AI Creator SaaS**: `playful-sticker-editorial` or `tactile-playable-saas` (landing page) + `ai-studio-workbench` (logged-in app)
- **Developer/MCP Platform**: `botanical-dev-saas` (landing page) + `craft-admin-workspace` (developer console)

---

## How Automatic Agent Invocation Works

### 1. Out-of-the-Box Auto-Discovery (No Extra Config Needed)
When installed via `npx skills add gangz1o/my-skills -g` (or synced into `~/.gemini/config/skills/`), agents using the Agent Skills standard (**Antigravity, Claude Code, Cursor, Codex**) automatically inject every skill's `name` and `description` into their system skill registry. Each `SKILL.md` in this repo is tuned with **explicit positive triggers + negative disambiguation** so the agent selects the exact right skill on its own.

### 2. Optional: Stronger Global Routing Rule (`AGENTS.md` / `GEMINI.md`)
If you want even stricter automatic routing in your workspace or global `GEMINI.md` / `AGENTS.md`, paste this compact routing block:

```markdown
## UI & Frontend Skill Routing
Whenever designing or building a web UI, automatically select and follow the matching installed skill:
- Desktop/Mac app, open-source tool, or default editorial landing page → `craft-editorial-landing`
- B2B SaaS landing page with a live playable hero mini-app → `tactile-playable-saas`
- Developer tool, CLI/MCP/API, or technical recruiting landing page → `botanical-dev-saas`
- Consumer/creator web app wanting pastel sticker editorial style → `playful-sticker-editorial`
- High-ticket B2B agency, consultancy, or GEO/SEO conversion site → `swiss-authority-agency`
- Admin backend, ops console, CRM, or multi-tenant dashboard → `craft-admin-workspace`
- 3-pane AI creator studio, copilot workbench, or AI doc/invoice parser → `ai-studio-workbench`
```

---

## Design & Engineering Depth Included in Every Skill

Every skill includes both a concise `SKILL.md` playbook **and** deep `references/` engineering manuals covering:
- **Bespoke Design Tokens**: Warm/tinted inks (never pure `#000`), domain-tuned palettes, multi-layer tinted shadows, progressive modern CSS (`squircle`, `cqw`, `atan2/tan`, `@property`).
- **Typography Architecture**: Intentional multi-role variable fonts (`Geist`, `Newsreader`, `Archivo`, `Figtree`, `Plus Jakarta Sans`, `Geist Mono`), bilingual EN/ZH pairings, intermediate weights (`500/550/650`), `tabular-nums`, and Zero-CLS `next/font` loading.
- **Motion & Interactive State Machines**: Full GPU-composited `@keyframes`, pause-aware rAF clocks, autopilot→human takeover, accessible keyboard/focus management, and `prefers-reduced-motion` fallbacks.
- **Production Engineering**: Zero-bloat directory architecture, Server/Client Island boundaries, URL-synced filter state, responsive degradation breakpoints, and GEO/SEO (`/llms.txt` + JSON-LD).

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
