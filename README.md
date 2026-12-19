# my-skills

Personal collection of **9 high-craft UI & engineering skills** across **Marketing Websites (5)**, **Admin & AI Workbenches (2)**, and **Apple Native macOS/iOS Apps (2)** — distilled from real production design systems and open-source Swift/CSS/JS architectures. Compatible with `npx skills` (**Antigravity**, **Claude Code**, **Cursor**, **Codex**).

---

## Quick Install

Install **all 9 skills** globally on any machine:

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

# Apple Native Platforms (2 archetypes)
npx skills add gangz1o/my-skills --skill macos-craft-app -g
npx skills add gangz1o/my-skills --skill ios-craft-app -g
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

Every skill has **mutually exclusive positive triggers and negative boundaries** baked into its `SKILL.md` YAML `description`, so AI agents automatically choose the right one without manual naming.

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
├── 🖥️ Logged-In Web App / Admin Backend / Workspace
│   ├── CRUD tables, ops console, CRM, approval/delivery portal, or multi-tenant admin
│   │     └── ▶ craft-admin-workspace            (Airy cloud-canvas + floating icon rail + drawer)
│   └── AI content/code generator, copilot studio, PDF/invoice AI parser, or guided wizard
│         └── ▶ ai-studio-workbench              (3-pane studio + 3×3 picker + live preview + dock)
│
└── 🍎 Native Apple Apps (SwiftUI / AppKit)
    ├── macOS 14+ menu-bar utility, floating companion HUD, or native Mac desktop tool
    │     └── ▶ macos-craft-app                  (Theme.swift AA pairs + FloatingSurface + NSPanel)
    └── iOS / iPhone SwiftUI mobile app (utility, AI companion, or OLED dark social/media)
          └── ▶ ios-craft-app                    (3 mobile archetypes + floating tab bar + haptics)
