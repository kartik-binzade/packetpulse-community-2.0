# PacketPulse 2.0 — Design System Laws

**Owner:** Product Owner / Design System stewardship  
**Status:** Active, project-adapted governing standard  
**Edition:** Initial PacketPulse 2.0 adaptation  
**Reviewed:** 20 December 2026  
**Scope:** Product-wide design foundations, visual identity, user experience, marketing surfaces, interactions, components, accessibility, documentation, implementation quality and design-system governance.

> These Laws adapt the original SaaS / EdTech Design System Playbook to PacketPulse 2.0. The original is preserved unchanged as a backup and source reference. This file is the active PacketPulse governing version.

## 0. Authority, source references and interpretation

### 0.1 Active authority

This file is the active, project-adapted Design System Laws document for PacketPulse 2.0. It governs design-system and UX practices across public marketing surfaces, product experiences, operational workspaces, documentation, implementation, testing and maintenance.

Read it with the following current sources:

- **Living design direction and working specification:** [PacketPulse 2.0 — Design System & UX Guide (Notion)](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2).
- **Living audit findings and evidence:** [PacketPulse — Design System Laws Adoption & Full Audit (Notion)](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7).
- **Canonical applied design specification in Git:** [docs/design-system.md](../docs/design-system.md). This file owns the detailed PacketPulse design-system application and current documented direction. It is intentionally maintained separately from these governing Laws.
- **Product policy and decisions:** [docs/product.md](../docs/product.md).
- **Journeys, screens, behavior and acceptance:** [docs/user-flows.md](../docs/user-flows.md).
- **Engineering constraints and quality review:** [docs/engineering-quality.md](../docs/engineering-quality.md).
- **Delivery and handoff gates:** [docs/delivery.md](../docs/delivery.md).

The original [Design System Laws-(Origin).md](Design%20System%20Laws-%28Origin%29.md) remains unchanged as a backup and source reference. It is not the active PacketPulse law set where it conflicts with this adapted document or later owner-approved decisions.

- **Supporting UI/UX best-practices reference:** [UI/UX Best Practices — Psychology, Behavioral Concepts, Visual Composition & Layout Patterns](uiuxbestpractices-psychology-behavior-visual-layout.md). It organizes supporting material on psychology, behavioral concepts, visual composition and layout patterns, including the Laws of UX/UI. Treat its principles as contextual heuristics, not additional governing requirements; it does not replace or override these Laws or the canonical applied design specification.

### 0.2 Source hierarchy and change interpretation

1. These project-adapted Laws govern design-system standards and design/UX quality.
2. The live Notion Laws Audit Register records findings, conflicts, evidence, remediation and current audit status. It does not replace the Laws.
3. The live Notion Design System & UX Guide records living design direction and working decisions; decisions must be reconciled into the appropriate Git specification.
4. Canonical Git product, user-flow, governance and engineering documents own their respective requirements.
5. The implementation repository is the source of truth for what is actually built after implementation begins.
6. The Origin file, dated exports, prototypes and older releases are provenance and reference material only unless a specific item is explicitly re-adopted.

A design-system rule cannot silently override product policy, access permissions, privacy, security, legal obligations, role governance or an owner-reserved decision. Where these concerns intersect, record the conflict and use the correct product/governance source. Do not invent a decision to make a design appear complete.

### 0.3 Status language

Use the project's established distinctions accurately:

- **CONFIRMED:** explicitly approved by the Product Owner.
- **RECOMMENDED:** proposed approach or default; not an approval.
- **OPEN:** decision or evidence item remains unresolved.
- **PENDING DEVELOPER REVIEW:** technical feasibility or implementation design needs developer assessment.
- **RESOLVED:** the relevant decision is complete; implementation may still require verification.

A recommendation, mockup, prototype, document or generated code is not proof of implementation, accessibility conformance or production readiness.

---

## 1. PacketPulse design principles

These seven principles are the product-specific design review lens. They should make decisions, not merely decorate a document.

### 1.1 Clarity over cleverness

Make the user's task, next step, choices and system state understandable. Use technical depth where it helps; do not hide useful detail behind clever metaphors or decorative complexity.

### 1.2 Accessible by default

Design for keyboard, assistive technology, low vision, limited movement, cognitive differences, older devices, different scripts and constrained networks from the beginning. Accessibility is a release gate, not a final visual check.

### 1.3 Consistent, not uniform

Use the same tested pattern for the same user problem. Different contexts may justify different layouts or component treatments, but explain the reason and preserve shared semantics, tokens and behavior.

### 1.4 Progressive disclosure with user control

Show the information needed for the current task and reveal advanced detail when useful. Preserve skip, back, edit, dismiss, cancel, undo and privacy choices where appropriate. Do not conceal material information or force irrelevant setup.

### 1.5 Evidence over opinion

Tie major visual choices and new patterns to product needs, research, observed usage, accessibility, technical constraints or a testable hypothesis. A trend report, stakeholder preference or psychological law is not proof that a pattern will work for PacketPulse users.

### 1.6 Encourage, never punish

Errors, learning feedback and empty states should explain what happened and offer a useful next action. Progress must be truthful. Never shame users, manufacture urgency or make ordinary absence of activity feel like failure.

### 1.7 Performance and resilience are part of UX

Design for mobile-first use, lower-powered devices, variable connectivity, interrupted sessions, slow requests and recovery. A visually impressive interface that delays or blocks a user's task is not a good experience.

### 1.8 Design for human attention and mental models

Reduce avoidable cognitive effort without removing information or choices that users genuinely need. Group related information, use clear labels and familiar patterns, sequence complex tasks, and reveal advanced detail when it becomes relevant. Keep the user's location, progress and next useful action understandable.

Hick's Law, choice overload, chunking, working-memory limits and mental-model theory are design lenses—not permission to impose arbitrary menu limits, hide consequential choices or assume that every user thinks alike. Do not treat Miller's “7 ± 2” as a fixed maximum for navigation, cards or form fields. Test comprehension and task completion with both less-experienced and experienced users.

### 1.9 Use behavioral influence ethically

Priming, curiosity, defaults, social proof, commitment, rewards and scarcity can influence perception and action. Use them only to make useful information easier to understand or a user-chosen task easier to complete—not to pressure, confuse or exploit people.

Testimonials, ratings, partner logos, certifications, outcome claims and security signals must be genuine, current, attributable where appropriate, permissioned and supported by evidence. Never manufacture proof, imply unearned verification, disguise advertising, use false scarcity or countdowns, hide material terms, preselect consent, or obstruct a user's ability to decline, cancel or leave. Follow the existing privacy, product and permission rules.

### 1.10 Make progress and endings meaningful

Show real progress, saved work, pending states and completion only when supported by the underlying system state. Preserve a useful way to pause, exit, resume or continue. Acknowledge successful completion and provide a relevant next step without forcing it.

