# RMP-15 — Learning & Course Management

**Status:** PARTIALLY RESOLVED — core learning model D1–D8 / D7A–D7D and additional 23 December 2026 owner decisions are confirmed; detailed requirements and implementation validation remain open  
**Owner:** Product Owner  
**Last updated:** 23 December 2026  
**Scope:** Learning paths, reusable courses, course structure, progression, completion, historical achievement and credential implications.

## 1. Purpose

Define how PacketPulse organises and delivers structured learning through independently accessible courses and curated learning paths. This document records decisions reached so far and explicitly preserves unresolved requirements. It is a requirements document, not evidence of implementation.

## 2. Decision register

| ID | Requirement | Current status |
|---|---|---|
| D1 | Hybrid model: courses can be accessed independently and grouped into curated learning paths | **CONFIRMED — Option C** |
| D2 | One course may be reused in multiple learning paths | **CONFIRMED** |
| D3 | Shared course completion across paths | **CONFIRMED — Option A** |
| D3A | Preserve completed course status in path progress while a new reassessment is pending | **CONFIRMED — Option A** |
| D3B | Conditional certificate status: preserve historical course/path certificates; treat separately defined competency credentials according to their applicable standard | **CONFIRMED — Option C** |
| D3C | Trigger reassessment based on credential usage, not merely historical possession or viewing/downloading | **CONFIRMED — Option C** |
| D3D | Missing evidence for a credential-dependent use: block by default, with an authorised, evidence-based exception process for equivalent evidence | **CONFIRMED** — owner accepted recommendation |
| D4 | Course and learning-path enrolment/access model | **CONFIRMED — hybrid model** |
| D5 | Enrolment in a learning path automatically grants path-derived access to its constituent courses, with access provenance retained and existing account, permission, course and payment-entitlement safeguards enforced | **CONFIRMED** |
| D6 | Multiple valid access grants (direct course enrolment, authorised assignment, invitation/restricted enrolment and path-derived access) coexist independently; access is available while at least one valid source remains, subject to global controls and RMP-20 entitlements | **CONFIRMED** |
| D7 | Controlled, single-recipient invitation workflow for an existing Approved Member account, with authenticated single-use acceptance, eligibility/entitlement checks, expiry, pre-acceptance revocation and auditability | **CONFIRMED** |
| D7A | Seven-calendar-day invitation validity, exact expiry timestamp and no automatic extension | **CONFIRMED** |
| D7B | Invitation notifications through in-app history and verified email, with reminders 72 hours after issue and 24 hours before expiry | **CONFIRMED** |
| D7C | Only existing Approved Members may be invited; pre-registration invitations are not supported | **CONFIRMED** |
| D7D | Invitation-created enrolment/access lifecycle after acceptance: Active, Suspended, Withdrawn or Revoked, with source-specific access effects and preserved learning history | **CONFIRMED** |
| D8 | Structural changes to a published learning path create a new version; existing enrolments remain pinned to their enrolled version, while new enrolments use the latest published version | **CONFIRMED** |
 
**Status discipline:** A selected option is not automatically an approved requirement. D1, D2, D3, D3A, D3B, D3C, D3D, D4, D5, D6, D7, D7A–D7D and D8 are confirmed. Unresolved implementation-level rules and detailed learning requirements remain open.

## 3. Confirmed requirements — hybrid learning model (D1) and reusable courses (D2)

The platform supports both independently accessible courses and curated learning paths. A Member may access a course independently or encounter that same course through one or more learning paths. This confirms the learning model only; enrolment, invitation/restriction rules and free/paid entitlement boundaries remain governed by D4 and RMP-20 and are not determined by D1.

A single course record may be referenced by multiple learning paths. Reuse must not create duplicate course records or duplicate copies of course content.

Recommended relationship model:
- `learning_paths` stores learning-path identity and path-level information.
- `courses` stores the canonical course identity and content.
- `learning_path_courses` links a path to a course and stores path-specific settings such as order, mandatory/optional status and path-specific prerequisites.

The same course may occupy different positions and have different mandatory/optional settings in different paths. Course-level prerequisites belong to the course; additional path-specific conditions belong to the path-course relationship.

## 4. Confirmed shared-completion and reassessment policies (D3, D3A–D3C)

An eligible completion of a shared course is recognised across all learning paths containing that course. Each learning path maintains its own independent progress and completion state.

The proposed completion identity is Member + Course + eligible Course Version/criteria, rather than Member + Path + Course. A path calculates its own progress from its own mandatory and optional course relationships.

Optional courses must not compensate for missing mandatory courses. Partial progress must not be treated as course completion. Course completion is distinct from assessment outcomes, practical-lab completion and verified skill status.

### 4.1 Conditional reassessment

The selected policy is conditional reassessment when an approved change materially affects learning outcomes, competency expectations or assessment standards. Routine corrections and non-material content maintenance should not invalidate completion.

The exact materiality rubric, approval workflow, transition period and affected population rules remain to be specified. A new assessment for an unrelated skill must not automatically trigger reassessment.

### 4.2 Historical course completion and path progress — confirmed D3A

When a new reassessment requirement is pending, preserve the Member's historical completed status and continue counting the course as completed in learning-path progress. Historical completion must not be silently erased or overwritten.

Track the new reassessment requirement as a separate outstanding state. This must make clear that the Member's historical course achievement remains complete while newly introduced evidence may still be required for a current competency claim. Historical completion must not imply that the Member has satisfied a newly introduced skill-verification standard.

### 4.3 Certificates and credentials — confirmed D3B

Apply conditional certificate status:
- A course-completion or learning-path-completion certificate remains historical evidence of achievement under the requirements in force when it was issued.
- A separately defined skill/competency credential may require updated evidence when its competency standard materially changes.
- Original certificate issuance records must remain immutable and traceable.
- Any newly issued credential should have its own identifier and link to the new assessment evidence; it must not rewrite the original certificate.

Credential types, expiry/renewal policy, verification-page disclosure and certificate format remain open.

