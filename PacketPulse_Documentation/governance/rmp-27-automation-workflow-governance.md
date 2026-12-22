# RMP-27 — Automation & Workflow Governance

**Status:** PARTIALLY RESOLVED — cross-module governance baseline owner-approved 21 December 2026; Claude owns complete technical design and implementation; final independent Developer validation and remaining owner decisions are pending  
**Priority:** High (owner-approved governance foundation; detailed policy and technical assessment remain open)  
**Owner:** Product Owner  
**Reviewed:** 22 December 2026  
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

Claude owns the full technical solution and implementation for the approved baseline: event catalogue/schema and consistency model, rule configuration and permission model, service identity, scheduling/queue architecture, retry and recovery design, security/privacy/retention, RMP-23 integration, observability, testing and operating-cost analysis. Claude must make and document technical choices within the confirmed stack and approved product constraints. Product Owner decisions remain necessary only where a choice changes or creates product policy, permissions, user-visible behavior, privacy/consent, external provider commitments, material cost, or another reserved boundary. The Developer does not perform a preliminary architecture-design gate; the Developer independently reviews and validates the completed implementation at the end. The open owner-decision register in Section 14 remains active.

## 2.2 Delivery ownership and automation visibility — CONFIRMED 22 December 2026

**Claude owns the end-to-end technical solution and implementation.** Claude must determine how the approved RMP-27 requirements are achieved, including architecture, component/service boundaries, data models, event schemas, APIs, rule execution, scheduling, queues, permissions, reliability, security, privacy, observability, integration, testing and deployment details. Claude must document material technical decisions and evidence, and may choose supporting technologies within the confirmed technology baseline and approved constraints.

The Developer's role is **final independent review and validation after Claude has completed the technical design and implementation**. The Developer checks the finished work against approved requirements, permissions, Design System Laws, security/privacy expectations, reliability, acceptance criteria and test evidence. Findings return to Claude for correction; the Developer revalidates the corrections. No preliminary Developer architecture/feasibility approval is a prerequisite to Claude proceeding within already-approved scope.

Claude must return only reserved Product Owner decisions: changes to confirmed product policy, roles/permissions, consent/privacy behavior, consequential user-facing behavior, the confirmed core technology baseline, new external provider commitments or channels, material cost commitments, or other requirements that existing RMPs reserve to the Product Owner. Claude may prepare evidence-based recommendations, but must not decide those reserved matters independently.

**Ordinary-user experience — automation is invisible, outcomes are clear.** Members, HR/Recruiters, Mentors/Instructors and other ordinary users must not be exposed to internal automation rules, rule versions, event buses, background jobs, schedulers, worker queues, retries, dead-letter handling, system actors, technical diagnostics or internal execution traces. The product should feel like one coherent application in which expected tasks happen seamlessly.

Users still receive truthful, plain-language business states and actions when they matter — for example, Submitted, Under review, Completed, Requires your action or Unsuccessful — without revealing the internal automation mechanism. Do not show success until the authoritative action has persisted. If a delay, failure or human decision affects access, a deadline, a record, consent or an opportunity, communicate the necessary status and next step without exposing internal diagnostics or private operational data. Do not misrepresent a pending action as complete or imply that a human personally performed an automated task.

Internal operational visibility is limited to authorised operators through the Community Operations Centre or another approved operational surface, with current explicit module/action/record-scope permissions. Those views may expose necessary queue state, failure/retry information, audit trails and recovery controls to support operations; the existence of those views grants no extra permission. Legal, privacy, consent and other mandatory disclosures remain binding. Any user-facing AI-generated content or recommendation must follow the applicable AI transparency and review policy; hiding automation mechanics does not permit misleading provenance.

## 2.3 Git and Notion source use for Claude's Git-only delivery — CONFIRMED

Claude reads the current canonical Git specifications under `docs/` and `governance/` as the implementation working set. Those files define approved product constraints, domain rules, role/action/record permissions, event boundaries, workflow acceptance and engineering/UX requirements. This RMP governs cross-module automation; the owning module RMP remains authoritative for each domain action.

