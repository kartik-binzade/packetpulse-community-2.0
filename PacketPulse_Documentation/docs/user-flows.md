# PacketPulse 2.0 — Users, Screens & Page Flows

**Owner:** Product Owner / Product Design  
**Status:** Canonical workflow specification; implementation evidence pending  
**Reviewed:** 2026-12-24

## Authority and scope
This file owns user contexts, account/product journeys, screens/routes/windows, parent-child navigation, workflow behavior, edge cases and acceptance. Product policy belongs in [product.md](product.md); design-system rules in [design-system.md](design-system.md); delivery gates in [delivery.md](delivery.md); engineering controls in [engineering-quality.md](engineering-quality.md). The [Notion Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) owns current findings/evidence. A documented flow is not proof of implementation.

## 1. User contexts and core journey
Design for learners and working professionals in network engineering and related IT disciplines—network security, systems and infrastructure, cloud and platform infrastructure, DevOps/SRE and IT automation, IT support and service management, and related IT technical operations—alongside knowledge contributors, designated Mentors/Instructors, scoped Volunteers, authorised IT recruiters/employers, Admins and Community Admin. Public visitors and Pending Members are access states, not RBAC roles. Design each flow around the user's task, account state and explicit permissions—not assumed dashboard or gamification needs.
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

### Absolute-session-expiry warning — RMP-09 / RMP-23 (Product Owner confirmed 24 December 2026)

All authenticated account categories use a 48-hour absolute session lifetime and no inactivity timeout. Ten minutes before the server-recorded expiry timestamp, show one session-scoped in-app warning with an accurate countdown and create the corresponding Notification Centre event. The warning is essential, cannot be disabled through optional notification preferences, and is not sent by email, push, SMS or WhatsApp.

The warning offers full reauthentication with registered email/password and required role-based MFA, plus a contextual route to save/review current work where the active screen supports an existing save/checkpoint action. Do not create a generic Save All action. Persisted work is labelled saved only after server confirmation. Dismissing the warning does not extend the session or remove its Notification Centre record.

If a browser tab was suspended or disconnected, reconcile with server session state on foreground/resume/reconnect and display the true remaining time; if already expired, route to sign-in. Successful early reauthentication renews the session and resolves/supersedes the old session warning. At absolute expiry, invalidate the old session regardless of unsaved work; no grace period or activity-based extension is allowed.

Course progress, lab checkpoints and assessment attempts/submissions follow RMP-15/16/17 preservation rules. Session expiry is not a lesson completion, lab result or assessment submission. Do not auto-submit or score an assessment. Keep a separate assessment deadline/time limit unchanged. Preserve only records confirmed persisted by the server, then revalidate account state, permissions and entitlements after sign-in.

The warning uses accessible, non-blocking in-app feedback, maintains the user's current route/task context where safe, and announces the warning without excessive screen-reader countdown chatter. The session token/secret and sensitive page contents must never appear in the notification payload.

## 6. Resource, media and community flows
Resource library/detail/reader, upload/processing, embed preview, recording/media viewer, save/share/collection, attribution, moderation, feedback and maintenance are functional workflows, not static layouts. Define source/access/audience/level/prerequisites/outcome/support/maintenance as applicable. Validate embed provider, responsive playback, captions/transcripts, keyboard, privacy and failure fallback. The technical Q&A forum supports question/answer/comment contributions, helpful votes, accepted answers, filtering and knowledge reuse; WhatsApp groups remain external. Reputation should reward usefulness, not raw activity. Link visual/component rules to [design-system.md](design-system.md).

### Technical Q&A forum — RMP-18 (Product Owner confirmed 24 December 2026)

- The forum is the in-product community knowledge space; WhatsApp groups remain external. PacketPulse does not provide native social-group creation, group directory, group membership or WhatsApp message synchronization under current scope.
- Signed-in Approved Members can raise questions, submit answers, comment on questions/answers and cast one positive Helpful vote per question/answer item. Public visitors and Pending Members may read only items explicitly classified and rendered Public; they cannot participate.
- The question owner may mark one answer as accepted. Acceptance records the owner's selected resolution, not verified technical correctness or a skill credential.
- Use the seven confirmed RMP-17 learning domains as initial top-level forum categories. Add canonical-skill tags only after the RMP-17 detailed skill catalogue is approved. Technology/vendor/platform/version tags and question status support relevant search and filters.
- Provide forum-local search, filters and sort options such as newest, recently active, unanswered and most helpful. Search, filters, counts, snippets and notifications must respect the same content authorization rules as direct reads.
- Preserve existing explicit-public classification, server-side access control, HR restrictions, scoped Volunteer moderation, exact RMP-08 Admin grants, no Member-to-Member DMs, no arbitrary attachments and no unreviewed external previews.
- Helpful votes, accepted answers and raw post volume do not add RMP-11 scoring categories or create verified-skill claims. Contributions and moderation actions retain authorship and traceability under RMP-10/RMP-26.

Question workflow: Draft → Open → Closed → Archived. Draft is author-only and not indexed or notified. Open permits answers, comments and Helpful votes. Closed is read-only but remains visible to its permitted audience; the question owner may reopen it unless a moderation lock/archive restriction applies. Archived is read-only and retains its original audience; no automatic inactivity archive. Archive authority/restoration/timing remain OPEN. Resolution is separate from lifecycle: Unanswered (no published answers), Answered (one or more answers, none accepted), Solved (one accepted answer). An Open question may be Solved and still accept answers/comments.

Interaction rules: comments attach to questions or answers at one level only; no comment-on-comment replies. Comments are for clarification, while full solutions belong in answers. Only the question owner may mark one answer accepted; only one accepted answer at a time; the owner may change/withdraw the selection while Open and must reopen a Closed question first. Authors may edit their own question/answer/comment while the parent question is Open; preserve version history and updated timestamps. One positive Helpful vote per Approved Member per question/answer; the Member may withdraw it. No downvotes and no comment votes. Closed/Archived questions are read-only. Moderation states Under Review/Hidden/Locked/Restored/Unlocked remain independent overlays; owner reopening cannot override a moderation lock.

Reporting and moderation journey: signed-in users may report content they are authorised to view; Pending Members may report only explicitly Public content; unauthenticated visitors sign in first. Report reasons cover harassment/threats/discrimination, personal data/secrets, unsafe/malicious technical guidance, spam/scam/impersonation, rights/attribution, materially outdated/harmful guidance and Other. Reports automatically reference the target, accept an optional short explanation and no arbitrary attachments, and remain private. Report states are New → In Triage → In Review → Decision Recorded → Closed, with Escalated to CA as needed. Urgent triage covers credible threats/immediate safety risk, exposed secrets, doxxing, active compromise, malware/abusive activity, repeated serious abuse and reports involving a Volunteer/Admin; priority is not an SLA. A report alone does not auto-hide content. Volunteers review reports and hide/restore or lock/unlock only with exact individual grants for assigned spaces; hides require a reason and remain recoverable. Volunteers cannot permanently delete or sanction accounts. Serious incidents go to CA; peer Volunteer reversal requires CA approval. Reviewers cannot review their own report. Affected authors receive a privacy-safe reason/action and appeal route; reporters receive limited updates. Appeals are separate linked records and Volunteers cannot decide appeals against their own action. Evidence/reporter identity/internal notes are restricted; use in-app privacy-safe notices under RMP-23. RMP-10 owns retention/export/deletion. No report/appeal SLA or legal response deadline is set here.

