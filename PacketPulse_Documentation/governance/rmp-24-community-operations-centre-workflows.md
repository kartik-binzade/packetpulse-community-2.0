# RMP-24 — Community Operations Centre Workflows

**Status:** PARTIALLY RESOLVED — COC functional scope and permission/Finance boundaries owner-approved 23 December 2026; exceptional CA-subject complaint case-scoped independent-reviewer routing, two-of-three founder pool appointment/revalidation, exceptional two-founder CA-consequence fallback, 48-hour initial-CA response window and 24-hour in-app reminder confirmed 31 December 2026–2 January 2027; two-founder queue decision-response target, insufficient-founder-quorum safeguards, reviewer member removal/term, case assignment, all-reviewers-unavailable fallback, detailed workflows, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 2 January 2027  
**Scope:** Community Admin operational workspace, scoped Admin work queues, team coordination, content operations, moderation, scheduling, resources, tasks, internal notes and audit.

## 1. Purpose and product fit

Specify the operational workspace required to run PacketPulse day to day. The Product Guide already confirms a Community Operations Centre (COC) for internal community/team work; this RMP defines its usable workflows and boundaries.

This RMP covers non-finance operations. Finance ownership, transaction rules and payment integration remain in RMP-12 and must not be silently duplicated or resolved here.

## 2. Existing governance constraints

- Community Admin / SuperAdmin holds ultimate authority and may act directly without another person's approval.
- Only Community Admin creates, scopes, changes and revokes normal Admin grants. No more than 10 normal Admin appointments may be active; Admins cannot sub-delegate.
- Admin permission groups are selection categories, not blanket grants. Each grant defines exact modules, actions and data/record scope.
- Finance, sensitive personal data and internal notes require explicit grants.
- Content management follows RMP-08: managed Courses, Learning Resources and Blogs may be created/published only by Community Admin or an Admin with the relevant active content grant.
- Volunteer moderation actions remain limited to individually assigned actions and community spaces under RMP-03.
- COC access does not create another role or override privacy/consent rules.

## 3. Recommended workspace structure

Use one COC entry point with permission-filtered operational work queues. Recommended areas:

1. **Users and account operations:** profile approval queues, information requests, role requests, status changes and scoped account support.
2. **Team and governance:** Admin/Volunteer/Mentor assignments, responsibilities, review dates and grant visibility; grant creation and change remain CA-only.
3. **Content operations:** review queues, publication status, content versions, scheduled work and archive/withdrawal actions within RMP-06/RMP-08 authority.
4. **Community moderation:** reports, assigned Volunteer actions, escalation, appeal and audit trail.
5. **Resources and knowledge:** Resource Library quality/rights review, maintenance flags and publication controls under RMP-11/RMP-08.
6. **Sessions and events:** operational overview and coordination linked to RMP-19.
7. **Tasks, schedules and internal records:** task owner, due date, priority, status, related record, notes, meeting records and operational documentation.
8. **Analytics and reporting:** CA views and explicitly delegated Admin views must expose qualifying activity in real time after source records are persisted. No time-based activity cutoff applies. Published Member-facing leaderboard data must also update in real time and remain within the approved display/privacy contract.

These areas may be separate routes or workspaces after developer UX assessment; do not make the list a fixed navigation design.

## 4. Work queue and record model

A work item should identify type, source record, requested action, owner/assignee, status, priority, due date where meaningful, created/updated timestamps, decision/reason, related evidence and permitted next actions.

Recommended common states: New → Assigned → In Progress → Waiting for Information → Completed / Rejected / Cancelled. Use module-specific states where a shared state would be misleading. Keep an explicit audit history of reassignment, permission check, action, outcome and reason.

Do not make dashboard filters or hidden navigation links the security boundary. Each read, update, export and action must enforce the current user grant and record scope on the server.

## 5. Operational workflows

- **Review and approval:** route each request to the authorised reviewer, show necessary information only, support request-clarification/approve/reject outcomes and notify the applicant through RMP-23.
- **Delegation:** provide CA-only grant creation/renewal/revocation with module/action/data-scope selection, active dates/review conditions and audit. Admins cannot change grants or delegate onward.
- **Content and resource review:** keep submission, review, approval and publication distinct. Apply content versioning, rights evidence and explicit publisher scope.
- **Moderation:** route reports to the assigned Volunteer/authorised Admin/CA; enforce hide/restore or lock/unlock only for granted actions; preserve escalation and appeal history.
- **Team/session coordination:** assign tasks and sessions, preserve ownership and due dates, and keep private notes visible only to explicitly authorised users.
- **Operational reporting:** provide queues, overdue work, workload and record-level traceability. Do not create a composite staff score or surveillance metric.

## 6. Finance and sensitive information boundary

