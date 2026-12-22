<!-- Notion snapshot | source_id: 439520a4-e113-8186-be6b-f74b295c3f25 | source_url: https://app.notion.com/p/439520a4e1138186be6bf74b295c3f25?pvs=204 | last_edited: 2026-12-20T08:38:52.139Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/439520a4e1138186be6bf74b295c3f25 as of 2026-12-20T08:38:52.139Z:
<page url="https://app.notion.com/p/439520a4e1138186be6bf74b295c3f25">
<ancestor-path></ancestor-path>
<properties>
{"title":"RMP-24 — Community Operations Centre Workflows"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Status:</b> OPEN — recommended draft; no detailed requirements owner-confirmed<br /><b>Priority:</b> Critical (recommended)<br /><b>Owner:</b> Product Owner<br /><b>Reviewed:</b> 17 December 2026<br /><b>Scope:</b> Community Admin operational workspace, scoped Admin work queues, team coordination, content operations, moderation, scheduling, resources, tasks, internal notes and audit.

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

1. <b>Users and account operations:</b> profile approval queues, information requests, role requests, status changes and scoped account support.
2. <b>Team and governance:</b> Admin/Volunteer/Mentor assignments, responsibilities, review dates and grant visibility; grant creation and change remain CA-only.
3. <b>Content operations:</b> review queues, publication status, content versions, scheduled work and archive/withdrawal actions within RMP-06/RMP-08 authority.
4. <b>Community moderation:</b> reports, assigned Volunteer actions, escalation, appeal and audit trail.
5. <b>Resources and knowledge:</b> Resource Library quality/rights review, maintenance flags and publication controls under RMP-11/RMP-08.
6. <b>Sessions and events:</b> operational overview and coordination linked to RMP-19.
7. <b>Tasks, schedules and internal records:</b> task owner, due date, priority, status, related record, notes, meeting records and operational documentation.
8. <b>Analytics and reporting:</b> CA views and explicitly delegated Admin views must expose qualifying activity in real time after source records are persisted. No time-based activity cutoff applies. Published Member-facing leaderboard data must also update in real time and remain within the approved display/privacy contract.

These areas may be separate routes or workspaces after developer UX assessment; do not make the list a fixed navigation design.

## 4. Work queue and record model

A work item should identify type, source record, requested action, owner/assignee, status, priority, due date where meaningful, created/updated timestamps, decision/reason, related evidence and permitted next actions.

Recommended common states: New → Assigned → In Progress → Waiting for Information → Completed / Rejected / Cancelled. Use module-specific states where a shared state would be misleading. Keep an explicit audit history of reassignment, permission check, action, outcome and reason.

Do not make dashboard filters or hidden navigation links the security boundary. Each read, update, export and action must enforce the current user grant and record scope on the server.

## 5. Operational workflows

- <b>Review and approval:</b> route each request to the authorised reviewer, show necessary information only, support request-clarification/approve/reject outcomes and notify the applicant through RMP-23.
- <b>Delegation:</b> provide CA-only grant creation/renewal/revocation with module/action/data-scope selection, active dates/review conditions and audit. Admins cannot change grants or delegate onward.
- <b>Content and resource review:</b> keep submission, review, approval and publication distinct. Apply content versioning, rights evidence and explicit publisher scope.
- <b>Moderation:</b> route reports to the assigned Volunteer/authorised Admin/CA; enforce hide/restore or lock/unlock only for granted actions; preserve escalation and appeal history.
- <b>Team/session coordination:</b> assign tasks and sessions, preserve ownership and due dates, and keep private notes visible only to explicitly authorised users.
- <b>Operational reporting:</b> provide queues, overdue work, workload and record-level traceability. Do not create a composite staff score or surveillance metric.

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
</content>
</page>