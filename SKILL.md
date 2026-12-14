---
name: ui-quality-gates
description: Apply cross-project quality gates when creating, editing, implementing, or reviewing product UI, Figma screens, prototypes, or frontend pages. Determine design deltas and reuse, and research relevant target-market references before new design without a complete approved template. Route work through template inheritance, system composition, then exploration; enforce design-system alignment, semantic typography, information ownership, user-versus-system visibility, connected-state coverage, and evidence-based delivery. For Figma outputs, require Auto Layout. Use alongside applicable general graphic/UI/UX skills; do not use for standalone posters, raster image generation, or project-specific business rules.
---

# UI Quality Gates

Apply these gates as a user-specific quality layer on top of applicable general design guidance and the active project's business rules and design system. Do not replace an approved project system with generic aesthetics.

## Scope and precedence

Use this skill for product UI, Figma screens, prototypes, frontend pages, and UI reviews, including customer-facing products and internal tools.

- The user's current explicit request and approved reference define the target scope.
- Current project business rules and the active design system define facts, components, tokens, and brand language.
- This skill governs cross-project structure, consistency, information ownership, visibility, and verification.
- Do not route standalone posters, raster image prompts, ordinary presentation slides, or project-specific generation pipelines here merely because they are visual. A presentation skill may borrow the three-mode selection principle without activating this entire product-UI workflow; apply full UI gates only to actual product UI being designed or reviewed.

## Design responsibility, scope, and questions

Deliver an experience whose visual organization, controls, interaction paths, and necessary states are resolved well enough to implement. Codex owns these design decisions within the user's authorized scope; do not hand them back to the user, product, business, or engineering as routine clarification questions.

Before three-mode routing, compare the requested experience with approved prior work and determine the design delta:

- **New or changed design/interaction:** design the affected structure, controls, representative states, entry, destination, and return behavior. A genuinely new interaction form is design work, not by itself a reason to stop for permission or a business decision.
- **Existing capability with content/configuration changes:** reuse its verified pattern and identify the necessary differences. New products, benefit types, fields, document requirements, option counts, eligibility thresholds, or trigger conditions do not each require a new screen. Add representative design only when they change layout behavior, control type, dependencies, validation, accessibility, or the user's action path.
- **Previously covered or unaffected capability:** reuse its source and connection to the changed scope. Do not reopen or redraw it merely because the current PRD mentions it. Preserve explicit requests for complete flows, all states, or a consolidated version by reusing approved assets.

Keep this judgment compact in the existing working record: what needs new design, what is reused and from where, and which unresolved fact actually changes a design decision. Do not create an approval checklist or put this internal inventory on the canvas. Scope decisions are not permission to omit changed paths or leave unresolved design work to implementers.

Ask a blocking clarification only when all of these are true:

1. The missing or conflicting fact changes a concrete in-scope user-facing fact, decision, action, or result.
2. The current request, owning sources, and approved references cannot resolve it.
3. It requires an unconfirmed business outcome or system capability, rather than a design choice that Codex can make.

Name the affected design decision and the unresolved source conflict or capability; group related questions instead of serially asking for every field. If no concrete design impact can be identified, do not interrupt. Continue all independent work. Keep unresolved factual values out of asserted final copy; do not invent them or make a complete business configuration inventory a prerequisite for designing an established interaction pattern. Trigger-only conditions may need a concise implementation note, not a new screen for every condition value. Preserve user-relevant cost, coverage, consent, and outcome information wherever the experience requires it.

## Reference discovery before new design

When the requested design is not fully covered by an applicable approved template, research relevant references before composing or writing the uncovered part. This includes new content or interaction inside an existing sheet, dialog, or page shell: having standard components does not resolve the business presentation. The research is normal design work; do not wait for the user to ask for competitors or provide examples.

Follow [Reference research](references/reference-research.md): first inspect project sources and comparable approved pages, then search actual product pages and materials in the target market and language for the unresolved design problem. Broaden to other markets or adjacent products when useful. Inspect the relevant visual content and available interaction evidence; search snippets or a list of links are not sufficient.

Record only the useful sources, observed patterns, applicability, and adopted decisions in the current project's working record. Preserve the approved system and distinguish reusable templates from external inspiration. Pure copy/data changes or repairs fully resolved by an existing reference do not require a new competitor study; reuse relevant, still-applicable research rather than repeat it. Research must not expand the requested screens or create a user approval step.

## Three-mode routing

Before the first implementation or Figma write, use the reference discovery above to determine one primary mode for the requested design scope. Apply template constraints only to the parts actually covered by that template; a standard dialog shell does not make its new business content or the whole page a template copy. User-requested exploration of content or composition still inherits applicable standard controls. Evaluate the modes strictly in the order below and stop at the first applicable mode. Do not skip a higher-priority mode because a lower-priority mode would be easier, faster, or more visually interesting. When the available evidence is sufficient, make the determination internally instead of asking the user to select a mode.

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
- Apply the clarification test above to unresolved business outcomes, authoritative conflicts, or unconfirmed system capabilities. Pause only the dependent decision; continue independent design. A new interaction form alone does not trigger clarification.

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

### Route delivery shells to the delivery skill