The Zeigarnik Effect and Peak-End Rule may inform progress and completion design, but they must not be used to create anxiety, guilt or compulsive return behavior. Do not invent unfinished tasks, completion percentages, streaks or rewards.

### 1.11 Choose layout by task, content and context

Choose cards, grids, lists, tables, split layouts, editorial compositions, symmetry or asymmetry according to the content relationship and task—not because a pattern is fashionable. Give each view a clear reading order, primary purpose and perceivable interactive affordances. F-pattern and Z-pattern descriptions are scanning heuristics, not universal eye-tracking rules or rigid placement templates.

A minimalist or container-free layout still needs unmistakable grouping, hierarchy and interaction cues. Do not make elements clickable merely to invite exploratory clicking. Validate the chosen pattern at narrow and wide screen widths, keyboard use and with representative users.

---

---

## 2. The 12 adapted core Laws

### Law 1 — Operate the design system as a maintained product

Give the system clear ownership, a maintained specification, a contribution/review route, version history, known gaps and outcome-based improvement. Keep the operating model proportionate to PacketPulse rather than assuming a large multi-product design-system department.

### Law 2 — Start from real PacketPulse user needs

Inspect relevant product flows and existing component usage before creating or replacing patterns. A repeated pattern (three or more demonstrated uses is a useful signal) may justify extraction, but repetition alone does not prove that a shared component is appropriate.

### Law 3 — Design tokens are the production value source

Production color, spacing, typography, radius, elevation, layout, focus and motion values must come from the approved token system. Avoid scattered hard-coded values and duplicated hand-maintained definitions. Document justified exceptions.

### Law 4 — Enforce the three token tiers

Use one directional model:

**Primitive → Semantic → Component**

- Primitive tokens hold raw source values, such as a color ramp or base spacing unit.
- Semantic tokens express user-facing purpose, such as text, surface, action, border, focus or status.
- Component tokens are created only for a demonstrated component-specific need.

Components and product code consume semantic tokens, not raw primitive values. Component aliases reference semantic roles. Do not create hundreds of component tokens that merely duplicate semantic values.

### Law 5 — Accessibility is a release gate

Apply WCAG 2.2 AA as the minimum standard for every relevant component, pattern and user journey. Test real rendered combinations and states. Automated checks support, but do not replace, manual keyboard and assistive-technology review.

### Law 6 — Keep specification, tokens, code and rendered UI aligned

PacketPulse uses a **code-first, no-Figma workflow**. Do not make Figma files, libraries, variables, plugins, Code Connect, Figma MCP, sync or parity checks mandatory.

Use this delivery chain:

**Approved decisions and written specification → DTCG-compatible JSON token source → generated token outputs → typed application components and APIs → browser-rendered screens, states and validation evidence.**

Keep component names, prop meanings, variants, state behavior, accessibility semantics and token roles aligned across the specification and implementation. Figma-specific clauses in the Origin remain source provenance only and are not adopted.

### Law 7 — Prefer composition over configuration

Create small, understandable building blocks that combine into useful product patterns. Avoid universal components with excessive boolean props, duplicate components that solve the same problem, and abstractions built before their use case is understood.

### Law 8 — Documentation is part of completion

A component or pattern is not complete merely because it renders. Record purpose, anatomy, use/avoid guidance, API, token dependencies, relevant states, responsive behavior, accessibility obligations, examples, ownership, status, version and change history.

### Law 9 — Version and deprecate deliberately

Where a token or component package is separately versioned, use semantic versioning and publish clear migration guidance. Announce breaking changes, support a reasonable transition where feasible, and provide automated migrations for mechanical changes where practical. Do not impose a package-release structure that the implementation has not adopted.

### Law 10 — Make governance and contribution explicit

Document who proposes, reviews, approves and maintains a system change. Apply PacketPulse owner authority and role/delegation rules. A component-library maintainer or developer review does not acquire Product Owner authority over product policy, permissions, privacy, security or consequential user-facing behavior.

### Law 11 — Measure quality and useful outcomes

Measure system health and user outcomes, not component count or raw activity alone. Candidate measures include task success, usability defects, token violations, accessibility regressions, rendered UI coverage, responsiveness, performance, user-reported usefulness and maintainability. Use only privacy-reviewed, owner-approved analytics. Do not create a new activity score or redefine RMP-11 through the design system.

### Law 12 — Make the system understandable to humans and machines

Use structured tokens, clear Markdown, searchable documents, typed APIs, explicit prop descriptions and testable rules. AI-generated changes must use the same standards, tests, review and approval boundaries as human-authored work. No AI tool, generated file or agent output is automatically trusted or approved.

---

## 3. Project brand and visual identity Laws

### 3.1 Current owner-confirmed direction

The following direction is recorded in the living Design System & UX Guide and the Laws Audit Register:

| Palette family | PacketPulse role | Current disposition |
|---|---|---|
| Indigo Dusk | Primary brand identity | Owner-confirmed |
| Forest Atelier | Community, learning and growth accent | Owner-confirmed |
| Studio Black / Graphite | Scoped dark-neutral family | Owner-confirmed |
| Signal Lime | Selective highlight accent | Retained; use sparingly |
| Payments Indigo | Payments module identity | Preserve as module-scoped |
| Light Canvas | White / near-white application direction | Owner-confirmed direction |

The selected family endpoints and direction are not a complete production token system. Recommended intermediate shade ramps and semantic mappings remain subject to OKLCH derivation, rendered contrast validation and actual component use.

### 3.2 Usage boundaries

- Forest Atelier is not automatically the semantic success color.
- Signal Lime is not a status color.
- Success, warning, danger and information remain distinct semantic roles, separate from brand identity.
- Payments Indigo remains scoped to Payments. Do not promote it to the global brand or replace its values without the relevant decision.
- Studio Black is a dark-neutral family, not a complete dark-theme specification.
- Gradients are scoped expressive treatments for brand moments or suitable compositions. They are not default component backgrounds, semantic states or a substitute for accessible solid surfaces.
- Former Violet-led and former Forest assignments are historical references, not current default brand assignments.
- Never use a brand color as a text or control color without checking the actual foreground/background contrast.
- Do not use color alone to communicate status, success, danger, selection, correctness or progress.

### 3.3 Brand assets and visual expression

Maintain provenance and versioning for logo, wordmark, favicon, icons, illustrations, photography, diagrams and reusable brand patterns. Preserve original files when creating revised assets; do not overwrite the only source.

Evaluate assets for:
- Recognition at small sizes and in monochrome.
- Contrast on actual light, dark and image-backed surfaces.
- Meaning, relevance and consistency with PacketPulse's technical-community identity.
- Licensing, attribution, source and permitted use.
- Responsive cropping, accessible text alternatives and file-size/performance impact.

The connected network metaphor should represent meaningful relationships—people, knowledge, practice, evidence and opportunity. Avoid generic circuitry, meaningless nodes or decorative technical labels without a clear user purpose.