The dated exports under `notion/YYYY-MM-DD/` are point-in-time evidence from the live Notion workspace. Claude uses those page exports to check captured owner decisions/status/rationale, source identity and edit dates, and to reconcile drift against Git. The Document Hub JSON is a document inventory; the Documentation Readiness & Decision Tracker JSON is a point-in-time work/status/approval/evidence register. Neither export creates new automation authority, replaces a module RMP, or proves implementation. Read the schema notes and snapshot manifest before relying on either database export.

Claude has Git access only and must not be instructed to fetch live Notion content. The 22 December 2026 snapshot is marked PARTIAL; assess its listed attachment and connector-metadata limitations. If a possibly newer owner decision is required, the Product Owner/documentation operator must prepare a new dated export. Do not overwrite earlier snapshots.

An explicit owner-approved decision captured in the snapshot must not be disregarded because a canonical Git specification has not yet caught up. Record the evidence and affected requirements; do not independently update planning Git/Notion or turn a recommendation into approval. If approval, freshness or precedence is unclear, return the conflict to the Product Owner and block only the affected workflow. The cross-module automation baseline in Section 2.1 remains the confirmed authority; snapshot metadata alone does not expand that baseline.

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


### 6.1 Reusable automation patterns

The following patterns describe the kinds of repetitive work the shared foundation can support. They are implementation patterns, not independent product permissions.

| Pattern | Typical work | Authority boundary |
|---|---|---|
| Validation and data quality | Required-field, format, consistency, duplicate-reference and eligibility checks. | Class A only where the rule and input evidence are objective and approved. A failed check may request correction or route a case; it does not create a consequential approval. |
| Workflow orchestration | Move a persisted business process to its next permitted state, create work items and coordinate dependencies. | Class A for approved mechanical transitions; Class C wherever a human decision or protected-state change is required. |
| Scheduling and time-bound work | Run approved reminders, invitation expiry, review dates, deadlines and recurring checks. | Class A only for timings and consequences already defined by the owning RMP. A timeout is never implicit approval. |
| Deterministic processing and reconciliation | Recalculate progress or scores, apply an approved rubric, reconcile persisted events and suppress duplicate processing. | Class A only with the exact approved source records, formula, version and idempotency rules. |
| Notification coordination | Request notices after persisted events, suppress duplicates and stale notices, and track returned delivery states. | Class A through RMP-23. RMP-27 does not select channels, providers, templates or recipient policies. |
| Work routing and queue management | Put a case in the correct permission-filtered queue, maintain ownership and expose due or overdue work. | Class A for routing; the assignee must separately hold the live permission and record scope to act. |
| Monitoring, exception handling and recovery | Detect stalled, failed, duplicated or inconsistent workflows; prepare safe recovery actions and preserve audit history. | Class A for detection and bounded technical recovery; an override or consequential correction requires its authorised decision-maker. |
| AI-assisted decision support | Extract, summarise, classify, cluster or suggest likely duplicates and next steps. | Class B only. A responsible human confirms authoritative changes; AI is not evidence, an approver or a permission principal. |

### 6.2 Module opportunity register — RECOMMENDED / OPEN

The following register expands the summary opportunities above into candidate workflow behaviour. It does not approve every rule or authorize Claude to invent missing domain policy. Claude must use only confirmed source-RMP criteria for authoritative execution and isolate unresolved policy branches for Product Owner disposition.

