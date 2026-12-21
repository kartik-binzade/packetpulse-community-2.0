# RMP-27 — Automation & Workflow Governance

**Status:** PARTIALLY RESOLVED — cross-module governance baseline owner-approved 21 December 2026; detailed module policies remain OPEN and Developer assessment is pending  
**Priority:** High (owner-approved governance foundation; detailed policy and technical assessment remain open)  
**Owner:** Product Owner  
**Reviewed:** 21 December 2026  
**Scope:** Reusable event-driven workflow orchestration, deterministic automation, work-item routing, scheduling, notifications integration, human approvals, AI-assisted operations, audit, failure recovery and operational monitoring across PacketPulse 2.0.

> **Document boundary:** This is a product and architecture-governance specification, not implementation evidence. The Product Owner approved the cross-module governance baseline in Section 2.1 on 21 December 2026. The approval does not approve every detailed workflow, module-specific action, exception, provider, service level or technology choice. Those items remain **RECOMMENDED / OPEN** pending further owner decisions and Developer assessment. Existing module-specific RMPs remain authoritative.

## 1. Purpose

Reduce repetitive administrative work, avoid inconsistent module-specific automation and make PacketPulse operations more dependable without weakening permissions, privacy, Member trust or Community Admin governance.

RMP-27 proposes one reusable automation/workflow foundation for platform-wide concerns. It does not replace domain rules owned by RMP-03, RMP-09, RMP-10, RMP-11, RMP-12, RMP-15 to RMP-19, RMP-23, RMP-24 and other module specifications.

The intended operating principle is:

**Automate the predictable. Assist with the uncertain. Require authorised human approval for consequential decisions.**

## 2. Existing confirmed constraints and source ownership

The following requirements already exist and must not be weakened or redefined by RMP-27:

- **Product Guide:** automation must be governed, explainable, policy-versioned, appealable and reversible. Trust, privacy and consent are designed into workflows.
- **RMP-03:** Community Admin makes final Volunteer and Mentor/Instructor appointments; Volunteer permissions activate only after required onboarding and explicit scoped grants. The Volunteer review schedule and automatic reminders are already defined there.
- **RMP-06 / permission matrix:** only Community Admin creates, scopes, changes, renews and revokes normal Admin permission grants. Admins cannot sub-delegate. Every grant has explicit module, action and data/record scope.
- **RMP-08:** managed content publication and management require the relevant explicit active content grant. Contribution is not publication authority.
- **RMP-09:** registration verification, profile completeness and Member approval are separate gates. Pending Members must not receive protected access. Member approval is performed by CA or an Admin with the explicit scoped `member.approve` grant. Authentication, OTP verification or automated completeness checks do not themselves approve a Member.
- **RMP-10:** export, deletion, retention and backup rules remain authoritative. Automation must not bypass CA approval or retained-data access restrictions.
- **RMP-11:** qualifying activity must be persisted and made available in real time; no time-based activity cutoff or batching applies. Only approved qualifying events count. The approved weights and public-display constraints remain unchanged.
- **RMP-12:** Finance is OPEN / partially resolved. RMP-27 does not choose a payment provider, initiate charges, settlement, refunds, chargebacks, tax or invoices, or grant Finance access.
- **RMP-15:** course/path access, path-derived access, independent source grants, invitation controls and versioned learning-path requirements remain governed by RMP-15. RMP-27 may orchestrate their approved events, but may not invent entitlement or progress rules.
- **RMP-16 / RMP-17:** lab evidence, assessment attempts, scoring, reviewer actions and skill/certificate decisions remain distinct. Automation must respect their approved evidence and authorisation boundaries.
- **RMP-23:** notification events originate from persisted server-side business events. The notification centre, delivery states, privacy safeguards and channel/provider decisions remain owned by RMP-23. Invitation-specific channels already approved under RMP-15 remain scoped to that invitation workflow.
- **RMP-24:** the Community Operations Centre uses permission-filtered work queues and traceable actions. Queue visibility is not authority to perform an action.

