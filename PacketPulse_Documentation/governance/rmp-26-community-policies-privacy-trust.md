# RMP-26 — Community Policies, Privacy Notices & Trust

**Status:** PARTIALLY RESOLVED — remains OPEN / NOT FINAL; legal review, OPEN-20 and implementation validation remain open. Do not mark RMP-26 RESOLVED until the required legal review and explicit Product Owner disposition are recorded.  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** Community standards, privacy and data-use notices, consent records, policy lifecycle, user rights, moderation review and trust communications.

## 1. Purpose and production importance

Define how PacketPulse explains its rules, handles personal information, records consent and maintains a safe technical community. Trust requirements must be visible in the product flows, not treated as footer-only documentation.

This RMP is a product-governance and requirements draft, not legal advice, a legal compliance certification or final binding Terms/Privacy wording. Applicable legal counsel review remains required before publishing binding terms or launching features that depend on unresolved legal choices.

## 2. Existing constraints and blockers

- The Product Guide requires privacy, consent, explainability, appealability and reversibility to be designed into workflows.
- RMP-10 controls export, deletion and retention; RMP-13 governs public JD redaction; RMP-11 governs analytics and Member-facing leaderboard disclosure; RMP-06/RMP-08 govern permissions and content authority.
- The current Users, Screens & Page Flows document records an OPEN-20 legal sign-off production blocker for the age-related registration rule. Its current flow specifies an 18+ prototype gate and blocks under-18 users, while production legal sign-off remains outstanding. Do not present the prototype rule as a final legal determination.
- Resource rights/attribution and restricted permission evidence are already addressed by the owner-approved RMP-11 Resource Library rules. RMP-26 must link to and preserve those rules rather than replace them.

### Recommended 20-country jurisdiction review shortlist — RECOMMENDED

The following is a prioritised country-level legal-review pool for potential service availability and future market entry. It is not a claim that these jurisdictions are risk-free, legally equivalent, or approved for launch. This is a curated shortlist, not a numeric ranking.

**Core markets already identified by the Product Owner**
1. **India** — primary legal-review market, based on the Product Owner's estimate that approximately 90% of expected users are in India and that the community organisers are based in India.
2. **United States** — additional known market; assess applicable federal requirements and state-by-state privacy, consumer, age-assurance and online-safety requirements.
3. **Brazil** — additional known market; specifically assess the ECA Digital, its territorial/likely-access scope, child and adolescent safety duties, and age-assurance requirements. The approved 18+ product boundary must not be treated as a substitute for this legal assessment.

**Recommended additional candidate markets**
4. Denmark  
5. Norway  
6. Finland  
7. Sweden  
8. Iceland  
9. Luxembourg  
10. Netherlands  
11. Germany  
12. Ireland  
13. Estonia  
14. Switzerland  
15. United Kingdom  
16. Canada  
17. Australia  
18. New Zealand  
19. Japan  
20. Republic of Korea (South Korea)

**Selection basis:** The shortlist uses several separate indicators rather than a single "trusted country" rating: the World Justice Project Rule of Law Index 2026; Freedom House Freedom on the Net 2025; the International Telecommunication Union Global Cybersecurity Index 2024; the EU/EEA GDPR framework; and the European Commission's current adequacy decisions for specified international personal-data transfers. The WJP's 2026 top five are Denmark, Norway, Finland, Sweden and Luxembourg. GDPR applies throughout the European Economic Area. The Commission's adequacy list includes Japan, New Zealand, the Republic of Korea, Switzerland and the United Kingdom; Canada's decision is limited to commercial organisations, and the United States decision is limited to organisations participating in the EU-US Data Privacy Framework. An adequacy decision is a data-transfer determination for its defined scope, not a general country-safety certificate or approval for PacketPulse.