| Module and source | Persisted trigger or approved schedule | Candidate automation and authority | Human boundary and user-facing result |
|---|---|---|---|
| Registration — RMP-09 | Stage submission after the required registration data has been saved. | Class A: validate required fields, separate email and phone OTP completion, mandatory Stage 2 resume presence, duplicates and profile completeness; route eligible submissions to the correct review queue. | Class C: CA or a reviewer with explicit `member.approve` scope decides approval. No protected access before persisted approval. Members see truthful states such as Submitted, Requires your action or Under review. |
| Roles and team — RMP-03/RMP-06 | Persisted profile approval, role request/appointment decision, onboarding completion and already-defined review dates. | Class A: calculate approved eligibility windows, create review work items and schedule the existing Volunteer review reminders (15-day first review, then every 90 days). Apply only an exact grant after its authorised decision. | Class C: CA makes appointments and alone creates/changes/revokes normal Admin grants. Volunteer permissions follow CA appointment, onboarding and explicit scope. No role label or elapsed time grants permissions. |
| Learning — RMP-15 | Persisted enrolment, learning completion, path publication/version and invitation events. | Class A: apply confirmed D5/D6 access coexistence rules, D7 invitation expiry/reminders and progress calculations only where the relevant progress rule is confirmed; identify Members affected by a path-version change. | Class C: no automatic paid entitlement or silent migration. The Member confirms a material path migration. An open progress or access rule stays disabled pending its owner-approved definition. |
| Practical labs — RMP-16 | Persisted lab launch, task submission, checkpoint or result record. | Class A: validate deterministic task outputs, persist approved checkpoints/results and prevent duplicate submissions where the published lab contract defines this. | Authoring, import, review and publication follow RMP-06/RMP-08 grants. Lab activity alone is not a verified skill or credential. |
| Assessments — RMP-17 | Persisted submitted attempt and recorded outcome, or a completed required assessment step under the approved event rule. | Class A: mark objective items only against the exact published, versioned answer key/rubric and calculate the resulting outcome. Route subjective evidence to a reviewer. | Class C: subjective grading, appeals, exceptional/equivalent evidence and credential decisions remain with the authorised reviewer unless an exact approved rule expressly permits deterministic issuance. |
| Analytics — RMP-11 | Persisted qualifying learning, lab, assessment or helpful technical contribution event. | Class A: deduplicate, calculate the approved 30% Learning / 40% Practical Labs / 25% Assessments / 5% Helpful Technical Contributions weighting, and refresh eligible outputs in real time without batching or a time cutoff. | Do not add event types, point values, normalization or display fields without owner approval. Never count logins, clicks, time spent or raw post volume. Preserve the approved Member-facing privacy fields. |
| Content and job descriptions — RMP-07/RMP-08/RMP-13 | Persisted draft submission or edit request. | Class A: validate required structure, identify missing fields and likely duplicates. Class B: extract/format fields and suggest metadata from supplied source text. | HR reviews and confirms extracted JD content; an authorised publisher makes the publication decision. Extraction must not invent missing facts. Public JD privacy remains server-enforced. |
| Notifications — RMP-23 | Persisted source-module event or authorised notification request. | Class A: create canonical requests, deduplicate, suppress stale/cancelled notices and record provider-returned delivery states. | RMP-23 owns channels, providers, templates, preferences, recipient rules, retries and retention. A request or queued notice is not proof of delivery. |
| Community Operations Centre — RMP-24 | Persisted work-item creation, state change, ownership change or approved due date. | Class A: route work into permission-filtered queues, maintain ownership/state, surface due/overdue work and prepare approved escalations. | Queue assignment does not grant permission. Each read and action rechecks the current module/action/record scope. Do not invent deadlines or escalation service levels. |
| Community safety — relevant community-safety RMPs and RMP-03/RMP-06 | Persisted report, flag or reviewer action. | Class B: cluster related reports, identify possible duplicates, classify and prioritise for reviewer attention, and assemble permitted context. | Class C: authorised humans decide sanctions, disputed reversals and other consequential action. No autonomous serious sanction, private-report disclosure or scope override. |
| Finance — RMP-12 | Authenticated gateway event or server-side gateway status check, only after the provider and integration contract are approved under RMP-12. | Conditional Class A: verify the gateway response, match the transaction/order, amount, currency, Member and service, deduplicate the event and update the existing transaction status idempotently. | RMP-12 remains authoritative for platform-fee payment processing and required gateway-based verification; this row does not select a provider or add payment authority through RMP-27. Provider and integration details remain open. Refund, chargeback, reconciliation, tax and formal invoice workflows remain subject to the separate RMP-12 decisions. |
| Data governance — RMP-10 | Approved deletion/export decision, or a retention/backup schedule already defined by RMP-10. | Class A: prepare checklists, calculate approved retention dates, run scoped backup-integrity/expiry jobs and execute only the verified technical steps of an approved operation. | CA approval remains mandatory for deletion and required exports; retained post-deletion data and restore authority remain CA-only. Reapply approved deletions before a restored backup returns to service. |

