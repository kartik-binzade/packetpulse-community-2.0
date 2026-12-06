# PacketPulse 2.0 — Role × Module × Permission Matrix

**Owner:** Product Owner  
**Status:** Living requirements; owner-approved decisions, open owner decisions and implementation-validation requirements are separated below  
**Created:** 2 December 2026  
**Purpose:** Define role entitlements, module boundaries, actions and data scope. Workflow behaviour remains in [`docs/user-flows.md`](../docs/user-flows.md); product policy remains in [`docs/product.md`](../docs/product.md).

> This is a product requirements specification, not evidence of implemented authorization. Access controls must be enforced server-side and validated against the actual application repository before being considered complete.

## 1. Permission model

PacketPulse must distinguish four concepts:

1. **Account state:** Pending, Approved, Rejected, Suspended or Deactivated.
2. **Role:** The user's assigned responsibility (Member, HR, Mentor / Instructor, Volunteer, Admin or Community Admin).
3. **Module entitlement:** Which product areas the role may access.
4. **Action and data scope:** What the user may do and which records/fields they may access.

Effective access is the intersection of account state, active role assignment, enabled module, action permission, record scope and applicable privacy/consent rules. A role name alone must not grant unrestricted access.

### Permission vocabulary

| Code | Permission | Meaning |
|---|---|---|
| V | View | Read or open an allowed record |
| C | Create | Create a record within permitted scope |
| U | Update | Modify a record within permitted scope |
| D | Delete / Archive | Delete or archive where policy permits |
| A | Approve | Make an approval decision |
| Pub | Publish | Make content available to its intended audience |
| Assign | Assign | Assign roles, tasks, owners, reviewers or resources within authority |
| Cfg | Configure / Manage | Change module settings, access or operational configuration |
| X | Export | Export an individual record or filtered batch |
| S | Scoped | Only assigned records, users, teams, organisations or spaces |
| O | Own | Only the user's own records |
| G | Global | Platform-wide scope |
| P | Public read | Read items explicitly published as public |
| — | None | No default permission |

Example: `V/C/U — S` means view, create and update only within assigned scope. Actions not listed require a separate grant.

## 2. Roles and account contexts

| Role / context | Primary responsibility | Access condition |
|---|---|---|
| Public visitor | Discover public content, published vacancy pages with recruiter contact details redacted, and Community Admin contact | No account required for public content |
| Member — Pending | Complete application, monitor status, and access public content plus published JDs with recruiter contact details redacted; cannot apply | Email/phone verified; approval pending |
| Member — Approved | Learn, practise, demonstrate skills, view published JDs including HR/recruiter contact details, apply to vacancies and contribute | Member approval completed |
| HR / Recruiter | Manage IT-domain vacancies and discover eligible candidates | Community Admin approval of HR user and relevant organisation; explicit recruitment grant |
| Mentor / Instructor | Provide assigned mentoring, technical guidance and instruction | One combined role; not available at initial registration. More than two years of relevant professional experience is the normal guideline for a Member-initiated request. Community Admin may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; this CA-initiated route is not restricted by the two-year guideline. The CA makes the final decision and assigns explicit learner/session scope |
| Volunteer | Support community operations and perform explicitly assigned moderation actions | Only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated; Community Admin makes the final appointment decision; onboarding is mandatory before moderation permissions; individual actions and assigned spaces are explicitly granted by Community Admin |
| Admin | Perform selected user, content and operational management delegated by Community Admin | Community Admin initially enables each selected module/action/data scope; once granted, Admin performs those operations without case-by-case Community Admin approval; remains a normal Admin, not Community Admin |
| Community Admin / SuperAdmin | Govern and operate the entire platform; platform-wide owner of users, content, permissions and operations | Highest platform authority; may act directly without anyone's approval and may initially delegate selected management permissions to up to two normal Admins |

Fresher and Experienced Professional are Member profile categories, not separate RBAC roles. A user must not receive elevated permissions simply by selecting a Member track or entering a job title. Mentor and Instructor are one combined role, **Mentor / Instructor**; there is no separate Instructor role or Instructor / Content Owner role. Content ownership is held by Admins within their assigned scope and by Community Admin globally.

## 3. Account-state access gates

Member approval is an intentional admission safeguard: it protects community quality by screening spam accounts and applications that do not appear aligned with the engineering-community purpose.

| Account state | Permitted access | Not permitted |
|---|---|---|
| Public visitor | Public blogs, public technical notes, public resources, published JDs with HR/recruiter email and phone redacted, and Community Admin public identity/contact | Protected Member, recruiter, moderation, administration and internal operations modules; no JD contact details or application access |
| Member — Pending | Own registration/application/status; public blogs, notes, resources and published JDs with HR/recruiter email and phone redacted; Community Admin contact | Protected community participation, practice, assessments, verified-skill features, candidate tools and internal modules; no JD contact details or application access until approved |
| Member — Approved | Member modules enabled for the account, published JD pages including HR/recruiter contact details, and application access subject to vacancy rules | HR, Mentor / Instructor, Moderator, Admin or SuperAdmin privileges unless separately assigned |
| HR — Pending | Application and status; public content | Recruitment dashboard, JD management, candidate search, resume access and recruiter exports |
| HR — Approved | Explicitly assigned HR/recruitment modules and organisation-scoped records | Other organisations' private records, internal operations and global platform administration; HR role alone does not include Admin content-management permissions |
| Admin — Pending | Application and status; public content | Admin dashboards, user administration and Community Operations Centre |
| Admin — Approved | Explicitly delegated modules, actions and record scope | Unassigned modules/data, global role control or SuperAdmin powers |
| Suspended / Deactivated | Minimum status, support or appeal route explicitly enabled | Normal protected modules and privileged actions |
| Rejected | Rejection/status information and any approved appeal or resubmission route | Protected modules |

**Public-content rule:** Pending Members may read only items explicitly published as Public. Public access to a resource does not make its authoring workspace, learning pathway, assessment, comments, community interaction or associated private records public.

External JD shares must resolve to the canonical PacketPulse JD URL. Published JD content is publicly readable by unauthenticated visitors and Pending Members, but recruiter/HR email addresses and phone/mobile/WhatsApp contact details are redacted from those views. Only Approved Members may view those contact details. Only Approved Members may apply; candidate discovery and candidate records remain restricted to approved HR users with the required permission and Member consent.

