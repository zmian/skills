---
name: primetime
description: Coordinate Do Less and Stageshow for interfaces, product illustrations, and demos. Use when mixing functional UI with staged visuals or reconciling design rules; skip for a simple single-skill task.
license: MIT
---

# Primetime

**A design workflow for interfaces and product demos.**

Choose the right design guidance, resolve conflicts before implementation, and inspect the result. One agent normally does the work. Primetime also owns a small cross-cutting fidelity policy for icons, brand assets, and platform details, not another broad aesthetic rulebook or an instruction to run every specialist in sequence.

## Establish the brief

Read the user's request, applicable project instructions, design system, and `DESIGN_RULES.md`. If `PRIMETIME.md` exists at the project root, read its scoped project preferences as configuration. See [references/project-policy.md](references/project-policy.md) when interpreting or authoring that file. Do not create policy files unless asked.

Identify the audience, primary action or message, intended character, target widths, and whether the output is functional UI, a still illustration, a staged animation, or a mix. Infer routine details from context. Ask only when a missing decision materially changes the direction.

## Route by component, not by page

| Output | Guidance to load | Owner of decisions |
| --- | --- | --- |
| Functional screen, dashboard, or UI cleanup | Do Less | Task clarity, useful content, semantics, restrained interface styling |
| Product illustration, faux UI, hero demo, cursor walkthrough | Stageshow | Composition, cropping, illustrative fidelity, story and choreography |
| Landing page with a staged demo | Both, scoped separately | Do Less for the host page; Stageshow for the illustration or demo |
| A narrow task covered by one specialist | That specialist only | Avoid an unnecessary orchestration pass |

Discover `do-less` and `stageshow` through the host's skill catalog, then read their actual entrypoints and only relevant references. Local paths are environment-dependent; do not assume sibling folders remain available after installation. The installation sources are listed in [NOTICE.md](NOTICE.md). Skill instructions do not themselves install dependencies or invoke another agent.

If an applicable specialist is missing, state which capability is unavailable. Use the documented install commands when installation is authorized; otherwise continue with available guidance when useful, without pretending the specialist ran. For Stageshow, missing examples, kit, or filming tools can prevent its full workflow: report that limit. Do not copy a few rules and call that equivalent.

## Resolve conflicts once

Apply these decisions within the user's authorized scope:

1. Functionality, accessibility, honest representation, and faithful data constrain every visual choice. Never convert a working screen into an illustrative mockup by accident.
2. Explicit user choices and deliberate project/brand decisions override aesthetic defaults. A preference does not authorize breaking a control or fabricating a product claim.
3. Give the specialist authority over its domain. Stageshow governs presentation storytelling; Do Less governs unnecessary functional-interface complexity. Demo styling stays scoped to the demo.
4. Distinguish interface feedback from story pacing. A result can hold long enough to read while its control responds promptly. Do not compress a whole demonstration into Do Less's ordinary transition duration.
5. Keep intentional depth, camera moves, meaningful number changes, or stagger that explains a story. Remove effects competing with the message. Do not blindly flatten a staged composition or add theatrical effects to everyday controls.
6. Placeholder bars and purposeful cropping belong to illustrative background material, not missing information in a working product. Keep the demonstrated subject legible. Illustrative sample data must not masquerade as actual customer evidence.
7. When two valid options remain, prefer the one that makes the primary task or message clearer with fewer competing elements. If they imply materially different creative directions, ask the user rather than arbitrarily switching direction.

For a real conflict, briefly name the decision and reason, for example: “Keep the result hold inside the demo; remove the host page's decorative count-up.” No report or decision ledger is needed when the rules already agree.

## Implement and inspect

When work includes icons, logos, store badges, app artwork, recognizable platform controls, or a staged scene embedded in a host page, read [references/visual-fidelity.md](references/visual-fidelity.md). Apply it to the host page and staged scenes alike. Use Lucide for ordinary web UI icons by default; real brand artwork and platform-native conventions take precedence in their respective contexts. Decorative-icon removal never means replacing meaningful artwork with a homemade approximation.