---

## 4. Design tokens and foundations

### 4.1 Token source and naming

- Establish a canonical DTCG-compatible JSON token source (<code>*.tokens.json</code>) in the designated repository when implementation planning authorizes it.
- The repository token source is authoritative; generated CSS or other outputs follow it.
- Use primitive → semantic → component tiers and one controlled role vocabulary.
- Names describe purpose, not visual appearance or current brand hue.
- Provide descriptions for semantic tokens so developers and AI tools can choose the correct role.
- Use an appropriate validated generation pipeline. Style Dictionary or an equivalent may be evaluated; no tool is mandated by these Laws.
- Introduce lint/CI guardrails against raw color, spacing, typography, radius, elevation and motion values once the token pipeline exists.
- The token source and build pipeline are not verified merely because this requirement is documented.

### 4.2 Color

- Derive and review perceptual color ramps using OKLCH or another justified method that preserves perceptual consistency.
- Define neutral, brand and semantic status ramps and separate their roles.
- Pair each surface with appropriate foreground/on-surface roles.
- Meet WCAG contrast requirements for actual text, icons, controls, focus indicators and meaningful graphical boundaries.
- Normal text requires at least 4.5:1; large text and meaningful non-text UI boundaries/indicators require at least 3:1 where WCAG applies.
- Test every relevant theme and state: default, hover, focus-visible, pressed, selected, disabled, validation and error.
- APCA may inform visual tuning but does not replace WCAG conformance evidence.
- Build separate, validated data-visualization palettes. Do not reuse status colors arbitrarily for chart series.
- Never make status or meaning depend on color alone.

### 4.3 Typography

- Use a tokenized type scale with clear roles for display, headings, body, labels, captions and code.
- Use readable line-height and measure. Long-form reading should generally remain within 45–75 characters per line and be capped around 70ch.
- Prefer <code>rem</code> for text sizing so user-controlled text-resizing settings can be respected.
- Choose fonts based on legibility and the documented product-language/script scope, licensing, loading performance and available weights.
- **Owner-confirmed default family pairing:** Poppins for brand/display typography and Roboto for product/interface typography. This pairing is finalized for the current PacketPulse product-language scope. Montserrat was evaluated but was not selected for the default system.
- **Current language scope:** user-facing product language is English (Latin script) only. Additional Indic, RTL and multilingual coverage are not current requirements; revisit font and layout support if the product-language scope changes.
- JetBrains Mono NL remains a separate code/CLI font candidate; it is not part of the finalized Poppins/Roboto pairing.
- Use tabular numerals where aligned numbers aid comparison, such as data tables, timers and scores.
- Verify real content, long labels, fallback, loading behavior and applicable WCAG text-resizing behavior. Do not add a separate full-page 200% browser-zoom checkpoint. Validate additional scripts and RTL only if the product-language scope expands. Do not lock a font family solely because it appears in an inspiration board.

### 4.4 Spacing, layout, shape and elevation

- Use the approved 4px spacing base and semantic spacing tokens.
- Distinguish spacing inside a component, between related elements and between page sections.
- Tokenize breakpoints, container widths, grid behavior, gutters, radius, elevation, borders and z-index.
- Prefer layout decisions based on content and available space rather than device-brand breakpoints.
- Maintain readable maximum content widths. Do not stretch forms, reading text or controls simply because a large screen has unused space.
- Use elevation and borders to clarify hierarchy, not to decorate every container.
- Avoid unnecessary cards, borders, shadows and nested surfaces that compete with the content.

### 4.5 Iconography and illustration

- Use a coherent icon family, grid, sizing and stroke/fill approach.
- Icons inherit appropriate semantic color. Icon-only controls require accessible names and suitable touch targets.
- Decorative icons should not create redundant screen-reader announcements.
- Illustrations should be inclusive, consistent and tied to the product's actual meaning.
- Do not replace clear text labels with ambiguous icons.

---

## 5. Modern visual design and marketing experience

This section adds contemporary design and marketing patterns as **evidence-informed recommendations**, not mandatory trends. A fashionable visual treatment is useful only when it supports the task, brand, trust, accessibility and performance.

### 5.1 Modern visual expression

Designers may explore the following where the context supports them:

- Editorial hierarchy: expressive but readable typography, deliberate whitespace, strong section rhythm and clear content grouping.
- Distinctive composition: asymmetric grids, layered sections, modular content blocks and varied image/text relationships, without sacrificing predictable reading order.
- Purposeful depth: subtle tonal surfaces, borders, restrained shadows and carefully scoped gradients.
- Strong product storytelling: real product screenshots, workflows, diagrams and demonstrations rather than generic decorative stock imagery.
- Data-rich presentation: legible charts, visual explanations, comparison layouts and technical diagrams with accessible text alternatives.
- Controlled visual contrast: use the confirmed PacketPulse brand palette and semantic token roles; do not introduce a new color system for a campaign or feature without review.
- Motion-led storytelling: subtle reveal or transition effects may clarify a sequence, but essential information must remain available without animation.
- Immersive or 3D content may be considered only when it communicates something a static diagram or lighter interaction cannot. It must not become a performance, accessibility or mobile usability burden.

Glass effects, maximalism, bento layouts, oversized typography, 3D, parallax, experimental navigation, gradients and other trend-led techniques are optional approaches—not a checklist. Avoid applying several competing styles to one interface. Do not imitate competitor aesthetics or design galleries without checking PacketPulse's task and brand needs.

### 5.2 Marketing and public-facing pages

Marketing design must help visitors understand PacketPulse, assess trust and find a relevant next step.

A clear marketing experience should usually include, as appropriate:

1. **A precise value proposition:** identify the audience, the problem PacketPulse addresses and the useful outcome. Avoid generic claims such as “revolutionary” or “best platform” without evidence.
2. **A credible first visual:** show a real, approved product screen, workflow, learning experience or meaningful illustration. Do not imply a feature exists when it is only planned.
3. **A clear action hierarchy:** one visually dominant primary action for the page's main intent and a suitable secondary action where useful.
4. **A coherent product narrative:** explain how learning, practice, skill evidence, professional identity, community knowledge and opportunity connect. Keep the sequence truthful to product capability and approved user flows.
5. **Evidence and trust:** use attributable testimonials, case studies, verified partner logos, product examples, policy explanations and measured results only where permission and evidence exist.
6. **Scannable content sections:** use clear headings, short explanations, visual examples, feature detail, FAQs and relevant next steps. Do not force a long scroll if the content does not justify it.
7. **A clear close:** repeat the primary next step and explain what happens after the user takes it.

Use message-match between an advertisement or campaign and its destination page. The page headline, offer, audience and action must reflect the source message accurately.

### 5.3 Product demonstration and interactive marketing

Interactive product previews, guided tours, short demonstrations, scenario walkthroughs, calculators or technical explainers may help visitors understand a complex platform.