### 4.4 Reassessment based on credential usage — confirmed D3C

Reassessment is based on use/claim of an affected credential under the updated standard, not merely possession, viewing or downloading of a historical certificate.

Viewing/downloading historical records must not trigger reassessment. A credential-dependent action may require current evidence when the relevant credential is used to claim a current competency or satisfy a role requirement. Exact triggers and integrations with recruitment remain to be specified.

### 4.5 Missing evidence — confirmed D3D rule

When a Member attempts a credential-dependent action requiring an updated competency standard and the required evidence is missing:
- Block the credential-dependent claim/use by default.
- Preserve the historical course completion and original certificate.
- Allow an authorised reviewer to assess equivalent existing evidence through a controlled exception process.
- Do not treat self-declaration or an older course certificate alone as proof of the updated standard.
- Record the requirement/standard, evidence reviewed, reviewer, decision, date and rationale.
- Do not grant reviewers authority beyond their existing explicit role and data-scope permissions.

This is not a blanket block on viewing, downloading or retaining historical learning records.

## 5. Confirmed course and learning-path enrolment/access model (D4)

PacketPulse supports three configurable enrolment/access methods. A course or learning path may enable one or more methods according to its access configuration:

- **Self-enrolment:** a Member may enrol directly when self-enrolment is enabled for that course or path.
- **Authorised assignment:** an authorised platform operator may assign a course or path to a Member. Authority must come from explicit permission and record scope; it must not be inferred from an Admin or other role label alone.
- **Invitation/restricted enrolment:** access may be granted through an invitation or a defined restricted-eligibility process instead of open self-enrolment.

All methods must enforce the existing account-state, role/permission, record-scope and access-control requirements. Invitation or assignment must not bypass protected-access rules or grant permissions beyond the actor's authority. Free/paid pricing, payment and entitlement boundaries remain owned by RMP-20 and are not decided by D4.

### 5.1 Path enrolment and constituent-course access — confirmed D5

When a Member is successfully enrolled in a learning path, the platform automatically grants that Member path-derived access to the courses currently linked to that path. The Member does not need to create a separate course enrolment for each constituent course merely to obtain access through the path.

This is inherited access, not a second independently sourced course enrolment. The platform must retain the access provenance, including the originating path enrolment, so that the source and scope of course access can be evaluated and audited. A course remains one canonical course record even when it is included in several paths.

Path-derived access remains subject to the Member's account state, applicable role/permission and record-scope controls, course/path audience and eligibility restrictions, any prerequisite or sequence rules once defined, and the applicable price/entitlement checks governed separately by RMP-20. D5 does not set prices, make a course or path free or paid, define a subscription or bundle, choose a payment provider, or approve creator compensation or revenue sharing. An access grant must not bypass an applicable paid entitlement.

Eligible course completion remains shared under D3, while each path continues to calculate its own progress independently.

### 5.2 Published learning-path versions and existing enrolments — confirmed D8

A published learning path is versioned so that structural changes do not silently alter the requirements or access expectations of Members who are already enrolled.

- **Changes that create a new path version:** adding or removing a course; changing course order/sequence; changing a course from mandatory to optional or optional to mandatory; or changing path-specific prerequisites or progression requirements. These changes must be published as a new path version rather than overwriting the version already used by enrolled Members.
- **Existing enrolments stay pinned:** each path enrolment references the exact published path version accepted at enrolment. Existing Members continue against that version, with its course composition and path-specific requirements. A new version does not silently migrate existing Members.
- **New enrolments use the latest version:** once a new path version is approved and published, new enrolments use the latest published version. Superseded versions are not offered for new enrolment, but remain available to Members already enrolled in them.
- **No automatic course addition/removal for existing Members:** adding a course to a new version does not automatically add it as a requirement or access source to existing enrolments. Removing a course from a new version does not automatically remove that course or its path-derived access from Members pinned to the older version.
- **Progress and achievement:** path progress is calculated against the composition and requirements of the Member's enrolled path version. Preserve the old version's progress and history. Eligible course-completion records remain shared under D3 where course/version/criteria eligibility permits; path completion remains version-specific. A path-version change must not erase, rewrite or falsely complete prior achievements.
- **Voluntary migration:** an existing Member may move to a newer path version only through a controlled migration flow after being shown the material changes and explicitly confirming. The platform must retain the original enrolment/version history and record the migration. Migration must not silently discard old progress or certificates. The exact progress mapping, treatment of newly mandatory courses, migration eligibility and certificate implications remain open and require a separate detailed rule.
- **Global withdrawal exception:** version pinning does not override a global security, legal, safety or policy withdrawal of a course or path. A globally withdrawn item may be blocked for all versions and enrolments; preserve historical evidence and communicate the impact through the applicable approved notification workflow.
- **Non-structural corrections:** wording, typo, formatting and other non-structural maintenance that does not change learning outcomes, course composition, sequence, prerequisites or completion expectations does not by itself require a new path version. Material course-content changes remain subject to the separate course-versioning and reassessment policy under D3, which is still to be fully specified.

This decision governs path-structure versioning and existing enrolments. It does not complete the separate course-content versioning, archival/retention, migration progress-mapping or reassessment-materiality policies.

### 5.3 Multiple access sources and source-specific grants — confirmed D6

A Member may have more than one valid access source for the same canonical course at the same time. The supported sources include direct course self-enrolment, authorised course assignment, invitation/restricted course enrolment and path-derived access under D5. These sources coexist; there is no precedence hierarchy in which a newer or supposedly higher-priority source silently replaces another.

Retain each source as a separately traceable grant or equivalent source record, linked to the Member, canonical course and originating enrolment/assignment/invitation/path record. Do not overwrite or merge source records in a way that loses who or what granted access, the scope of that grant, its applicable conditions or its lifecycle state.

Effective course access is available when at least one applicable source grant is active and valid, and all global access controls and any required RMP-20 commercial entitlement checks pass. A grant from one source must not bypass eligibility, account-state, role/permission, record-scope, course/path audience or applicable paid-entitlement restrictions.