Implementation acceptance must cover the full moderation/reporting journey as well as public/private isolation, direct-ID/URL access, search/index/filter leakage, status/count/snippet leakage, Draft isolation, lifecycle transitions, derived resolution indicators, one-level comments, owner/author action authorization, accepted-answer selection/change, Helpful vote idempotency/withdrawal, account-state changes, moderation overlays/lock precedence, stale caches and notification privacy. Test report authorization, confidential reporter identity, target/evidence scoping, duplicate reports, urgent triage, Volunteer action/space grants, CA escalation, cross-Volunteer reversal approval, reviewer conflict, appeals, privacy-safe notifications and audit history. Independent CA review fallback, exact deadlines/SLA, evidence retention/export, COC queues and detailed incident runbook remain OPEN.

**Content withdrawal/removal/archive — CONFIRMED 25 December 2026:** implement the current RMP-18 policy: closed-only archive with CA or exact RMP-08 Admin authority; author removal requests with review; CA final authority for permanent removal, with exact-grant Admin execution only where explicitly delegated; never Volunteer; no visible tombstone, placeholder or stub after approved removal; individual review of dependent answers/comments without automatic cascade; clear accepted-answer after hide/removal/material technical edit; generic Former Member attribution for lawfully retained contributions after account deletion; and restricted removal-ledger replay before restored backups/replicas return to service. RMP-10 account-deletion 90-day controls remain unchanged; no new individual-content/report-evidence retention duration is approved. Legal/controller mapping, exact retention schedule, detailed UX and technical/security validation remain open. This is confirmed product policy, not implementation evidence.

Approved removal must not display a [Content removed] label, tombstone, placeholder, empty card or visible stub. The item is simply absent from every Member/public-facing forum surface. Thread layouts omit it without revealing its former presence, original content, author or removal reason.

## 7. Opportunity and recruiter journeys
Vacancies state source/employer and application route; include role, skills, experience, location, work mode, employment type and deadline when known; flag unknown/stale data. Keep human review and evidence clear; never promise placement or imply candidate certainty.
Recruiter access to CV, contact, certificates, employer data or personal information requires product-supported authorization and consent. Badges require appropriate evidence and policy.

## 8. Mobile-first and accessibility acceptance
Start every flow mobile-first, then scale. Validate touch, keyboard/focus, screen-reader announcements, reduced motion, WCAG 2.2 AA, responsive reflow at 320 CSS pixels, applicable text-resizing behavior, localization and low-bandwidth recovery. Do not require a separate full-page 200% browser-zoom checkpoint. System criteria live in [design-system.md](design-system.md); each flow records its own evidence and exceptions.

## 9. Acceptance boundary
Happy-path diagrams/screenshots are insufficient. Acceptance requires branches/states, truthful status, privacy-safe permissions, recovery, nested-context behavior, responsive/a11y validation and actual app evidence. Changes to product policy, privacy, permissions, security or consequential expectations require owner approval.


## Owner-confirmed workflow additions — 2 December 2026

**Status:** Owner-confirmed workflow requirements. Detailed screen IDs, permission matrix, field-level access and acceptance tests remain to be specified. These workflows are product requirements, not implementation evidence.

### 1. Member registration, profile submission and approval — RMP-09

This flow has two required stages. The complete field labels, stable identifiers, input types, required/conditional flags and field rules are defined only in [RMP-09 — Registration, Profile, Login & Account Recovery](../governance/rmp-09-registration-profile-authentication.md).

**Stage 1 — Initial Account Registration**

1. Public Member registration collects First Name (`first_name`), Last Name (`last_name`), Email Address (`email`), Primary Contact Number (`primary_phone`), LinkedIn Profile URL (`linkedin_url`), Password (`password`) and Confirm Password (`confirm_password`).
2. LinkedIn Profile URL is mandatory for both Fresher and Experienced Professional. WhatsApp is preferred for the primary contact number; a corporate email is not mandatory.
3. Validate email syntax, receiving-domain configuration and known disposable/temporary domains before the OTP challenge. Apply the same email controls to every registration route, including the isolated HR application route.
4. Send separate Email Verification Code (`email_otp`) and Phone Verification Code (`phone_otp`) challenges. Both must succeed before registration can proceed. OTP confirms control of the email/phone channel, not legal identity or professional history. Do not store OTP values as profile fields.

**Stage 2 — Professional Profile Completion**

5. After Stage 1 succeeds, the Member completes the required professional profile. Required fields are Professional Category (`professional_category`: Fresher or Experienced Professional), Total Professional Experience (Years) (`professional_experience_years`), Education and Qualifications (`education_qualifications`), Technical Skills (`technical_skills`), Areas of Interest (`areas_of_interest`) and Current Location (`current_location`).
6. Experienced Professionals must also provide Current / Most Recent Designation (`current_or_most_recent_designation`) and Current / Most Recent Organization (`current_or_most_recent_organization`). A temporary employment gap does not change the category; the most recent professional details are used. A Fresher may have internships, academic projects, labs, self-learning or certifications, but these do not count towards professional work experience. Academic / college projects and internships are not separate profile fields; HR may assess them from the mandatory resume.
7. Work Preferences, Courses & Institute Training and Official Professional Certifications are optional repeatable sections. The required details for each added training or certification record are defined in the canonical RMP-09 specification. Resume/CV upload is mandatory for Member profile submission; parsing remains optional and is not verification.
8. Resume exception: a resume is not required for HR applications and is optional for Admin profiles. Mentor / Instructor and Volunteer role requests use the shared Member resume already required at Member profile completion.
9. The Member submits the completed profile. The account enters **Pending Approval**; the interface explains remaining restrictions and how the Member will be notified. Required fields cannot be bypassed to obtain protected access.

**Review and approval**

9. An assigned Admin reviews all submitted profile details for completeness and consistency and checks professional claims against LinkedIn where the corresponding information is visible. Record the profile URL, reviewer, timestamp, review outcome and notes. If the LinkedIn profile is inaccessible, private, incomplete or materially inconsistent, request clarification or alternative evidence. Information not visible on LinkedIn remains Member-provided unless separately corroborated.
10. Community Admin, or an Admin with the explicit scoped `member.approve` grant, records the Member approval decision. General Admin status does not include this authority; a delegated Admin cannot sub-delegate it.
11. Only after approval does the system enable the Member modules permitted by account state and role. Approval does not automatically grant HR, Mentor / Instructor, Volunteer, Admin or Community Admin permissions. Pending Members may access only explicitly public content; protected Member modules and JD application remain restricted.

### Login and password recovery — RMP-09

**Login**

1. The Member enters Email Address (`email`) and Password (`password`).
2. Successful authentication creates a signed-in session only. It does not change Pending Approval to Approved or bypass role/module permissions.
3. Use generic authentication failure feedback so the interface does not reveal whether an email address has an account.

**Forgot Password — non-Community-Admin accounts**

