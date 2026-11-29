# PacketPulse 2.0 — Users, Screens & Page Flows

**Owner:** Product Owner  
**Status:** Canonical functional/UX specification; implementation evidence pending  
**Reviewed:** 2026-11-29

## Scope and ownership

This document owns user roles, journey behavior, screen requirements, state coverage, permissions at the experience level and acceptance criteria. Product policy belongs in [`product.md`](product.md); visual/token/component rules belong in [`design-system.md`](design-system.md); delivery sequencing belongs in [`delivery.md`](delivery.md).

A documented screen or journey is a requirement—not proof that it exists in the application.

## User contexts

Design for the actual context of each user, including:

- A fresher building confidence and learning how to participate.
- A learner trying to understand capability and progress.
- A professional exploring technical opportunities.
- A recruiter evaluating evidence and candidate relevance.
- A community member asking, answering, mentoring or seeking belonging.
- A moderator or operator maintaining quality, safety and trust.

Do not assume every role needs a dashboard, gamification, dense analytics or the same navigation.

## Core journey model

The product supports the loop:

**Learn → Practice → Prove → Verify → Connect → Get hired → Grow**

Each journey should make its current task and next useful action clear without forcing a funnel. Users should retain appropriate control to skip, return, edit, cancel, dismiss, explore and manage visibility.

## Flow specification checklist

For every route, screen or meaningful interaction, document:

1. User/role, context, job-to-be-done and expected outcome.
2. Entry conditions, prerequisites, permissions and data dependencies.
3. Primary action and system response.
4. Validation, feedback and accessible announcements.
5. Loading, empty, no-results, error, partial, offline, denied, success, disabled, pending and retry states as applicable.
6. Back, skip, edit, cancel, interruption and recovery behavior.
7. Data lifecycle, visibility, retention and notification behavior.
8. Navigation, URL/browser history and parent-child context.
9. Abuse cases, edge cases and destructive-action safeguards.
10. Responsive behavior, keyboard/focus, screen-reader, reduced-motion and zoom/reflow acceptance.
11. Relevant canonical components/tokens and justified exceptions.
12. Acceptance evidence, success metric and unresolved owner decisions.

## Nested navigation

For route-backed pages, drawers, sheets, inline expansions and mobile child flows, preserve context when the user returns: URL/history, parent view, filters, query, selection, scroll and focus. Use a route for substantial tasks; use a contextual drawer/sheet for focused work; use inline expansion for simple details. Avoid modal stacks and context loss.

## Profile and evidence behavior

Profiles may contain self-declared skills and supporting evidence, but UI must keep self-declared skills, assessment evidence, verified skills, certifications, employment evidence and contribution/reputation separate.

A verified badge requires an actual qualifying assessment record and policy. Profile readiness must not invent completeness or recruiter-ready claims. CVs, contact details, certificates, employer information and private DOB must be shown only under product-supported permissions and user consent.

## Resource and community behavior

Resource library/detail/reader/share/save/collection/moderation; technical discussions; articles; groups; events; mentoring and learning-linked contributions should be treated as complete workflows, not static screens.

Technical resources disclose audience/level, prerequisites, expected outcome, source or environment, access/schedule/support where relevant, and maintenance status. Community contributions should be rewarded for usefulness, not raw activity volume.

## Recruitment and opportunity behavior

Vacancy details should make source, employer, application route and known role requirements clear. Include location, work mode, type, experience, deadline and skill requirements when available. Clearly mark unknown or stale information; never promise a placement or imply candidate certainty.

## Acceptance boundary

A happy-path diagram or polished screenshot is insufficient. Acceptance requires documented branches, meaningful system states, privacy-safe behavior, truthful status, recovery, accessibility, responsive validation and evidence from the actual application. Product-policy changes affecting scope, privacy, permissions or consequential expectations require owner approval.
