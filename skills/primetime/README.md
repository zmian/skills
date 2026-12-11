# Primetime

**A design workflow for interfaces and product demos.**

Primetime selects design guidance by component, resolves conflicts before implementation, and checks the rendered result. Do Less guides functional interfaces; Benji Taylor's Stageshow guides product illustrations and animated demos. A page can use both without one pass undoing the other. Primetime does not add another visual style or require multiple agents.

```text
Use $primetime to build this landing page and its interactive product demo. Keep the host page restrained, give the demonstration a clear story, and inspect the result at desktop and phone widths.
```

For project-specific preferences, use an optional `PRIMETIME.md`: record scope, choices, and reasons. See the [policy example](references/project-policy.md). The skill does not create this file unless requested. Missing specialist skills are reported honestly; only relevant guidance loads.

### Conditional resilience checks

Primetime selects **break-ui** when realistic content variations can break the changed layout and **interrupt-ui** when users can interrupt, reverse or repeat an affected animation. Neither runs for static work without those risks. They check resilience, not visual taste, and do not replace Do Less or Stageshow.

Install these helpers separately if you want the conditional checks available:

```bash
npx skills add emilkowalski/skills --skill break-ui interrupt-ui --global
```

For build/cleanup requests, Primetime selects break-ui's `+ fix` mode for authorized in-scope fixes. Reviews remain report-only; product decisions remain explicit. Development fixtures do not ship to production, and missing helpers are reported rather than silently treated as executed.

### Icons, brands, and platform fidelity

Primetime applies a small [visual-fidelity policy](references/visual-fidelity.md) across the host page and staged demonstrations:

- Lucide is the default for ordinary web UI icons; no Unicode arrows or hand-drawn substitute glyphs. Existing project systems and native-platform symbols retain their authority.
- Real brands use current official artwork. App Store and Google Play download links use official localized badges, not reconstructed logos and HTML labels.
- Prefer official SVGs where available, otherwise properly sized official raster assets. Preserve proportions, approved colors, optical alignment, source links and required notices.
- App-icon presentation follows the target platform: rounded-square Apple app surfaces and circular watchOS app surfaces. Native source artwork remains unmasked; generic device icons and company logos do not inherit app-icon masks.
- System state, platform and OS version determine connectivity colors and symbols. Native semantic colors are preserved rather than flattened into the page accent.

These are fidelity requirements, not permission to add decorative icons everywhere. Primetime retains a plain-text fallback when official artwork cannot be obtained. No logo API or paid asset service is required.

The [complementary-skills research](references/complementary-skills.md) identifies optional focused tools for icon lookup, interrupted animation, realistic content stress and layout shifts. `break-ui` and `interrupt-ui` are selected conditionally for relevant changed surfaces; other helpers remain optional. Installing Primetime alone does not install these helpers.

### Install

The `skills` CLI supports selecting a single skill from a multi-skill repository. `npx` runs the installer from npm; these commands fetch the skill from GitHub. No separate npm publication is needed.

```bash
# Primetime only
npx skills add zmian/skills --skill primetime --global

# Add its specialists for the full UI + demo workflow
npx skills add zmian/skills --skill do-less --global
npx skills add benjitaylor/skills --skill stageshow --global
```

Choose your agents at the prompts. Primetime alone does not automatically install or bundle Do Less or Stageshow. A functional-UI task needs Do Less; a staged-demo task needs Stageshow; mixed work uses both. Keep Stageshow's whole folder, examples, kit, references, and scripts. Skill installation and any npm dependencies used to render its examples are separate steps.

The source repository is **zmian/skills**. The website at zeeshanmian.com presents the workflow; it is not a different package source. Remote installation requires these files to be published to the repository. To install from a local checkout, run this from the repository root:

```bash
npx skills add ./skills/primetime --global
```

Separate npm packages from a monorepo are possible, but unnecessary here: they introduce package naming, release, and registry maintenance. If a future tool needs npm distribution, package it deliberately; don't treat a prompt skill as an executable npm app. See the [Skills CLI installation documentation](https://github.com/vercel-labs/skills#install-a-skill).

Primetime credits [Stageshow by Benji Taylor](https://benji.org/stageshow), Do Less, and Do Less's upstream inspirations. See its [attribution notice](NOTICE.md). Upstream specialists retain their own authorship, licenses, and update lifecycles.


## Documentation

Read the [agent instructions](SKILL.md) for the full workflow or return to the [skill index](../../README.md).

## License

Original contributions use the repository's [MIT license](../../LICENSE). Referenced specialists retain their own licenses; see [NOTICE.md](NOTICE.md).