## 4. Role × module access matrix

`P` = public read; `O` = own records; `S` = assigned scope; `G` = global authority.

| Role / context | Public content & contact | Member account & profile | Learning, practice & assessments | Community & mentoring | Content authoring | Recruitment / JDs | Moderation | Platform governance | Community Operations Centre | Analytics & exports |
|---|---|---|---|---|---|---|---|---|---|---|
| Public visitor | P; contact Admin | — | P content only | — | — | P published JDs; HR/recruiter email and phone redacted | — | — | — | — |
| Member — Pending | P; contact Admin | V/C/U — O application only | P content only | — | — | P published JDs; HR/recruiter email and phone redacted; cannot apply | — | — | — | Own status only |
| Member — Approved | P | V/C/U — O | V/use; attempt own assessments; view own evidence | V/C/U — own contributions and permitted spaces | — unless separately assigned Admin content ownership | View published JDs including HR/recruiter contact details; apply | — | — | — | Own progress; no data-export permission; may download own assessment certificates only |
| HR — Approved | P | Own HR/organisation records; candidate V only if eligible and consented | P content unless separately Member | — unless separately Member | Draft/manage own organisation's JD data within HR grant; submit JD content changes/publication/removal to Community Admin unless the same account separately holds an explicit Admin content-management grant for that JD scope | V/C/U — S to own organisation's JDs; candidate discovery within grant | — | — | — | Own recruitment reporting; candidate export only after Community Admin approves/enables the feature and only for eligible, Approved, relevant-skill-evidence candidates who enabled Open to recruiters |
| Mentor / Instructor — Assigned | P | Assigned mentee/learner fields only where needed and permitted | Own Member access only if separately assigned; assigned teaching and mentoring context | V/C/U — S mentoring/instruction sessions and assigned spaces | No content ownership; may submit content proposals/drafts for review | — unless separately HR | — unless separately Moderator | — | Assigned session/task records if granted | Assigned mentoring/instruction measures if granted |
| Volunteer — Assigned | P | Minimum identity data needed for assigned work | Own Member access only if separately assigned | Assigned Volunteer duties and only explicitly granted actions in assigned spaces | — unless separately assigned | — | Hide/restore content and lock/unlock discussions only where individually granted and within assigned spaces; no permanent deletion or Member-account sanctions | — | Assigned Volunteer tasks/resources if granted | Assigned-scope moderation measures if granted |
| Admin — Delegated | P | V/C/U/A only for explicitly delegated user-management actions and S | Only delegated modules/actions and S | Only delegated modules/actions and S | Content owner for assigned items; may create/edit/publish/unpublish/archive/remove only when those actions and content scopes were initially delegated; no case-by-case Community Admin approval within the grant | Only delegated recruitment operations and S | Only delegated moderation actions and S | No global authority; narrow explicit grants only; cannot change own grants, grant/revoke/change Admin permissions or sub-delegate | V/C/U/A/Pub/X only for delegated modules/actions and S | Scoped V/X where delegated |
| Community Admin / SuperAdmin | P | G | G | G | Global content owner; may create, edit, publish, unpublish, archive and remove directly | G | G | G | G | G |

### Role composition and multi-role account procedure

**Owner-confirmed: one account may hold multiple roles simultaneously.** Each person keeps one account and one Member identity; additional responsibilities are represented by separately approved role grants, not duplicate accounts.

1. The authenticated user requests an additional role through the account's role-access workflow, selecting the role and stating its purpose. The request collects only the role-specific eligibility, organisation, qualification and scope information needed for review.
2. The request is recorded as Pending and routed to Community Admin. Existing active roles and permissions remain unchanged while the request is pending or if it is rejected.
3. Community Admin reviews eligibility and approves or rejects the requested role. Approval creates a separate active grant with role, module/action permissions, record/data scope, approver, decision time and any review/expiry condition. The combined Mentor / Instructor role is requested and granted as one role.
4. The user is notified of the decision. The user may request removal of an additional role; Community Admin may revoke a grant. Grant, approval, rejection, scope change and revocation events remain in the audit history.
5. Effective permissions are calculated from active, explicitly approved role grants and any separately delegated grants. Permissions do not become global merely because roles are combined; record scopes stay bounded, and explicit denials and privacy/consent rules take precedence.
6. Role selection, profile claims, job title, course completion or an existing role never self-grant another role. The Member-approval delegation (`member.approve`) does not by itself delegate authority to assign additional roles.

## 5. Module action and data-scope rules

### 5.1 Public site and published content
- Public visitors and pending Members may view only items explicitly published as Public.
- Public access includes public blogs, public technical notes, public resources.
- Draft, scheduled, internal, restricted or unpublished content is not public.
- For managed community content assets—including Courses, Learning Resources and Blogs—Community Admin may directly create, edit, publish, unpublish, archive or remove content without approval from anyone. Admins may perform only the content types and actions explicitly enabled for them by Community Admin, within the specified module/space/record scope; those delegated actions do not need case-by-case Community Admin approval. Ordinary Q&A, discussion and community participation remain governed by their separate permissions. Users without the relevant management permission submit content or change requests to Community Admin or an authorised Admin.

