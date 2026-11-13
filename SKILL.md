---
name: ui-quality-gates
description: Apply cross-project quality gates when creating, editing, implementing, or reviewing product UI, Figma screens, prototypes, or frontend pages. Route work in strict order through template inheritance, system composition, then exploration; enforce approved-reference and design-system alignment, exact semantic typography, single information ownership, semantic deduplication, user-versus-system visibility, necessary-style-only hierarchy, connected-state coverage, and evidence-based delivery. For Figma outputs, require Auto Layout. Use alongside applicable general graphic/UI/UX skills; do not use for standalone posters, raster image generation, or project-specific business rules.
---

# UI Quality Gates

Apply these gates as a user-specific quality layer on top of applicable general design guidance and the active project's business rules and design system. Do not replace an approved project system with generic aesthetics.

## Scope and precedence

Use this skill for product UI, Figma screens, prototypes, frontend pages, and UI reviews, including customer-facing products and internal tools.

- The user's current explicit request and approved reference define the target scope.
- Current project business rules and the active design system define facts, components, tokens, and brand language.
- This skill governs cross-project structure, consistency, information ownership, visibility, and verification.
- Do not route standalone posters, raster image prompts, or project-specific generation pipelines here merely because they are visual.

## Three-mode routing

Before the first implementation or Figma write, determine one primary mode for the requested design scope. Apply template constraints only to the parts actually covered by that template; a standard dialog shell does not make its new business content or the whole page a template copy. User-requested exploration of content or composition still inherits applicable standard controls. Evaluate the modes strictly in the order below and stop at the first applicable mode. Do not skip a higher-priority mode because a lower-priority mode would be easier, faster, or more visually interesting. When the available evidence is sufficient, make the determination internally instead of asking the user to select a mode.

### 1. Template inheritance

Use this mode whenever the user names or supplies a reference page, reference node, existing workflow, previous product template, or approved screen/state that can serve as the target's structural baseline. A different product, market, copy set, or business state does not by itself invalidate the template.

- Inspect and reuse the reference node's actual editable structure. Do not redraw it from a screenshot, visual impression, or assistant-invented approximation.
- Lock parent-child hierarchy, child order, component and instance provenance, dimensions, relative placement, Auto Layout behavior, padding, gap, radius, semantic typography, alignment, fill type and parameters, opacity, blend mode, masks, and clipping.
- For replication or narrow repairs, change only the user-authorized differences. For requested design or exploration, include necessary content-slot structure, composition, and content-driven dimensions in `allowed_changes` without seeking approval for routine design choices. Keep unrelated standard component behavior intact.
- Treat every property not listed in `allowed_changes` as locked.
- Do not leave this mode for system composition or exploration merely because redesigning seems cleaner or more convenient.

### 2. System composition

Use this mode only after confirming that no inheritable template exists and an approved design system, documented page pattern, component library, or comparable screen set does exist.

- Map the target to the closest approved page pattern and compose it from the existing skeleton, components, semantic typography, tokens, spacing rules, and layout behavior.
- Do not substitute a generic assistant-invented mobile or web template.
- Keep new hierarchy, styles, and interactions to zero unless a distinct requirement cannot be represented by the approved system; record the source and reason for any necessary exception.
- If sufficient system evidence exists, do not enter exploration merely to improve novelty or visual variety.

### 3. Exploration

Use this mode only when neither an inheritable template nor sufficient approved system evidence exists.

- Create exploration in a separate draft area. Do not overwrite an approved reference, existing template, or user-authored baseline.
- Preserve confirmed business rules, platform constraints, and foundational components; exploration is controlled design work, not permission for arbitrary invention.
- If the business outcome is unclear, authoritative requirements conflict, or a genuinely new interaction capability requires a product decision, stop and request that decision instead of disguising the uncertainty as visual exploration.

### Mode record and validation

Before writing, record internally the smallest useful contract:

- `mode`
- `reference_file` and `reference_node`, when applicable
- `target_nodes`
- `allowed_changes`
- `locked_properties`
- `invariant_scope`: the component parts and behavior covered by the reference
- `creative_scope`: content and composition open to design under the current request

Do not place this process record on the product canvas or require the user to approve routine implementation choices.

For template inheritance, compare the invariant scope against the reference. Content slots may contain different node types, counts, and content-driven dimensions when the task requires them; check those against the requested outcome and layout quality, not against the reference content tree. Outside `allowed_changes`, require zero unexpected node additions or deletions and zero unexplained differences in hierarchy, dimensions, relative placement, Auto Layout, component provenance, fills, opacity, blend modes, masks, clipping, radius, alignment, and semantic typography. A screenshot-only resemblance is not sufficient.

For system composition, verify that standard components, type roles, spacing rules, and interaction conventions have an approved source. New task-specific content groupings need a clear information purpose; they need not duplicate an unrelated page hierarchy. For exploration, verify that the draft is isolated and all approved baselines remain untouched. A failed mode-specific check blocks completion reporting.

## Start gate

Before freeform styling or implementation, inspect the affected screen and connected states, then establish the smallest useful version of these inventories:

1. **Reference and system:** nearest approved reference screen; active components, styles, variables, tokens, and platform conventions.
2. **Typography:** semantic role -> size -> weight -> line height -> color -> usage.
3. **Information ownership:** item -> user question -> source -> primary module -> allowed secondary reference -> reason -> CTA.
4. **Visibility:** internal rule -> user impact -> visibility class -> user-facing translation -> location.
5. **States:** default plus relevant loading, empty, error, disabled, success, recovery, long-content, localization, and responsive states.

Keep the inventories proportional to the task. A narrow edit may use a compact evidence summary, but must still inspect the affected screen and connected states.

### Project specification routing gate

- If the active project's `AGENTS.md` or current user instructions name an existing page-generation specification, design-system guide, component library, or current-project handoff, read those sources before the first UI/Figma write. Treat them as the implementation entrypoint; do not create a parallel design grammar, generic page template, or replacement specification.
- If no exact one-to-one reference page exists, do not treat that as permission for freeform design and do not stop merely for that reason. Map the target to the closest documented page or workflow pattern, inspect comparable approved screens, and compose the page from the existing skeleton, semantic styles, layout rules, and design-system components.
- Stop for user input only when the business outcome is ambiguous, authoritative sources conflict, or the task requires a genuinely new interaction capability not covered by the approved system.
- Keep this routing check lightweight. Determine the selected page pattern, reusable skeleton, component sources, and allowed content/state differences internally; do not add process commentary to the product canvas or burden the user with an audit report unless requested.

## Execution gates

### Preserve the approved system

- Reuse the reference screen's hierarchy, page skeleton, components, tokens, spacing logic, and related-state structure.
- Reuse the project's canonical generation specification when one exists. Do not substitute an assistant-invented generic mobile page pattern, and do not reuse a newly generated screen as the next screen's template until it has passed the applicable reference and system checks.
- Add a visual, typographic, component, or interaction level only when it has a distinct semantic job or an explicit source requirement. Name and justify the exception.
- Do not add cards, labels, colors, controls, decoration, or nested containers merely to make the page feel richer.
- Resolve inconsistency in shared styles, variables, components, tokens, or layout rules instead of patching isolated nodes.

### Check component invariants without freezing content

