# PacketPulse 2.0 — Design System & UX Guide

Created by: Kartik B | 1000110
Created time: November 26, 2026 1:21 PM
Category: Strategy doc
Last edited by: Kartik B | 1000110
Last updated time: November 30, 2026 1:41 AM
Status: Active

**Document control:** Owner: Product Owner / Design System stewardship | Status: Living canonical; audit in progress | Last reviewed: 2026-11-29

<aside>
⚖️

**Binding design-system authority — 29 November 2026**

The owner has directed full implementation of the uploaded Design System Laws across PacketPulse, including re-opening and changing earlier approved directions where the Laws or evidence require it. The Laws and full-audit record now supersede conflicting legacy guidance in this page. Prior decisions remain historical; they are not exemptions.

Audit and remediation cover palette/color roles, tokens, typography, logo and assets, foundations, components/APIs/states, patterns, accessibility, responsive behavior, workflows/screens, Figma/code parity, documentation, governance and metrics. Do not call an item complete without direct evidence and validation.

Current audit record: [PacketPulse — Design System Laws Adoption & Full Audit](PacketPulse%20%E2%80%94%20Design%20System%20Laws%20Adoption%20&%20Full%20A%20427520a4e11381ee9f3bd9489b4817c7.md)

</aside>

> **Canonical page status:** Living Design System & UX Guide. The audited v8.0 full-length Markdown release and source crosswalk are the companion export; this page carries the current active decisions and core design/component contracts.
> 

# Design System and UX Guide

## Design direction

PacketPulse's visual identity and foundations are under the owner-directed Design System Laws audit. Violet-led / Signal Grove is a prior direction, not a final constraint. Establish the final visual identity from user needs, product evidence, token architecture and accessibility validation. Preserve deliberate whitespace, strong hierarchy, emotional comfort and frictionless task completion; avoid generic templates and visual trends without user value.

## Workspace families

- **Editorial Workspace:** community, resources, discussions, learning, profile and reading.
- **Analytical Workspace:** operations, recruitment, admin, analytics and monitoring.
These are complementary patterns, not rigid product silos.

## Visual foundation — audit required

All prior brand, palette, module-color and theme statements in this section are superseded by the 29 Nov owner instruction. Earlier values are historical candidates only; no color is locked by prior approval.

The former “transparent overlay only” pattern direction and background-preservation constraint are also superseded for this full audit. Inspect existing backgrounds, layouts, patterns and surfaces; retain or change them based on Laws, actual user context, accessibility and consistency. Preserve source assets and history; version approved changes.

## Prior creative-direction notes — retained as exploration, not constraint

Earlier visual studies, transparent-overlay instructions, pattern names and examples are retained as optional exploration history. They do not freeze colors, backgrounds, compositions, typography, effects or product surfaces. Under the 29 Nov owner mandate, audit the whole experience and retain, refine, replace or remove these elements according to user need, token consistency, accessibility, performance and evidence. Do not copy an inspiration reference as a template; preserve original assets and record provenance.

## Pattern vocabulary

Packet Routes, Node Constellation, Signal Waves, Pulse Trails, Radar Echo, Secure Layers, Data Flow and Packet Matrix are starter concepts, not a closed set. Use multi-colour exploration; do not restrict motifs to green.

## UX and motion

Use clear hierarchy, responsive density, meaningful feedback, microinteractions and reduced-motion support. Dense operational views may be compact; long-form reading remains comfortable. Preserve focus, URL/history, filters, selected state, scroll and parent context in nested flows.

## Prototype boundary

Owner-approved prototype patterns are for review and disposition (retain/refine/restrict/remove). They are not production approvals or evidence of implementation.

## User-centred design and psychological responsibility — owner direction (27 Nov 2026)

**This is a product-wide design constraint and creative brief.** It refines the existing open creative direction; it does not lock PacketPulse into one visual style.

### Design from the user's lived context

Start each design with: who is using it, in what situation, what they are trying to accomplish, what uncertainty or emotional friction they may have, what information/action they need next, and what the interface must not make them feel or disclose.

Consider the distinct contexts of a fresher building confidence, a learner trying to understand progress, a professional exploring opportunities, a recruiter evaluating evidence, and a community member seeking belonging. Do not assume all users need a command centre, dashboard density, gamification or futuristic effects.

### Psychology to apply in observable UX