### 5.2 Member profile and approval
- Members may view and update their own permitted profile/application data.
- Pending Members may submit required information and view application status; this does not grant protected-module access.
- **RMP-09 — Partially resolved:** The owner-confirmed two-stage Member registration/profile flow, exact core field labels and identifiers, Fresher/Experienced Professional categories, qualifying professional-experience rules, mandatory LinkedIn and Member resume requirements, separate optional institute-training and official-certification sections, email/password login and non-Community-Admin password-recovery choices are specified in [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md). Every registration path must enforce valid/receiving email and disposable-domain checks plus separate email and phone OTP verification. Stage 2 profile submission and Member approval are required before protected access. Resume parsing remains optional and requires Member review/correction; Admin checks submitted professional details against LinkedIn where visible. HR applications do not require a resume; Admin profiles may provide one optionally. This matrix records the access and role boundary; the linked RMP-09 document is the single source for field-level requirements. Community Admin emergency recovery follows the separate RMP-03 specification.
- Community Admin has global account-administration authority.
- **User-management delegation:** Community Admin has direct authority over user and account administration and may initially delegate selected user-management actions, including `member.approve`, to up to two normal Admins. Each grant must identify the exact action, user/record scope and applicable module; be explicit, revocable by Community Admin and auditable. Once granted, the Admin performs that user-management operation without case-by-case Community Admin approval. General Admin status alone grants no user-management authority. Only Community Admin may create, change, scope or revoke Admin permission grants. Normal Admins cannot change their own grants, alter another Admin's permissions or sub-delegate.
- HR sees candidate information only as allowed by recruiter visibility, consent and the specific HR grant.
- Mentor / Instructor role holders and Volunteers receive only the profile fields needed for assigned work.
- HR, Admin, Mentor / Instructor and Volunteer role grants require explicit Community Admin approval and defined scope. HR approval includes review of the owner-approved HR application field contract in [Users, Screens & Page Flows](../docs/user-flows.md), relevant organisation details and explicit recruitment module grants. Volunteer may be requested or nominated only after the Member has remained Approved for at least 24 hours from the Member profile approval timestamp (not account creation); eligibility is also based on constructive participation, good conduct, reliability and willingness to help. The approved Volunteer request form uses required Areas Where I Can Help and Motivation and Proposed Contribution prompts, with optional adaptable supporting details; existing Member profile and resume information is reused. Community Admin makes the final appointment decision and grants the initial volunteer scope.
- Mentor and Instructor are one combined role. Mentor / Instructor is not an initial registration option: public registration creates a Member account. More than two years of relevant professional experience is the normal guideline for a Member-initiated request. Community Admin may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; this CA-initiated route is not restricted by the two-year guideline. The CA makes the final appointment decision and grants explicit learner/session scope. For Volunteer, only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated; Community Admin checks constructive participation, good conduct, reliability and willingness to help, then grants the initial volunteer scope. The owner-approved flexible Volunteer request / nomination intake is defined in User Flows and RMP-03. Existing onboarding and scoped moderation safeguards remain mandatory.

### 5.3 Learning, practice, assessment and skill evidence
- Approved Members may consume learning content, complete practice, attempt assessments and view their own outcomes.
- Pending Members may read only public blogs, public technical notes and public resources. Courses, learning paths and interactive learning content are not included in the confirmed pending-access allowance unless explicitly approved as public.
- A Member may skip concept-learning content where the learning path permits, but cannot bypass required assessment criteria for a verified skill or badge.
- Holders of the Mentor / Instructor role may deliver assigned teaching, mentoring and technical-guidance sessions. They are not content owners and do not receive content publication, removal or modification authority through this role. Assessment authoring, grading, overrides and result publication require separate explicit permission; none is implied by the Mentor / Instructor title.
- HR may use eligible assessment evidence for candidate filtering but cannot edit assessment attempts, grades, evidence or verified-skill status.
- A verified skill/badge requires a real evidence record and defined criteria.

### 5.4 Community participation and mentoring

- Approved Members may create and manage their own permitted contributions and participate in enabled community spaces.
- **Volunteer is the sole community-support and moderation role name.** There is no separate Moderator role.
- Only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated as a Volunteer. The CA considers constructive participation, good conduct, reliability, willingness to help and ability to follow community guidelines.
- Appointment is decided by Community Admin. Before moderation access is activated, the Volunteer must accept the responsibilities/guidelines, acknowledge confidentiality, complete orientation and receive explicit individual action and community-space grants.
- Volunteer permissions are limited to assigned community spaces and are enforced server-side. Different grants do not create a Volunteer hierarchy.
- Where explicitly granted, Volunteers may review reports, hide/restore content, lock/unlock discussions, assist Members and escalate incidents. Hiding content requires a reason; hidden content remains recoverable.
- Volunteers cannot permanently delete content, suspend/deactivate/restrict Member accounts, change roles, grant or revoke permissions, administer accounts globally, change platform configuration or access Finance/restricted HR records without a separate applicable approval.
- A Volunteer who wishes to challenge, reverse or modify another Volunteer's moderation action must notify Community Admin and obtain approval before the action is changed. The CA reviews the original action and proposed change; the original action, challenge, decision, reason and timestamps are logged.
- The first Volunteer review is due 15 days after appointment; subsequent reviews are due every 90 days. Additional reviews may be initiated by the CA at any time. Automatic reminders and upcoming/due/overdue review visibility are required.
- Volunteer appointments have no fixed expiry. A Volunteer resigns by informing the CA through WhatsApp or email; immediate resignation is allowed and no mandatory notice period applies. Associated permissions and assigned-space access must be revoked when the appointment ends.
- The CA may suspend some or all Volunteer permissions, modify responsibilities, reinstate permissions after review or revoke the appointment. Preserve the audit history. Revoking Volunteer status does not automatically revoke Approved Member status.
- Detailed approved lifecycle and Community Admin rules are maintained in [RMP-03 — Volunteer & Community Admin Governance](rmp-03-volunteer-community-admin-governance.md).

### 5.5 Content ownership and delegated content management
- **Content owners are Admins within their explicitly assigned content scope and Community Admin globally.** There is no separate Instructor / Content Owner role. Mentor / Instructor, Member, HR and Volunteer do not become content owners merely by contributing.
- Community Admin can directly create, edit, publish, unpublish, archive, withdraw or remove any platform content. Community Admin actions do not require approval from another person or role.
- Community Admin may initially delegate selected content-management actions to up to two normal Admins. A grant must specify the content types/modules (for example, Courses, Learning Resources or Blogs), spaces or records, permitted actions (for example create, edit, publish, unpublish, archive or remove), and any limits. Each content type and action may be delegated separately. The grant is explicit, revocable by Community Admin and recorded in the audit history.
- Once an Admin has been granted a content-management action for a defined scope, that Admin may perform the action within that scope without requesting case-by-case Community Admin approval. This is pre-delegated authority, not an approval request. The Admin remains a normal Admin and gains no global or Community Admin authority.
- Admins may manage only the items and actions included in their active grant. Actions outside the grant must be referred to Community Admin or submitted for a separate permission grant. Only Community Admin may create, change, scope or revoke Admin permission grants. Normal Admins cannot change their own grants, alter another Admin's permissions or sub-delegate.
- Modification includes changes to body text, media, attachments, title, descriptive metadata, tags, links, audience and visibility. Publishing, unpublishing, archiving, deleting and withdrawing are distinct management actions and must be granted explicitly where applicable. HR vacancy lifecycle metadata (deadline, fulfilled, paused, closed, cancelled or expired) remains separate from JD content changes.
- For managed community content assets—including Courses, Learning Resources and Blogs—only Community Admin or a normal Admin with the applicable explicit, active content-management grant may create or publish. Members, HR users, Mentors / Instructors, Volunteers and other contributors may submit content or change requests where their role permits. Their contribution permission does not grant content-management or publication authority. This restriction does not by itself change ordinary Q&A, discussion and community participation permissions. If they do not hold an applicable grant, Community Admin or an authorised Admin performs the management action.
- Record the actor, action, affected item/version, scope, timestamp and execution outcome. Preserve version history where content is modified or removed. This audit record provides traceability; it is not an approval gate.

