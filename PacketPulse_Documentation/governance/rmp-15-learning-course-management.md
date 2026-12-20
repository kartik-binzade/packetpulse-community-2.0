# RMP-15 — Learning & Course Management

**Status:** In Progress — requirements being discussed; not a complete or implementation-ready specification  
**Owner:** Product Owner  
**Last updated:** 21 December 2026  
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
| D7 | Controlled, single-recipient invitation workflow for an existing Member account, with authenticated single-use acceptance, eligibility/entitlement checks, expiry, pre-acceptance revocation and auditability | **CONFIRMED** |
 
**Status discipline:** A selected option is not automatically an approved requirement. D1, D2, D3, D3A, D3B, D3C, D3D, D4, D5, D6 and D7 are confirmed. Unresolved implementation-level rules and detailed learning requirements remain open.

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

Eligible course completion remains shared under D3, while each path continues to calculate its own progress independently. Treatment of courses added to or removed from a path after a Member has enrolled remains open and must be addressed with path versioning and enrolment lifecycle rules.

### 5.2 Multiple access sources and source-specific grants — confirmed D6

A Member may have more than one valid access source for the same canonical course at the same time. The supported sources include direct course self-enrolment, authorised course assignment, invitation/restricted course enrolment and path-derived access under D5. These sources coexist; there is no precedence hierarchy in which a newer or supposedly higher-priority source silently replaces another.

Retain each source as a separately traceable grant or equivalent source record, linked to the Member, canonical course and originating enrolment/assignment/invitation/path record. Do not overwrite or merge source records in a way that loses who or what granted access, the scope of that grant, its applicable conditions or its lifecycle state.

Effective course access is available when at least one applicable source grant is active and valid, and all global access controls and any required RMP-20 commercial entitlement checks pass. A grant from one source must not bypass eligibility, account-state, role/permission, record-scope, course/path audience or applicable paid-entitlement restrictions.

Suspending, expiring, withdrawing or revoking one source grant affects that source only. The Member may continue to access the course when another independent source grant remains active and valid. This does not override a global restriction: account suspension, loss of required permission/eligibility, course withdrawal or another applicable security, legal or policy block may prevent access even when a source grant remains recorded. Historical progress and completion records must not be deleted merely because one access source ends.

Multiple access sources must not create duplicate course identities or duplicate course-progress tracks for the same Member and applicable course/version. Shared completion and independent learning-path progress continue to follow D2 and D3.

D6 does not define course/path prices, paid/free catalogue rules, subscription or bundle models, payment provider, refunds, credits or creator revenue sharing. It also does not decide whether a previous purchase is credited against a later path/package purchase that includes the same course. Those commercial rules belong to RMP-20, with payment execution and financial controls under RMP-12. A technical access grant must not itself create a charge or silently alter a displayed purchase price.

The invitation issuance, acceptance, expiry and pre-acceptance revocation baseline is defined under confirmed D7. The exact invitation validity duration and policy bounds, reminder schedule and delivery channel, support for invitations before a Member account exists, post-acceptance suspension/withdrawal/revocation procedures, and the effect of path-composition changes on existing enrolments remain open. Free/paid pricing, purchase overlap/credit policy and entitlement rules remain with RMP-20.

### 5.3 Invitation issuance, acceptance and expiry — confirmed D7

An invitation is a controlled, restricted enrolment route for one identified existing Member account to one specified course or learning path when open self-enrolment is not available or is not the configured route. It is not an invitation to create an account, a recruitment invitation, a role/permission grant or a standalone credential that bypasses normal access checks.

- **Issuer authority:** An invitation may be issued only by an operator whose active permission explicitly covers invitation issuance for the relevant course/path and recipient record scope. Authority must not be inferred from an Admin, Mentor/Instructor or other role label alone. Issuance must be checked against the operator's current permission and scope.
- **Target and use:** Each invitation is bound to one existing Member account and one course or learning path. It is non-transferable and can be accepted only by an authenticated session belonging to that target account. One invitation can produce no more than one accepted enrolment/access source. Repeated acceptance requests must be idempotent and must not create duplicate enrolments, grants or progress tracks. A reissue is a new auditable invitation record; it must not rewrite the history of an earlier expired or revoked invitation.
- **Issue and pending state:** The invitation record must identify its issuer, target Member, target course/path, relevant scope, issue timestamp and a mandatory expiry timestamp. An issued/pending invitation does not itself provide course access. The exact validity duration and policy bounds remain open; an invitation must not be issued without an expiry.
- **Acceptance checks:** At acceptance, authenticate the recipient and verify that the account matches the invitation target. Revalidate account state and Member approval, course/path availability, audience and eligibility restrictions, applicable permissions and record scope, any prerequisites once defined, and any required RMP-20 commercial entitlement. Acceptance must not bypass protected-access rules or make a paid course/path free, create a charge, or alter a displayed price. If the invitation is for a learning path, successful acceptance creates the path enrolment and its constituent-course access follows D5. If it is for a course, successful acceptance creates the invitation-derived course access source under D6.
- **Expiry and revocation:** An invitation becomes expired when its recorded expiry is reached and cannot then be accepted. An operator with the relevant explicit permission and scope may revoke an invitation before acceptance; a revoked invitation cannot be accepted. Once accepted, the resulting path enrolment or invitation-derived course grant is governed by D5/D6. Later suspension, withdrawal and revocation procedures for an accepted enrolment/grant remain part of the wider lifecycle work still open.
- **Audit:** Preserve the invitation identity, issuer, target Member, course/path, issue/expiry/acceptance/revocation timestamps, actor responsible for each state change and a reason where an authorised operator revokes it. Keep the invitation record traceable after acceptance, expiry or revocation. Do not expose private Member data through the invitation itself.

D7 defines invitations for existing Member accounts only. Whether invitations may be sent before registration or to an unregistered email address, the identity-binding process for such invitations, notification/delivery channels, reminder cadence and templates, and the exact validity period remain open. These open details must not be filled by implementation assumptions.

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

These are design implications and proposed architecture, not implementation claims. Developer feasibility and detailed schema/API design have not yet been reviewed.

## 8. Open requirements — next discussion sequence

- Invitation validity duration and policy bounds; reminder schedule, notification channel and delivery template; pre-registration invitations; post-acceptance suspension, withdrawal and revocation procedures; and the effect of path composition changes on existing enrolments. Free/paid pricing, purchase overlap/credit policy and entitlement boundaries belong with RMP-20.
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