Rules:
- Show genuine product capability and use realistic or clearly labelled sample data.
- Make the demo user-controlled, keyboard-accessible and usable on mobile.
- Provide a static or text alternative when the interaction is not available.
- Keep the first step short and explain what the visitor will see.
- Do not require personal details merely to view information that could be public.
- If a form or account gate is genuinely required, explain why, request only necessary data and state what happens next.
- Never represent a demo, prototype, seeded example or generated data as live member information or verified results.
- Do not autoplay sound or force a guided tour before a visitor can inspect the page.

A vendor's demo-conversion benchmark or a design-trend report may suggest a pattern to test, but it is not a conversion guarantee for PacketPulse.

### 5.4 Marketing trust, claims and conversion

- Make product capabilities, prerequisites, eligibility, limitations and next steps clear.
- Do not invent user counts, hiring outcomes, partner relationships, testimonials, certifications, ratings or performance statistics.
- Obtain permission before publishing a member quote, name, photograph, employer, project, certificate or story.
- Distinguish self-declared skills from assessed or independently verified evidence.
- Keep pricing, fees, renewal, payment, eligibility and material conditions visible before a consequential decision.
- Explain why personal information is requested and how it will be used, consistent with approved privacy policy.
- Use visible labels, accessible forms, helpful validation and recoverable errors.
- Keep forms proportionate. Progressive disclosure may reduce complexity, but must not hide material requirements or create unnecessary collection.
- Do not disguise advertising as independent editorial content.
- Do not use fake countdown timers, false scarcity, preselected consent, hidden fees, misleading button hierarchy or obstructive cancellation/decline paths.
- The public site must use only public-safe content. Apply RMP-13 server-side redaction and audience controls. Do not leak HR contacts, private member details, candidate data or restricted resources through page source, APIs, metadata or caches.

### 5.5 Marketing visual systems and content

Use campaign and landing-page patterns that fit the audience and objective:
- Editorial feature pages for learning resources, technical insights and community stories.
- Product capability pages for learning, labs, assessments, resources, community and recruitment.
- Role- or intent-based entry paths, with clear explanation of eligibility and access.
- Case-study and evidence layouts that distinguish verified outcomes from illustrative examples.
- Event, session and program pages with date, time zone, eligibility, host, capacity and next step clearly stated when relevant.
- Search- and share-friendly page titles, descriptions, headings, URLs and content structure.

A marketing page is not a reason to create a second visual system. Reuse the same tokens, typography, spacing, accessible components and brand rules as the product, while allowing a more expressive composition where it serves the communication goal.

---

## 6. Mobile-first, responsive and adaptive design

### 6.1 Mobile-first requirement

Start with the narrow-screen experience, then progressively expand. Treat 320 CSS pixels as a required layout validation width for the project. Do not design desktop first and merely shrink it.

- Build flexible layouts that reflow with content and available width.
- Use content-driven breakpoints and container behavior where appropriate.
- Avoid fixed-width layouts that create unintended horizontal scrolling.
- Reposition, reveal, collapse or change component presentation when the available space changes.
- Use one-pane layouts for compact screens and introduce supporting panes or columns only when they remain useful.
- Keep reading widths constrained on wide screens.
- Test portrait, landscape, resizing, split-screen and intermediate widths.
- Use responsive images, explicit media dimensions and appropriate formats.
- Do not rely on hover to reveal essential actions. Provide equivalent touch and keyboard access.
- Do not force a touchscreen user to use a mouse or a mouse user to use a touch-only gesture.

### 6.2 Touch and mobile ergonomics

- Meet WCAG 2.2 AA target-size minimums: 24 × 24 CSS pixels or an applicable spacing exception.
- Aim for approximately 44 × 44 CSS pixels for primary touch controls where the layout permits. This is a usability target, not a replacement for the WCAG criterion.
- Give nearby actions enough separation to reduce accidental activation.
- Keep primary actions near the task and within comfortable reach where the interaction requires repeated use.
- Respect device safe areas and avoid placing controls underneath system UI.
- Do not use tiny text, dense multi-column forms or horizontally scrolling data tables as the default mobile presentation.
- Make keyboard alternatives available for drag, swipe, reorder and other gestures.

### 6.3 Responsive reflow and content integrity

Validate responsive reflow at 320 CSS pixels and across supported screen widths. Verify that content remains readable, actions remain available, focus is visible, and information is not hidden or clipped. Test long names, text-resizing behavior required by WCAG 2.2 AA, validation messages, tables, code samples and media controls. PacketPulse does not require a separate full-page 200% browser-zoom checkpoint or zoom-specific screenshots. This does not waive WCAG 2.2 AA text-resizing criteria; support a suitable user-agent text-resizing mechanism without loss of content or functionality.

---

## 7. Interaction design and component behavior

### 7.1 Immediate and truthful feedback

Every meaningful user action must produce understandable feedback:
- Show that a tap, click or key action was received.
- Show loading or processing for work that is not immediate.
- Confirm success only after the relevant system action succeeds.
- Preserve form data after recoverable errors.
- Explain validation errors in text and associate them with the correct field.
- Distinguish pending, processing, successful, failed, cancelled and unavailable states.
- Use undo when it is safe and meaningful; use a clear confirmation step for destructive or irreversible actions.
- Never use animation or a toast to imply that a server action succeeded when it has not.

For longer work, render an immediate acknowledgement and then update the state when the result is available. Do not block all feedback until a network operation finishes.

### 7.2 Micro-interactions

Micro-interactions may be used for:
- Button press and selected state.
- Focus visibility and keyboard navigation.
- Expand/collapse, tabs, menus and disclosure.
- Save, autosave and upload progress.
- Form validation and correction.
- Assessment feedback and learning milestones.
- Resource save/share and collection actions.
- Navigation and context change.
- Empty-state guidance and successful recovery.

They must communicate cause and effect, state, hierarchy or progress. They must not be decorative noise, a distraction from reading, or a substitute for accessible labels and status text.

### 7.3 Motion and transition system

Use a consistent motion vocabulary and centrally controlled duration/easing tokens. The ranges below are **recommended starting points for design exploration**, informed by interaction guidance; they are not owner-approved final token values:

| Motion use | Recommended starting range | Typical role |
|---|---:|---|
| Micro feedback | 100–150 ms | Press, toggle, subtle color/opacity response |
| Local state transition | 150–250 ms | Tabs, disclosure, selection, small panels |
| Surface entry/exit | 180–300 ms | Drawer, menu, dialog, bottom sheet |
| Large spatial transition | 250–400 ms | Meaningful page or layout transition only |

Use motion that is:
- Quick enough not to delay the task.
- Clear, consistent and spatially coherent.
- Shorter for small changes and no longer than necessary for large changes.
- Interruptible where an animation would otherwise block user action.
- Consistent in easing, direction and hierarchy across related components.

