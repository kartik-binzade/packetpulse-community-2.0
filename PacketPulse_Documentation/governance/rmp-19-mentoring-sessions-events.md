# RMP-19 — Mentoring, Sessions & Events

**Status:** PARTIALLY RESOLVED — mentoring/session/event baseline owner-approved 23 December 2026; detailed operational safeguards, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** Mentor assignment, learner scope, availability, scheduling, sessions, events, attendance, feedback and lifecycle.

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

## 6. Remaining work and technical assessment

The Product Owner-approved baseline dated 23 December 2026 closes the initial policy choices for: CA appointment and assigned learner/group scope; no automatic matching; Member requests/selects only an already-assigned Mentor; one-to-one and capacity-set group sessions/events; in-product availability/booking with explicit timezone and persisted conflict checks; secure participant-only external meeting links (no integrated video/calendar provider requirement); disclosed configurable cancellation/rescheduling rules without automatic penalties; attendance separate from booking; private Mentor notes and participant summaries; explicit event audience/visibility; no paid sessions until RMP-20/RMP-12 approval; and no automatic course completion, assessment grade, verified skill or credential from attendance/session completion.

**Claude technical design and implementation work remains OPEN:** booking eligibility and state transitions within the approved scope; timezone/DST and concurrency; availability recurrence and invitation/reminder state; attendance verification and exception records; per-session cancellation configuration and no-show handling; private-note/feedback data model and RMP-10 retention mapping; accessibility accommodations; safeguarding/escalation workflow coordinated with RMP-26; notification contracts with RMP-23; permission/API enforcement, audit and acceptance tests. Do not introduce a calendar/conferencing provider, automatic mentor matching, automatic penalties or paid sessions without separate approval.

**Product Owner return gate:** Claude should return only material changes to approved audience, authority, privacy, safeguarding, payment, cancellation behaviour or costs for Product Owner decision. The rest is Claude-owned technical design. Developer independently validates completed implementation/handoff; this document does not claim implementation.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves this mentoring/session/event workflow baseline within the existing role and permission model:

1. **Appointment and matching:** Community Admin appoints each Mentor / Instructor and assigns learner or group scope. There is no automatic mentor-matching system in the initial release. A Member may request a session and select only from Mentors already assigned to that Member or group; no unassigned Mentor profile or learner data is exposed by this flow.
2. **Session types:** Support one-to-one mentoring sessions and group sessions/workshops/events with an explicitly stated capacity. No universal numeric group-size cap is set; the host must set a capacity appropriate to the individual event/session.
3. **Availability and booking:** Use an in-product availability/booking record with explicit timezone. Prevent overlapping confirmed bookings where PacketPulse controls the schedule. A booking is not confirmed until the schedule is persisted and conflict checks pass.
4. **Meeting delivery:** Integrated video-conferencing and third-party calendar providers are not selected or required. A confirmed session may store a secure externally hosted meeting link, visible only to authorised participants. Do not expose links through public pages, broad notifications or unauthorised exports.
5. **Changes and cancellations:** Every session/event must disclose its cancellation/rescheduling rule before booking. Do not impose a single universal cancellation window; the configured rule must be clear to participants. Record cancellations, rescheduling, no-shows and technical failures. No automatic penalty, reputation deduction or account consequence is approved.
6. **Attendance:** Attendance is recorded separately from booking and session completion. A booking, joining link click or scheduled time alone does not prove attendance.
7. **Notes and feedback:** Members may see their own relevant session summary and feedback. Private Mentor notes are limited to the assigned Mentor and authorised Community Admin; Admin access otherwise requires explicit scope. HR has no access to mentoring notes or attendance through ordinary recruiter permissions.
8. **Events and attendee privacy:** Each event declares its audience, visibility, registration window and capacity. Public listings, where used, must be public-safe. Attendee lists and participant contact details remain private by default.
9. **Paid sessions:** Do not enable paid mentoring, workshops or event access until the applicable RMP-20 pricing/entitlement policy and RMP-12 finance rules are approved.
10. **Authority boundary:** Mentoring/session completion does not create an assessment grade, verified skill, course completion or credential. Those outcomes remain within RMP-15/RMP-17.

**Remaining OPEN / technical work:** exact booking eligibility/transition permissions; timezone and concurrency implementation; schedule integrations if ever proposed; cancellation details for each configurable session; attendance verification and exception handling; note/feedback retention under RMP-10; accessibility accommodations; safeguarding/escalation procedures under RMP-26; notification contracts under RMP-23; and implementation validation. No conferencing, calendar or payment provider is selected.
