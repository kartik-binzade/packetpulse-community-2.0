# PacketPulse 2.0 — Design System & UX Specification

**Owner:** Product Owner / Design System stewardship  
**Status:** Canonical specification; implementation and visual audit pending  
> **Status:** Canonical documentation
> **Last reviewed:** 2026-12-13
> **Source:** Reconciled from Notion documentation and project decisions
> **Authority:** Design System Laws are binding where applicable


## Authority and scope
The active PacketPulse-adapted [Design System Laws](../governance/Design%20System%20Laws.md) are binding. The unchanged [Design System Laws Origin](../governance/Design%20System%20Laws-%28Origin%29.md) is retained for provenance and historical comparison only; it is not the active PacketPulse standard. The [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) owns live findings, evidence and dispositions. This file owns design-system and UX standards—not product policy, screen-specific workflows or engineering governance. Audit repository token definitions, application code and browser-rendered UI before declaring anything implemented or approved.

## Project tooling decision — code-first, no Figma
Figma is not part of PacketPulse 2.0's design, specification, handoff, collaboration or validation workflow. Do not require Figma files, libraries, variables, plugins, Code Connect, MCP integrations, links, sync or Figma/code parity checks. The original Design System Laws source is retained for provenance; its Figma-specific workflow clauses are not adopted for PacketPulse. Apply the underlying design-system intent through this code-first chain: approved decisions in this specification and linked decision records → DTCG-compatible JSON token source in the repository (to be established; implementation not yet verified) → generated CSS/platform token outputs → typed application components/APIs → browser-rendered screens and states. Keep the written specification, token definitions, component contracts, application code and rendered product aligned. Validate with repository evidence, browser-rendered results, automated checks and manual accessibility/responsive testing; documentation alone is not proof of implementation.

## 1. Experience philosophy and UX
PacketPulse helps people **Connect, Learn & Grow Together** through clarity, trust, dignity, belonging, evidence and useful progress. Design from user context, task, uncertainty, accessibility, device and network—not to impress an observer.
- Clarity over cleverness; one obvious primary purpose/action per context.
- Accessible by default; WCAG 2.2 AA is a release gate.
- Consistent, not uniform; justify contextual exceptions.
- Progressive disclosure without hiding essential information.
- Autonomy and dignity: allow skip/back/edit/cancel/dismiss and privacy control; no coercion, shame, false urgency or dark patterns.
- Evidence over opinion; UX laws and psychology are lenses, not universal guarantees.
- Performance is UX; test mobile, low-powered devices and constrained networks.
Design-to-development: the approved specification, token definitions, application code and rendered UI align in component names, props, variants, states and token meanings. Audit real usage before extraction; repeated patterns (3+ occurrences) are a signal, not automatic abstraction. Prefer composition to prop-heavy universal components.

### Attention, mental models and responsible influence

Reduce avoidable cognitive load with meaningful grouping, clear labels, familiar interaction patterns, visible context and progressive disclosure. Hick's Law and Miller's Law are heuristics, not permission to hide essential options or impose fixed item counts. Use visual hierarchy to direct attention without concealing secondary choices, requirements or consequences.

Use priming, curiosity, social proof, defaults and progress only to clarify a real user benefit. Testimonials, partner marks, learner outcomes, certifications and security claims must be genuine, approved, permissioned and evidence-backed. Keep calls to action plain and verb-led. Do not use false scarcity, countdown pressure, manufactured urgency, fake proof, guilt, hidden exits or misleading confirmation. Progress, rewards and completion must reflect actual records and preserve user autonomy.

## 2. Brand and visual identity
Brand character: confident, technical, distinctive and human. The connected network metaphor should represent real relationships—people, knowledge, evidence and opportunity—not generic circuitry.

### Owner-confirmed brand direction and palette extension