Suspending, expiring, withdrawing or revoking one source grant affects that source only. The Member may continue to access the course when another independent source grant remains active and valid. This does not override a global restriction: account suspension, loss of required permission/eligibility, course withdrawal or another applicable security, legal or policy block may prevent access even when a source grant remains recorded. Historical progress and completion records must not be deleted merely because one access source ends.

Multiple access sources must not create duplicate course identities or duplicate course-progress tracks for the same Member and applicable course/version. Shared completion and independent learning-path progress continue to follow D2 and D3.

D6 does not define course/path prices, paid/free catalogue rules, subscription or bundle models, payment provider, refunds, credits or creator revenue sharing. It also does not decide whether a previous purchase is credited against a later path/package purchase that includes the same course. Those commercial rules belong to RMP-20, with payment execution and financial controls under RMP-12. A technical access grant must not itself create a charge or silently alter a displayed purchase price.

The invitation issuance, acceptance, seven-calendar-day expiry, invitation-specific in-app/verified-email notices and reminders, Approved-Member-only eligibility, pre-acceptance revocation, and post-acceptance lifecycle for invitation-created enrolments are confirmed under D7/D7A–D7D. Equivalent lifecycle rules for self-enrolment, assignment and other non-invitation access sources; detailed path-version migration eligibility, progress mapping and certificate treatment; and broader RMP-23 notification operations remain open. Free/paid pricing, purchase overlap/credit policy and entitlement rules remain with RMP-20.

### 5.4 Invitation issuance, acceptance and expiry — confirmed D7

An invitation is a controlled, restricted enrolment route for one identified existing **Approved Member** account to one specified course or learning path when open self-enrolment is not available or is not the configured route. It is not an invitation to create an account, a recruitment invitation, a role/permission grant or a standalone credential that bypasses normal access checks. Pre-registration invitations are not supported under D7C.

- **Issuer authority:** An invitation may be issued only by an operator whose active permission explicitly covers invitation issuance for the relevant course/path and recipient record scope. Authority must not be inferred from an Admin, Mentor/Instructor or other role label alone. Issuance must be checked against the operator's current permission and scope.
- **Target and use:** Each invitation is bound to one existing Approved Member account and one course or learning path. It is non-transferable and can be accepted only by an authenticated session belonging to that target account. One invitation can produce no more than one accepted enrolment/access source. Repeated acceptance requests must be idempotent and must not create duplicate enrolments, grants or progress tracks. A reissue is a new auditable invitation record; it must not rewrite the history of an earlier expired or revoked invitation.
- **Issue and pending state:** The invitation record must identify its issuer, target Member, target course/path, relevant scope, issue timestamp and a mandatory expiry timestamp exactly seven calendar days after issue. The validity period is fixed; there is no automatic extension. Resending the same invitation does not reset its expiry. A reissue is a new invitation record with its own validity period and audit history. An issued/pending invitation does not itself provide course access.
- **Recipient notifications and reminders — confirmed D7B:** On issue, notify the recipient in the in-app notification centre and by email to the account's registered, verified email address. Send a first reminder 72 hours after issue and a final reminder 24 hours before expiry, using the same in-app and verified-email channels. Suppress any reminder if the invitation is no longer pending or the expiry has been reached. On acceptance or expiry, update the invitation status and notify the issuer in-app. On revocation, update status and notify the recipient and issuer in-app. Notifications must link only to an authenticated, permission-checked destination and must not disclose private Member data. Invitation notifications must not imply delivery merely because queued. SMS, WhatsApp, push and other external channels are not approved by D7B. These are invitation-specific decisions only; RMP-23's wider event catalogue, channel/provider policy, delivery SLAs, retries and preferences remain OPEN.
- **Recipient eligibility — confirmed D7C:** Only an existing Member whose account/profile state is Approved at invitation issuance may be targeted. The recipient must still be Approved when accepting; Pending or otherwise non-Approved accounts cannot be invited or accept. If the Member loses Approved status after issue, acceptance is blocked by the current account/eligibility gate. The invitation remains subject to its original expiry and may be revoked by an authorised issuer; restoring Approved status does not extend its expiry. Invitations to unregistered email addresses or people who have not completed Member approval are not supported.
- **Acceptance checks:** At acceptance, authenticate the recipient and verify that the account matches the invitation target. Revalidate Approved account state, course/path availability, audience and eligibility restrictions, applicable permissions and record scope, any prerequisites once defined, and any required RMP-20 commercial entitlement. Acceptance must not bypass protected-access rules or make a paid course/path free, create a charge, or alter a displayed price. If the invitation is for a learning path, successful acceptance creates the path enrolment and its constituent-course access follows D5. If it is for a course, successful acceptance creates the invitation-derived course access source under D6.
- **Expiry and pre-acceptance revocation:** An invitation becomes expired when its recorded expiry is reached and cannot then be accepted. An operator with the relevant explicit permission and scope may revoke an invitation before acceptance; a revoked invitation cannot be accepted. Repeated or replayed acceptance requests must not create additional enrolments or grants. Once accepted, the invitation record remains historically Accepted; the resulting path enrolment or invitation-derived course grant follows the separate post-acceptance lifecycle below.
- **Post-acceptance lifecycle — confirmed D7D:** The invitation-created enrolment/access source has one of four operational states:
  - **Active:** accepted and currently eligible to provide access, subject to D5/D6, global account/permission/course controls and RMP-20 entitlement checks.
  - **Suspended:** temporarily prevents access from this source. An authorised operator with explicit permission and record scope may suspend and later reinstate it to Active after revalidating all applicable access and entitlement checks. Record the actor, timestamps and reason.
  - **Withdrawn:** the Member voluntarily ends this invitation-created course or path enrolment. It is terminal for that enrolment/source and cannot be reactivated; a new authorised enrolment is required for later access.
  - **Revoked:** an authorised operator terminates this enrolment/access source under explicit permission and record scope, with a recorded reason. It is terminal; a new authorised enrolment is required for later access.
  
  Suspension, withdrawal or revocation affects only the invitation-created source and any course access derived from that originating path enrolment. It does not remove independent direct course access, other valid path-derived access or another valid grant. If another valid source remains, course access may continue under D6. Global account suspension, loss of Approved status or another applicable security/legal/policy block still overrides all source grants. Preserve course progress, completion, assessment evidence and historical certificates; enrolment lifecycle changes must not delete or rewrite achievements. D7D defines the post-acceptance lifecycle for invitation-created enrolments only; equivalent operational rules for other enrolment sources remain OPEN.