Finance is excluded from the detailed requirements here. COC may expose a Finance entry point only according to RMP-12. Community Admin owns finance; an Admin may receive only the specifically delegated read-only dashboard permission or another separately approved scope. No general COC grant implies finance access.

Internal notes, HR/candidate records, Member contact/compensation fields and rights-evidence documents remain separately permissioned. Search, exports, notifications and logs must not bypass those rules.

## 7. Recommended acceptance criteria

1. Community Admin can reach the approved operational queues and execute global actions directly.
2. Admins see only modules/actions/records in their active explicit grants.
3. Admins cannot create, amend or revoke Admin permission grants or sub-delegate.
4. Content actions enforce RMP-08/RMP-06 publication scope.
5. Volunteer actions are limited to the assigned spaces/actions and preserve required CA escalation.
6. COC queues show truthful status and do not imply an action succeeded before persistence.
7. Sensitive notes, Finance, HR and Member personal data are not exposed by default.
8. Every consequential operation records actor, scope, action, time, result and reason where applicable.
9. Notification and approval outcomes link to RMP-23 without leaking restricted record data.
10. COC views do not replace server-side authorisation or the RMP-11 scoring/privacy model.

## 8. Open decisions and developer assessment

OPEN: exact route/navigation structure; modules in first usable release; work-queue ownership and escalation; task model; internal note categories/retention; meeting records; schedule/calendar requirements; delegated Admin work views; export boundaries; dashboards and filtering; audit search and retention; operational alerts; Finance entry-point integration with RMP-12.

Developers should map all COC actions to the role-module-permission matrix and identify API-level access checks, audit events, work-queue states and cross-module dependencies. No finance provider or accounting workflow is selected here.

## 9. Change control

All detailed requirements are recommendations and remain OPEN. Existing RMP-03, RMP-06, RMP-08, RMP-10, RMP-11 and RMP-12 controls remain in force. This document is not evidence that the COC has been implemented.

## Product Owner decisions approved — 23 December 2026

The Product Owner confirms the Community Operations Centre (COC) as one central Community Admin workspace, with permission-filtered operational areas. This confirms functional scope; it does not prescribe a fixed route tree or visual menu.

1. **Functional areas:** The COC covers users/account operations; team and governance; content operations; community moderation; resources/knowledge; sessions and events; tasks/schedules/internal records; and analytics/reporting. Finance remains a linked but separately governed RMP-12 area.
2. **Role and grant enforcement:** Community Admin retains global authority. Normal Admins see and act only within active CA-issued module/action/record grants. Admins cannot create or change grants or sub-delegate. Volunteer moderation stays within assigned actions/spaces under RMP-03. COC access creates no new role and no blanket permission.
3. **Central work records:** An operational work item should identify its type/source record, requested action, owner/assignee, status, priority, due date where meaningful, decision/reason, related evidence and audit history. Exact state names and module-specific transitions remain implementation/design work; do not force one misleading universal workflow.
4. **Internal notes and sensitive records:** Internal notes are CA-only by default. An Admin requires explicit note/record scope. HR, Member, Mentor and unrelated operational users do not inherit access through a COC route. Search, exports, notifications and logs must enforce the same boundary.
5. **Content/resource operations:** Preserve the distinction between submission, review, approval and publication. Apply RMP-08/RMP-06 publication authority and RMP-11 resource quality/rights-evidence rules.
6. **Analytics:** Apply the RMP-11 real-time persisted-event and Member-facing leaderboard display/privacy rules. CA analytics remain global; Admin analytics remain limited to explicit grant scope.
7. **Finance boundary:** COC may provide a Finance entry point only under RMP-12. Community Admin owns finance. An Admin may receive only an explicitly delegated read-only dashboard or another specifically approved finance scope. No COC role/grant implies provider, transaction, tax, refund or settlement authority.
8. **Navigation ownership:** Claude owns the implementation-level screen/route inventory and COC navigation map within approved journeys and permissions. Product Owner approval is required only for material changes to capability, journey, audience, privacy, permission or consequential user behaviour.

**Remaining OPEN / technical work:** exact screen/route hierarchy and responsive presentation; implementation module sequencing; work-queue ownership/escalation and state transitions; task, schedule and meeting record models; internal note taxonomy/retention; delegated Admin work views; export boundaries and audit search/retention; operational alerts; RMP-12 Finance integration; API-level enforcement and tests. Claude owns design/implementation; Developer validation follows completed handoff.

## 8. Product Owner decision — independent reviewer case routing for CA-subject complaints (31 December 2026)

RMP-18 confirms an independent reviewer pool of at least two pre-approved people as the exceptional route when a complaint concerns a CA and no other active CA is available, non-conflicted and able to handle the case. Pool members are not a permanent PacketPulse role and have no standing COC access.