- **Cognitive load:** reduce competing visual signals, unnecessary choices, repeated labels and decorative complexity. Group information by the user's task and reveal detail when it becomes relevant.
- **Hierarchy and attention:** establish one clear primary purpose/action per context. Use contrast, scale, spacing and placement to guide—not hijack—attention.
- **Autonomy:** support skip, back, edit, explore, dismiss and privacy control where appropriate. Avoid coercive funnels, false urgency, dark patterns or shame-based completion.
- **Competence and progress:** show meaningful evidence of learning or completion, explain what changed and what the next step means. Do not invent scores, progress percentages, match certainty or achievement states.
- **Trust and transparency:** make verification, recommendations, recruiter access, payments and system status explainable. Visual polish must never imply a security guarantee, live data, verified status or AI certainty that the product cannot substantiate.
- **Belonging and dignity:** make first participation approachable; avoid status displays that humiliate newcomers or turn community contribution into a raw activity contest.
- **Attention ethics:** notifications, badges, motion and highlights must correspond to useful events. Do not use variable reward, endless stimulation or decorative urgency merely to increase retention.

These are design hypotheses and professional principles, not claims that a particular effect works for every person. Validate important decisions with usability evidence.

### Visual creativity with purpose

Creative work may explore composition, typography, texture, illustration, colour, pattern, depth, editorial layouts and interaction. The deciding test is not “does it look futuristic?” but “what does this help the user perceive, understand, remember or do?”

The Isometric Network Modules / Network Landscape and any dark glass / organic data-stream references are **inspiration, not templates to copy**. Avoid generic AI/fintech aesthetics: gratuitous glowing neural spheres, meaningless HUD labels, glass panels without a task, random node networks and constant neon. Use a network metaphor only when it explains a real relationship—people, knowledge, evidence, opportunity, routes or system connectivity.

### Artifact and screen design brief

For each screen, illustration, pattern or interactive artifact, document:

1. User and context; primary task and desired outcome.
2. Psychological need or friction (uncertainty, trust, orientation, confidence, belonging, decision effort).
3. Functional meaning of each prominent visual element.
4. Information hierarchy and why each item receives attention.
5. Interaction and state behavior, including failure and recovery.
6. Motion rationale and static/reduced-motion alternative.
7. Accessibility, responsive behavior, performance and privacy.
8. Validation plan: what we need to observe or test, and what would cause us to retain, refine, restrict or remove the design.

### Micro-animation principles for Claude

Motion is feedback or orientation—not decoration by default. Use short, purposeful transitions for cause-and-effect (selection, save, expand, route change, verification result, progress update); preserve spatial continuity where it helps users understand where content went. Prefer subtle, non-looping state transitions over perpetual ambient animation. Avoid animating every node, card or badge.

- Never animate to imply a real-time signal when the underlying data is static or delayed.
- Do not make status depend on animation or colour alone; provide text/state semantics.
- Respect `prefers-reduced-motion`; offer stable alternatives and avoid parallax, flashing, large zooms or motion that can cause discomfort.
- Pause nonessential effects off-screen or when the page is inactive; avoid continuous GPU-heavy 3D on ordinary product screens.
- Prefer CSS/SVG for simple effects; use WebGL/3D only when it provides a meaningful, tested user benefit.
- Measure performance on mobile and low-powered devices; keep motion interruptible and never delay a user's action.
- Animation timing/easing should be consistent with the component's purpose and current design tokens, not selected solely for spectacle.

**Review rule:** If removing a visual or animation makes the task clearer without losing meaningful information, remove it. The user experience—not the portfolio image—is the success criterion.

## Approved identity and design-system direction

Palette, identity and logo decisions are under the owner-directed full audit. The previously approved foundation below is historical baseline only; it is not exempt from the Design System Laws. Record final choices only after token, accessibility, product-use and brand-system validation.

### Brand idea

**Confident, technical, distinctive, human.** A connected pulse/network mark can communicate people, learning, evidence and opportunity—but only if its geometry remains recognizable at small sizes and its paths do not become generic decorative circuitry. Keep the wordmark legible and distinctive; evaluate its final color and treatments against the full identity, contrast and small-size audit rather than assuming violet is the required signal. “Connect, Learn & Grow Together.”

### Previous palette baseline — audit reopened