- **Audit:** Preserve the invitation identity, issuer, target Member, course/path, issue/expiry/acceptance/revocation timestamps, actor responsible for each state change, previous/new enrolment state and a reason for operator suspension, reinstatement or revocation. Keep the invitation and enrolment records traceable after acceptance, expiry, withdrawal or revocation. Do not expose private Member data through the invitation itself.

D7A–D7D settle invitation validity, invitation-specific notifications, recipient eligibility and the post-acceptance lifecycle for invitation-created enrolments. Implementation must retain the distinction between the invitation's pre-acceptance state (Pending, Accepted, Expired or Revoked) and the accepted enrolment's operational state (Active, Suspended, Withdrawn or Revoked). Exact display copy and localisation remain design details; no additional channel or policy should be inferred from this decision.

## 6. Existing governance and product constraints

- Managed Courses are platform content assets. Under RMP-08, only Community Admin or a normal Admin with an active explicit grant for the relevant content type and actions may create/manage/publish them.
- Mentor/Instructor status does not itself confer course ownership or publication rights.
- Content contribution and publication authority remain separate.
- Evidence precedes verified labels. Course completion must not automatically establish verified skill.
- Preserve privacy, consent, auditability and scoped access to Member evidence.
- Persist progress as source records; do not infer completion from page visits, clicks or time spent. RMP-11 qualifying-event rules remain separate.

## 7. Technical implications to assess

1. Many-to-many LearningPath–Course relationship with path-specific ordering and requirements.
2. Course-level progress/completion records reusable across paths, with independent path progress.
3. Version-aware completion validity and immutable historical achievement records.
4. Separate course completion, assessment/lab evidence, skill verification and credential records.
5. Centralised credential eligibility evaluation for credential-dependent uses.
6. Auditable reassessment decisions and controlled equivalent-evidence exceptions.
7. Server-side access enforcement and scoped content-management permissions.
8. Path-derived course access and independently traceable concurrent access grants, while preserving canonical course identity and a single applicable course-progress history.
9. Server-side evaluation of source-specific grant validity together with global account/permission/content controls and RMP-20 entitlement checks.
10. Reporting that distinguishes historical completion, current reassessment requirements, course progress and path progress.
11. Single-target invitation issuance and authenticated acceptance, expiry/revocation state handling, eligibility revalidation, idempotent acceptance and auditable invitation provenance.
12. Invitation-specific reminder scheduling and delivery through in-app history and verified email, with suppression after terminal invitation states.
13. Separate pre-acceptance invitation states from post-acceptance enrolment-source states; make lifecycle actions source-specific and preserve historical learning evidence.
14. Version published learning-path composition; pin each enrolment to its accepted path version, calculate progress against that version, and keep superseded versions available to existing enrolments unless a global withdrawal applies.
15. Provide a controlled, Member-confirmed migration flow with before/after impact preview and immutable enrolment/version history; exact progress mapping remains open.

These are design implications and proposed architecture, not implementation claims. Developer feasibility and detailed schema/API design have not yet been reviewed.

## 8. Open requirements — next discussion sequence

- Equivalent suspension, withdrawal and revocation procedures for self-enrolment, authorised assignment and other non-invitation access sources; detailed path-version migration eligibility, progress mapping and certificate treatment; separate course-content versioning, archival and reassessment materiality; and broader RMP-23 event catalogue, provider, delivery SLA, retry, preference and retention decisions. Free/paid pricing, purchase overlap/credit policy and entitlement boundaries belong with RMP-20.
- Prerequisites, sequence enforcement, waivers and skip rules.
- Course, module, lesson and learning-material hierarchy and content-block types.
- Lesson/module/course/path completion criteria and required checkpoints.
- Relationship to practical labs and assessments (RMP-16/RMP-17).
- Course and learning-path certificates, credential types, expiry and renewal.
- Course versioning, archival, migration and reassessment materiality rubric.
- Course authoring, review, publication and change-control workflow.
- Catalogue visibility, audience, discovery and accessibility.
- Detailed Member, Mentor/Instructor, Admin and Community Admin permissions.
- Notifications, deadlines, appeals and exception handling.
- Acceptance criteria, analytics events, developer assessment and implementation validation.

## 9. Related RMPs and critical prioritisation

The recommended critical requirements sequence is RMP-16 Practical Labs & Lab Management; RMP-17 Assessments, Skill Verification & Certificates; RMP-18 Community Q&A, Discussions & Groups; RMP-19 Mentoring, Sessions & Events; RMP-23 Messaging & Notification Centre; RMP-24 Community Operations Centre Workflows; and RMP-26 Community Policies, Privacy Notices & Trust.

RMP-20 Services Catalogue, Pricing & Entitlements; RMP-21 Member Dashboard & Progress Centre; RMP-22 Search, Discovery & Recommendations; and RMP-25 Public Website & Information Architecture remain on the roadmap but are deferred as standalone specifications for the reasons recorded in [Critical RMP Prioritisation](critical-rmp-prioritisation.md). Essential module-level search, progress views and existing public routes are not removed by this prioritisation.

The Product Guide confirms one full-scale production release. This criticality recommendation determines requirements-work order only; it does not cancel or reduce confirmed release scope. All new RMP specifications are recommended drafts, not approved requirements or implementation evidence.

## 10. Change control

Do not treat this document as implementation evidence. Keep confirmed decisions distinct from selected/pending options and recommendations. Update this specification only after explicit owner decisions; preserve rationale and unresolved items.