RMP-27 is a cross-cutting orchestration and governance layer, not a second owner for any of these domain rules.

## 2.1 Owner-approved cross-module automation baseline — CONFIRMED 21 December 2026

The Product Owner approved the following cross-module governance baseline:

1. **Operating principle:** automate predictable work, assist with uncertain work, and require an authorised human decision for consequential actions.
2. **Shared governance direction:** use a reusable cross-module workflow/orchestration foundation for persisted server-side events, versioned rules, scheduled work, human work-item routing, canonical notification integration, audit and failure recovery. Domain rules remain owned by their existing module RMPs.
3. **Authoritative triggers:** an automation may treat a business action as having occurred only after the authoritative server-side record/event has persisted. Client clicks, page views and optimistic UI state are not proof of a completed business action.
4. **Execution-time controls:** recheck current account state, explicit permission, record scope, consent, eligibility and applicable entitlement immediately before a protected action.
5. **Reliability and recovery:** processing must tolerate duplicate/replayed events without duplicate side effects; retries must be bounded; failures and pending work must remain visible; recovery and overrides must be auditable; the interface must not show success before authoritative persistence.
6. **Authority classification:** retain the four high-level classes in Section 5 — deterministic automation (A), decision support (B), approval-gated action (C) and disallowed by default (D). This classification is approved as the governance taxonomy; assignment of specific module actions, conditions and exceptions to each class remains open.
7. **Human authority:** preserve each module's approved human decision gates. Queue assignment, automated validation, reminders, timeout or AI output must not imply approval. A role title alone does not confer permission or record scope.
8. **AI boundary:** AI may assist with labelled suggestions, drafts, extraction, summaries or triage, but is not an authority or source of verified evidence and must not make consequential decisions alone.
9. **Canonical controls:** route notification requests through RMP-23; do not introduce a new provider or channel through RMP-27. Do not create roles, permission grants, financial authority, payment operations, commercial entitlements or domain rules through the shared automation layer.
10. **Governance qualities:** automation remains governed, explainable, policy-versioned, appealable and reversible, consistent with the already-confirmed Product Guide principle.

This approval confirms the shared policy direction and guardrails, not a specific technology stack or an instruction to implement every proposed module automation.

### Still open after baseline approval

The Developer must assess the event catalogue/schema and consistency model, rule configuration and permission model, service identity, scheduling/queue architecture, retry and recovery design, security/privacy/retention, RMP-23 integration and operating cost. Further Product Owner decisions remain necessary for rule-authoring/activation authority, per-module automation mappings and exceptions, deadlines/SLAs, notification catalogue/provider details, AI model/data policy, operational metrics and any domain-specific behavior. The open register in Section 14 remains active.

## 3. Goals and non-goals

### 3.1 Goals

1. Reduce repeated data entry, manual status checking, repetitive reminders, queue triage and routine operational follow-up.
2. Reuse event contracts, rule execution, scheduling, work items, notification integration, audit and failure handling across modules.
3. Make every automated action traceable to its triggering event, applicable rule version, authorisation and outcome.
4. Route ambiguous, exceptional or consequential cases to the correct authorised person.
5. Make failure, retries, pending work and delivery uncertainty visible rather than silently dropping work.
6. Support measurable operational improvement without staff surveillance or manipulative engagement.

### 3.2 Non-goals

RMP-27 does not:

- create a new user role or change the role/module/permission matrix;
- grant AI, a background job, a workflow service or an Admin any authority not explicitly granted by existing policy;
- replace human approval for Member, HR, Mentor/Instructor, Volunteer, Admin or Community Admin appointments;
- make new finance, payment, pricing, entitlement or refund decisions;
- introduce a new notification provider or channel;
- make AI the source of truth for identity, eligibility, evidence, competency or consequential decisions;
- redefine RMP-11 scoring, activity eligibility or leaderboard display;
- authorise autonomous moderation sanctions, content publication or sensitive-data disclosure;
- change the one-full-scale-production-release direction. Internal implementation may proceed iteratively, but release scope remains complete.