The following values are retained as historical starting evidence, not as a locked or finalized palette: Primary Violet `#615AB9`; Deep `#16133E`; Secondary Violet `#8B7FF7`; Light Background `#F1F5F9`; Forest `#156152`; Signal Lime `#C7FE53`; Soft Forest `#8BBBA5`; plus prior neutral and Payments-blue candidates. Re-evaluate all hues, tonal ramps, semantic roles, status colors, foreground/background pairs, brand use, theme mappings and module boundaries against the Laws and actual product needs. Retain, refine, replace or restrict each value with evidence. Do not publish this list as the final production token palette until the audit and validation are complete.

### Token architecture (Claude-owned refinement)

- Primitive layer: raw brand hues, neutral ramp, semantic ramps; names describe hue/step, not UI use.
- Semantic layer: `color.brand.primary`, `color.brand.secondary`, `color.text.primary`, `color.text.muted`, `color.surface.canvas`, `color.surface.raised`, `color.border.default`, `color.focus.ring`, `color.action.primary`.
- Feedback layer: success, warning, danger, info—each with foreground, background, border, icon; never rely on hue alone.
- Component layer: button, badge, card, input, navigation, chart aliases reference semantic tokens, not raw hex.
- Theme layer: light/dark maps semantic tokens to primitives. Module accents (Community/Learning/Recruitment/Payments) are scoped aliases; do not recolour global surfaces per module.
- Keep source tokens in one canonical file; generate CSS/JSON/platform outputs from it where the app pipeline supports generation. Avoid duplicated hand-maintained hex values.

### Logo exploration and usage

Explore: (1) primary horizontal symbol + wordmark, (2) compact stacked lockup, (3) symbol-only favicon/app icon, (4) monochrome light/dark, (5) one-colour print/low-colour fallback. Test clearspace, minimum size, silhouette recognition at 16/24/32 px, single-colour reproduction, contrast on neutral/brand surfaces, and safe-area padding. No gradients inside the mark until a flat silhouette is approved. Preserve existing logo/source files; create variants as new versioned assets, never overwrite originals.

### Typography and UI-system refinement

Typography is part of the full audit, not yet locked. Evaluate font families, Latin and Indic script coverage, fallback, licensing, weight count, variable-font support, UI/content scales, line-height, fluid vs fixed use, rem sizing, 200% zoom, 45–75-character reading measure (max-width 70ch), tabular numerals and code typography. Inter and JetBrains Mono remain candidates only until the audit validates them; include Noto Sans Devanagari or equivalent tested fallback where needed.

### Colour and accessibility rules

- Target WCAG 2.2 AA: 4.5:1 normal text, 3:1 large text and meaningful UI boundaries/focus indicators. Measure every foreground/background pair; don't infer contrast from the palette board.
- Brand violet is not automatically a text colour on every light surface; use a tested darker accessible step for text and controls.
- Lime/bright violet/teal are accents for emphasis, not large text or full-page fills without contrast testing.
- Separate brand colour from semantic status. Success ≠ brand green by default; danger/warning must remain conventional and unmistakable.
- Include hover, pressed, focus-visible, disabled, selected, loading, validation and high-contrast states; preserve non-colour cues and keyboard focus.
- Gradients are decorative/illustrative unless they encode a meaningful state; never place small text over unstable gradient contrast.

### Brand applications and asset governance

Create social templates for community, learning/assessment, verified skills and jobs with a shared grid, logo-safe zone, typography and adaptable imagery—not one repetitive template. Favicon/app icon: simplified symbol, tested at 16–48 px and in browser tabs, mobile launcher, dark/light backgrounds. Keep SVG master + exported PNG sizes; document asset origin, version, approved use, and source. Store exploration separately from approved assets.

### User-first visual review

For each proposal record audience/context, task, intended psychological support (orientation, trust, confidence, belonging or reduced decision effort), functional meaning, interaction/state, accessibility/performance, and test. Keep/remove an effect based on whether it helps the user understand or act—not whether it looks impressive.

## Color foundation — under audit, not finalized

The earlier “Violet-led + Signal Grove finalized” decision and all associated core values, hierarchy, module boundaries and shade directions are reopened. Treat all recorded hex values and blue/green variants as baseline evidence only.