## Product Owner decisions approved — 23 December 2026

The Product Owner approved the following additional learning-policy baseline. These decisions extend, and do not replace, the previously confirmed D1–D8 and D7A–D7D rules.

1. **Path migration:** Migration to a newer published path version is voluntary. Before migration, show a before/after impact preview and require explicit Member confirmation. Never migrate existing enrolments silently.
2. **Progress and evidence mapping:** Preserve the original enrolment, path-version history, progress and achievements. Carry a completed course into the migrated path only when its completion evidence remains valid for the applicable course/version criteria. Newly mandatory or otherwise unmet requirements remain outstanding; migration must not falsely complete the new path. Exact field-level mapping and exceptional cases remain to be specified.
3. **Course-content versioning:** A material change to learning outcomes, competency expectations, prerequisites, assessment standards or completion requirements creates a new course version. Cosmetic, typo and formatting corrections that do not change these requirements do not create a new version. Preserve prior completion and certificate records against the version/criteria under which they were earned.
4. **Archival and withdrawal:** Archiving prevents new enrolments by default. Existing enrolments may continue against their applicable version unless a global security, legal, safety or policy withdrawal requires access to be blocked. Preserve historical learning evidence and communicate material access changes through the approved notification flow.
5. **Prerequisites:** State prerequisites explicitly at course or path level and enforce them at the relevant enrolment/progression point. Any exception must be authorised within an explicit permission and record scope, justified and auditable; the exact exception workflow remains to be specified.
6. **Completion evidence:** Course, path, lab and assessment completion must be based on persisted, relevant evidence. Page opens, views or time spent do not establish completion. RMP-16 supplies practical evidence and RMP-17 owns assessment outcomes and verified-skill decisions.
7. **Commercial boundary:** RMP-15 does not define prices, payment routes or paid entitlements. Apply only a separately approved RMP-20 entitlement policy and RMP-12 finance controls. Do not infer a paid gate from course/path enrolment alone.

**Remaining OPEN / technical work:** detailed progress mapping for every migration edge case; reassessment materiality and transition policy; exact course-version schema and content lifecycle; prerequisite and exception details; non-invitation enrolment-source lifecycle; certificate implications for each migration case; content hierarchy and completion criteria; and implementation/validation. Claude owns the technical design and implementation within these approved boundaries. The Developer independently validates after Claude's completed handoff.


## Product Owner decisions approved — 23 December 2026 (seven recommendations)

On 23 December 2026, the Product Owner approved all seven recommendations below as written. These are **CONFIRMED product-policy defaults**. They extend, and do not replace, D1–D8, D7A–D7D or the additional Product Owner decisions approved earlier on 23 December 2026.

| Area | Confirmed product-policy decision | Boundary / ownership |
|---|---|---|
| Course content hierarchy | Use one consistent hierarchy: **Course Version → ordered Modules → ordered Lessons → typed content blocks and linked activities**. A short course may use one default module rather than a separate flat-course model. | Labs and assessments remain linked activities owned by RMP-16/RMP-17; do not duplicate their records. |
| Completion contract | Each published course version explicitly lists mandatory lessons and the evidence/action that completes each one. A lesson may require a saved checkpoint, a completed linked lab/assessment, or a persisted learner acknowledgement only where the course version explicitly defines that action. Course completion occurs only when every mandatory requirement for that version is satisfied. Optional resources do not block completion. | Page opens, views and time spent never count. RMP-16 owns lab evidence; RMP-17 owns assessment outcomes and verified-skill decisions. |
| Prerequisite model | Distinguish **enrolment prerequisites** (must be met before access starts) from **progression prerequisites** (must be met before a specified module/lesson or completion step). Use progression prerequisites by default; use enrolment prerequisites only when early access would be inappropriate. Apply course-wide prerequisites to all access sources and path-specific prerequisites only within the relevant path version. | Exceptions require an authorised, scoped and auditable decision. The detailed exception workflow remains technical work. |
| Non-invitation access lifecycle | Keep self-enrolment, authorised assignment and path-derived access as separate source grants. Direct self-enrolment becomes Active only after eligibility/prerequisite checks. Member withdrawal ends only that source and preserves progress; later re-enrolment creates a new source record. Assignment suspension/revocation affects only the assigned source. Path-derived access follows its originating path enrolment. Use an expiry only when an explicit expiry was disclosed/configured; do not invent automatic expiry. | Any other valid source may continue to provide access, subject to global account/security/policy controls and RMP-20 entitlements. |
| Path migration and course-version mapping | Carry a previously completed course into a migrated path only when the saved completion evidence satisfies the applicable course version/criteria. Keep old achievements and course completion history even when they do not satisfy a new requirement. Newly mandatory or unmet requirements remain outstanding. If equivalence cannot be established safely, do not mark the new path complete; show the specific outstanding requirement in the impact preview. | Implements the 23 December evidence-preservation decision. Migration remains voluntary and requires explicit confirmation. |
| Certificates and credentials | Course/path completion certificates are immutable historical evidence tied to the course/path version and criteria at issue. They do not automatically expire or become invalid merely because content later changes. Keep verified skill/competency credentials separate under RMP-17; only those credentials may have a separate expiry/renewal rule where their approved standard requires it. | Certificate format, verification fields and any skill-credential expiry remain under RMP-17. |
| Authoring and publication | Use **Draft → Review (where configured) → Published → Archived/Withdrawn**. Published versions are not edited in place; material changes create a new course version. | Only CA or an Admin with the exact active RMP-08 content grant may perform the corresponding management/publication action. This workflow creates no new reviewer permissions. |

### Technical design and implementation details still open

The seven product-policy decisions above are confirmed. The following technical details remain open for Claude's design and the Developer's later independent validation:

- Field-level migration mapping and exceptional cases.
- Course/version and content-block schema; authoring workflow implementation.
- Prerequisite and exception data models and enforcement points.
- Source-grant state transitions, idempotency, audit records and access evaluation.
- API contracts, permission enforcement and testable acceptance criteria.

