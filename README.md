# Skills

Reusable agent skills for building and improving software. Each skill is a portable folder with a `SKILL.md` entry point; optional references travel with it. No service-specific runtime is required for Do Less.

## Available skills

| Skill | What it does |
| --- | --- |
| [Do Less](skills/do-less/SKILL.md) | Build or clean up interfaces using concrete design rules, restrained colors and typography, fast motion, chart cleanup, and visual review. |
| [iOS web native shell](skills/ios-web-native-shell/SKILL.md) | Audit, design, document, or implement native iOS shells for existing web apps using WKWebView. |

## Do Less

Do Less applies the same rules during a new build and a cleanup pass. For existing screens, it revises the interface as though the rules had guided the original build while preserving functionality, useful content, and accessibility.

Its defaults include sentence case, regular and medium type, semantic color tokens, neutral surfaces, meaningful accent colors, no decorative gradients or glow, fewer nested cards, shadows for floating elements, and purposeful motion under 300 ms. It reuses good components, inspects rendered screens, and finishes by removing clutter. Explicit project and brand decisions take priority.

Chart cleanup covers titles, legends, gridlines, repeated values, KPI hierarchy, and animation while preserving data, units, uncertainty, meaningful colors, and accessible interpretation. The detailed [chart reference](skills/do-less/references/charts.md) loads only when relevant.

Do Less does not require React, Tailwind, Playwright, or a particular component library. The agent uses the project's existing stack and available browser, simulator, or preview tools. When it cannot render a screen, it must say what remains unverified.

## Install for coding agents

### Skills CLI

After these changes are published to this repository:

```bash
npx skills add zmian/skills --skill do-less --global
```

Select the agents you use in the install prompt. The CLI's supported-agent list determines where it can install; an installed desktop app is not automatically a supported local agent.

### Manual installation: one shared copy

Clone into a directory of your choice:

```bash
git clone https://github.com/zmian/skills.git ~/dev/skills
mkdir -p ~/.agents/skills ~/.codex/skills ~/.claude/skills
ln -s ~/dev/skills/skills/do-less ~/.agents/skills/do-less
ln -s ~/dev/skills/skills/do-less ~/.codex/skills/do-less
ln -s ~/dev/skills/skills/do-less ~/.claude/skills/do-less
```

These commands create new links and do not replace existing installations. If a destination already exists, inspect it before changing it. If you cloned elsewhere, substitute your actual clone path. Keep the whole skill folder, including references and NOTICE.md.

Codex and Claude Code can use their respective skill directories. Other agents may discover the shared `~/.agents/skills` directory; confirm support in that agent. Start a fresh session after installation if the skill does not appear.

### Claude desktop and Muse desktop

A local Claude Code installation is separate from the Claude desktop app's skill management. Where a desktop product provides custom skill upload, use a ZIP containing the `do-less/` folder with `SKILL.md` immediately inside it. Keep references and attribution in the ZIP. Availability and import controls depend on the product and account.

Muse desktop is distinct from Muse Code. A local directory installation does not prove that Muse desktop imported the skill. Give Muse the published skill link and ask it to import Do Less into its supported custom-skill system, retaining the whole folder, then confirm it can discover the skill. If no persistent import is available, provide the folder or SKILL.md and chart reference as context for the current task; that is session use, not a verified installation.

Suggested import request after publication:

```text
Import the Do Less skill from https://github.com/zmian/skills/tree/main/skills/do-less into your supported custom-skills system. Include its references and attribution. Confirm whether it is installed persistently and discoverable; if not, explain the supported alternative.
```

## Use

In Codex:

```text
Use $do-less to clean up the dashboard and its charts. Preserve behavior and inspect desktop and phone widths in both supported themes.
```

In Claude Code, invoke `/do-less` if available, or ask it to use the Do Less skill by name. Other platforms can use a natural-language request after the skill is imported:

```text
Use Do Less on this screen. Remove unnecessary decoration and repeated copy, follow the design rules, and visually check the result.
```

For a new build:

```text
Use Do Less while building this settings screen. Reuse the existing components and design tokens.
```

For a review without edits:

```text
Use Do Less to review this screen without changing files. Show the proposed changes and what should stay.
```

For project-wide consistency:

```text
Use Do Less to establish DESIGN_RULES.md for this project, respecting our brand and existing component system.
```

For the existing iOS skill:

```text
Use $ios-web-native-shell to audit this iOS app and propose a native web shell architecture.
```

## Update

For a symlink installation, pull changes in your clone:

```bash
cd ~/dev/skills
git pull --ff-only
```

Copied or uploaded installations need to be refreshed separately. Local installation does not publish a skill to a marketplace, and GitHub publication does not guarantee marketplace indexing.

## Attribution

Do Less's design approach is inspired by [Elia (@eliakuratli), “Unslop your UI: how I design with AI without it looking like AI”](https://x.com/eliakuratli/status/2124850779639181567), published November 23, 2026. It is an independently written interpretation, with no affiliation or endorsement. The article and images are not redistributed.

Chart cleanup and implementation safeguards are adapted from [Felipe Basurto's Unslop UI](https://github.com/felipebasurto/unslop-ui), MIT licensed. See [Do Less's attribution and retained license](skills/do-less/NOTICE.md) for the exact reviewed revision and provenance.

## License

This repository's original contributions use the [MIT license](LICENSE). Retain the notices accompanying adapted material when redistributing a skill.

Installation references: [Claude Code skills](https://code.claude.com/docs/en/skills), [Claude custom skill upload](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), and [Muse Code skills](https://meta-models.github.io/muse-code-sdk/1.4/guides/extend/skills/). Muse Code documentation does not establish Muse desktop compatibility.