1. A non-Community-Admin user selects **Forgot Password** and chooses Recovery Method (`recovery_method`): Email OTP (`email_otp`) or Phone OTP (`phone_otp`).
2. Send the code only to the account's registered, already verified email or primary phone. The user enters Recovery Verification Code (`recovery_otp`).
3. After successful verification, the user sets New Password (`new_password`) and Confirm New Password (`confirm_new_password`).
4. Apply the owner-confirmed OTP thresholds and password policy in the canonical RMP-09 specification. OTPs expire, are single-use and have bounded attempt/resend limits and rate controls. Use generic responses that do not reveal account existence. Developer implementation and security-test evidence remain pending.

**MFA-only-loss recovery — Member with an existing registered contact (owner-confirmed 8 December 2026)**

This applies when a Member has lost all registered MFA authenticators but can still access at least one existing registered, verified email or primary phone number.

1. Require the Member to authenticate with the registered email address and current password.
2. Send a fresh, purpose-specific six-digit OTP to one of the existing registered, verified contact channels. Apply the owner-confirmed OTP controls in the canonical RMP-09 specification. Do not send the code to an arbitrary new/user-entered destination.
3. Require both the registered password and OTP to succeed. OTP alone is not sufficient and is not a substitute for MFA during ordinary sign-in. This recovery flow does not reset or change the password.
4. After successful verification, revoke all registered MFA authenticators and invalidate all existing authenticated sessions. Notify the Member through existing registered channel(s) where delivery is available. Any restricted handoff used to complete replacement-factor enrollment must permit only MFA enrollment, not protected access.
5. Require the Member to enroll and successfully verify a new MFA authenticator before protected access is restored. Apply the MFA requirement for all active roles, including the strongest requirement for multi-role accounts.
6. Audit the request, password and OTP verification outcomes, destination reference, factor/session revocations, new-factor enrollment and completion result. Never log passwords, OTP values or authenticator secrets.

This policy is Member-specific; it does not extend to HR/Admin accounts or change Community Admin recovery under RMP-03. If no existing registered, verified contact channel remains accessible, use the separate combined-loss assisted-recovery process below. If the Member cannot authenticate with the registered password, this self-service path is unavailable; OTP-only recovery is prohibited and any alternative route requires a separate owner decision.

**Assisted recovery — Member combined-loss case (owner-confirmed 7 December 2026)**

This applies when a Member cannot access both registered, verified recovery channels and has lost all registered MFA authenticators.

1. Ordinary self-service recovery is unavailable. The Member may open an assisted recovery request using an account identifier and an alternative reachable email address or phone number for case communications only; the new contact is not proof of identity and is not immediately accepted as a recovery destination.
2. Independently verify account ownership against existing account records. A Member-provided resume, LinkedIn profile or possession of the new contact channel alone is not conclusive evidence.
3. Community Admin approval is required after independent verification and before changing recovery contacts, credentials or MFA enrollment. Ordinary Admins, Volunteers and developers cannot independently approve or bypass this control.
4. After approval, separately verify each replacement email address and/or phone number with the owner-confirmed OTP controls before it becomes a recovery destination. OTP proves control of the new channel, not identity.
5. Revoke existing sessions and MFA authenticators that the Member cannot access or that are suspected compromised. Require fresh MFA enrollment appropriate to all active roles before protected access is restored. Do not allow contact or password recovery to bypass mandatory MFA.
6. Audit the request, verification outcome, reviewer and CA approval, contact changes, session/factor revocations, MFA re-enrollment and final outcome. Never log passwords, OTP values or authenticator secrets.

The developer must propose the acceptable evidence standard, verification/review method, anti-fraud safeguards, secure evidence handling and acceptance tests. This Member-specific approval does not extend to HR/Admin recovery and does not change the RMP-03 Community Admin process. The Member-only MFA-only-loss recovery process for this case is now owner-confirmed above. It does not extend to HR/Admin accounts or change the RMP-03 Community Admin recovery process.

**Community Admin exception**

Community Admin accounts are excluded from ordinary self-service email/phone recovery. Emergency CA recovery follows the RMP-03 two-of-three founder authorization process, with independent authentication using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. MFA does not replace the requirement for two different founders to approve. See the dedicated RMP-03 specification.

### 2. Account and role approval

- **RMP-02 — Resolved:** One account may hold multiple roles simultaneously under separate, scoped and auditable Community Admin-approved role grants, following the request, review, approval and revocation procedure below.
- Member applications are approved by Community Admin, who may delegate the specific `member.approve` action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include Member-approval authority; delegated Admins cannot sub-delegate it.
- HR / Recruiter and Admin applications require Community Admin approval.
- HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR recruitment modules remain unavailable until approval.
- HR review checks the common identity/contact/LinkedIn information and the approved HR-specific field contract in the **HR profile registration and approval** workflow below. Approval records the HR role, organisation context and exact recruitment module scope granted.
- **Admin eligibility and routes:** only an Approved Member may be considered for normal Admin appointment, either through a Member-initiated request or a Community Admin nomination. The Member must still be Approved when the CA activates the appointment. Both routes remain Pending until the CA reviews and acts; neither request nor nomination grants Admin status or access.
- **Minimal Admin request form:** required fields are (1) **Requested Responsibility Group(s)** — multi-select from the five approved delegation groups; and (2) **Reason / Proposed Contribution** — short free-text explanation. Reuse the existing Member profile; do not duplicate identity, contact or LinkedIn details or require another resume upload.
- **CA nomination:** the CA selects an Approved Member and records the same requested responsibility group(s) and a brief rationale internally; the nominated Member does not need to submit a self-request form. The CA approves, rejects or requests clarification later. If approved, only the CA creates the Admin grant and defines the exact modules, actions and data/record scope. Selecting a responsibility group does not itself grant permissions.
- **Admin capacity:** no more than 10 normal Admin appointments may be active at one time. The Community Admin role is separate from this limit.
- Mentor / Instructor and Volunteer permissions must be explicitly assigned; no elevated permissions are inferred from a Member account or title alone. Mentor / Instructor is not an initial registration option. For a Member-initiated Mentor / Instructor request, more than two years of relevant professional experience is the normal eligibility guideline; the request is reviewed against the approved Member profile, LinkedIn information and relevant professional experience. This guideline does not restrict a CA-initiated appointment: the Community Admin may proactively nominate or designate any Member whose professional profile has successfully completed review and approval and whom the CA personally knows. The Community Admin makes the final decision and approves the role and explicit learner/session scope. Volunteer is the sole community-support/moderation role name (there is no separate Moderator role). Only an Approved Member who has been in Approved status for at least 24 hours may request or be nominated for Volunteer. Measure the period from the Member profile approval timestamp, not account creation; this applies equally to Member-initiated requests and CA nominations. Community Admin makes the final appointment decision.
- One account may hold multiple approved roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required.
- A user requests an additional role from the authenticated account, or a candidate is nominated. The request/nomination identifies the role, purpose, role-specific eligibility information and requested scope, then enters Pending status. Only an Approved Member may request or be nominated for Volunteer.
- Community Admin reviews and approves or rejects each additional role request or nomination. For Volunteer, the review considers constructive participation, good conduct, reliability and willingness to help. The 24-hour eligibility period is measured from Member profile approval, not account creation, and applies to both Member-initiated requests and CA nominations. Initial appointment does not automatically activate moderation permissions. After onboarding and confidentiality acknowledgement, the CA individually grants permitted actions and assigned community spaces. The grant records actions, spaces, approver, decision time, review dates and status.
- Effective access is derived from active, explicitly approved role grants and separately delegated permissions. Combining roles does not widen individual record scopes or override explicit denials, privacy rules or consent requirements.
- Users may request removal of an additional role; Community Admin may revoke a grant. Requests, decisions, scope changes and revocations are audit logged. Member-approval delegation does not by itself delegate authority to assign roles.
- Mentor and Instructor are one combined role, **Mentor / Instructor**; there is no separate Instructor / Content Owner role.
- The account state and module permissions must be separate: an approved account does not imply access to every module.

