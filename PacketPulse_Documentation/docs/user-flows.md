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

1. Visitor completes the initial required fields: first name, last name, email, primary contact number (WhatsApp preferred), LinkedIn profile details and any additional role-specific information required at that entry point.
2. Before sending an email OTP, the registration service validates the email format and confirms that the domain is configured to receive email. It blocks known disposable/temporary email domains using a maintained blocklist or equivalent provider classification. This guard applies to all registration entry points, including public Member signup and the isolated HR application route. Legitimate personal and work email addresses are accepted; a corporate email address is not mandatory.
3. The system sends separate OTP challenges to the submitted email address and primary phone number. Both OTPs must be successfully verified during initial registration before the application can be submitted for review. OTP verification proves control of the email inbox and phone number, not legal identity or professional history.
4. The user reviews the completed profile and submits it for review. The account enters **Pending Approval**; the interface explains what remains restricted and how the user will be notified. Resume/CV upload is optional and may be used for profile parsing. Resume verification is not required. If the Member uses parsing to prefill profile fields, the Member must review and correct the extracted information before submitting; parsed values are not automatically treated as verified. Location and other professional details may also be completed later or when required for a separately requested role.
5. After submission, an Admin assigned to profile review reviews all submitted profile details for completeness and consistency and manually visits the submitted LinkedIn URL to cross-check professional details—such as designation, employer, work history and experience—where those details are visible. Record the profile URL, reviewer, review timestamp, outcome and relevant notes. If the LinkedIn profile is inaccessible, incomplete or materially inconsistent, request clarification or alternative evidence. Fields not represented on LinkedIn remain Member-provided unless separately corroborated; do not label them independently verified.
6. Community Admin reviews the application and LinkedIn-review outcome and chooses an appropriate result: approve, reject, request more information or apply a separate restriction/suspension decision. Community Admin may delegate the specific `member.approve` action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include this authority, and delegated Admins cannot sub-delegate it.
7. On approval, the system enables the approved Member modules according to role permissions and current module availability. Approval must not grant HR, Mentor / Instructor, Admin or SuperAdmin permissions automatically. Public registration never grants HR or Mentor / Instructor as an initial role.

Required application fields cannot be bypassed to gain protected access. Optional personalisation may remain editable or skippable, but skipping it does not bypass the approval gate. Member approval is an intentional admission safeguard to protect community quality by screening spam accounts and applications that do not appear aligned with the engineering-community purpose. The pending-public-content rule supersedes any prior assumption that a Member may participate in community features before approval.

### 2. Account and role approval

- **RMP-02 — Resolved:** One account may hold multiple roles simultaneously under separate, scoped and auditable Community Admin-approved role grants, following the request, review, approval and revocation procedure below.
- Member applications are approved by Community Admin, who may delegate the specific `member.approve` action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include Member-approval authority; delegated Admins cannot sub-delegate it.
- HR / Recruiter and Admin applications require Community Admin approval.
- HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR recruitment modules remain unavailable until approval.
- HR review includes the relevant individual and organisation details. Approval records the HR role and exact recruitment module scope granted.
- Admin review records the operational role and delegated modules/data scope.
- Mentor / Instructor and Volunteer permissions must be explicitly assigned; no elevated permissions are inferred from a Member account or title alone. Mentor / Instructor is not an initial registration option. A Member with more than two years of experience may request it, or Community Admin may assign it proactively. LinkedIn profile plus professional experience details are the initial evidence; Community Admin makes the final eligibility decision and approves the role and explicit learner/session scope. Volunteer is the sole community-support/moderation role name (there is no separate Moderator role). Only an Approved Member may request or be nominated; there is no fixed minimum membership period. Community Admin makes the final appointment decision.
- One account may hold multiple approved roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required.
- A user requests an additional role from the authenticated account, or a candidate is nominated. The request/nomination identifies the role, purpose, role-specific eligibility information and requested scope, then enters Pending status. Only an Approved Member may request or be nominated for Volunteer.
- Community Admin reviews and approves or rejects each additional role request or nomination. For Volunteer, the review considers constructive participation, good conduct, reliability and willingness to help; no fixed minimum membership period applies. Initial appointment does not automatically activate moderation permissions. After onboarding and confidentiality acknowledgement, the CA individually grants permitted actions and assigned community spaces. The grant records actions, spaces, approver, decision time, review dates and status.
- Effective access is derived from active, explicitly approved role grants and separately delegated permissions. Combining roles does not widen individual record scopes or override explicit denials, privacy rules or consent requirements.
- Users may request removal of an additional role; Community Admin may revoke a grant. Requests, decisions, scope changes and revocations are audit logged. Member-approval delegation does not by itself delegate authority to assign roles.
- Mentor and Instructor are one combined role, **Mentor / Instructor**; there is no separate Instructor / Content Owner role.
- The account state and module permissions must be separate: an approved account does not imply access to every module.