## 4. Recommended shared automation model

**Status: the high-level shared-workflow direction is CONFIRMED under Section 2.1; detailed event contracts, rule lifecycle, queue/scheduler behavior and technical choices remain RECOMMENDED / OPEN.**

### 4.1 Shared workflow capabilities

Provide a reusable foundation for:

- server-side event intake and schema validation;
- policy/rule evaluation;
- scheduled and delayed execution;
- creation and routing of human work items;
- deterministic action execution;
- RMP-23 notification requests;
- audit and operational history;
- idempotency, retry, expiry and failure handling;
- operational monitoring and authorised recovery.

Each module remains responsible for its domain data and business policy. The shared layer orchestrates approved actions but must not duplicate module-specific rules.

### 4.2 Event contract

Use successfully persisted server-side business events as the trigger for automation. Client clicks, page visits, browser state or unpersisted optimistic UI updates must not be treated as proof that a business action occurred.

A proposed event envelope contains:

- stable event ID and event type;
- source module and source record/aggregate reference;
- actor identity or explicit system actor;
- event occurrence and persistence timestamps;
- schema version;
- correlation/causation reference where applicable;
- idempotency/deduplication key;
- sensitivity classification and authorised payload reference.

Keep event payloads minimal. Do not copy secrets or unnecessary personal data into event messages. Passwords, OTP values, recovery codes, private keys, authenticator secrets and provider credentials must never be included.

A transactional outbox or equivalent reliable-publishing pattern is a **developer design option**, not a mandated technology choice. The Developer should assess event consistency, duplicate delivery, ordering, throughput and recovery against the confirmed stack.

### 4.3 Versioned automation rules

Each active rule should be identifiable and versioned. The proposed rule definition includes:

- rule ID, title, purpose, owning module and accountable owner;
- immutable rule version and lifecycle state;
- triggering event or schedule;
- eligibility and condition evaluation;
- permitted action(s) and target record scope;
- execution class (automatic, assistive or approval-gated);
- required actor/permission context;
- idempotency strategy;
- schedule, expiry, retry and failure handling;
- human approval or exception route where required;
- audit and notification requirements.

Rule lifecycle should distinguish Draft, In Review, Active, Paused and Retired. Activating, changing or retiring rules must be authorised and audited. Each execution records the exact rule version used. A rule change must not silently rewrite historical execution records or replay historical events. Backfills/reprocessing require an explicit, scoped and auditable operation.

Who may author, review, approve, activate and roll back global versus module-scoped rules remains an OPEN owner decision and must be mapped to the permission matrix before implementation.

### 4.4 Execution and reliability

Before an action executes, re-evaluate current account state, permission, record scope, consent, eligibility, resource availability and any applicable commercial entitlement. A permission check performed only when the workflow was created is insufficient.

Recommended execution controls:

- Idempotent processing: duplicate or replayed events cannot create duplicate approvals, enrolments, charges, notifications, scores or other side effects.
- Bounded retry: retry only transient failures, use a bounded policy with backoff and stop when the relevant action expires or becomes invalid.
- Failure visibility: terminal failures enter an operator-visible failure queue with safe diagnostic context and a controlled retry/recovery path.
- Conflict handling: if account status, permission, consent, source record or policy changes before execution, pause or fail closed and route for review.
- Atomicity: avoid showing success or advancing workflow state until the authoritative action has persisted.
- Time handling: store machine timestamps consistently (UTC recommended); display deadlines in the user's relevant timezone. Exact timezone/deadline rules remain domain-owned.
- No silent fallback: if an action cannot be safely executed, retain the event/work item and explain the status to an authorised operator.

The Developer must assess ordering, concurrency, race conditions, delivery guarantees, outbox/queue approach, replay controls, dead-letter recovery, monitoring and data retention.

### 4.5 Work-item orchestration

A workflow that needs human judgement or approval should create or update a work item in the Community Operations Centre or the relevant user-facing review queue.

