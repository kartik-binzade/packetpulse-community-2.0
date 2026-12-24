# RMP-17 — Assessments, Skill Verification & Certificates

**Status:** PARTIALLY RESOLVED — assessment and credential policy baseline owner-approved 23 December 2026; detailed standards, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** Assessment design, attempts, scoring, evidence, verification, certificates, retakes, appeals and controlled reviewer access.

## 1. Purpose and product fit

Define how PacketPulse evaluates knowledge and practical capability, records reliable evidence and issues truthful completion or competency credentials. The system must preserve the distinction between a Member's self-declared skills, course completion, lab activity, assessment evidence, verified skills, certifications and employment evidence.

This specification is a proposed baseline. It does not approve a particular assessment engine, proctoring system, credential standard or certificate design.

## 2. Existing constraints

- The Product Guide defines **Learn concepts → Practice → Assessment → Evidence / Badge → Career readiness**. Members may skip concept material where allowed, but cannot bypass required assessment criteria for a verified-skill claim.
- Assessment attempts and outcomes must be recorded. A badge or verified-skill label requires defined passing criteria and a supporting evidence record.
- Pending Members cannot use protected assessments. Protected access requires the relevant Member approval and permissions.
- RMP-11 assessment events are owner-approved: a submitted attempt with a recorded outcome, or completion of a required assessment step. Opening an assessment, abandoned attempts and repeated client-side events are excluded.
- RMP-15 owns course/path completion and its unresolved certificate/credential implications. RMP-16 owns lab execution and lab evidence. Completion in either module must not automatically verify a skill.
- HR may use eligible assessment outcomes for candidate filtering only under the approved recruiter-visibility and data-scope rules; HR cannot edit attempts, grades, evidence or verified-skill status.

## 3. Recommended assessment model

### 3.1 Assessment definition

Each assessment should have a stable ID, purpose, mapped skill/competency, target level, prerequisites, instructions, assessment type, version, question/task set, scoring rubric, pass criteria, allowed attempts, availability window, result disclosure, review policy and owner.

Recommended supported categories:
- knowledge checks (for example, multiple-choice or short response);
- scenario-based troubleshooting and decision tasks;
- practical tasks linked to an RMP-16 lab;
- reviewer-evaluated submissions where objective automated marking is unsuitable.

Do not treat format as proof of validity. Every assessment must map to a stated learning outcome or competency and define what the result supports.

### 3.2 Versioning and integrity

Published assessment versions should be immutable. Corrections or changed skill standards create a new version and preserve prior attempt/result records. Randomised question selection, item pools, time limits and other integrity controls may be used where the assessment design justifies them.

**Recommended default:** no blanket webcam, biometric or invasive proctoring requirement. Use proportionate integrity controls based on credential risk, threat model, privacy impact and accessibility. Any proctoring or identity-checking feature needs explicit owner approval and developer/privacy review.

### 3.3 Attempt lifecycle

Recommended states: Available → In Progress → Submitted → Auto-evaluated or Awaiting Review → Passed / Not Passed / Invalidated. Show expired, withdrawn, interrupted and technical-failure states distinctly where applicable.

Each attempt must record Member, assessment/version, start and submission times, answers or task evidence as appropriate, evaluation method, rubric version, result, reviewer (if any), and audit history. A client-side success message is not a recorded submission. Submission should be idempotent and protected against replay or duplicate grading.

### 3.4 Scoring and pass criteria

The assessment owner must define the scoring rubric and pass threshold before publication. Criteria should be outcome-based and consistent for the same assessment version. For manual or practical review, provide rubric dimensions and evidence requirements rather than an unexplained subjective pass/fail.

Do not create a universal score threshold across unrelated skills. Do not expose question banks, answer keys or protected grading metadata to unauthorised users.

### 3.5 Retakes, appeals and corrections

**Recommended default:** permit reassessment under an explicitly published per-assessment policy; define any attempt limits, waiting period, fee or support exception only after owner review. A technical failure must not be treated as a failed attempt without evidence. Members should be able to request review of an outcome, and authorised reviewers should record the reason and decision. Preserve original attempts and decisions; corrections create traceable subsequent records rather than silently overwriting history.

### 3.6 Skill verification and evidence