Implementation guidance:
- Prefer <code>transform</code> and <code>opacity</code> for most animation because they can avoid repeated layout work.
- Avoid animating layout properties such as width, height, margin and positional offsets when a transform or other efficient method can achieve the same visual result.
- Use CSS transitions and modern browser capabilities such as View Transitions or scroll-driven animation only as progressive enhancements with a usable non-animated fallback.
- Do not make essential content appear only after a scroll animation.
- Avoid scroll-jacking, forced horizontal scroll, parallax that interferes with reading, looping decorative movement, flashing and high-frequency particle effects.
- Avoid clipping focus outlines with masks, overflow or clip-path. Keep focus indicators visible.
- Do not use a spinner or perpetual pulse when determinate progress is available.

### 7.4 Reduced motion

Respect <code>prefers-reduced-motion</code>. Design the static state first and opt in to non-essential spatial motion where appropriate. For users who prefer reduced motion:
- Remove or substantially reduce non-essential translation, scaling, parallax and continuous movement.
- Keep essential state feedback, text, focus and status visible.
- Prefer instant changes or calm opacity/color transitions where appropriate.
- Do not globally set all animation to an extremely short duration if that creates a more jarring effect.
- Do not make task completion depend on watching an animation.

### 7.5 Navigation and context preservation

- Navigation must communicate location, hierarchy and available next steps.
- Preserve relevant URL, browser history, scroll position, filters, selected item and parent context when users move into a detail view and back.
- A modal, drawer, bottom sheet or page must be chosen according to the task, screen size, complexity and accessibility needs.
- Overlays manage focus, escape behavior, focus return and background interaction.
- Primary navigation should remain understandable at all supported widths. Experimental navigation is acceptable only when it remains discoverable and learnable.

### 7.6 Forms, uploads and progress

- Use visible labels; placeholders are not labels.
- Explain required, optional and conditional inputs.
- Use clear inline validation and a useful error summary for longer forms.
- Do not erase entered data after a recoverable error.
- Show progress, file state, retry and recovery for file handling where permitted by the product.
- Show meaningful step progress for multi-step forms without manufacturing urgency.
- Let users review information before irreversible submission.
- Respect canonical field, consent and access rules in the owning product/governance specifications.

---

## 8. Engagement, retention and responsible re-engagement

Retention should come from repeated user value, trust and successful progress—not from manipulating attention. These patterns are recommended where they fit approved product scope and user preferences.

### 8.1 Build a meaningful return path

- **Resume where the user stopped:** preserve useful learning, practice or profile state and provide a clear continuation path.
- **Show the next useful action:** offer a relevant next step based on the current task or a user-selected goal, not an arbitrary engagement target.
- **Make progress understandable:** show real milestones, completed work and remaining steps. Use source-backed state, not fabricated or estimated completion.
- **Reduce repeated work:** preserve drafts, saved resources, selected filters and user preferences where safe.
- **Support deliberate practice:** help users revisit material, continue a lab or review an assessment using approved learning workflows.
- **Make contribution useful:** show ordinary submission, review and publication status; give constructive feedback; make published knowledge easy to discover by eligible users.
- **Support belonging:** enable relevant discussion, peer knowledge exchange, approved mentoring and community sessions in the correct access context.
- **Make interruption recoverable:** allow the user to pause and continue without shame or loss of legitimate work.

### 8.2 Onboarding and activation

- Let visitors understand public-safe product value before asking them to register where the product allows it.
- Explain the purpose and benefit of a requested profile or verification step.
- Use progressive disclosure to make complex setup manageable while preserving all required fields and checks.
- Provide visible progress and a clear way to return to an unfinished step.
- Do not block users behind a forced tour or make irrelevant setup mandatory.
- Introduce advanced features in context and allow a user to dismiss or revisit guidance.
- Keep pending, approved and restricted access states explicit. Do not imply that registration, OTP or self-declaration independently verifies identity, employment or technical skill.

### 8.3 Notifications and reminders

Notifications are service to the user, not a retention lever to exploit.

- Use notifications only for useful, relevant and timely information.
- Ask permission in context, after explaining the value and channel. Do not repeatedly prompt after a refusal.
- Allow users to choose available categories and channels where the product supports preferences.
- Provide clear frequency control, quiet periods, pause/snooze and unsubscribe or disable paths as appropriate.
- Keep notification copy factual, specific and actionable.
- Avoid generic “we miss you” spam, repeated nudges, fake urgency, misleading unread counts or notification badges used only to draw attention.
- Do not send notifications about sensitive data or private activity to an unapproved channel or audience.
- Marketing opt-in must be distinct from service notifications and consent for other data uses.
- Notification timing, channel policy, user preferences and data use remain subject to approved privacy and communication requirements; these Laws do not approve a new messaging program.

### 8.4 Ethical motivation and gamification boundaries

Learning can feel rewarding through autonomy, mastery, useful feedback, curiosity, meaningful contribution and belonging. Use these principles carefully.

Appropriate patterns may include:
- Honest completion states.
- Clear learning-path milestones.
- Constructive assessment feedback.
- User-chosen goals and reminders.
- Visible personal progress when backed by valid records.
- Recognition of meaningful community knowledge without implying an unapproved incentive.

Avoid:
- Punitive streak loss or guilt-based reminders.
- Artificial scarcity, countdowns and false deadlines.
- Random rewards or variable-reward loops that encourage compulsive checking.
- Public shaming, status pressure or arbitrary ranking.
- Rewards for clicks, logins, time spent or raw post volume.
- Badges or scores that imply a skill is verified when it is not.
- Leaderboards exposed beyond the approved audience or with unapproved data.

**RMP-11 binding boundary:** Helpful Technical Contribution is an internal analytics classification, not a user incentive. Do not tell or imply to Members that submission, approval or publication earns points, activity credit, rewards, badges or leaderboard advantage. Do not expose the internal event-to-score mapping. The Member-facing leaderboard, if published by Community Admin, may display only the approved fields recorded in the canonical Product Guide and User Flows. It is not public and must not expose category breakdowns, evidence links, individual activity or private profile data.

### 8.5 Retention quality test

Before adding a retention pattern, ask:
1. Does it help a user achieve a goal they actually chose?
2. Is the prompt relevant, truthful and timely?
3. Can the user understand, dismiss, pause or control it?
4. Does it preserve privacy and respect the user's attention?
5. Can the value be measured without inventing or over-collecting activity data?
6. Does it comply with RMP-11, product permissions and the current user-flow contract?

If the benefit depends on guilt, confusion, repeated interruption or concealing an exit, reject the pattern.

---

## 9. Content design and product-specific experience patterns

### 9.1 Voice and microcopy

Use clear, warm, respectful and confident language. Technical precision is welcome when it helps; explain specialist terminology when the audience may not know it.

- Use direct, action-oriented labels.
- Say what happened, why it matters and what the user can do next.
- Do not blame or shame users for mistakes, incorrect answers or incomplete progress.
- Avoid hype, fake certainty, false verification and manipulative urgency.
- Use consistent vocabulary across public pages, learning, community, recruitment and operations.
- Support localization, text expansion, Latin and Indic scripts, and RTL where required.