Claude owns technical design and implementation after the mandatory application-repository context-complete gate. The Developer independently validates after handoff. Technical choices must implement, not reinterpret or override, the confirmed product-policy decisions.

**Status:** The seven recommendations are **CONFIRMED** by Product Owner approval on 23 December 2026. RMP-15 remains **PARTIALLY RESOLVED** because technical design, implementation and validation remain open. Existing D1–D8, D7A–D7D and earlier confirmed decisions are preserved. No RMP-20 entitlement, RMP-16 lab rule, RMP-17 assessment/credential rule or permission boundary is changed by this approval.


## Additional Product Owner decisions — Admin-managed recorded-session media (23 December 2026)

**Status: CONFIRMED — Product Owner direction.** PacketPulse course authoring must support Admin-managed recorded learning sessions as lesson media. This requirement supplements the confirmed Course Version → Modules → Lessons → typed content blocks hierarchy and does not change the existing D1–D8, D7A–D7D or seven approved learning-policy decisions.

1. **Two supported media sources:** An authorised course-content manager can add a recorded session either by uploading a video file for PacketPulse-managed playback or by supplying a supported external video/embed URL. Both methods must be supported. Media is attached as a lesson content block and remains linked to the applicable course version and lesson. Do not require duplicate course, module or lesson records for media.
2. **Permission boundary:** Only Community Admin, or a normal Admin with an active, explicit RMP-08 grant covering the relevant Course content type, record scope and required create/edit/media-attachment/publication actions, may upload, attach, replace, publish or withdraw course media. Admin status alone is insufficient. Mentor / Instructor status does not grant course-media management rights.
3. **Minimal authoring inputs:** When the action starts from a selected course/module/lesson, inherit that destination and its existing section/topic metadata. The Admin should normally need only to select/upload the video file or paste the supported embed URL, review the prefilled display title, and confirm the required rights/recording-use declaration. When starting from a central upload entry point, ask for the destination only where it is not already known. Do not require duplicate manual entry of course, module, lesson, subject, category, level, summary, duration, speaker or other metadata already available from the selected course context or safely obtainable from the media source.
4. **Prefilled contextual metadata:** Use the selected course, module, lesson and their configured major section/topic information as the default source for media classification and related metadata. Prefill the title from the lesson context, uploaded filename or trusted provider metadata where available, and allow the Admin to correct it. Inherit existing topic/category/level/learning-outcome information where it is already defined. Do not invent missing learning outcomes, topic classifications or claims from a filename or external URL; leave unavailable fields unset or offer an optional edit. Do not create a new global course-topic taxonomy through this workflow.
5. **Optional supporting information:** Additional description, presenter/speaker details, recording date, tags, captions/subtitles and transcript may be supplied or populated through supported assistance where useful. These should not become repetitive mandatory form fields. The media experience must still meet the applicable Design System Laws for accessible playback, including keyboard operation, responsive layout, captions/transcript support and truthful loading/error/unsupported states.
6. **Upload processing and availability:** Uploaded media must have a truthful processing lifecycle. The interface must distinguish upload, processing, ready and failed states; provide safe retry/recovery where possible; and not present a video as playable/published before processing and validation succeed. The application must support appropriate private media storage, authorised playback, validated file content/signatures, malware/safety checks, safe limits, media metadata extraction and suitable playback delivery. Exact formats, size/duration/resolution limits, storage, transcoding/streaming architecture and provider choices remain for Claude's technical design and are not selected by this decision.
7. **External embed safety:** Accept only validated HTTPS links from providers/domains explicitly supported by the application. Use safe provider-specific embed handling; do not accept arbitrary iframe/HTML/script snippets or blindly render user-supplied embed code. Apply server-side URL/provider validation, sandbox/CSP and tracking/privacy protections, responsive accessible playback, no autoplay with sound, and clear loading/error/unsupported fallbacks. Provider allowlist, metadata integration and any click-to-load implementation remain for Claude to design; this decision does not select an external provider.
8. **Rights, recording privacy and audience:** Before attaching/publishing a recording, the authorised Admin must confirm that PacketPulse has the necessary right/authority to host or link the recording and that identifiable participants have been appropriately informed/consented where required for the intended use. Do not publish recordings containing confidential employer/client information, private participant details or other restricted material without appropriate clearance/redaction. Keep any supporting permission evidence private and access-controlled under the applicable RMP-06/RMP-08/RMP-10/RMP-26 rules. Media inherits the visibility and access rules of its course/lesson; adding a video or embed does not make the course or recording public.
9. **Version and publication integrity:** Course media is managed within the approved draft/review/publish lifecycle and the immutable course-version rules. Do not silently modify a published course version or existing Member requirements. Material changes to outcomes, competency expectations, prerequisites, assessment standards or completion requirements follow the confirmed new-course-version rule. Exact treatment and revision history for non-material optional media additions/replacements remain a technical design detail and must preserve auditability and learner experience.

**Claude-owned technical design:** define the media/content-block data model, upload and processing pipeline, safe file allowlist and numeric limits, private storage and playback authorization, transcoding/streaming strategy, external-provider allowlist and embed integration, metadata extraction, captions/transcripts support, audit records, failure/retry behaviour, version attachment/revision handling, cost/operational impact and test plan. Return a Product Owner decision only if a technical choice changes product policy, privacy/consent, permission, provider commitments, material cost or consequential user-facing behaviour. The Developer independently validates the completed implementation after handoff.

This decision establishes the product capability and minimal-input authoring principle. It does not claim the upload/player/embed capability has been implemented or validated.


## Product Owner decision and architecture assessment — MEGA Pro Lite / MEGA S4 (23 December 2026)

**Status: CONFIRMED conditional architecture direction; contractual approval and technical validation remain OPEN.** On 23 December 2026, the Product Owner accepted MEGA S4 as PacketPulse's preferred candidate object-storage integration for recorded course-session media, subject to the mandatory gates below. The developer's proposed plan is MEGA Pro Lite, quoted as 750 GB storage and 12 TB transfer. The subscription has **not** been purchased or activated. This decision selects a preferred candidate for evaluation and architecture design; it does not authorise purchase, establish MEGA as an unconditional production dependency, or claim implementation/validation.

