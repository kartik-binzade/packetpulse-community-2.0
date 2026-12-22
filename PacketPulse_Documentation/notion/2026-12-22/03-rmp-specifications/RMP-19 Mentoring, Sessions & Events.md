<!-- Notion snapshot | source_id: 439520a4-e113-81b1-88f7-d477f84af532 | source_url: https://app.notion.com/p/439520a4e11381b188f7d477f84af532?pvs=204 | last_edited: 2026-12-17T06:06:07.741Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/439520a4e11381b188f7d477f84af532 as of 2026-12-17T06:06:07.786Z:
<page url="https://app.notion.com/p/439520a4e11381b188f7d477f84af532">
<ancestor-path></ancestor-path>
<properties>
{"title":"RMP-19 — Mentoring, Sessions & Events"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Status:</b> OPEN — recommended draft; no detailed requirements owner-confirmed<br /><b>Priority:</b> Critical (recommended)<br /><b>Owner:</b> Product Owner<br /><b>Reviewed:</b> 17 December 2026<br /><b>Scope:</b> Mentor assignment, learner scope, availability, scheduling, sessions, events, attendance, feedback and lifecycle.

## 1. Purpose and product fit

Make the existing Mentor / Instructor role operational through governed learner assignments and structured sessions. Support useful instruction, technical guidance, workshops and community events without turning the Mentor role into a content-owner or unrestricted administrator role.

This RMP defines workflow requirements only. It does not select a video-conferencing, calendar, booking or payment provider.

## 2. Existing constraints

- Mentor and Instructor are one combined role. It is not an initial registration option. Community Admin appoints the role and assigns explicit learner/session scope.
- Mentor / Instructor status does not confer content publication, course ownership, assessment grading, account administration or global learner-data access.
- Admin and Volunteer permissions remain separately scoped. Community Admin retains ultimate authority.
- Community Operations Centre already includes sessions, mentoring, training, webinars and events as operational areas.
- Pending Members do not receive protected community/practice/assessment access. Do not make a pending account eligible for a protected mentoring booking.

## 3. Recommended functional baseline

### 3.1 Assignment and scope

A Mentor assignment should identify mentor, assigned learners or group, subject areas, permitted session types, start/end/review status, assigning Community Admin, decision timestamp and any limits. A request or nomination does not activate access; only an approved assignment does.

Recommended default: matching and assignment remain Community Admin-controlled at first. Do not launch automatic mentor matching until eligibility, conflict handling, fairness, availability and oversight are explicitly designed.

Mentors should see only assigned learner data needed to conduct the approved session. Removing or changing an assignment must promptly remove its associated access while preserving appropriate historical session records.

### 3.2 Scheduling and booking

Support individual sessions and group sessions. A session record should include purpose, subject, learning outcome, participants, host, scheduled start/end with timezone, delivery mode, joining instructions, prerequisites/materials, capacity where relevant, visibility, status, cancellation policy and audit timestamps.

Recommended lifecycle: Draft/Proposed → Requested (where learner booking is enabled) → Scheduled/Confirmed → In Progress → Completed, Cancelled, Declined, Rescheduled or No-show. The exact transition permissions should be defined per session type.

Prevent double-booking where the system controls the relevant availability. Show timezone explicitly and preserve the original schedule when a session is rescheduled. Do not imply that a session is confirmed until host and participant state is persisted.

### 3.3 Attendance, notes and feedback

Record attendance separately from booking and completion. Use participant-level attendance states such as Present, Absent, Excused or Not Recorded, subject to owner confirmation. Session notes should be scoped to the learners and staff who need them; private mentor notes must not become recruiter-visible.

Provide structured feedback for learner usefulness and session quality. Keep performance judgments, employment data and sensitive personal information out of routine notes. Any formal assessment or verified-skill decision remains under RMP-17.

### 3.4 Events and workshops

Support community-organised training, workshops, webinars and events as scheduled activities. Each event should state purpose, host, audience, capacity, registration/open-close times, schedule/timezone, access route, status, cancellation/update information and public/member visibility.

Event registration, attendance and reminders should be auditable. Do not expose attendee lists or personal contact information to other participants by default.

### 3.5 Cancellations and exceptions

Define who can cancel or reschedule, when participants are notified, how no-shows and technical failures are recorded, and how disputes or conduct issues are escalated. Avoid automatic penalties or reputation deductions without explicit owner approval.

## 4. Permissions and privacy

- Community Admin appoints Mentors and assigns learner/session scope.
- Mentor / Instructor may manage only the assigned session tasks and records explicitly granted.
- Members can view/book only sessions for which they are eligible and can see only their own relevant bookings and feedback.
- Admin access requires explicit session/record scope; Volunteer access is not implied.
- HR receives no mentoring notes or attendance details through recruiter access unless a separate product-approved purpose and permission explicitly authorises a specific field.
- Session links, private notes and attendee information must not leak through public pages, notifications or calendar exports.

## 5. Recommended acceptance criteria

1. A person without an active Mentor / Instructor grant cannot access mentor tools or learner assignments.
2. Mentor visibility is restricted to assigned learners and permitted session records.
3. A booking cannot be reported as confirmed until the schedule is saved and conflict checks complete.
4. Timezones, rescheduling and cancellation states are explicit and auditable.
5. Attendance is distinct from booking and session completion.
6. Private session notes are not exposed to Members, other Mentors or HR without explicit scope.
7. Users receive clear notifications for confirmed changes and cancellations via RMP-23.
8. Removing an assignment removes future access without erasing required historical audit records.
9. Session completion does not automatically create assessment results or verified skills.
10. Event capacity and registration rules are enforced server-side.

## 6. Open decisions and developer assessment

OPEN: who can request/book a session; whether Members may select a Mentor; whether mentor matching stays CA-only; availability/calendar model; cancellation window and no-show handling; group-size limits; external meeting links versus integrated video; attendance verification; notes visibility and retention; feedback visibility; event audience and public listings; fees/paid sessions and RMP-20/RMP-12 dependencies; accessibility accommodations; escalation and safeguarding procedures.

Developers should assess calendar/timezone handling, concurrent bookings, invitations, reminder delivery, access revocation and privacy. No conferencing or calendar provider is selected here.

## 7. Change control

All requirements are recommendations and remain OPEN. Existing CA appointment and scope rules remain binding; new booking and session defaults need explicit owner approval and developer assessment.
</content>
</page>