# PacketPulse 2.0 — Users, Screens & Page Flows

Created by: Kartik B | 1000110
Created time: November 26, 2026 1:21 PM
Category: Strategy doc
Last edited by: Kartik B | 1000110
Last updated time: November 30, 2026 1:41 AM
Status: Active

**Document control:** Owner: Product Owner / Product Design | Status: Living canonical; workflow audit in progress | Last reviewed: 2026-11-29

<aside>
⚖️

**Binding design-system authority — 29 November 2026**

The owner has directed full implementation of the uploaded Design System Laws across PacketPulse, including re-opening and changing earlier approved directions where the Laws or evidence require it. The Laws and full-audit record now supersede conflicting legacy guidance in this page. Prior decisions remain historical; they are not exemptions.

Audit and remediation cover palette/color roles, tokens, typography, logo and assets, foundations, components/APIs/states, patterns, accessibility, responsive behavior, workflows/screens, Figma/code parity, documentation, governance and metrics. Do not call an item complete without direct evidence and validation.

Current audit record: [PacketPulse — Design System Laws Adoption & Full Audit](PacketPulse%20%E2%80%94%20Design%20System%20Laws%20Adoption%20&%20Full%20A%20427520a4e11381ee9f3bd9489b4817c7.md)

</aside>

> **Canonical page status:** Living Users, Screens & Page Flows guide. The audited v8.0 full-length Markdown release and crosswalk provide the companion export; this page records current journeys and workflow contracts.
> 

# Users, Screens and Page Flows

## User groups

- Fresher / learner: learn, practise and prepare for first role.
- Experienced engineer: demonstrate depth, grow and discover opportunities.
- Mentor / expert: share knowledge and build contribution reputation.
- Instructor / content owner: publish and review courses and labs.
- Recruiter / HR: find relevant, evidence-backed candidates.
- Admin and SuperAdmin: moderation, review, support, policy and operational control.

## Main product journeys

- Signup and progressive onboarding → role/interests/goals → profile readiness and visibility preview.
- Learning hub → course/resource → practice/lab → assessment → evidence and skill verification.
- Community hub → browse/search → question or article → contribution/answer → reputation and reusable knowledge.
- Career/opportunity discovery → member profile and evidence → recruiter workflow and human review.
- Resource lifecycle → upload, validate, detail/reader, save/share, feedback, moderation, version and attribution.
- Account settings → privacy, visibility, security, recovery and access controls.

## Screen families

Community questions, question detail/answering, resources hub/detail/reader, groups/events/mentoring, learning/practice/assessment, member profile, signup/onboarding/account, recruitment, and role-aware admin/analytics dashboards.

## Nested navigation model

- Route-backed child pages for substantial tasks.
- Drawers/sheets for contextual work; inline expansion for simple details.
- Mobile may use full-screen child flows.
- Preserve parent context, URL and browser history, breadcrumbs/back, query/filter/selection state, scroll position and focus.
- Avoid stacked modal chains and context loss.

## Trust and privacy

Explain what is shared, with whom and why. Avoid exposing CVs, certificates, contact data or employer details without permission. Verification status must be grounded in an evidence record and distinguish community reputation from verified skill.

## Source boundary

The canonical flow document contains screen, workflow and traceability IDs. Validate all proposed flows against the live repository and implementation before declaring them built.

## Canonical screen and workflow specification

This is the current source for user journeys, screens, states and functional requirements. Keep approved flows current and concise; do not restate superseded drafts. A documented capability is a requirement, not proof of implementation.

Core journey: Learn → Practice → Prove → Verify → Connect → Get hired → Grow. Keep preferences, self-declared skills, assessment evidence, verified skills, certifications, employment evidence and community contribution distinct. Define prerequisites, user-visible states, privacy, permissions, failures and recovery for every workflow.

SCR-003 /join: prototype 18+; under-18 blocked; OPEN-20 legal signoff production blocker. DOB private, never recruiter-visible; no redundant age checkbox. Six-digit OTP, 10-minute expiry, max 5 prototype attempts, server cooldown/rate-limited resend; masked email, paste/autofill, resend/change email; changing email invalidates old challenge. Non-enumerating registration, duplicate prevention, honest states/recoverable data. After verification select Fresher/Experienced track (not RBAC). Provider/passkey only if configured. Desktop split/mobile form-first; labels, focus, keyboard/screen-reader, reduced motion, 200% zoom, 44px touch target; no full CV at signup.

SCR-004 /onboarding/personalise: progressive Role → Interests → Goals; skippable, back preserves. Role single-select incl. “Not sure yet”; interests recommended 1–5, goals 1–3. Preferences are not permissions or verified skills. Persist only on confirmed success; no false defaults; skip does not block community; support re-entry/edit.

SCR-005 Profile Readiness/Visibility: explain optional/required fields and actual audience preview; no arbitrary completeness or false recruiter-ready/verified status. Privacy controls, skip/edit, clear consequences; confirm actual permission/routes in repository.

