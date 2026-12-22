<!-- Notion snapshot | source_id: 424520a4-e113-8182-8dea-e2b0206e838c | source_url: https://app.notion.com/p/424520a4e11381828deae2b0206e838c?pvs=204 | last_edited: 2026-12-22T06:26:49.207Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/424520a4e11381828deae2b0206e838c as of 2026-12-22T06:26:49.207Z:
<page url="https://app.notion.com/p/424520a4e11381828deae2b0206e838c" icon="🧭">
<ancestor-path>
<parent-data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0" name="PacketPulse — Document Hub"/>
<ancestor-2-database url="https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a" title=""/>
</ancestor-path>
<properties>
{"Category":["Strategy doc"],"Created by":"user://2a8d872b-594c-811d-b559-00022e65742c","Created time":"2026-11-26T07:51:11.044Z","Doc name":"PacketPulse 2.0 — Users, Screens & Page Flows","Last edited by":"user://2a8d872b-594c-811d-b559-00022e65742c","Last updated time":"2026-12-22T06:26:49.207Z","Status":"Active","url":"https://app.notion.com/p/424520a4e11381828deae2b0206e838c"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"🧭"}</iconMetadata>
<content>
<b>Document control:</b> Owner: Product Owner / Product Design \| Status: Living canonical; workflow audit in progress \| Last reviewed: 2026-12-21

<callout icon="⚖️" color="purple_bg">
<b>Binding design-system authority — 29 November 2026</b>

The owner has directed full implementation of the uploaded Design System Laws across PacketPulse, including re-opening and changing earlier approved directions where the Laws or evidence require it. The Laws and full-audit record now supersede conflicting legacy guidance in this page. Prior decisions remain historical; they are not exemptions.

Audit and remediation cover palette/color roles, tokens, typography, logo and assets, foundations, components/APIs/states, patterns, accessibility, responsive behavior, workflows/screens, design-specification/token/code/rendered-UI alignment, documentation, governance and metrics. Do not call an item complete without direct evidence and validation.

Current audit record: [PacketPulse — Design System Laws Adoption & Full Audit](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7)
</callout>

> <b>Canonical page status:</b> Living Users, Screens & Page Flows guide. The audited v8.0 full-length Markdown release and crosswalk provide the companion export; this page records current journeys and workflow contracts.

# Users, Screens and Page Flows

## Product domain and audience

PacketPulse serves learners and working professionals in network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. The journeys cover structured learning, hands-on practice, assessments and skill evidence, technical knowledge exchange, mentoring and professional identity, and governed IT career opportunities. The Product Guide owns the canonical product definition; this page owns user groups, screens, journeys and workflow contracts.

## User groups

- Public visitors and Pending Members: discover public-safe pages, blogs, notes, resources and job descriptions; these are audience/access states, not RBAC roles.
- Fresher / learner Members: learn, practise and prepare for a first technical role.
- Experienced Professional Members: demonstrate technical depth, grow and discover relevant opportunities.
- Knowledge contributors: Approved Members may contribute useful technical knowledge; contribution is not a separate account role.
- Mentor / Instructor: one combined, designated role for mentoring and instruction; it is not a separate Instructor/content-owner role.
- Volunteers: perform only individually assigned, scoped community/moderation duties; there is no separate Moderator role.
- HR / Recruiters / Employers: use separately approved, isolated HR access for the permitted IT-recruitment workflows.
- Admins: operate only within Community Admin-delegated module, action and data scope.
- Community Admin / SuperAdmin: hold the platform's governing and operational authority under the approved role model.

Freshers and Experienced Professionals are Member categories, not separate RBAC roles. Volunteer moderation is a scoped assignment, not unrestricted moderator access.

## Supporting UX working references

- [Phase 1 Working Specification — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/creative-direction/phase-1-working-specification.md) — screen-level working UX specification.
- [Illustration & Artifact Ideas Review — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/creative-direction/illustration-artifact-ideas-review.md) — proposal and prioritisation reference for potential visual artifacts.

These are supplementary working references. They do not replace or override this page's canonical flow requirements, the Product Guide, active Design System Laws or applicable RMPs; they are not evidence of implementation.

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

SCR-003 /join: prototype 18+; under-18 blocked; OPEN-20 legal signoff production blocker. DOB private, never recruiter-visible; no redundant age checkbox. Separate six-digit OTP challenges for email and primary phone; require both to pass before registration submission. Keep the documented prototype controls for both challenges (10-minute expiry, max 5 prototype attempts, server cooldown and rate-limited resend); production limits and delivery-provider settings require validation before launch. Validate email syntax and receiving-domain configuration; block known disposable/temporary email domains through a maintained list across all registration entry points, including the isolated HR route. Accept legitimate personal and work email addresses; do not require a corporate mailbox. Mask email and phone; support paste/autofill, resend and change for each; changing either contact invalidates its existing challenge. Non-enumerating registration, duplicate prevention, honest states/recoverable data. Public /join creates a Member account only; HR and Mentor / Instructor are not initial registration choices. After both OTPs are verified, select Fresher/Experienced Member track (not RBAC). HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. Provider/passkey only if configured. Desktop split/mobile form-first; labels, focus, keyboard/screen-reader, reduced motion, responsive behavior at supported screen widths, applicable WCAG text-resizing, 44px touch target; no separate full-page 200% browser-zoom checkpoint and no full CV at signup.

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
- Visible labels, keyboard and focus order, announcements, accessible names, contrast, target sizes, reduced motion, responsive reflow at 320 CSS pixels and applicable WCAG text-resizing. No separate full-page 200% browser-zoom checkpoint is required.
- Content tone, error recovery, localisation/Indic/RTL expansion and privacy-safe display.
- Relevant components/tokens, any justified exception, source PRD/brief, design specification and implementation link.
- Success metric and post-launch validation; no manipulative urgency, shame, forced tours or coercive retention.

Review the experience against the Laws of UX in the uploaded playbook: proximity/common region/similarity, Hick and choice overload, cognitive load/chunking, mental models/Jakob, selective attention, Fitts, Doherty, goal-gradient/Zeigarnik used gently, peak-end, flow, aesthetic-usability validated by usability testing, active-user paradox (teach in context), Tesler, Occam and Pareto. Treat them as design lenses, not universal psychological guarantees.

A workflow decision that changes product policy, permissions, privacy or consequential user expectations remains owner-governed. Visual/layout refinements may be made under the 29 Nov design-system mandate.

## Git documentation reference

<b>Current versioned source:</b> [Users, Screens & Page Flows — current main specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md).

The Git file is the current versioned workflow specification. This Notion page remains the live collaborative record for owner decisions, unique workflow context and traceability. GitHub and Notion do not synchronize automatically; reconcile both deliberately when shared requirements change. Keep detailed Member registration and field-level rules in the dedicated [RMP-09 Notion source](https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381) and [Git specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md), rather than creating competing copies. For repository-wide authority and source ownership, use the [Git documentation map](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/README.md).

## Historical Git synchronization record — 30 November 2026 (provenance only; not current sync status)