**Authority mapping rule:** a candidate workflow can use more than one class. For example, deterministic completeness checks and queue routing may be Class A while the final approval in the same workflow remains Class C. Claude must map each individual action, not assign one blanket class to an entire module.

### 6.3 Recommended internal delivery sequence

The following order is a **RECOMMENDATION for engineering dependency management**, not a reduction of the complete production-release scope, an MVP/pilot, or approval of every candidate workflow.

1. **Shared foundation:** implement the persisted-event contract, rule versioning, least-privilege service identity, execution-time authorization, idempotency, work-item model, scheduler, RMP-23 adapter, audit, observability and controlled recovery. These are the reusable capabilities already approved in principle by Section 2.1; Claude owns the technical design and implementation.
2. **Policy-backed deterministic workflows:** connect only rules already defined in current RMPs. Initial candidates include RMP-09 completeness/routing gates, existing RMP-03 Volunteer review reminders, RMP-15 D7 invitation expiry/reminders, RMP-11 real-time qualifying-event processing, RMP-23 notification deduplication and RMP-24 permission-filtered work routing. Human approval gates remain intact.
3. **Domain-specific processing:** integrate RMP-15 progress/access rules, RMP-16 lab validation and RMP-17 objective assessment marking only after the exact source records, state transitions, rubrics and event contracts are confirmed in their owning RMPs.
4. **Human-reviewed assistance:** add structured extraction, duplicate suggestions, content metadata, moderation clustering, queue summaries and version-impact reports only under the AI safeguards in Section 7. Sensitive-data use and external model/provider decisions remain open.
5. **Conditional sensitive workflows:** enable RMP-10 deletion/export execution only within its approval and retention controls; implement RMP-12 gateway verification only after provider/integration approval; keep consequential community-safety decisions human-authorised. No unresolved workflow becomes active merely because the shared engine can technically execute it.

Claude may implement these workstreams internally in coherent increments while continuing toward the complete production-ready release. The sequence does not change the release commitment or authorise a partial production launch.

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

**CONFIRMED UX principle: automation is invisible to ordinary users; outcomes are clear and reliable.** Treat automation as internal platform infrastructure, not as a user-facing product feature.

- Do not expose internal automation rules, rule IDs/versions, event buses, job names, workers, schedulers, queues, retry counters, dead-letter queues, system actors or execution diagnostics to ordinary users.
- Use normal product-language outcomes and states, such as Submitted, Under review, Completed, Requires your action or Unsuccessful. Do not label a user-facing status with internal technical states such as queued-for-worker or retrying.
- Do not show success until the authoritative action has persisted. Where the workflow is pending, delayed, unsuccessful or needs user input, show only the truthful business status and the next useful action.
- If a delay or failure materially affects access, a deadline, a record, consent or an opportunity, communicate the necessary status and recovery path without exposing internal execution detail or private operational data.
- Keep operational queues, retry/recovery controls, detailed audit traces and diagnostics on authorised internal surfaces only. Access remains limited by current explicit module/action/record-scope permissions; role labels or queue assignment alone do not grant it.
- Notifications should be ordinary product notifications tied to real persisted business events, not announcements that automation ran. Never imply a human performed an action when it was automated.
- AI-assisted suggestions must follow the applicable AI transparency and review policy. Hiding automation mechanics does not permit misleading AI provenance or bypass legal, privacy or consent disclosures.
- Provide safe recovery actions where a user genuinely needs them and avoid duplicate submissions.
- Acknowledge receipt of a user action promptly where possible, but distinguish receipt from completion. Any progress display must reflect real persisted workflow stages; never fabricate percentages or show optimistic completion as a fact.
- Preserve entered information during recoverable failures and make the next safe action clear. Apply UX heuristics such as reduced cognitive load and honest progress alongside the governing Design System Laws and usability testing; heuristics are not proof of usability or compliance.
- Provide clear notices before an action changes access, requirements, visibility or another material user state.
- Follow mobile-first Design System Laws, WCAG 2.2 AA, responsive/reflow, keyboard, focus, semantic status, accessible errors and truthful loading/failure states.