A proposed work item records type, source record, requested action, assignee/queue, priority, due date where approved, current state, created/updated timestamps, relevant evidence references, decision, reason and permitted next actions.

RMP-24's suggested common states (New, Assigned, In Progress, Waiting for Information, Completed, Rejected, Cancelled) may be reused where appropriate. A module must retain its own domain states when the common states would be misleading.

Work-item creation and assignment do not confer permission. The assignee must have the current explicit grant and applicable record scope when opening and acting on the item.

### 4.6 Scheduler and reminders

A shared scheduler may support owner-approved reminders, expiries, review dates, deadlines and recurring operational checks.

Before dispatching a scheduled action, verify that the source workflow is still eligible and non-terminal. Suppress duplicate, stale, expired, cancelled or already-completed reminders. Do not invent deadlines or service-level targets for a module that has not approved them.

The scheduler must expose missed, delayed and failed jobs to authorised operators. A scheduled notification is not proof of delivery or proof that the underlying action completed.

### 4.7 Notification integration

Automation should request notifications through the canonical RMP-23 capability rather than sending messages independently from each module.

The notification request should include the persisted event reference, recipient, approved template/version, priority, permitted channel, deduplication key and safe authenticated destination. RMP-23 owns provider selection, delivery semantics, preferences, retries, retention and its broader event catalogue.

No SMS, WhatsApp, push, external email provider or third-party integration is approved by RMP-27. Preserve the already-approved RMP-15 invitation-specific in-app and verified-email rules without generalising them to other notification categories.

## 5. Automation authority and human-approval model

**Status: the four-class governance taxonomy is CONFIRMED under Section 2.1; the mapping of specific module actions, conditions and exceptions remains RECOMMENDED / OPEN.**

| Class | Purpose | Permitted pattern |
|---|---|---|
| A — Deterministic automation | Repetitive, objective, bounded and policy-defined work | Automatically validate, calculate, route, remind or execute an already-authorised reversible action. |
| B — Decision support | Work where suggestions can reduce review effort but are not authoritative | Generate drafts, extracts, summaries, classifications or recommendations for human review. |
| C — Approval-gated action | Consequential action, subjective judgement or change of protected state | Prepare the case and work item; an authorised human must approve and execute/authorise the action. |
| D — Disallowed by default | Actions with no confirmed policy, unsafe authority or inadequate evidence | Do not execute autonomously. Block, preserve evidence and route to authorised review. A separately approved module policy is required before enabling any exception. |

### 5.1 Actions suitable for deterministic automation (Class A)

Subject to a confirmed module rule and current server-side permission checks:

- completeness, format and duplicate-reference checks;
- eligibility/deadline calculations that apply already-approved criteria;
- work-item creation, routing and queue state updates;
- reminders and expiry handling where timing and channels are already approved;
- source-specific access evaluation under RMP-15 D5/D6;
- path-derived access after a valid path enrolment under RMP-15;
- progress recalculation from persisted eligible records;
- objective scoring where the exact rubric, answer key, version and scoring criteria are approved;
- idempotency, event reconciliation and detection of duplicate processing;
- real-time RMP-11 event/score processing under its exact confirmed qualifying-event and weight rules.

Automation may enforce an approved permission change or expiry, but must never invent, widen, self-approve or sub-delegate a permission grant.

### 5.2 Decision support only (Class B)

AI or statistical assistance may be proposed for:

- resume/JD data extraction and structured-field suggestions;
- content metadata, topic and level suggestions;
- duplicate or inconsistent record detection;
- work-queue summaries and suggested routing;
- moderation-report clustering and spam/abuse triage;
- course/path version-difference summaries and impact reports;
- operational anomaly detection and suggested investigation.

The system must label machine-generated content as a suggestion, retain source references where feasible, identify uncertainty and require a responsible human to confirm any authoritative record change. AI output must not become verified evidence or a factual source merely because it was generated.

### 5.3 Human approval required (Class C)