Committed canonical file: [PacketPulse\_Documentation/docs/user-flows.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md)<br />Verified commit: [230630195ea1 — docs: consolidate PacketPulse 2.0 documentation](https://github.com/kartik-binzade/packetpulse-community-2.0/commit/230630195ea1d3ab8fb7c6e6c7780b6c9b190844)<br />Git blob SHA: <code>89b0ddce114c9a06a5daf8f81c3b59429445affa</code>.

Notion remains the living record for decisions, audit evidence and traceability; Git is the committed specification snapshot. Manual synchronization is required.

## Owner-confirmed workflow additions — 2 December 2026

<b>Status:</b> Owner-confirmed workflow requirements. Detailed screen IDs, permission matrix, field-level access and acceptance tests remain to be specified. These workflows are product requirements, not implementation evidence.

### 1. Member registration, profile submission and approval — RMP-09

This flow has two required stages. The complete field labels, stable identifiers, input types, required/conditional flags and field rules are defined only in the single-source <mention url="https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381">PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery</mention> specification and its [versioned GitHub source](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md).

<b>Stage 1 — Initial Account Registration</b>

1. Public Member registration collects First Name (<code>first_name</code>), Last Name (<code>last_name</code>), Email Address (<code>email</code>), Primary Contact Number (<code>primary_phone</code>), LinkedIn Profile URL (<code>linkedin_url</code>), Password (<code>password</code>) and Confirm Password (<code>confirm_password</code>).
2. LinkedIn Profile URL is mandatory for both Fresher and Experienced Professional. WhatsApp is preferred for the primary contact number; a corporate email is not mandatory.
3. Validate email syntax, receiving-domain configuration and known disposable/temporary domains before OTP. Apply these controls to every registration route, including the isolated HR application route.
4. Send separate Email Verification Code (<code>email_otp</code>) and Phone Verification Code (<code>phone_otp</code>) challenges. Both must succeed before registration can proceed. OTP confirms control of the email/phone channel, not legal identity or professional history. Do not store OTP values as profile fields.

<b>Stage 2 — Professional Profile Completion</b>

5. After Stage 1 succeeds, the Member completes the required professional profile. Required fields are Professional Category (<code>professional_category</code>: Fresher or Experienced Professional), Total Professional Experience (Years) (<code>professional_experience_years</code>), Education and Qualifications (<code>education_qualifications</code>), Technical Skills (<code>technical_skills</code>), Areas of Interest (<code>areas_of_interest</code>) and Current Location (<code>current_location</code>).
6. Experienced Professionals must also provide Current / Most Recent Designation (<code>current_or_most_recent_designation</code>) and Current / Most Recent Organization (<code>current_or_most_recent_organization</code>). A temporary employment gap does not change the category; the most recent professional details are used. A Fresher may have internships, academic projects, labs, self-learning or certifications, but these do not count towards professional work experience. Academic / college projects and internships are not separate profile fields; HR may assess them from the mandatory resume.
7. Work Preferences, Courses & Institute Training and Official Professional Certifications are optional repeatable sections. The required details for each added training or certification record are defined in the canonical RMP-09 specification. Resume/CV upload is mandatory for Member profile submission; parsing remains optional and is not verification.
8. Resume exception: a resume is not required for HR applications and is optional for Admin profiles. Mentor / Instructor and Volunteer role requests use the shared Member resume already required at Member profile completion.
9. The Member submits the completed profile. The account enters <b>Pending Approval</b>; the interface explains remaining restrictions and how the Member will be notified. Required fields cannot be bypassed to obtain protected access.

<b>Review and approval</b>

9. An assigned Admin reviews all submitted profile details for completeness and consistency and checks professional claims against LinkedIn where corresponding information is visible. Record the profile URL, reviewer, timestamp, review outcome and notes. If the LinkedIn profile is inaccessible, private, incomplete or materially inconsistent, request clarification or alternative evidence. Information not visible on LinkedIn remains Member-provided unless separately corroborated.
10. Community Admin, or an Admin with the explicit scoped <code>member.approve</code> grant, records the Member approval decision. General Admin status does not include this authority; a delegated Admin cannot sub-delegate it.
11. Only after approval does the system enable the Member modules permitted by account state and role. Approval does not automatically grant HR, Mentor / Instructor, Volunteer, Admin or Community Admin permissions. Pending Members may access only explicitly public content; protected Member modules and JD application remain restricted.

### Login and password recovery — RMP-09

<b>Login</b>

1. The Member enters Email Address (<code>email</code>) and Password (<code>password</code>).
2. Successful authentication creates a signed-in session only. It does not change Pending Approval to Approved or bypass role/module permissions.
3. Use generic authentication failure feedback so the interface does not reveal whether an email address has an account.

<b>Forgot Password — non-Community-Admin accounts</b>

1. A non-Community-Admin user selects <b>Forgot Password</b> and chooses Recovery Method (<code>recovery_method</code>): Email OTP (<code>email_otp</code>) or Phone OTP (<code>phone_otp</code>).
2. Send the code only to the account's registered, already verified email or primary phone. The user enters Recovery Verification Code (<code>recovery_otp</code>).
3. After successful verification, the user sets New Password (<code>new_password</code>) and Confirm New Password (<code>confirm_new_password</code>).
4. Apply the owner-confirmed OTP thresholds and password policy in the canonical RMP-09 specification. OTPs expire, are single-use and have bounded attempt/resend limits and rate controls. Use generic responses that do not reveal account existence. Developer implementation and security-test evidence remain pending.

<b>MFA-only-loss recovery — Member with an existing registered contact (owner-confirmed 8 December 2026)</b>

This applies when a Member has lost all registered MFA authenticators but can still access at least one existing registered, verified email or primary phone number.

1. Require the Member to authenticate with the registered email address and current password.
2. Send a fresh, purpose-specific six-digit OTP to one of the existing registered, verified contact channels. Apply the owner-confirmed OTP controls in the canonical RMP-09 specification. Do not send the code to an arbitrary new/user-entered destination.
3. Require both the registered password and OTP to succeed. OTP alone is not sufficient and is not a substitute for MFA during ordinary sign-in. This recovery flow does not reset or change the password.
4. After successful verification, revoke all registered MFA authenticators and invalidate all existing authenticated sessions. Notify the Member through existing registered channel(s) where delivery is available. Any restricted handoff used to complete replacement-factor enrollment must permit only MFA enrollment, not protected access.
5. Require the Member to enroll and successfully verify a new MFA authenticator before protected access is restored. Apply the MFA requirement for all active roles, including the strongest requirement for multi-role accounts.
6. Audit the request, password and OTP verification outcomes, destination reference, factor/session revocations, new-factor enrollment and completion result. Never log passwords, OTP values or authenticator secrets.

This policy is Member-specific; it does not extend to HR/Admin accounts or change Community Admin recovery under RMP-03. If no existing registered, verified contact channel remains accessible, use the separate combined-loss assisted-recovery process below. If the Member cannot authenticate with the registered password, this self-service path is unavailable; OTP-only recovery is prohibited and any alternative route requires a separate owner decision.

<b>Assisted recovery — Member combined-loss case (owner-confirmed 7 December 2026)</b>

This applies when a Member cannot access both registered, verified recovery channels and has lost all registered MFA authenticators.

1. Ordinary self-service recovery is unavailable. The Member may open an assisted recovery request using an account identifier and an alternative reachable email address or phone number for case communications only; the new contact is not proof of identity and is not immediately accepted as a recovery destination.
2. Independently verify account ownership against existing account records. A Member-provided resume, LinkedIn profile or possession of the new contact channel alone is not conclusive evidence.
3. Community Admin approval is required after independent verification and before changing recovery contacts, credentials or MFA enrollment. Ordinary Admins, Volunteers and developers cannot independently approve or bypass this control.
4. After approval, separately verify each replacement email address and/or phone number with the owner-confirmed OTP controls before it becomes a recovery destination. OTP proves control of the new channel, not identity.
5. Revoke existing sessions and MFA authenticators that the Member cannot access or that are suspected compromised. Require fresh MFA enrollment appropriate to all active roles before protected access is restored. Do not allow contact or password recovery to bypass mandatory MFA.
6. Audit the request, verification outcome, reviewer and CA approval, contact changes, session/factor revocations, MFA re-enrollment and final outcome. Never log passwords, OTP values or authenticator secrets.

The developer must propose the acceptable evidence standard, verification/review method, anti-fraud safeguards, secure evidence handling and acceptance tests. This Member-specific approval does not extend to HR/Admin recovery and does not change the RMP-03 Community Admin process. The Member-only MFA-only-loss recovery process for this case is now owner-confirmed above. It does not extend to HR/Admin accounts or change the RMP-03 Community Admin recovery process.

<b>Community Admin exception</b>

Community Admin accounts are excluded from ordinary self-service email/phone recovery. Emergency CA recovery follows the RMP-03 two-of-three founder authorization process, with independent authentication using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. MFA does not replace the requirement for two different founders to approve. See the dedicated RMP-03 specification.

### 2. Account and role approval

- <b>RMP-02 — Resolved:</b> One account may hold multiple roles simultaneously under separate, scoped and auditable Community Admin-approved role grants, following the request, review, approval and revocation procedure below.
- Member applications are approved by Community Admin, who may delegate the specific <code>member.approve</code> action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include Member-approval authority; delegated Admins cannot sub-delegate it.
- HR / Recruiter and Admin applications require Community Admin approval. HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR access to recruitment modules remains pending until approval. HR review follows the owner-approved field contract in the <b>HR profile registration and approval</b> workflow below; approval records the HR role, organisation context and exact recruitment module scope. Admin approval records separately delegated modules, actions and data scope. Only an Approved Member may be nominated for Admin or submit a request, and the Member must remain Approved when the CA activates the appointment. Both routes stay Pending until CA review; neither grants access. The minimal Member request form requires Requested Responsibility Group(s) (multi-select from the five groups) and Reason / Proposed Contribution (short free text). A CA nomination records the same groups and brief rationale internally without requiring a Member self-request. The CA alone approves/rejects and creates the final scoped grant; group selection is not a grant. No more than 10 normal Admin appointments may be active at one time; the Community Admin role is separate.
- Mentor / Instructor and Volunteer grants require explicit Community Admin approval and defined scope. Mentor and Instructor are one combined role; there is no separate Instructor / Content Owner role. Mentor / Instructor is not an initial registration option. For a Member-initiated request, more than two years of relevant professional experience is the normal guideline; the request uses the approved Member profile and LinkedIn/professional experience details. The Community Admin may also proactively nominate or designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; this CA-initiated route is not restricted by the two-year guideline. The CA makes the final appointment decision and approves explicit learner/session scope. For Volunteer, only an Approved Member who has been in Approved status for at least 24 hours may request or be nominated. Measure this period from the Member profile approval timestamp, not account creation; it applies to both Member-initiated requests and CA nominations. The candidate should demonstrate constructive participation, good conduct, reliability and willingness to help. Community Admin makes the final decision and grants an initial limited volunteer scope.
- One account may hold multiple approved roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required.
- A user requests an additional role through the authenticated account, or a candidate is nominated. The request/nomination identifies the role, purpose, role-specific eligibility information and requested scope, then enters Pending status. Only an Approved Member may request or be nominated for Volunteer.
- Community Admin reviews and approves or rejects each additional role request or nomination. For Volunteer, the review considers constructive participation, good conduct, reliability and willingness to help. The 24-hour eligibility period is measured from the Member profile approval timestamp, not account creation, and applies to both Member-initiated requests and CA nominations. Initial approval grants limited volunteer duties only, within a defined scope. A role becomes active only after approval; pending or rejected requests do not change existing active roles or permissions. The grant records module/action permissions, record/data scope, approver, decision time and any review/expiry condition.
- Effective access is calculated from active, explicitly approved grants and separately delegated permissions. Combining roles does not widen record scope or override explicit denials, privacy rules or consent requirements.
- Users may request removal of an additional role; Community Admin may revoke a grant. Requests, decisions, scope changes and revocations are audit logged. Member-approval delegation does not itself delegate authority to assign additional roles.
- Account state and module permissions remain separate: approval of the account or one role does not imply access to every module or other roles.

For Volunteer, moderation permissions activate only after onboarding, confidentiality acknowledgement and explicit CA assignment of individual actions and community spaces. Permitted actions may include report review, hiding/restoring recoverable content and locking/unlocking discussions within assigned spaces. Volunteers cannot permanently delete content or suspend, deactivate, restrict or change Member accounts or roles. A Volunteer challenging or seeking to reverse another Volunteer's moderation action must notify the CA and obtain approval before the action changes. Volunteers have no hierarchy; serious incidents are escalated to the CA. See <mention url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance</mention> for the complete approved policy.

### 2.1 Volunteer appointment, moderation and review workflows

1. A Member may request Volunteer appointment, or a CA may nominate a Member, only after at least 24 hours have elapsed since the Member profile approval timestamp. The period starts at profile approval, not account creation. The Member must still be in Approved status; pending, rejected, suspended or deactivated Members are not eligible.
2. The CA considers constructive participation, conduct, reliability, willingness to help and ability to follow community guidance, then approves or rejects the appointment.
3. Before moderation access, the Volunteer accepts responsibilities and community guidelines, acknowledges confidentiality, completes orientation and receives individually assigned actions and community spaces from the CA. Appointment alone does not grant moderation access.
4. The backend enforces each action and assigned space. Where explicitly granted, Volunteers may review reports, hide/restore recoverable content and lock/unlock discussions. Hiding content requires a reason. Permanent deletion and Member-account sanctions are not Volunteer permissions.
5. A Volunteer who wants to challenge, reverse or modify another Volunteer's moderation action notifies the CA. CA approval is mandatory before the action changes. The original action, challenge, CA decision, reason and timestamps are recorded.
6. Initial review is due 15 days after appointment; subsequent reviews recur every 90 days. Additional reviews may be initiated by the CA. Automatic reminders and upcoming/due/overdue visibility are required.
7. The appointment has no fixed expiry. Resignation is notified to the CA by WhatsApp or email; no mandatory notice period applies. On resignation/revocation, Volunteer permissions and assigned-space access are revoked.
8. The CA may suspend some/all permissions, modify duties, reinstate permissions after review or revoke the appointment. Preserve audit history; Volunteer revocation does not automatically revoke Approved Member status.

#### Volunteer request / nomination form

For a Member-initiated request, use a short, flexible form. The form must not be offered to pending, rejected, suspended or deactivated accounts. The two required prompts are:

- <b>Areas Where I Can Help</b> — allow multiple selections, free text and custom values. Example areas may include Member support, onboarding assistance, community engagement, report review, moderation support, events or resource coordination; the examples are not a closed taxonomy.
- <b>Motivation and Proposed Contribution</b> — a short free-text response describing how the Member would like to contribute.

Optional prompts may include previous volunteering or community-support experience, preferred community spaces or activities, previous moderation experience, availability or preferred time commitment, languages and additional notes. Keep optional prompts adaptable; do not turn examples into mandatory fields or rigid eligibility checks.

Reuse the Member's existing approved profile information and resume where relevant. Do not ask again for identity/contact details, LinkedIn information or a resume already held in the Member profile. A CA nomination may be recorded through the same flexible intake when useful; it does not require the Member to submit a self-request form. The CA may request clarification where needed.

The request or nomination is for review only. It does not grant Volunteer status or moderation access. The CA makes the final appointment decision. Existing onboarding, confidentiality acknowledgement, orientation and explicit action/community-space grant requirements remain mandatory before moderation permissions activate.

### 2.2 Mentor / Instructor request and designation workflow

1. Mentor / Instructor is a separate role, not an initial registration choice. A Member-initiated request is available only after the Member's profile has been successfully reviewed and approved. More than two years of relevant professional experience is the normal guideline for a Member-initiated request; it is not a rigid form-validation threshold and the CA makes the final decision.
2. Keep the request form concise and flexible. The two core prompts are <b>Mentoring / Instruction Areas</b> (required; allow multiple areas, free text and custom values) and <b>Proposed Contribution / Motivation</b> (required; short free-text response). Reuse relevant information already present in the approved Member profile, including LinkedIn, professional experience, technical skills, education, certifications and the shared resume; do not request duplicate identity details or another resume upload.
3. Optional prompts may include relevant teaching or mentoring experience, preferred contribution type (for example individual or group mentoring, technical sessions or workshops), intended learner levels, languages, delivery mode, availability or preferred frequency, a sample session outline or teaching portfolio, and additional notes. These are adaptable prompts, not a closed or exhaustive checklist. The CA may request clarification or additional information where useful and proportionate to the proposed scope.
4. <b>CA-initiated designation:</b> the Community Admin may proactively nominate or designate any Member whose professional profile has successfully completed review and approval and whom the CA personally knows. This is a discretionary appointment route and is not limited by the more-than-two-years guideline used for Member-initiated requests. A separate Member application form is not a prerequisite for this route.
5. In either route, the Community Admin makes the final appointment decision. The CA may approve, reject or request clarification, then records the decision and assigns an explicit scope covering the relevant learner groups, mentoring/instruction areas, sessions and permitted actions. A request or nomination alone grants no access.
6. Mentor / Instructor status does not grant content ownership or permission to create or publish managed Courses, Learning Resources or Blogs. Those actions remain restricted to the Community Admin or an Admin with the applicable explicit content-management grant.

### 2.3 Community Admin governance and emergency recovery

- Maximum five active CAs; initially one: [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com).
- Founder identities: [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com), [packetpulse25@gmail.com](mailto:packetpulse25@gmail.com) and [packetpulse@outlook.com](mailto:packetpulse@outlook.com). The three identities are controlled by three different people; the allowlist does not automatically create three CA accounts.
- Additional CA candidates must be Approved Members who already hold Volunteer status and have completed onboarding. CA appointment/removal requires authorization by another CA; the initial one-CA bootstrap exception allows the first CA to authorize appointment of the second CA.
- At least one CA must remain active. A CA resigning notifies the other CAs by WhatsApp or email and arranges handover. A sole CA must appoint an eligible replacement before resignation takes effect.
- Emergency recovery is used only when an actual access/continuity issue occurs. Two of the three founder identities must authorize independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. The two approvals must come from different people; email inbox access alone is insufficient. All recovery attempts, approvals and actions are logged. Ordinary Admins, Volunteers and developers cannot independently authorize recovery.

See <mention url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance</mention> for the complete approved specification.

### 3. Content ownership and delegated content management

<b>RMP-08 — Resolved (revised):</b> Community Admin is the global content owner and may perform any platform content-management action directly, without approval from anyone. Admins may own and manage content within the scopes and actions initially delegated by Community Admin.

1. There is no separate Instructor / Content Owner role; Mentor / Instructor is one combined mentoring-and-instruction role, not a content-owner role. Admins are content owners only within their explicitly delegated content scope.
2. Community Admin may initially delegate selected content-management actions to up to 10 normal Admins. Each grant specifies the content types/modules, spaces or records and permitted actions, such as create, edit, publish, unpublish, archive or remove. Managed content types include Courses, Learning Resources and Blogs, which may be scoped separately. The grant is explicit, revocable by Community Admin and auditable.
3. Once an Admin has a grant for a particular action and scope, the Admin may perform that operation without case-by-case Community Admin approval. This is pre-delegated authority, not a per-item approval workflow. The Admin remains a normal Admin and gains no global or Community Admin authority.
4. Admins may only perform actions and manage records included in their active grant. Actions outside the grant are referred to Community Admin or require a separate grant. Only Community Admin may create, change, scope or revoke Admin permission grants. Normal Admins cannot change their own grants, alter another Admin's permissions or sub-delegate.
5. Community Admin may directly create, edit, publish, unpublish, archive, withdraw or remove any content without an approval dependency.
6. For managed community content assets—including Courses, Learning Resources and Blogs—only Community Admin or a normal Admin with the relevant explicit, active content-management grant may create or publish the content. Members, HR users, Mentors / Instructors, Volunteers / Moderators and other contributors may submit content or change requests where their role permits; contribution permission does not itself grant content-management or publication authority. This rule does not itself change the separate permissions for ordinary Q&A, discussion and community participation. If the contributor has no applicable grant, Community Admin or an authorised Admin performs the management action.
7. Modification includes changes to body text, media, attachments, title, descriptive metadata, tags, links, audience and visibility. Publishing, unpublishing, archiving, deleting and withdrawing are distinct actions and must be included in a grant where an Admin is expected to perform them.
8. Record actor, action, affected item/version, scope, timestamp and execution result. Preserve version history where applicable. Audit history provides traceability; it is not an approval gate.
9. <b>RMP-14 — Resolved (revised):</b> Community Admin never needs anyone's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to 10 normal Admins; once granted, they perform included operations without case-by-case Community Admin approval.

### HR profile registration and approval

1. HR applicants enter through a separate isolated URL that is not linked or directly exposed on the public website.
2. The applicant supplies the common identity/contact/LinkedIn fields through the common registration controls on the isolated HR route, then completes the HR-specific request fields below. Do not duplicate common identity/contact fields in the HR-specific section. The following HR field set was owner-approved on 6 December 2026.
   <p>
   <b>Required HR-specific fields</b>
   </p>

   - Organisation / Employer Name.
   - Organisation Website.
   - Applicant's Designation.
   - Relationship to Organisation and Authority to Recruit.
   - IT Recruitment Scope.
   - Job Family and Designation (the IT families follow RMP-07; exact designations remain free text where needed).

   <p>
   <b>Optional HR-specific fields</b>
   </p>

   - Organisation LinkedIn URL.
   - Supporting Organisation-Verification Document.
   - Additional Verification Notes.

   <p>
   A corporate/work email is not mandatory; legitimate personal and work email addresses are accepted under the shared registration rules. The required Organisation Website must be supplied as an organisation web address.
   </p>
3. The submission enters a pending HR-review state and is visible to Community Admin. It does not grant access to recruitment modules.
4. Community Admin reviews the profile, may forward it for internal review where needed, and approves or rejects the HR profile and its scoped recruitment-role grant.
5. Only after approval does the HR user receive the specifically granted recruitment modules and organisation-scoped permissions.

### 4. HR vacancy workflow

1. Approved HR user opens recruitment/JD management.
2. HR pastes or enters raw JD text.
3. PacketPulse extracts and auto-formats the text into structured JD fields. Unknown or missing details remain blank/flagged; the system must not invent requirements.
4. HR reviews, edits and confirms the structured JD.
5. <b>RMP-07 — Resolved:</b> The system validates that the vacancy fits an approved IT job family: Network Engineering, Network Operations and Support; Network Security and Security Operations; Systems and Infrastructure; Cloud and Platform Infrastructure; DevOps, Site Reliability and IT Automation; IT Support and Service Management; or Other Related IT Technical Operations.
6. HR selects the closest applicable job family for structured discovery and enters the exact designation/title as free text. Specialization and seniority/level are optional, so titles such as Network Engineer L1, Network Engineer L2, Senior Network Engineer or Firewall Engineer L3 remain valid without needing a predefined exact-title entry. If no named family fits but the role is a relevant IT technical/operations role, HR may use Other Related IT Technical Operations and provide the custom designation/specialization. The family taxonomy is extendable, not a fixed title whitelist.
7. Pure software/application-development vacancies are not publishable. DevOps, SRE, infrastructure engineering and automation roles remain eligible when their primary duties concern infrastructure, platforms, reliability or IT operations rather than application/software feature development.
8. HR submits the structured JD for Community Admin action. The JD remains unpublished until Community Admin or an Admin with an explicit content-management grant for that JD scope performs publication.
9. Community Admin may perform JD content actions directly or pre-delegate relevant actions to an Admin. Once the grant exists, the Admin may publish, modify or remove JD content within scope without case-by-case Community Admin approval. HR itself does not receive these Admin permissions from its HR role.
10. <b>RMP-13 — Resolved:</b> After publication, the JD may be shared externally through WhatsApp or other social channels using its canonical PacketPulse URL. Published JD content is publicly readable, but unauthenticated visitors and Pending Members see a public-safe version with HR/recruiter email addresses and phone/mobile/WhatsApp contact details removed. Only Approved Members can view those contact details and apply to the vacancy.
11. HR may request a change to published JD content or removal. Community Admin or a suitably delegated Admin performs the content action. HR separately manages deadline and operational vacancy lifecycle metadata (fulfilment, pause, closure, cancellation and expiry) within its approved scope; these metadata updates do not change JD content or publish/unpublish/remove the JD.
12. If the requirement is fulfilled, withdrawn, paused or expired, HR updates the vacancy's operational status and preserves status history. If the requirement returns, HR may request reopening/republishing with revised requirements; Community Admin or a suitably delegated Admin performs content changes and publication, preserving the previous JD version and history.
13. Enforce contact-detail visibility server-side: public and Pending Member requests return only the redacted JD representation; Approved Member requests may receive the JD's HR/recruiter contact fields. Do not rely on CSS or client-side hiding. Keep direct contact details out of public page source, unauthenticated API responses, metadata and caches.

### 5. Candidate discovery and profile access

- <b>RMP-05 — Partially resolved:</b> HR searches only after the HR account and relevant candidate-search permission are approved. A Member's Recruiter-Ready Profile is discoverable only when the Member has enabled <b>Open to recruiters</b> and the Member's account/profile state is currently <b>Approved</b>.
- Only a Member whose account/profile state is currently <b>Approved</b> may enable <b>Open to recruiters</b>. Pending Members cannot enable it or appear in recruiter discovery. When a Member loses Approved status for any reason, including suspension, the system must automatically reset the saved <b>Open to recruiters</b> setting to <b>OFF</b> and suppress recruiter discovery and direct profile access. If Approved status is later restored, the setting must remain <b>OFF</b>; the previous opt-in must not reactivate, and the Member must explicitly enable it again. Enforce the status and consent rules server-side for both search results and direct profile access.
- Each Member may maintain one structured Recruiter-Ready Profile and enter standard hiring details once rather than answering the same screening questions repeatedly.
- The Member controls discoverability through one <b>Open to recruiters</b> setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission can view the standard recruiter profile. The profile is not public and is not visible to other Members through recruiter visibility.
- Recruiter profile fields include professional identity (name, LinkedIn, resume/CV, current or most recent designation/employer); total and relevant experience and employment history; technical skills, education and certifications; current/last CTC and expected CTC (fixed/variable split where provided); notice period, serving-notice status, last working day and earliest joining date; current city/region, preferred locations, relocation and work-mode preferences; preferred role/employment type; and candidate email/mobile/WhatsApp.
- <b>Owner-approved scope — 7 December 2026:</b> When the Member is currently Approved and has enabled <b>Open to recruiters</b>, authorised HR / Recruiter users with the relevant approved candidate-search permission and organisation/data scope may view all professional details across every recruiter-profile field group listed above, not only professional identity. The single profile-level opt-in covers these routine professional details; separate field-by-field consent prompts are not required.
- Members may leave fields blank, update them or turn recruiter visibility off. Exact residential address, date of birth, government identity numbers/documents and alternate personal contacts are excluded from the standard recruiter profile and not disclosed by default.
- Filters include role, technology, vendor/platform, experience range, current/preferred location, certifications and assessment outcomes.
- HR can filter for candidates who passed all specified required-skill assessments, where assessment criteria and evidence support that condition.
- Search results must distinguish self-declared skills from assessment evidence and verified skills.
- HR may view the standard recruiter profile only for recruiter-visible Members and only within the HR user's approved organisation, candidate-search permissions and permitted purpose.
- Candidate views and sensitive profile access must be traceable.

### 6. Community Admin contact

- A public-facing location on PacketPulse identifies the Community Admin role/identity so users can see who holds that responsibility.
- <b>RMP-04 — Resolved:</b> Only users signed in with a verified PacketPulse account can send an in-platform message to Community Admin. Unauthenticated public visitors cannot submit in-platform messages and must be directed to the published official email address. In-platform messaging must include anti-abuse controls; submission, delivery and failure states must be clear.
- Display the official public contact email for visitors and account holders: [<b>packetpulse@outlook.com</b>](mailto:packetpulse@outlook.com).
- Public identification must not reveal private personal contact details. Messaging needs spam/abuse safeguards and a reviewable operational inbox.

### 7. Community Operations Centre

Community Admin has access to a dedicated operational workspace for internal team and community work. Its workflows cover internal contacts/team records, resources, content planning and scheduling, sessions/events, finance, internal notes/meeting records, blogs and other content operations, and internal tasks/coordination.

Community Admin can delegate access to selected Admins by module, action and record scope. No more than 10 normal Admin appointments may be active at one time. Delegated Admins must not gain global SuperAdmin access. Internal operational information is private by default; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a grant.

#### Finance dashboard and transaction-record workflows — RMP-12 (OPEN — partially resolved; developer review pending)

<b>Access and delegation</b>

1. Community Admin opens the Finance area with full finance-management access.
2. Finance is private by default. Community Admin may grant a named normal Admin read-only access to the Finance dashboard through the explicit <code>finance.dashboard.view</code> permission.
3. The delegated Admin may view only the dashboard scope stated in the grant. The permission does not allow transaction creation, editing, deletion, verification, reconciliation, refunds, exports or changes to payment instructions.
4. Community Admin may revoke or change the grant. The grant and finance-dashboard access are audit logged.

<b>PacketPulse service-fee payment</b>

1. The Member selects a paid PacketPulse service or activity and sees the amount, service/purpose and the applicable payment instructions configured by Community Admin.
2. The Member pays through a payment link or gateway-generated UPI/QR/bank option that the integrated gateway can identify. The gateway executes payment and settlement; PacketPulse does not hold funds or operate a wallet. A static UPI ID or direct bank transfer outside the gateway is not automatically verifiable unless a supported gateway/bank integration confirms it.
3. PacketPulse records the payment attempt and the Member's submitted reference (such as UPI transaction reference/UTR or bank reference), with the actual amount, service/purpose, transaction date/time and current status.
4. For gateway-routed payments, the server automatically verifies payment status using an authenticated gateway webhook/notification or server-side status check. It validates notification authenticity and matches gateway transaction/order ID, amount, currency, Member and service before marking payment successful. Processing is idempotent. Browser redirects, client-side success messages, screenshots or submitted references alone are not proof. Failed, cancelled, expired, pending and refunded statuses remain distinct.
5. Once gateway-confirmed, the platform-collected fee is reflected in the Finance ledger at the actual received amount and linked to the relevant Member and service. Generate the applicable invoice/receipt and email it to the Member/payer's registered email address, with a copy sent to [packetpulse@outlook.com](mailto:packetpulse@outlook.com). Record invoice/document reference, recipient, sent timestamp and delivery status. The same payment must not be entered again as a separate manual transaction.

<b>External transaction recording</b>

1. Community Admin manually enters income or expense transactions made outside PacketPulse, such as lab-session receipts or related operational costs.
2. The entry records the actual transaction date/time separately from the date/time it was entered into PacketPulse, plus amount/currency, purpose/service/event, counterparty or related Member where applicable, payment method/reference, status and supporting document where available.
3. The record identifies itself as a manually recorded external transaction so it can be distinguished from platform-collected user fees. For an external income transaction, send the applicable invoice/receipt to the payer's email when available and send a copy to [packetpulse@outlook.com](mailto:packetpulse@outlook.com). For an expense, retain the supplier-issued invoice and ensure it is sent/forwarded to [packetpulse@outlook.com](mailto:packetpulse@outlook.com); Community Admin may upload it when received outside the platform.
4. Associate each invoice with its transaction and retain document reference, recipient, sent/received timestamp and delivery status. Creation, edits and status changes retain actor and timestamp history.

<b>System boundary</b><br />PacketPulse records and reports transactions and integrates with a payment gateway to verify platform-collected payments automatically; the gateway executes payment processing and settlement. PacketPulse does not hold funds or provide a wallet. External transactions made outside PacketPulse remain manually recorded by Community Admin unless a separate supported integration is approved. Static/direct transfers outside a supported gateway/bank confirmation source must not be marked automatically verified. Invoice/receipt generation for applicable income and email delivery to the payer plus [packetpulse@outlook.com](mailto:packetpulse@outlook.com) are included; all expense invoice documents must also be sent/forwarded to [packetpulse@outlook.com](mailto:packetpulse@outlook.com). Budgets, reimbursements, refunds/chargebacks, exact invoice/tax fields and accounting/tax reporting remain separate decisions.

<b>RMP-12 status — OPEN (partially resolved):</b> The high-level requirements above are recorded, but payment-gateway provider selection and the remaining technical/operational decisions are deferred until reviewed with the developer. No provider, provider-specific integration architecture, cost, direct-transfer reconciliation method, invoice/tax implementation, refund/chargeback workflow, budget or reimbursement workflow is selected or approved. Developer recommendations must return to Community Admin for an explicit owner decision before implementation.

### 8. SuperAdmin control, analytics and exports

- Community Admin can directly manage users, roles, module/feature availability, content, analytics and Community Operations Centre access across the platform without approval from anyone.
- <b>RMP-06 — Resolved:</b> Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate.
- Delegation uses five selectable permission groups: user and account management; content management; community moderation; recruitment operations; and Community Operations Centre operations. These are categories, not blanket grants. For each grant, Community Admin specifies the exact modules, actions, data/record scope and limits; groups may be partially granted. Once granted, Admins can execute included operations without case-by-case Community Admin signoff. Admins do not gain global SuperAdmin or permission-delegation authority. HR role/candidate personal-data access is not implied by recruitment operations; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a Community Operations Centre grant.
- Community Admin receives a real-time, platform-wide activity view. Every qualifying event must become available in the activity dashboard and applicable published Member-facing leaderboard in real time after its source record is successfully persisted. There is no time-based activity cutoff; all qualifying events remain eligible irrespective of age. Do not batch or defer qualifying activity visibility. Developers must measure and evidence end-to-end source-persistence-to-dashboard/leaderboard latency and validate the real-time implementation.
- Meaningful activity categories are learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions. Exclude logins, raw clicks, time spent and raw post volume. For the full-scale production release, calculate a weighted overall Member score using <b>Learning 30%</b>, <b>Practical Labs 40%</b>, <b>Assessments 25%</b> and <b>Helpful Technical Contributions 5%</b>.
- Provide one overall leaderboard across the whole PacketPulse Member community and two separate experience-group leaderboards using the existing Member classifications: <b>Fresher</b> and <b>Experienced Professional</b>. Use the same score model in all views; the experience classification determines group placement only and does not itself change a Member's score.
- Community Admin controls Member-facing publication with a publish/hide setting and can turn it on or off at any time. When hidden, Members cannot view the leaderboard; the Community Admin's internal activity view remains available. When published, it is visible to signed-in PacketPulse Members, not unauthenticated internet visitors.
- <b>CONFIRMED Member-facing leaderboard display — 20 December 2026:</b> Show only rank, the platform-configured Member display name, overall weighted score and leaderboard-data last-refreshed date/time (not a Member activity timestamp). Do not show category-level score summaries, event-level point values/details, individual learning/lab/assessment activity, source/evidence links, or private learner/profile data (including contact, compensation, employer/client or recruiter-only information). Keep category breakdowns and qualifying-event evidence in the Community Admin's internal analytics view; delegated Admins remain limited to explicit grant scope. Do not expose the internal event-to-score mapping or imply contribution rewards, points, badges or leaderboard advantage.
- Dashboard and leaderboard surfaces must follow the project's mobile-first responsive/accessibility requirements, including responsive behavior at 320 CSS pixels, keyboard-operable controls, visible focus, readable contrast and semantic labels, plus applicable WCAG text-resizing support. No separate full-page 200% browser-zoom checkpoint is required.
- <b>Owner-approved Learning event rules — 10 December 2026:</b> Count completion of a defined learning module, a defined lesson milestone/checkpoint, or a structured learning path. Count only after completion is persisted in the platform source record linked to the Member and relevant learning item, with a server-recorded timestamp. Exclude simply opening a lesson, repeated lesson views, page refreshes and time spent. No per-event point values or score normalization are approved by this decision.
- <b>Owner-approved Practical Lab event rules — 10 December 2026:</b> Count a saved lab checkpoint, a validated task result, or a completed practical exercise only when the meaningful milestone is successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise must have supporting evidence in the lab record. Exclude lab launches, reconnects, ordinary autosave activity and reopening an existing task. No per-event point values or score normalization are approved.
- <b>Owner-approved Assessment event rules — 10 December 2026:</b> Count a submitted assessment attempt with a recorded outcome, or completion of a required assessment step, only after the submission or step is successfully recorded with a saved outcome or completion record linked to the Member and relevant assessment. Exclude opening an assessment page, abandoned attempts and repeated client-side events. These rules do not approve per-event point values or score normalization.

<b>Owner-approved Helpful Technical Contribution rule — 10 December 2026:</b> An Approved Member may submit a resource they created or own, including personal technical notes, lab guides and troubleshooting write-ups, or third-party material where they are authorised to share it. Encourage original Member-created material; third-party material must retain source/author attribution and include relevant licence, permission or other authority-to-share information. Submission is a review request, not publication and not a qualifying activity event. Community Admin, or a normal Admin with an active explicit content-management grant covering the relevant resource type and review/approval/publication actions, reviews the submission. Only after approval and publication does it count as a qualifying contribution for internal RMP-11 analytics. The published resource is visible only to signed-in Approved Members; public visitors and Pending Members cannot view it. An Admin's role alone does not grant review or publication authority; apply the existing RMP-08/RMP-06 scoped-grant rules.

- <b>Member-facing messaging boundary:</b> Present resource sharing as a way to help the community learn and access useful technical knowledge. Do not tell or market Members that a submission, approval or publication earns points, activity credit, rewards, badges or leaderboard advantage. Do not expose the internal event-to-score mapping in the submission flow, status messages, notifications or resource pages. Show normal review status and useful feedback only. The initial eligible resource-type scope is owner-approved (10 December 2026): technical notes and study guides; lab guides, practical exercises and troubleshooting write-ups; technical tutorials and case studies; and curated external technical references and documentation links. Exclude executable files, binaries and unreviewed software packages from the initial submission scope. This confirms the four eligible resource types only; supported file extensions/MIME types and technical upload handling remain open, alongside detailed submission fields and event-record design. The source/rights-evidence policy is confirmed in the RMP-11 section below. The Resource Library quality-review standard is owner-approved and specified below. No per-event point values or score normalization are approved.
- <b>Owner-approved Resource Library subject taxonomy — 10 December 2026:</b> use these initial top-level technical subject categories: (1) Network Engineering, Operations & Support; (2) Network Security & Security Operations; (3) Systems & Infrastructure; (4) Cloud & Platform Infrastructure; (5) DevOps, SRE & IT Automation; (6) IT Support & Service Management; and (7) Other Related IT Technical Operations. These subject categories classify what a resource is about; they are separate from the four approved resource types and do not change the RMP-07 IT recruitment job-family taxonomy. The Resource Library quality-review standard and source/rights-evidence policy are owner-approved; supported upload formats and constraints await developer recommendation.

### Resource Library quality-review standard — RMP-11

<b>CONFIRMED — owner-approved 10 December 2026.</b> The initial Resource Library uses mandatory publication gates, six qualitative review dimensions, resource-type-specific minimum expectations and three standard review outcomes. This is a checklist and documented judgement process, not a numeric quality score or public rating system.

<b>Mandatory publication gates — all must pass</b>

1. <b>Community relevance:</b> The resource must fit PacketPulse's approved IT technical subject scope and provide a useful learning, practical or reference outcome.
2. <b>Ownership and sharing rights:</b> The submitter must have created/own the resource or be authorised to share it. Third-party material must retain source/author attribution and relevant licence, permission or other authority-to-share information. The exact source classifications, declarations and evidence requirements are confirmed in the RMP-11 Rights-evidence policy below.
3. <b>Technical integrity:</b> No materially incorrect, misleading or unsupported technical claims, commands, configuration examples or conclusions.
4. <b>Security and privacy:</b> No exposed credentials, secrets, confidential employer/client information or unauthorised personal data.
5. <b>Scope and content safety:</b> The resource must fit one of the four approved resource types and the Resource Library's approved technical subject taxonomy. Executable files, binaries and unreviewed software packages remain excluded from the initial submission scope.

<b>Six quality dimensions</b>

- <b>Technical accuracy:</b> Correct commands, configurations, terminology, explanations and technical conclusions.
- <b>Practical usefulness:</b> Helps someone learn, implement, troubleshoot or understand a real technical problem.
- <b>Completeness and context:</b> Supplies enough context and information for the stated purpose.
- <b>Reproducibility and evidence:</b> Steps, outputs, examples or references sufficiently support the claims and allow a reader to verify or follow the work where applicable.
- <b>Clarity and organisation:</b> Logical structure, readable language, useful headings, diagrams and examples.
- <b>Currency and maintainability:</b> Identifies relevant product/software versions and does not present known-outdated instructions as current.

<b>Resource-type-specific minimum expectations</b>

- <b>Technical notes and study guides:</b> Clear topic and learning objective; correct concept explanations; useful examples, diagrams or configurations where relevant; prerequisites where needed; references for externally sourced technical information.
- <b>Lab guides and practical exercises:</b> Required environment and prerequisites; clear step-by-step instructions; expected results or outputs; verification procedure; cleanup or rollback instructions where applicable.
- <b>Troubleshooting write-ups:</b> Symptoms and environment/context; diagnostic process; root cause; resolution; verification; prevention or recurrence guidance where relevant.
- <b>Technical tutorials and case studies:</b> Realistic scenario/problem; objective and constraints; technical approach; implementation or analysis; results; lessons learned.
- <b>Curated external technical references and documentation links:</b> Relevant, working source link; original author/publisher identified; attribution and applicable licence/permission or sharing authority; concise explanation of why the reference is useful. Prefer authoritative vendor, standards-body or recognised technical sources.

The rubric is applied proportionately to the resource type and intended audience. A resource is not rejected merely because its author is a beginner or its presentation is visually simple; technical value and the applicable criteria matter more than design polish.

<b>Review outcomes</b>

- <b>Approve and publish:</b> All mandatory gates pass and the resource meets the applicable minimum quality expectations.
- <b>Needs revision:</b> Deficiencies are correctable; the reviewer provides specific, actionable feedback.
- <b>Reject:</b> The resource is outside scope, materially inaccurate, unsafe, unauthorised or otherwise unsuitable for publication.

Record the reviewer, decision date, outcome, reason and relevant feedback. A published resource may be reviewed again when reported as inaccurate, outdated or unsafe. Any resulting unpublish, withdrawal or content action remains subject to RMP-08/RMP-06 authority and the active grant scope.

Only Community Admin, or a normal Admin with an active explicit content-management grant for the relevant resource type and review/approval/publication actions, may review and publish. Submission remains distinct from approval and publication. Only an approved and published resource qualifies for internal RMP-11 analytics. Member-facing messaging must continue to omit points, rewards, badges, activity credit and leaderboard advantage.

The RMP-11 source/attribution/licence/permission/authority-to-share evidence policy is confirmed below. Supported file extensions/MIME types, file-size limits and upload handling remain open pending developer recommendation.

- Normal Admins may view activity analytics only within explicitly delegated scope; they do not inherit Community Admin's global view or leaderboard publication control.
- Community Admin can export any platform record and all available detail fields across modules and data categories without internal role/module/record-scope restrictions. This is an export authority, not permission to publish or disclose the data externally; applicable law and secure handling still apply. Authentication secrets remain non-exportable.
- HR may export candidate data only after Community Admin explicitly approves and enables the candidate-export feature for the relevant HR account/organisation. Export candidates must have Approved Member accounts, meet the eligibility criteria for the relevant vacancy, satisfy required skill criteria through recorded assessment/verified-skill evidence rather than self-declared claims alone, and have enabled <b>Open to recruiters</b>. HR must hold the relevant approved recruitment/candidate-search permission and remain within its approved organisation and permitted purpose. Feature approval does not imply a separate per-export approval.
- Normal Admin exports remain limited to explicitly delegated record/field scope. Members have no general data-export permission and cannot export profile, personal or bulk data; they may download only their own issued assessment certificates.
- Every export records the requester, time, filters/records, data categories and outcome; downloads must be securely controlled and expire.

### Member account deletion request

1. A Member who wants to delete their account must notify Community Admin and request account deletion.
2. The request is recorded and remains pending; the account must not be deleted automatically when the Member sends the request.
3. Community Admin reviews the request and explicitly approves or declines it.
4. Account deletion is carried out only after Community Admin approval. Record the request, decision, approving authority, execution time and outcome in the audit history.
5. After Community Admin approves and executes deletion, remove the Member's account/profile data from live systems. Retain deletion-related audit and security records for 90 calendar days from the recorded deletion timestamp, then purge. Backups use encrypted daily incremental backups/snapshots plus weekly full backups, a rolling 90-day retention window and at least one isolated immutable copy; verify integrity automatically and test a sample restore quarterly. Before a restored backup is returned to service, reapply approved deletion records created after its timestamp. Only Community Admin may access retained post-deletion records or initiate restoration; automated backup, verification and expiry jobs use narrowly scoped non-interactive service identities.

### 9. Cross-workflow acceptance requirements

Every approval, recruiter, operational and administrative workflow must define entry conditions, role/module permissions, data visibility, validation, loading/empty/success/error states, notification, cancellation/recovery, audit history and responsive/accessibility behaviour. Community Admin export must cover all platform data within the documented export authority; HR candidate export must enforce the Community Admin feature grant and candidate eligibility/approval/skill-evidence/visibility conditions; every export must be logged. Published JDs are publicly readable only in a public-safe representation; HR/recruiter email and phone/mobile/WhatsApp details are returned only to Approved Members, with server-side enforcement across page, API, metadata and cache paths. Applications remain restricted to Approved Members. Account deletion must remain blocked until Community Admin approval; after execution, remove live account/profile data, retain deletion-related audit and security records for 90 calendar days, and purge them thereafter. Backups follow the encrypted rolling 90-day lifecycle with an isolated immutable copy and quarterly sample restore tests. Only Community Admin may access retained post-deletion records or initiate restoration; restored backups must reapply subsequent deletion records before service resumes. Never show an account as approved, a deletion as completed, a skill as verified, a JD as fulfilled, a message as delivered or an export as complete until the relevant system action confirms it.

<b>Implementation mapping deliverable — Claude-owned:</b> During the mandatory file-by-file context intake and application-repository inspection, Claude maps these canonical journeys into a complete implementation-specific screen/route catalogue and navigation map inside the application-repository context package. Include stable screen IDs, route paths, parent-child hierarchy, approved audience/account-state presentation, route-to-permission mapping, responsive desktop/mobile navigation, breadcrumbs/back/history/deep links, nested surfaces, state transitions, data fields, approval/audit events and acceptance-test traceability. The current journeys and this specification remain the product authority; the implementation map must not invent new capabilities, roles, audiences, permission rules or materially different user journeys. Return any such product-level gap to the Product Owner. The Role × Module × Permission matrix defines the canonical access scope and owner decisions.

# Role × Module × Permission Matrix — canonical reference

The detailed role, account-state, module, action and record/data-scope rules are maintained in the current [Role × Module × Permission Matrix — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/role-module-permission-matrix.md). That versioned specification is the canonical source for permissions and access boundaries.

The live [Platform Governance & Admin Permissions — Notion source index](https://app.notion.com/p/43b520a4e11381789eebf0f7209b181d) provides RMP-01/02/03/06/08/14 status and navigation. The full [RMP-03 Notion specification](https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64) and [Git specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md) remain the detailed sources for Volunteer, Mentor / Instructor and Community Admin governance.

This User Flows page owns user journeys, screens, routes, behavior and workflow acceptance; it does not duplicate the permission matrix. The linked sources contain requirements, not evidence of application implementation or validation.

## Resource Library rights-evidence and source declaration — RMP-11

<b>CONFIRMED — owner-approved 10 December 2026.</b> Include a source-classification step in the Resource Library submission journey:

- Original — self-created.
- Original — collaborative.
- Employer/client-created.
- Third-party licensed.
- Third-party permission or public domain.
- Link-only external reference (preferred for curated external documentation).

Collect evidence according to the selected source. For self-created work, require a declaration of creation/ownership, authority to submit and confirmation that undisclosed employer/client or third-party material is not included; request more evidence only where ownership is unclear or challenged. For collaborative work, identify contributors and record authority to share the complete work. For employer/client-created work, identify the organisation/rightsholder and require written permission or other evidence covering PacketPulse hosting and display to signed-in Approved Members; employment or authorship alone is insufficient. For licensed third-party work, capture author/publisher, canonical source, licence name/version and URL, required attribution and restrictions. For permission-based work, capture the rightsholder, material covered, permission evidence, allowed hosting/display and modification, restrictions and expiry. For a public-domain claim, record the basis/source for reviewer assessment. For link-only references, capture title, author/publisher, canonical URL, access date/version where available and a short usefulness explanation; a link does not authorise copying, uploading, adapting or redistribution.

Require a Member declaration that the selected rights basis is accurate and that they have authority to submit the material. The Member also grants PacketPulse a limited, non-exclusive permission, only to the extent they can grant it, to host/store, reproduce for platform operation and backups, technically process/format and display the authorised resource to signed-in Approved Members. Service providers may process it only as needed to operate PacketPulse. This permission does not transfer ownership or authorise public distribution, commercial resale, advertising use or AI-model training.

Keep declarations and permission documents private to Community Admin and appropriately delegated reviewers. Published material displays required attribution, not private permission documents or unnecessary personal data. A Member declaration must not be presented as independent verification. Missing/unclear rights evidence keeps the submission unpublished pending clarification; unauthorised material is rejected. Record the source classification, declaration, source/attribution, licence/permission reference, evidence location, reviewer, decision, date and reason against the relevant resource/version. Apply RMP-08/RMP-06 review grants and RMP-10 retention/deletion controls. Review final Member-facing legal wording before using it as binding submission terms.

The developer must propose the field/schema design, private evidence storage and scoped access, reviewer workflow, auditable version linkage, complaint/re-review handling, and RMP-10-compliant retention/deletion behaviour. File-extension/MIME allowlists, file-size limits and upload handling remain a separate developer recommendation; this policy does not approve them.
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