## 12. Claude-owned product-context intake, implementation and handoff

This sequence governs internal engineering work only. It does not create an MVP/pilot or change the full production release scope. Claude owns the complete technical solution and application implementation in the separately designated application repository. The Product Owner's instruction is: **read the product documentation file by file, build and maintain the complete product context inside the application repository, then begin implementation.**

### 12.1 Mandatory file-by-file product-context intake — before code changes

1. **Establish the documentation snapshot.** Identify the current planning/documentation repository, main branch and its exact HEAD commit SHA at the beginning of intake. Use that immutable commit as the consistent Git documentation snapshot while reading. Record the snapshot SHA, repository URL and intake date in the application-repository context record. If a material source changes during intake, read the changed version and record the updated SHA rather than mixing revisions silently.
2. **Build the complete active-file inventory.** Start with the root [Product Context & Developer Handover Brief](../../Product_Context_Claude_Development_Brief.md) and [Documentation README](../docs/README.md). Use the README's source-of-truth map and recursively inventory the active/current documentation files under the PacketPulse_Documentation directory, including product, user journeys/screens, every current RMP, role/permission governance, Design System Laws, applied design system, engineering quality, privacy/security/data governance, delivery/handoff, and developer assessment documents. Include referenced current diagrams or supporting artefacts that carry requirements. Do not stop after reading the short handover brief or a curated list of only the most obvious files.
3. **Read each file individually and completely.** Read the full content of each inventoried active source file, one file at a time. Do not rely on summaries, search excerpts, snippets, previous conversation context or selected line ranges as a substitute for the full read. Record each path, blob SHA, title/topic, read status, date, relevant RMP/requirement IDs, key constraints and any unresolved or conflicting statements. Mark a file as read only after its full content has been inspected. Record missing, inaccessible, binary or otherwise unreadable files as exceptions with an explanation; do not silently skip them.
4. **Read the latest dated Notion exports in Git separately.** Claude has Git access only and must not attempt to read live Notion. Start with `notion/README.md` and the latest snapshot's `00-index/EXPORT-MANIFEST.md`; then read the relevant Notion page Markdown exports, Document Hub registry JSON, Documentation Readiness & Decision Tracker JSON and schema notes. Record source page IDs/URLs, page last-edited timestamps, snapshot date, retrieval metadata and differences from canonical Git. Assess every manifest exception for impact. The Product Owner/documentation operator checks live Notion and creates a new dated export when newer decisions need to be captured.
5. **Exclude non-authoritative history.** Do not use a superseded, archived or retired specification as current policy. Do not rely on an old/retired application implementation repository as product truth. If a current source links to historical material because the history is needed to understand a decision, label it historical and keep it separate from current requirements.

### 12.2 Build the product context and inspect the designated application repository

6. **Reconcile the full product context.** Build a product-wide map across product purpose, user types and account states, role and permission scopes, journeys and screen behavior, domain rules, data ownership/lifecycle, privacy/security, integrations, design laws, accessibility, analytics, operational workflows, acceptance criteria and release constraints. Classify every material point accurately as CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW, PARTIALLY RESOLVED or RESOLVED. Preserve the owning source and RMP ID. Record conflicts, dependencies, duplicated or stale statements and missing requirements. Do not resolve a conflict by assumption or convert a recommendation into approval.
7. **Inspect the currently designated application repository read-only before changing code.** Review its repository instructions, README, directory structure, manifests, framework/runtime configuration, existing architecture and module boundaries, data model, API/service layer, authentication/authorization, tests, design system, integrations, deployment and operational setup. Identify existing behavior and reusable infrastructure. Do not start code changes during this discovery step. Do not inspect unrelated, excluded or retired implementation repositories.
8. **Choose the application-repository context location.** Follow the application's existing documentation conventions. If there is no appropriate current location, create a clear, version-controlled project-context directory (for example, docs/project-context/) in the designated application repository. Do not put application implementation material in the planning/documentation repository.