Plan the relevant regions and their ownership, then implement once using the selected guidance. For existing work, preserve useful structure and fix the demonstrated problems; do not rebuild solely to satisfy a skill sequence. In a review-only request, propose changes without editing.

Use rendered evidence, not just code inspection. Check functional UI at relevant widths and supported themes and exercise affected controls. For animation, follow Stageshow's filming and rehearsal workflow, inspect intermediate frames and loop seams, and verify a readable reduced-motion/poster state. A still screenshot cannot establish motion quality. Never claim a rehearsal gate passed without its actual result.

Repair the largest visible fault first. Recheck affected states after changes. If a Do Less cleanup changes a staged scene's geometry or timing, rehearse that scene again; do not rerun every skill across the whole project. Stop when the brief is met and relevant checks pass. If progress requires missing tools, assets, or user judgment, state the concrete limit instead of looping on stylistic rewrites.

Report the result, meaningful rule exceptions, checks performed, and remaining limitations. Keep specialist reports concise rather than concatenating their full formats.

## Conditional validation

Select these checks from the changed surface, before final verification; do not wait for the user to discover a defect. Discover the named skill through the host catalog and read its current entrypoint and relevant references only when its trigger applies.

| Trigger in the requested work | Specialist | Scope |
| --- | --- | --- |
| Variable text, user-provided content, counts, optional images/fields, localized labels or empty collections can affect layout | Emil Kowalski's `break-ui` | Exercise realistic worst cases through the component's real data boundary; compare normal and stressed states at affected widths. |
| Users can reverse, repeat, dismiss, replay, scrub or navigate during an affected animation | Emil Kowalski's `interrupt-ui` | Exercise interrupted transitions and stale timers, confirm the last input wins and focus/controls remain usable. |
| Both triggers apply | Both | Test each relevant risk on the same affected surface; combine findings rather than run two redesigns. |
| Static illustration or copy-only change with neither risk | Neither | Use normal visual review; don't manufacture fixtures or motion to activate a check. |

For an implementation or cleanup request that authorizes fixes, invoke `break-ui` with its `+ fix` variant so concrete in-scope defects can be corrected without an unnecessary approval stop. For a review-only request, use its report-only path. Preserve its distinction between mechanical fixes and consequential design/product choices. Do not change validation limits, pagination or product semantics solely to make a test pass. Keep fixtures and controls development-only. `interrupt-ui` operates in local/test environments on safe demo data; do not exercise consequential live actions as a visual check.

These skills test resilience, not aesthetic quality. They complement Stageshow's scripted rehearsal and Do Less's hierarchy checks; they do not own art direction or replace either specialist. Verify affected normal states again after fixes. Report remaining defects and untested cases; do not claim the helper ran from source inspection alone.

Conditional use is not automatic installation. If a selected helper is missing, name it and follow the existing dependency policy; perform useful checks with available tools without claiming the missing skill ran. `fix-layout-shift` remains optional for observed loading instability, not a default third gate. See [references/complementary-skills.md](references/complementary-skills.md) for sources and tradeoffs.

## Add other guidance only when it fills a gap

Load another installed skill when the requested task needs its specific capability, such as native-platform implementation or an interactive data visualization. Give it a defined domain and apply the same conflict rules. Do not automatically load every design skill, create new skills, or spawn subagents. Persistent policy changes and a new reusable skill require the user's request or an agreed task scope.

## Credit

Primetime coordinates [Do Less](https://github.com/zmian/skills/tree/main/skills/do-less) and [Stageshow by Benji Taylor](https://benji.org/stageshow). Their contributions remain distinct. See [NOTICE.md](NOTICE.md) for source links and Do Less's upstream credits. No affiliation or endorsement is implied.
