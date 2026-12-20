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
| D3 | Shared course completion across paths | Option A selected; package confirmation pending |
| D3A | Preserve completed course status in path progress while a new reassessment is pending | Option A selected; package confirmation pending |
| D3B | Conditional certificate status: preserve historical course/path certificates; treat separately defined competency credentials according to their applicable standard | Option C selected; package confirmation pending |
| D3C | Trigger reassessment based on credential usage, not merely historical possession or viewing/downloading | Option C selected; package confirmation pending |
| D3D | Missing evidence for a credential-dependent use: block by default, with an authorised, evidence-based exception process for equivalent evidence | **CONFIRMED** — owner accepted recommendation |
| D4 | Course and learning-path enrolment/access model | OPEN; hybrid enrolment was recommended but not selected |
 
**Status discipline:** A selected option is not automatically an approved requirement. D1, D2 and D3D are confirmed. D3/D3A/D3B/D3C remain selected but pending explicit confirmation of the relevant package.

## 3. Confirmed requirements — hybrid learning model (D1) and reusable courses (D2)

The platform supports both independently accessible courses and curated learning paths. A Member may access a course independently or encounter that same course through one or more learning paths. This confirms the learning model only; enrolment, invitation/restriction rules and free/paid entitlement boundaries remain governed by D4 and RMP-20 and are not determined by D1.

A single course record may be referenced by multiple learning paths. Reuse must not create duplicate course records or duplicate copies of course content.

Recommended relationship model:
- `learning_paths` stores learning-path identity and path-level information.
- `courses` stores the canonical course identity and content.
- `learning_path_courses` links a path to a course and stores path-specific settings such as order, mandatory/optional status and path-specific prerequisites.

The same course may occupy different positions and have different mandatory/optional settings in different paths. Course-level prerequisites belong to the course; additional path-specific conditions belong to the path-course relationship.

## 4. Selected shared-completion policy (D3) — pending package confirmation

The selected direction is that an eligible completion of a shared course should be recognised across learning paths containing that course. Each learning path still maintains its own independent progress and completion state.

The proposed completion identity is Member + Course + eligible Course Version/criteria, rather than Member + Path + Course. A path calculates its own progress from its own mandatory and optional course relationships.

Optional courses must not compensate for missing mandatory courses. Partial progress must not be treated as course completion. Course completion is distinct from assessment outcomes, practical-lab completion and verified skill status.

### 4.1 Conditional reassessment

The selected policy is conditional reassessment when an approved change materially affects learning outcomes, competency expectations or assessment standards. Routine corrections and non-material content maintenance should not invalidate completion.

The exact materiality rubric, approval workflow, transition period and affected population rules remain to be specified. A new assessment for an unrelated skill must not automatically trigger reassessment.

### 4.2 Historical course completion and path progress

The selected direction is to preserve the completed status and continue counting the course as completed in learning-path progress while a new reassessment requirement is pending. Historical completion must not be silently erased or overwritten.

A separate outstanding reassessment state should make clear that the Member's historical course achievement remains complete while newly introduced evidence may still be required for a current competency claim. This must not imply that the Member has satisfied a newly introduced skill-verification standard.

### 4.3 Certificates and credentials

The selected direction is conditional certificate status:
- A course-completion or learning-path-completion certificate remains historical evidence of achievement under the requirements in force when it was issued.
- A separately defined skill/competency credential may require updated evidence when its competency standard materially changes.
- Original certificate issuance records must remain immutable and traceable.
- Any newly issued credential should have its own identifier and link to the new assessment evidence; it must not rewrite the original certificate.

Credential types, expiry/renewal policy, verification-page disclosure and certificate format remain open.

### 4.4 Reassessment based on credential usage

The selected direction is that reassessment is based on use/claim of an affected credential under the updated standard, not merely possession, viewing or downloading of a historical certificate.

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

## 5. Existing governance and product constraints

- Managed Courses are platform content assets. Under RMP-08, only Community Admin or a normal Admin with an active explicit grant for the relevant content type and actions may create/manage/publish them.
- Mentor/Instructor status does not itself confer course ownership or publication rights.
- Content contribution and publication authority remain separate.
- Evidence precedes verified labels. Course completion must not automatically establish verified skill.
- Preserve privacy, consent, auditability and scoped access to Member evidence.
- Persist progress as source records; do not infer completion from page visits, clicks or time spent. RMP-11 qualifying-event rules remain separate.

## 6. Technical implications to assess

1. Many-to-many LearningPath–Course relationship with path-specific ordering and requirements.
2. Course-level progress/completion records reusable across paths, with independent path progress.
3. Version-aware completion validity and immutable historical achievement records.
4. Separate course completion, assessment/lab evidence, skill verification and credential records.
5. Centralised credential eligibility evaluation for credential-dependent uses.
6. Auditable reassessment decisions and controlled equivalent-evidence exceptions.
7. Server-side access enforcement and scoped content-management permissions.
8. Reporting that distinguishes historical completion, current reassessment requirements, course progress and path progress.

These are design implications and proposed architecture, not implementation claims. Developer feasibility and detailed schema/API design have not yet been reviewed.

## 7. Open requirements — next discussion sequence

- Enrolment and access: self-enrolment, assignment, invitation/restricted access; free/paid entitlement boundaries belong with RMP-20.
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

## 8. Related RMPs and critical prioritisation

The recommended critical requirements sequence is RMP-16 Practical Labs & Lab Management; RMP-17 Assessments, Skill Verification & Certificates; RMP-18 Community Q&A, Discussions & Groups; RMP-19 Mentoring, Sessions & Events; RMP-23 Messaging & Notification Centre; RMP-24 Community Operations Centre Workflows; and RMP-26 Community Policies, Privacy Notices & Trust.

RMP-20 Services Catalogue, Pricing & Entitlements; RMP-21 Member Dashboard & Progress Centre; RMP-22 Search, Discovery & Recommendations; and RMP-25 Public Website & Information Architecture remain on the roadmap but are deferred as standalone specifications for the reasons recorded in [Critical RMP Prioritisation](critical-rmp-prioritisation.md). Essential module-level search, progress views and existing public routes are not removed by this prioritisation.

The Product Guide confirms one full-scale production release. This criticality recommendation determines requirements-work order only; it does not cancel or reduce confirmed release scope. All new RMP specifications are recommended drafts, not approved requirements or implementation evidence.

## 9. Change control

Do not treat this document as implementation evidence. Keep confirmed decisions distinct from selected/pending options and recommendations. Update this specification only after explicit owner decisions; preserve rationale and unresolved items.