The owner-selected brand direction (1 December 2026) and the Light Canvas approval (5 December 2026) form the current palette direction. The user has authorized documenting the recommended starter mappings below. Selected brand-family values and palette directions are confirmed; additional ramp and semantic values are recommendations pending visual, OKLCH, token and accessibility validation.

| Palette role | Value | Decision / intended use |
|---|---|---|
| Indigo Dusk — primary brand | Deep #1E1B4B; brand #6366F1 | Owner-confirmed primary identity |
| Indigo Dusk gradient | linear-gradient(200deg, #1E1B4B 0%, #6366F1 100%) | Scoped brand/feature expression; not a default component or text background |
| Forest Atelier — accent | Deep #0F2F1F; core #1F5C3A; light #7FB069 | Owner-confirmed community, learning and growth accent |
| Forest Atelier gradient | linear-gradient(135deg, #0F2F1F 0%, #1F5C3A 55%, #7FB069 100%) | Scoped community/growth visual treatment |
| Studio Black / Graphite | #000000, #1F1F23, #3F3F46 | Owner-confirmed dark-neutral family for selected dark canvases and analytical/showcase compositions |
| Studio Black gradient | linear-gradient(135deg, #000000 0%, #1F1F23 60%, #3F3F46 100%) | Scoped dark-neutral treatment; not a global pure-black theme mandate |
| Signal Lime | #C7FE53 | Retained selective high-attention accent; use sparingly |
| Payments Indigo | Existing dedicated Payments palette | Preserve as a module-scoped identity; do not promote to global brand or semantic status |
| Light Canvas | White / near-white family | Owner-approved direction (5 December); recommended initial mapping below |

### Light Canvas and neutral primitive ramp — recommended starter mapping

The owner approved the Light Canvas direction. The following shade assignments are the accepted recommendation for documentation and design exploration, not yet production-validated tokens.

| Primitive token | Recommended value | Intended use |
|---|---|---|
| color.neutral.0 | #FFFFFF | White content surfaces |
| color.neutral.50 | #F8FAFC | Default light application canvas |
| color.neutral.100 | #F1F5F9 | Subtle / recessed surfaces |
| color.neutral.200 | #E2E8F0 | Decorative dividers and subtle separation only |
| color.neutral.300 | #CBD5E1 | Non-critical separation; not a compliant essential boundary on pale canvas |
| color.neutral.400 | #94A3B8 | Muted icons / disabled-state candidate; validate each use |
| color.neutral.500 | #64748B | Muted text and stronger boundaries where contrast is verified |
| color.neutral.600 | #475569 | Strong secondary text / icon candidate |
| color.neutral.700 | #334155 | Secondary text |
| color.neutral.800 | #1E293B | High-emphasis secondary / inverse-surface text candidate |
| color.neutral.900 | #0F172A | Primary text |
| color.neutral.950 | #020617 | Deep neutral / high-emphasis dark treatment |

The neutral values are an initial sRGB candidate ramp. They must be reviewed and, where required, re-derived as an OKLCH ramp before becoming the canonical production primitive set.

### Indigo primitive ramp — recommended starter extension

The selected endpoints remain #6366F1 and #1E1B4B. Intermediate values below are proposed shade steps for semantic mapping, not additional owner-selected brand decisions.

| Primitive token | Recommended value |
|---|---|
| color.indigo.50 | #EEF2FF |
| color.indigo.100 | #E0E7FF |
| color.indigo.200 | #C7D2FE |
| color.indigo.300 | #A5B4FC |
| color.indigo.400 | #818CF8 |
| color.indigo.500 | #6366F1 — owner-selected brand hue |
| color.indigo.600 | #4F46E5 |
| color.indigo.700 | #4338CA |
| color.indigo.800 | #3730A3 |
| color.indigo.900 | #312E81 |
| color.indigo.950 | #1E1B4B — owner-selected deep endpoint |

### Recommended light-theme semantic mapping

Components should consume semantic tokens rather than raw primitive values. These are starter assignments for review and validation.

| Semantic token | Recommended value | Intended use / constraint |
|---|---|---|
| color.surface.canvas | #F8FAFC | Main light page background |
| color.surface.raised | #FFFFFF | Cards, dialogs, forms and content panels |
| color.surface.subtle | #F1F5F9 | Inset, secondary and recessed regions |
| color.surface.inverse | #1F1F23 | Scoped inverse/dark surface; validate paired text |
| color.text.primary | #0F172A | Main content |
| color.text.secondary | #334155 | Supporting content |
| color.text.muted | #64748B | Metadata and secondary descriptions |
| color.text.inverse | #F8FAFC | Text on validated dark surfaces |
| color.border.subtle | #E2E8F0 | Decorative separators only; not essential control boundaries |
| color.border.default | #64748B | Candidate for meaningful boundaries after rendered validation |
| color.action.primary.background | #4F46E5 | Primary solid action |
| color.action.primary.foreground | #FFFFFF | Primary action label |
| color.action.primary.hover | #4338CA | Hover / stronger primary action |
| color.focus.ring | #6366F1 | Focus indicator candidate; test on every adjacent surface |
| color.selection.background | #EEF2FF | Selected/active background |
| color.selection.foreground | #3730A3 | Selected/active text and icon candidate |

### Feedback / status semantic colors — recommended starter mapping

Status roles remain independent from the brand and Forest families. Pair each color with explicit text and/or an icon; never communicate status through hue alone.

| Semantic role | Foreground | Background | Border |
|---|---|---|---|
| Success | #166534 | #F0FDF4 | #BBF7D0 |
| Warning | #92400E | #FFFBEB | #FDE68A |
| Danger / error | #991B1B | #FEF2F2 | #FECACA |
| Information | #1E40AF | #EFF6FF | #BFDBFE |

These are recommended light-theme semantic candidates. Dark-theme status mappings and data-visualization palettes still require explicit derivation and validation.

### Theme, module and application boundaries

- Warm/cool color associations and the 60/30/10 split are optional composition heuristics, not universal psychological rules or token requirements. Do not use them to change the owner-confirmed brand families or module-color boundaries. The alternate Learning, Payments and Recruitment colors proposed in the supplied notes are not adopted.
- Explore high-contrast presentation as part of the delegated theme work, but do not claim that a high-contrast theme exists or is validated until implementation and rendered testing prove it.

- Light Canvas is the approved direction. The recommended initial composition is canvas #F8FAFC, raised surface #FFFFFF, subtle/recessed surface #F1F5F9, and decorative border #E2E8F0.
- Studio Black is a scoped dark-neutral family. Its three selected values do not, by themselves, define a complete dark theme. Dark semantic mappings must be separately tested.
- Payments Indigo remains scoped to Payments. Community, Learning/Assessments and Recruitment/HRMS may use scoped module aliases only where justified; module identity must not recolour global surfaces or change semantic status.
- Forest Atelier is not automatically semantic success. Signal Lime is not a status color.
- Gradients are expressive treatments for brand moments, hero/marketing surfaces or approved compositions—not default component backgrounds, body text, borders or every page surface.
- Former Violet #615AB9 and #8B7FF7 are no longer default brand assignments. Former Forest #156152 and #8BBBA5 are superseded as default Forest assignments.
- Payments palette values must be read from the existing Payments source/token family; do not invent or replace its hex values during this palette update.

### Preliminary static contrast observations

The following are calculations for the exact listed hex pairs, not a rendered application audit:

| Foreground / background | Preliminary contrast | Interpretation |
|---|---:|---|
| #0F172A / #F8FAFC | 17.06:1 | Exceeds normal-text 4.5:1 target |
| #334155 / #F8FAFC | 9.90:1 | Exceeds normal-text target |
| #64748B / #F8FAFC | 4.55:1 | Meets normal-text target narrowly; avoid opacity changes |
| #4F46E5 / #FFFFFF | 6.29:1 | Suitable candidate for white primary-action text |
| #4338CA / #FFFFFF | 7.90:1 | Suitable candidate for white text on hover/strong action |
| #6366F1 / #FFFFFF | 4.47:1 | Below 4.5:1; do not use for normal-size white text |
| #E2E8F0 / #F8FAFC | 1.18:1 | Decorative separation only; not an essential UI boundary |
| #CBD5E1 / #F8FAFC | 1.42:1 | Not an essential UI boundary |

The recommended status foreground/background pairs calculate above 6:1 in the initial light-theme combinations. Recalculate all values from the final token source and test actual text sizes, weights, borders, focus rings, disabled states, gradients, component states and dark-theme surfaces. WCAG 2.2 AA targets remain 4.5:1 for normal text and 3:1 for large text and meaningful UI component boundaries/graphical indicators.

### Application and supersession rules

- Ordinary UI components, text, controls and states use accessible solid semantic tokens. A gradient is not a semantic token.
- Do not use bright Indigo, Forest Atelier light stops, Signal Lime or gradient overlays as small-text foregrounds without measured contrast.
- Use the darker Indigo action candidates where white labels are required; the selected brand hue #6366F1 is not automatically a compliant white-text button fill.
- Historical palette references must be clearly labelled history, never current defaults.

**Logo and favicon status — OWNER-FINALIZED (13 December 2026):** The owner has completed and finalized the PacketPulse logo and favicon designs. No further logo or favicon concept exploration is required in this design-system workstream. The owner retains the final design/source assets; this documentation update does not create, replace, inspect or relocate those asset files. Preserve the owner's originals and version any future owner-approved variants. Asset provenance, file inventory, export formats, production placement and rendered small-size/contrast validation have not been independently inspected here and must not be assumed complete. Creative exploration of other brand assets may continue only where it serves a documented user need.

## 3. Themes, semantic colour and module identity
Use one DTCG-compatible token source and architecture **primitive → semantic → component**. Components consume semantic tokens, never raw primitives.

### Token architecture
- **Primitive tokens:** raw brand hues, neutral/Indigo shade ramps and gradient stops; values only, with no UI meaning.
- **Semantic tokens:** brand/action, text, surface, border, focus, selected/disabled and feedback (success, warning, danger, info), with foreground/background/border/icon pairings. The candidate light mappings are documented in Section 2 and remain validation-pending.
- **Component tokens:** component-specific aliases mapped from semantic roles, only when a documented local contract is needed.
- Themes map semantic roles to primitives. Audit light/dark parity, contrast and interactive states. The approved Light Canvas direction uses the recommended near-white mapping in Section 2; the complete dark theme is not yet defined.
- Community, Learning/Assessments, Recruitment/HRMS, Payments and system alerts/badges may use scoped module aliases. Module identity must not recolour global surfaces or change semantic meaning.
- Status must never rely on colour alone; pair colour with text, icon, shape or another perceivable cue.

### Contrast and approval requirements
Validate final foreground/background combinations, gradient overlays and component states against WCAG 2.2 AA before production:
- Normal text: **4.5:1** minimum.
- Large text: **3:1** minimum.
- Meaningful UI component boundaries and graphical indicators: **3:1** where WCAG applies.
- Check hover, focus-visible, active, selected, disabled, error and other relevant states in light and dark themes.
- Do not presume bright Indigo, Forest Atelier light stops, Signal Lime or gradient overlays are safe for small text. Use validated semantic foreground/surface pairings.
- Record tested combinations, results, evidence, owner and exceptions in the live audit register.

The palette direction and recommended starter mappings are documented; the DTCG JSON source, OKLCH derivation, production token names/outputs, full dark/high-contrast mappings, Payments token reconciliation, application assets and browser-rendered WCAG validation remain pending. No value is production-ready merely because it appears here.

## 4. Foundations
Tokenize and document English/Latin-script typography (family, roles, weights, scale, line-height and measure), spacing and layout rhythm, shape/radius, elevation, iconography, states, breakpoints and motion. Define default, hover, focus-visible, active, selected, disabled, loading, invalid and success states as applicable. No uncontrolled hard-coded production values.

### Owner-delegated design-system implementation — 13 December 2026

The Product Owner has delegated routine design-system and UI-foundation decisions and implementation to Claude. This delegation becomes actionable only after the Phase 3 developer briefing and complete documentation handoff gate in [delivery.md](delivery.md). Claude should make the remaining routine design and engineering choices independently; the Product Owner does not need to approve each token, style, component or visual detail.

**Delegated implementation scope:** Claude may derive/refine primitive ramps and semantic colour mappings within the owner-confirmed palette directions; complete light, dark and high-contrast themes; choose exact Poppins/Roboto weights, role mapping, type scale, line heights and loading/fallback behavior; define spacing/layout/grid/breakpoints/density, radius, borders, elevation/shadows, focus, motion/easing, icons and reusable component contracts; choose appropriate component libraries or tailored components; and establish the DTCG-compatible token source, generation and enforcement approach.

**Fixed constraints to preserve:**
- Indigo Dusk remains the primary brand direction; Forest Atelier remains the community/learning/growth accent; Studio Black / Graphite remains a scoped dark-neutral family; Signal Lime remains selective; Payments Indigo remains module-scoped.
- Poppins is the finalized brand/display family and Roboto the finalized product/interface family. Current user-facing product language is English (Latin script) only.
- The owner has finalized the logo and favicon. Use the owner's supplied assets; do not redesign, replace or generate alternatives.
- Retain the confirmed 4px spacing base, mobile-first design, responsive reflow at 320 CSS pixels, WCAG 2.2 AA and the code-first/no-Figma workflow. Do not require a separate full-page 200% browser-zoom checkpoint; retain text-resizing support required by WCAG 2.2 AA.
- Preserve the confirmed core technology stack and the primitive → semantic → component token architecture. Components consume semantic tokens rather than raw primitive values.
- Existing starter shade/semantic mappings are recommendations, not immutable values. Claude may refine them where justified by OKLCH consistency, real UI usage, contrast and accessibility validation, while preserving the confirmed brand-family directions and selected endpoints.

**Escalation boundary:** This delegation does not authorize changes to product scope, user journeys/business rules, authentication, authorization/permissions, privacy/consent, retention, security policy, core technology choices, financial/payment/provider decisions, material cost or external commitments, or production infrastructure/domain configuration. Escalate these owner-reserved matters instead of deciding them.

**Review and evidence:** Claude documents material design/technical decisions and validates the actual browser-rendered product. The developer's code/architecture review, required automated and manual testing, WCAG 2.2 AA checks, security/privacy review and release gates remain mandatory. The Product Owner intends to review the deployed experience after deployment; routine intermediate design approvals are not required. Post-deployment review does not replace the technical release gates.

### Finalized typography selection — owner-confirmed (13 December 2026)

The owner reviewed the side-by-side typography specimen and finalized the following default font-family pairing for PacketPulse:

- **Poppins — brand/display:** brand statements, prominent page titles, section headings and selected community/learning highlights.
- **Roboto — product/interface:** body text, navigation, controls, forms, buttons, tables, dashboards and operational screens.
- **Montserrat — evaluated, not selected:** it is not part of the default typography system.
- **JetBrains Mono NL — separate code/CLI candidate:** not part of the finalized Poppins/Roboto pairing and not yet selected as the code font.

**Language scope:** Current user-facing product language is English (Latin script) only. Multilingual, Indic-script and RTL support are not current product requirements. Revisit font and layout coverage if the product-language scope changes.

**Decision status: CONFIRMED / FINALIZED.** Treat Poppins + Roboto as the permanent default family pairing for the current PacketPulse product-language scope. Reconsider only through a new explicit owner-approved decision.

**Still pending:** exact weights, role-to-weight mapping, type scale, line heights, fallback/system stack, loading strategy, final licensing evidence, real-content rendering, and accessibility/responsive validation. The family selection is finalized; these remaining specifications and validations are not.

## 5. Components, patterns and templates
For each component document purpose/anatomy, use/avoid, composition/slots, API/variants, interaction, responsive behavior, states, accessibility, token dependencies, examples, owner/status/version and migration. Build from audited repeated needs; avoid both one-off duplication and forced abstraction. Design-specification, token, application-code and rendered-UI alignment is required.

Patterns are reusable task solutions (forms, search/filter, navigation, reading, onboarding, assessment, tables, empty/error recovery); templates compose patterns for page families without forcing every screen into one layout. Screen behavior belongs in [user-flows.md](user-flows.md).
Definition of done: semantic token use, complete states, WCAG validation, tests, usage docs, API parity, release/version notes and migration path.

### Component inventory triage — product-aligned proposal

The supplied component inventory is a **candidate catalogue**, not an approved implementation list, library selection or proof of existing components. Classify design work at four distinct levels:

1. **Foundations and primitives:** tokens, typography, spacing, layout, iconography, focus and motion.
2. **Shared components:** task-agnostic controls and feedback elements.
3. **Product patterns/components:** compositions that implement a PacketPulse workflow or policy.
4. **Screen/page compositions:** complete route layouts and content sections; these are not atomic components.

Apply the existing acceptance rule: inspect actual product/library usage first; repeated use (three or more occurrences) is a signal to evaluate extraction, not an automatic abstraction requirement. Prefer composition over universal components with many unrelated props. Do not select or install a component library from the inventory alone. Library or custom-build decisions require compatibility, accessibility, licensing, maintenance, performance and developer assessment.

**Shared component candidates — RECOMMENDED, subject to screen-flow and implementation audit:** Button and Link; Field, Text Input and Textarea; Phone Input; Checkbox, Radio Group, Select and Combobox; Switch; Tags Input; File Upload; Badge/Status; Alert/Banner; Dialog and Drawer; Menu and Popover; Tooltip; Tabs/Segment Group; Table, Filter Bar, Sort and Pagination; Avatar; Linear Progress; Toast; Skeleton/Loading; Empty State; Inline Validation and Retry/Recovery. These are candidates to standardize where real flows use them, not a requirement to build every item independently. Avoid duplicate controls with overlapping semantics (for example, multiple toggle or disclosure primitives).

**PacketPulse-specific compositions — RECOMMENDED, with owning requirements remaining authoritative:**

- **Leaderboard:** a restricted Member-facing table and a separate authorised internal analytics view. RMP-11 governs all data and display behavior: no activity time cutoff; qualifying persisted activity is reflected in real time; Overall, Fresher and Experienced views use the approved weights; CA controls publication; only signed-in Members see the published view. Member display is limited to rank, display name, weighted score and last-refreshed time. Do not add Day/Week/21-day selectors, category score breakdowns or activity evidence to the Member view.
- **Role/grant scope matrix:** a CA-only grant-management composition reflecting RMP-06 and the permission matrix. Only CA creates, scopes, changes or revokes normal Admin grants; maximum ten active normal Admin appointments. Each grant states module, actions and record scope; sensitive data and Finance require explicit grants. Admins cannot sub-delegate.
- **Operational work queue:** a reusable COC pattern may compose filters, status, owner, priority, dates, permitted actions and record context. RMP-24 remains OPEN; its recommended workflow areas and states are not a finalized route/navigation design. Enforce every action and record scope server-side.
- **Topology and simulated CLI:** a purpose-built lab composition under the lab requirements. Topology and CLI must share a consistent logical state; label simulation honestly and do not imply real device/OS execution or network traffic. Split/resizable desktop layout is a responsive option, not a fixed requirement.
- **Public-safe JD contact state:** show a clear access explanation where useful, but RMP-13 requires private HR contacts to be redacted server-side and absent from public APIs, metadata and caches. Never send private values to the browser and merely mask them visually.

**Defer until the owning requirements justify them:** circular completion meters and course trees (learning/path rules); assessment timer and QR/certificate patterns (assessment/verification rules); date/time pickers (session/event workflows); ratings, chat/messaging, rich-text authoring, video player, tour, carousel, global search, avatar cropping, image cropper and pricing/payment page sections. Charts belong only in authorised analytics contexts and must not expose restricted Member metrics. Do not treat complete page sections such as Hero, Features, Footer or Dashboard as atomic components.

**Interaction behavior:** use native semantics and the keyboard model appropriate to each widget; do not impose one arrow-key model on all grouped controls. Restore focus sensibly after dismissal/removal. Trap focus only in true modal dialogs; non-modal popovers/menus must remain non-modal. Announce meaningful asynchronous state changes without making transient toasts the sole record of critical outcomes. Support reduced motion, visible focus, labels and associated errors, keyboard operation, and usable form scrolling with the on-screen keyboard. Virtualization, undo and high-density variants are conditional on measured need and safe workflow semantics. Use 44px as a touch-friendly design target where practical, not as a claim that WCAG's universal minimum is 44px; validate applicable WCAG 2.2 AA target-size requirements and exceptions.

This triage does not amend product policy or close any RMP. RMP-09 owns registration, contact verification and resume behavior; RMP-11 owns leaderboard analytics and publication; RMP-13 owns public JD privacy; lab, learning, assessment and session requirements own their respective experiences; RMP-24 owns COC workflow detail. Put route and screen behavior in [user-flows.md](user-flows.md), permission behavior in the [role/module/permission matrix](../governance/role-module-permission-matrix.md), and detailed product rules in their owning RMPs. The component catalogue itself remains a design-system proposal until reconciled with actual implementation and validated.

## 6. Motion
Motion communicates cause/effect, feedback or orientation—not decoration. Prefer short, purposeful, interruptible, non-looping transitions. Respect `prefers-reduced-motion`, provide stable alternatives, avoid flashing/parallax/heavy 3D without benefit, never delay actions or imply false real-time data. Pause nonessential offscreen effects; use CSS/SVG for simple motion and measure mobile performance. Timing/easing use tokens.

## 7. Layout and responsiveness
**Mobile-first throughout.** Begin at narrow widths, then enhance. Use content-driven breakpoints/container behavior where practical; support touch, long content, low bandwidth and orientation. Validate responsive reflow at 320 CSS pixels and across supported screen widths, no unintended horizontal scrolling, readable text and usable controls. Meet applicable WCAG 2.2 AA text-resizing criteria; do not add a separate full-page browser-zoom checkpoint. Desktop density is task-led. Breakpoints and responsive values are tokens.

### Pattern selection by task and content

Select a pattern because it solves the content or navigation problem—not because it is a trend. No pattern is universal.

| Pattern | Appropriate use | PacketPulse guardrail |
| --- | --- | --- |
| Cards and grids | Browsing distinct items or comparing items of similar importance. | Keep one main idea per card, clear interaction affordances and predictable responsive reflow. Avoid forcing one card anatomy onto unrelated entity types. |
| Editorial / magazine | Public knowledge, learning stories or frequently updated content across categories. | Establish one genuine feature and a predictable reading order; avoid image-led clutter. |
| Split screen | Two similarly important choices or a text-and-visual pairing. | Keep navigation unified; avoid it for long or dense workflows. |
| Container-free | Sparse presentations where typography and whitespace clearly express grouping. | Use only when hierarchy and interactive affordances remain obvious; avoid weakly structured operational data. |
| F-pattern | Text-heavy resources, lists, results and comparison content. | Front-load useful headings, labels and summaries; treat scanning patterns as heuristics, not rules. |
| Z-pattern | Sparse public pages with one primary action. | Use only when the page has a single clear goal; not as a dashboard template. |
| Symmetry / asymmetry | Repeated content may benefit from order; a feature may need restrained emphasis. | Preserve visual balance and reading order; avoid competing focal points. |
| Asynchronous views | Related in-app tasks may update within one view. | Preserve route/URL, browser history, deep links and return context where applicable; this does not prescribe a single-page-app architecture. |

### Applied composition guidance

- Public/marketing pages should state the real value clearly, use credible product imagery and present a clear primary action. Social proof is allowed only where authentic, approved and supported.
- Learning, lab, resource, recruitment and operations surfaces should use layouts that fit each data type and access context. Keep dense analytical information scannable without confusing internal evidence with Member-facing content.
- Use visible labels, distinct required/optional states, meaningful progress and specific recoverable errors in forms. A progress indicator must reflect persisted workflow state.
- Prefer clear navigation groups, an active-location state, breadcrumbs for deep structures and useful search over novelty navigation that needs extensive tooltips.
- F-pattern and Z-pattern are useful review prompts, not fixed placement instructions. A five-second comprehension check can be used as a qualitative test, not a substitute for task testing.
- The PacketPulse baseline remains mobile-first. Data-heavy screens may optimize information density on wide displays, but must adapt to narrow layouts; do not simply shrink the desktop composition.


## 8. Content and vocabulary
Use plain, respectful, action-oriented English and a consistent product glossary. Microcopy explains what happened and the next action; errors are specific, non-blaming and recoverable. Avoid hype, shame and unsupported certainty. Keep layouts resilient to long English labels. Localisation, Indic-script and RTL behavior are not current product requirements; revisit them if the product-language scope changes. Product terminology/policy belongs in [product.md](product.md); flow-specific copy is documented in [user-flows.md](user-flows.md).

## 9. Resources and media
Resource experiences support discovery, trustworthy details, reading/viewing, access, save/share/collections, feedback, moderation and maintenance as applicable. Include source/attribution, level, prerequisites, outcome and access/environment needs where relevant. Embeds/media must be responsive, accessible (captions/transcripts, keyboard), privacy-aware, not autoplay sound, and provide loading/error/unsupported fallbacks. Workflow is in [user-flows.md](user-flows.md).

## 10. Accessibility and validation
WCAG 2.2 AA is a minimum release gate. Check contrast, keyboard/focus, names/roles/states, target size, announcements, reduced motion, responsive reflow at 320 CSS pixels and applicable text-resizing behavior. Automated checks plus manual keyboard/assistive-technology review are required. Record evidence, exceptions, owner and remediation; do not claim conformance without tests. A separate full-page 200% browser-zoom checkpoint is not a PacketPulse deliverable.

## 11. Design-system governance
Treat the system as a product: owner, roadmap, backlog, support/contribution, releases and adoption/outcome metrics. DTCG tokens are machine-readable with descriptions; typed/documented application APIs align with the approved specification and token meanings; lint/tests enforce token use. Use semver, deprecation/migration guidance and decision provenance. Measure token/component coverage, rendered-UI coverage, raw-value violations, accessibility defects, adoption and time-to-ship—not component count alone. Engineering controls live in [engineering-quality.md](engineering-quality.md); current audit evidence lives in Notion.

## 12. Implementation boundary
This is a target standard and record of selected palette direction, not evidence that tokens, themes, generated outputs, components, tests or production alignment exist. Verify against actual repositories and browser-rendered application screens; report observed facts separately. Palette direction is selected; token implementation and visual/accessibility audit are outstanding.

## Related documents

- [Product Guide](product.md)
- [Users, Screens & Page Flows](user-flows.md)
- [Engineering Quality Guide](engineering-quality.md)
