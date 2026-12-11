# Skills

Reusable agent skills for building and improving software. Each skill is a portable folder with a `SKILL.md` entry point; optional references travel with it. No service-specific runtime is required for Do Less.

## Available skills

| Skill | What it does |
| --- | --- |
| [Primetime](skills/primetime/SKILL.md) | Coordinate functional UI and staged product demos, resolve design-rule conflicts, and verify rendered results. |
| [Do Less](skills/do-less/SKILL.md) | Build or clean up interfaces using concrete design rules, restrained colors and typography, fast motion, chart cleanup, and visual review. |
| [iOS web native shell](skills/ios-web-native-shell/SKILL.md) | Audit, design, document, or implement native iOS shells for existing web apps using WKWebView. |

## Primetime

**A design workflow for interfaces and product demos.**

Primetime selects design guidance by component, resolves conflicts before implementation, and checks the rendered result. Do Less guides functional interfaces; Benji Taylor's Stageshow guides product illustrations and animated demos. A page can use both without one pass undoing the other. Primetime does not add another visual style or require multiple agents.

```text
Use $primetime to build this landing page and its interactive product demo. Keep the host page restrained, give the demonstration a clear story, and inspect the result at desktop and phone widths.
```

For project-specific preferences, use an optional `PRIMETIME.md`: record scope, choices, and reasons. See the [policy example](skills/primetime/references/project-policy.md). The skill does not create this file unless requested. Missing specialist skills are reported honestly; only relevant guidance loads.

### Conditional resilience checks

Primetime selects **break-ui** when realistic content variations can break the changed layout and **interrupt-ui** when users can interrupt, reverse or repeat an affected animation. Neither runs for static work without those risks. They check resilience, not visual taste, and do not replace Do Less or Stageshow.

Install these helpers separately if you want the conditional checks available:

```bash
npx skills add emilkowalski/skills --skill break-ui interrupt-ui --global
```

For build/cleanup requests, Primetime selects break-ui's `+ fix` mode for authorized in-scope fixes. Reviews remain report-only; product decisions remain explicit. Development fixtures do not ship to production, and missing helpers are reported rather than silently treated as executed.

### Icons, brands, and platform fidelity

Primetime applies a small [visual-fidelity policy](skills/primetime/references/visual-fidelity.md) across the host page and staged demonstrations:

- Lucide is the default for ordinary web UI icons; no Unicode arrows or hand-drawn substitute glyphs. Existing project systems and native-platform symbols retain their authority.
- Real brands use current official artwork. App Store and Google Play download links use official localized badges, not reconstructed logos and HTML labels.
- Prefer official SVGs where available, otherwise properly sized official raster assets. Preserve proportions, approved colors, optical alignment, source links and required notices.
- App-icon presentation follows the target platform: rounded-square Apple app surfaces and circular watchOS app surfaces. Native source artwork remains unmasked; generic device icons and company logos do not inherit app-icon masks.
- System state, platform and OS version determine connectivity colors and symbols. Native semantic colors are preserved rather than flattened into the page accent.

These are fidelity requirements, not permission to add decorative icons everywhere. Primetime retains a plain-text fallback when official artwork cannot be obtained. No logo API or paid asset service is required.

The [complementary-skills research](skills/primetime/references/complementary-skills.md) identifies optional focused tools for icon lookup, interrupted animation, realistic content stress and layout shifts. `break-ui` and `interrupt-ui` are selected conditionally for relevant changed surfaces; other helpers remain optional. Installing Primetime alone does not install these helpers.

### Install separately from one repository

The `skills` CLI supports selecting a single skill from a multi-skill repository. `npx` runs the installer from npm; these commands fetch the skill from GitHub. No separate npm publication is needed.

```bash
# Primetime only
npx skills add zmian/skills --skill primetime --global

# Add its specialists for the full UI + demo workflow
npx skills add zmian/skills --skill do-less --global
npx skills add benjitaylor/skills --skill stageshow --global
```

Choose your agents at the prompts. Primetime alone does not automatically install or bundle Do Less or Stageshow. A functional-UI task needs Do Less; a staged-demo task needs Stageshow; mixed work uses both. Keep Stageshow's whole folder, examples, kit, references, and scripts. Skill installation and any npm dependencies used to render its examples are separate steps.

The source repository is **zmian/skills**. A future page at zeeshanmian.com is the presentation layer, not a different package source. Commands for Primetime become usable from the remote once its files are published there. To inspect the local skill before publication:

```bash
npx skills add ./skills/primetime --global
```

Separate npm packages from a monorepo are possible, but unnecessary here: they introduce package naming, release, and registry maintenance. If a future tool needs npm distribution, package it deliberately; don't treat a prompt skill as an executable npm app. See the [Skills CLI installation documentation](https://github.com/vercel-labs/skills#install-a-skill).

Primetime credits [Stageshow by Benji Taylor](https://benji.org/stageshow), Do Less, and Do Less's upstream inspirations. See its [attribution notice](skills/primetime/NOTICE.md). Upstream specialists retain their own authorship, licenses, and update lifecycles.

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
