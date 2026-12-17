# RMP-16 — Practical Labs & Lab Management

**Status:** OPEN — recommended draft; no detailed requirements owner-confirmed  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 17 December 2026  
**Scope:** Lab catalogue, access, execution/provisioning, tasks, checkpoints, evidence, progress, safety, lifecycle and operations.

## 1. Purpose and product fit

Define a reliable hands-on practice capability for the core journey **Learn → Practice → Prove → Verify → Connect → Get hired → Grow**. Labs must let an Approved Member practise technical tasks and retain meaningful, reviewable results without confusing a lab attempt with a verified skill.

This specification is a recommended requirements baseline, not an implementation claim or a selection of a lab vendor, cloud provider, emulator or execution architecture.

## 2. Existing constraints

- Approved Members may use protected practice features subject to their permissions and access rules. Pending Members may use only explicitly public content; they do not gain lab execution access by registration alone.
- RMP-15 owns course and learning-path relationships, prerequisites, enrolment and course progression. RMP-16 owns practical-lab activity and lab evidence. The link between a course lesson and a lab must be explicit.
- The RMP-11 practical-lab qualifying events are already owner-approved: a saved lab checkpoint, a validated task result and a completed practical exercise. Events count only when persisted against the Member and lab/task with a server-recorded timestamp and supporting evidence where required. Launches, reconnects, ordinary autosaves and reopening existing tasks are excluded.
- Only Community Admin or an Admin with an active, relevant RMP-08 content grant may create/manage/publish managed lab content. Mentor / Instructor status alone does not grant publication rights.
- Lab evidence must remain distinct from assessment outcomes and verified-skill status.

## 3. Recommended functional baseline

### 3.1 Lab catalogue and definition

Each lab should have a stable ID, title, technical subject/category, level, learning outcome, prerequisites, estimated effort, required environment, supported access mode, task list, validation method, cleanup instructions, version, publication state and owner/reviewer metadata.

Separate the published lab definition from each Member's lab run/attempt. A lab update must not silently rewrite the definition or evidence associated with a historical run. Preserve the lab version used for each run.

### 3.2 Access and launch

Before a run is created, validate the Member's account state, lab publication state, prerequisites, any RMP-15 enrolment/path conditions and any approved service entitlement. Do not infer permission from a visible link or client-side control.

The Member should be able to start, resume where supported, review instructions, save a checkpoint, submit a task for validation, end a run and reset/restart where policy permits. Clearly show unavailable, provisioning, ready, running, reconnecting, failed, expired and completed states as applicable. Never show “running”, “saved” or “validated” until the server confirms that state.

### 3.3 Tasks, checkpoints and evidence

A task should specify its objective, input/context, allowed action, expected result and validation method. Store checkpoint and task-result records with Member, lab/version, task, timestamp, outcome, evidence reference and validation source.

Distinguish:
- task opened or attempted;
- checkpoint saved;
- task result validated;
- practical exercise completed;
- lab run completed;
- skill verified by an approved assessment/evidence policy.

Only qualifying persisted milestones count under RMP-11. Repeated client events must not create duplicate milestones. A manual reviewer decision must identify the reviewer, reason and evidence.

### 3.4 Safety and isolation

**Recommended security baseline:** isolate each Member's execution context from other Members and the platform control plane; apply resource/time/concurrency limits; use least-privilege runtime identities; protect secrets; restrict network ingress/egress; prevent arbitrary access to host infrastructure; validate uploads/commands where applicable; record security-relevant events; and reliably tear down expired or abandoned environments.

The developer must assess threat models for untrusted commands, malicious content, resource exhaustion, lateral movement, data exfiltration and abuse. Do not permit real production credentials, real customer data or unauthorised employer/client information in lab environments.

### 3.5 Failure, reset and cleanup

Provide truthful handling for provisioning failure, environment loss, timeout, reconnect, quota exhaustion, validation service failure and partial completion. Preserve confirmed checkpoints where safe. Explain whether a reset preserves or destroys the run's data before the user confirms. Apply automatic cleanup/expiry policies without deleting achievement evidence that must be retained.

### 3.6 Authoring and operations

Recommended lifecycle: Draft → Review → Approved → Published → Updated / Archived. Record versions and reviewer decisions. Authoring, review and publication permissions remain governed by RMP-06/RMP-08; Mentors may provide guidance or submit material but gain no implied publication authority.

## 4. Access and privacy

- Enforce access and data isolation server-side on catalogue, run, task, evidence and result endpoints.
- Members can view their own run history and evidence; other Members cannot access it by changing an ID or URL.
- Mentor / Instructor access is limited to assigned learners/sessions and only the lab records needed for that assignment, where explicitly granted.
- HR access to lab evidence is not automatic. It must follow the approved recruiter visibility, consent, candidate-search permission and evidence scope.
- Admin access requires explicit grants; sensitive execution logs and secrets are not exposed by default.
- Preserve RMP-10 export/deletion/retention controls and the applicable RMP-11 event boundary.

## 5. Recommended acceptance criteria

1. A Pending Member cannot launch a protected lab, including through a direct API request.
2. A published lab displays accurate prerequisites, expected outcome, version and access status.
3. A Member can create and complete a run only when access checks succeed.
4. Checkpoints and validated results are persisted with server-side timestamps and linked evidence.
5. Duplicate, replayed or client-generated events cannot inflate RMP-11 qualifying-event counts.
6. A Member cannot read another Member's private run or evidence.
7. Runtime isolation, limits, secret handling, expiry and cleanup are tested against an agreed threat model.
8. Failure and reconnect states preserve only confirmed data and explain recovery.
9. Lab content changes preserve prior versions and historical run evidence.
10. No lab completion is presented as verified skill unless a separate approved RMP-17 criterion is met.

## 6. Open decisions and developer assessment

OPEN: first-release lab execution modes (guided/simulated, isolated live environment or external integration); provisioning and hosting architecture; required vendors/platforms; persistent versus ephemeral environments; supported technologies; concurrency/resource budgets; run duration and expiry; reset/retention rules; accessibility alternatives for CLI/GUI tasks; evidence formats; manual-review scope; support/incident ownership; paid access/entitlement dependency on RMP-20/RMP-12.

Developers should compare viable approaches for security, supported technical scenarios, reliability, cost, scaling, user experience and operational burden. Return a recommendation and threat model; do not select a provider without Product Owner approval.

## 7. Change control

All requirements in this document are recommendations and remain OPEN. Owner approval and developer feasibility/security review are pending. This document does not prove that lab execution or any integration exists.