Every capability requires purpose/decision status, roles/permissions, entry conditions, action-response, validation, loading/empty/success/error/disabled states, data lifecycle, notifications, navigation, abuse/edge cases, recovery, accessibility/responsive, acceptance tests and unresolved decisions. Prototype disposition Retain/Refine/Restrict/Remove. Shared quality: predictable navigation, clear labels, safe defaults, no false live/synced/verified/security/AI certainty, WCAG 2.2 AA, keyboard/screen-reader, reduced motion and performance. Verify against actual app repo.

## Historical source audit — v8.0 (28 November 2026; not current compliance evidence)

Audited the 24 Oct team documentation and component system; recovery-page package; 25 Nov discussion and handoffs; 26 Nov Approved Prototype Review Build including resources/identity, media/nested UX, component registry additions and asset manifests; visual identity packages; SCR-003 starter; 27 Nov current decisions; and v7.0 consolidated baseline. Earlier detailed requirements are retained where valid; superseded visual/decision language is not promoted.

### Component-backed flow completeness

The complete Component Ecosystem source is integrated in the Design System guide; screen behavior is owned here. Resource library/detail/reader/share/save/collection/moderation; signup/onboarding/profile/account/visibility; upload and processing; recording/media viewer; embedded-file preview and source details; and route/drawer/sheet parent-child flows must be specified as functional workflows, not static layouts.

Every screen/workflow states: user and goal; entry/prerequisites and role/permission; action → system response; validation; loading/empty/success/error/disabled/pending/retry; data lifecycle and visibility; notification; navigation and return behavior; abuse/edge cases; recovery; responsive/accessibility/reduced motion; acceptance evidence and unresolved owner decisions.

Nested behavior preserves URL/browser history, parent context, filters/query/selection, scroll and focus. Route-backed pages for substantial tasks; contextual drawers/sheets for focused work; inline expansion only for simple detail; mobile may use full-screen child flow. Avoid modal stacks/context loss.

### Evidence and identity states

Keep preferences, self-declared skills, assessment evidence, verified skills, certifications, employment evidence and community contribution distinct. A status or badge must have a real supporting record and correct audience permissions. Never expose CV, contact details, certificate, employer information or private DOB without product permission; profile readiness must not invent completeness or recruiter-ready claims. A documented screen is a requirement, not evidence it exists in the app.

## Design System Laws — workflow and screen acceptance

A flow is not accepted from a happy-path diagram or polished screenshot alone. For every journey and screen, record:

- User group, context, job-to-be-done, primary outcome and expected mental model.
- One clear primary action; progressive disclosure where complexity is real; no arbitrary option or step caps without evidence.
- Entry conditions, permissions, data dependencies, all branches, back/skip/edit/cancel behavior, interruption and recovery.
- Default, loading, empty, error, partial, offline, permission-denied, success and destructive states where applicable.
- Truthful progress and status; distinguish self-declared, assessed, verified, certified, employment and contribution evidence.
- Visible labels, keyboard and focus order, announcements, accessible names, contrast, target sizes, reduced motion, 320px reflow and 200% zoom.
- Content tone, error recovery, localisation/Indic/RTL expansion and privacy-safe display.
- Relevant components/tokens, any justified exception, source PRD/brief, Figma and implementation link.
- Success metric and post-launch validation; no manipulative urgency, shame, forced tours or coercive retention.

Review the experience against the Laws of UX in the uploaded playbook: proximity/common region/similarity, Hick and choice overload, cognitive load/chunking, mental models/Jakob, selective attention, Fitts, Doherty, goal-gradient/Zeigarnik used gently, peak-end, flow, aesthetic-usability validated by usability testing, active-user paradox (teach in context), Tesler, Occam and Pareto. Treat them as design lenses, not universal psychological guarantees.

A workflow decision that changes product policy, permissions, privacy or consequential user expectations remains owner-governed. Visual/layout refinements may be made under the 29 Nov design-system mandate.

## Git documentation reference

**Versioned reference:** `PacketPulse_Documentation/docs/user-flows.md`

Use this file for the committed, reviewable documentation snapshot and change history. This Notion page is the living working document; the Git file is a consolidated reference, not necessarily a verbatim export. Keep unique current decisions, evidence and traceability intact when reconciling the two. Changes in Notion do not sync to Git, and Git changes do not sync to Notion. For repository-wide authority and migration rules, consult `PacketPulse_Documentation/docs/README.md`.

## Git synchronization record — 30 November 2026

Committed canonical file: [PacketPulse_Documentation/docs/user-flows.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md)
Verified commit: [230630195ea1 — docs: consolidate PacketPulse 2.0 documentation](https://github.com/kartik-binzade/packetpulse-community-2.0/commit/230630195ea1d3ab8fb7c6e6c7780b6c9b190844)
Git blob SHA: `89b0ddce114c9a06a5daf8f81c3b59429445affa`.

Notion remains the living record for decisions, audit evidence and traceability; Git is the committed specification snapshot. Manual synchronization is required.