### 1. Capacity and quota interpretation

- The developer-provided Pro Lite figures are 750 GB storage and 12 TB transfer. Reconfirm the exact offer, region, billing period, tax, renewal, eligibility and quota details at the time of purchase; plan presentation can vary by country and change over time.
- **Do not treat the quoted 12 TB Cloud Drive transfer quota as S4 video-streaming egress.** MEGA distinguishes Cloud Drive transfer (downloads/streaming through MEGA Drive/web/app or shared Drive links) from object-storage egress (S4 API and S4 object URLs). S4 API downloads/streaming are counted under the separate S4 egress policy, not the Cloud Drive transfer allowance.
- MEGA's published S4 fair-use terms describe a threshold of five times the stored data per month; usage above that may be treated as excessive and lead to limits or additional charges after notice. This is not an unconditional transfer guarantee or a fixed 12 TB S4 allowance. Any arithmetic such as 750 GB × 5 = 3.75 TB/month is only an illustrative ceiling if MEGA confirms that the full 750 GB is the applicable average S4 stored-data basis for this exact Pro Lite offer. Do not use that figure as a production capacity commitment until MEGA confirms the quota calculation in writing.
- Confirm in writing whether the Pro Lite 750 GB storage allocation is shared between MEGA Cloud Drive and S4 object storage, how average stored data is measured for S4 egress, what counts toward stored data, the relevant monthly measurement/reset window, fair-use handling, overage restrictions/charges and whether any separate object-storage limits apply.
- Recalculate video capacity using actual source bitrates, processed rendition count/bitrate, captions/transcripts, thumbnails, temporary processing files, retention and independent backup copies. Do not use the earlier 12 TB / 5,333 viewer-hour estimate for S4 playback.

### 2. Contractual and account-use gate — mandatory before production use

- MEGA's S4 Additional Terms include an **End Users / Service Provider Exception**. If a customer uses S4 to provide services to its own end users, it may request special permission from MEGA. Written approval allows the customer to manage/process content takedowns, abuse reports and other compliance matters for those end users directly, subject to continuing responsibility for compliance, prompt action on notices and indemnity; MEGA may revoke the permission in specified circumstances.
- PacketPulse intends to deliver recorded course media to its own Members. Therefore, before using S4 for Member-facing production delivery, obtain written approval from MEGA under the Service Provider Exception that expressly covers PacketPulse's intended education/community platform use, streaming/serving stored video to Members, operational moderation/takedown handling and the relevant account/plan. Ask MEGA to specify any required end-user terms, abuse/takedown workflow, contact/notice process, liability/indemnity, and restrictions.
- MEGA's plan information describes Pro plans as personal-use plans and Business as the offering with business account administration and team flexibility. This alone does not establish that PacketPulse's proposed use is prohibited, but it makes written confirmation of Pro Lite's suitability essential. Ask MEGA whether Pro Lite is permitted for the organisation-operated service or whether Business/Pro Flexi or another commercial arrangement is required. Do not assume S4 being technically enabled means the intended service-provider use is authorised.
- The Service Provider Exception and the applicable MEGA General Terms, S4 Additional Terms and Privacy Policy must be reviewed together. If MEGA does not provide the required written approval or the terms are unsuitable, do not deploy S4 for Member-facing delivery; Claude must present alternatives for Product Owner decision.

### 3. Preferred conditional architecture

1. **Provider-neutral media-storage adapter:** PacketPulse owns the media metadata, authorization, lesson/course-version mapping and storage-provider abstraction. MEGA S4 is the preferred first adapter. Keep a provider replacement possible without changing course records, lesson content blocks or Member-facing routes.
2. **S4 object storage, not consumer Drive links, as the preferred application origin:** Use private S4 buckets/objects for uploaded originals and processed renditions. Do not build production playback around public MEGA Cloud Drive share links or expose permanent public S4 object URLs.
3. **Credentials and IAM:** Keep access keys server-side in approved secret management; never expose them to browsers/mobile clients, logs or source control. Create narrowly scoped IAM identities/policies for upload, processing, playback and deletion tasks; rotate/revoke credentials and audit privileged access.
4. **Upload:** Authorize the Admin through the exact active RMP-08 grant. Create a pending media record, validate file policy and use a tested backend-mediated or narrowly scoped presigned PUT/multipart upload. The S4 specification states presigned POST is unsupported, so do not design around presigned POST. Browser CORS and the selected upload method require a real integration test before direct browser upload is approved.
5. **Multipart specifics:** Test S4's documented multipart deviations rather than assuming full AWS S3 behaviour. The current specification describes minimum 5 MB non-final parts, consistent sizing of preceding parts, no re-upload of an already uploaded part, and MD5 support while several newer checksum headers are unsupported. Design part sizing, retries, interrupted upload recovery and abort/cleanup around those constraints.
6. **Processing:** Preserve the authorised original. Run media probing, safe transcoding/packaging, thumbnail generation and caption/transcript association in a controlled processing service. Store every processed rendition under a distinct immutable object key. S4 does not provide PacketPulse's transcoding, adaptive packaging, captioning or CDN service; these remain separate application/processing responsibilities and must be costed.
7. **Playback and access:** PacketPulse checks authentication, account status, current course/lesson enrolment/access-source state, permissions, course version and applicable RMP-20 entitlement before providing playback. Use short-lived signed GET URLs or a controlled media gateway, support HTTP byte ranges and seeking, and renew access safely. Never persist signed playback URLs as canonical media references or include them in notifications. Test expiry, range requests, CORS, cache behaviour, concurrency and quota accounting together.
8. **Object version integrity:** S4's documented GetObject API does not support normal S3 `versionId` reads. Implement application-level immutable object keys and media-revision records. Never overwrite a media object referenced by a published course version. Preserve course version → lesson content block → media revision → object key, checksum, processing state, rights-evidence reference and audit history.
9. **Encryption and privacy:** S4 is not MEGA's consumer zero-knowledge/user-controlled-encryption storage. Its S4 terms say UCE does not apply. Treat the provider-managed encryption and access model as a distinct security boundary; assess data classification, credentials, object/bucket policy, transport and at-rest protections, access logging, key custody, and whether additional application-level encryption is required. Do not claim end-to-end or zero-knowledge encryption for S4.
10. **Backup, recovery and deletion:** Do not treat the same MEGA account/bucket as the only backup. Design a separate recovery copy, test export/restore of originals, renditions and metadata mappings, and apply RMP-10 retention/deletion and restore-reapplication controls.
11. **Capacity, performance and geography:** Monitor S4 stored data, average stored data used for egress calculation, original-to-rendition multiplier, monthly egress, viewer-hours, concurrency, failures, retries and quota headroom. Check the actual available S4 regions and test startup, seeking, sustained playback and concurrent sessions from expected Member geographies, especially India. Add a CDN or separate delivery service only where testing justifies it and private authorization remains enforced.
12. **Exit and portability:** Keep S4 identifiers behind the adapter and provide a tested migration/export route to another object-storage provider. Course records must not contain provider URLs as their only permanent source of truth.

