# PacketPulse 2.0 — Design System & UX Specification

**Owner:** Product Owner / Design System stewardship  
**Status:** Canonical specification; implementation and visual audit pending  
> **Status:** Canonical documentation
> **Last reviewed:** 2026-12-01
> **Source:** Reconciled from Notion documentation and project decisions
> **Authority:** Design System Laws are binding where applicable


## Authority and scope
The [Design System Laws](../governance/Design%20System%20Laws.md) are binding. The [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) owns live findings, evidence and dispositions. This file owns design-system and UX standards—not product policy, screen-specific workflows or engineering governance. Audit actual Figma and app code before declaring anything implemented or approved.

## 1. Experience philosophy and UX
PacketPulse helps people **Connect, Learn & Grow Together** through clarity, trust, dignity, belonging, evidence and useful progress. Design from user context, task, uncertainty, accessibility, device and network—not to impress an observer.
- Clarity over cleverness; one obvious primary purpose/action per context.
- Accessible by default; WCAG 2.2 AA is a release gate.
- Consistent, not uniform; justify contextual exceptions.
- Progressive disclosure without hiding essential information.
- Autonomy and dignity: allow skip/back/edit/cancel/dismiss and privacy control; no coercion, shame, false urgency or dark patterns.
- Evidence over opinion; UX laws and psychology are lenses, not universal guarantees.
- Performance is UX; test mobile, low-powered devices and constrained networks.
Design-to-development: Figma and code align in component names, props, variants, states and tokens. Audit real usage before extraction; repeated patterns (3+ occurrences) are a signal, not automatic abstraction. Prefer composition to prop-heavy universal components.

## 2. Brand and visual identity
Brand character: confident, technical, distinctive and human. The connected network metaphor should represent real relationships—people, knowledge, evidence and opportunity—not generic circuitry.

### Selected palette direction (current decision)
This direction supersedes the previous default Violet and Forest assignments. Selection is documented; production implementation and visual/accessibility audit remain pending.

- **Indigo Dusk — primary brand direction:** `linear-gradient(200deg, #1E1B4B 0%, #6366F1 100%)`. Replaces the former Violet brand direction; suitable as the identity direction for a technical learning/community and developer-oriented product.
- **Forest Atelier — Forest accent direction:** `linear-gradient(135deg, #0F2F1F 0%, #1F5C3A 55%, #7FB069 100%)`. Replaces the previous Forest accent assignment.
- **Studio Black — dark/black canvas direction:** `linear-gradient(135deg, #000000 0%, #1F1F23 60%, #3F3F46 100%)`. Replaces the former Matte Black / black-canvas treatment.
- **Signal Lime — retained selective accent:** `#C7FE53`. Use sparingly for deliberate emphasis; it must not dominate surfaces or compete with primary actions.
- **Payments Indigo — module-scoped identity:** retain within Payments where required; it is not a global brand colour or semantic status.

### Application and supersession rules
- Gradients are scoped expressive treatments for brand moments, hero/marketing surfaces or approved compositions—not default component backgrounds, body text, borders or every page surface.
- Ordinary UI components, text, controls and states use accessible solid semantic tokens. A gradient is not a semantic token.
- Former Violet values `#615AB9` and `#8B7FF7` are no longer default brand assignments. Former Forest values `#156152` and `#8BBBA5` are superseded as default Forest assignments; do not assume they remain approved tokens.
- Forest Atelier is a brand/accent treatment, **not automatically semantic success**. Success, warning, danger and information remain separate roles with accessible mappings.
- Historical palette references must be clearly labelled history, never current defaults.

Logo, wordmark, favicon, assets and creative patterns still require a production audit. Evaluate provenance/licence, small-size recognition, accessibility, product fit and implementation. Record asset status and preserve superseded originals with a replacement pointer. Creative exploration may use composition, illustration, texture, colour, pattern, depth and interaction only where it clarifies, orients or serves a purposeful emotional tone.

## 3. Themes, semantic colour and module identity
Use one DTCG-compatible token source and architecture **primitive → semantic → component**. Components consume semantic tokens, never raw primitives.

### Token architecture
- **Primitive tokens:** raw palette values and gradient stops; values only, with no UI meaning.
- **Semantic tokens:** brand/action, text, surface, border, focus, selected/disabled and feedback (success, warning, danger, info), with foreground/background/border/icon pairings.
- **Component tokens:** component-specific aliases mapped from semantic roles, only when a documented local contract is needed.
- Themes map semantic roles to primitives. Audit light/dark parity, contrast and interactive states.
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