A verified-skill record should identify the skill, level/criteria, evidence sources, assessment/version, outcome, evaluator/system, decision timestamp, validity/review policy and visibility scope. A self-declared profile skill remains self-declared until the configured evidence criteria are met.

Assessment completion, a passing score, course completion, lab completion and a verified-skill designation are separate states. Only create a verified-skill record when the approved competency criteria are satisfied.

### 3.7 Certificates and credentials

Keep at least these concepts separate:
- course-completion certificate (evidence that a course's completion requirements were met);
- learning-path-completion certificate (evidence that path requirements were met);
- skill/competency credential (evidence against a defined competency standard);
- external certification entered by the Member (not a PacketPulse-issued award).

Preserve immutable issuance records, unique identifiers, issue date, issuer, criteria/version and supporting evidence reference. A public verification page must reveal only the minimum information needed to confirm authenticity and status. Revocation, correction, expiry and reissue must be auditable and must not rewrite the historical record.

RMP-15's selected certificate/reassessment policy remains pending confirmation. Do not assume automatic expiry, renewal or reassessment triggers until the owner resolves that package.

## 4. Permissions, privacy and recruiter use

- Members can view their own attempts, results and certificates, subject to clear state explanations.
- Assessment authors/reviewers require explicit scope and separation from unauthorised result changes.
- Mentor / Instructor status alone grants no assessment authoring, grading, override or publication permission.
- HR can only view evidence fields needed for an approved candidate-search purpose and only for Members currently Approved and opted in to Open to recruiters, within the HR grant/data scope.
- Never expose answer keys, other learners' records, private reviewer notes, personal identifiers or evidence files publicly.
- Apply RMP-10 retention/deletion and export boundaries. Certificates downloadable by Members remain limited to their own permitted records.

## 5. Recommended acceptance criteria

1. Every published assessment has a mapped outcome/skill, version and explicit pass criteria.
2. Attempts and results persist with immutable links to the assessment version and evidence.
3. Abandoned/opened attempts do not count as RMP-11 qualifying events.
4. Duplicate submissions cannot create duplicate attempts or scoring events.
5. A skill remains self-declared until the configured evidence and passing criteria are satisfied.
6. Course/lab completion alone cannot generate a verified-skill status.
7. Certificates accurately identify their type and supporting criteria.
8. Result corrections, appeals, invalidations and credential status changes are auditable.
9. HR access obeys current Member approval, consent and scoped candidate-search permissions server-side.
10. Assessment access and evidence are tested against direct-URL/API permission bypass.

## 6. Open decisions and developer assessment

OPEN: assessment authoring roles; item formats; manual-review workflow; retake/attempt limits and cooldowns; result disclosure; assessment time limits; accessibility accommodations; integrity controls; proctoring applicability; skill taxonomy and levels; certificate templates and verification-page fields; credential expiry/revocation/renewal; appeal deadlines and reviewer independence; relationship to external certifications; evidence storage/retention; result export and recruiter-visible fields.

Developers should assess versioning, question security, attempt concurrency, scoring integrity, evidence storage, auditability, certificate verification and integration with RMP-15/16/11. No proctoring vendor, credential standard or scoring policy is selected here.

## 7. Change control

All requirements are recommendations and remain OPEN pending explicit owner approval and developer review. This document is not an implementation or credential-validation claim.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves this assessment and credential policy baseline for PacketPulse 2.0:

1. **Assessment types:** Support knowledge checks, scenario-based troubleshooting/decision tasks, practical tasks linked to RMP-16 labs and reviewer-evaluated submissions where objective automation is unsuitable. Each assessment must map to an identified learning outcome or competency and state what its result does and does not prove.
2. **Authoring and publication:** Community Admin may act globally. A normal Admin may author, change, review or publish only where the exact active RMP-08 grant includes the RMP-17 action and record scope. Mentor / Instructor status alone grants no assessment authoring, grading, override or publication permission.
3. **Assessment-specific rules:** Every published assessment must define and disclose its own rubric, passing criteria, allowed attempts/retakes, any cooldown and result-disclosure policy before the Member begins. There is no universal score threshold or attempt limit across unrelated assessments.
4. **Submission and failure:** Persist each attempt against an immutable assessment version. Submission/evaluation must be idempotent. A verified platform/technical failure must not silently become a failed result or consume an attempt. Preserve original attempts and outcomes; corrections and invalidations create traceable subsequent records.
5. **Review and appeal:** Members may request review of an outcome. A reviewer must have explicit scope and must not receive authority to alter unrelated results or evidence. Record reason, evidence considered, reviewer and decision. Assessment time-limit policy also remains open. Detailed appeal deadlines, reviewer assignment and separation-of-duties controls remain to be specified.
6. **Integrity and proctoring:** Apply proportionate integrity safeguards appropriate to the assessment risk. No blanket webcam, biometric or invasive proctoring requirement is approved. Any individual proctoring/identity-check feature requires separate Product Owner approval and privacy/security review before use.
7. **Skill verification:** A self-declared skill remains self-declared until its defined competency criteria and supporting evidence are met. Course completion, path completion, lab completion, an assessment attempt and a verified-skill decision are distinct records. Only the approved criteria may create a verified-skill record.
8. **Credential types:** Keep course-completion certificates, learning-path-completion certificates, PacketPulse skill/competency credentials and Member-entered external certifications as distinct record types. External certifications entered by a Member are not represented as PacketPulse-issued credentials.
9. **Credential validity:** Do not impose a universal expiry on historical course/path completion certificates. A competency credential may have validity, review, expiry or renewal only where its own published competency standard justifies it. Preserve immutable historical issuance and status changes.
10. **Public verification:** A public verification view may disclose only the minimum information needed to confirm credential authenticity and current status. Do not expose private evidence, answer keys, reviewer notes, personal identifiers or another learner's records.
11. **HR visibility:** HR access remains limited to the approved evidence fields and purposes for a currently Approved Member who has enabled Open to recruiters, within the recruiter's active permission and organisation/data scope. No broader evidence disclosure is approved.
12. **Evidence and retention:** Apply RMP-10 to evidence storage, retention, exports and deletion. Members may access only their own permitted attempts/results/certificates.

**Remaining OPEN / technical work:** detailed competency taxonomy and levels; item formats and item-bank security; manual-review rubric and workflow; assessment time limits and accommodations; score calculation for each assessment; appeal deadlines and reviewer independence; exact certificate/verification fields and templates; credential revocation/correction details; evidence storage and retention implementation; concurrency/idempotency; recruiter-facing field mapping; and integration with RMP-15/16/11. No external proctoring vendor, credential standard or universal scoring policy is selected. Claude owns technical design and implementation; Developer validation follows completed handoff.


## Product Owner decision — absolute-session-expiry warning and assessment preservation (24 December 2026)

**Status: CONFIRMED cross-RMP requirement.** RMP-17 assessments use the global RMP-09 session policy: no inactivity-based expiry and a 48-hour absolute lifetime. At 10 minutes before absolute expiry, the active session receives the single in-app warning and Notification Centre event defined by RMP-09/RMP-23.

- Where the assessment workflow supports a persisted draft/answer-save action, the warning must direct the Member to that existing action and show a saved state only after server confirmation. Do not imply that every answer is saved unless the assessment implementation confirms persistence.
- Session expiry is not an assessment submission, evaluation, pass/fail outcome or skill-verification decision. Do not auto-submit, auto-score, or create an outcome solely because the authenticated session expires.
- Preserve attempts, submitted answers/evidence and recorded outcomes that were successfully persisted before expiry. After reauthentication and fresh access/assessment eligibility checks, return the Member to the valid attempt state only where the assessment's own published rules allow it.
- Do not extend the assessment's separately published availability window, time limit, cooldown or attempt policy because of the session warning. Assessment time-limit policy remains an open RMP-17 decision and must be handled separately from the 48-hour authentication lifetime.
- The warning, dismissal, save action and reauthentication do not themselves consume an attempt or create an RMP-11 assessment activity event. Only a successfully persisted assessment submission/outcome or required assessment-step completion qualifies under the existing RMP-11 rules.

**Claude-owned technical design:** draft-answer persistence, save confirmation, recovery/rehydration of an in-progress attempt after reauthentication, races between assessment deadlines and session expiry, idempotent submission and safe route restoration. Do not invent a new assessment time-limit or retake policy. The Developer independently validates after implementation. RMP-17 remains PARTIALLY RESOLVED.