For Volunteer, moderation permissions activate only after onboarding, confidentiality acknowledgement and explicit CA assignment of individual actions and spaces. Permitted actions may include reviewing reports, hiding/restoring recoverable content and locking/unlocking discussions within assigned spaces. Volunteers cannot permanently delete content or suspend, deactivate, restrict or change Member accounts or roles. A Volunteer challenging another Volunteer's moderation action must notify the CA and obtain approval before reversal or modification. The CA records the challenge, decision, reason and timestamp. Volunteers have no hierarchy; serious incidents are escalated to the CA.

### 2.1 Volunteer appointment, moderation and review workflows

1. An Approved Member requests Volunteer appointment, or a CA nominates an Approved Member. A pending, rejected, suspended or deactivated Member is not eligible. No minimum membership duration applies.
2. The CA reviews constructive participation, conduct, reliability, willingness to help and ability to follow community guidance, then approves or rejects the appointment.
3. Before moderation access, the Volunteer accepts Volunteer responsibilities and community guidelines, acknowledges confidentiality, completes orientation and receives individually assigned actions and community spaces from the CA. Appointment alone does not grant moderation access.
4. The backend enforces each granted action and assigned space. Where explicitly granted, a Volunteer may review reports, hide/restore recoverable content and lock/unlock discussions. Hiding content requires a reason. Permanent deletion and Member-account sanctions are not Volunteer permissions.
5. A Volunteer who wants to challenge, reverse or modify another Volunteer's moderation action notifies the CA. The CA must approve before the action is changed. The original action, request, CA decision, reason and timestamps are recorded.
6. The initial review is due 15 days after appointment; subsequent reviews recur every 90 days. Additional reviews may be opened by the CA when needed. Automatic reminders and upcoming/due/overdue visibility are required.
7. A Volunteer appointment has no fixed expiry. Resignation is notified to the CA through WhatsApp or email; no mandatory notice period applies. On resignation or revocation, the CA arranges handover where practical and all Volunteer permissions/space access are revoked.
8. The CA may temporarily suspend some/all Volunteer permissions, modify duties, reinstate permissions after review or revoke the appointment. Preserve audit history; Member status is not automatically revoked.

### 2.2 Community Admin governance and emergency recovery

- PacketPulse allows at most five active CAs and starts with one: kartikbinzade@gmail.com.
- The configured founder identities are kartikbinzade@gmail.com, packetpulse25@gmail.com and packetpulse@outlook.com. They are controlled by three different people; the allowlist does not automatically create three CA accounts.
- Additional CA candidates must be Approved Members who already hold Volunteer status and have completed onboarding. CA appointment/removal requires authorization by another CA; the initial single-CA bootstrap exception allows the first CA to authorize the second CA appointment.
- At least one CA must remain active. A CA resigning notifies the other CAs through WhatsApp or email and arranges handover. A sole CA must appoint an eligible replacement before resignation takes effect.
- Emergency recovery is used only when an actual access/continuity issue occurs. Two of the three founder identities must authorize independently using MFA or email OTP. Recovery actions are logged; ordinary Admins, Volunteers and developers cannot independently authorize recovery.

### 3. Content ownership and delegated content management

**RMP-08 — Resolved (revised):** Community Admin is the global content owner and may perform any platform content-management action directly, without approval from anyone. Admins may own and manage content within the scopes and actions initially delegated by Community Admin.

1. There is no separate Instructor / Content Owner role; Mentor / Instructor is one combined mentoring-and-instruction role, not a content-owner role. Admins are content owners only within their explicitly delegated content scope.
2. Community Admin may initially delegate selected content-management actions to up to two normal Admins. Each grant specifies the content types/modules, spaces or records and permitted actions, such as create, edit, publish, unpublish, archive or remove. The grant is explicit, revocable by Community Admin and auditable.
3. Once an Admin has a grant for a particular action and scope, the Admin may perform that operation without case-by-case Community Admin approval. This is pre-delegated authority, not a per-item approval workflow. The Admin remains a normal Admin and gains no global or Community Admin authority.
4. Admins may only perform actions and manage records included in their active grant. Actions outside the grant are referred to Community Admin or require a separate grant. Only Community Admin may create, change, scope or revoke Admin permission grants. Normal Admins cannot change their own grants, alter another Admin's permissions or sub-delegate.
5. Community Admin may directly create, edit, publish, unpublish, archive, withdraw or remove any content without an approval dependency.
6. Members, HR users, Mentors / Instructors, Volunteers / Moderators and other contributors may submit content or change requests where their role permits; contribution permission does not itself grant content-management or publication authority. If the contributor has no applicable grant, Community Admin or an authorised Admin performs the management action.
7. Modification includes changes to body text, media, attachments, title, descriptive metadata, tags, links, audience and visibility. Publishing, unpublishing, archiving, deleting and withdrawing are distinct actions and must be included in a grant where an Admin is expected to perform them.
8. Record actor, action, affected item/version, scope, timestamp and execution result. Preserve version history where applicable. Audit history provides traceability; it is not an approval gate.
9. **RMP-14 — Resolved (revised):** Community Admin never needs anyone's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to two normal Admins; once granted, they perform included operations without case-by-case Community Admin approval.

