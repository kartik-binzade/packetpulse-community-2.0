# RMP-15 — Learning & Course Management

**Status:** In Progress — requirements being discussed; not a complete or implementation-ready specification  
**Owner:** Product Owner  
**Last updated:** 17 December 2026  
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
 
**Status discipline:** A selected option is not automatically an approved requirement. D1, D2, D3, D3A, D3B, D3C, D3D and D4 are confirmed. Unresolved implementation-level rules and detailed learning requirements remain open.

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

The following details remain open: whether enrolling in a learning path automatically grants access/enrolment to its constituent courses; how multiple enrolment sources interact; and the rules for invitation expiry, enrolment suspension, withdrawal and revocation.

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
8. Reporting that distinguishes historical completion, current reassessment requirements, course progress and path progress.

These are design implications and proposed architecture, not implementation claims. Developer feasibility and detailed schema/API design have not yet been reviewed.

## 8. Open requirements — next discussion sequence

- Detailed enrolment/access lifecycle: path-to-course access inheritance, precedence when multiple enrolment sources exist, invitation expiry, suspension, withdrawal and revocation. Free/paid entitlement boundaries belong with RMP-20.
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