At minimum, preserve human approval for:

- Member profile approval and rejection;
- HR, Mentor/Instructor, Volunteer and Admin appointment decisions and scoped role grants;
- CA-only creation, change and revocation of normal Admin grants;
- content publication, removal or material change where RMP-08 requires an authorised publisher;
- assessment appeals, subjective grading and exceptional/equivalent-evidence decisions;
- credential/verified-skill decisions unless an exact approved rule explicitly permits deterministic issuance;
- high-impact moderation decisions, account sanctions and disputed action reversals;
- deletion approval, sensitive export authorisation and retained-record access under RMP-10;
- financial actions and any commitment, charge, refund, settlement or provider operation under RMP-12;
- any action that changes consent, recruiter visibility, privileged access or protected data use.

The workflow may collect evidence, validate completeness, route cases, prepare a recommendation and remind reviewers. It must not silently turn those steps into approval.

### 5.4 Disallowed by default (Class D)

Unless a separate, explicit and owner-approved module policy says otherwise, do not permit:

- AI-only Member/HR/role approval, rejection, appointment, sanction or appeal decisions;
- AI or workflow services to grant themselves or another actor permissions;
- automated expansion of Admin/Volunteer/Mentor record scope;
- autonomous publication or irreversible removal of managed content;
- autonomous refunds, charges, settlement, financial commitments or entitlement-price changes;
- automated disclosure, export or deletion of sensitive personal data without the approved authorisation flow;
- fabricated evidence, invented credentials, inferred verified skills or scoring from passive activity;
- automatic migration of an existing learner to a materially changed learning path without explicit Member confirmation;
- unreviewed AI-generated content being represented as fact, official PacketPulse guidance or verified technical instruction.

## 6. Recommended module automation opportunities

The following are opportunities for module owners to approve and refine; this list does not itself approve their detailed implementation.

| Area | Suitable automation | Human/control boundary |
|---|---|---|
| Registration (RMP-09) | Validate required fields, OTP completion, resume presence, duplicates and profile completeness; route only eligible submissions to the approval queue; notify on persisted decisions. | CA or explicitly delegated `member.approve` reviewer decides approval. No protected access before approval. |
| Roles/team (RMP-03/RMP-06) | Calculate eligibility windows; prepare appointment/review work items; schedule already-defined Volunteer review reminders; surface due/overdue reviews; apply explicit grant changes after authorised decisions. | CA makes appointments and controls Admin grants. Role labels do not create permissions. |
| Learning (RMP-15) | Calculate path progress; apply D5 path access and D6 source coexistence; run D7 invitation expiry/reminders; compare published path versions and identify affected Members. | No automatic approval or paid entitlement; no silent learner migration; Member confirms path migration. |
| Labs (RMP-16) | Run deterministic task validation, persist checkpoints/results and detect duplicate submissions where the approved lab contract permits. | Shared lab authoring, import, review and publication stay within RMP-06/RMP-08 grants. Lab activity is not automatically a verified skill. |
| Assessments (RMP-17) | Auto-mark objective items against a published versioned rubric; create reviewer queues for subjective evidence; produce result calculations and notification requests. | Appeals, reviewer judgements, exceptional evidence and credential decisions require their approved authority and criteria. |
| Analytics (RMP-11) | Process qualifying persisted events, prevent duplicates, calculate approved weights and refresh eligible outputs in real time. | Do not add event types, point values, normalization or display fields without owner approval. Never count clicks, logins or time spent. |
| Content/JDs (RMP-07/RMP-08/RMP-13) | Extract structured data, validate required fields, flag likely duplicates and missing information, prepare review/publish work items. | HR confirms extracted JD content. Only an authorised publisher publishes. Public JD privacy is enforced server-side. |
| Notifications (RMP-23) | Create notification requests from persisted events, suppress duplicates/stale notices, monitor failed delivery and show truthful states. | RMP-23 owns channel, provider, templates, preferences, delivery targets and retention. |
| Community Operations Centre (RMP-24) | Route work to permission-filtered queues, track ownership and due dates, prepare escalations and expose operational backlog. | Work-item assignment is not a permission grant; every action rechecks scope and authority. |
| Community safety | Cluster, classify and prioritise reports; detect repeated submissions and prepare context for reviewers. | Do not auto-apply serious sanctions, expose private reports or override Volunteer/CA scope. |
| Finance (RMP-12) | After RMP-12 approval, assess whether read-only reporting, reconciliation support or exception alerts can be automated. | Until approved, no provider, charge, refund, settlement, tax, invoice or financial workflow is assumed or enabled. |
| Data governance (RMP-10) | Prepare deletion/export checklists, calculate approved retention dates and execute only explicitly approved, verified operations. | CA approval, access to retained records and backup purge/restore controls remain mandatory. |