Audit hue families and ramps (OKLCH), semantic color roles, surface/on-surface pairs, action roles, status roles, focus/interaction states, data visualization, light/dark/high-contrast themes, brand/module usage and actual contrast. Build the DTCG primitive → semantic → component token architecture; components consume semantic tokens. Verify WCAG 2.2 AA on real rendered combinations and never convey meaning by color alone.

Publish a new palette decision only after the audit documents evidence, trade-offs, token mapping, accessibility results and implementation validation. This owner instruction authorizes changes to earlier palette decisions.

## Owner authority under the Design System Laws — 29 November 2026

The prior 27 Nov decision describing the color foundation as finalized and limiting changes to token refinement is superseded. The owner has authorized the full design-system audit and revision, including brand colors, palette, typography, logo and assets, themes, components, patterns and visual direction.

Claude may independently audit and improve these design/UI foundations under the Laws, document rationale and validate the outcome. Product scope, core workflows, privacy, permissions, security policy and consequential product behavior remain owner-governed. The Laws establish the default system requirements; no earlier visual lock is an exemption.

## Current design-system authority

This page is the living Design System & UX Guide. The uploaded Design System Laws and the owner instruction dated 29 November 2026 supersede conflicting prior visual approvals, creative constraints, palette-finalization text and brand-lock clauses. Keep one active specification per subject; preserve source packages and decision history as archive evidence.

A design decision is current only when it is explicitly recorded after the audit, has an owner/status/review date, and is supported by validation appropriate to the claim. A prototype, Figma frame or Notion description is not proof of production implementation.

## Source audit and component-system integration — v8.0 (28 November 2026)

Audited against the 24 Oct team component system, recovery-page package, 25 Nov discussion sources, 26 Nov Approved Prototype Review Build, the complete fifth Component Ecosystem/UI Patterns/Library Registry source, its JSON registry additions and asset/pattern manifests, visual identity packages, SCR-003 starter, 27 Nov current decisions and the previous v7.0 four-file release.

The 26 Nov component source contains 117 headings; every heading was cross-checked against the v7 Design System merged content. The earlier 24 Oct UI Component Design System v1.3 was separately audited; its architecture, component inventory, specification template, states, interaction contracts, product-pattern contracts, accessibility/motion and release acceptance are now explicitly integrated into v8.0. Original sources and registry assets are preserved in the release.

### Active component architecture

Foundation → Primitive → Core component → Product component → Pattern → Screen. Audit the existing app/design library before adding, replacing or installing anything. Shared components remain task-agnostic; product components compose shared components. Mark Approved, Proposed, Experimental, Deprecated, Prototype (PV) and Implemented (verified in actual app) accurately.

### Inventory to reconcile against repository

Foundations: semantic/theme tokens, typography, spacing, radius/elevation, grid/layout, icon/focus, motion/accessibility, icon/text/divider/avatar/spinner/progress/tooltip/surface. Core UI: buttons, fields/search/selects, checkbox/radio/toggle, badges/chips/tags, cards, tabs/navigation, alerts/toasts/dialogs, menus/popovers, tables/pagination/filters, skeleton/loading, empty states and inline validation. Product patterns: profile/skill evidence, assessment/course progress, community Q&A, jobs/candidate review/application timeline, invoice/payment status and admin review. This is an audit inventory, not proof of scope or implementation.

### Required component definition

Document identity/purpose/status; anatomy and token dependencies; meaningful variants/properties/slots/defaults; actions and state transitions; validation/loading/disabled/error/empty/success/recovery; keyboard/focus and accessible name/role/announcements; theme and responsive behavior; long-content/overflow/zoom; reduced motion; reuse/dependencies/limitations; tests and implementation evidence.

### Interaction safeguards

Fields need visible labels and associated helper/errors; placeholder is not a label. Status must not rely on colour alone. Cards preserve nested actions and keyboard use. Tabs expose current location. Critical outcomes cannot rely only on transient toast. Dialogs/drawers manage focus. Tables define responsive/empty/filter states. Progress does not imply success. Timeline events must be recorded. Verification and payment states must reflect actual evidence/service confirmation. Candidate/profile data is permissioned; self-declared skills are not verified. Financial data is masked and success shown only after confirmation.

