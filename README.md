# my-skills

Personal collection of reusable AI agent skills compatible with `npx skills` (Antigravity, Claude Code, Cursor, Codex, etc.).

## Quick Install

Install all skills globally on any machine:

```bash
npx skills add gangz1o/my-skills -g
```

Install a specific skill globally:

```bash
npx skills add gangz1o/my-skills --skill craft-editorial-landing -g
```

List available skills without installing:

```bash
npx skills add gangz1o/my-skills --list
```

### Antigravity Direct Global Sync (Optional)

If you want to sync directly into Antigravity's global discovery root (`~/.gemini/config/skills/`):

```bash
git clone --depth 1 https://github.com/gangz1o/my-skills.git /tmp/my-skills && \
  mkdir -p ~/.gemini/config/skills && \
  cp -R /tmp/my-skills/skills/* ~/.gemini/config/skills/ && \
  rm -rf /tmp/my-skills
```

## Available Skills

| Skill | Description | Path |
| :--- | :--- | :--- |
| **`craft-editorial-landing`** | Editorial-grade, high-craft product landing pages with zero generic AI aesthetics — warm-paper semantic CSS tokens, 4-role variable typography (`Geist` + `Newsreader` + `Geist Mono` + native mockup isolation), progressive `@supports (corner-shape: squircle)`, blueprint registration-dot frame, and a zero-dependency `<20 KB` interactive DOM mockup engine. | [`skills/craft-editorial-landing`](./skills/craft-editorial-landing/SKILL.md) |

## Repository Structure

```text
my-skills/
├── README.md
├── LICENSE
└── skills/
    └── craft-editorial-landing/
        ├── SKILL.md
        └── references/
            ├── design-system-tokens.md
            ├── interactive-mockup-engine.md
            ├── section-patterns-and-copy.md
            └── geo-seo-analytics-and-responsive.md
```

## License

MIT
