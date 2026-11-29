# PacketPulse 2.0 — Users, Screens & Page Flows

**Owner:** Product Owner / Product Design  
**Status:** Canonical workflow specification; implementation evidence pending  
**Reviewed:** 2026-11-30

## Authority and scope
This file owns user contexts, account/product journeys, screens/routes/windows, parent-child navigation, workflow behavior, edge cases and acceptance. Product policy belongs in [product.md](product.md); design-system rules in [design-system.md](design-system.md); delivery gates in [delivery.md](delivery.md); engineering controls in [engineering-quality.md](engineering-quality.md). The [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) owns current findings/evidence. A documented flow is not proof of implementation.

## 1. User contexts and core journey
Design for learners/freshers, experienced engineers, contributors/mentors, content owners, recruiters/employers, moderators and administrators according to task and permissions—not assumed dashboard or gamification needs.
Core loop: **Learn → Practice → Prove → Verify → Connect → Get hired → Grow**. Keep status truthful and user control intact.

## 2. Account journey
**Signup/verification:** specify eligibility, supported identity method, expiry/attempt/rate limits, duplicate and enumeration-safe behavior, resend/change identity, invalidation, all feedback states and recovery. DOB/private identifiers remain private and not recruiter-visible. Provider settings and legal/production gates require owner approval and implementation verification.
**Onboarding:** progressive, skippable role/interests/goals where approved; back preserves input; preferences are not permissions or verified skills; persist only on confirmed success; support re-entry/edit; skip should not unnecessarily block community.
**Profile/account:** explain optional/required fields and actual audience; no fabricated completeness/recruiter readiness. Provide privacy, visibility, security, recovery and access controls. Keep self-declared skills, assessment evidence, verified skills, certificates, employment evidence and community contribution distinct.

## 3. Screens, routes and nested windows
For each canonical screen/route/drawer/sheet/dialog/popup/inline expansion/mobile child flow record ID, parent-child relation, role, purpose, entry/exit, data/permission, primary action, states and component references.
- Route-backed page: substantial task or destination.
- Drawer/sheet: focused contextual work preserving parent.
- Dialog: bounded decision or necessary interruption; manage focus and close/Escape.
- Inline expansion: simple local detail.
- Mobile full-screen child: when space/task complexity warrants.
Avoid modal stacks and context loss. Preserve URL/history, parent state, filters/query, selection, scroll and focus.

## 4. Workflow contract
Every meaningful workflow specifies: user/task/outcome; entry/prerequisites/permissions/data; action→system response; validation and accessible feedback; data lifecycle/visibility/notification; back/skip/edit/cancel/interruption/recovery; navigation/state preservation; abuse/destructive safeguards; responsive/accessibility criteria; canonical components/tokens and justified exceptions; implementation links; acceptance evidence, metric and unresolved owner decisions.

## 5. Screen-wide edge-state contract
Assess each screen for: initial/loading/skeleton/progress; slow/timeout; empty/first-use/no-results; validation/server/partial error and retry; offline/poor connection/reconnect; permission denied/session expiry; unavailable/deleted resource; success/pending/processing/disabled/rate-limited; conflict/stale data; unsaved changes/interruption/recovery; destructive confirmation/undo where feasible; unsupported media/browser and fallback.
Implement applicable states and record why others do not apply. Never claim saved/verified/synced/complete/live before system evidence. Preserve user work safely and explain next steps.

## 6. Resource, media and community flows
Resource library/detail/reader, upload/processing, embed preview, recording/media viewer, save/share/collection, attribution, moderation, feedback and maintenance are functional workflows, not static layouts. Define source/access/audience/level/prerequisites/outcome/support/maintenance as applicable. Validate embed provider, responsive playback, captions/transcripts, keyboard, privacy and failure fallback. Community questions/answers/articles/groups/events/mentoring support discovery, contribution, moderation and knowledge reuse; reputation should reward usefulness, not raw activity. Link visual/component rules to [design-system.md](design-system.md).

## 7. Opportunity and recruiter journeys
Vacancies state source/employer and application route; include role, skills, experience, location, work mode, employment type and deadline when known; flag unknown/stale data. Keep human review and evidence clear; never promise placement or imply candidate certainty.
Recruiter access to CV, contact, certificates, employer data or personal information requires product-supported authorization and consent. Badges require appropriate evidence and policy.

## 8. Mobile-first and accessibility acceptance
Start every flow mobile-first, then scale. Validate touch, keyboard/focus, screen-reader announcements, reduced motion, WCAG 2.2 AA, 320px reflow, 200% zoom, localization and low-bandwidth recovery. System criteria live in [design-system.md](design-system.md); each flow records its own evidence and exceptions.

## 9. Acceptance boundary
Happy-path diagrams/screenshots are insufficient. Acceptance requires branches/states, truthful status, privacy-safe permissions, recovery, nested-context behavior, responsive/a11y validation and actual app evidence. Changes to product policy, privacy, permissions, security or consequential expectations require owner approval.