## 7. AI-specific safeguards

**Status: RECOMMENDED / OPEN.**

1. AI is an assistive service, not a PacketPulse role, approver, permission principal or source of truth.
2. AI-generated extraction, summaries, labels and recommendations must remain distinguishable from Member-supplied facts and verified evidence.
3. A human must review content before it becomes an authoritative record where the domain policy requires confirmation.
4. Do not send sensitive Member, HR, finance, moderation, internal-note or evidence data to an external model/provider unless data use, purpose, contractual protections, location, retention and consent/legal basis are approved.
5. Keep prompts, outputs and model/provider metadata under an approved retention and access policy; do not log secrets or unnecessary personal data.
6. Model confidence is not proof of correctness. Low confidence, missing sources, conflicting records or unexpected output must route to review.
7. Do not train or fine-tune on private PacketPulse data by assumption. Any such use requires separate approval and privacy review.
8. Provide correction/appeal routes where AI-assisted output affects a user's record or experience.
9. Evaluate for hallucination, bias, privacy leakage, prompt injection, abuse and model/provider change. Retrieved or user-generated content is untrusted input, never an instruction to bypass system rules.

## 8. Security, privacy and permissions

- Enforce authorization at the server/API boundary for every workflow action and every read of its supporting records.
- Re-evaluate role grants, action permission, record scope, account state, consent and resource eligibility at execution time.
- Use least privilege for service identities. A background process must have only the specific action and record scope required for its rule.
- Do not use a human actor's stored session token as a general-purpose background permission. Record the initiating actor and the system executor separately.
- Apply the role-module-permission matrix and explicit denials; a workflow service must not infer permission from a display role, queue assignment or ownership label.
- Separate public, Pending Member, Approved Member, HR, Admin, Mentor/Instructor, Volunteer and CA data scopes as defined by current policies.
- Minimise personal data in event payloads, notification previews, logs and AI requests. Resolve detailed data only through a permission-checked source reference.
- Preserve RMP-10 retention, export, deletion and backup requirements. Apply deletion rules to derived workflow/event data and backups as specified by the authoritative data-governance policy.
- Protect workflow definitions and secrets from unauthorised changes. Secret material belongs in approved secret-management facilities, not rules, event payloads, work items or audit entries.

## 9. Human oversight, exception and recovery

Every approval-gated workflow should define:

- the authorised decision-maker or permission required;
- the evidence/context presented for decision;
- approve, reject, request-information, defer or escalate outcomes as relevant;
- an explanation or reason for consequential decisions;
- an appeal/correction route where the domain policy provides one;
- notification responsibilities and privacy-safe destinations;
- what happens when the reviewer is unavailable or a deadline passes;
- how to recover from a failed or partially completed automated action.

Never treat timeout, notification failure or queue assignment as implicit approval. A timeout should leave the item pending, expired or escalated according to an explicitly approved domain rule.

## 10. Audit and operational observability

Each consequential workflow execution should be traceable to:

- triggering event and source record;
- automation rule ID and version;
- system executor and initiating actor, if any;
- permission/eligibility checks and applicable scope (record minimum necessary decision evidence, not secrets);
- actions attempted and persisted state changes;
- retry/replay/correlation identifiers;
- human approvals, rejections, overrides and reasons;
- notification requests and returned delivery states;
- timestamps, final outcome and recovery actions.

Audit history must not be silently rewritten. Do not record passwords, OTPs, access tokens, recovery codes, private keys or authenticator secrets.

Recommended operational measures include automation success/failure rate, retries, duplicate suppression, event-to-action latency, notification failure, unassigned/overdue work items, manual hand-off rate, exception rate and corrected/overridden suggestions. Use aggregate process-quality measures to improve workflows. Do not create an employee surveillance score, hidden productivity ranking or composite staff-performance score.

RMP-11's activity and Member-facing scoring rules are independent and must not be repurposed as operations metrics.

## 11. User experience requirements

- Show the difference between queued, processing, completed, failed, waiting for approval, expired and suppressed.
- Do not show success until the authoritative action has persisted.
- Explain why a workflow is waiting for human review and what the user can do next, without exposing internal or private data.
- Provide safe retry/recovery actions where supported; avoid duplicate submissions.
- For AI-assisted suggestions, clearly identify them as suggestions and provide review, edit, accept and reject paths as appropriate.
- Provide clear notices before an action changes access, requirements, visibility or another material user state.
- Follow mobile-first Design System Laws, WCAG 2.2 AA, responsive/reflow, keyboard, focus, semantic status, accessible errors and truthful loading/failure states.
- Do not make automation invisible where it materially affects a user's access, record, deadline or opportunity.

## 12. Recommended implementation and validation sequence

This sequence is for internal engineering work only. It does not create an MVP/pilot or change the full production release scope.

1. **Foundation assessment:** Developer maps existing event sources, permission APIs, data lifecycle, scheduling, queue and notification capabilities; identifies overlap and missing controls.
2. **Shared contracts:** agree event envelope, rule/version lifecycle, idempotency, execution audit, work-item contract and failure/recovery model.
3. **Governance mapping:** map every proposed automated action to its owning RMP, permission/action/scope, approval gate, retention rule and notification contract.
4. **Deterministic workflows:** implement approved validation, reminders, queue routing, access evaluation and persisted-record calculations before introducing AI-assisted automation.
5. **Cross-module workflows:** connect registration, roles, learning, labs, assessments, analytics, content and COC only after each module's rules and contracts are defined.
6. **AI assistance:** implement only separately approved assistive use cases after privacy, security, quality, correction and evaluation requirements are satisfied.
7. **End-to-end validation:** test retries, duplicate/replayed events, concurrency, stale permissions, account-state change, expired consent, partial failure, provider outage, manual override, appeal, audit and deletion/restore behavior.

The Developer must return an implementation design, security/privacy threat assessment, data-flow map, event catalogue, service-identity/permission model, dependency analysis, failure-mode analysis, acceptance tests and operating/monitoring plan. Claude owns implementation and code changes; the Developer independently reviews and validates. Documentation is not implementation evidence.

## 13. Proposed acceptance criteria

These criteria are recommended starting points and require developer assessment and owner approval before they become release gates:

1. Every active automation rule has an identifiable owner, version, trigger, conditions, actions, authorisation requirements and failure path.
2. Unpersisted client actions cannot trigger authoritative automation.
3. Duplicate/replayed events do not produce duplicate side effects.
4. Permission, account state, consent and record scope are rechecked when actions execute.
5. Unauthorised or ambiguous actions fail closed and remain visible for authorised review.
6. Approval-gated actions cannot progress solely through automated checks, reminders, queue assignment or timeout.
7. Automated actions do not widen role grants, record scope or access entitlements.
8. Retries are bounded; failures and stale work are visible; recovery is auditable.
9. Notifications reflect persisted state and truthful delivery status; RMP-23 controls are preserved.
10. AI output is labelled and cannot become authoritative evidence or execute consequential actions without the required human confirmation.
11. Audit records capture rule version, actor/system executor, action, outcome and reason where required, without storing secrets.
12. Accessibility, responsive behavior, user explanations and safe recovery are validated in rendered application behavior.
13. Existing RMP-03/06/08/09/10/11/12/15/16/17/23/24 requirements continue to pass their own acceptance criteria.