### 5.6 HR recruitment and job descriptions
- HR users may prepare and manage JDs belonging to their approved organisation and assigned recruitment scope.
- Raw JD text may be automatically structured, but HR must review and confirm the result before submitting JD content for Community Admin action or to an Admin with an explicit JD content-management grant. Missing values remain blank or flagged; the system must not invent them.
- HR users may prepare and submit JD content for Community Admin action. HR role alone does not include delegated Admin content-management authority, so HR cannot directly publish, modify or remove JD content unless the account separately receives an explicit Admin grant for that JD scope. Community Admin may perform the action directly or assign it to an Admin whose grant covers the relevant JD content; that Admin then acts without case-by-case Community Admin approval.
- Only approved IT-domain vacancies may be published. The recruitment taxonomy uses broad, extendable job families rather than a closed list of exact designations: (1) Network Engineering, Network Operations and Support (including NOC, routing/switching, WAN and SD-WAN); (2) Network Security and Security Operations (including firewall, VPN, access control and security operations); (3) Systems and Infrastructure (including Windows/Linux administration, servers, virtualization, storage and data-centre operations); (4) Cloud and Platform Infrastructure (including cloud operations and cloud networking); (5) DevOps, Site Reliability and IT Automation (including infrastructure automation, configuration management, monitoring and platform operations); (6) IT Support and Service Management (including help desk, desktop, endpoint and field support); and (7) Other Related IT Technical Operations.
- The structured job family supports discovery/filtering, but the exact role/designation remains flexible and may be entered as a custom title. Optional specialization and seniority/level fields capture distinctions such as Network Engineer L1, Network Engineer L2, Senior Network Engineer or Firewall Engineer L3. Do not reject an otherwise in-scope IT vacancy only because its exact title is not present in a predefined list. The taxonomy can be extended as new relevant IT operations roles emerge.
- Pure software/application-development vacancies remain outside the intended scope and must not be published. DevOps, SRE, infrastructure engineering and automation roles remain in scope when their primary duties concern infrastructure, platforms, reliability or IT operations rather than application/software feature development.
- Published JDs may be shared externally, but links must resolve to the canonical PacketPulse JD page. Public visitors and Pending Members may read published vacancy details, but HR/recruiter email addresses and phone/mobile/WhatsApp details must be redacted. Only Approved Members may view those contact details and apply. Do not expose the raw JD source publicly; create a public-safe JD representation and enforce contact-field access server-side, not only through visual hiding.
- HR can revise deadlines/status and mark a requirement fulfilled, closed, cancelled, paused or expired as separate operational vacancy metadata within its approved recruitment scope. Those workflow updates do not authorise JD text/content changes or publication, unpublishing or removal; those content-management actions must be performed by Community Admin or an Admin with the corresponding explicit content grant.
- Reopening a vacancy must preserve the previous version/history.
- HR discovers candidates only through permitted filters and Member visibility/consent. Assessment filtering must distinguish self-declared claims from recorded results and verified skills.
- HR cannot approve Members, alter Member profiles, award badges or change assessment results.

### 5.7 Recruiter-ready profile and candidate-data visibility

To reduce repetitive screening questions, each Member may maintain one structured **Recruiter-Ready Profile** and update it over time. The Member controls discoverability through one explicit **Open to recruiters** setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission may view the standard hiring fields below. The information is not public and is not visible to other Members merely because recruiter visibility is enabled.

| Recruiter profile field group | Fields | HR / Recruiter access |
|---|---|---|
| Professional identity | Name, LinkedIn profile, resume/CV, current or most recent designation and employer | Visible for recruiter-visible Members |
| Experience and employment | Total and relevant experience, employment history and role responsibilities | Visible for recruiter-visible Members |
| Skills and qualifications | Technical skills, technologies/platforms, education and certifications; assessment outcomes and verified skills remain separately labelled | Visible for recruiter-visible Members within recruitment purpose |
| Compensation | Current or last CTC, fixed/variable split where provided, and expected CTC or range | Visible for recruiter-visible Members; candidate-supplied and may be left blank |
| Availability | Notice period, whether notice is being served, last working day and earliest joining/availability date | Visible for recruiter-visible Members; candidate-supplied |
| Location and work preferences | Current city/region, preferred locations, relocation preference, remote/hybrid/onsite preference, preferred role and employment type | Visible for recruiter-visible Members; do not expose a precise residential address |
| Contact | Candidate email and primary mobile/WhatsApp number | Visible for recruiter-visible Members; not public |

- One profile-level opt-in controls visibility of the standard recruiter profile; field-by-field consent prompts are not required for each normal hiring field. Members may leave a field blank, update the profile or turn recruiter visibility off.
- HR users may access these details only after HR approval, within their assigned organisation, recruitment permissions and permitted purpose. Candidate discovery and sensitive profile access must be traceable.
- Candidate-provided information must be labelled as self-declared unless independently supported. Assessment outcomes, verified skills, certifications and employment evidence must retain their separate evidence/status labels.
- Exact home/residential address, date of birth, government identity numbers/documents and alternate personal contacts are excluded from the standard recruiter profile and are not disclosed to HR by default.

**G (global) does not mean unrestricted publication.** Community Admin may administer platform records and exports, but personal-data handling, retention, deletion and disclosure must still follow applicable law and recorded product policy. Authentication secrets and credentials are never ordinary export fields.

### 5.8 Moderation

