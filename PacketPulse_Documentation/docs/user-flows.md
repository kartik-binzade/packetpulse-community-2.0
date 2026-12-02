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


## Owner-confirmed workflow additions — 2 December 2026

**Status:** Owner-confirmed workflow requirements. Detailed screen IDs, permission matrix, field-level access and acceptance tests remain to be specified. These workflows are product requirements, not implementation evidence.

### 1. Member registration, profile submission and approval

1. Visitor registers and verifies the email address.
2. Public registration creates a Member account only. The initial required fields are first name, last name, email, contact number (WhatsApp preferred), LinkedIn profile details and any additional role-specific required information. Resume/CV, location and other professional details may be collected during later profile completion or when required for a separately requested role.
3. User submits the profile for Community Admin review.
4. Account enters **Pending Approval**. The interface explains what remains restricted and how the user will be notified.
5. While pending, the user can read only content explicitly marked public: public blogs, public technical notes and public resources. Protected Member modules—including community participation, practice, assessments and recruitment features—remain inaccessible.
6. Community Admin reviews the application and chooses an appropriate outcome: approve, reject, request more information or apply a separate restriction/suspension decision. Community Admin may delegate the specific `member.approve` action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include this authority, and delegated Admins cannot sub-delegate it.
7. On approval, the system enables the approved Member modules according to role permissions and current module availability. Approval must not grant HR, Mentor / Instructor, Admin or SuperAdmin permissions automatically. Public registration never grants HR or Mentor / Instructor as an initial role.

Required application fields cannot be bypassed to gain protected access. Optional personalisation may remain editable or skippable, but skipping it does not bypass the approval gate. The pending-public-content rule supersedes any prior assumption that a Member may participate in community features before approval.

### 2. Account and role approval

- **RMP-02 — Resolved:** One account may hold multiple roles simultaneously under separate, scoped and auditable Community Admin-approved role grants, following the request, review, approval and revocation procedure below.
- Member applications are approved by Community Admin, who may delegate the specific `member.approve` action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include Member-approval authority; delegated Admins cannot sub-delegate it.
- HR / Recruiter and Admin applications require Community Admin approval.
- HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR recruitment modules remain unavailable until approval.
- HR review includes the relevant individual and organisation details. Approval records the HR role and exact recruitment module scope granted.
- Admin review records the operational role and delegated modules/data scope.
- Mentor / Instructor and Volunteer / Moderator permissions must be explicitly assigned; no elevated permissions are inferred from a Member account or title alone. Mentor / Instructor is not an initial registration option. A Member with more than two years of experience may request it, or Community Admin may assign it proactively. Community Admin approves the role and explicit learner/session scope.
- One account may hold multiple approved roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required.
- The user requests an additional role from the authenticated account. The request identifies the role, purpose and required role-specific eligibility/organisation details, and enters Pending status.
- Community Admin reviews and approves or rejects each additional role request. A role becomes active only after approval; pending/rejected requests do not change existing permissions. The approved grant records its module/action permissions, record/data scope, approver, decision time and any review/expiry condition.
- Effective access is derived from active, explicitly approved role grants and separately delegated permissions. Combining roles does not widen individual record scopes or override explicit denials, privacy rules or consent requirements.
- Users may request removal of an additional role; Community Admin may revoke a grant. Requests, decisions, scope changes and revocations are audit logged. Member-approval delegation does not by itself delegate authority to assign roles.
- Mentor and Instructor are one combined role, **Mentor / Instructor**; there is no separate Instructor / Content Owner role.
- The account state and module permissions must be separate: an approved account does not imply access to every module.

### 3. Content ownership and mandatory approval workflow

**RMP-08 — Resolved:** Every content publication, removal and modification requires prior, recorded Community Admin approval.

1. Admins are content owners only within explicitly assigned content scopes. Community Admin is the global content owner and mandatory approval authority. There is no separate Instructor / Content Owner role; Mentor / Instructor is one combined mentoring-and-instruction role, not a content-owner role.
2. A permitted contributor or content owner may create a new draft. The new item remains unpublished until Community Admin approves publication.
3. Before any existing content is modified, the owner/contributor submits a change request identifying the item, proposed version/diff, exact fields, rationale and scope. No change is applied while the request is pending.
4. Before content is removed, unpublishing, archiving, deleting or withdrawing the item, the owner submits a removal request with a reason. No removal is applied until approval.
5. The gate applies to all content items across modules, including blogs, articles, technical notes, resources, courses, learning materials, labs, community posts, answers, comments, events and job-description content. Modification includes changes to content itself or its descriptive/presentation fields, including text, media, attachments, title, descriptive metadata, tags, links, audience or visibility. Publishing, unpublishing, archiving, deleting and withdrawing are approval-gated content actions. Separate vacancy workflow metadata—such as a JD deadline or its fulfilled, paused, closed, cancelled or expired state—is not a content modification when it does not change JD text/content or publish/unpublish/remove the JD; HR may manage those lifecycle fields within its approved recruitment scope.
6. Community Admin reviews the request and explicitly approves or rejects it, or exercises the approval authority through a specifically delegated Admin. The Community Admin may delegate `content.approve` to up to two normal Admins for explicit content/module/record scopes; delegations are revocable and auditable and do not turn those users into Community Admins. Only a distinct approver may approve: no requester may approve their own request. If no independent authorised approver is available, the request stays pending. Only an approval recorded as `content.approve` authorises execution; content ownership, ordinary Admin status or a publisher label does not bypass the gate.
7. Preserve version history and record requester, affected item/version, proposed change, rationale, Community Admin approver, decision, timestamp and execution outcome. Notify the requester and keep the previous content intact after rejection.
8. A requester may not approve their own request. The Community Admin may delegate `content.approve` to up to two scoped normal Admins; if the Community Admin is the requester, a different delegated Admin must approve. Without a distinct authorised approver, the request remains pending and no content action is executed. **RMP-14 — Resolved.**