The v8.0 component catalog, reference compositions, resources/identity/media/nested UX specs, source registry, pattern IDs and acceptance/delivery criteria are a dated baseline package (28 Nov 2026), not proof of current implementation or approval. Its component and workflow material is incorporated here as historical source; audit it against the Laws, current product requirements and actual code before reuse. The 29 Nov Laws-first owner instruction governs all current visual direction and delegated UI/UX work; no Violet-led / Signal Grove foundation or older palette/theme statement is authoritative unless revalidated and recorded in the audit register.

## Design System Laws — operational specification

This section translates the uploaded Laws into the active PacketPulse operating contract. It supersedes inconsistent legacy guidance in this page.

### Token source and naming

- Canonical token data must be stored in DTCG-compatible JSON (*.tokens.json) in the design-system repository; repository is authoritative and generated platform/Figma outputs follow it.
- Enforce three directional tiers: primitive → semantic → component. Component/product code must not consume primitives directly.
- Token names follow a controlled role vocabulary and hierarchy; names describe purpose, not appearance. Semantic tokens carry $description; aliases use DTCG references.
- Use a generated pipeline (e.g. Style Dictionary or verified equivalent) for CSS variables and supported platform outputs. Define one token-to-Figma sync direction.
- Add lint/CI rules to reject raw color, spacing, typography, radius, elevation and motion values in product code except documented exceptions.

### Foundation requirements

- Derive color ramps in OKLCH; define neutral, brand and status ramps. Pair every surface with an accessible “on” role. Brand, action, status and learning-specific meanings remain distinct. Do not communicate meaning by color alone.
- WCAG contrast is the audit standard: 4.5:1 normal text; 3:1 large text and meaningful UI boundaries/focus. APCA may inform internal visual tuning, not replace WCAG conformance evidence.
- Typography roles and values must be tokens. Reading measure is 45–75 characters, capped at 70ch; use rem; verify 200% zoom and 320px reflow. Use fluid typography where useful for marketing/reading and predictable sizing for dense app UI. Test full Latin + Indic and RTL coverage, fallback, font-display, licensing and weights.
- Spacing uses a 4px base and semantic intent tokens; density is a token mode, not duplicate components.
- Breakpoints, responsive grid, gutters, container behavior, elevation/z-index, radii, focus, icon sizes and motion/easing are tokens. Prefer container queries for component adaptation.
- Motion must communicate state or spatial change, respect reduced motion, and be short, skippable and non-blocking. Celebration effects must never gate progress.
- Use one coherent icon set/grid; icons inherit current color; icon-only controls have accessible names and tooltips; decorative icons are hidden from assistive technology.

### Component and pattern acceptance