- Volunteers may review reports and perform only the individual moderation actions explicitly granted by Community Admin, and only within assigned community spaces.
- Where granted, Volunteer actions may include hiding/restoring recoverable content and locking/unlocking discussions. A reason is required when content is hidden.
- Volunteers cannot permanently delete content or suspend, deactivate or restrict Member accounts; they cannot change Member roles or permissions.
- There is no hierarchy between Volunteers. A Volunteer challenging or seeking to reverse another Volunteer's moderation action must notify Community Admin and obtain CA approval before the original action is modified or reversed.
- Community Admin retains final authority over moderation conflicts, serious incidents and global moderation. Threats, harassment, repeated abuse, privacy violations, account compromise and disputes involving a Volunteer must be escalated to a CA.
- Every moderation action, challenge, approval, restoration/reversal and escalation must be auditable, including actor, target, space, action, reason, timestamp, decision and outcome.
- Member account sanctions, role removals, high-impact takedowns and permanent deletion remain outside Volunteer permissions and are reserved to Community Admin or a specifically delegated higher-level grant where the applicable policy permits.

### 5.9 Platform governance and module configuration
- Community Admin can directly manage users, roles, permissions, module availability, content, analytics and Community Operations Centre functions without approval from anyone.
- **RMP-06 — Resolved:** Community Admin alone may create, issue, change, scope, renew or revoke Admin permission grants. At most two normal Admins may hold selected delegated management permissions at a time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate any part of their authority.
- Delegation is organised into five selectable permission groups: (1) user and account management; (2) content management; (3) community moderation; (4) recruitment operations; and (5) Community Operations Centre operations. These groups are categories for selecting permissions, not blanket grants. For each grant, Community Admin specifies the exact module, action, data/record scope and any limits. A group may be granted partially; no action or record access is implied merely by the group name.
- Once granted, an Admin performs included operations without case-by-case Community Admin approval. The Admin remains a normal Admin and has no global, SuperAdmin or permission-delegation authority.
- Role/permission administration, creating or revoking Admin grants, global policy/security configuration and sub-delegation remain Community Admin-only. HR permissions and access to candidate personal data are not implied by a recruitment-operations grant. Finance, internal notes and sensitive personal/contact records in the Community Operations Centre require their own explicit inclusion in a grant.
- HR, Mentor / Instructor role holders and Volunteers cannot grant themselves or others elevated permissions.
- Module availability and per-user access are separate controls: a module may be enabled platform-wide while still restricted to approved roles.
- **RMP-03 Community Admin governance:** PacketPulse permits at most five active CAs and starts with one. The sole initial CA account is `kartikbinzade@gmail.com`. The founder identity allowlist is `kartikbinzade@gmail.com`, `packetpulse25@gmail.com` and `packetpulse@outlook.com`; the three addresses are controlled by three different people and do not automatically create three CA accounts. Additional CA candidates must be Approved Members who already hold Volunteer status and have completed Volunteer onboarding. CA appointment/removal requires authorization by another CA, with the initial single-CA bootstrap exception allowing the first CA to authorize appointment of the second. At least one CA must remain active; a sole CA must arrange an eligible replacement before resignation takes effect. Emergency recovery, only when an actual issue occurs, requires two of the three founder identities to approve independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. Recovery attempts and actions are audited; ordinary Admins, Volunteers and developers cannot independently authorize recovery. Full rules are in [RMP-03 governance](rmp-03-volunteer-community-admin-governance.md).

### 5.10 Community Operations Centre
Community Admin has global access to the operational workspace, including:
- Internal team, volunteers, responsibilities and contact records.
- Internal resources and operational records.
- Content planning and scheduling.
- Sessions, mentoring, training, webinars and events.
- Finance records and operational finance management.
- Internal notes, meeting records and documentation.
- Blogs, technical notes and other community content operations.
- Internal tasks, ownership, deadlines and team coordination.

Admins may receive Community Operations Centre access only through an explicit grant naming the modules, actions and records. Tasks, events, resources and team coordination may be selected separately. Finance, internal notes and sensitive personal/contact records are excluded unless Community Admin explicitly includes the relevant data/action scope. Other roles receive no internal-operations access unless separately delegated.

#### Finance management — RMP-12 (OPEN — partially resolved; developer review pending)

- **Finance ownership:** Community Admin has full access to the Finance area and owns finance configuration, transaction records and operational management.
- **Delegated dashboard viewing:** Community Admin may grant a named normal Admin the specific read-only `finance.dashboard.view` permission. No Admin sees finance information by default. The grant is individually assigned, explicitly scoped and revocable by Community Admin. Dashboard viewing alone does not permit creating, editing, deleting, verifying, reconciling, refunding, exporting transactions or changing payment instructions. It does not grant access to other finance actions or records beyond the stated dashboard scope.
- **Platform-collected user fees:** Fees collected from Members for PacketPulse services must be reflected accurately in the Finance ledger, linked to the relevant Member and service/purpose, using the actual transaction amount and status. Do not create duplicate manual entries for the same platform fee.
- **Payment gateway and payment methods:** Integrate an approved payment gateway for platform-collected service fees. The gateway executes the payment and settlement; PacketPulse does not hold funds or operate a wallet. Use gateway-generated payment links or traceable UPI/QR/bank payment instructions that the gateway can identify and verify. Community Admin maintains the payment configuration. A static UPI ID or direct bank transfer outside the gateway cannot be assumed to be automatically verifiable; do not mark it as paid unless an authorised gateway/bank integration provides confirmation. Keep any unsupported direct-transfer route disabled or separately governed until a reliable verification/reconciliation method is defined.
- **External transactions:** Community Admin may manually add and manage transactions made outside PacketPulse, including lab-session and other community/service-related income or expenses. The record must distinguish the actual transaction date/time from the time the record was entered into PacketPulse.
- **Minimum transaction record:** Internal transaction ID; transaction source (platform-collected or manually recorded external); income/expense direction; actual amount and currency; transaction date/time; recording date/time; purpose/service/event; related Member or counterparty where applicable; payment method; UPI reference/UTR or bank transaction reference where available; status; supporting receipt/invoice/proof where available; and the actor who created or changed the record.
- **Invoice and receipt delivery:** Generate or obtain an invoice/receipt for each applicable income transaction. Email the Member/payer's copy to their registered email address and send a copy to PacketPulse's official email, **packetpulse@outlook.com**. Every income and expense invoice/document must also be sent or forwarded to the official email for central recordkeeping. For expenses, retain the supplier-issued invoice and associate it with the relevant expense record; Community Admin may upload it when received outside the platform. Store invoice number/document reference, linked transaction, recipient, sent/received timestamp and delivery status. Do not expose one Member's invoice to another Member.
- **Automatic payment verification:** For gateway-routed payments, update payment status automatically from an authenticated server-to-server gateway notification/webhook or a server-side gateway status check. Verify the notification's authenticity and match the gateway transaction/order ID, amount, currency, Member and service before marking the transaction successful. Processing must be idempotent so duplicate notifications cannot create duplicate ledger entries or invoices. Browser redirects, client-side success messages, screenshots or Member-submitted references alone are not proof of payment. Failed, cancelled, expired, pending and refunded states must remain distinct. Gateway selection and provider-specific integration details remain to be specified.
- **Audit and truthfulness:** Record creation, edits, status changes and access grants are auditable; retain gateway transaction/reference IDs and verification timestamps.
- **Boundary:** Initial scope includes transaction recording, tracking and reporting, plus integration with a payment gateway for platform-collected fees and automated payment verification. The gateway performs the actual payment processing/settlement; PacketPulse does not hold funds, initiate bank transfers itself or operate a wallet. External transactions made outside PacketPulse remain manually recorded by Community Admin unless a separate supported integration is approved. Arbitrary static UPI/account transfers must not be labelled automatically verified without a gateway/bank confirmation source. Budgets, reimbursement workflows, refunds/chargebacks, formal invoice numbering/tax fields and accounting/tax reporting require separate owner decisions; invoice/receipt generation and email delivery are included for applicable income transactions.

