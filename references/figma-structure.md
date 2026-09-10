# Figma structure gate

Read this reference only when the deliverable creates or edits a Figma file, page, frame, component, or screen.

## Auto Layout requirement

- Use Auto Layout for every content-bearing or layout-bearing frame, including page sections, navigation, cards, lists, forms, dialogs, buttons, action rows, and repeated modules.
- Control spacing through parent padding and item spacing rather than manually placing siblings with independent x/y coordinates.
- Set `Hug contents`, `Fill container`, and fixed dimensions deliberately according to content and parent behavior. Do not make every layer fixed-size.
- Put editable text inside real containers with intentional wrapping and content-driven height. Long content must wrap or expand inside its container without crossing dividers, clipping, or relying on hard-coded line breaks.
- Establish shared headers, footers, titles, and spacing baselines before page-specific content in multi-page work.

## Components and exceptions

- Use one component plus instances for repeated same-module groups; preserve the same layer and Auto Layout structure across related variants and states.
- Keep controls, icons, arrows, badges, and labels inside deliberate internal padding rather than aligning them by accidental coordinates.
- Absolute positioning is allowed only for intentional overlap such as backgrounds, floating controls, overlays, badges, or decoration. Document the reason; do not construct the normal page flow with absolute positioning.
- Do not add meaningless wrapper frames merely to increase the Auto Layout count. Each container must express a real grouping, component, alignment, or sizing responsibility.
- Keep implementation annotations outside user-visible frames and final screenshots.

## Figma verification

Before handoff, inspect the actual structure and rendered result:

- direct-child sequence and semantic grouping;
- Auto Layout direction, alignment, padding, and item spacing;
- `Hug`, `Fill`, fixed, and min/max sizing behavior where applicable;
- component/instance reuse and related-state structural consistency;
- long strings, localization expansion, missing content, repeated content, and resized containers;
- bounds, clipping, text wrapping, divider crossing, and overflow;
- full-screen comparison with the approved reference.

Do not claim a Figma output is structurally complete from screenshots alone. Do not claim it is visually complete from layer metadata alone; both hierarchy and rendered evidence must pass.