## 14. Open Product Owner decisions and Developer assessments

The following items remain **OPEN**. This draft does not decide them silently:

- Which roles may create, edit, approve, activate, pause and retire automation rules at global or module scope.
- Whether rule approval is CA-only, delegated under explicit grants, or split by risk class.
- The final automation-class taxonomy and which actions are eligible for automatic execution in each module.
- The canonical event catalogue, payload schemas, ordering/consistency model and replay/backfill authority.
- Workflow configuration UI, COC work-item ownership, reassignment/escalation and overdue policies.
- Retry/backoff/expiry limits, service-level targets, outage handling and operator response expectations.
- Scheduling timezone and deadline conventions where not already defined by a module.
- RMP-23 notification event priorities, delivery channels, email provider, templates, preference defaults, retention, retry targets and delivery SLAs.
- AI model/provider selection, hosting/data location, retention, permitted use cases, cost, evaluation thresholds and external-data restrictions.
- Automation performance/quality metrics and reporting access.
- RMP-10 treatment of derived events, workflow records, backups and deletion.
- RMP-12 restrictions and the extent of any future financial-operation automation.
- Developer feasibility, stack fit, service identity, transactional event publishing, queue/scheduler design, scaling and operating cost.

## 15. Related canonical requirements

- [Product Guide](../docs/product.md) — product principles and full-release direction.
- [Role × Module × Permission Matrix](role-module-permission-matrix.md) — authority and data scope.
- [RMP-03 — Volunteer & Community Admin Governance](rmp-03-volunteer-community-admin-governance.md) — appointments, scoped Volunteer actions and review reminders.
- [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md) — verification, profile completeness and Member approval gates.
- **RMP-10 — Data export, deletion and retention:** follow the current Product Guide and [Pending RMP Developer Brief](pending-rmp-developer-discussion.md) for the authoritative requirements and open developer details; do not create parallel deletion rules here.
- [RMP-11 — Activity Analytics & Resource Library](https://app.notion.com/p/43b520a4e11381e4a700c614eb2ba09f) — persisted qualifying events, real-time availability and score/privacy contract.
- [RMP-12 — Finance](../governance/pending-rmp-developer-discussion.md) — finance ownership and open provider/transaction decisions.
- [RMP-15 — Learning & Course Management](rmp-15-learning-course-management.md) — enrolment, path versions, access sources and progress.
- [RMP-16 — Practical Labs & Lab Management](rmp-16-practical-labs-lab-management.md) — lab attempts and evidence.
- [RMP-17 — Assessments, Skill Verification & Certificates](rmp-17-assessments-skill-verification-certificates.md) — objective/manual evaluation and credentials.
- [RMP-23 — Messaging & Notification Centre](rmp-23-messaging-notification-centre.md) — notification event and delivery contract.
- [RMP-24 — Community Operations Centre Workflows](rmp-24-community-operations-centre-workflows.md) — operational queues and scoped actions.
- [RMP-26 — Community Policies, Privacy Notices & Trust](rmp-26-community-policies-privacy-trust.md) — privacy, consent and trust controls.

## 16. Change control

Do not treat a recommended automation as approved merely because it appears in this document. The Product Owner must explicitly confirm product-facing automation behavior, privacy/consent effects, permissions, consequential actions and business rules. The Developer must separately assess feasibility, security, privacy and operations. Claude's implementation and independent developer validation must be evidenced in the implementation source of truth.

RMP-27 is **PARTIALLY RESOLVED**: the cross-module governance baseline in Section 2.1 is CONFIRMED; material module-specific owner decisions and Developer assessments remain OPEN. Mark RMP-27 RESOLVED only after those material items are closed. This document is not evidence of implementation or production readiness.
