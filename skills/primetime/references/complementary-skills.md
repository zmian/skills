# Complementary capabilities

Researched December 10, 2026. `break-ui` and `interrupt-ui` are conditional validators selected by Primetime when their triggers apply. Other entries are optional recommendations. None are bundled or installed by installing Primetime alone. Review current source and the host's capabilities before use. Popularity does not establish correctness or aesthetic quality.

| Candidate | Useful gap | Boundary |
| --- | --- | --- |
| [better-icons by Better Auth](https://github.com/better-auth/better-icons) | Search and retrieve real named SVG icons from icon collections | Useful at scale or when the existing catalog is insufficient. Restrict ordinary web UI to the chosen family. A collection logo is not automatically an official/current brand asset. Avoid adding an MCP for a handful of known Lucide icons. |
| [suggest-lucide-icons by nweii](https://github.com/nweii/agent-stuff/blob/master/skills/suggest-lucide-icons/SKILL.md) | Catalog search and verified icon names rather than hallucinated exports | Narrow scope; smaller community signal. Its latest-catalog lookup still needs validation against the project's installed version. No need to present three options for every routine implementation choice. |
| [interrupt-ui by Emil Kowalski](https://github.com/emilkowalski/skills/tree/main/skills/interrupt-ui) | Find motion that jumps, ignores clicks or blocks dismissal during reversal | Use for affected interactive transitions; not a second choreography system. |
| [break-ui by Emil Kowalski](https://github.com/emilkowalski/skills/tree/main/skills/break-ui) | Realistic long content, missing fields, empty collections and count extremes | Read its audit/fix contract; do not ship development fixtures or toggles. |
| [fix-layout-shift by Emil Kowalski](https://github.com/emilkowalski/skills/tree/main/skills/fix-layout-shift) | Diagnose instability when fonts, imagery or asynchronous content load | Use for observed or plausible loading instability, not every static copy edit. |

Recommendation: keep Do Less and Stageshow as the two core specialists. Primetime owns the small asset-fidelity policy; select break-ui and interrupt-ui for applicable changed-surface risks, and use other focused helpers only for concrete unresolved work. Do not add another general design router, mandatory asset service, or generated-logo tool to solve official artwork sourcing.

The first two candidates were inspected for their actual icon lookup scope; Emil's focused skills were checked against their source workflows. No code or substantial instructions from these candidates are bundled here.