### HR profile registration and approval

1. HR applicants enter through a separate isolated URL that is not linked or directly exposed on the public website.
2. The applicant supplies the common identity/contact/LinkedIn fields and the relevant HR/organisation-specific information. Any additional HR-specific fields are determined by the application requirements.
3. The submission enters a pending HR-review state and is visible to Community Admin. It does not grant access to recruitment modules.
4. Community Admin reviews the profile, may forward it for internal review where needed, and approves or rejects the HR profile and its scoped recruitment-role grant.
5. Only after approval does the HR user receive the specifically granted recruitment modules and organisation-scoped permissions.

### 4. HR vacancy workflow

1. Approved HR user opens recruitment/JD management.
2. HR pastes or enters raw JD text.
3. PacketPulse extracts and auto-formats the text into structured JD fields. Unknown or missing details remain blank/flagged; the system must not invent requirements.
4. HR reviews, edits and confirms the structured content.
5. The system validates that the vacancy is within the approved IT recruitment scope. Software/application-development vacancies are not publishable.
6. HR submits the structured JD for Community Admin approval. The JD remains unpublished until approval is recorded.
7. After approval, the JD may be published and shared externally through WhatsApp or other social channels using its canonical PacketPulse URL.
8. HR may request a change to published JD content or removal. Community Admin approval is required before the content change or removal takes effect. HR separately manages deadline and operational vacancy lifecycle metadata (fulfilment, pause, closure, cancellation and expiry) within its approved scope; these metadata updates do not change JD content or publish/unpublish/remove the JD.
9. If the requirement is fulfilled, withdrawn, paused or expired, HR updates the vacancy's operational status and preserves the status history without bypassing Community Admin approval for any JD content or publication/removal action.
10. If the requirement returns, HR may request reopening/republishing with revised requirements. Community Admin must approve revised JD content and publication; preserve the previous JD version and history.

### 5. Candidate discovery and profile access

- HR searches only after the HR account and relevant candidate-search permission are approved.
- Filters include role, technology, vendor/platform, experience range, current/preferred location, certifications and assessment outcomes.
- HR can filter for candidates who passed all specified required-skill assessments, where assessment criteria and evidence support that condition.
- Search results must distinguish self-declared skills from assessment evidence and verified skills.
- Profile and resume access is restricted to eligible Members whose recruiter visibility/consent and access settings permit the specific disclosure. Contact information is not automatically exposed.
- Candidate views and sensitive profile access should be traceable.

### 6. Community Admin contact

- A public-facing location on PacketPulse identifies the Community Admin role/identity so users can see who holds that responsibility.
- Users can send an in-platform message for requests or feedback. The sender must be authenticated; message submission, delivery and failure states must be clear.
- Also display the official contact email: **packetpulse@outlook.com**.
- Public identification must not reveal private personal contact details. Messaging needs spam/abuse safeguards and a reviewable operational inbox.

### 7. Community Operations Centre

Community Admin has access to a dedicated operational workspace for internal team and community work. Its workflows cover internal contacts/team records, resources, content planning and scheduling, sessions/events, finance, internal notes/meeting records, blogs and other content operations, and internal tasks/coordination.

Community Admin can delegate access to selected Admins by module and record scope. Delegated Admins must not gain global SuperAdmin access. Internal operational information is private by default; finance and personal/contact records require particularly restrictive access.

### 8. SuperAdmin control, analytics and exports

- Community Admin can manage users, roles, module/feature availability, content, analytics and Community Operations Centre access across the platform.
- Admins can view user-activity analytics within their authorised scope, including lists of most active users.
- Activity measures should show meaningful usage and contributions, not just raw clicks or post counts.
- Authorised administrators can export an individual record or a filtered batch, including available detail fields within their permission scope.
- Exports must identify the requester, time, filters/records and data categories exported. Sensitive export access must be permission-controlled and auditable.

### 9. Cross-workflow acceptance requirements

Every approval, recruiter, operational and administrative workflow must define entry conditions, role/module permissions, data visibility, validation, loading/empty/success/error states, notification, cancellation/recovery, audit history and responsive/accessibility behaviour. Never show an account as approved, a skill as verified, a JD as fulfilled, a message as delivered or an export as complete until the relevant system action confirms it.

**Follow-on specification:** Map every workflow to screen/route IDs, data fields, state transitions, approval events, audit events and acceptance tests. The Role × Module × Permission matrix defines the canonical access scope and owner decisions.

## Role × Module × Permission matrix

The canonical role, module, action and data-scope specification is maintained in [`governance/role-module-permission-matrix.md`](../governance/role-module-permission-matrix.md). This matrix defines default entitlements, account-state access gates, field-level data boundaries, delegated Admin scope, Community Admin authority and open owner decisions. Use it together with this workflow specification; do not duplicate the matrix here. It is a requirements document, not implementation evidence.