Selected palette direction is documented; production token names, exact solid mappings, theme mappings, Figma/app assets and WCAG validation remain pending. No value is production-ready merely because it appears here.

## 4. Foundations
Tokenize and document typography (scale, weight, line-height, measure, multilingual/Indic/RTL), spacing and layout rhythm, shape/radius, elevation, iconography, states, breakpoints and motion. Define default, hover, focus-visible, active, selected, disabled, loading, invalid and success states as applicable. No uncontrolled hard-coded production values.

## 5. Components, patterns and templates
For each component document purpose/anatomy, use/avoid, composition/slots, API/variants, interaction, responsive behavior, states, accessibility, token dependencies, examples, owner/status/version and migration. Build from audited repeated needs; avoid both one-off duplication and forced abstraction. Figma/code parity is required.

Patterns are reusable task solutions (forms, search/filter, navigation, reading, onboarding, assessment, tables, empty/error recovery); templates compose patterns for page families without forcing every screen into one layout. Screen behavior belongs in [user-flows.md](user-flows.md).
Definition of done: semantic token use, complete states, WCAG validation, tests, usage docs, API parity, release/version notes and migration path.

## 6. Motion
Motion communicates cause/effect, feedback or orientation—not decoration. Prefer short, purposeful, interruptible, non-looping transitions. Respect `prefers-reduced-motion`, provide stable alternatives, avoid flashing/parallax/heavy 3D without benefit, never delay actions or imply false real-time data. Pause nonessential offscreen effects; use CSS/SVG for simple motion and measure mobile performance. Timing/easing use tokens.

## 7. Layout and responsiveness
**Mobile-first throughout.** Begin at narrow widths, then enhance. Use content-driven breakpoints/container behavior where practical; support touch, long content, low bandwidth, orientation and zoom. Validate 320 CSS-pixel reflow, 200% zoom, no unintended horizontal scroll, readable text and usable controls. Desktop density is task-led. Breakpoints and responsive values are tokens.

## 8. Content and vocabulary
Use plain, respectful, action-oriented language and a consistent product glossary. Microcopy explains what happened and the next action; errors are specific, non-blaming and recoverable. Avoid hype, shame and unsupported certainty. Allow localisation/text expansion and Indic/RTL. Product terminology/policy belongs in [product.md](product.md); flow-specific copy is documented in [user-flows.md](user-flows.md).

## 9. Resources and media
Resource experiences support discovery, trustworthy details, reading/viewing, access, save/share/collections, feedback, moderation and maintenance as applicable. Include source/attribution, level, prerequisites, outcome and access/environment needs where relevant. Embeds/media must be responsive, accessible (captions/transcripts, keyboard), privacy-aware, not autoplay sound, and provide loading/error/unsupported fallbacks. Workflow is in [user-flows.md](user-flows.md).

## 10. Accessibility and validation
WCAG 2.2 AA is a minimum release gate. Check contrast, keyboard/focus, names/roles/states, target size, announcements, reduced motion, 320px reflow and 200% zoom. Automated checks plus manual keyboard/assistive-technology review are required. Record evidence, exceptions, owner and remediation; do not claim conformance without tests.

## 11. Design-system governance
Treat the system as a product: owner, roadmap, backlog, support/contribution, releases and adoption/outcome metrics. DTCG tokens are machine-readable with descriptions; typed/documented APIs and Figma/code names align; lint/tests enforce token use. Use semver, deprecation/migration guidance and decision provenance. Measure token/component coverage, detached instances, raw values, accessibility defects, adoption and time-to-ship—not component count alone. Engineering controls live in [engineering-quality.md](engineering-quality.md); current audit evidence lives in Notion.

## 12. Implementation boundary
This is a target standard and record of selected palette direction, not evidence that tokens, themes, Figma sync, components, tests or production parity exist. Verify against actual app/design repositories and report observed facts separately. Palette direction is selected; implementation and visual/accessibility audit are outstanding.

## Related documents

- [Product Guide](product.md)
- [Users, Screens & Page Flows](user-flows.md)
- [Engineering Quality Guide](engineering-quality.md)