### 4. Final project-completion assessment and handoff deliverables

At the final project-completion handoff, after the mandatory application-repository context-complete gate and Claude's implementation package, Claude must return the following consolidated assessment and evidence package. The Developer then independently reviews and validates the completed handoff:

- Written MEGA approval under the Service Provider Exception for PacketPulse's proposed Member-facing service; confirmation that Pro Lite is suitable for that use and that S4 is enabled for the exact offer/account/region. Obtain the written scope and conditions, not only a general support response saying S4 is available.
- Written confirmation of Cloud Drive versus S4 quota boundaries, whether the storage allocation is shared, the Pro Lite S4 storage amount, S4 egress calculation and fair-use measurement period, overage/limit response, API/request constraints, costs, tax, renewal, support and account-recovery implications.
- An S4 API proof of concept covering private buckets/IAM, single and multipart upload, supported checksum validation, aborted/interrupted upload recovery, byte-range GET, short-lived presigned GET, expiry/renewal, deletion, quota behaviour and export/restore.
- Browser CORS and upload-path tests; demonstrate why the selected backend-mediated or presigned PUT/multipart method is safe and reliable.
- Threat/privacy assessment for S4's non-UCE encryption model, data location, credentials, IAM, object access, recording rights/participant-consent evidence, takedowns and abuse handling.
- Video pipeline and playback tests: original preservation, transcoding/packaging, rendition selection, captions/transcripts, responsive playback, range seeking, expired access, revocation after access removal, concurrent playback and India network performance.
- Realistic storage/egress model and alerts based on actual course-session bitrates, rendition retention and expected learner viewing; separate backup/restore and provider-exit tests.
- A written recommendation on whether MEGA Pro Lite is suitable or whether Business/Pro Flexi/another provider is needed, with cost and operational trade-offs. Provider choice, material cost or changes to privacy, permission or user experience must return to the Product Owner.

### 5. Decision record and status

**Timing agreed with Product Owner:** The consolidated MEGA/S4 technical assessment and status update will be provided at the end of project completion, after Claude's implementation/handoff package is available. This is not an immediate blocker for unrelated development. During development, keep the media-storage interface provider-neutral and do not create a production dependency on S4 or serve Member-facing recordings through it. Before Member-facing production activation, written MEGA Service Provider Exception approval, account/plan/quota suitability confirmation, security/performance evidence and independent Developer validation remain mandatory.

**Product Owner decision, 23 December 2026:** MEGA S4 is CONFIRMED as the preferred conditional object-storage integration direction for recorded course-session media. Pro Lite (750 GB storage / 12 TB Cloud Drive transfer as quoted by the developer) remains the proposed subscription and has not been purchased. The 12 TB Cloud Drive transfer figure is not S4 egress. Written MEGA Service Provider Exception approval and confirmation of plan/quota suitability are mandatory before Member-facing production use. Claude owns technical assessment/design and implementation after the required context-complete gate; the Developer independently validates completed implementation.

**RMP-15 status remains PARTIALLY RESOLVED.** This decision does not claim purchase, MEGA contract approval, API proof of concept, implementation or independent validation.

**Sources reviewed (23 December 2026):** MEGA Pro pricing/plan comparison; MEGA General Terms and MEGA S4 Additional Terms (including the Service Provider Exception); MEGA Help Centre guidance on Cloud Drive transfer quota versus S4 object-storage egress; MEGA's official `meganz/s4-specs` S3/IAM API specification. Recheck the live terms, offer and quota details before purchase.


## Product Owner decision — course progress and the ten-minute session-expiry warning (24 December 2026)

**Status: CONFIRMED cross-RMP requirement.** The RMP-09 ten-minute absolute-session-expiry warning applies while a Member or authorised content manager uses RMP-15 course and recorded-session features. The warning is in-app, session-scoped and uses the server-recorded 48-hour expiry timestamp; it does not extend the session.

- Preserve course/module/lesson progress, acknowledgements, completion evidence, uploaded-media records and draft metadata only when the relevant state has been successfully persisted by the server. Show saved/processing/failed states truthfully.
- The warning may direct the user to an existing lesson-progress or course-draft save action where such an action is available. Do not claim that a video viewing position, an upload, processing job or draft is saved unless the relevant server record confirms it.
- Do not infer course completion from the warning, viewing time, session duration or session expiry. Existing RMP-15 completion rules remain based on the published version's persisted mandatory requirements.
- At absolute expiry, invalidate the session under RMP-09. Preserve persisted course records and permit access again only after reauthentication and current account/permission/entitlement checks. No grace period is introduced.

The shared warning/event lifecycle is specified in RMP-09 and RMP-23. Claude owns the course-specific save/resume integration and related acceptance tests; Developer independently validates after handoff. This decision does not change the media-storage provider or MEGA project-completion handoff.