### 9.2 Learning and assessment

- Keep lesson and assessment experiences focused, navigable and distraction-aware.
- Make prompts, instructions and progress visible without requiring users to remember information from a prior step.
- Provide text plus another meaningful cue for correct/incorrect and status states.
- Explain feedback and provide an appropriate next step.
- Support keyboard and non-drag alternatives for interactive questions.
- Provide captions, transcripts, playback controls and accessible alternatives for educational media.
- Do not imply mastery or skill verification from viewing content or self-declaration alone.
- Do not invent scores, progress or outcomes that are not supported by the relevant record.

### 9.3 Community, resources and knowledge

- Make content source, author, attribution, quality, access, prerequisite and maintenance information clear where relevant.
- Distinguish visitor/public-safe material, Pending Member access and Approved Member-only content.
- Make contribution, review, publication and withdrawal states understandable.
- Do not expose private rights-evidence documents or internal review records.
- Design for useful knowledge discovery and constructive feedback, not raw post volume or popularity contests.

### 9.4 Recruitment and professional identity

- Distinguish self-declared skills, assessed evidence, certificates and independently verified claims.
- Protect member contact, compensation, employer and candidate information.
- Do not imply that a profile view, match, recommendation or application guarantees employment.
- Preserve the isolated HR route and authorized access rules. Visual prominence must never imply broader access than the permission system allows.

### 9.5 Operational and analytical workspaces

- Prioritize orientation, status clarity, accurate information hierarchy and efficient task completion.
- Dense layouts are appropriate where they help trained operators, but controls, labels, focus and data relationships must remain understandable.
- Use tables, filters, detail panels and charts with clear empty, loading, error, stale and permission-denied states.
- Distinguish internal evidence and operational analytics from member-facing summaries.
- Mask sensitive financial, candidate and member data according to approved permission scopes.
- Do not let dashboards or badges imply live data when freshness is unknown.

---

## 10. Component architecture and documentation

### 10.1 Architecture

Use a clear composition model:

**Tokens and foundations → primitives → core components → product components → patterns → screens.**

- Foundations define tokens, type, color roles, layout, focus, motion and accessibility behavior.
- Primitives provide low-level layout and semantic building blocks.
- Core components provide reusable, task-agnostic behavior and presentation.
- Product components compose core components for PacketPulse concepts.
- Patterns describe repeatable solutions to user tasks.
- Screens compose patterns and product components into approved user flows.

Audit relevant current usage before creating, replacing or installing a component. Prefer a proven accessible behavior foundation for complex widgets. Do not hand-roll focus traps, complex menus, comboboxes, date pickers or dialogs without a justified reason and proper testing.

### 10.2 Component API Laws

Every component should have:
- One clear purpose and a concise public API.
- Semantic variant and size names rather than appearance names.
- Composition or slots for meaningful substructure.
- Predictable controlled/uncontrolled behavior where applicable.
- Native element semantics and expected keyboard interaction.
- Correct accessible name, role, value and state.
- Responsive behavior and content-overflow handling.
- Documented defaults, relevant state changes and consumer obligations.
- No hidden business logic or unapproved data side effects in a generic system component.
- No business-critical action available only through hover.

Do not mandate a particular component library. The component library or headless behavior layer is a developer implementation choice and must be assessed against the confirmed stack, accessibility, performance, API quality, compatibility, licensing and maintainability. The selected library is not the PacketPulse design authority; adapt it to these Laws and the approved tokens.

### 10.3 Relevant component states

Document applicable states, including:
- Default, hover, focus-visible and pressed.
- Selected, checked, expanded and collapsed.
- Disabled and read-only.
- Loading, processing and skeleton.
- Invalid, error, success and warning.
- Empty, no results and permission denied.
- Partial data, stale data and recovery.
- Long content, truncation and overflow.
- Light/dark theme, high contrast, RTL where in scope, responsive reflow at 320 CSS pixels and applicable WCAG text-resizing behavior.

Do not imply every component needs every state. State what applies and how it behaves.

### 10.4 Component documentation definition of done

Document:
1. Name, purpose, status and owner.
2. When to use, when not to use and suitable alternatives.
3. Anatomy, variants, props, composition and defaults.
4. Token dependencies and semantic meaning.
5. Interactions, validation, loading, failure and recovery.
6. Responsive, overflow, long-content and theme behavior.
7. Keyboard, focus, screen-reader and ARIA behavior.
8. Real examples and suitable content guidance.
9. Tests, known issues and tested environments.
10. Version, last update, changelog and migration notes where relevant.

---

## 11. Accessibility and release gates

### 11.1 Minimum standard

Target WCAG 2.2 AA across public marketing pages, signed-in experiences and operational workspaces.

### 11.2 Required review

Where applicable, validate:
- Semantic HTML and accessible names, roles and states.
- Keyboard-only operation and logical focus order.
- Visible focus that is not clipped or obscured.
- Form labels, instructions, error association and status announcements.
- Text, icon, control, focus and meaningful boundary contrast.
- Target size and spacing; non-drag alternatives.
- Responsive reflow at 320 CSS pixels and applicable WCAG text-resizing behavior.
- Reduced motion and non-animated alternatives.
- Captions, transcripts, media controls and accessible alternatives.
- Screen-reader behavior and correct live announcements.
- Accessible charts and data tables.
- Authentication and security steps that do not rely on inaccessible cognitive puzzles.
- Consistent behavior across applicable themes, scripts and input methods.

Automated checks such as axe are useful but do not establish full conformance. Perform manual keyboard, screen-reader, responsive-reflow, text-resizing, forced-colors and real-flow validation. Include disabled users in appropriate usability reviews.

### 11.3 Accessibility evidence

For every audited release or meaningful UI change, record relevant tests, result, environment, evidence, known issues, owner and remediation status. Do not claim WCAG conformance from a color calculation, component-library claim, mockup or automated scan alone.

---

## 12. Performance, resilience and technical interaction quality

A modern interface must remain responsive and usable on real devices, not merely look smooth on a high-end development machine.

- Optimize images, fonts, scripts, media and third-party embeds.
- Reserve layout space for content that loads asynchronously to prevent unexpected shifts.
- Avoid unnecessary JavaScript, expensive scroll handlers and long main-thread tasks.
- Prefer native browser behavior and progressive enhancement where appropriate.
- Use efficient animation properties; profile complex effects on lower-powered mobile hardware.
- Lazy-load non-critical heavy content where it does not delay the primary task.
- Preserve content and user input when requests fail.
- Provide offline, retry and interrupted-session states where the workflow requires them.
- Measure Core Web Vitals and real interaction responsiveness in the actual implementation. A recommended INP target is 200 ms or less at the 75th percentile; also review LCP and CLS using current web.dev guidance.
- A transition must not make a control feel slower or block task completion.
- Do not include heavy 3D or persistent animation merely to make a page look contemporary.

