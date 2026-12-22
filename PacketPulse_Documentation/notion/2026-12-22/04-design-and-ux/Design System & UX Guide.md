<!-- Notion snapshot | source_id: 424520a4-e113-81d1-a6ff-d3757d2fb3a2 | source_url: https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2?pvs=204 | last_edited: 2026-12-20T13:13:07.824Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2 as of 2026-12-20T13:13:07.824Z:
<page url="https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2" icon="🎨">
<ancestor-path>
<parent-data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0" name="PacketPulse — Document Hub"/>
<ancestor-2-database url="https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a" title=""/>
</ancestor-path>
<properties>
{"Category":["Strategy doc"],"Created by":"user://2a8d872b-594c-811d-b559-00022e65742c","Created time":"2026-11-26T07:51:11.044Z","Doc name":"PacketPulse 2.0 — Design System & UX Guide","Last edited by":"user://2a8d872b-594c-811d-b559-00022e65742c","Last updated time":"2026-12-20T13:13:07.824Z","Status":"Active","url":"https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"🎨"}</iconMetadata>
<content>
## Owner-confirmed design-system implementation delegation — 13 December 2026

The Product Owner delegates routine design-foundation and design-token decisions and their implementation to Claude after the Phase 3 developer briefing and complete documentation handoff. Claude may complete the remaining routine decisions independently without per-item owner approval, including semantic colour mappings, themes, typography details, layout/spacing, visual foundations, motion, components and token-generation details.

Preserve the confirmed brand-family directions and module boundaries, finalized Poppins + Roboto pairing, English-only current product-language scope, owner-finalized logo/favicon assets, 4px spacing base, mobile-first and WCAG 2.2 AA requirements, code-first/no-Figma workflow, DTCG primitive → semantic → component architecture and confirmed core stack. Recommended starter mappings may be refined through evidence and accessibility validation. Product policy, workflows, privacy, permissions, security, financial/provider choices, material costs and production infrastructure remain owner-reserved.

The Product Owner intends to review the completed experience after deployment, not approve every intermediate routine design decision. Developer review, testing and release gates remain mandatory. See the canonical [Design System Specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md) and [Delivery & Handoff](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/delivery.md). This records decision authority; it is not evidence of application implementation.

## Project tooling decision — code-first, no Figma (5 December 2026)

<b>Owner-confirmed decision:</b> Figma is not part of PacketPulse 2.0's design, specification, handoff, collaboration or validation workflow. Do not require Figma files, libraries, variables, plugins, Code Connect, MCP integrations, links, sync jobs or Figma/code parity checks. The original Design System Laws source is retained unchanged for provenance; its Figma-specific workflow clauses are not adopted for PacketPulse. Apply the underlying design-system intent through this code-first chain: approved decisions in this written specification and linked decision records → DTCG-compatible JSON token source in the repository (to be established; implementation is not yet verified) → generated CSS/platform token outputs → typed application components and APIs → browser-rendered screens and states. Keep the written specification, token definitions, component contracts, application code and rendered product aligned. Validate with repository evidence, browser-rendered results, automated checks and manual accessibility/responsive testing; documentation alone is not proof of implementation.

## Owner palette and semantic foundation update — 5 December 2026

<callout icon="🎨" color="green_bg">
<b>Owner-confirmed direction and authorized recommendation</b>

The owner confirms the Indigo Dusk, Forest Atelier and Studio Black visual families, retains Signal Lime and the module-scoped Payments Indigo palette, and approves a white/near-white Light Canvas direction. The owner has authorized documenting the recommended neutral, Indigo action and semantic starter mappings below. Recommended solid values remain subject to OKLCH derivation, rendered visual review and WCAG 2.2 AA validation; documentation does not prove production token or app implementation.
</callout>

### 1. Owner-confirmed palette families

| Palette role | Selected values | Intended use |
| --- | --- | --- |
| Indigo Dusk — primary brand | #1E1B4B deep; #6366F1 brand | Primary brand identity |
| Indigo Dusk gradient | linear-gradient(200deg, #1E1B4B 0%, #6366F1 100%) | Scoped brand/feature expression |
| Forest Atelier — accent | #0F2F1F deep; #1F5C3A core; #7FB069 light | Community, learning and growth |
| Forest Atelier gradient | linear-gradient(135deg, #0F2F1F 0%, #1F5C3A 55%, #7FB069 100%) | Scoped growth/community treatment |
| Studio Black / Graphite | #000000, #1F1F23, #3F3F46 | Selected dark canvases and analytical/showcase compositions |
| Studio Black gradient | linear-gradient(135deg, #000000 0%, #1F1F23 60%, #3F3F46 100%) | Scoped dark-neutral treatment |
| Signal Lime | #C7FE53 | Retained selective highlight accent |
| Payments Indigo | Existing dedicated module palette | Preserve as Payments-only identity |
| Light Canvas | White / near-white family | Owner-approved direction; recommended initial mapping below |

### 2. Light Canvas and neutral primitive ramp

The Light Canvas direction is confirmed. The following exact shade assignments are the accepted recommendation for design exploration and documentation; they remain validation-pending.

| Primitive token | Recommended value | Intended use |
| --- | --- | --- |
| color.neutral.0 | #FFFFFF | White content surfaces |
| color.neutral.50 | #F8FAFC | Default light application canvas |
| color.neutral.100 | #F1F5F9 | Subtle / recessed surfaces |
| color.neutral.200 | #E2E8F0 | Decorative dividers only |
| color.neutral.300 | #CBD5E1 | Non-critical separation only |
| color.neutral.400 | #94A3B8 | Muted icon / disabled-state candidate |
| color.neutral.500 | #64748B | Muted text and stronger boundaries where validated |
| color.neutral.600 | #475569 | Strong secondary text / icon candidate |
| color.neutral.700 | #334155 | Secondary text |
| color.neutral.800 | #1E293B | High-emphasis secondary candidate |
| color.neutral.900 | #0F172A | Primary text |
| color.neutral.950 | #020617 | Deep neutral treatment |

This is an initial sRGB candidate ramp, not an OKLCH-derived production ramp. Generate/review the final ramp in OKLCH before token-source adoption.

### 3. Indigo primitive ramp — recommended extension

The selected endpoints remain #6366F1 and #1E1B4B. Intermediate shade values are proposed token steps, not additional owner-selected brand decisions.

| Primitive token | Recommended value |
| --- | --- |
| color.indigo.50 | #EEF2FF |
| color.indigo.100 | #E0E7FF |
| color.indigo.200 | #C7D2FE |
| color.indigo.300 | #A5B4FC |
| color.indigo.400 | #818CF8 |
| color.indigo.500 | #6366F1 — selected brand hue |
| color.indigo.600 | #4F46E5 |
| color.indigo.700 | #4338CA |
| color.indigo.800 | #3730A3 |
| color.indigo.900 | #312E81 |
| color.indigo.950 | #1E1B4B — selected deep endpoint |

### 4. Recommended light-theme semantic mapping

| Semantic token | Recommended value | Intended use |
| --- | --- | --- |
| color.surface.canvas | #F8FAFC | Main light page background |
| color.surface.raised | #FFFFFF | Cards, forms, dialogs and content panels |
| color.surface.subtle | #F1F5F9 | Inset, secondary and recessed areas |
| color.surface.inverse | #1F1F23 | Scoped dark surface; validate paired text |
| color.text.primary | #0F172A | Main content |
| color.text.secondary | #334155 | Supporting content |
| color.text.muted | #64748B | Metadata and secondary descriptions |
| color.text.inverse | #F8FAFC | Text on validated dark surfaces |
| color.border.subtle | #E2E8F0 | Decorative separation only |
| color.border.default | #64748B | Candidate for meaningful boundaries after rendered validation |
| color.action.primary.background | #4F46E5 | Primary solid action |
| color.action.primary.foreground | #FFFFFF | Primary action label |
| color.action.primary.hover | #4338CA | Hover / stronger primary action |
| color.focus.ring | #6366F1 | Focus indicator candidate |
| color.selection.background | #EEF2FF | Selected state background |
| color.selection.foreground | #3730A3 | Selected state text/icon candidate |

### 5. Recommended feedback/status mappings

| Role | Foreground | Background | Border |
| --- | --- | --- | --- |
| Success | #166534 | #F0FDF4 | #BBF7D0 |
| Warning | #92400E | #FFFBEB | #FDE68A |
| Danger / Error | #991B1B | #FEF2F2 | #FECACA |
| Information | #1E40AF | #EFF6FF | #BFDBFE |

Status roles remain independent from brand and Forest colors. Always pair them with text and/or an icon.

### 6. Important usage boundaries

- Gradients are scoped expressive treatments, not default component backgrounds or semantic tokens.
- Forest Atelier is not automatically semantic success. Signal Lime is not a status color.
- #E2E8F0 and #CBD5E1 on #F8FAFC are too low-contrast for essential control boundaries; use an independently validated stronger border/focus token.
- #6366F1 against white calculates to 4.47:1, below the 4.5:1 normal-text target. Do not use it for normal-size white text. The proposed #4F46E5 on white calculates to 6.29:1.
- Studio Black is a scoped dark-neutral family, not a complete dark-theme specification. Full dark semantic mappings remain pending.
- Payments Indigo must be sourced from the existing Payments token family; no shade values are invented or changed here.
- Former Violet #615AB9 / #8B7FF7 and Forest #156152 / #8BBBA5 are not current default brand assignments.

### 7. Validation and implementation gate

Preliminary static contrast calculations show: primary text #0F172A on canvas #F8FAFC = 17.06:1; secondary text #334155 = 9.90:1; muted text #64748B = 4.55:1; success, warning, danger and information foreground/background sample pairs each exceed 6:1. These calculations are not rendered application validation.

Before production use:

1. Derive/review ramps in OKLCH.
2. Create the DTCG-compatible primitive → semantic → component token source and generated outputs.
3. Define complete light, dark and high-contrast semantic mappings; reconcile Payments Indigo.
4. Inspect logo/source assets, repository token definitions and application usage, including browser-rendered screens.
5. Test actual foreground/background pairs, focus indicators, boundaries, hover, active, selected, disabled, error and gradient use against WCAG 2.2 AA (4.5:1 normal text; 3:1 large text and meaningful UI boundaries).
6. Validate keyboard/focus, screen-reader and non-colour status cues, responsive reflow at 320 CSS pixels, applicable WCAG text-resizing behavior and reduced motion. No separate full-page 200% browser-zoom checkpoint is required.
7. Record changed paths, screenshots, test results, exceptions and specification/token/code/rendered-UI alignment evidence in the Laws Audit Register.

No palette value is production-ready merely because it is documented.

<b>Document control:</b> Owner: Product Owner / Design System stewardship \| Status: Living canonical; audit in progress \| Last reviewed: 2026-12-05

<callout icon="⚖️" color="purple_bg">
<b>Binding design-system authority — 29 November 2026</b>

The owner has directed full implementation of the uploaded Design System Laws across PacketPulse, including re-opening and changing earlier approved directions where the Laws or evidence require it. The Laws and full-audit record now supersede conflicting legacy guidance in this page. Prior decisions remain historical; they are not exemptions.

Audit and remediation cover palette/color roles, tokens, typography, logo and assets, foundations, components/APIs/states, patterns, accessibility, responsive behavior, workflows/screens, design-specification/token/code/rendered-UI alignment, documentation, governance and metrics. Do not call an item complete without direct evidence and validation.

Current audit record: [PacketPulse — Design System Laws Adoption & Full Audit](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7)
</callout>

> <b>Canonical page status:</b> Living Design System & UX Guide. The audited v8.0 full-length Markdown release and source crosswalk are the companion export; this page carries the current active decisions and core design/component contracts.

# Design System and UX Guide

## Document map: purpose and authority

| Document | Purpose | Authority / how to use it |
| --- | --- | --- |
| [Design System Laws — active Git standard](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/Design%20System%20Laws.md) | PacketPulse-wide binding design/UX standards, accessibility, interactions, component governance and evidence rules. | Governing authority; it takes precedence over conflicting design guidance. |
| [Design System & UX Specification — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md) | Applied PacketPulse visual identity, confirmed palette direction, recommended token mappings, themes, foundations, components and validation requirements. | Canonical applied specification; maintain CONFIRMED and RECOMMENDED as separate statuses. |
| [Creative UX, Visual Identity & Content Direction — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/creative-direction/creative-ux-visual-identity-content-direction.md) | Supporting creative brief for identity expression, visual direction, UX tone and content. | Supporting reference only; it does not override Laws, applied design-system requirements, Product Guide, User Flows or RMPs. |
| [UI/UX Best Practices — Psychology, Behavioral Concepts, Visual Composition & Layout Patterns — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/uiuxbestpractices-psychology-behavior-visual-layout.md) | Supporting study/reference covering psychology, behavioral concepts, visual composition and layout patterns, including 30 Laws of UX and 13 Laws of UI. | Heuristic reference only; not a governing standard and not a substitute for the Laws or product requirements. |
| [Design System Laws (Origin) — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/Design%20System%20Laws-%28Origin%29.md) | Original source preserved for provenance and historical comparison. | Historical backup/reference only; not the active adapted standard. |
| [Notion Documentation Home](https://app.notion.com/p/34f520a4e11383088bfa01aac2ceca12) | Navigation and source-authority map across Git and Notion. | Start here when entering the project in a new chat. |
| [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) | Current audit findings, conflicts, evidence, remediation and status. | Live evidence tracker; it does not replace the governing Laws. |

<b>Role of this Notion page:</b> retain living design decisions, discussion, rationale and exploration. Use the Git files above for their canonical specification purposes. Do not create parallel design rules or duplicate applied token tables here.

<b>Confirmed workflow — code-first, no Figma:</b> approved written decisions/specifications → DTCG-compatible JSON token source (to be established) → generated CSS/platform tokens → typed components/APIs → rendered screens, states and validation. No Figma deliverables, libraries, plugins, synchronization or Figma/code parity checks are part of PacketPulse's workflow.

<b>Palette status:</b> the selected brand families and Light Canvas direction are owner-confirmed. Intermediate colour ramps and semantic mappings remain recommendations until OKLCH derivation, rendered review and WCAG validation are complete. Refer to the applied Git specification for the current documented mapping; do not infer implementation from documentation.

## Design direction

PacketPulse's visual identity and foundations remain under the owner-directed Design System Laws audit. The owner-selected current creative direction is Indigo Dusk as primary, Forest Atelier as the replacement forest accent, and Studio Black / Graphite as the replacement for the former Matte Black treatment. Palette implementation, assets, token mapping and accessibility validation remain pending. Preserve deliberate whitespace, strong hierarchy, emotional comfort and frictionless task completion; avoid generic templates and visual trends without user value.

### Finalized typography selection — owner-confirmed (13 December 2026)

The owner reviewed the side-by-side typography specimen and finalized the default font-family pairing for PacketPulse:

- <b>Poppins — brand/display:</b> brand statements, prominent page titles, section headings and selected community/learning highlights.
- <b>Roboto — product/interface:</b> body text, navigation, controls, forms, buttons, tables, dashboards and operational screens.
- <b>Montserrat — evaluated, not selected:</b> not part of the default typography system.
- <b>JetBrains Mono NL — separate code/CLI candidate:</b> not part of the finalized pairing and not yet selected as the code font.

<b>Language scope:</b> Current user-facing product language is English (Latin script) only. Multilingual, Indic-script and RTL support are not current product requirements. Revisit font and layout coverage if the product-language scope changes.

<b>Decision status: CONFIRMED / FINALIZED.</b> Treat Poppins + Roboto as the permanent default family pairing for the current PacketPulse product-language scope. Reconsider only through a new explicit owner-approved decision.

<b>Still pending:</b> exact weights, role-to-weight mapping, type scale, line heights, fallback/system stack, loading strategy, final licensing evidence, real-content rendering, and accessibility/responsive validation. The family selection is finalized; these remaining specifications and validations are not.

## Workspace families

- <b>Editorial Workspace:</b> community, resources, discussions, learning, profile and reading.
- <b>Analytical Workspace:</b> operations, recruitment, admin, analytics and monitoring.<br />These are complementary patterns, not rigid product silos.

## Visual foundation — audit required

The 29 Nov Laws-first instruction reopened earlier brand/palette approvals. The owner subsequently selected the current creative direction on 1 Dec 2026, recorded in the palette decision above. These selected directions supersede former default brand/accent treatments; production token values, theme mappings and accessibility remain evidence-gated.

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

<b>This is a product-wide design constraint and creative brief.</b> It refines the existing open creative direction; it does not lock PacketPulse into one visual style.

### Design from the user's lived context

Start each design with: who is using it, in what situation, what they are trying to accomplish, what uncertainty or emotional friction they may have, what information/action they need next, and what the interface must not make them feel or disclose.

Consider the distinct contexts of a fresher building confidence, a learner trying to understand progress, a professional exploring opportunities, a recruiter evaluating evidence, and a community member seeking belonging. Do not assume all users need a command centre, dashboard density, gamification or futuristic effects.

### Psychology to apply in observable UX

- <b>Cognitive load:</b> reduce competing visual signals, unnecessary choices, repeated labels and decorative complexity. Group information by the user's task and reveal detail when it becomes relevant.
- <b>Hierarchy and attention:</b> establish one clear primary purpose/action per context. Use contrast, scale, spacing and placement to guide—not hijack—attention.
- <b>Autonomy:</b> support skip, back, edit, explore, dismiss and privacy control where appropriate. Avoid coercive funnels, false urgency, dark patterns or shame-based completion.
- <b>Competence and progress:</b> show meaningful evidence of learning or completion, explain what changed and what the next step means. Do not invent scores, progress percentages, match certainty or achievement states.
- <b>Trust and transparency:</b> make verification, recommendations, recruiter access, payments and system status explainable. Visual polish must never imply a security guarantee, live data, verified status or AI certainty that the product cannot substantiate.
- <b>Belonging and dignity:</b> make first participation approachable; avoid status displays that humiliate newcomers or turn community contribution into a raw activity contest.
- <b>Attention ethics:</b> notifications, badges, motion and highlights must correspond to useful events. Do not use variable reward, endless stimulation or decorative urgency merely to increase retention.

These are design hypotheses and professional principles, not claims that a particular effect works for every person. Validate important decisions with usability evidence.

### Applied web-design psychology and layout patterns — 20 December 2026

The following owner-supplied notes extend the existing psychological-responsibility guidance. They are applied design heuristics; they do not replace the active Laws, product decisions or accessibility requirements.

#### Information, meaning, action and memory

- Reduce avoidable cognitive effort through meaningful grouping, clear labels, familiar patterns and progressive disclosure. Do not hide consequential choices or impose arbitrary item limits based on Miller's Law.
- Shape expectations accurately: headlines, imagery, demonstrations and curiosity-led content must describe the real capability and outcome. Never conceal material terms, eligibility or the next step.
- Use social proof only when genuine, current, permissioned and evidence-backed. Testimonials, partner marks, learner outcomes, certifications and security claims must not imply guarantees or verification that the platform cannot substantiate.
- Present one clear primary action where it matches the user's goal, with honest secondary choices. Keep forms proportionate, labels visible, required and optional fields explicit, and errors recoverable.
- Show persisted progress and completion truthfully. Preserve pause, exit, return and recovery. Optional next-item queues and celebrations may support learning, but must not become forced loops, guilt or pressure.
- Color psychology is contextual, not deterministic. The confirmed PacketPulse brand families and module-color boundaries remain in force; generic warm/cool associations do not approve new module palettes.

#### Layout patterns by content problem

| Pattern | Useful context | Main guardrail |
| --- | --- | --- |
| Cards and grids | Browsing distinct, comparable items. | One clear idea per card; predictable reflow and keyboard behavior. |
| Editorial / magazine | Frequently updated content across categories. | One genuine feature and a clear reading order. |
| Split screen | Two comparable choices or complementary content. | Keep one navigation model; avoid dense or expanding workflows. |
| Container-free | Sparse, low-density content. | Grouping and interactivity must remain obvious. |
| F-pattern | Text-heavy articles, lists and results. | Front-load useful labels; do not force the pattern on every page. |
| Z-pattern | Sparse pages with one main goal. | Not a dashboard or dense-workflow template. |
| Symmetry / asymmetry | Repeated structure or one deliberate focal point. | Maintain balance and avoid competing focal points. |
| Asynchronous single-view | Related tasks within one view. | Preserve URL, browser history, deep links and return context; this is not an architecture mandate. |

#### PacketPulse application constraints

- PacketPulse remains <b>mobile-first</b>. Data-heavy dashboards and operations views may use efficient desktop density, but they must adapt meaningfully to narrow screens; do not simply shrink desktop layouts.
- Use F-pattern or table/list conventions where dense information benefits from scanning, and Z-pattern only where a sparse page genuinely has one primary goal.
- Use layouts that fit each object and permission context. Do not force courses, labs, vacancies, profiles, candidates, resources and operational records into identical card anatomy.
- Keep the confirmed palette and semantic token roles. The supplied notes' alternate sky-blue Learning, emerald Payments and terracotta Recruitment assignments are not adopted.
- Maintain WCAG 2.2 AA, responsive reflow at 320 CSS pixels, visible focus, keyboard operation, applicable text-resizing support and reduced motion. Do not require separate full-page 200% browser-zoom checks or screenshots. Treat high-contrast presentation as work to validate, not as an already-complete theme.
- Treat the five-second check, 60/30/10 color split, F/Z scanning, social proof placement and warm/cool associations as review prompts—not proof of usability or universal behavior.

For the full source synthesis and reference table, see the Git [UI/UX Best Practices reference](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/uiuxbestpractices-psychology-behavior-visual-layout.md) and Design System Specification.

### Visual creativity with purpose

Creative work may explore composition, typography, texture, illustration, colour, pattern, depth, editorial layouts and interaction. The deciding test is not “does it look futuristic?” but “what does this help the user perceive, understand, remember or do?”

The Isometric Network Modules / Network Landscape and any dark glass / organic data-stream references are <b>inspiration, not templates to copy</b>. Avoid generic AI/fintech aesthetics: gratuitous glowing neural spheres, meaningless HUD labels, glass panels without a task, random node networks and constant neon. Use a network metaphor only when it explains a real relationship—people, knowledge, evidence, opportunity, routes or system connectivity.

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
- Respect <code>prefers-reduced-motion</code>; offer stable alternatives and avoid parallax, flashing, large zooms or motion that can cause discomfort.
- Pause nonessential effects off-screen or when the page is inactive; avoid continuous GPU-heavy 3D on ordinary product screens.
- Prefer CSS/SVG for simple effects; use WebGL/3D only when it provides a meaningful, tested user benefit.
- Measure performance on mobile and low-powered devices; keep motion interruptible and never delay a user's action.
- Animation timing/easing should be consistent with the component's purpose and current design tokens, not selected solely for spectacle.

<b>Review rule:</b> If removing a visual or animation makes the task clearer without losing meaningful information, remove it. The user experience—not the portfolio image—is the success criterion.

## Approved identity and design-system direction

The owner-selected palette direction is recorded above. Identity assets, logo treatments, production token mapping, product usage and accessibility validation remain under audit. The selected creative direction is not evidence of implementation or final contrast-safe component tokens.

### Brand idea

<b>Confident, technical, distinctive, human.</b> A connected pulse/network mark can communicate people, learning, evidence and opportunity—but only if its geometry remains recognizable at small sizes and its paths do not become generic decorative circuitry. Keep the wordmark legible and distinctive; evaluate its final color and treatments against the full identity, contrast and small-size audit rather than assuming violet is the required signal. “Connect, Learn & Grow Together.”

### Previous palette baseline — audit reopened

The prior palette values are historical only: Primary Violet <code>#615AB9</code>, Deep <code>#16133E</code>, Secondary Violet <code>#8B7FF7</code>, former Forest <code>#156152</code> and Soft Forest <code>#8BBBA5</code> are not current default brand assignments. The current selected creative direction is documented at the top of this page. Signal Lime <code>#C7FE53</code> remains a selective accent. Light Background <code>#F1F5F9</code> and prior neutral/Payments candidates require token/theme reconciliation. Validate semantic roles, status colors, foreground/background pairs and module boundaries against the Laws and actual product needs; do not infer production token approval from the creative decision.

### Token architecture (Claude-owned refinement)

- Primitive layer: raw brand hues, neutral ramp, semantic ramps; names describe hue/step, not UI use.
- Semantic layer: <code>color.brand.primary</code>, <code>color.brand.secondary</code>, <code>color.text.primary</code>, <code>color.text.muted</code>, <code>color.surface.canvas</code>, <code>color.surface.raised</code>, <code>color.border.default</code>, <code>color.focus.ring</code>, <code>color.action.primary</code>.
- Feedback layer: success, warning, danger, info—each with foreground, background, border, icon; never rely on hue alone.
- Component layer: button, badge, card, input, navigation, chart aliases reference semantic tokens, not raw hex.
- Theme layer: light/dark maps semantic tokens to primitives. Module accents (Community/Learning/Recruitment/Payments) are scoped aliases; do not recolour global surfaces per module.
- Keep source tokens in one canonical file; generate CSS/JSON/platform outputs from it where the app pipeline supports generation. Avoid duplicated hand-maintained hex values.

### Logo and favicon — owner-finalized (13 December 2026)

The owner has designed and finalized the PacketPulse logo and favicon. No further logo or favicon concept exploration is required in this design-system workstream.

The owner retains the final design/source assets. This documentation update does not create, replace, inspect or relocate those asset files. Preserve the owner's originals and version any future owner-approved variants.

<b>Evidence boundary:</b> Asset provenance, file inventory, export formats, production placement and rendered small-size/contrast validation have not been independently inspected here. Owner design finalization is recorded; those asset/implementation checks are not claimed complete.

### Typography and UI-system refinement

The default font-family pairing is finalized: Poppins for brand/display roles and Roboto for product/interface roles. Montserrat was evaluated but not selected. JetBrains Mono NL remains a separate code/CLI candidate. Current user-facing product language is English (Latin script) only; multilingual, Indic-script and RTL support are not current requirements and should be revisited only if product language scope changes. Remaining typography work includes exact weights, role mapping, tokenized UI/content scales, line-height, fluid versus fixed use, rem sizing, fallback, loading, responsive behavior and applicable WCAG text-resizing, 45–75-character reading measure (max-width 70ch), tabular numerals, code typography and real-content validation.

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

A design decision is current only when it is explicitly recorded after the audit, has an owner/status/review date, and is supported by validation appropriate to the claim. A static visual mockup or Notion description is not proof of production implementation.

## Current component inventory triage — product-aligned proposal

The supplied component inventory is a candidate catalogue, not an approved implementation list, library selection or proof of existing components. The canonical applied triage is maintained in [Git — docs/design-system.md, §5](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md#L).

Use four distinct levels: foundations/primitives; shared task-agnostic components; PacketPulse-specific product patterns/components; and complete screen/page compositions. Do not classify a dashboard, Hero, Features or Footer section as an atomic component.

<b>Shared component candidates (RECOMMENDED):</b> Button/Link; Field, Text Input, Textarea and Phone Input; Checkbox, Radio Group, Select and Combobox; Switch; Tags Input; File Upload; Badge/Status, Alert/Banner, Dialog/Drawer, Menu/Popover, Tooltip, Tabs/Segment Group, Table, Filter/Sort/Pagination, Avatar, Linear Progress, Toast, Skeleton/Loading, Empty State, Inline Validation and Retry/Recovery. Standardize only where actual flows use them. Add no library or package solely because it appears in the inventory.

<b>PacketPulse-specific compositions (RECOMMENDED):</b>

- Leaderboard: Member-facing view and separately authorised internal analytics; RMP-11 governs no time cutoff, real-time reflection after persistence, approved weights/views, CA publication and restricted Member display. No Day/Week/21-day selector or Member-facing category breakdown.
- Role/grant matrix: CA-only grant management under RMP-06; max ten active normal Admin appointments, explicit module/action/record scope, sensitive-data/Finance grants, no Admin sub-delegation.
- COC work queue: useful reusable pattern, but RMP-24 remains OPEN and does not finalize routes or navigation.
- Lab topology and simulated CLI: purpose-built composition; shared logical state and truthful simulation labeling; no implication of real device execution or traffic.
- Public JD contact state: explanatory UI only; RMP-13 requires server-side redaction and no private contact values in public responses, metadata or caches.

<b>Defer until owning requirements justify them:</b> circular progress/course trees, assessment timer, QR/certificate patterns, date/time pickers, ratings, chat/messaging, rich-text authoring, video player, tours, carousels, global search, avatar cropping, image cropper and pricing/payment page sections. Charts are limited to authorised analytics contexts.

Use native semantics and widget-specific keyboard behavior; restore focus appropriately; trap focus only in modal dialogs; announce meaningful asynchronous changes; support reduced motion, visible focus, labels and associated errors, keyboard operation and form scrolling with the on-screen keyboard. Treat virtualization and undo as conditional, based on measured need and safe workflow semantics. A 44px touch target is a useful design target, not the universal WCAG minimum.

This proposal does not change product policy or close any RMP. RMP-09, RMP-11, RMP-13, lab/learning/assessment/session requirements, RMP-24, the permission matrix and user flows remain the owning sources for their respective rules. Audit actual application usage before extraction or library selection; documentation is not implementation evidence.

## Historical archive — source audit and component-system integration, v8.0 (28 November 2026)

This imported v8.0 material is retained as historical source evidence. Figma-specific files, libraries, integrations, sync, handoff and parity steps described below are not part of PacketPulse 2.0's current workflow; follow the code-first tooling decision above.

Audited against the 24 Oct team component system, recovery-page package, 25 Nov discussion sources, 26 Nov Approved Prototype Review Build, the complete fifth Component Ecosystem/UI Patterns/Library Registry source, its JSON registry additions and asset/pattern manifests, visual identity packages, SCR-003 starter, 27 Nov current decisions and the previous v7.0 four-file release.

The 26 Nov component source contains 117 headings; every heading was cross-checked against the v7 Design System merged content. The earlier 24 Oct UI Component Design System v1.3 was separately audited; its architecture, component inventory, specification template, states, interaction contracts, product-pattern contracts, accessibility/motion and release acceptance are now explicitly integrated into v8.0. Original sources and registry assets are preserved in the release.

### Active component architecture

Foundation → Primitive → Core component → Product component → Pattern → Screen. Audit the existing app/design library before adding, replacing or installing anything. Shared components remain task-agnostic; product components compose shared components. Mark Approved, Proposed, Experimental, Deprecated, Prototype (PV) and Implemented (verified in actual app) accurately.

### Inventory to reconcile against repository

Foundations: semantic/theme tokens, typography, spacing, radius/elevation, grid/layout, icon/focus, motion/accessibility, icon/text/divider/avatar/spinner/progress/tooltip/surface. Core UI: buttons, fields/search/selects, checkbox/radio/toggle, badges/chips/tags, cards, tabs/navigation, alerts/toasts/dialogs, menus/popovers, tables/pagination/filters, skeleton/loading, empty states and inline validation. Product patterns: profile/skill evidence, assessment/course progress, community Q&A, jobs/candidate review/application timeline, invoice/payment status and admin review. This is an audit inventory, not proof of scope or implementation.

### Required component definition

Document identity/purpose/status; anatomy and token dependencies; meaningful variants/properties/slots/defaults; actions and state transitions; validation/loading/disabled/error/empty/success/recovery; keyboard/focus and accessible name/role/announcements; theme and responsive behavior; long-content/overflow; applicable WCAG text-resizing; reduced motion; reuse/dependencies/limitations; tests and implementation evidence.

### Interaction safeguards

Fields need visible labels and associated helper/errors; placeholder is not a label. Status must not rely on colour alone. Cards preserve nested actions and keyboard use. Tabs expose current location. Critical outcomes cannot rely only on transient toast. Dialogs/drawers manage focus. Tables define responsive/empty/filter states. Progress does not imply success. Timeline events must be recorded. Verification and payment states must reflect actual evidence/service confirmation. Candidate/profile data is permissioned; self-declared skills are not verified. Financial data is masked and success shown only after confirmation.

The v8.0 component catalog, reference compositions, resources/identity/media/nested UX specs, source registry, pattern IDs and acceptance/delivery criteria are a dated baseline package (28 Nov 2026), not proof of current implementation or approval. Its component and workflow material is incorporated here as historical source; audit it against the Laws, current product requirements and actual code before reuse. The 29 Nov Laws-first owner instruction governs all current visual direction and delegated UI/UX work; no Violet-led / Signal Grove foundation or older palette/theme statement is authoritative unless revalidated and recorded in the audit register.

## Design System Laws — operational specification

This section translates the uploaded Laws into the active PacketPulse operating contract. It supersedes inconsistent legacy guidance in this page.

### Token source and naming

- Canonical token data is to be stored in DTCG-compatible JSON (\*.tokens.json) in the designated implementation repository once the token source is established; that source will be authoritative, and generated CSS/platform outputs will follow it. The implementation path is not yet verified.
- Enforce three directional tiers: primitive → semantic → component. Component/product code must not consume primitives directly.
- Token names follow a controlled role vocabulary and hierarchy; names describe purpose, not appearance. Semantic tokens carry \$description; aliases use DTCG references.
- Use a generated pipeline (e.g. Style Dictionary or verified equivalent) for CSS variables and supported platform outputs. There is no Figma synchronization workflow.
- Add lint/CI rules to reject raw color, spacing, typography, radius, elevation and motion values in product code except documented exceptions.

### Foundation requirements

- Derive color ramps in OKLCH; define neutral, brand and status ramps. Pair every surface with an accessible “on” role. Brand, action, status and learning-specific meanings remain distinct. Do not communicate meaning by color alone.
- WCAG contrast is the audit standard: 4.5:1 normal text; 3:1 large text and meaningful UI boundaries/focus. APCA may inform internal visual tuning, not replace WCAG conformance evidence.
- Typography roles and values must be tokens. The finalized family pairing is Poppins for brand/display and Roboto for product/interface roles. Current product language is English (Latin script) only; no multilingual, Indic-script or RTL coverage is required under the current product scope. Define and validate weights, role mapping, scale, reading measure (45–75 characters, capped at 70ch), rem sizing, responsive reflow at 320px, applicable WCAG text-resizing, fallback, font-display, licensing and loading. Do not require a separate full-page 200% browser-zoom checkpoint. Use fluid typography where useful for marketing/reading and predictable sizing for dense app UI.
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
- live example/playground and relevant code/reference links where available
- typed API/props with JSDoc and defaults
- status (alpha, beta, stable, deprecated), owner, version, last update and changelog
- related patterns/components and the 1–3 UX laws that informed the design

State review includes default, hover, focus-visible, pressed, selected, disabled, read-only, loading, invalid/error, empty, overflow, skeleton, theme and responsive behavior at 320px and wider supported screen widths where applicable. Include applicable WCAG text-resizing behavior; a separate full-page browser-zoom checkpoint is not required. RTL-specific states are outside the current English-only product scope and should be added if that scope changes. Do not imply every component has every state; document applicability and behavior.

### Accessibility release gate

- Native semantics first; keyboard-only operation, logical focus, visible focus and correct focus return for overlays.
- Labels are visible; errors are textual, associated and announced; status changes use appropriate live regions.
- Meet WCAG 2.2 AA, target-size and dragging alternatives; support reduced motion, timer controls, captions/transcripts and accessible media where applicable.
- Automated component/flow checks (axe or equivalent) are complemented by manual keyboard, screen-reader, responsive-reflow, applicable text-resizing, forced-colors and disabled-user review. Publish known issues and test environments. No separate full-page browser-zoom checkpoint is required. No overlay is treated as a compliance fix.

### Design-to-delivery documentation chain

Research findings (immutable) → approved Product Brief (frozen) → PRD (scope/requirements/metrics) → Design Brief (constraints, reuse, questions, risks) → flows and reviewed prototypes where useful → immutable accepted Design Decision Records → as-built design specification and token/component contracts → Engineering Spec/ADR → release note → results review 2–6 weeks after launch.

A ready-for-development spec includes linked brief/PRD/tickets, complete branches and states, responsive layouts, interaction/validation rules, accessibility annotations, final copy/string keys, tokens/components used and justified exceptions, analytics tied to success metrics, and open questions with owners.

### System operations and metrics

Operate the system with an owner, roadmap, backlog, support route, contribution/RFC flow, release notes and a quarterly adoption plan. Use semver: patch fixes, minor compatible additions, major breaking changes. Announce deprecations, support a migration window, publish migration guidance and codemods where feasible.

Measure adoption and outcomes—not component count alone: repository/version adoption, rendered-UI coverage, specification-to-token-to-code alignment and drift, raw token violations, accessibility regressions, time-to-ship/PR size, and designer/engineer satisfaction. Set a baseline before targets; publish metrics and known gaps.

### Required review schedule

- Every ticket/PR: update the affected specification and relevant token/component/code evidence; check links.
- Every release: release notes and shipped/as-built design.
- Monthly: decision log and open-question review.
- Quarterly: stale docs, owners, research tags, personas, journeys, specification-to-token-to-code/rendered-UI alignment and adoption audit.
- Yearly: review documentation templates.

Each page has owner, status and last-reviewed date. One source of truth per fact; link rather than duplicate. Freeze approved research/briefs/accepted decisions, supersede with a new record, and archive stale guidance with a replacement link.

### Behavioral psychology, layout and ethical influence requirements

- Reduce unnecessary decision effort through clear hierarchy, meaningful grouping, familiar mental models and progressive disclosure. Keep material choices, requirements and consequences visible; do not use Miller's Law as a fixed item-count limit.
- Use priming, curiosity, defaults and calls to action to clarify a real user benefit. Use testimonials, reviews, partner marks, certifications, learner outcomes and security statements only when genuine, permissioned and supported by evidence.
- Do not use false scarcity, fake countdowns, manufactured urgency, hidden fees, preselected consent, obstructive exits, guilt-based prompts or misleading interaction cues.
- Show persisted progress and completion honestly. Preserve pause, exit, cancel, return and recoverability. Next-item queues, celebrations and gamification must remain meaningful, proportionate and consistent with approved product and analytics rules.
- Select cards, grids, editorial, split-screen, container-free, F-pattern, Z-pattern, symmetry or asymmetry according to task, content and audience. F/Z scanning, symmetry and color psychology are heuristics—not universal laws or fixed templates.
- Make grouping and interaction affordances unmistakable. Do not make arbitrary elements clickable or use minimalism to remove useful structure.
- Mobile-first remains the platform baseline. Data-dense desktop compositions are allowed when they serve the task, but they must adapt to narrow screens, responsive reflow at 320 CSS pixels, keyboard use and WCAG 2.2 AA, including applicable text-resizing support. A separate full-page 200% browser-zoom checkpoint is not required.
- Generic warm/cool associations and 60/30/10 color proportions do not override the confirmed PacketPulse palette, semantic color roles or module boundaries. High-contrast theme work remains validation-pending until implemented and tested.

## PacketPulse design principles — operational and reviewable

Keep this set to seven. Use these principles to resolve design reviews; each includes both its meaning and its boundary.

1. <b>Clarity over cleverness</b><br />This means: make the user’s task, next step and system state understandable at a glance.<br />This does not mean: remove useful depth, technical precision or advanced capability.
2. <b>Accessible by default</b><br />This means: WCAG 2.2 AA, keyboard, screen-reader, responsive reflow, applicable text-resizing and reduced-motion needs are designed and tested from the start.<br />This does not mean: accessibility is a final checklist, an overlay, or a visual-only contrast check. A separate full-page 200% browser-zoom checkpoint is not required.
3. <b>Consistent, not uniform</b><br />This means: the same problem uses the same tested pattern; justified context differences are documented.<br />This does not mean: every PacketPulse screen must look identical or every workflow must use one template.
4. <b>Progressive disclosure with user control</b><br />This means: expose essentials first, reveal advanced detail when useful, and preserve skip/back/edit/cancel/privacy choices.<br />This does not mean: hide consequential terms, force tours, or make users complete irrelevant setup.
5. <b>Evidence over opinion</b><br />This means: new patterns and major visual choices are tied to real product use, research, analytics or a testable hypothesis.<br />This does not mean: treat an untested psychology claim or stakeholder preference as proven user behavior.
6. <b>Encourage, never punish</b><br />This means: errors, learning feedback and empty states explain the situation and a helpful next action; progress is truthful.<br />This does not mean: shame, fake urgency, arbitrary rankings, misleading badges or coercive retention.
7. <b>Performance and resilience are part of UX</b><br />This means: optimize for mobile, low-end devices, low bandwidth, loading, offline and recovery states.<br />This does not mean: sacrifice accessibility, correctness or maintainability for a superficial speed score.

## Git documentation reference

<b>Versioned reference:</b> <code>PacketPulse_Documentation/docs/design-system.md</code> plus the binding <code>PacketPulse_Documentation/governance/Design System Laws.md</code>

Use this file for the committed, reviewable documentation snapshot and change history. This Notion page is the living working document; the Git file is a consolidated reference, not necessarily a verbatim export. Keep unique current decisions, evidence and traceability intact when reconciling the two. Changes in Notion do not sync to Git, and Git changes do not sync to Notion. For repository-wide authority and migration rules, consult <code>PacketPulse_Documentation/docs/README.md</code>.

Supporting UI/UX Best Practices reference: [governance/uiuxbestpractices-psychology-behavior-visual-layout.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/uiuxbestpractices-psychology-behavior-visual-layout.md).

Supporting creative brief: [Creative UX, Visual Identity & Content Direction — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/creative-direction/creative-ux-visual-identity-content-direction.md) (<code>PacketPulse_Documentation/docs/creative-direction/creative-ux-visual-identity-content-direction.md</code>). Use it for creative intent and content direction only; it remains subordinate to the active Laws and canonical product, user-flow and RMP requirements.

## Git synchronization record — 30 November 2026

The canonical Git specification was committed and verified after the previous staging note.

- File: [PacketPulse\_Documentation/docs/design-system.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md)
- Commit: [230630195ea1d3ab8fb7c6e6c7780b6c9b190844 — docs: consolidate PacketPulse 2.0 documentation](https://github.com/kartik-binzade/packetpulse-community-2.0/commit/230630195ea1d3ab8fb7c6e6c7780b6c9b190844)
- Git blob SHA: <code>2daf788d9bc182ef5d38c97be859628173254d51</code>

This Notion page remains the living record for decisions, audit evidence and traceability; Git is the committed specification snapshot. They are maintained manually, not automatically synchronized.
</content>
</page>

<parent-data-source-schema url="collection://2a8520a4-e113-804a-81a5-000b62b417c0">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
These columns are read-only, so don't set them: "Created by", "Last edited by", "Created time", "Last updated time".
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://2a8520a4-e113-804a-81a5-000b62b417c0" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Created by" TEXT,
	"Last edited by" TEXT,
	"Status" TEXT, -- one of ["Active", "Historical", "Superseded", "Archived"]
	"Created time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Last updated time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was last edited.
	"Category" TEXT, -- JSON array with zero or more of ["Proposal", "Notes", "Strategy doc", "Planning"]
	"Doc name" TEXT
)
</sqlite-table>
</parent-data-source-schema>