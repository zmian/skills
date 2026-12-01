---
name: do-less
description: Build or clean up UI with restrained type, semantic colors, fast motion, chart cleanup, and visual review. Use to simplify screens, remove an AI-generated look, or apply Elia's design approach.
license: MIT
---

# Do Less

Apply the same design judgment to new UI and existing UI. For cleanup, revise the requested screen as though these rules had guided its original build. Preserve useful content, functionality, and accessibility. A clean screen needs no changes.

## Establish the target

Read the project's agent instructions, design system, and `DESIGN_RULES.md` if present. Follow the user's explicit brand decisions over these defaults. Reuse existing tokens, components, and the project's strongest screens. For a new interface without a reference, choose a concrete visual direction and state it briefly; do not substitute vague goals such as modern or sleek.

Work on the requested screen or components. If no target is named, use the UI changed in the current conversation; ask if that leaves the scope ambiguous. In a review-only request, report proposed changes without editing.

## Design rules

- Use sentence case. Remove decorative uppercase eyebrows. Preserve acronyms, proper names, and meaningful labels.
- Use the existing type scale with regular and medium weights. Let size, spacing, and contrast establish hierarchy instead of adding arbitrary sizes or bold weights.
- Use semantic colors for background, surface, foreground, secondary text, border, and accent. Define raw color values centrally in the theme; do not scatter them through components. Keep surfaces neutral and reserve accent for meaningful active or selected states. Preserve semantic warning, error, success, and chart colors where they communicate information.
- Remove decorative gradients and glow. Use spacing and restrained borders to separate content. Avoid nested cards; flatten unnecessary containers while retaining real grouping.
- Reserve shadows for elements that float above content, such as menus, popovers, and dialogs.
- Remove icons in decorative rounded boxes, unnecessary icons beside labels, fake letter-in-a-box company logos, ornamental numbering, and redundant badges. Keep functional icons, real sequence numbers, actual brand assets, and meaningful state indicators.
- Remove decorative selected-row edge stripes; use the established selection treatment or a restrained state tint. Keep accessible selection and focus cues.
- Keep avatar stacks stable on hover. Do not add spreading or fanning effects.
- Cut subtitles that repeat headings, text that narrates obvious controls, and decoration that adds no information. Preserve explanations needed to complete a task, understand an error, or interpret unfamiliar information. Do not replace deleted copy with invented benefits or claims.

For charts or KPI dashboards, also read [references/charts.md](references/charts.md).

## Motion

Keep ordinary interface transitions below 300 ms; choose 150–200 ms when no project standard exists. Make exits faster than entries. Avoid bounce, overshoot, page-wide stagger, and entrance effects on every element. Use motion to explain a user action or state change.

For custom buttons where press feedback fits, use a pressed scale near 0.97. Do not add redundant animation to native controls. Keyboard navigation highlights update immediately; pointer-driven highlight motion may interpolate. Respect reduced-motion preferences. When removing animation, remove hidden initial states and animation-only timers or callbacks so content remains visible and actions still complete.

## Implement without breaking the product

- Preserve actions, routes, links, data, real states, keyboard navigation, visible form labels, accessible names, focus indicators, and reading order. Moving a control must preserve its behavior.
- Edit copy at its source, including localization files or CMS content when accessible. Do not hard-code a replacement in a component to bypass its data source.
- Do not invent or silently rewrite statistics, testimonials, customer logos, or other unverified claims. Flag questions about their validity for the owner.
- Remove wrappers, unused imports, and styling that existed only for a deleted decoration. Keep unrelated code and product behavior outside the change.
- When consolidating colors and type, update shared tokens deliberately and check affected callers. A single-screen cleanup does not authorize a site-wide redesign.

## Look, fix, subtract

Use the available browser or platform preview tools to render the affected UI. Capture and inspect desktop and phone-width screenshots in light and dark themes where supported. Check text wrapping, clipping, contrast, content hierarchy, alignment, and overlays. Exercise affected controls with pointer and keyboard; use before/after states or a short recording when motion matters. For native apps, use their simulator or preview equivalent rather than requiring a web tool.

Fix what the review reveals and inspect the affected states again. Check a production build when changing color generation or theme processing; do not treat a particular color notation as universally broken. If rendering or a theme is unavailable, report that limit and the checks still needed. Never claim visual verification from code inspection alone.

Finish with a subtraction pass: remove repeated information, redundant grouping, extra shadows, and effects competing with the primary task. Stop when the screen communicates clearly and works correctly, not after a predetermined number of deletions.

Report what changed, what was visually and functionally checked, and any remaining limitation. If the user asks to make the rules persistent, update or create `DESIGN_RULES.md` with the project's concrete decisions and the reasons for non-obvious rules; do not overwrite unrelated guidance.

## Attribution

The design approach is inspired by [Elia (@eliakuratli), “Unslop your UI: how I design with AI without it looking like AI”](https://x.com/eliakuratli/status/2124850779639181567), published November 23, 2026. This skill paraphrases and operationalizes the ideas; it does not reproduce the article or imply endorsement.

Chart cleanup and implementation safeguards are adapted from [Felipe Basurto's Unslop UI](https://github.com/felipebasurto/unslop-ui), MIT licensed. See [NOTICE.md](NOTICE.md) for provenance and the retained license.
