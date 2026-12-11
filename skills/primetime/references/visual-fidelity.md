# Visual fidelity

Apply across working interfaces and illustrative scenes when recognizable icons or assets appear. Accuracy and purposeful use come before decoration. This is Primetime's project default, subject to the user's explicit direction and actual platform requirements.

## Choose the right asset class

| Role | Source and treatment |
| --- | --- |
| Ordinary web UI action or navigation icon | Existing project icon component; Lucide is the default family for new web work. Verify the export in the installed version. |
| Native Apple control or faithful Apple UI demonstration | Native control/SF Symbol or verified platform artwork where permitted; match the target OS and state, not a vaguely similar Lucide symbol. |
| Real company or product identity | Owner-provided brand assets or official brand/press/developer resource. Never an invented letter tile, traced approximation, emoji, or generic library icon. |
| App Store / Google Play download CTA | Official localized download badge artwork, with the correct destination and approved proportions. A standalone store logo is not a download badge. |
| Actual app icon | Official app artwork for the relevant platform and appearance, presented in its actual context. |
| Fictional illustrative product | Clearly fictional artwork or plain text identity; never imply that invented art is an official asset. |

## Interface icons

Use the project's icon wrapper and named imports where available. For new web UI, prefer Lucide's SVG components with a consistent optical size, stroke weight, baseline, and color treatment. Do not use HTML entities, Unicode arrows/chevrons, emoji, icon fonts, or hand-drawn SVG paths as substitutes for UI icons. Ordinary punctuation, mathematical notation, real text, and keyboard shortcut notation remain text.

Preserve deliberate existing icon systems rather than mixing families or migrating unrelated screens. Match native platform conventions when fidelity matters. No icon is needed when a clear label already does the job; avoid turning every label into an icon-and-box composition.

Icon-only controls need accessible names. Decorative icons beside text are hidden from assistive technology. Keep the clickable target usable even when the visible glyph is small. Mirror directional icons appropriately for RTL, not logos or universally fixed symbols.

Choose each icon for what it does, so its purpose reads at a glance. An outward arrow suggests leaving the page; a down arrow suggests moving within it. When a symbol is universally understood, such as play, pause, stop, previous and next, show it on its own without a text label or extra decoration, and give it an accessible name instead. Keep related controls in one shape, such as small circles for a set of playback and paging buttons. Status dots and indicators are true circles with equal width and height.

Center glyphs by eye, not only by their bounding box. Asymmetric shapes look off-center when measured to be centered: nudge a play triangle toward its point until its weight sits in the middle, lean chevrons and arrows slightly toward their point, and align an icon beside text to the capital height rather than the line box. Check the rendered result zoomed in before and after a nudge.

Lucide deliberately excludes brand logos. A library containing a familiar mark does not establish that it is current official artwork.

## Find, verify, and retain real artwork

1. Check existing project assets and their provenance, then search the owner's official brand, press, developer, or marketing resources for the exact asset.
2. Verify identity, platform/version, appearance, permitted use, and any required clear space or attribution. Inspect the actual downloaded file, not only its filename or search thumbnail.
3. Prefer an official SVG when suitable for web delivery. Otherwise use the best official vector or adequately sized raster; do not auto-trace a bitmap, wrap one inside an SVG, or claim upscaling improves detail. Raster pixel dimensions must cover rendered size times device pixel ratio without wasting transfer/decode cost.
4. Preserve intrinsic proportions and approved colors. Use approved dark/light variants rather than CSS filters that recolor logos. Align by visible artwork and optical size, not by stretching every mark to the same square.
5. Store approved assets through the existing local asset pipeline when permitted, with concise source URLs and notices in the project's asset provenance file. Do not invent URLs, hotlink a transient search image, add a paid service, or fetch arbitrary SVG markup into a live DOM. Review untrusted SVGs for scripts, event handlers and external references; prefer safe image rendering.

If suitable artwork is unavailable, keep the real name as text and identify the missing asset. Never silently replace the requested company with one whose logo happens to be in a kit. A sourced icon catalog can aid discovery, but an official source wins when they disagree. No new network service is required for ordinary icon rendering.