For Volunteer, moderation permissions activate only after onboarding, confidentiality acknowledgement and explicit CA assignment of individual actions and spaces. Permitted actions may include reviewing reports, hiding/restoring recoverable content and locking/unlocking discussions within assigned spaces. Volunteers cannot permanently delete content or suspend, deactivate, restrict or change Member accounts or roles. A Volunteer challenging another Volunteer's moderation action must notify the CA and obtain approval before reversal or modification. The CA records the challenge, decision, reason and timestamp. Volunteers have no hierarchy; serious incidents are escalated to the CA.

### 2.1 Volunteer appointment, moderation and review workflows

1. A Member may request Volunteer appointment, or a CA may nominate a Member, only after at least 24 hours have elapsed since the Member profile approval timestamp. The period starts at profile approval, not account creation. The Member must still be in Approved status; pending, rejected, suspended or deactivated Members are not eligible.
2. The CA reviews constructive participation, conduct, reliability, willingness to help and ability to follow community guidance, then approves or rejects the appointment.
3. Before moderation access, the Volunteer accepts Volunteer responsibilities and community guidelines, acknowledges confidentiality, completes orientation and receives individually assigned actions and community spaces from the CA. Appointment alone does not grant moderation access.
4. The backend enforces each granted action and assigned space. Where explicitly granted, a Volunteer may review reports, hide/restore recoverable content and lock/unlock discussions. Hiding content requires a reason. Permanent deletion and Member-account sanctions are not Volunteer permissions.
5. A Volunteer who wants to challenge, reverse or modify another Volunteer's moderation action notifies the CA. The CA must approve before the action is changed. The original action, request, CA decision, reason and timestamps are recorded.
6. The initial review is due 15 days after appointment; subsequent reviews recur every 90 days. Additional reviews may be opened by the CA when needed. Automatic reminders and upcoming/due/overdue visibility are required.
7. A Volunteer appointment has no fixed expiry. Resignation is notified to the CA through WhatsApp or email; no mandatory notice period applies. On resignation or revocation, the CA arranges handover where practical and all Volunteer permissions/space access are revoked.
8. The CA may temporarily suspend some/all Volunteer permissions, modify duties, reinstate permissions after review or revoke the appointment. Preserve audit history; Member status is not automatically revoked.

#### Volunteer request / nomination form

For a Member-initiated request, use a short, flexible form. The form must not be offered to pending, rejected, suspended or deactivated accounts. The two required prompts are:

- **Areas Where I Can Help** — required; allow multiple selections, an open text response and custom values. Example areas may include Member support, onboarding assistance, community engagement, report review, moderation support, events or resource coordination; the examples are not a closed taxonomy.
- **Motivation and Proposed Contribution** — required; short free-text response describing how the Member would like to contribute.

Optional prompts may include previous volunteering or community-support experience, preferred community spaces or activities, previous moderation experience, availability or preferred time commitment, languages, and additional notes. Keep the optional prompts adaptable; do not turn the examples into mandatory fields or rigid eligibility checks.

Reuse the Member's existing approved profile information and resume where relevant. Do not ask again for identity/contact details, LinkedIn information or a resume already held in the Member profile. A CA nomination may be recorded through the same flexible intake when useful; it does not require the Member to submit a self-request form. The CA may request clarification where needed.

The request or nomination is for review only. It does not grant Volunteer status or moderation access. The CA makes the final appointment decision. The existing onboarding, confidentiality acknowledgement, orientation and explicit action/community-space grant requirements remain mandatory before moderation permissions activate.


### 2.2 Mentor / Instructor request and designation workflow

1. Mentor / Instructor is a separate role, not an initial registration choice. A Member-initiated request is available only after the Member's profile has been successfully reviewed and approved. More than two years of relevant professional experience is the normal guideline for a Member-initiated request; it is not a rigid form-validation threshold and the CA makes the final decision.
2. Keep the request form concise and flexible. The two core prompts are **Mentoring / Instruction Areas** (required; allow multiple areas, free text and custom values) and **Proposed Contribution / Motivation** (required; short free-text response). Reuse relevant information already present in the approved Member profile, including LinkedIn, professional experience, technical skills, education, certifications and the shared resume; do not request duplicate identity details or another resume upload.
3. Optional prompts may include relevant teaching or mentoring experience, preferred contribution type (for example individual or group mentoring, technical sessions or workshops), intended learner levels, languages, delivery mode, availability or preferred frequency, a sample session outline or teaching portfolio, and additional notes. These are adaptable prompts, not a closed or exhaustive checklist. The CA may request clarification or additional information where useful and proportionate to the proposed scope.
4. **CA-initiated designation:** the Community Admin may proactively nominate or designate any Member whose professional profile has successfully completed review and approval and whom the CA personally knows. This is a discretionary appointment route and is not limited by the more-than-two-years guideline used for Member-initiated requests. A separate Member application form is not a prerequisite for this route.
5. In either route, the Community Admin makes the final appointment decision. The CA may approve, reject or request clarification, then records the decision and assigns an explicit scope covering the relevant learner groups, mentoring/instruction areas, sessions and permitted actions. A request or nomination alone grants no access.
6. Mentor / Instructor status does not grant content ownership or permission to create or publish managed Courses, Learning Resources or Blogs. Those actions remain restricted to the Community Admin or an Admin with the applicable explicit content-management grant.


### 2.3 Community Admin governance and emergency recovery

- PacketPulse allows at most five active CAs and starts with one: kartikbinzade@gmail.com.
- The configured founder identities are kartikbinzade@gmail.com, packetpulse25@gmail.com and packetpulse@outlook.com. They are controlled by three different people; the allowlist does not automatically create three CA accounts.
- Additional CA candidates must be Approved Members who already hold Volunteer status and have completed onboarding. CA appointment/removal requires authorization by another CA; the initial single-CA bootstrap exception allows the first CA to authorize the second CA appointment.
- At least one CA must remain active. A CA resigning notifies the other CAs through WhatsApp or email and arranges handover. A sole CA must appoint an eligible replacement before resignation takes effect.
- Emergency recovery is used only when an actual access/continuity issue occurs. Two of the three founder identities must authorize independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. Recovery actions are logged; ordinary Admins, Volunteers and developers cannot independently authorize recovery.

### 3. Content ownership and delegated content management

**RMP-08 — Resolved (revised):** Community Admin is the global content owner and may perform any platform content-management action directly, without approval from anyone. Admins may own and manage content within the scopes and actions initially delegated by Community Admin.