### HR profile registration and approval

1. HR applicants enter through a separate isolated URL that is not linked or directly exposed on the public website.
2. The applicant supplies the common identity/contact/LinkedIn fields and the relevant HR/organisation-specific information. Any additional HR-specific fields are determined by the application requirements.
3. The submission enters a pending HR-review state and is visible to Community Admin. It does not grant access to recruitment modules.
4. Community Admin reviews the profile, may forward it for internal review where needed, and approves or rejects the HR profile and its scoped recruitment-role grant.
5. Only after approval does the HR user receive the specifically granted recruitment modules and organisation-scoped permissions.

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

- **RMP-05 — Resolved:** HR searches only after the HR account and relevant candidate-search permission are approved. A Member's Recruiter-Ready Profile is discoverable only when the Member has enabled **Open to recruiters**.
- Each Member may maintain one structured Recruiter-Ready Profile and enter standard hiring details once rather than answering the same screening questions repeatedly.
- The Member controls discoverability through one **Open to recruiters** setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission can view the standard recruiter profile. The profile is not public and is not visible to other Members through recruiter visibility.
- Recruiter profile fields include professional identity (name, LinkedIn, resume/CV, current or most recent designation/employer); total and relevant experience and employment history; technical skills, education and certifications; current/last CTC and expected CTC (fixed/variable split where provided); notice period, serving-notice status, last working day and earliest joining date; current city/region, preferred locations, relocation and work-mode preferences; preferred role/employment type; and candidate email/mobile/WhatsApp.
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

Community Admin can delegate access to selected Admins by module, action and record scope. At most two normal Admins may hold selected delegated management permissions at a time. Delegated Admins must not gain global SuperAdmin access. Internal operational information is private by default; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a grant.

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

Normal Admins cannot grant or revoke permissions, change any Admin grant or sub-delegate. The five selectable delegation groups are user/account management, content management, community moderation, recruitment operations and Community Operations Centre operations. These are selection categories rather than blanket access; Community Admin names exact modules, actions, data/record scope and limits. At most two normal Admins may hold selected grants at a time. Recruitment-operations grants do not bypass HR-role or candidate-visibility controls. Finance, internal notes and sensitive personal/contact records require separate explicit inclusion.
- **RMP-06 — Resolved:** Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. At most two normal Admins may hold selected delegated management permissions at a time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate.
- Delegation uses five selectable permission groups: user and account management; content management; community moderation; recruitment operations; and Community Operations Centre operations. These are categories, not blanket grants. For each grant, Community Admin specifies the exact modules, actions, data/record scope and limits; groups may be partially granted. Once granted, Admins can execute included operations without case-by-case Community Admin signoff. Admins do not gain global SuperAdmin or permission-delegation authority. HR role/candidate personal-data access is not implied by recruitment operations; finance, internal notes and sensitive personal/contact records require separate explicit inclusion in a Community Operations Centre grant.
- Community Admin receives a real-time, platform-wide activity view and can identify recent meaningful Member participation over a **21-day rolling window**. The dashboard updates as qualifying events are recorded; the technical freshness/latency target must be specified during implementation.
- Initial meaningful activity categories are learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions. Do not use logins, raw clicks, time spent or post volume as activity measures; do not create a single composite score or public leaderboard under this decision. Exact qualifying event definitions, evidence/quality rules and any category weights remain open under **RMP-11 — Partially resolved**.
- Normal Admins may view activity analytics only within explicitly delegated scope; they do not inherit Community Admin's global real-time view.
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

**Follow-on specification:** Map every workflow to screen/route IDs, data fields, state transitions, approval events, audit events and acceptance tests. The Role × Module × Permission matrix defines the canonical access scope and owner decisions.

## Role × Module × Permission matrix

The canonical role, module, action and data-scope specification is maintained in [`governance/role-module-permission-matrix.md`](../governance/role-module-permission-matrix.md). This matrix defines default entitlements, account-state access gates, field-level data boundaries, delegated Admin scope, Community Admin authority and open owner decisions. Use it together with this workflow specification; do not duplicate the matrix here. It is a requirements document, not implementation evidence.