---

## 13. Design-to-delivery documentation and governance

### 13.1 Code-first documentation chain

Use this PacketPulse chain; Figma-specific stages are excluded:

**Research and evidence → approved Product Brief / PRD → Design and UX specification → flows and interaction contracts → recorded design decisions → token source and component contracts → engineering specification / ADR → implementation → browser-rendered validation → release record → results review.**

A ready-for-development design specification should include:
- User, context, objective and scope.
- Complete journey branches and relevant empty/error/permission states.
- Responsive layouts and interaction rules.
- Accessibility annotations and validation requirements.
- Approved copy or clearly marked placeholders.
- Tokens and components used, plus justified exceptions.
- Required acceptance evidence and open questions with owners.

### 13.2 Decision and change management

- Record decisions that are expensive to reverse or materially affect accessibility, interaction, visual identity, component API or user trust.
- Keep accepted decision history immutable; create a superseding record rather than silently rewriting the past.
- A proposal remains a recommendation until the required authority approves it.
- Review changes against product, privacy, role, permission, security, accessibility and technical constraints.
- Keep one canonical source per subject and link to it instead of maintaining conflicting copies.

### 13.3 Governance and review cadence

As a practical baseline:
- Every relevant ticket or PR: update the affected specification and tests.
- Every release: record meaningful changes and as-built differences.
- Monthly: review important design decisions and unresolved questions.
- Quarterly: audit stale documentation, ownership, token/component usage, accessibility defects and user outcomes.
- Yearly: review document templates and system governance.

These are recommended system-maintenance practices. The delivery plan and actual project cadence remain authoritative for implementation scheduling.

---

## 14. Exclusions, open decisions and evidence boundary

### 14.1 Explicitly excluded from PacketPulse's current design workflow

- Figma as a design, source, handoff or validation dependency.
- Figma variables, libraries, Code Connect, plugins, MCP or sync requirements.
- Figma/code parity audits and Figma detach-rate metrics.
- A mandatory component library or headless UI vendor.
- A mandated monorepo, package manager, component documentation product or release platform.
- Trend adoption for its own sake.
- Manipulative retention tactics, fake urgency, false scarcity, misleading consent or obstructive cancellation paths.
- Incentive claims that resource submissions earn points, rewards, badges, activity credit or leaderboard advantage.

### 14.2 Current open or evidence-pending topics

The following must not be silently marked complete:
- Final typography family, weights, multilingual coverage and licensing.
- Final logo, wordmark, favicon and approved asset inventory.
- Production DTCG token source, generation pipeline and lint enforcement.
- Final OKLCH ramps, complete light/dark/high-contrast semantic mappings and Payments token reconciliation.
- Final data-visualization palette.
- Complete component inventory and actual implementation audit.
- Component-library/headless foundation technical selection.
- Final motion tokens, browser support and component-specific transition behavior.
- Full public marketing content, product demonstrations and approved proof assets.
- Notification preference model, channel rules and messaging cadence.
- A/B testing, personalization and marketing analytics policy.
- Rendered WCAG validation, performance measurements and cross-device evidence.

These are recommendations requiring later review or open implementation/owner decisions. Their presence in this document does not approve a provider, implementation, marketing claim, analytics event or communication program.

### 14.3 Evidence rule

No design, token, component, interaction, accessibility, performance, retention, marketing or implementation item is complete merely because it appears in a specification or prototype.

Use the live Laws Audit Register for findings, evidence, dispositions, remediation, owner and status. Inspect the designated greenfield application repository and browser-rendered screens after the authorized implementation phase. Do not use the legacy application repository as the implementation baseline.

---

## 15. UX laws and behavioral concepts — reference lens

The following concepts from the Origin are useful lenses for reviewing interfaces. They are not universal guarantees about human behavior. Apply them contextually, test meaningful decisions and do not turn a named law into an excuse for dark patterns.

### Perception and grouping

- **Proximity:** nearby elements tend to be perceived as related. Use spacing to show grouping.
- **Common Region:** elements inside a shared boundary tend to be perceived as a group. Use cards and panels only when the grouping is meaningful.
- **Similarity:** similar visual treatments imply similar roles. Keep links, buttons, selected states and disabled states distinguishable.
- **Uniform Connectedness:** connected elements appear related. Use connectors only when they express a real sequence or relationship.
- **Prägnanz:** people tend to simplify complex visual forms. Prefer clear geometry and reduce decorative complexity.
- **Von Restorff Effect:** a distinctive item can attract attention. Reserve strong emphasis for genuinely important information; do not make every element compete.

### Choice, memory and attention

- **Hick's Law:** more or more complex choices can increase decision time. Group, label and progressively reveal options.
- **Choice Overload:** too many comparable choices can make selection difficult. Use meaningful filters and grouping, not artificial choice limits.
- **Cognitive Load:** interfaces consume attention and working effort. Remove irrelevant decisions and keep task context visible.
- **Chunking:** group information into understandable units. Use meaningful sections and steps.
- **Miller's Law / Working Memory:** do not force users to remember information across screens; avoid treating “seven items” as a rigid UI limit.
- **Serial Position Effect:** position can influence recall. Order navigation and lists by user importance, not internal organizational convenience.
- **Mental Models:** use familiar concepts and terminology unless there is a clear reason to introduce a new one.
- **Jakob's Law:** users bring expectations from other products. Prefer familiar behavior when it serves the task; do not copy a competitor blindly.
- **Selective Attention:** users focus on what appears relevant to their current goal. Keep important feedback in context.
- **Cognitive Bias:** people can be influenced by framing and defaults. Use neutral, clear choices rather than exploiting bias.

### Motor control and responsiveness

- **Fitts's Law:** target size and distance affect pointing effort. Use sufficiently large, separated controls.
- **Doherty Threshold:** responsiveness affects perceived productivity. Provide immediate feedback and keep interactions responsive.

### Motivation and experience memory

- **Goal-Gradient Effect:** people may increase effort as a goal approaches. Show truthful progress without creating punishment or pressure.
- **Zeigarnik Effect:** unfinished tasks can remain mentally salient. Offer resume paths gently; do not use persistent nagging.
- **Peak-End Rule:** memorable moments can influence experience recall. Make success, error recovery and cancellation respectful and clear.
- **Flow:** focused work benefits from reduced interruption. Keep learning and task modes calm and task-centered.
- **Aesthetic-Usability Effect:** visual polish can influence perceived ease. Never treat attractive UI as a substitute for usability testing.
- **Paradox of the Active User:** users often start before reading documentation. Teach in context and keep help discoverable.

### Product and system strategy

