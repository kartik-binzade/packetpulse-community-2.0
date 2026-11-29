# PacketPulse 2.0 — Design System & UX Specification

**Owner:** Product Owner / Design System stewardship  
**Status:** Canonical specification; implementation and visual audit pending  
> **Status:** Canonical documentation
> **Last reviewed:** 2026-11-30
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
Logo, wordmark, favicon, assets, palette and creative patterns remain **under audit**. Previous approvals and values are historical candidates, not locks. Evaluate provenance/licence, small-size recognition, accessibility, product fit and implementation. Record asset status and preserve superseded originals with a replacement pointer. Creative exploration may use composition, illustration, texture, colour, pattern, depth and interaction only where it clarifies, orients or serves a purposeful emotional tone.

## 3. Themes, semantic colour and module identity
Use one DTCG-compatible token source and architecture **primitive → semantic → component**. Components consume semantic tokens, never raw primitives. Semantic roles cover brand/action, text, surface, border, focus, selected/disabled and feedback (success, warning, danger, info) with foreground/background/border/icon pairings. Status never relies on colour alone.
Themes map semantic roles to primitives; audit light/dark and contrast/state parity. Community, Learning/Assessments, Recruitment/HRMS, Payments and system alerts/badges may use scoped module aliases, never global surface recolouring or inconsistent meaning. Final hues/module assignments are **not approved until audited and validated**.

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
This is a target standard, not evidence that tokens, themes, Figma sync, components, tests or production parity exist. Verify against actual app/design repositories and report observed facts separately.


## Related documents

- [Product Guide](product.md)
- [Users, Screens & Page Flows](user-flows.md)
- [Engineering Quality Guide](engineering-quality.md)