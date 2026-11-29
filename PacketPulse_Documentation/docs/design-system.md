# PacketPulse 2.0 — Design System & UX

**Owner:** Product Owner / Design System stewardship  
**Status:** Living specification; full audit and remediation in progress  
**Reviewed:** 2026-11-29

## Governing standard

Read [`../governance/Design System Laws.md`](../governance/Design%20System%20Laws.md) first. The Laws govern the whole product and delivery lifecycle. This file applies them to PacketPulse; it cannot override them.

The live audit, evidence and open findings belong only in the [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7). Do not copy its audit table here.

## Current design intent

Design from the person's lived context, task, uncertainty, psychological friction, trust needs and autonomy—not to impress an observer or follow a visual trend.

The experience should support clarity, evidence, dignity, belonging and meaningful progress. Reduce cognitive load and competing signals; use progressive disclosure where complexity warrants it; preserve user control to skip, go back, edit, explore, dismiss and manage privacy. Communicate progress only when backed by real evidence. Avoid false urgency, shame, arbitrary scores, coercive funnels and manipulative retention.

These are design principles and hypotheses, not universal claims about every user. Validate consequential design choices through usability evidence.

## Workspace patterns

- **Editorial workspace:** community, resources, discussions, learning, profile and reading.
- **Analytical workspace:** operations, recruitment, administration, analytics and monitoring.

These are complementary patterns, not rigid product silos. Choose density and hierarchy for the task and audience.

## Visual foundations: deliberately unresolved pending audit

The prior Violet-led / Signal Grove direction and earlier palette, logo, pattern, overlay and background constraints are **historical inputs, not locks**. The owner explicitly reopened visual foundations on 29 November.

Do not promote historical palette values, typography candidates, logo variants, pattern names or creative studies as approved tokens or shipped assets without review. Inspect real Figma and implementation sources; retain, refine, restrict, replace or archive each item based on Laws, actual user need, accessibility, consistency, performance, licensing and provenance.

No current token JSON, Figma sync, component parity, contrast test or shipped palette is asserted by this specification.

## Token and component requirements

- Tokens are the single source of truth for color, spacing, type, radius, elevation, motion and breakpoints.
- Use primitive → semantic → component tiers. Product components consume semantic tokens.
- Use DTCG-compatible structured token data and meaningful descriptions; generate implementation outputs rather than maintaining copies.
- No uncontrolled hard-coded design values in product code.
- Components and Figma share names, props/variants, states and token meaning.
- Prefer composition and lean APIs. Extract components from observed recurring need; do not invent libraries in a vacuum or over-generalize.
- Every component must document use/avoid, examples, anatomy, behavior, states, accessibility, API, owner, status and change history.
- Version public contracts semantically; announce deprecations and provide migration guidance/codemods where practical.

## UX and accessibility

WCAG 2.2 AA is a release gate, not a future aspiration. Validate keyboard operation, focus visibility/order, accessible names/roles/states, contrast, target size, screen-reader announcements, reduced motion, 320px reflow and 200% zoom. Use icon + text + color for status; never color alone.

Design complete states: loading, empty, no-results, error, partial, offline, permission-denied, success, disabled, pending, retry and destructive confirmation where applicable. Preserve URL/history, parent context, filters, query, selection, scroll and focus in nested flows.

Motion must be purposeful, skippable where appropriate and reduced-motion-safe. Avoid decorative density, effects or gamification without user value.

## Current audit boundary

The Notion audit has revised conflicting authority statements. It has **not** verified the actual app source, Figma assets/variables, component implementation, accessibility test results, adoption metrics or production parity. Those require direct repository/design inspection and validation before claims of completion.