- **Tesler's Law:** complexity cannot always be removed; place it where it is safest and most understandable.
- **Postel's Law:** be tolerant of reasonable input variation and consistent in output, without weakening validation or security.
- **Occam's Razor:** prefer the simplest explanation or component that satisfies the real need.
- **Pareto Principle:** a smaller number of patterns may account for much of the UI. Use real usage evidence to prioritize.
- **Parkinson's Law:** work can expand to fill available time. Keep both user tasks and system work appropriately scoped.

### Applied web-design psychology and visual composition

The following ideas extend the reference lens above. Their effects vary by audience, culture, task and context; validate them rather than treating them as deterministic rules.

#### Priming, curiosity and social proof

- Set accurate expectations early with a clear value proposition, meaningful imagery and concise supporting text. A visual or headline should prepare the user for the actual content—not promise a capability that does not exist.
- Curiosity-led titles and storytelling may help people explore complex ideas, but do not withhold essential facts, eligibility, pricing, limitations or next steps to create a curiosity gap.
- Place evidence where it helps a decision. Use only genuine, permissioned testimonials, reviews, partner marks, certifications and outcomes; explain what they do and do not prove.
- Use clear, verifiable trust signals: consistent navigation and identity, visible contact/help routes, understandable privacy information, accurate capability descriptions and transparent security statements.

#### Scanning and page-composition heuristics

- **F-pattern / E-pattern:** may help organize text-heavy articles, result lists and dense content with strong left alignment and meaningful headings. Front-load useful labels and summaries; do not force every page into an F.
- **Z-pattern:** may help a sparse page with one primary goal and a clear call to action. It is not suitable as a universal layout for dashboards or dense tools.
- **Cards and grids:** use for browsing distinct, comparable items. A card should communicate one main idea, show only decision-useful summary information and expose a clear link/action. Avoid ambiguous partial click targets and competing nested actions.
- **Editorial / magazine composition:** may help frequently updated content across several categories when one genuinely important feature deserves prominence. Preserve predictable reading order and avoid decorative image density.
- **Split screen:** may help when two choices or two complementary forms of content have comparable importance. Keep one navigation model; do not use it when the content must expand into a long, dense workflow.
- **Container-free composition:** may suit minimal, low-density presentations only when spacing, typography and alignment still make grouping and interaction obvious. It is risky for operational or data-heavy screens.
- **Symmetry and asymmetry:** symmetry can reinforce order in repeated content; restrained asymmetry can highlight one feature. Too many competing focal points weaken hierarchy. Radial layouts are a specialist treatment, not a default navigation pattern.
- **Asynchronous / single-view interactions:** when a view updates without a full page load, preserve a meaningful URL, browser history, deep-linking, orientation and return context. This is a UX continuity requirement, not a mandate to choose a particular application architecture.

#### Color, typography and trust

- Warm/cool color associations (for example, energy versus calm) are cultural and contextual tendencies, not guaranteed emotional responses. Use the approved PacketPulse palette and semantic token roles; color must never be the only carrier of meaning.
- A 60/30/10 palette split is an optional composition heuristic, not a fixed token or brand requirement. Contrast, state semantics, hierarchy and the existing module-color decisions take precedence.
- Readability governs typography: test real content, font size, line height, line length, weight, wrapping and scaling on actual themes and screen widths. A body-size or type-scale example from a reference is a starting point, not an override of the tokenized type system.
- Visual polish can improve perceived usability and credibility, but it does not prove usability, security, privacy or product capability. Validate those qualities independently.

#### Engagement and experience memory

Investment loops, small first steps, gamification and rewards are acceptable only when they support a user-chosen learning or contribution goal and preserve autonomy. Keep milestones, rewards, progress, reminders and next-item queues truthful, optional where appropriate, accessible and consistent with the approved product rules. Use a clear completion or exit point; never rely on artificial scarcity, shame, compulsive checking or hidden exits. The more specific PacketPulse boundaries in Section 8 remain binding.

---

---

## 16. Research and further reading

The following sources informed the contemporary interaction, responsive, marketing, performance and responsible-engagement guidance. Trend reports and vendor research are directional evidence, not normative standards or guaranteed conversion results.

### Standards and accessibility

- [W3C — Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WAI — prefers-reduced-motion technique (CSS C39)](https://www.w3.org/WAI/WCAG22/Techniques/css/C39)

### Browser and performance guidance

- [Google Chrome — Modern Web Guidance: Motion](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/ui-behaviors/motion.md)
- [web.dev — Responsive web design basics](https://web.dev/articles/responsive-web-design-basics)
- [web.dev — Optimize Interaction to Next Paint](https://web.dev/articles/optimize-inp)
- [web.dev — Core Web Vitals thresholds](https://web.dev/articles/defining-core-web-vitals-thresholds)
- [web.dev — CSS for Web Vitals](https://web.dev/articles/css-web-vitals)

### Motion and interaction patterns

- [Material Design — Motion](https://m1.material.io/motion/material-motion.html)
- [Material Design — Duration and easing](https://m1.material.io/motion/duration-easing.html)
- [Interaction Design Foundation — Feedback and notifications in mobile design](https://www.interaction-design.org/literature/article/talk-to-me-feedback-and-notifications-in-mobile-design)

### Responsive and mobile experience

- [Android Developers — Adapt layouts](https://developer.android.com/design/ui/mobile/guides/layout-and-content/adapt-layout)
- [Android Developers — Grids and units](https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units)
- [Baymard Institute — Mobile UX trends and best practices (2026)](https://baymard.com/research-articles/mobile-ux-ecommerce)

### Contemporary visual and marketing patterns

- [Figma — Top web design trends for 2026](https://www.figma.com/resource-library/web-design-trends/)
- [Navattic — State of the Interactive Product Demo 2026](https://www.navattic.com/report/state-of-the-interactive-product-demo-2026/)
- [Clutch — Web design trends shaping high-converting websites (2026)](https://clutch.co/resources/web-design-trends-high-converting-websites)

### Responsible engagement and dark-pattern avoidance

- [Interaction Design Foundation — Gamification user research](https://www.interaction-design.org/literature/topics/gamification-user-research)
- [Interaction Design Foundation — Motivation](https://www.interaction-design.org/literature/topics/motivation)
- [Federal Trade Commission — Review of dark patterns affecting subscription services and privacy (2024)](https://www.ftc.gov/news-events/news/press-releases/2024/07/ftc-icpen-gpen-announce-results-review-use-dark-patterns-affecting-subscription-services-privacy)
- [Federal Trade Commission — Bringing Dark Patterns to Light (staff report)](https://www.ftc.gov/system/files/ftc_gov/pdf/P214800%20Dark%20Patterns%20Report%209.14.2022%20-%20FINAL.pdf)

---

**Document control:** Product Owner / Design System stewardship · Active PacketPulse-adapted governing standard · Reviewed 20 December 2026.  
**Implementation status:** This document defines requirements and recommendations. It does not establish that any token, component, visual design, motion behavior, marketing experience, retention workflow or accessibility condition has been implemented or validated.