- Before writing, distinguish the standard shell and controls from task-specific content. Reuse the actual applicable reference structure; using a library button alone does not establish that a whole dialog follows its template.
- For sheets and dialogs, compare shell shape, title/close relationship, control placement, touch targets, spacing rules, and content/action regions with the selected reference. Do not impose one project's dimensions or close-button arrangement on every product.
- Preserve sizing behavior rather than a screenshot's fixed height. A form may replace a list and change overall height while retaining the shell's anchor and control structure.
- Validate icons against the source aspect ratio, including both container and visible glyph. Use proportional scaling and deliberate layout sizing; let surrounding content reflow rather than stretch or squash the icon. Non-square source assets remain non-square unless the user explicitly requests distortion.
- Check repeated affected instances as a group, including relevant long-content states. Confirm color, opacity, and alignment after size changes.
- Report invariant differences, intentional content differences, affected-instance coverage, and rendered evidence proportionally to the task. Skill invocation, successful writes, and library usage are not acceptance evidence by themselves.
- Stop after the affected scope passes. Do not erase justified design differences or revise unrelated screens to achieve mechanical uniformity.

### Enforce semantic typography

- Text with the same semantic role must use exactly the same size, weight, line height, color, alignment, and usage parameters.
- Reuse shared text styles or code tokens across repeated modules and related pages.
- Do not create a one-off text size for a special state unless the role is genuinely different or the approved source requires it.
- Do not shrink text to hide overflow. Fix copy length, container sizing, wrapping, grouping, or disclosure first.

### Give information one owner

- Each fact, status, value proposition, and action has one primary owner on a page.
- Detect duplication by meaning, not string equality. Different wording that answers the same question or leads to the same action is still duplication.
- Merge modules that concern the same object, answer the same user question, and lead to the same action. If similar modules remain separate, state their different jobs.
- Repeat only when needed for high-risk or time-critical warnings, confirmation, context preservation, or accessibility equivalence. Keep the repeated form minimal and record the reason.

### Separate system information from user information

- User-facing UI should explain what happened, the user impact, relevant conditions/cost/coverage/timing, the next action, and any necessary responsibility boundary.
- Keep raw enums, field or node IDs, routing/priority/frequency/event/fallback logic, prompts, model chains, analytics, components, APIs, data sources, debug controls, and operations configuration out of ordinary user-facing screens.
- If an internal rule affects eligibility, cost, coverage, outcome, timing, privacy/consent, or available actions, do not merely hide it. Translate it into an understandable condition, result, impact, and action without exposing the mechanism.
- An explicitly internal diagnostic or operations screen may expose system details because diagnosis is the user's task. Label and group them clearly, and prevent them from leaking into the customer workflow.

### Cover real content and states

- Preserve component and layer structure across related states; change only state-specific content, status, controls, and content-driven size.
- Test real and worst-reasonable content, including long copy, localization expansion, missing data, repeated items, and narrow widths.
- Fix overflow through container behavior and information structure, not arbitrary type reduction or clipping.

## Figma outputs

For any Figma creation or edit, read [references/figma-structure.md](references/figma-structure.md) before writing. Treat editable Auto Layout structure as a delivery requirement, not optional polish. Default layout-only groups to zero padding and control separation with parent item spacing (gap), including outer content groups inside screens; preserve internal padding required by approved components. See the reference for scope and exceptions.

## Delivery gate

Do not report the applicable scope complete until the actual artifact passes:

- **Typography:** zero unclassified visible styles, zero multiple parameter sets for one semantic role, zero unexplained one-off sizes.
- **Information architecture:** zero unjustified repetition, synonymous repetition, duplicate action entrances, or unjustified near-duplicate modules.
- **Visibility:** zero internal-mechanism leakage, untranslated system language, or omitted user-impacting conditions.
- **Structure:** approved-reference hierarchy, repeated-module consistency, connected states, long-content behavior, bounds, alignment, wrapping, and overflow checks pass.
- **Visual evidence:** compare the full screen and relevant states, not only isolated components or metadata.

Provide the inventories or an equivalent evidence summary in the handoff. State exactly which screens and states were verified; never turn installation of a rule, inspection of metadata, or a partial check into a claim that the whole project was audited.

## Root-cause rule

Treat typography inconsistency, repeated information, internal-language leakage, and fragile layout as structural failures. Fix the responsible token, component, module ownership, visibility classification, or layout behavior instead of cosmetically hiding the symptom.