When the task creates, edits, or reviews a handoff board, design overview, or text outside product screens (chapter titles, scenario labels, design rationale, implementation notes), load `offline-design-prototype-html` from the active skill catalog and run its content-admission workflow before writing. `figma-use` and this UI gate alone do not cover reader-facing handoff copy. Apply this route to the delivery shell only; do not restyle product UI or expand a narrow product edit into an unrelated documentation task.

Before freeform styling or implementation, inspect the affected screen and connected states, then establish the smallest useful version of these inventories:

1. **Reference and system:** nearest approved reference screen; active components, styles, variables, tokens, and platform conventions.
2. **Typography:** semantic role -> size -> weight -> line height -> color -> usage.
3. **Information ownership:** item -> user question -> source -> primary module -> allowed secondary reference -> reason -> CTA.
4. **Visibility:** internal rule -> user impact -> visibility class -> user-facing translation -> location.
5. **States:** representative states needed to explain or verify the changed experience, including relevant loading, empty, error, disabled, success, recovery, long-content, localization, and responsive behavior. This inventory is not an automatic list of new frames for every business condition.

Keep the inventories proportional to the task. A narrow edit may use a compact evidence summary, but must still inspect the affected screen and connected states.

### Reference interaction contract

For work that creates or changes a user flow, state, or action entry, establish the interaction contract before composing screens. A spacing-only edit may reuse an already verified contract and check that it remains intact.

- Extract from the user's current requirements, authoritative project knowledge, and the actual reference flow: information already visible at the entry, trigger/control, available action and conditions, destination or external system action, and return/data-preservation behavior. Record source pointers and allowed behavioral differences alongside the existing mode record; keep this compact and internal.
- Template inheritance includes these behavioral relationships, not only layers and visual styles. A direct-action reference must remain direct unless the current requirement or an authoritative rule calls for an intervening step. Do not silently replace a task action with a generic “View details” route.
- Before adding an intermediate screen, identify the distinct information, decision, required confirmation, or operation it owns. If it only repeats the entry's message and asks for another click to the same action, remove it. Do not invent mandatory steps to fill a familiar flow template. Preserve source-required confirmations and necessary review screens.
- Verify every affected path against this contract before visual acceptance. In static designs, check actual source controls, visible copy, destination frames/system-action annotations, and connectors together. In runnable prototypes or UI, exercise the actions and returns. Do not claim working clicks, submissions, or system calls from a static diagram.
- Missing evidence is not permission to invent a route. Resolve it from the supplied sources first; ask only if the business outcome remains genuinely unresolved. Do not ask the user to re-explain relationships already established by the reference or current instructions.

### Project specification routing gate

- If the active project's `AGENTS.md` or current user instructions name an existing page-generation specification, design-system guide, component library, or current-project handoff, read those sources before the first UI/Figma write. Treat them as the implementation entrypoint; do not create a parallel design grammar, generic page template, or replacement specification.
- If no exact one-to-one reference page exists, run the reference-discovery step before designing the uncovered part. Map the target to the closest approved page or workflow pattern, use relevant observed patterns to inform the new content or interaction, and compose with the existing skeleton, semantic styles, layout rules, and design-system components. A missing exact template is not permission to skip research or stop designing.
- Apply the design-scope and clarification test above before asking for input. An absent exact template or a new interaction form is a design responsibility; only a consequential unresolved business outcome or unconfirmed system capability can block the dependent work.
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

- Compare text within the same semantic role, component variant/state, theme, locale, and responsive layout context. Within that context, size, weight, line height, color, alignment, and usage parameters must be consistent.
- Preserve source-backed differences across disabled/selected states, themes, languages, and breakpoints through shared tokens or component variants. Record the applicable source; do not invent a new role or context for each node to excuse accidental inconsistency.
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

- **Design scope:** new design decisions are resolved; reused capabilities have a usable source and clear connection; no unexplained screen expansion for content/configuration differences. Review every added frame and blocking question against its concrete design impact.

- **Reference basis:** new design outside a complete approved template has a focused research record connecting inspected examples to the actual design decisions. Distinguish observed visual/interaction evidence from assumptions and inaccessible sources; a token search or link list is not a completed reference step. Apply the source-limit handling in Reference research rather than invent evidence or claim the design was reference-validated.

- **Behavior first:** the affected entry-information-action-destination-return contracts match the requirements and sources; zero unexplained intermediate screens or indirect replacements of direct actions. A routing failure blocks completion even when layout, grouping, and screenshots pass.

- **Typography:** zero unclassified visible styles, zero unexplained parameter differences within one semantic role and the same variant/state, theme, locale, and responsive context, zero unexplained one-off sizes.
- **Information architecture:** zero unjustified repetition, synonymous repetition, duplicate action entrances, or unjustified near-duplicate modules.
- **Visibility:** zero internal-mechanism leakage, untranslated system language, or omitted user-impacting conditions.
- **Structure:** approved-reference hierarchy, repeated-module consistency, connected states, long-content behavior, bounds, alignment, wrapping, and overflow checks pass.
- **Visual evidence:** compare the full screen and relevant states, not only isolated components or metadata.

Provide the inventories or an equivalent evidence summary in the handoff. State exactly which screens and states were verified; never turn installation of a rule, inspection of metadata, or a partial check into a claim that the whole project was audited.

## Root-cause rule

Treat typography inconsistency, repeated information, internal-language leakage, and fragile layout as structural failures. Fix the responsible token, component, module ownership, visibility classification, or layout behavior instead of cosmetically hiding the symptom.