1. There is no separate Instructor / Content Owner role; Mentor / Instructor is one combined mentoring-and-instruction role, not a content-owner role. Admins are content owners only within their explicitly delegated content scope.
2. Community Admin may initially delegate selected content-management actions to up to 10 normal Admins. Each grant specifies the content types/modules, spaces or records and permitted actions, such as create, edit, publish, unpublish, archive or remove. Managed content types include Courses, Learning Resources and Blogs, which may be scoped separately. The grant is explicit, revocable by Community Admin and auditable.
3. Once an Admin has a grant for a particular action and scope, the Admin may perform that operation without case-by-case Community Admin approval. This is pre-delegated authority, not a per-item approval workflow. The Admin remains a normal Admin and gains no global or Community Admin authority.
4. Admins may only perform actions and manage records included in their active grant. Actions outside the grant are referred to Community Admin or require a separate grant. Only Community Admin may create, change, scope or revoke Admin permission grants. Normal Admins cannot change their own grants, alter another Admin's permissions or sub-delegate.
5. Community Admin may directly create, edit, publish, unpublish, archive, withdraw or remove any content without an approval dependency.
6. For managed community content assets—including Courses, Learning Resources and Blogs—only Community Admin or a normal Admin with the relevant explicit, active content-management grant may create or publish the content. Members, HR users, Mentors / Instructors, Volunteers / Moderators and other contributors may submit content or change requests where their role permits; contribution permission does not itself grant content-management or publication authority. This rule does not itself change the separate permissions for ordinary Q&A, discussion and community participation. If the contributor has no applicable grant, Community Admin or an authorised Admin performs the management action.
7. Modification includes changes to body text, media, attachments, title, descriptive metadata, tags, links, audience and visibility. Publishing, unpublishing, archiving, deleting and withdrawing are distinct actions and must be included in a grant where an Admin is expected to perform them.
8. Record actor, action, affected item/version, scope, timestamp and execution result. Preserve version history where applicable. Audit history provides traceability; it is not an approval gate.
9. **RMP-14 — Resolved (revised):** Community Admin never needs anyone's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to 10 normal Admins; once granted, they perform included operations without case-by-case Community Admin approval.

### HR profile registration and approval

1. HR applicants enter through a separate isolated URL that is not linked or directly exposed on the public website.
2. The applicant supplies the common identity/contact/LinkedIn fields through the common registration controls on the isolated HR route, then completes the HR-specific request fields below. Do not duplicate common identity/contact fields in the HR-specific section. The following HR field set was owner-approved on 6 December 2026.

   **Required HR-specific fields**
   - Organisation / Employer Name.
   - Organisation Website.
   - Applicant's Designation.
   - Relationship to Organisation and Authority to Recruit.
   - IT Recruitment Scope.
   - Job Family and Designation (the IT families follow RMP-07; exact designations remain free text where needed).

   **Optional HR-specific fields**
   - Organisation LinkedIn URL.
   - Supporting Organisation-Verification Document.
   - Additional Verification Notes.

   A corporate/work email is not mandatory; legitimate personal and work email addresses are accepted under the shared registration rules. The required Organisation Website must be supplied as an organisation web address.
3. The submission enters a pending HR-review state and is visible to Community Admin. It does not grant access to recruitment modules.
4. Community Admin reviews the profile, may forward it for internal review where needed, and approves or rejects the HR profile and its scoped recruitment-role grant.
5. Only after approval does the HR user receive the specifically granted recruitment modules and organisation-scoped permissions.

### 4. HR vacancy workflow

1. Approved HR user opens recruitment/JD management.
2. HR pastes or enters raw JD text.
3. PacketPulse extracts and auto-formats the text into structured JD fields. Unknown or missing details remain blank/flagged; the system must not invent requirements.
4. HR reviews, edits and confirms the structured content.
5. **RMP-07 — Resolved:** The system validates that the vacancy fits an approved IT job family: Network Engineering, Network Operations and Support; Network Security and Security Operations; Systems and Infrastructure; Cloud and Platform Infrastructure; DevOps, Site Reliability and IT Automation; IT Support and Service Management; or Other Related IT Technical Operations.
6. HR selects the closest applicable job family for structured discovery and enters the exact designation/title as free text. Specialization and seniority/level are optional, so titles such as Network Engineer L1, Network Engineer L2, Senior Network Engineer or Firewall Engineer L3 remain valid without needing a predefined exact-title entry. If no named family fits but the role is a relevant IT technical/operations role, HR may use Other Related IT Technical Operations and provide the custom designation/specialization. The family taxonomy is extendable, not a fixed title whitelist.
7. Pure software/application-development vacancies are not publishable. DevOps, SRE, infrastructure engineering and automation roles remain eligible when their primary duties concern infrastructure, platforms, reliability or IT operations rather than application/software feature development.
8. HR submits the structured JD for Community Admin action. The JD remains unpublished until Community Admin or an Admin with an explicit content-management grant for that JD scope performs publication.
9. Community Admin may perform JD content actions directly or pre-delegate relevant actions to an Admin. Once the grant exists, the Admin may publish, modify or remove JD content within scope without case-by-case Community Admin approval. HR itself does not receive these Admin permissions from its HR role.
10. **RMP-13 — Resolved:** After publication, the JD may be shared externally through WhatsApp or other social channels using its canonical PacketPulse URL. The published page is publicly readable, but unauthenticated visitors and Pending Members see a public-safe version with HR/recruiter email addresses and phone/mobile/WhatsApp contact details removed. Only Approved Members can view those contact details and apply to the vacancy.
11. HR may request a change to published JD content or removal. Community Admin or a suitably delegated Admin performs the content action. HR separately manages deadline and operational vacancy lifecycle metadata (fulfilment, pause, closure, cancellation and expiry) within its approved scope; these metadata updates do not change JD content or publish/unpublish/remove the JD.
12. If the requirement is fulfilled, withdrawn, paused or expired, HR updates the vacancy's operational status and preserves status history. If the requirement returns, HR may request reopening/republishing with revised requirements; Community Admin or a suitably delegated Admin performs content changes and publication, preserving the previous JD version and history.
13. Enforce contact-detail visibility server-side: public and Pending Member requests return only the redacted JD representation; Approved Member requests may receive the JD's HR/recruiter contact fields. Do not rely on CSS or client-side hiding. Keep direct contact details out of public page source, unauthenticated API responses, metadata and caches.


### 5. Candidate discovery and profile access