Reference indicators:
- [World Justice Project — Rule of Law Index 2026](https://worldjusticeproject.org/news/wjp-rule-law-index-2026-global-press-release)
- [Freedom House — Freedom on the Net 2025](https://freedomhouse.org/report/freedom-net/2025)
- [ITU — Global Cybersecurity Index 2024](https://www.itu.int/epublications/publication/global-cybersecurity-index-2024/)
- [European Commission — EU data-protection legal framework](https://commission.europa.eu/law/law-topic/data-protection/legal-framework-eu-data-protection_en)
- [European Commission — Adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)

**Mandatory release gate:** Keep every listed jurisdiction at RECOMMENDED / legal review required. Before enabling registration, marketing, recruitment, payments or other locally relevant services in a country, qualified counsel must assess the actual legal entity and controller, territorial scope, privacy and data-subject rights, cross-border transfers and localisation, age/child-safety rules, intermediary/platform and content duties, consumer and marketing rules, recruitment/employment obligations where applicable, intellectual property, taxes/payments where applicable, required local contact/representation, language/accessibility and incident-response duties. The Product Owner must separately approve the country for launch after receiving the written assessment. The shortlist itself does not authorise market entry.

This is a jurisdictional market-entry control, not a nationality-based trust rating. Do not approve, reject, rank or restrict an individual Member solely because of nationality or residence in one of these countries. The product's approved 18+ initial scope remains a product decision and does not remove the need to assess local child-safety or age-assurance law.

## 3. Recommended policy inventory

Maintain separate, versioned policy documents or policy sections for:
1. Terms of use and platform participation conditions.
2. Privacy notice and personal-data handling.
3. Community guidelines and acceptable-use rules.
4. Content submission, rights, attribution and removal process.
5. Consent and recruiter visibility explanation.
6. Data retention, export, account deletion and backup handling.
7. Cookies, analytics and optional communications where applicable.
8. Reporting, moderation, appeals and safety escalation.
9. Age eligibility and any guardian/under-18 handling, only after legal review.

Do not combine all policies into one vague acceptance checkbox. Explain the purpose and consequence of each material consent or acknowledgement in the relevant workflow.

## 4. Consent and policy acknowledgement

**Recommended baseline:** record the exact policy/notice version, user/account, action (accepted, acknowledged, opted in/out), timestamp, collection context, locale where supported and evidence of the UI wording shown. Preserve prior acceptance records when a policy changes.

Distinguish:
- acceptance required to create/use an account;
- acknowledgement of community conduct rules;
- optional consent such as recruiter visibility;
- optional communication preferences;
- author declarations or rights permissions for submitted content.

Do not treat a policy update as blanket consent to a new use of data. For materially changed purpose, disclosure or user rights, define whether renewed consent or acknowledgement is required after legal review.

## 5. Privacy and transparency requirements

For every important personal-data category, document:
- purpose and lawful/approved product need;
- source and collection point;
- fields and sensitivity;
- intended audience and role/record scope;
- whether optional or required;
- retention/deletion rule and backup implications;
- disclosure/export destinations;
- user controls and support route.

The product should explain profile visibility and recruiter access before opt-in; keep Pending/Approved status effects explicit; avoid public exposure of CVs, contacts, compensation, employer/client details and internal notes; and maintain server-side access checks. Data minimisation applies to notifications, search indexes, logs, analytics and backups, not only visible pages.

RMP-10 remains the source for export/deletion/retention execution, including CA approval and the 90-calendar-day purge rule for deletion-related audit/security records and affected backups. Do not redefine it here.

### Requirements-level personal-data inventory — DRAFT v0.1 (not an implementation audit)

This inventory consolidates data categories described by the current Product Guide, User Flows, RMP-09, RMP-11, RMP-15 to RMP-19, RMP-23, RMP-24 and Role × Module × Permission Matrix. It describes intended product requirements, not verified database schemas, deployed fields, actual processing, vendor access or production behaviour. Claude must map it against the application repository and actual processors; the Developer independently validates the completed implementation and evidence.

| Data domain / record family | Data described in current requirements | Product purpose | Access and disclosure boundary | Retention / open mapping |
|---|---|---|---|---|
| Account identity and contact | First/last name; email; primary phone; LinkedIn URL; account identifier; password credential; email/phone verification state and timestamps; MFA enrolment/recovery state. | Create and secure accounts; verify control of contact channels; login and account recovery. | Account holder sees own account data. Community Admin and only explicitly delegated Admins access review or user-management data within scope. HR does not receive general account credentials or unrestricted account fields. | RMP-09 says password secrets are hashed with Argon2id and never stored/logged in plaintext. OTPs are transient, single-use, not logged or stored as permanent profile fields; retain verification outcomes/timestamps instead. Map all other authentication/security records and RMP-10 retention. Authentication secrets are non-exportable. |
| Age eligibility and assurance | Initial release product boundary is 18+. Current SCR-003 flow says DOB is private and not recruiter-visible; RMP-26 says exact DOB or identity documents must not be collected/retained solely for an age gate without a documented, approved need and retention basis. | Enforce approved age eligibility and any legally required protective controls. | No age evidence or DOB may be recruiter-visible. Restrict any age evidence to the smallest authorised scope. | **OPEN cross-document alignment:** decide whether DOB is collected at all, which assurance method is used, what result/evidence is persisted, who can access it, and how quickly it is deleted. Do not infer that a DOB field is a confirmed persistent database field. Counsel must assess risk-based age-assurance requirements by jurisdiction. |
| Member professional profile | Fresher/Experienced category; professional experience years; education/qualifications; Member-declared technical skills; interests; city/state/region/country; current/most recent designation and organisation for Experienced Members; optional work preferences; training and official-certification entries. | Member profile, approval, learning context, professional discovery and optional recruitment. | The Member controls own profile. Recruiter visibility follows current Approved status, explicit Open to recruiters opt-in, HR approval and relevant organisation/record grants. Mentors/Volunteers see only fields needed for assigned duties. Exact home/street address is not required in the RMP-09 baseline. | RMP-09 defines documentation-level field contract. Confirm optional fields, recruiter-facing field catalogue, field-level redaction, change history, retention and export. |
| Resume, certificates and supporting files | Mandatory Member resume/CV for Stage 2; optional parsing with Member review/correction; optional course/training completion documents; optional official certification files, IDs and verification URLs; later assessment/course/path certificates. | Profile review, candidate discovery where consented, and evidence of training/credentials. | Resume and candidate documents remain private. HR may access only eligible Approved Members who opted in, within the specific HR grant and purpose. Member can access own permitted certificates. Public APIs/pages must not expose CVs or evidence files. | Define file format/size, malware scanning, storage region, encryption, access logging, downloads, deletion and backup lifecycle. Parsing is optional; Member must review extracted information. Evidence retention/HR export must follow RMP-10 and counsel advice. |
| Registration, review and role-governance records | Profile submissions; reviewer; LinkedIn/profile checks; decision, outcome, reason/notes and timestamps; role requests/appointments; Admin grants; module/action/record scope; Mentor learner assignments; Volunteer appointment/onboarding and moderation scope. | Approve accounts and additional roles; govern least-privilege access; preserve accountability. | Private operational records. Community Admin has global authority; Admin visibility is limited to exact grants. HR, Mentor/Instructor and Volunteer do not inherit broad Member data access from their role. | Keep decisions and grant/revocation evidence auditable. Define retention for reviewer notes, role histories, access logs and records after account deletion. |
| Learning and course records | Course/path enrolment; accepted path version; course/path progress; lesson/checkpoint completion; prerequisites; reassessment; course and learning-path completion evidence; access-source and migration history. | Deliver learning, progress, path-version integrity and persisted completion evidence. | Member sees own learning records. Mentor/Instructor sees only assigned learner/session information. Admin content access is scoped. HR receives only approved recruiter-visible evidence fields, not private learning notes or unrelated progress. | Preserve version and completion evidence according to RMP-15; define retention and migration/deletion interactions with RMP-10. Do not treat a click or time spent as a qualifying RMP-11 event. |
| Practical lab records | Lab definitions and versions; topology graph; logical nodes/interfaces/links; normalized device state; simulated CLI inputs/outputs; tasks, attempts, checkpoints, resets, validation cases/results and saved evidence; import source/provenance metadata. | Provide logical-only network practice, feedback, progress evidence and safe content conversion. | Members access their own attempts and published labs. Shared lab authoring/import is limited to Community Admin or Admins with exact RMP-08 grants. No real network/device execution, VM/vendor OS image hosting, shell execution or arbitrary scripts are in scope. | Keep attempt history linked to exact lab/validation versions. Define evidence, import-source, topology and configuration retention/deletion. Do not store/expose secrets inadvertently entered into CLI examples; provide sanitisation controls. |
| Assessment attempts and skill evidence | Assessment/version; question/task responses; attempt times and state; submitted evidence; rubric/evaluation method; score/outcome; reviewer and appeal/correction/invalidation records; skill/competency, level and criteria; credential issue/status and verification references. | Assess learning outcomes; distinguish self-declared skills from evidence-backed verified skills; issue and verify approved credentials. | Member sees own attempts/results/certificates. Assessment authors/reviewers require explicit scope. HR sees only defined recruiter-relevant evidence for currently Approved and opted-in Members within its grant. Never publish answer keys, private reviewer notes or raw evidence files. | Preserve immutable attempt/version/audit records and credential provenance. Exact evidence-storage, retention, expiry/revocation, appeals and recruiter field rules need technical and legal mapping. |
| Questions, answers, discussions and groups | Question/problem text; technical context/tags/technology versions; sanitised logs/output; answers/comments; accepted-answer state; discussion text; group purpose/audience/membership; reactions; author and edit history; report/moderation status. | Enable technical knowledge-sharing, problem solving, group learning and content governance. | Visitors/Pending Members may read only explicitly Public content. Only Approved Members participate in protected spaces. Group and question audiences are enforced on every read/search/API/notification path. HR does not gain private community access. | Preserve authorship and moderation traceability. No Member-to-Member DMs, group chat, arbitrary attachments or external previews are approved in the current baseline. Define deletion, export, reporting and appeal retention under RMP-10/RMP-26. |
| Resource Library content and rights evidence | Submitted notes, lab guides, tutorials, troubleshooting write-ups and curated links; source classification; author/contributor; attribution; licence/permission/authority-to-share declarations and supporting documents; review decision and publication/version history. | Publish useful technical resources while confirming sharing authority and content quality. | Published resources are for signed-in Approved Members under the approved baseline. Private rights/permission documents are visible only to Community Admin and properly delegated reviewers; public display contains only required attribution, not private evidence. | Rights evidence may contain third-party, employer/client or personal information. Define document minimisation, restricted storage, complaints/re-review, retention and deletion. Executables/binaries/unreviewed packages are excluded from the initial submission scope. |
| Mentoring, sessions and events | Mentor appointment and learner/group assignment; subject/scope; session/event purpose; participants; schedule/timezone; capacity; secure joining link; booking/cancellation/reschedule/no-show; attendance; Member summary/feedback; private Mentor notes. | Deliver scoped instruction, mentoring and community events. | Mentor sees only assigned learner/session data needed. Member sees own bookings and relevant summary/feedback. Private Mentor notes are limited to the assigned Mentor and authorised Community Admin; HR has no ordinary access. Attendee lists and contacts are private by default. | Define retention for attendance, notes, feedback and meeting links. Remove future access when assignments end while preserving permitted historical records. Paid sessions are not approved until RMP-20/RMP-12 decisions. |
| Recruiter, employer, vacancy and application records | HR account and organisation details; HR approval/grants; job descriptions, role/designation, requirements, status/deadline/fulfilment; candidate-search filters; Member Open to recruiters consent/state; eligible candidate profile/resume data; applications and related status/history. | IT-only recruitment, vacancy management and consent-based candidate discovery. | HR route is isolated and non-public. Public/Pending views show public-safe JDs with HR contact details redacted; only Approved Members see contact details and may apply. Candidate profile access requires current Member approval, active opt-in, HR approval, organisation scope and permitted purpose. HR exports have CA enablement and consent/eligibility controls. | Define candidate-search logs, consent revocation effects, application retention, HR offboarding and export expiry. Do not publish candidate profiles or resumes. Map local recruitment/employment and privacy duties with counsel. |
| Messaging and notifications | Member-to-Community-Admin message content; notification event type/source/actor/recipient/related record; event time; template/version; priority; preference; queue/send/delivery/failure/retry state; deduplication key. | Deliver account/security and workflow communications; support controlled Member contact with Community Admin. | In-app Notification Centre is canonical. Verified email may carry essential notices. SMS/WhatsApp/push/provider channels remain disabled pending approval. External subjects/previews must not disclose candidate, private group, session-note, moderation or internal operational data. | Map message body, notification event metadata, preference history, provider logs and suppression records to RMP-10. No general Member DMs, group chat, read receipts or attachments are approved. Provider selection remains open. |
| Reports, moderation, appeals and safeguarding | Report category/reason; reported content/user/record; reporter identity/contact if supplied; evidence; assigned reviewer; moderation action/reason; appeal/reconsideration; escalation and timestamps. | Protect members and content; investigate abuse, unsafe advice, exposed secrets, rights complaints and privacy incidents. | Reporter identity, evidence and internal moderation notes are restricted. Volunteers act only on individually granted actions and assigned spaces. Community Admin retains global escalation; normal Admin access is explicit and scoped. | Define proportionate evidence preservation, access logs, report/appeal periods and emergency retention. Apply RMP-03/RMP-06/RMP-10/RMP-26; do not promise an unapproved response SLA. |
| Community Operations Centre and audit records | Operational tasks/queues; assignees and status; due dates; decisions/reasons; schedules/meeting records; internal notes; user/content/moderation operations; permission changes; export metadata; audit actor/action/target/time/result/scope. | Administer and operate the community with traceability and delegated work. | Internal notes are CA-only by default. Admin sees only active module/action/record grants. Sensitive Member, HR, finance and rights evidence is private by default. Search, exports, notifications and logs must preserve the same boundaries. | Map each record family and audit type to RMP-10 and legal requirements. Identify which evidence is required for security, governance, dispute or legal purposes; no indefinite retention is assumed. |
| Analytics and leaderboard records | Persisted qualifying Learning, Practical Lab, Assessment and Helpful Technical Contribution events; source record reference; server timestamp; category weight/score inputs; weighted overall score; leaderboard publication/state and refresh timestamp. | Internal Community Admin analytics and Member-facing score/leaderboards under RMP-11. | Internal event/source evidence is restricted by role/scope. Signed-in Members see only rank, configured display name, weighted score and leaderboard last-refreshed time. Do not expose individual private activity/evidence. | RMP-11 excludes logins, clicks, time spent and raw post volume; no time-based cutoff. Map data lineage, recomputation and retention without turning analytics into a secondary profile or recruiter feed. |
| Security, access and infrastructure records | Login/authentication and session events; failed-attempt/rate-limit signals; IP/device/network identifiers used where required for abuse controls; access/security logs; privileged actions; export/deletion/restore events; incident records; backup and restore metadata. | Protect accounts, detect abuse/unauthorised access, investigate incidents, preserve operational resilience and demonstrate controlled actions. | Access limited to authorised security/operations personnel and narrowly scoped service identities. IP/device and security logs must not become general Member analytics or recruiter data. Authentication secrets remain excluded from exports. | Critical legal mapping: classify log types, location, processors, access, start point, minimum/maximum retention and deletion. Reconcile RMP-10's 90-day rules with applicable CERT-In and DPDP obligations only for records within their scope. |
| Finance and payment records — conditional future scope | If separately approved: payment attempts/transactions, payer details, invoices/receipts, refunds/disputes, settlement and reconciliation evidence, donation/grant/member-fee records as applicable. | Future services, payments, finance administration or fundraising only if approved. | Finance remains Community Admin-owned; any Admin access requires explicit read-only or other exact grant. HR, Members and other roles do not receive finance records by default. | **Not a confirmed current data-processing activity:** RMP-12 remains open/partially resolved; RMP-20 pricing/entitlements are deferred. No payment provider, launch payment route or paid feature is approved. Legal assessment depends on actual entity and future approved activity. |

#### Inventory-wide rules and unresolved controls

1. **No blanket retention period:** RMP-10 remains the operational source for export, deletion and backup controls. Its 90-day deletion-audit/security and backup rules must be reconciled by record category with applicable legal duties; no universal extension or exception is approved by this inventory.
2. **Minimise sensitive fields:** exact DOB/age proof, government identity documents/numbers, precise home address, health/biometric information, private notes, recruiter data and rights evidence require a documented purpose and explicit access boundary. Do not collect extra identity or biometric data merely because it may be technically available.
3. **Purpose and recipient mapping:** each category still needs its exact purpose, legal basis, collection point, controller/processor role, recipients/subprocessors, transfer location, user control, access scope and user-facing notice.
4. **Field-level reconciliation:** resolve the SCR-003 DOB wording against RMP-26's minimal age-assurance decision before implementing age capture or persistence. Resolve the exact candidate-visible profile field catalogue and any optional compensation/availability fields before publishing the recruiter privacy notice.
5. **Implementation mapping:** Claude must map each category to actual tables/columns, storage buckets, APIs, routes, logs, background jobs, search indexes, notifications and third-party processors in the application repository. The Developer independently validates access, lifecycle, retention/deletion, backup restore and export enforcement. Documentation alone does not prove those controls exist.
6. **Counsel input:** legal counsel must validate the purposes, lawful bases, notices, data-subject rights, age/child-safety obligations, data transfers, localisation and retention exceptions for every approved launch jurisdiction. This requirements-level inventory is not a substitute for that opinion.

**Canonical requirements sources:** [RMP-09 Registration/Profile/Authentication](rmp-09-registration-profile-authentication.md); [Users, Screens & Page Flows](../docs/user-flows.md); [Role × Module × Permission Matrix](role-module-permission-matrix.md); [RMP-15 Learning](rmp-15-learning-course-management.md); [RMP-16 Practical Labs](rmp-16-practical-labs-lab-management.md); [RMP-17 Assessments](rmp-17-assessments-skill-verification-certificates.md); [RMP-18 Community](rmp-18-community-qa-discussions-groups.md); [RMP-19 Mentoring](rmp-19-mentoring-sessions-events.md); [RMP-23 Messaging/Notifications](rmp-23-messaging-notification-centre.md); [RMP-24 Community Operations Centre](rmp-24-community-operations-centre-workflows.md). RMP-10's confirmed rules are maintained in the Product Guide, User Flows and permission matrix; no separate RMP-10 file was found at the expected current path.

### Requirements-level data-flow map — DRAFT v0.1 (conceptual; not an implementation diagram)

**Purpose and status.** This map describes how the current product requirements expect information to move through PacketPulse. It is derived from RMP-09, RMP-10, RMP-11, RMP-13, RMP-15 to RMP-19, RMP-23, RMP-24, the Product Guide, Users/Screens/Flows and the Role × Module × Permission Matrix. It is a requirements-level map only. It does not identify verified databases, APIs, storage buckets, cloud regions, vendors, subprocessors or deployed controls. It does not approve a new data use or change any RMP decision.

| Flow | Conceptual data path | Permitted access / disclosure boundary | Confirmed controls and unresolved mapping |
| --- | --- | --- | --- |
| **1. Member registration, profile and approval** | Applicant → public Member registration → account/contact record → separate email and phone OTP challenges → verification outcomes/timestamps → Stage 2 professional profile and mandatory resume → private pending-review queue → reviewer checks → CA or explicitly delegated member.approve decision → Approved Member state. | Applicant can see and correct their own submitted details. Reviewers see only the records needed for their assigned review/grant. Pending Members receive only explicitly public access. Resume/CV and supporting evidence remain private; no public profile or file endpoint may expose them. | RMP-09 requires both OTPs and Stage 2 submission before approval; OTP proves channel control only and OTP values are transient, not profile fields. Optional resume parsing requires Member review and correction; no parsing provider is selected. LinkedIn checks are documented as reviewer checks against information visible on LinkedIn; no automated LinkedIn API or scraping integration is approved. **OPEN:** whether DOB is collected at all, age-assurance method, result/evidence persisted, access and deletion. Do not infer a persistent DOB field. |
| **2. Sign-in, MFA and account recovery** | User → email/password authentication and ordinary-account MFA → authenticated session and access decision. Recovery request → selected registered, verified email or phone → single-use OTP verification → password reset. Community Admin recovery follows the separate founder-controlled recovery process. | Account holder uses their own credentials and recovery channels. Privileged authentication/recovery records are restricted to the minimum authorised security/operations scope. A signed-in session does not change Pending Approval to Approved or grant additional role permissions. | Never store/log plaintext passwords or OTP values; persist only necessary verification and security state. Authentication secrets are excluded from exports. Map session, MFA, failed-attempt, rate-limit and privileged-recovery records to the actual security design and RMP-10 retention. |
| **3. Learning, practical labs, assessments and analytics** | Member action → learning/lab/assessment source record and evidence → validation/review where required → progress, result or credential record. A qualifying RMP-11 event is derived only from the persisted source event → weighted score/leaderboard data → CA-controlled publication → signed-in Member view. | Members see their own learning, attempts, results and credentials. Mentors see only assigned learner/session data. Authors/reviewers and Admins require their defined scope. HR sees only the approved recruiter-relevant evidence fields for an Approved Member with active recruiter opt-in and matching HR scope. Leaderboard disclosure is limited to the RMP-11-approved fields. | Preserve source/version/evidence linkage. RMP-11 excludes logins, clicks, passive views, time spent and raw post volume; qualifying events become available after source persistence. No freshness SLA or per-event point values are approved. Do not expose private learning notes, answer keys or raw evidence through analytics or recruiter views. |
| **4. Q&A, groups, Resource Library and content rights** | Member/contributor submission → audience and validation checks → moderation/quality/rights review where required → approved content/version → audience-controlled read/search. Rights declarations and supporting evidence follow a separate restricted path from the published resource. | Protected Q&A/group participation is for Approved Members under the applicable audience rules; only explicitly Public content is readable by visitors/Pending Members. Rights evidence and internal review notes are private to CA and properly delegated reviewers. Publication authority follows CA or exact active Admin grants. | Enforce audience on page, direct URL, API, search, preview, notification, export and cache paths. Preserve author, version, attribution, review and source/rights evidence. **OPEN CONFLICT:** Users/Screens/Flows refers to public resources, while the current RMP-26 inventory reflects the RMP-11 Member-only Resource Library publication baseline. Reconcile whether “public resources” means a separate explicitly Public content class or a change to RMP-11 before enabling public Resource Library access. Until resolved, do not infer that protected Resource Library items are public. |
| **5. HR, vacancies, candidate discovery and applications** | HR applicant → separate isolated HR route → CA approval and scoped HR access → employer/JD records → JD review/publication → public-safe JD view with contact redaction. Separately, Member sets Open to recruiters → eligible profile/evidence becomes discoverable to authorised HR → application and status history. | Public visitors/Pending Members may see public-safe JDs but not HR contact details. Only Approved Members may see JD contacts and apply. Candidate data is accessible only when the Member is Approved, has explicitly opted in, and the HR account has the required approval, purpose and organisation/record scope. Candidate profiles/resumes are never public. | Enforce redaction and eligibility server-side across APIs, search, caches and direct access. HR export requires CA enablement plus the specified Member eligibility/consent controls. **OPEN:** final field-level recruiter catalogue, search/audit records, export lifecycle, HR offboarding and application retention. |
| **6. Mentoring, sessions and events** | CA appointment/assignment → Mentor sees assigned learner/group and session data → schedule/booking/cancellation/attendance → permitted Member feedback or summary. Private Mentor notes follow a separate restricted record path. | Mentor/Instructor sees only assigned learner/session details. Members see their own bookings and relevant permitted summaries. Private Mentor notes are limited to the assigned Mentor and authorised CA; HR has no ordinary access. Attendee lists and meeting links are private by default. | No automatic mentor matching or meeting provider is approved. Do not assume a video-conferencing integration. Map booking, attendance, feedback, notes, links, notification and assignment-end access to retention and revocation controls. |
| **7. Member contact and notifications** | Member → in-app message to CA → persisted message record and related notification event → Notification Centre. Essential workflow/security events may also be sent to verified email. | Member-to-CA contact is supported; no Member-to-Member DM, group chat or general attachment channel is approved. External email subjects/previews must not reveal sensitive candidate, group, session-note, moderation or internal operational information. | Notification Centre is canonical. Verified email is for essential notices. SMS, WhatsApp and push remain disabled pending approval; provider selection is open. Map event payload, template/version, recipient, preference, queue/retry/delivery state and provider logs. |
| **8. Reports, moderation, safeguarding and Operations Centre** | User report → restricted report/evidence record → scoped reviewer assignment → moderation decision/action → appeal/reconsideration or escalation → audit event. COC operational actions similarly produce actor/action/target/time/result/scope records. | Reporter identity, evidence and internal notes are restricted. Volunteers act only within their individually assigned spaces/actions and cannot impose account sanctions or permanently delete content. Admins see only active module/action/record grants. CA-only internal notes remain CA-only. | Preserve proportional evidence and action history; apply RMP-03/RMP-06/RMP-24 governance. Search, notifications, exports and operational dashboards must not widen access. No unapproved response-time SLA is implied. Map report/appeal retention and emergency escalation with counsel and the operating model. |
| **9. Export, deletion, backup and restoration** | Approved request → CA authorisation where required → scoped export or deletion job → live-system removal → deletion evidence and backup lifecycle → restore gate that reapplies subsequent deletion records before restored data returns to service. | CA has the approved global export/restore authority. HR exports require separate CA enablement and eligibility/consent controls. Admin export remains within explicit scope. Members have no general export permission and may download only their own assessment certificates. Authentication secrets are never exported. | RMP-10 remains the source of truth: deletion-related audit/security records and affected backups are purged within 90 calendar days after deletion; encrypted backups use a rolling 90-day window, with isolated immutable copy, integrity checks and quarterly sample restores. Only CA accesses retained post-deletion records or initiates restoration; deletion records are reapplied before restored backups return. Category-specific legal retention analysis remains open; this map does not create a blanket retention exception. |
| **10. Finance and payment records — conditional future flow** | No current production flow is approved. If later authorised: payer/transaction → selected payment route/provider → verification and finance ledger → invoice/receipt, refund/dispute and settlement records. | Finance remains CA-owned. An Admin receives only an explicit finance grant (read-only dashboard access is the current approved possibility). HR, Members and other roles have no default finance-record access. | RMP-12 remains OPEN/partially resolved and RMP-20 pricing/entitlements are deferred. No payment provider, payment route, paid feature or live payment-processing activity is selected by this map. Complete legal, tax, processor and technical review before enabling the flow. |

#### Cross-flow enforcement requirements

1. Apply the same role, account-state, consent and record-scope decision at every data access point: UI, server/API, direct object URL, file download, search/index, preview, notification, cache, export, background job and restore. Hiding a control in the UI is not sufficient.
2. Carry the source audience and purpose into derived records. A public-safe JD, a protected candidate profile, a private Mentor note, a moderation report and a leaderboard projection are different disclosure contexts; one must not inherit the visibility of another.
3. Minimise data in logs, analytics, notification payloads, search indexes and backups as well as in visible screens. Do not use security telemetry as general Member analytics or recruiter data.
4. Consent and policy evidence should retain the exact notice/policy version, user/account, action, timestamp and collection context where required by the approved RMP-26 baseline. An opt-out or loss of eligibility must propagate to recruiter discovery and direct access under RMP-05.
5. No vendor, processor, hosting region, cross-border transfer, database, API, storage bucket or automated third-party integration is selected by this requirements map. Record these only after engineering/provider evidence exists. In particular, email/phone OTP delivery, email delivery, file/object storage, optional resume parsing, search, meeting links, analytics, support and backups all need a verified processor/region inventory.
6. No implementation, runtime control, legal compliance or security validation is claimed. Claude must map this conceptual flow to the application repository and selected processors; the Developer independently validates the actual data paths, permissions, retention/deletion, backup restore and evidence.

#### Open mapping and reconciliation items

- **OPEN — age/DOB:** reconcile SCR-003 wording with RMP-26 before implementing DOB capture or persistence; obtain the counsel-approved age-assurance approach for launch jurisdictions.
- **OPEN — public Resource Library audience:** reconcile the User Flows reference to public resources with the RMP-11 Member-only publication baseline. No silent change to RMP-11 is made here.
- **OPEN — recruiter-visible fields:** confirm the final field catalogue, redaction and derived evidence exposed to HR.
- **OPEN — actual systems and processors:** produce the repository-backed entity/schema/API/storage/queue/search/log map and processor/subprocessor/region/transfer register.
- **OPEN — lifecycle schedule:** map each data family to the RMP-10 deletion/export/backup controls and any counsel-confirmed category-specific retention duty; define deletion propagation for files, indexes, caches, notifications, derived analytics and backups.
- **OPEN — identity and professional verification:** confirm the exact evidence and notes retained from profile review; do not treat OTP or LinkedIn visibility as legal identity verification.
- **OPEN — service integrations:** identify the approved providers and data payloads for OTP, essential email, optional resume parsing, meeting links and any future services before describing them as active processors.
- **OPEN — rights and incident workflows:** specify operational routes, ownership, evidence, escalation, communication and retention after legal review; do not invent response SLAs.

**Change boundary:** This draft does not change RMP-09, RMP-10, RMP-11, RMP-13, RMP-15–RMP-19, RMP-23, RMP-24 or any role grant. It does not close RMP-26 or OPEN-20. All implementation and validation evidence remains outstanding.

## 6. Community safety, reporting and appeal

Provide clear reporting routes for harassment, spam, impersonation, unsafe technical advice, exposed secrets, copyright/rights complaints and unauthorised personal information. Explain what information is collected, who can review it, possible outcomes and how a user can appeal or request reconsideration.

Moderation authority must follow RMP-03 and the active RMP-06 grant. Volunteers cannot permanently delete content or impose account sanctions. Preserve evidence proportionately, restrict reporter identity and private notes, and document emergency escalation. Avoid promising a response time until the operating model is approved.

## 7. Policy lifecycle and governance

Recommended lifecycle: Draft → Product/Privacy Review → Legal Review where required → Owner Approved → Published/Effective → Superseded/Archived.

Every version should identify policy owner, version, effective date, change summary, audience, required acknowledgement, review trigger and related product flows. Keep prior versions accessible for audit, but do not keep a superseded notice presented as current.

The Community Admin retains global governance authority. Routine wording/layout implementation may be delegated only within approved constraints; changes to data use, consent, privacy, legal position, permissions or consequential user expectations require explicit owner approval and any required legal review.

## 8. Recommended acceptance criteria

1. Users can access current policies before and during relevant signup/use flows.
2. Material optional consent (for example, Open to recruiters) is separate, understandable and revocable according to its approved rule.
3. The system records the exact policy/consent version and event needed to evidence the user's action.
4. Privacy notices accurately describe actual product behaviour; no unsupported security or compliance guarantees appear.
5. Public pages, search, APIs, notifications and caches enforce the existing privacy boundaries.
6. Users can find reporting, support and appeal routes appropriate to the action.
7. Policy changes preserve prior versions and identify whether re-acknowledgement is required.
8. RMP-10 export/deletion/retention and RMP-13 JD privacy are referenced rather than contradicted.
9. OPEN-20 remains blocked from production closure until the required legal assessment and owner disposition are recorded.
10. Product, legal and developer review evidence is recorded separately from documentation completion.

## 9. Open decisions and legal/developer review

OPEN: counsel-confirmed responsible legal entity/controller and contact details; applicable jurisdictions; age eligibility and under-18 handling; privacy notice content and data/legal basis; cookie/analytics controls; policy retention and acceptance evidence; content licence/permission terms; moderation appeal and emergency escalation; report retention; data-subject request process; breach/incident communication; legal review owner and sign-off evidence; language/localisation; accessibility of policy/consent flows.

Legal counsel should determine applicable legal obligations and review binding wording. Developers should map actual collection, processing, access, exports, logs, backups, third-party processors and deletion behaviour against the notice. Do not declare compliance from this document alone.

### OPEN-20 — Draft legal counsel briefing scope (RECOMMENDED; not legal advice)

**Purpose:** obtain a written, jurisdiction-by-jurisdiction opinion for PacketPulse's proposed initial and future market availability. This briefing scope is a planning deliverable only. It is not a legal opinion, launch authorisation or proof of compliance. Counsel must confirm the law and its commencement position again at the date of engagement and immediately before each relevant launch.

#### A. Jurisdiction scope and review order

Use the 20-country jurisdiction shortlist recorded above. Review in this order:

1. **Primary review — India:** the Product Owner estimates approximately 90% of expected users are in India and has stated that the community organisers are based in India. Confirm the actual operating and contracting entity, its legal form, registration status, principal establishment, place of management and actual controller(s); do not infer incorporation or non-profit status from the organisers' location.
2. **Priority additional markets — United States and Brazil:** assess federal/state and national requirements respectively. For the United States, identify the states whose laws may apply based on expected users, targeting, processing and product activity; do not treat the country as one uniform privacy/online-safety regime. For Brazil, specifically examine ECA Digital scope, likely access, age assurance and child/adolescent protection.
3. **Candidate expansion markets — Denmark, Norway, Finland, Sweden, Iceland, Luxembourg, Netherlands, Germany, Ireland, Estonia, Switzerland, United Kingdom, Canada, Australia, New Zealand, Japan and Republic of Korea:** perform a separate jurisdictional applicability and readiness assessment for each before enabling local registration, promotion or regulated activity. EU/EEA GDPR analysis may be grouped where legally appropriate, but national variations and local obligations must still be identified. Treat the United Kingdom and Switzerland separately from the EU/EEA analysis.

The country list is a legal-review pool, not a country trust rating, whitelist, adequacy decision or approval to serve users. Do not infer anything about an individual Member from nationality or residence.

#### B. Product and activity facts counsel must assess

PacketPulse is planned as an IT skills-development, technical knowledge-sharing and professional community with a career/recruitment component. Its product journey is Learn → Practice → Prove → Verify → Connect → Get Hired → Grow. The canonical scope includes:

- Member registration, account/profile data, separate email and phone OTP verification, LinkedIn details and resume submission; resume parsing is optional and the Member reviews parsed information.
- Learning courses and paths; practical labs; assessments, skill evidence and certificates/credentials.
- Technical Q&A, discussions, groups and community resources; mentoring, sessions and events.
- In-app notifications and Member-to-Community-Admin operational contact; no general Member-to-Member direct messaging is approved.
- Professional profiles and recruiter visibility by explicit Member opt-in; a separate, non-public HR route with Community Admin approval; IT-only recruitment; public-safe job descriptions, with recruiter contact details and applications restricted to Approved Members.
- Community Admin operations, scoped Admin/Volunteer permissions, analytics and audit records.

The initial product policy is 18+ registration, with no under-18 registration, guardian or parental-consent journey in this release. This is a Product Owner-approved product boundary, not a conclusion that age-related laws or child-safety duties do not apply. Counsel must assess the actual product functionality and likely audience, not only its declared target age.

Paid services, monetisation, pricing, entitlements, payment processing, refunds and payment-provider selection remain open under RMP-20 and RMP-12. Assess these as conditional future activities and identify the legal changes that would be required before activation; do not describe them as approved current capabilities.

#### C. Priority legal issue docket

**India — privacy, retention and cyber incident duties**

- Determine the applicability and commencement of the Digital Personal Data Protection Act, 2023 and Digital Personal Data Protection Rules, 2025 to the actual entity, processing activities and launch date. The Gazette notifications dated 13 November 2025 schedule the main DPDP Act provisions and Rules 3, 5–16, 22 and 23 to commence 18 months after publication (13 May 2027); verify the current notifications and any later amendments/corrigenda before relying on that date.
- Specifically assess Rule 6's one-year retention of logs and personal data for its stated security-safeguard purposes, and Rule 8(3)'s one-year retention of personal data, associated traffic data and processing logs only for the purposes in the Seventh Schedule. These are not a blanket one-year retention rule for every platform record. Classify each relevant record type, purpose and exception.
- Determine whether PacketPulse falls within the covered categories in the CERT-In Directions under section 70B. The Directions require covered service providers, intermediaries, data centres and body corporates to maintain ICT-system logs for a rolling 180 days within India and report specified cyber incidents within six hours of noticing them or being brought to notice. Confirm precise applicability, reporting categories, point-of-contact requirements and third-party-hosted system responsibilities.
- Reconcile those requirements with RMP-10's currently approved 90-day purge rule for deletion-related audit/security records and rolling 90-day backup lifecycle. Do not silently change RMP-10 or extend all personal-data retention. Counsel must identify the minimum records and exceptions that must be retained, lawful basis, access restrictions, location, start/end event and deletion method; the Product Owner must approve any policy change.

**Brazil — ECA Digital, privacy and age assurance**

- Assess Law 15.211/2025 (ECA Digital), its implementing decree and the ANPD's current provider-scope and age-assurance guidance against PacketPulse's real features, including social interaction, community groups, user-generated content, mentoring and public access.
- Determine whether the service is directed to or likely accessible by children/adolescents, applying the relevant statutory and ANPD criteria. An adult-only statement or an 18+ checkbox alone must not be assumed to exclude the service from scope.
- The ANPD's December 2026 guidance states an adaptation period through 17 March 2027 and that enforcement assessments using the guidance begin on 18 March 2027. Assess whether the guidance applies to PacketPulse and specify a proportionate, accurate, robust, reliable, privacy-preserving, inclusive, transparent and auditable age-assurance approach if required. Avoid assuming that identity verification or collection of full identity documents is necessary.

**United States — federal and state analysis**

- Assess COPPA applicability based on whether PacketPulse is directed to children under 13 or has actual knowledge of collecting personal information from children under 13; do not describe COPPA as a general under-18 law.
- Separately identify applicable state privacy, consumer-protection, children/teen online-safety, age-assurance, biometric, breach-notification and data-broker rules, including relevant coverage thresholds and effective dates. Explain how the product's 18+ policy affects, but does not settle, each analysis.
- Identify any platform/app-store/provider obligations that are allocated to another actor rather than PacketPulse itself.

**EU/EEA, United Kingdom and other candidate markets**

- Assess GDPR territorial scope where PacketPulse has an EU/EEA establishment or offers services to, or monitors, individuals in the EU/EEA. Separately assess UK GDPR and applicable UK legislation. Identify representative/DPO/lead supervisory authority and transfer mechanisms only if legally required.
- Treat European Commission adequacy decisions solely as defined international-transfer determinations, not a general compliance approval or replacement for controller/processor duties. Confirm the country, entity and transfer are within the decision's actual scope.
- For Canada, Australia, New Zealand, Japan, Switzerland, South Korea and every other candidate, provide the country-specific privacy, online-safety/child-protection, security, consumer, content, recruitment and cross-border-transfer analysis applicable to PacketPulse's activities.

**Cross-market issues**

- Identify the responsible controller(s), processor(s), joint-controller relationships, third-party recipients, data-protection contacts/representatives, registration or notification duties and any local establishment requirements.
- Assess lawful bases, notices, consent, rights requests, retention, international transfers, localisation, security safeguards, breach reporting, cookies/analytics, direct marketing and communications.
- Classify PacketPulse's role under intermediary, hosting, social/community platform, user-generated-content, online service, recruitment/employment, education/training and consumer laws where relevant. Identify takedown, grievance, reporting, appeal, recordkeeping and law-enforcement response duties.
- Review Member content licences, third-party material, employer/client information, intellectual property, terms of service, disclaimers and liability boundaries.
- Review recruitment and candidate-data handling, HR access, employer obligations and any employment-agency restrictions.
- Assess payments, tax, fundraising/donations and nonprofit-specific restrictions only to the extent the actual entity or later-approved paid/fundraising functions make them relevant.

#### D. Required written counsel deliverables

For every one of the 20 countries, provide a written matrix with: (1) laws and territorial trigger; (2) PacketPulse classification and why; (3) responsible entity/person; (4) applicable regulator and local representative/contact; (5) mandatory product, policy, operational and technical controls; (6) data collection, lawful basis, notices and user rights; (7) child/age-assurance position; (8) retention, deletion, backup and security-log requirements by record category; (9) data-location and cross-border-transfer conditions; (10) content, moderation, grievance and incident duties; (11) recruitment/consumer/payment implications where relevant; (12) required local language/accessibility; (13) implementation evidence required; (14) statutory deadlines and launch dependencies; and (15) a clear **Go / Go with conditions / Do not launch** recommendation.

Also provide:
- A consolidated launch-blocker register with a named responsible party and the evidence required to close each blocker.
- A record-category retention/deletion matrix that explicitly reconciles Indian DPDP Rules, CERT-In directions and RMP-10 without blanket retention.
- A written age-eligibility and age-assurance opinion that addresses India, Brazil, the United States, EU/EEA, UK and other candidate markets.
- Draft/reviewed Terms of Use, Privacy Notice, Community Guidelines and consent/rights wording, mapped to actual approved product behaviour.
- A processor/subprocessor and international-transfer schedule, including required contracts and safeguards.
- A dated, signed scope/conclusions statement that the Product Owner can use to approve, conditionally approve or reject each launch jurisdiction separately.

#### E. Information PacketPulse must supply before counsel finalises its opinion

The following facts are not confirmed by the current product specifications and must be supplied or expressly marked unknown; do not invent them:

1. Counsel must identify and assess the actual operating and contracting entity, its legal form and jurisdiction, registration status, governing documents, responsible officers/directors/trustees, registered/principal address and the entity that will act as contracting party and data controller. The Product Owner must provide the relevant formation and governance records directly to counsel through a restricted channel.
2. Actual operating locations, locations of founders/team/volunteers/mentors and who makes data-processing and product decisions.
3. Intended first-release launch date, initial country availability, web/mobile distribution and whether the 20-country list is an ambition or an actual launch plan.
4. Hosting regions, databases, backups, logs, email/SMS/OTP vendors, analytics, authentication, support and other processors/subprocessors; include contracts and data-flow diagrams when available.
5. An implementation-level data inventory and retention schedule, including resume/CV files, profile/contact data, age evidence if any, recruiter visibility, learning/lab/assessment events, messages, reports, moderation records, access/security logs and backups. A requirements-level inventory has now been recorded in Section 5; Claude must reconcile it against the actual application repository and processors, and the Developer must independently validate it. This is not an implementation audit or proof that the listed processing exists.
6. Actual marketing, cookies, analytics, advertising and communication channels planned for release.
7. Whether any donations, grants, membership fees, paid courses/labs, sponsorships, recruitment fees or other financial activity are intended at launch. These are not assumed approved.
8. Whether PacketPulse will directly contract with recruiters/employers, mentors/instructors, content contributors or third-party service providers, and which entity will do so.

**Counsel is asked to identify any further information needed and distinguish (a) legal requirements, (b) conservative recommendations, (c) optional controls and (d) unresolved factual assumptions.** No binding wording or launch approval should be inferred from the preparation of this brief.

#### F. Primary-source reference set for counsel

- [India — DPDP Act commencement notification, Gazette of India, 13 November 2025](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)
- [India — Digital Personal Data Protection Rules, 2025, Gazette of India, 13 November 2025](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf)
- [India — CERT-In Directions under section 70B, 28 April 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) and [CERT-In FAQs](https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf)
- [Brazil — ANPD provider scope and ECA Digital responsibilities guidance, 28 October 2026](https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-guia-que-esclarece-quem-deve-cumprir-e-quais-sao-as-responsabilidades-das-plataformas-na-protecao-de-criancas-e-adolescentes)
- [Brazil — ANPD age-assurance guidance and adaptation timetable, updated 16 December 2026](https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-guia-sobre-mecanismos-de-afericao-de-idade-e-estende-prazo-para-plataformas-se-adaptarem-a-implantacao-dessas-solucoes/anpd-publishs-guidelines-age-assurance-mechanisms-extends-deadline)
- [United States — FTC COPPA FAQs, revised Rule noted 22 April 2025](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions)
- [EU/EEA — European Commission GDPR legal framework](https://commission.europa.eu/law/law-topic/data-protection/legal-framework-eu-data-protection_en), [GDPR territorial applicability](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en), and [EU adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)

The current law, effective dates, amendments, local implementing rules and regulator guidance must be checked again when counsel is engaged. This reference list is an initial primary-source starting point, not an exhaustive legal survey.

## 10. Change control

All proposed policy structures and workflow defaults remain OPEN. OPEN-20 legal sign-off remains an explicit production blocker until resolved through the proper review. This document does not approve final legal terms, privacy wording or implementation.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves the following initial product-policy baseline. It is not a legal opinion, final legal terms or a compliance certification.

1. **Initial age eligibility:** The initial production-release product boundary is 18+ registration. Do not build an under-18 registration, guardian or parental-consent journey into this release. This is a product-scope decision pending legal counsel's review of the actual legal entity, activities, launch jurisdictions and release date; it must not be represented as a universal legal requirement or as completed legal sign-off.
2. **OPEN-20 blocker:** Age eligibility and related legal/privacy review remain a production blocker until qualified legal counsel provides a written assessment and the Product Owner records the final disposition. If counsel identifies a different obligation or required control, return it to the Product Owner; do not silently alter eligibility or collect more identity data.
3. **Policy separation:** Maintain distinct, versioned Terms of Use, Privacy Notice and Community Guidelines/Acceptable Use. Rights/attribution, consent, retention/deletion and optional communication settings must be explained in their relevant policy/workflow rather than bundled into one vague acceptance checkbox.
4. **Consent separation:** Keep mandatory account acceptance separate from optional Open to Recruiters consent, optional communication preferences and content-owner/authority-to-share declarations. Do not treat one consent as permission for an unrelated purpose. Record the exact version, user/account, action, timestamp and collection context.
5. **Data transparency:** Maintain a data inventory for each material data category covering purpose, source, sensitivity, required/optional status, audience/role scope, retention, disclosure/export, deletion and third-party recipients. The published notice must match observed product behaviour.
6. **Age assurance minimisation:** Use the least intrusive age-assurance mechanism that legal counsel approves. Do not collect or retain full identity documents or exact date of birth solely because an age gate exists without a documented, approved need and retention basis.
7. **Content rights:** A submitter must declare ownership or authority to share original, collaborative, employer/client-created or third-party material and provide relevant attribution/licence/permission evidence where applicable. PacketPulse receives only the limited hosting/display permission expressly described in counsel-reviewed terms; Member ownership is not transferred by default.
8. **Safety and appeals:** Provide reporting and appropriate appeal/reconsideration routes. Keep reports, review, moderation decisions, appeals and emergency escalation distinct and auditable. Authority follows RMP-03 and active RMP-06 grants. Do not promise an operational response SLA until approved and staffed.
9. **Data rights and incidents:** Design access/correction/deletion requests, retention evidence, incidents and breach communications against counsel-confirmed jurisdictional duties and RMP-10. Do not publish unsupported legal/security guarantees or commit to unverified timelines.
10. **Analytics and cookies:** Do not introduce non-essential tracking, behavioural profiling or targeted advertising without prior privacy/legal assessment, an approved purpose and required user controls.
11. **Accessibility and language:** Policy and consent flows must be mobile-usable, accessible and understandable. Localisation follows approved launch jurisdictions/languages.

**Remaining OPEN / legal and technical work:** legal entity/controller/contact details; confirmed launch jurisdictions; written age-eligibility/legal review and OPEN-20 closure; final notice/terms wording and data/legal bases; applicable cookie/analytics rules; exact retention/acceptance evidence and data-subject request handling; content licence wording; report/appeal/emergency escalation details; breach/incident process; localisation and accessibility validation; and developer mapping of actual data collection, processors, APIs, logs, backups, exports and deletion behaviour. No compliance conclusion or implementation validation is recorded by this addendum.