## Store badges and app-icon shapes

Use Apple's and Google's supplied badge artwork rather than rebuilding the logo and words in HTML. Choose the relevant localized download/preorder treatment and follow the owner's sizing, clear-space and modification rules. Do not use a download badge to imply availability on a store where the product is not listed. A discussion of a store may need only its name, not a promotional download CTA.

Distinguish an app icon from a brand mark or generic device symbol. In representations of Apple app surfaces, iOS/iPadOS/macOS app icons use the platform's rounded-square presentation; watchOS app icons use circular presentation. A generic watch device icon does not automatically belong in a circle. Do not force unrelated logos into app-icon masks.

For actual native app-icon source assets, supply the unmasked artwork the platform expects and let the system mask it. For web illustrations of an app grid, use a verified platform-shaped presentation if the official asset is not already masked; avoid double rounding or clipping the mark. Match the actual target OS appearance rather than inventing a fixed radius for every Apple version.

### Generating a fictional Apple app icon

Check the current [Apple app-icon HIG](https://sosumi.ai/design/human-interface-guidelines/app-icons) and the production grid for each target. The current layered layouts are 1024 × 1024 px for iOS and 1088 × 1088 px for watchOS. These are master layout dimensions. Web display size and display density are separate decisions.

Keep the background full bleed and the foreground layers unmasked. Center the recognizable mark and check its optical weight inside both the square and circular grids. Keep key details clear of cropped corners. Share the artwork when it reads well on both, and adjust the watch placement or scale if needed.

For a faithful illustration, prefer complete platform renders from Icon Composer when available. Select the platform, system design generation and intended appearance explicitly. Export each target, preserve its transparency and inspect it at the actual display size and density. Let the render provide the silhouette and platform effects, and keep the editable source with a record of the export settings. When native rendering is unavailable, identify the web approximation. For a real third-party app, use verified official artwork for the target.

## Platform symbols and state

Identify the platform, OS version, surface and state before choosing glyph, container, color or animation. Prefer native controls and current official examples or supplied screenshots. Do not redraw status bars or system chrome from memory.

For an iOS Control Center-style connectivity illustration, inspect the relevant enabled/disabled/disconnected state: active Wi-Fi commonly uses a blue treatment and active cellular a green treatment. Preserve those semantic roles when that is the referenced surface. Do not apply colored circles universally to Settings rows, status-bar glyphs, disabled controls or watchOS merely because they represent Wi-Fi or cellular. Verify connected versus enabled semantics and keep a non-color cue. If no reference can be verified, disclose the approximation instead of claiming exact platform fidelity.

## Inspect in place

Review full context and close-up at actual desktop/phone sizes and supported themes: wrong artwork, missing images, soft edges, unexpected background, clipped marks, stretched badges, mismatched strokes, double masks and poor optical alignment. Judge staged content, such as slides and product scenes, at the size it renders on the host page rather than at its design canvas size; scale type and marks down until they sit calmly in the page instead of overpowering it. Check that borders stay crisp: where a solid border blends into a shadow or makes an edge look blurry, switch to black or white at low opacity, matched to the color scheme. Check missing-asset fallbacks, accessible names and changed control states. Do Less must preserve meaningful native color and official marks; Stageshow must preserve asset identity while composing the scene. Fix applicable failures before calling the asset pass complete.

## Primary references

- [Lucide React](https://lucide.dev/guide/react) and [brand-icon eligibility](https://lucide.dev/contribute/icons/eligibility).
- [Apple App Store marketing resources](https://developer.apple.com/app-store/marketing/guidelines/).
- [Google Play branding](https://developer.android.com/distribute/marketing-tools/brand-guidelines).
- [Apple app-icon HIG via Sosumi](https://sosumi.ai/design/human-interface-guidelines/app-icons).
- [Apple Watch state-symbol reference](https://support.apple.com/en-us/108038); use the actual target's reference for iPhone controls.

These are references, not redistributed artwork or grants to reuse trademarks. Retrieve current assets for the actual project; do not embed a frozen brand library inside Primetime.