- **RMP-05 — Partially resolved:** HR searches only after the HR account and relevant candidate-search permission are approved. A Member's Recruiter-Ready Profile is discoverable only when the Member has enabled **Open to recruiters** and the Member's account/profile state is currently **Approved**.
- Only a Member whose account/profile state is currently **Approved** may enable **Open to recruiters**. Pending Members cannot enable it or appear in recruiter discovery. When a Member loses Approved status for any reason, including suspension, the system must automatically reset the saved **Open to recruiters** setting to **OFF** and suppress recruiter discovery and direct profile access. If Approved status is later restored, the setting must remain **OFF**; the previous opt-in must not reactivate, and the Member must explicitly enable it again. Enforce the status and consent rules server-side for both search results and direct profile access.
- Each Member may maintain one structured Recruiter-Ready Profile and enter standard hiring details once rather than answering the same screening questions repeatedly.
- The Member controls discoverability through one **Open to recruiters** setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission can view the standard recruiter profile. The profile is not public and is not visible to other Members through recruiter visibility.
- Recruiter profile fields include professional identity (name, LinkedIn, resume/CV, current or most recent designation/employer); total and relevant experience and employment history; technical skills, education and certifications; current/last CTC and expected CTC (fixed/variable split where provided); notice period, serving-notice status, last working day and earliest joining date; current city/region, preferred locations, relocation and work-mode preferences; preferred role/employment type; and candidate email/mobile/WhatsApp.
- **Owner-approved scope — 7 December 2026:** When the Member is currently Approved and has enabled **Open to recruiters**, authorised HR / Recruiter users with the relevant approved candidate-search permission and organisation/data scope may view all professional details across every recruiter-profile field group listed above, not only professional identity. The single profile-level opt-in covers these routine professional details; separate field-by-field consent prompts are not required.
- Members may leave fields blank, update them or turn recruiter visibility off. Exact residential address, date of birth, government identity numbers/documents and alternate personal contacts are excluded from the standard recruiter profile and not disclosed by default.
- Filters include role, technology, vendor/platform, experience range, current/preferred location, certifications and assessment outcomes.
- HR can filter for candidates who passed all specified required-skill assessments, where assessment criteria and evidence support that condition.
- Search results must distinguish self-declared skills from assessment evidence and verified skills.
- HR may view the standard recruiter profile only for recruiter-visible Members and only within the HR user's approved organisation, candidate-search permissions and permitted purpose.
- Candidate views and sensitive profile access must be traceable.

### 6. Community Admin contact

- A public-facing location on PacketPulse identifies the Community Admin role/identity so users can see who holds that responsibility.
- **RMP-04 — Resolved:** Only users signed in with a verified PacketPulse account can send an in-platform message to Community Admin. Unauthenticated public visitors cannot submit in-platform messages and must be directed to the published official email address. In-platform messaging must include anti-abuse controls; submission, delivery and failure states must be clear.
- Display the official public contact email for visitors and account holders: **packetpulse@outlook.com**.
- Public identification must not reveal private personal contact details. Messaging needs spam/abuse safeguards and a reviewable operational inbox.

### 7. Community Operations Centre

Community Admin has access to a dedicated operational workspace for internal team and community work. Its workflows cover internal contacts/team records, resources, content planning and scheduling, sessions/events, finance, internal notes/meeting records, blogs and other content operations, and internal tasks/coordination.

Community Admin can delegate access to selected Admins by module, action and record scope. No more than 10 normal Admin appointments may be active at one time. Delegated Admins must not gain global SuperAdmin access. Internal operational information is private by default; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a grant.

#### Finance dashboard and transaction-record workflows — RMP-12 (OPEN — partially resolved; developer review pending)

**Access and delegation**
1. Community Admin opens the Finance area with full finance-management access.
2. Finance is private by default. Community Admin may grant a named normal Admin read-only access to the Finance dashboard through the explicit `finance.dashboard.view` permission.
3. The delegated Admin may view only the dashboard scope stated in the grant. The permission does not allow transaction creation, editing, deletion, verification, reconciliation, refunds, exports or changes to payment instructions.
4. Community Admin may revoke or change the grant. The grant and finance-dashboard access are audit logged.

**PacketPulse service-fee payment**
1. The Member selects a paid PacketPulse service or activity and sees the amount, service/purpose and the applicable payment instructions configured by Community Admin.
2. The Member pays through a payment link or gateway-generated UPI/QR/bank option that the integrated gateway can identify. The gateway executes payment and settlement; PacketPulse does not hold funds or operate a wallet. A static UPI ID or direct bank transfer outside the gateway is not automatically verifiable unless a supported gateway/bank integration confirms it.
3. PacketPulse records the payment attempt and the Member's submitted reference (such as UPI transaction reference/UTR or bank reference), with the actual amount, service/purpose, transaction date/time and current status.
4. For gateway-routed payments, the server automatically verifies payment status using an authenticated gateway webhook/notification or server-side status check. It validates notification authenticity and matches gateway transaction/order ID, amount, currency, Member and service before marking payment successful. Processing is idempotent. Browser redirects, client-side success messages, screenshots or submitted references alone are not proof. Failed, cancelled, expired, pending and refunded statuses remain distinct.
5. Once gateway-confirmed, the platform-collected fee is reflected in the Finance ledger at the actual received amount and linked to the relevant Member and service. Generate the applicable invoice/receipt and email it to the Member/payer's registered email address, with a copy sent to packetpulse@outlook.com. Record invoice/document reference, recipient, sent timestamp and delivery status. The same payment must not be entered again as a separate manual transaction.

**External transaction recording**
1. Community Admin manually enters income or expense transactions made outside PacketPulse, such as lab-session receipts or related operational costs.
2. The entry records the actual transaction date/time separately from the date/time it was entered into PacketPulse, plus amount/currency, purpose/service/event, counterparty or related Member where applicable, payment method/reference, status and supporting document where available.
3. The record identifies itself as a manually recorded external transaction so it can be distinguished from platform-collected user fees. For an external income transaction, send the applicable invoice/receipt to the payer's email when available and send a copy to packetpulse@outlook.com. For an expense, retain the supplier-issued invoice and ensure it is sent/forwarded to packetpulse@outlook.com; Community Admin may upload it when received outside the platform.
4. Associate each invoice with its transaction and retain document reference, recipient, sent/received timestamp and delivery status. Creation, edits and status changes retain actor and timestamp history.

**System boundary**
PacketPulse records and reports transactions and integrates with a payment gateway to verify platform-collected payments automatically; the gateway executes payment processing and settlement. PacketPulse does not hold funds or provide a wallet. External transactions made outside PacketPulse remain manually recorded by Community Admin unless a separate supported integration is approved. Static/direct transfers outside a supported gateway/bank confirmation source must not be marked automatically verified. Invoice/receipt generation for applicable income and email delivery to the payer plus packetpulse@outlook.com are included; all expense invoice documents must also be sent/forwarded to packetpulse@outlook.com. Budgets, reimbursements, refunds/chargebacks, exact invoice/tax fields and accounting/tax reporting remain separate decisions.

**RMP-12 status — OPEN (partially resolved):** The high-level requirements above are recorded, but the payment gateway provider and remaining technical/operational decisions are deferred until reviewed with the developer. No provider, provider-specific integration architecture, cost, direct-transfer reconciliation method, invoice/tax implementation, refund/chargeback workflow, budget or reimbursement workflow is selected or approved. Developer recommendations must return to Community Admin for an explicit owner decision before implementation.


### 8. SuperAdmin control, analytics and exports

- Community Admin can directly manage users, roles, module/feature availability, content, analytics and Community Operations Centre access across the platform without approval from anyone.

