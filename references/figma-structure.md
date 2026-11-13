# Figma structure gate

Read this reference only when the deliverable creates or edits a Figma file, page, frame, component, or screen.

## Auto Layout requirement

- Use Auto Layout for every content-bearing or layout-bearing frame, including page sections, navigation, cards, lists, forms, dialogs, buttons, action rows, and repeated modules.
- Default layout-only groups to zero padding on all four sides. Control spacing between siblings and groups through the parent Auto Layout item spacing (`gap`), not child padding, empty spacer layers, or independent x/y coordinates. Figma has no per-child CSS margin: express the requested outer spacing through the enclosing layout gap.
- Set `Hug contents`, `Fill container`, and fixed dimensions deliberately according to content and parent behavior. Do not make every layer fixed-size.
- Put editable text inside real containers with intentional wrapping and content-driven height. Long content must wrap or expand inside its container without crossing dividers, clipping, or relying on hard-coded line breaks.
- Establish shared headers, footers, titles, and spacing baselines before page-specific content in multi-page work.

## Simple grouping and outer content containers

- Apply this rule to board-level arrangements and to content groups inside screens. An outer group containing an illustration or product graphic plus explanatory text should also use vertical Auto Layout; do not stop at organizing the overall board.
- Use the fewest meaningful levels: for example, an outer content group with a graphic and text as its two children. Use horizontal or vertical Auto Layout according to their actual relationship, zero padding, and one explicit gap. Avoid decorative wrappers and deeply nested spacing containers.
- Preserve the intended width (fixed or fill as appropriate), use `Hug contents` for content-driven height, and let text wrap and expand. Keep a complex illustration's internal composition intact when only its outer layout needs changing.
- Distinguish layout spacing from component insets. Retain internal padding required by an approved button, field, card, dialog, touch target, or page safe area. Do not erase functional insets globally. An explicit user request to change the target grouping overrides its old spacing arrangement; otherwise preserve locked reference properties.
- When converting a regular Figma Group, use an Auto Layout frame with the same semantic contents. Preserve content, styles, asset proportions, and intentional overlaps; only change the authorized hierarchy and layout behavior.

## Components and exceptions

- Use one component plus instances for repeated same-module groups; preserve the same layer and Auto Layout structure across related variants and states.
- Keep controls, icons, arrows, badges, and labels inside deliberate internal padding rather than aligning them by accidental coordinates.
- Absolute positioning is allowed only for intentional overlap such as backgrounds, floating controls, overlays, badges, or decoration. Document the reason; do not construct the normal page flow with absolute positioning.
- Do not add meaningless wrapper frames merely to increase the Auto Layout count. Each container must express a real grouping, component, alignment, or sizing responsibility.
- Keep implementation annotations outside user-visible frames and final screenshots.

## Flow connector routing

- For delivery-board connectors, follow `offline-design-prototype-html/references/figma-board-delivery.md` for routing and the current user's reference for visual treatment.
- Start beside the actual clickable control or region. Connectors may overlay clear space in the source page; do not force every start to the outside edge or page midpoint. Avoid obscuring text and important controls.
- Prefer a horizontal direct connection to an adjacent target's visible edge. Do not route to a target title or field unless that exact anchor is necessary to explain the interaction.
- When skipping intervening pages, a source-bottom to target-bottom route through the lower blank corridor is valid and often needs only two rounded turns. Add a nearby label identifying the triggering action. Do not force a side-bottom-side detour back up to the target title.
- Keep straight path segments orthogonal, use the approved rounded corners and endpoint markers, and minimize crossings. Do not move approved pages merely to accommodate a connector.
- Verify every source/action/target relationship, overlays and labels at readable scale, then inspect the full board. A geometric pass alone does not establish semantic correctness.

## Figma verification

Before handoff, inspect the actual structure and rendered result:

- direct-child sequence and semantic grouping;
- Auto Layout direction, alignment, zero padding for layout-only groups, parent-controlled item spacing, and the reason for any retained component insets;
- outer content groups inside the affected screen, not only board-level groups; no empty spacer layers or redundant wrappers;
- `Hug`, `Fill`, fixed, and min/max sizing behavior where applicable;
- component/instance provenance and related-state consistency within the invariant scope;
- sheet/dialog shell, title/close relationship, touch targets, and content/action slot boundaries against the selected reference;
- icon container and internal vector aspect ratios against the source, proportional scale, and explicit Auto Layout sizing;
- repeated affected instances, with count and any justified exceptions;
- long strings, localization expansion, missing content, repeated content, and resized containers;
- bounds, clipping, text wrapping, divider crossing, and overflow;
- full-screen comparison with the approved reference, separating fixed component behavior from permitted content differences. Different slot contents and content-driven heights are not failures by themselves.

Do not claim a Figma output is structurally complete from screenshots alone. Do not claim it is visually complete from layer metadata alone; both hierarchy and rendered evidence must pass.