```

---

## Detailed Scenario & Prompt Guide

### Part A — Marketing Websites (5 Archetypes)

| Skill | Best Scenarios | Do NOT Use For | Example Natural Prompt (Auto-Triggers) |
| :--- | :--- | :--- | :--- |
| **[`craft-editorial-landing`](./skills/craft-editorial-landing/SKILL.md)** | Mac/desktop apps, open-source AI tools, hardware/consumer tech, Apple-editorial homepages with live simulated OS demos & GEO `/llms.txt` | Logged-in admin dashboards; playful cartoon brands | *"Build an editorial-grade official website for my macOS app with a live simulated desktop demo."* |
| **[`tactile-playable-saas`](./skills/tactile-playable-saas/SKILL.md)** | B2B SaaS, email/inbox, CRM, scheduling, or workflow tools where visitors **play with a real mini-app** inside the Hero | Back-office CRUD panels; heavy agency sales funnels | *"Design a Cursor-style restrained B2B SaaS landing page with an interactive inbox sandbox in the hero."* |
| **[`botanical-dev-saas`](./skills/botanical-dev-saas/SKILL.md)** | Dev tools, AI coding/recruiting tools, CLI/MCP/API infra wanting fresh light-mode trust (forest ink + mint) instead of cliché dark purple | Consumer lifestyle apps; playful creator platforms | *"Build a fresh, light-mode developer tool homepage with MCP/CLI agent integration docs and live signals."* |
| **[`playful-sticker-editorial`](./skills/playful-sticker-editorial/SKILL.md)** | Creator tools, social growth platforms, consumer apps wanting pastel blocks, tilted sticker cards, and spring overshoot motion | Serious enterprise consulting; dev CLIs | *"Create a playful, colorful editorial landing page with pastel sections, tilted sticker cards, and spring animations."* |
| **[`swiss-authority-agency`](./skills/swiss-authority-agency/SKILL.md)** | High-ticket B2B agencies, GEO/SEO services, consultancies needing stark executive authority, citation pulses, and week-by-week funnels | Interactive SaaS product playgrounds | *"Build a high-contrast Swiss-style B2B agency website in monochrome + red with proof metrics and a weekly roadmap."* |

### Part B — Admin Dashboards & AI Workbenches (2 Archetypes)

| Skill | Best Scenarios | Do NOT Use For | Example Natural Prompt (Auto-Triggers) |
| :--- | :--- | :--- | :--- |
| **[`craft-admin-workspace`](./skills/craft-admin-workspace/SKILL.md)** | Admin backends, multi-tenant consoles, CRM/ops portals, ticketing/delivery approvals, KPI + table + kanban dashboards | Public marketing sites; 3-pane AI content creation studios | *"Redesign our admin dashboard to feel calm and Linear/Apple-grade with a floating icon rail and slide-over inspector drawer."* |
| **[`ai-studio-workbench`](./skills/ai-studio-workbench/SKILL.md)** | AI writing/design/code studios, copilot consoles, invoice/PDF/receipt AI parsers, guided multi-step creation SaaS | Simple CRUD tables or static marketing homepages | *"Build a 3-pane AI creator studio with Build/Chat switch, 3×3 source picker, live preview with versions, and a floating dock."* |

### Part C — Native Apple Apps (2 Archetypes)

| Skill | Best Scenarios | Do NOT Use For | Example Natural Prompt (Auto-Triggers) |
| :--- | :--- | :--- | :--- |
| **[`macos-craft-app`](./skills/macos-craft-app/SKILL.md)** | Native macOS 14+ menu-bar utilities, clipboard/AI companions, floating HUD `NSPanel` tools, pure-SwiftPM SwiftUI/AppKit desktop apps | iOS/iPhone apps; web frontends | *"Build a native macOS menu-bar utility in SwiftUI + AppKit with dynamic light/dark Theme tokens, frosted FloatingSurface, and click-through HUD."* |
| **[`ios-craft-app`](./skills/ios-craft-app/SKILL.md)** | Native iOS/iPhone SwiftUI apps across 3 archetypes: Calm Dual-Mode Utility (*Savi*), Soft Atmospheric AI Companion (*DocLive*), or OLED Deep-Dark (*Reachers/Uhura*) | macOS desktop/menu-bar apps; web apps | *"Design a calm native iOS SwiftUI app with mirrored light/dark mode, floating capsule tab bar, segmented tick progress meter, and bottom sheets."* |

### Multi-Skill Full-Stack Combinations

Combine skills across surfaces for one cohesive product suite:
- **Native Mac App + Website + License Admin**: `macos-craft-app` + `craft-editorial-landing` + `craft-admin-workspace`
- **Native iOS Consumer App + Launch Site**: `ios-craft-app` + `craft-editorial-landing` (or `playful-sticker-editorial`)
- **AI SaaS Platform**: `tactile-playable-saas` (landing) + `ai-studio-workbench` (studio) + `craft-admin-workspace` (admin)

---

## How Automatic Agent Invocation Works

### 1. Out-of-the-Box Auto-Discovery (Zero Extra Config)
Installing via `npx skills add gangz1o/my-skills -g` (or syncing into `~/.gemini/config/skills/`) registers every skill's `name` and `description` automatically in **Antigravity, Claude Code, Cursor, and Codex**. Each `SKILL.md` is tuned with explicit positive triggers and negative disambiguation so agents pick the right skill autonomously.

### 2. Optional: Global Routing Block (`AGENTS.md` / `GEMINI.md`)
For even stricter enforcement across all projects, paste this compact router into your global `GEMINI.md` or `AGENTS.md`:

```markdown
## UI, Web & Apple App Skill Routing
Whenever designing or building a UI or native Apple app, automatically select and follow the matching skill:
- Desktop/Mac app, open-source tool, or default editorial landing page → `craft-editorial-landing`
- B2B SaaS landing page with a live playable hero mini-app → `tactile-playable-saas`
- Developer tool, CLI/MCP/API, or technical recruiting landing page → `botanical-dev-saas`
- Consumer/creator web app wanting pastel sticker editorial style → `playful-sticker-editorial`
- High-ticket B2B agency, consultancy, or GEO/SEO conversion site → `swiss-authority-agency`
- Admin backend, ops console, CRM, or multi-tenant dashboard → `craft-admin-workspace`
- 3-pane AI creator studio, copilot workbench, or AI doc/invoice parser → `ai-studio-workbench`
- Native macOS 14+ menu-bar app, floating HUD, or SwiftUI/AppKit desktop app → `macos-craft-app`
- Native iOS / iPhone SwiftUI mobile app → `ios-craft-app`
```

---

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
    ├── ai-studio-workbench/
    │   ├── SKILL.md
    │   └── references/engineering-and-motion.md
    ├── macos-craft-app/
    │   ├── SKILL.md
    │   └── references/swiftui-engineering-and-motion.md
    └── ios-craft-app/
        ├── SKILL.md
        └── references/swiftui-engineering-and-motion.md
```

## License

MIT