Normal Admins cannot grant or revoke permissions, change any Admin grant or sub-delegate. The five selectable delegation groups are user/account management, content management, community moderation, recruitment operations and Community Operations Centre operations. These are selection categories rather than blanket access; Community Admin names exact modules, actions, data/record scope and limits. No more than 10 normal Admin appointments may be active at one time. Recruitment-operations grants do not bypass HR-role or candidate-visibility controls. Finance, internal notes and sensitive personal/contact records require separate explicit inclusion.
- **RMP-06 — Resolved:** Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate.
- Delegation uses five selectable permission groups: user and account management; content management; community moderation; recruitment operations; and Community Operations Centre operations. These are categories, not blanket grants. For each grant, Community Admin specifies the exact modules, actions, data/record scope and limits; groups may be partially granted. Once granted, Admins can execute included operations without case-by-case Community Admin signoff. Admins do not gain global SuperAdmin or permission-delegation authority. HR role/candidate personal-data access is not implied by recruitment operations; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a Community Operations Centre grant.
- Community Admin receives a real-time, platform-wide activity view. Every qualifying event must become available in the activity dashboard and applicable published Member-facing leaderboard in real time after its source record is successfully persisted. There is no time-based activity cutoff; all qualifying events remain eligible irrespective of age. Do not batch or defer qualifying activity visibility. Developers must measure and evidence end-to-end source-persistence-to-dashboard/leaderboard latency and validate the real-time implementation.
- Meaningful activity categories are learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions. Exclude logins, raw clicks, time spent and raw post volume. For the full-scale production release, calculate a weighted overall Member score using **Learning 30%**, **Practical Labs 40%**, **Assessments 25%** and **Helpful Technical Contributions 5%**.
- Provide one overall leaderboard across the whole PacketPulse Member community and two separate experience-group leaderboards using the existing Member classifications: **Fresher** and **Experienced Professional**. Use the same score model in all views; the experience classification determines group placement only and does not itself change a Member's score.
- Community Admin controls Member-facing publication with a publish/hide setting and can turn it on or off at any time. When hidden, Members cannot view the leaderboard; the Community Admin's internal activity view remains available. When published, it is visible to signed-in PacketPulse Members, not unauthenticated internet visitors.
- **CONFIRMED Member-facing leaderboard display — 20 December 2026:** Show only rank, the platform-configured Member display name, overall weighted score and leaderboard-data last-refreshed date/time (not a Member activity timestamp). Do not show category-level score summaries, event-level point values/details, individual learning/lab/assessment activity, source/evidence links, or private learner/profile data (including contact, compensation, employer/client or recruiter-only information). Keep category breakdowns and qualifying-event evidence in the Community Admin's internal analytics view; delegated Admins remain limited to explicit grant scope. Do not expose the internal event-to-score mapping or imply contribution rewards, points, badges or leaderboard advantage.
- The dashboard and leaderboard must follow the project's mobile-first responsive/accessibility requirements, including responsive behavior at 320 CSS pixels, keyboard-operable controls, visible focus, readable contrast and semantic labels, plus applicable WCAG 2.2 AA text-resizing support. A separate full-page 200% browser-zoom checkpoint is not required.
- **Owner-approved Learning event rules — 10 December 2026:** Count completion of a defined learning module, a defined lesson milestone/checkpoint, or a structured learning path. Count only when completion is persisted in the platform source record linked to the Member and relevant learning item, with a server-recorded timestamp. Exclude simply opening a lesson, repeated lesson views, page refreshes and time spent. These rules do not approve per-event point values or score normalization.
- **Owner-approved Practical Lab event rules — 10 December 2026:** Count a saved lab checkpoint, a validated task result, or a completed practical exercise only when the meaningful milestone is successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise must have supporting evidence in the lab record. Exclude lab launches, reconnects, ordinary autosave activity and reopening an existing task. No per-event point values or score normalization are approved.
- **Owner-approved Assessment event rules — 10 December 2026:** Count a submitted assessment attempt with a recorded outcome, or completion of a required assessment step, only after the submission or step is successfully recorded with a saved outcome or completion record linked to the Member and relevant assessment. Exclude opening an assessment page, abandoned attempts and repeated client-side events. These rules do not approve per-event point values or score normalization.
- **Owner-approved Helpful Technical Contribution rule — 10 December 2026:** An Approved Member may submit a resource they created or own, including personal technical notes, lab guides and troubleshooting write-ups, or third-party material where they are authorised to share it. Encourage original Member-created material; third-party material must retain source/author attribution and include relevant licence, permission or other authority-to-share information. Submission is a review request, not publication and not a qualifying activity event. Community Admin, or a normal Admin with an active explicit content-management grant covering the relevant resource type and review/approval/publication actions, reviews the submission. Only after approval and publication does it count as a qualifying contribution for internal RMP-11 analytics. The published resource is visible only to signed-in Approved Members; public visitors and Pending Members cannot view it. An Admin's role alone does not grant review or publication authority; apply the existing RMP-08/RMP-06 scoped-grant rules.
- **Member-facing messaging boundary:** Present resource sharing as a way to help the community learn and access useful technical knowledge. Do not tell or market Members that a submission, approval or publication earns points, activity credit, rewards, badges or leaderboard advantage. Do not expose the internal event-to-score mapping in the submission flow, status messages, notifications or resource pages. Show normal review status and useful feedback only. The initial eligible resource-type scope is owner-approved (10 December 2026): technical notes and study guides; lab guides, practical exercises and troubleshooting write-ups; technical tutorials and case studies; and curated external technical references and documentation links. Exclude executable files, binaries and unreviewed software packages from the initial submission scope. This confirms the four eligible resource types only; supported file extensions/MIME types and technical upload handling remain open, alongside detailed submission fields and event-record design. The source/rights-evidence policy is confirmed in the following RMP-11 section. The Resource Library quality-review standard is owner-approved and specified below. No per-event point values or score normalization are approved.
- **Owner-approved Resource Library subject taxonomy — 10 December 2026:** use these initial top-level technical subject categories: (1) Network Engineering, Operations & Support; (2) Network Security & Security Operations; (3) Systems & Infrastructure; (4) Cloud & Platform Infrastructure; (5) DevOps, SRE & IT Automation; (6) IT Support & Service Management; and (7) Other Related IT Technical Operations. These subject categories classify what a resource is about; they are separate from the four approved resource types and do not change the RMP-07 IT recruitment job-family taxonomy. The Resource Library quality-review standard and source/rights-evidence policy are owner-approved; supported upload formats and constraints await developer recommendation.

### Resource Library quality-review standard — RMP-11

**CONFIRMED — owner-approved 10 December 2026.** The initial Resource Library uses mandatory publication gates, six qualitative review dimensions, resource-type-specific minimum expectations and three standard review outcomes. This is a checklist and documented judgement process, not a numeric quality score or public rating system.

**Mandatory publication gates — all must pass**

1. **Community relevance:** The resource must fit PacketPulse's approved IT technical subject scope and provide a useful learning, practical or reference outcome.
2. **Ownership and sharing rights:** The submitter must have created/own the resource or be authorised to share it. Third-party material must retain source/author attribution and relevant licence, permission or other authority-to-share information. The exact source classifications, declarations and evidence requirements are confirmed in the RMP-11 Rights-evidence policy below.
3. **Technical integrity:** No materially incorrect, misleading or unsupported technical claims, commands, configuration examples or conclusions.
4. **Security and privacy:** No exposed credentials, secrets, confidential employer/client information or unauthorised personal data.
5. **Scope and content safety:** The resource must fit one of the four approved resource types and the Resource Library's approved technical subject taxonomy. Executable files, binaries and unreviewed software packages remain excluded from the initial submission scope.

**Six quality dimensions**