### 5.11 Analytics
- Community Admin: platform-wide analytics.
- Admin: analytics within delegated scope.
- HR: its organisation's recruitment/JD/candidate workflow analytics.
- Mentor / Instructor role holders: assigned teaching/mentoring measures only when granted.
- Moderator: assigned operational measures only when granted.
- Member: own progress and evidence.
- **RMP-11 — Partially resolved:** Use one **21-day rolling activity window** to identify recent, meaningful Member participation, reflecting that much of the community consists of working professionals who may have limited time for learning and practice. Community Admin receives a **real-time, platform-wide activity view** that updates as qualifying events are recorded; the technical freshness/latency target remains to be specified during implementation. Measure outcomes and useful participation—learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions—rather than logins, raw clicks, time spent or post volume. Do not create a single composite score or public leaderboard under this decision. Exact qualifying event definitions, evidence/quality rules and any category weighting remain open. Normal Admin analytics, if delegated, stay limited to the explicitly granted scope and do not inherit Community Admin's global view.

### 5.12 Exports
- **Community Admin:** may export any platform record and every available detail field across all modules and data categories, including sensitive personal, recruitment, finance and operational records. This authority has no internal role-, module-, organisation-, candidate- or record-scope restriction. It is an export authority, not permission to publish or disclose the exported data externally. Applicable legal obligations and secure handling still apply.
- **HR / Recruiter:** may export its own JDs and organisation records. Candidate export is available only after Community Admin explicitly approves and enables the candidate-export feature for the relevant HR account/organisation. The export may include only candidates who (1) have an Approved Member account, (2) are eligible for the relevant vacancy/recruitment criteria, (3) meet the relevant skill requirements based on recorded assessment or verified-skill evidence rather than self-declared claims alone, and (4) have enabled **Open to recruiters**. HR must also hold the relevant approved candidate-search/recruitment permission and remain within its approved organisation and permitted purpose. The Community Admin approval enables the HR export capability; no separate per-export approval is implied by this decision.
- **Admin:** may export only records and fields within explicitly delegated scope.
- **Member:** has no general data-export permission and cannot export their profile, personal records or bulk data. A Member may download only their own assessment certificate(s) issued by PacketPulse; certificate download is not a general export entitlement.
- Other roles have no default bulk-export permission.
- Every export records actor, time, scope, filters, data categories and outcome. Downloads must use secure access controls and expiry; audit logging applies to Community Admin exports as well as all other exports.
- Passwords, password hashes, session tokens, API keys, secret keys and other authentication secrets remain non-exportable security material.

### Member account deletion
- A Member who wants to delete their account must notify Community Admin and request deletion.
- Account deletion must not occur automatically on the Member's request; explicit Community Admin approval is required before deletion is carried out.
- Record the request, decision, approving authority, execution time and outcome in the audit history.
- After Community Admin approves and executes account deletion, remove the Member's account and profile data from live systems. Retain the deletion-related audit and security records for **90 calendar days from the recorded deletion-execution timestamp**, then purge them. Backup copies containing deleted data may remain only until their scheduled expiry, and never beyond the 90-day post-deletion window. **Recommended backup lifecycle:** create encrypted daily incremental backups or snapshots and a weekly full backup; maintain a rolling 90-day retention window and at least one isolated, immutable copy; automatically verify backup integrity; and conduct a sample restore test quarterly. Apply backup expiry automatically. Before any restored backup is returned to service, reapply approved account-deletion records created after that backup's timestamp so deleted accounts/data are not resurrected. Only Community Admin may view, search, export or initiate restoration of retained post-deletion audit, backup and security records. Normal Admins, HR and all other roles have no access. Automated backup, verification and expiry jobs may use narrowly scoped non-interactive service identities limited to those functions; they must not provide human browsing or restore access. Log every Community Admin access and restore action.

### 5.13 Audit history
Audit events record actor, action, target, timestamp, result and relevant scope. Sensitive events include approval/rejection, role and permission changes, module configuration, relevant profile/resume access, JD publishing/status changes, moderation, finance changes, exports, deletion and suspension. Community Admin can review global history; Admins can review only delegated scope. Actors cannot silently alter the audit history of their own actions.

## 6. Decision and status register

### Owner-confirmed requirements