Before adding a component, inspect current product and library use; extract demonstrated repeated patterns (3+ occurrences is the guide's default signal). Keep components task-agnostic and compose product behavior from them. Use proven headless behavior for complex keyboard/focus widgets; do not hand-roll focus traps, menus, comboboxes, date pickers or dialogs.

Every component specification must contain:

- purpose and summary; when to use / when not to use; alternatives
- anatomy and composition/slots
- variants, sizes and complete relevant states with real content
- responsive, overflow, truncation and interaction behavior
- content rules and examples; Do / Don't
- keyboard and screen-reader behavior, ARIA, consumer obligations and tested-with matrix
- live example/playground, Figma and code links
- typed API/props with JSDoc and defaults
- status (alpha, beta, stable, deprecated), owner, version, last update and changelog
- related patterns/components and the 1–3 UX laws that informed the design

State review includes default, hover, focus-visible, pressed, selected, disabled, read-only, loading, invalid/error, empty, overflow, skeleton, theme, RTL and 200% zoom / 320px width where applicable. Do not imply every component has every state; document applicability and behavior.

### Accessibility release gate

- Native semantics first; keyboard-only operation, logical focus, visible focus and correct focus return for overlays.
- Labels are visible; errors are textual, associated and announced; status changes use appropriate live regions.
- Meet WCAG 2.2 AA, target-size and dragging alternatives; support reduced motion, timer controls, captions/transcripts and accessible media where applicable.
- Automated component/flow checks (axe or equivalent) are complemented by manual keyboard, screen-reader, zoom, forced-colors and disabled-user review. Publish known issues and test environments. No overlay is treated as a compliance fix.

### Design-to-delivery documentation chain

Research findings (immutable) → approved Product Brief (frozen) → PRD (scope/requirements/metrics) → Design Brief (constraints, reuse, questions, risks) → flows/wireframes/prototypes → immutable accepted Design Decision Records → as-built Design Spec/Figma → Engineering Spec/ADR → release note → results review 2–6 weeks after launch.

A ready-for-development spec includes linked brief/PRD/tickets, complete branches and states, responsive layouts, interaction/validation rules, accessibility annotations, final copy/string keys, tokens/components used and justified exceptions, analytics tied to success metrics, and open questions with owners.

### System operations and metrics

Operate the system with an owner, roadmap, backlog, support route, contribution/RFC flow, release notes and a quarterly adoption plan. Use semver: patch fixes, minor compatible additions, major breaking changes. Announce deprecations, support a migration window, publish migration guidance and codemods where feasible.

Measure adoption and outcomes—not component count alone: repo/version adoption, rendered UI coverage, Figma detach/drift, raw token violations, accessibility regressions, time-to-ship/PR size, and designer/engineer satisfaction. Set a baseline before targets; publish metrics and known gaps.

### Required review schedule

- Every ticket/PR: update affected spec and Figma; check links.
- Every release: release notes and shipped/as-built design.
- Monthly: decision log and open-question review.
- Quarterly: stale docs, owners, research tags, personas, journeys, Figma/code parity and adoption audit.
- Yearly: review documentation templates.

Each page has owner, status and last-reviewed date. One source of truth per fact; link rather than duplicate. Freeze approved research/briefs/accepted decisions, supersede with a new record, and archive stale guidance with a replacement link.

## PacketPulse design principles — operational and reviewable

Keep this set to seven. Use these principles to resolve design reviews; each includes both its meaning and its boundary.

1. **Clarity over cleverness**
This means: make the user’s task, next step and system state understandable at a glance.
This does not mean: remove useful depth, technical precision or advanced capability.
2. **Accessible by default**
This means: WCAG 2.2 AA, keyboard, screen-reader, zoom, reflow and reduced-motion needs are designed and tested from the start.
This does not mean: accessibility is a final checklist, an overlay, or a visual-only contrast check.
3. **Consistent, not uniform**
This means: the same problem uses the same tested pattern; justified context differences are documented.
This does not mean: every PacketPulse screen must look identical or every workflow must use one template.
4. **Progressive disclosure with user control**
This means: expose essentials first, reveal advanced detail when useful, and preserve skip/back/edit/cancel/privacy choices.
This does not mean: hide consequential terms, force tours, or make users complete irrelevant setup.
5. **Evidence over opinion**
This means: new patterns and major visual choices are tied to real product use, research, analytics or a testable hypothesis.
This does not mean: treat an untested psychology claim or stakeholder preference as proven user behavior.
6. **Encourage, never punish**
This means: errors, learning feedback and empty states explain the situation and a helpful next action; progress is truthful.
This does not mean: shame, fake urgency, arbitrary rankings, misleading badges or coercive retention.
7. **Performance and resilience are part of UX**
This means: optimize for mobile, low-end devices, low bandwidth, loading, offline and recovery states.
This does not mean: sacrifice accessibility, correctness or maintainability for a superficial speed score.

## Git documentation reference

**Versioned reference:** `PacketPulse_Documentation/docs/design-system.md` plus the binding `PacketPulse_Documentation/governance/Design System Laws.md`

Use this file for the committed, reviewable documentation snapshot and change history. This Notion page is the living working document; the Git file is a consolidated reference, not necessarily a verbatim export. Keep unique current decisions, evidence and traceability intact when reconciling the two. Changes in Notion do not sync to Git, and Git changes do not sync to Notion. For repository-wide authority and migration rules, consult `PacketPulse_Documentation/docs/README.md`.

## Git synchronization record — 30 November 2026

The canonical Git specification was committed and verified after the previous staging note.

- File: [PacketPulse_Documentation/docs/design-system.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md)
- Commit: [230630195ea1d3ab8fb7c6e6c7780b6c9b190844 — docs: consolidate PacketPulse 2.0 documentation](https://github.com/kartik-binzade/packetpulse-community-2.0/commit/230630195ea1d3ab8fb7c6e6c7780b6c9b190844)
- Git blob SHA: `2daf788d9bc182ef5d38c97be859628173254d51`

This Notion page remains the living record for decisions, audit evidence and traceability; Git is the committed specification snapshot. They are maintained manually, not automatically synchronized.