- **Technical accuracy:** Correct commands, configurations, terminology, explanations and technical conclusions.
- **Practical usefulness:** Helps someone learn, implement, troubleshoot or understand a real technical problem.
- **Completeness and context:** Supplies enough context and information for the stated purpose.
- **Reproducibility and evidence:** Steps, outputs, examples or references sufficiently support the claims and allow a reader to verify or follow the work where applicable.
- **Clarity and organisation:** Logical structure, readable language, useful headings, diagrams and examples.
- **Currency and maintainability:** Identifies relevant product/software versions and does not present known-outdated instructions as current.

**Resource-type-specific minimum expectations**

- **Technical notes and study guides:** Clear topic and learning objective; correct concept explanations; useful examples, diagrams or configurations where relevant; prerequisites where needed; references for externally sourced technical information.
- **Lab guides and practical exercises:** Required environment and prerequisites; clear step-by-step instructions; expected results or outputs; verification procedure; cleanup or rollback instructions where applicable.
- **Troubleshooting write-ups:** Symptoms and environment/context; diagnostic process; root cause; resolution; verification; prevention or recurrence guidance where relevant.
- **Technical tutorials and case studies:** Realistic scenario/problem; objective and constraints; technical approach; implementation or analysis; results; lessons learned.
- **Curated external technical references and documentation links:** Relevant, working source link; original author/publisher identified; attribution and applicable licence/permission or sharing authority; concise explanation of why the reference is useful. Prefer authoritative vendor, standards-body or recognised technical sources.

The rubric is applied proportionately to the resource type and intended audience. A resource is not rejected merely because its author is a beginner or its presentation is visually simple; technical value and the applicable criteria matter more than design polish.

**Review outcomes**

- **Approve and publish:** All mandatory gates pass and the resource meets the applicable minimum quality expectations.
- **Needs revision:** Deficiencies are correctable; the reviewer provides specific, actionable feedback.
- **Reject:** The resource is outside scope, materially inaccurate, unsafe, unauthorised or otherwise unsuitable for publication.

Record the reviewer, decision date, outcome, reason and relevant feedback. A published resource may be reviewed again when reported as inaccurate, outdated or unsafe. Any resulting unpublish, withdrawal or content action remains subject to RMP-08/RMP-06 authority and the active grant scope.

Only Community Admin, or a normal Admin with an active explicit content-management grant for the relevant resource type and review/approval/publication actions, may review and publish. Submission remains distinct from approval and publication. Only an approved and published resource qualifies for internal RMP-11 analytics. Member-facing messaging must continue to omit points, rewards, badges, activity credit and leaderboard advantage.

### Rights-evidence and source declaration — RMP-11

**CONFIRMED — owner-approved 10 December 2026.** Include a source-classification step in the Resource Library submission journey:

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

The RMP-11 source/attribution/licence/permission/authority-to-share evidence policy is confirmed below. Supported file extensions/MIME types, file-size limits and upload handling remain open pending developer recommendation.


- Normal Admins may view activity analytics only within explicitly delegated scope; they do not inherit Community Admin's global view or leaderboard publication control.
- Community Admin can export any platform record and all available detail fields across modules and data categories without internal role/module/record-scope restrictions. This is an export authority, not permission to publish or disclose the data externally; applicable law and secure handling still apply. Authentication secrets remain non-exportable.
- HR may export candidate data only after Community Admin explicitly approves and enables the candidate-export feature for the relevant HR account/organisation. Export candidates must have Approved Member accounts, meet the eligibility criteria for the relevant vacancy, satisfy required skill criteria through recorded assessment/verified-skill evidence rather than self-declared claims alone, and have enabled **Open to recruiters**. HR must hold the relevant approved recruitment/candidate-search permission and remain within its approved organisation and permitted purpose. Feature approval does not imply a separate per-export approval.
- Normal Admin exports remain limited to explicitly delegated record/field scope. Members have no general data-export permission and cannot export profile, personal or bulk data; they may download only their own issued assessment certificates.
- Every export records the requester, time, filters/records, data categories and outcome; downloads must be securely controlled and expire.

### Member account deletion request
1. A Member who wants to delete their account must notify Community Admin and request account deletion.
2. The request is recorded and remains pending; the account must not be deleted automatically when the Member sends the request.
3. Community Admin reviews the request and explicitly approves or declines it.
4. Account deletion is carried out only after Community Admin approval. Record the request, decision, approving authority, execution time and outcome in the audit history.
5. After Community Admin approves and executes deletion, remove the Member's account/profile data from live systems. Retain deletion-related audit and security records for 90 calendar days from the recorded deletion timestamp, then purge. Backups use encrypted daily incremental backups/snapshots plus weekly full backups, a rolling 90-day retention window and at least one isolated immutable copy; verify integrity automatically and test a sample restore quarterly. Before a restored backup is returned to service, reapply approved deletion records created after its timestamp. Only Community Admin may access retained post-deletion records or initiate restoration; automated backup/verification/expiry jobs use narrowly scoped non-interactive service identities.

### 9. Cross-workflow acceptance requirements

Every approval, recruiter, operational and administrative workflow must define entry conditions, role/module permissions, data visibility, validation, loading/empty/success/error states, notification, cancellation/recovery, audit history and responsive/accessibility behaviour. RMP-03 acceptance must include Volunteer onboarding gates, assigned-space/action enforcement, CA approval before cross-Volunteer moderation reversals, 15-day/90-day review reminders, resignation/revocation access removal, the five-CA limit, initial single-CA provisioning and two-of-three founder recovery. Community Admin export must cover all platform data within the documented export authority; HR candidate export must enforce the Community Admin feature grant and candidate eligibility/approval/skill-evidence/visibility conditions; every export must be logged. Published JDs are publicly readable only in a public-safe representation; direct HR/recruiter email and phone/mobile/WhatsApp details are returned only to Approved Members, with server-side enforcement across page, API, metadata and cache paths. Applications remain restricted to Approved Members. Account deletion must remain blocked until Community Admin approval; after execution, live account/profile data is removed, deletion-related audit and security records are retained for 90 calendar days, and backups follow the documented rolling 90-day encrypted/isolated lifecycle. Only Community Admin may access retained post-deletion records or initiate restoration; restored backups must reapply subsequent deletion records before service resumes. Never show an account as approved, a deletion as completed, a skill as verified, a JD as fulfilled, a message as delivered or an export as complete until the relevant system action confirms it.

**Implementation mapping deliverable — Claude-owned:** During the mandatory file-by-file context intake and application-repository inspection, Claude must translate these canonical journeys into a complete implementation-specific screen/route catalogue and navigation map inside the application-repository context package. Include stable screen IDs, route paths, parent-child hierarchy, approved audience/account-state presentation, route-to-permission mapping, responsive desktop/mobile navigation, breadcrumbs/back/history/deep links, nested surfaces, state transitions, data fields, approval/audit events and acceptance-test traceability. The current journeys and this specification remain the product authority; the implementation map must not invent new capabilities, roles, audiences, permission rules or materially different user journeys. Return any such product-level gap to the Product Owner. The Role × Module × Permission matrix defines the canonical access scope and owner decisions.

## Role × Module × Permission matrix

The canonical role, module, action and data-scope specification is maintained in [`governance/role-module-permission-matrix.md`](../governance/role-module-permission-matrix.md). This matrix defines default entitlements, account-state access gates, field-level data boundaries, delegated Admin scope, Community Admin authority and open owner decisions. Use it together with this workflow specification; do not duplicate the matrix here. It is a requirements document, not implementation evidence.