**Confirmed operational boundary:** the COC must preserve the case as `Escalated to CA` while CA eligibility is checked. When the independent-review route is activated under an approved mandate, create a temporary case-specific grant limited to the assigned complaint and minimum necessary evidence/submissions. Require case acceptance, conflict-of-interest and confidentiality confirmation before access. Record eligibility checks, assignment reason, reviewer acceptance, evidence access, party submissions, findings, reassignment, grant expiry/revocation and every consequential action. The implicated CA must not view or influence the restricted case or control assignment.

**CONFIRMED finding and enforcement boundary:** the independent reviewer records the authoritative first-instance factual/policy finding (`Substantiated`, `Partially substantiated`, `Unsubstantiated` or `Inconclusive`), with supporting evidence and reasons, subject to the applicable appeal. Corrective-action/sanction recommendations are advisory only. For a Substantiated or Partially substantiated finding concerning a CA, the initial CA account identified in RMP-03 Section 8.2 is the primary authority to decide and execute CA suspension, removal or CA-permission changes when available and non-conflicted (Product Owner decision confirmed 1 January 2027). **Exceptional two-founder fallback (Product Owner decision confirmed 2 January 2027):** if the initial CA is the subject, conflicted, recused or unavailable to act within the 48-hour response window defined in RMP-03/RMP-18 (subject to immediate-routing triggers), at least two of the three configured founder identities in RMP-03 Section 8.3 may jointly decide and execute only that CA consequence. They must be two distinct, independently authenticated people and both must be non-conflicted; exclude the initial CA if the initial CA is the subject, conflicted, recused or unavailable. Founders review the authoritative finding, affected CA response and proposed consequence; they do not reinvestigate or change the reviewer finding. The COC must route the finding and evidence to the initial CA's restricted decision queue or, when the exception is triggered, to a separate restricted founder decision queue requiring both approvals. For a `Substantiated` or `Partially substantiated` finding when the initial CA remains eligible, start the 48-hour elapsed-calendar-hour consequence-decision timer only when the complete package (authoritative finding, material evidence, affected CA response and proposed consequence) is available in the restricted queue and the canonical in-app notice is available. Store start/due timestamps in UTC; the due time is exactly 48 hours after start. Send one in-app Notification Centre reminder at 24 hours, deduplicated per case/decision window. This is an internal operational reminder; it does not select or require an external email provider or channel. A reasoned consequence decision, including reasoned no further action, must be recorded by 48 hours; opening/acknowledging the package or an incomplete draft does not stop the timer. The 24-hour reminder is in-app only; it does not select or require an external email provider or channel. If no reasoned decision is recorded at expiry, automatically activate the restricted two-founder queue for this case only. Complaint-subject/conflict/recusal or documented unavailability known to prevent action within the full 48-hour window activates it immediately without waiting. A verified platform fault blocking access pauses the timer only for the verified outage and is audited; ordinary delay, weekends and holidays do not extend it. It must not auto-execute a sanction from the finding. The 48-hour consequence timer is separate from and does not pause, reset or extend the RMP-18 8-day report-disposition target: the reviewer finding is the report disposition, and the consequence remains a linked, separately tracked governance action. Timer expiry never closes the report or automatically imposes a sanction. Record eligibility/trigger evidence, conflict declarations, both founder approvals/authentication, affected CA response, rationale/proportionality, exact affected permissions/status, effective time, duration/review condition, notification and audit trail. This does not grant founders general CA/COC powers or alter emergency CA recovery. If two eligible founders are unavailable, preserve the case/evidence and urgent-safety controls; do not allow another CA, reviewer, Admin, Volunteer or developer to assume the authority; escalate for further Product Owner governance decision.

**CONFIRMED appointment/revalidation method:** each independent reviewer pool appointment and periodic revalidation requires at least two approvals from the three configured founder identities, representing two distinct people and authenticated independently under RMP-03. An implicated, conflicted or candidate founder recuses and cannot count. Maintain at least two eligible reviewers; do not complete an appointment/revalidation without two eligible non-conflicted founder approvals. This authority is separate from emergency CA recovery and does not confer complaint-adjudication or CA suspension/removal powers.

**RECOMMENDED — not yet approved:** route by recorded availability/rotation to an eligible pool member and require a different pool member for any appeal of the independent review finding. Reviewer-pool member removal authority and appointment term/revalidation cadence, case-assignment authority, the exact independent appeal route for a reviewer finding, safeguards when fewer than two non-conflicted founders are available remain OPEN in RMP-18/RMP-03. Do not enable a reviewer to execute CA role/permission actions or acquire general COC/Finance/HR access. Existing CA and founder-recovery permissions remain unchanged.

Claude owns the operational queue, temporary case access, audit and expiry design within the approved boundaries. Developer independently validates server-side scope enforcement, exclusion of the implicated CA, record access, audit and revocation after handoff. Documentation is not evidence of implementation.