### 12.3 Required maintained context package in the application repository

Before implementation begins, Claude must create or update a concise, navigable context package in the application repository. It should link to canonical specifications rather than copying entire documents and must identify the exact source snapshot used.

At minimum, maintain:

- **Context index / README:** product summary, repository boundaries, context-document map, owners, update rules and source snapshot.
- **File-by-file intake ledger:** every inventoried source file/page, path or ID, branch/commit or last-edited timestamp, blob SHA where available, full-read status/date, topics/RMP IDs covered, and any exceptions.
- **Product and domain map:** product loop, audiences, modules, account states, role model and high-level domain boundaries.
- **Requirements traceability map:** each in-scope RMP/requirement linked to its canonical source, affected application module/component/data/API, workflow and planned acceptance/test evidence. Keep confirmed requirements separate from recommendations and open items.
- **Journeys, navigation, permissions and UX map:** key flows/states; a complete implementation-specific screen/route inventory with stable screen IDs, route paths, parent-child relationships and entry/exit points; navigation groupings by approved audience/account state; role/action/record scopes; responsive desktop/mobile navigation; breadcrumbs/back/history/deep-link behavior; drawers/sheets/dialogs and return-context rules; privacy boundaries, Design System Laws, accessibility and user-facing behavior. Map each implementation route/screen back to its canonical User Flows and owning RMP.
- **Application architecture map:** observed as-is architecture, code/module ownership, data flow, integrations, important dependencies and proposed target changes, clearly distinguishing existing facts from proposed design.
- **Decision and open-item register:** confirmed decisions, delegated technical decisions, Product Owner decisions still required, conflicts, assumptions, risks and affected scope. Each item links back to its owner/source; no silent resolution.
- **Implementation and acceptance plan:** coherent build sequence, dependency map, requirement-to-code-to-test approach, validation evidence and release-wide completion considerations.

Use fewer documents if an existing application-repository structure already captures these topics clearly; completeness, traceability and maintainability matter more than creating a prescribed number of files. Keep the context package concise, avoid duplicating canonical requirement prose, do not store credentials/secrets or unnecessary personal data, and commit the package in the application repository so future implementation sessions can recover the same context.

**Navigation and journey implementation ownership:** Claude owns the detailed implementation-level information architecture and navigation map derived from the canonical [Users, Screens & Page Flows](../docs/user-flows.md), Product Guide, permission matrix and applicable RMPs. This includes the screen/route inventory and stable IDs, route hierarchy, parent-child map, role/account-state-aware navigation presentation, public/protected route separation, desktop/mobile navigation patterns, breadcrumbs/back/deep links/browser history, nested drawers/sheets/dialogs, context preservation and route-level acceptance/test mapping. Claude must reconcile the existing flow specification with the latest relevant dated Notion page export in Git, identify missing screen IDs/routes and record the resulting implementation map in the application-repository context package. Claude cannot access live Notion. The current navigation model is a starting requirement, not a complete route catalogue.

Claude may choose and implement the technical and visual navigation structure needed to fulfil already-approved journeys, including page-versus-drawer/sheet decisions, layout grouping, route organisation and responsive patterns. Navigation visibility is never an authorization control; every protected destination and data operation must enforce current permission, account state, consent and record scope server-side.

Claude must not invent a new product capability, role, access entitlement, audience, approval gate or materially different user journey merely to complete the map. Any gap that changes what a user can do, what data is exposed, who can access it, or a consequential journey/state must be recorded with its source and returned to the Product Owner. Routine route and layout decisions within confirmed requirements do not need a separate Product Owner or preliminary Developer approval.

### 12.4 Context-complete gate and start of implementation

Claude may begin application code changes only after all of the following are true:

- every inventoried active/current product and engineering source has a recorded full-read status, or a specific exception has been recorded and its impact assessed;
- the latest available dated Notion page exports and tracker JSON have been checked separately from canonical Git, with snapshot freshness and manifest exceptions assessed;
- material conflicts, missing requirements and owner decisions are visible and linked to their sources;
- the application repository has been inspected and its as-is baseline documented;
- the maintained application-repository context package exists and is internally consistent;
- the confirmed requirements for the first implementation work packages are mapped to modules, permissions, user journeys and acceptance evidence.

**The Product Owner has directed Claude to start building after this context-complete gate is met; do not request a redundant preliminary Developer architecture/feasibility approval or a second kickoff approval for already-authorised scope.** Start with confirmed, implementation-ready scope. A pending Product Owner decision blocks only the affected feature, workflow or data use; continue unrelated confirmed work where dependencies permit. Do not invent a workaround that effectively decides the reserved policy.

### 12.5 Technical design, implementation and ongoing context maintenance

After the context-complete gate:

1. **Produce and maintain technical design.** Define service/module boundaries, event catalogue and schemas, data models, API contracts, state machines, rule configuration/versioning, service identities, permission enforcement, audit model, notification adapters, scheduling, queues, idempotency, ordering/consistency, concurrency/race handling, retries, expiry, replay/backfill controls, failure recovery, observability, scaling, backup/restore, retention and cost.
2. **Resolve engineering details autonomously within approved boundaries.** Compare options, select the maintainable solution that fits the confirmed stack, document material decisions/ADRs, dependencies, threat model, data-flow/privacy analysis and operational runbooks. Do not block on Developer input for routine technical choices.
3. **Trace every feature and automation to its authority.** Map each trigger/action to its source RMP, confirmed policy, current permission and record scope, consent, user impact, approval gate, notification rule, audit evidence and failure behavior. Where a domain rule is not approved, isolate that branch and return a concise Product Owner decision request with evidence and a recommendation.
4. **Implement the complete production product in coherent increments.** Build user-interface, business logic, data, authorization, accessibility, tests and recovery as connected vertical slices. Internal increments do not reduce the one complete production-ready release objective and do not authorize a partial public launch.
5. **Keep context current while building.** Update the application-repository context package whenever a source requirement changes, a decision is made, a module is implemented, architecture or data flow changes, a dependency is discovered, or a test/validation result changes. Keep source snapshot/SHA references current, preserve decision provenance, and update as-built architecture and requirement-to-code-to-test links. The context package must describe the actual current state, not merely the initial plan.
6. **Implement the seamless UX.** Keep internal automation mechanics off ordinary user surfaces. Show truthful business outcomes and necessary actions; never show success before authoritative persistence. Keep detailed operational queues and recovery information on explicitly permissioned internal surfaces.
7. **Security, privacy and reliability hardening.** Implement least privilege, execution-time authorization, data minimisation, secret isolation, safe logging, rate limits, abuse resistance, retention/deletion integration and disaster recovery. Test duplicates, replay, concurrency, stale permissions, account-state changes, expired consent, partial failure, dependency outage, override, appeal and restore behavior.
8. **Claude's own verification and evidence.** Complete unit, integration, contract, end-to-end, accessibility, security and performance tests appropriate to the changes; document requirement-to-code-to-test traceability, known limitations, deployment/rollback steps, monitoring and recovery instructions. Claude's test evidence is implementation evidence, not independent validation.
9. **Final Developer review.** Only after Claude has completed and handed over the implementation, the Developer independently reviews and validates the finished work against approved requirements and acceptance criteria. Findings return to Claude for correction; the Developer revalidates. Do not claim final validation before this gate passes.

Claude's delivery package must include the maintained application-repository context package, technical architecture and diagrams, ADRs, event/API/schema catalogue, permission and service-identity mapping, data-flow and threat assessments, test results, requirement traceability, operational runbooks, cost/dependency analysis, known limitations and rollback/recovery plan.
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

## 14. Remaining owner decisions and delegated technical work

The cross-module governance baseline and four-class authority taxonomy are CONFIRMED. The following distinctions control the remaining work.