- **RMP-01 — Resolved:** Community Admin is the authority for Member approval and may delegate the specific `member.approve` action to a trusted Admin. The grant must be explicit, scoped, revocable by Community Admin and auditable. General Admin status does not include approval rights, and delegated Admins cannot sub-delegate this permission.
- **RMP-02 — Resolved:** One account may hold multiple roles simultaneously. Each additional role requires a user request or explicit assignment, Community Admin review and approval, and a separate, scoped, auditable role grant. Existing permissions remain unchanged until approval; active role grants do not create automatic global access.
- Mentor and Instructor are one combined role: **Mentor / Instructor**. No separate Instructor or Instructor / Content Owner role exists.
- **RMP-03 — Resolved (owner-approved 4 December 2026; Mentor / Instructor clarification approved 6 December 2026):** Mentor / Instructor is not selectable at initial registration. More than two years of relevant professional experience is the normal guideline for a Member-initiated request. The CA may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; the CA-initiated route is not restricted by the two-year guideline. The CA makes the final appointment decision and approves explicit scope. Volunteer is the sole community-support/moderation role name; only Approved Members with at least 24 hours elapsed since Member profile approval (not account creation) are eligible for Member-initiated requests and CA nominations. The approved Volunteer lifecycle includes onboarding and confidentiality acknowledgement, individually assigned actions and spaces, scoped reversible moderation (hide/restore content and lock/unlock discussions where granted), CA approval before one Volunteer reverses another Volunteer's moderation action, no Volunteer account sanctions or permanent deletion, 15-day initial and 90-day recurring reviews with automatic reminders, no fixed appointment expiry, WhatsApp/email resignation, and CA-controlled suspension/revocation. CA governance is limited to five active CAs, starts with `kartikbinzade@gmail.com` as the sole initial CA, requires an Approved Member who is already an onboarded Volunteer for additional appointments, applies the agreed CA appointment/removal and continuity safeguards, and uses two-of-three independent founder authorization (authenticator-app MFA or email OTP) for emergency recovery; authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. See [the full RMP-03 governance specification](rmp-03-volunteer-community-admin-governance.md).
- **RMP-08 — Resolved (revised):** Community Admin directly manages all platform content without approval from anyone. Community Admin may grant normal Admins selected content-management actions for defined scopes; after the grant, those Admins act without per-action Community Admin approval. Content ownership and management permissions remain limited to their granted scope.
- **RMP-14 — Resolved (revised):** Community Admin is the highest authority and never needs another person's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to two normal Admins. The initial delegation is the authorisation; actions within the grant do not need further approval. Admins remain normal Admins and cannot exceed or sub-delegate their grant.
- Member approval is mandatory before full protected-module access.
- Public registration creates a Member account only and follows the two-stage Member registration/profile flow. The precise fields, stable identifiers, category rules, login and recovery behavior are in [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md). HR applicants use a separate isolated URL not linked from the public website and require Community Admin review/approval.
- **RMP-09 — Partially resolved:** The owner-confirmed two-stage Member registration/profile flow, core field labels and identifiers, Fresher/Experienced Professional categories, mandatory LinkedIn requirement, email/password login and non-Community-Admin password-recovery choices are specified in [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md). Every registration path enforces email syntax/receiving-domain and disposable-domain checks plus separate email and phone OTP verification. Stage 2 submission and Member approval are required before protected access. Optional resume parsing requires Member review/correction; Admin reviews profile details and checks professional claims against LinkedIn where visible. This matrix records access and role boundaries; the linked RMP-09 specification is the single source for detailed field definitions.
- Pending Members may read public blogs, public notes, public resources and published JD pages. Published JD pages shown to the public and Pending Members must redact HR/recruiter email addresses and phone/mobile/WhatsApp details; only Approved Members may view those contact details. Application remains restricted to Approved Members.
- HR and Admin users require Community Admin approval before their respective access is granted.
- **RMP-07 — Resolved:** HR recruitment covers broad IT technical and operations job families: Network Engineering / Network Operations / Support; Network Security / Security Operations; Systems / Infrastructure; Cloud / Platform Infrastructure; DevOps / Site Reliability / IT Automation; IT Support / Service Management; and Other Related IT Technical Operations. This is an extendable family taxonomy, not a fixed list of exact designations. The JD preserves a flexible role/designation title, with optional specialization and seniority/level (for example Network Engineer L1/L2 or Senior Network Engineer). Pure software/application-development vacancies remain excluded; infrastructure, platform, reliability and IT-automation roles remain eligible when their primary duties fit those areas.
- HR can manage JDs, review structured JD formatting, set deadlines and fulfilment status, and reopen/revise a later requirement while preserving history.
- HR candidate discovery supports role, technology/vendor, experience, location and relevant assessment-result filtering.
- **RMP-04 — Resolved:** Community Admin identity is visible to everyone. Only signed-in users with a verified PacketPulse account may send in-platform messages, subject to anti-abuse controls. Unauthenticated public visitors cannot message through PacketPulse; they may use the published official email `packetpulse@outlook.com`.
- **RMP-05 — Resolved:** Members maintain a single Recruiter-Ready Profile and control discoverability through one **Open to recruiters** setting. When enabled, approved HR / Recruiter users with relevant candidate-search permission can view standard hiring details, including resume/LinkedIn, professional history, skills/qualifications, current or last CTC and expected CTC, notice/availability, current and preferred city/region, work preferences, and candidate email/mobile/WhatsApp. Fields may be left blank or updated. The profile is not public; precise home address, date of birth, government IDs/documents and alternate personal contacts remain excluded by default. Self-declared details are distinguished from independently verified evidence.
- Community Admin has global platform and Community Operations Centre authority.
- Admins may receive scoped access to selected operational modules.
- **RMP-10 — Resolved:** Community Admin may export all available platform records and detail fields across all modules and data categories without internal role/module/record-scope restrictions; exports remain auditable and authentication secrets remain excluded. HR candidate export requires explicit Community Admin approval to enable the feature for the relevant HR account/organisation and is limited to eligible, Approved Members with relevant assessed/verified skill evidence who have enabled Open to recruiters. Members have no general export permission and may download only their own assessment certificates. A Member must notify Community Admin to request account deletion; Community Admin approval is required before deletion. After execution, remove account/profile data from live systems; retain deletion-related audit and security records for 90 calendar days from the deletion timestamp, then purge. Use encrypted daily incremental/snapshot backups and weekly full backups, a rolling 90-day window, an isolated immutable copy, automated integrity checks and quarterly sample restore tests; reapply deletion records before any restore is put back into service. Only Community Admin may access retained post-deletion records or initiate restoration; automated backup/expiry jobs use restricted non-interactive service identities.
- **RMP-13 — Resolved:** Published JD pages are publicly readable through the canonical PacketPulse URL. Public visitors and Pending Members see a public-safe version with HR/recruiter email addresses and phone/mobile/WhatsApp contact details redacted. Only Approved Members can view those contact details. Applying to a published vacancy is restricted to Approved Members. HR must review the structured JD before publication; the raw JD source is not published directly. Contact-detail access must be enforced server-side, not merely hidden in the interface.