### 14.1 Product Owner decisions — remain OPEN until explicitly approved

Claude must prepare evidence-based recommendations and return a decision request only when a technical choice requires a reserved product decision:

- Who may create, edit, approve, activate, pause and retire global or module-scoped automation rules, and the exact grants/record scopes required.
- Which module-specific actions may run automatically, which require a human approval, and what exceptions or appeals are permitted where not already decided by the source RMP.
- Any new product deadline, user-facing commitment, service target or escalation policy not already defined by an approved RMP.
- Any change to notification channels, providers, recipient policy, preference defaults or external communications beyond current RMP-23/RMP-15 approvals.
- AI model/provider, hosting/data location, external-data use, retention or cost where the choice materially changes privacy, consent, contractual or financial obligations.
- Any proposed change to RMP-10 retention/deletion/backup policy, RMP-12 finance/payment authority, RMP-20 commercial entitlements, role/permission boundaries or confirmed core technologies.
- Who can view operational metrics and reports, beyond current explicit module/action/record-scope grants.

Do not assume approval for an item merely because Claude recommends it. Claude must keep work within confirmed policy while awaiting only the specific reserved decision.

### 14.2 Claude-owned engineering decisions — delegated within the confirmed baseline

Claude is responsible for deciding, documenting and implementing the technical details, including:

- architecture and module/service boundaries; data models, migrations and API contracts;
- event catalogue, schemas, persistence/outbox or equivalent, transactional consistency, ordering, correlation, deduplication and replay controls;
- workflow/rule engine design, immutable rule versions, lifecycle/state machines and policy evaluation mechanisms;
- system/service identities, least-privilege authorization, execution-time checks and mapping to the existing permission matrix;
- scheduler, delayed jobs, queues, worker strategy, concurrency, locks, retries/backoff, expiry, dead-letter handling and recovery;
- RMP-23 adapters, notification templates and event mapping within already-approved provider/channel policy;
- audit architecture, safe logging, observability, metrics, alerting and operator diagnostics;
- encryption, secret management, data minimisation, retention/deletion integration, backup/restore and threat mitigation;
- performance, scaling, availability, deployment, rollback, operating cost and maintenance;
- automated test strategy, test data, contract/integration/E2E/accessibility/security/performance coverage and requirement traceability.

These choices do not need preliminary Developer approval. Claude must use the confirmed core technology baseline and current production constraints; changes to reserved product decisions return to the Product Owner.

### 14.3 Developer — final independent review and validation

After Claude completes the technical design and implementation, the Developer independently reviews and validates:

- requirement-to-code-to-test traceability and adherence to the confirmed RMPs;
- architecture quality, maintainability, compatibility and migration safety;
- server-side permission, role, record-scope, consent and privacy enforcement;
- security, secret handling, audit integrity, data lifecycle and deletion/restore behavior;
- correctness under duplicate/replayed events, races, retries, partial failures, outages and recovery;
- notification behavior, truthful user-facing states, seamless UX, accessibility and performance;
- operational monitoring, runbooks, rollback, recovery and production-readiness evidence.

Developer findings must be recorded and returned to Claude. Claude corrects the implementation; the Developer revalidates before the work is treated as passed. Developer validation remains independent of Claude's implementation tests.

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

Do not treat a recommended automation as approved merely because it appears in this document. The Product Owner explicitly confirms reserved product-facing behavior, privacy/consent effects, permissions, consequential actions and business rules. Claude owns technical design, engineering decisions and full implementation within those approved boundaries. The Developer independently reviews and validates the completed implementation at the end; findings return to Claude for correction and Developer revalidation.

RMP-27 is **PARTIALLY RESOLVED**: the cross-module governance baseline in Section 2.1 and delivery/UX ownership in Section 2.2 are CONFIRMED; material module-specific owner decisions remain OPEN, and final independent Developer review/validation is pending after Claude's completed implementation. Technical design and implementation are Claude-owned, not a preliminary Developer assessment gate. Mark RMP-27 RESOLVED only after material owner decisions are closed and the final Developer validation passes. This document is not evidence of implementation or production readiness.