### Proposed defaults in this first matrix
- Publish the official Community Admin email as the public visitor contact route; keep in-platform messaging limited to signed-in users with verified accounts and anti-abuse controls.
- Use deny-by-default permissions and assigned record/data scopes.
- Candidate email and primary mobile/WhatsApp are visible to approved HR only when the Member enables **Open to recruiters**. Exact home/residential address, alternate personal contacts, date of birth and government identity numbers/documents remain excluded from the standard recruiter profile.
- Volunteer governance is owner-approved under RMP-03: individual action grants, assigned spaces, recoverable moderation, CA approval for cross-Volunteer moderation conflicts, scheduled reviews/reminders, and controlled CA governance/recovery. See the dedicated RMP-03 specification.
- Log sensitive exports; never export authentication secrets.
- Admin permissions are explicitly granted and revoked only by Community Admin, remain limited to their module/action/record scope, and never inherit SuperAdmin authority. Normal Admins cannot grant permissions or sub-delegate.

### Open owner decisions

| ID | Decision required | Safe default pending decision |
|---|---|---|
| RMP-09 | Which additional role-request and recruiter-ready field groups, and which borderline experience classifications, need owner confirmation? | Two-stage Member signup/profile; exact core UI labels/field identifiers; Fresher and Experienced Professional categories; mandatory LinkedIn for both; email/password login; non-CA recovery by email or phone OTP; CA recovery under RMP-03 |

| RMP-11 | Which exact events, evidence/quality rules and category weights should define meaningful activity? | Confirmed: 21-day rolling window; Community Admin gets a real-time platform-wide activity view; focus on learning, practical lab progress, assessments and helpful technical contributions; do not use raw clicks, login/time-spent totals, post volume, a single composite score or a public leaderboard. Exact qualifying events and weighting remain open |
| RMP-12 | Which finance decisions require developer assessment and further owner confirmation before implementation? | **OPEN — partially resolved:** Confirmed high-level requirements: Community Admin owns Finance and may grant a named Admin read-only dashboard access; platform-collected user fees are recorded; gateway-routed payments must be automatically verified; applicable income invoices/receipts go to the payer's registered email and a copy to packetpulse@outlook.com; income/expense invoice documents are also sent/forwarded to the official email; Community Admin manually records external transactions. Deferred to developer review: provider choice, cost/capabilities, UPI/QR/bank route support, webhook/API and verification design, settlement/reconciliation, invoice generation/numbering/tax fields and email-delivery implementation, expense document capture, failure/refund/chargeback handling, budgets, reimbursements and accounting/tax reporting. No provider or detailed implementation design is selected. Return developer recommendations to Community Admin for owner decision before implementation |




Volunteer onboarding must preserve the distinction between being accepted as a volunteer and receiving moderation authority. Initial approval grants only limited volunteer duties in an explicit scope; moderation actions are separately enabled by Community Admin after suitable onboarding and review.
## 7. Validation required before implementation

1. Confirm the open owner decisions or record an accepted default.
2. Map each module/action to actual app routes, APIs, server-side policies and data models.
3. Audit authorization middleware, database policies, storage/download access and background jobs in the application repository.
4. Test direct API and object-ID access, not only hidden UI controls.
5. Test pending, approved, rejected, suspended and deactivated states.
6. Test cross-organisation HR access, candidate consent revocation, combined Mentor / Instructor scope, multi-role grant isolation and delegated Admin boundaries.
7. Test that Community Admin operations execute without an approval dependency; only Community Admin can create/change/revoke Admin grants; at most two normal Admins can hold grants; test each of the five permission groups, exact module/action/record boundaries, denied out-of-scope actions, revocation, no self-escalation, no permission grants by Admins, no sub-delegation, audit history and content versioning.
8. Test RMP-03: Approved Member-only Volunteer appointment; onboarding gate; assigned-space/action enforcement; Volunteer peer conflicts blocked until CA approval; hide/restore and lock/unlock scope; denial of permanent deletion and Member-account sanctions; 15/90-day review scheduling and reminders; resignation/revocation access removal; maximum-five CA limit; initial single-CA provisioning; additional CA eligibility/approval; two-of-three founder recovery and its audit trail.
9. Test Community Admin unrestricted platform-data export, HR candidate-export approval and eligibility gates, normal Admin delegated export scope, Member denial of all general exports with assessment-certificate-only download, audit history and secret-field exclusion.
10. Record evidence and acceptance results. Do not mark the matrix implemented or security-validated until the application repository and runtime are inspected.

## 8. Source references

- [Product Guide](../docs/product.md) — product scope, owner decisions and policy.
- [RMP-03 — Volunteer & Community Admin Governance](rmp-03-volunteer-community-admin-governance.md) — owner-approved lifecycle, permissions, CA governance and emergency recovery.
- [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md) — canonical registration fields, profile stages, login and recovery requirements.
- [Users, Screens & Page Flows](../docs/user-flows.md) — account journeys, route behaviour, states and workflow acceptance.
- [Design System Laws](Design%20System%20Laws-(Origin).md) — binding cross-product quality and governance.
- [NIST SP 800-209, §4.2.1](https://csrc.nist.gov/pubs/sp/800/209/final) — recommends defining backup frequency/type/retention, encryption, isolation/immutability, lifecycle deletion and restore procedures.
- [NIST SP 800-53 Rev. 5, CP-9](https://csrc.nist.gov/CSRC/media/Projects/risk-management/800-53%20Downloads/800-53r5/SP_800-53_v5_1-derived-OSCAL.pdf) — backup confidentiality/integrity/availability and reliability/restore testing controls.
- Notion [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11), [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c), and [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) — living decisions and evidence status.
