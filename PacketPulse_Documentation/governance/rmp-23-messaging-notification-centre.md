# RMP-23 — Messaging & Notification Centre

**Status:** PARTIALLY RESOLVED — notification/messaging baseline owner-approved 23 December 2026; provider, event catalogue, delivery design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** System notifications, in-app notification centre, operational inbox, delivery channels, preferences, templates, retries and anti-abuse.

## 1. Purpose and product fit

Provide dependable communication for important platform events: registration and verification, Member/HR/role decisions, content and moderation outcomes, mentoring/session changes, application updates, account security and Community Admin operations.

Notifications and private messaging are different capabilities. This RMP prioritises a trustworthy notification system and the already-defined Member-to-Community-Admin contact workflow. It does **not** assume that unrestricted Member-to-Member direct messaging is required.

## 2. Existing constraints

- RMP-04 permits in-platform messages to Community Admin only from signed-in, verified PacketPulse accounts, with anti-abuse controls. Public visitors are directed to the official public contact email; private personal contact details must not be exposed.
- RMP-09 defines email and phone OTP verification; RMP-03 defines Volunteer reminders and governance notices; RMP-19 defines session/event communications.
- In-app messaging and notification delivery must respect role grants, account state, consent and data scope.
- No external email/SMS/WhatsApp provider or paid communication integration is selected by this RMP.

## 3. Recommended functional baseline

### 3.1 Notification event model

Create notifications from persisted server-side business events, not from client clicks. Each event should have an event type, actor/system source, recipient, related record, created time, priority, template/version, delivery state and deduplication key.

Recommended categories:
- **Security and account:** email/phone verification, password/recovery, security changes and relevant account-state alerts.
- **Approval and governance:** Member profile decisions, HR/role requests, Admin/Volunteer appointment, clarification requests and grant changes.
- **Learning and evidence:** course/lab/assessment milestones and material reassessment requirements, where the Member-facing notification is appropriate.
- **Community and moderation:** answer or discussion activity, reports, moderation decisions and required appeals.
- **Sessions and events:** requests, confirmations, reschedules, cancellations, reminders and event updates.
- **Operations:** assigned tasks and due/overdue operational work for authorised users.

### 3.2 Channels and priority

**Recommended default:** maintain an in-app notification centre as the canonical user-visible history. Use email for essential account/security and workflow notifications where an address is verified. Keep SMS, WhatsApp, push and third-party channels disabled until their provider, consent, cost, delivery and recovery implications are reviewed and approved.

Separate mandatory transactional notices from optional informational/community updates. Users may tune non-essential categories and frequency; they must not be able to silently disable legally or security-critical notices. Do not promise delivery merely because a message was queued.

### 3.3 Delivery and reliability

Track Queued → Sending → Sent/Delivered where the provider supports evidence, Failed, Retrying and Suppressed states. Distinguish provider acceptance from actual delivery. Apply idempotency/deduplication, bounded retry with backoff, expiry for stale notices, bounce/suppression handling, provider outage recovery and dead-letter visibility for operators.

Do not expose sensitive payloads in email subjects, push previews or public notification URLs. Link users to an authenticated, permission-checked destination.

### 3.4 Preferences and templates

Provide per-user preferences for optional categories and channels. Record the preference version and change time. Use accessible, plain-language templates with event context, action needed, deadline if known and a safe authenticated route. Keep templates versioned and reviewed. Avoid manipulative urgency or excessive reminders.

### 3.5 In-platform messages and operational inbox

Keep the existing Member-to-CA message workflow as a controlled operational inbox with spam/rate controls, clear submission/delivery/failure states, triage, assignment where authorised, status and audit.

Member-to-Member DMs, group chat, read receipts, attachments and message editing/deletion are **OPEN** and are not included by default. A future decision must define safety, blocking, retention, evidence, consent and abuse handling before such capability is enabled.

## 4. Privacy, access and security

- Enforce recipient identity and related-record permissions server-side before rendering a notification or opening its link.
- Do not send confidential HR candidate details, private profile fields, session notes, internal COC notes or moderation evidence in external notifications.
- Do not reveal a private group, report or candidate record in notification previews to an unauthorised audience.
- Keep delivery-provider credentials out of application logs and notification payloads.
- Apply rate limits, abuse detection and audit controls to messages and administrative broadcasts.
- Apply RMP-10 retention/deletion and export rules. Avoid treating notification logs as a route to human browsing of deleted account data.

## 5. Recommended acceptance criteria

1. Only successfully persisted business events create notifications.
2. Retried or replayed event delivery does not create duplicate user notifications.
3. A notification link re-checks current authentication, role, record scope and consent.
4. Users can distinguish new, read, failed and suppressed states as applicable.
5. Essential security/approval notices remain enabled; optional categories respect preferences.
6. External messages do not disclose sensitive data in subjects or previews.
7. Provider failure is visible to authorised operators and does not falsely show delivery success.
8. CA inbox submission and error states follow RMP-04 anti-abuse rules.
9. Member-to-Member messaging remains unavailable unless separately approved.
10. All admin broadcasts and sensitive message access are auditable.

## 6. Remaining work and technical assessment

The Product Owner-approved notification baseline dated 23 December 2026 and the 24 December session-expiry decision close the initial policy choices: in-app Notification Centre is canonical; verified email may carry essential account/security/approval/workflow notices; SMS/WhatsApp/push/other external channels remain disabled until separately approved; notifications originate only from persisted server-side events; delivery states must be truthful and idempotent; optional preferences/digests follow the approved defaults; sensitive data is excluded from previews; existing verified-account-to-CA contact is preserved; Member-to-Member DMs, group chat, read receipts and general message attachments are not included; CA global and explicitly granted Admin broadcasts follow exact audience/action scope; and `session.expiry_warning` is an essential, session-scoped in-app event once at ten minutes before the 48-hour absolute session expiry.

**Claude technical design and implementation work remains OPEN:** complete event catalogue and per-event priority/channel mapping within the approved channel boundary; reliable email/in-app provider options and operational ownership; idempotency, retries/backoff/expiry, bounce/failure/suppression handling; truthful delivery evidence; preferences, template/localisation and optional digest UX; canonical notification storage and RMP-10 retention; CA inbox assignment/closure; anti-abuse escalation; session-scoped warning scheduler, countdown, background-tab reconciliation and tests; API-level privacy/access checks and audit. No provider, delivery SLA or non-approved channel is selected by this document.

**Product Owner return gate:** bring back provider selection, any external channel enablement, material consent/cost/data-location change, delivery SLA or expansion of messaging scope for explicit approval after Claude's comparison. Developer independently validates implementation after handoff; no implementation is claimed.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves the following notification and messaging baseline:

1. **Canonical history:** The in-app Notification Centre is the canonical user-visible notification history.
2. **Email boundary:** Verified email may be used for essential account/security, approval and necessary workflow notices. This does not select an email provider or approve any provider-specific SLA.
3. **Other channels:** SMS, WhatsApp, push and other external channels remain disabled until provider, consent, cost, data handling, delivery evidence and recovery implications receive explicit Product Owner approval.
4. **Source of truth:** Create notifications only from successfully persisted server-side business events. Client clicks, optimistic UI states or uncommitted actions do not create a successful notification event.
5. **Truthful delivery:** Distinguish queued/sending, provider accepted/sent, delivered where independently evidenced, failed, retrying and suppressed states. A queued or provider-accepted message must not be presented as delivered. Use idempotency/deduplication and bounded retry/recovery; exact intervals and SLAs remain for technical recommendation.
6. **Preferences:** Users may control optional notification categories and frequency. Essential security/account notices cannot be silently disabled. Optional digest is opt-in and off by default.
7. **Privacy:** No confidential HR/candidate data, private profile fields, finance details, private session notes, internal COC notes, moderation evidence or restricted-group content in external subjects/previews. Every notification link rechecks current authentication, permission, consent and record scope.
8. **Existing Member-to-CA contact:** Preserve the RMP-04 signed-in/verified-account-to-Community-Admin message workflow and its anti-abuse safeguards.
9. **Direct messages and attachments:** Member-to-Member DMs, group chat, read receipts and general message attachments are not included in this baseline. Do not introduce them through the Notification Centre.
10. **Broadcasts:** Community Admin may issue global operational broadcasts. Admin broadcasts require an exact active grant covering the broadcast action, audience and records. Broadcasts must not bypass consent, privacy or notification preference rules.

**Remaining OPEN / technical work:** exact event catalogue and priority matrix; which events require email; email provider and delivery evidence; delivery SLAs; retry/backoff/expiry and bounce handling; notification retention under RMP-10; default preferences per category; templates/localisation; CA inbox assignment/closure; anti-abuse escalation; implementation of idempotency, delivery states and failure recovery; and independent validation. No external provider/channel is approved.


## Product Owner decision approved — 24 December 2026: 10-minute session-expiry warning

**Status: CONFIRMED.** The Notification Centre must support the RMP-09 absolute-session-expiry warning as an essential, session-scoped in-app notification:

- Create the `session.expiry_warning` event once, at 10 minutes before the authenticated session's server-recorded 48-hour `expires_at`. The event is generated from server-side session state, not client clicks or a client-only timer.
- Show a contemporaneous in-app warning/banner with an accurate countdown in the matching active session context and record it in the canonical in-app Notification Centre. The warning is essential and cannot be disabled through optional category/frequency preferences.
- Scope the event and deduplication key to the exact authenticated session. Do not broadcast a warning for one session as an account-wide sign-out event to other devices/sessions. Same-session tabs may synchronise the warning without creating duplicates.
- The notification content may say that the current session will expire and that the user should save/review work or reauthenticate. Do not include sensitive page content, private profile data, candidate information, session notes or security credentials.
- If full reauthentication renews the session early, mark the old warning resolved/superseded and suppress stale countdown/actions. If the user returns from a suspended/offline tab, reconcile with the server and show only the true remaining time; an already-expired session must route to sign-in rather than surface a stale warning.
- Keep this warning in-app only. This decision does not select an email provider or authorise email, push, SMS, WhatsApp or browser-push delivery.
- Opening/acting on the warning rechecks current session validity and permission. Saving work or dismissing the warning never extends the current session. Apply RMP-09's 48-hour absolute expiry and save-confirmation rules.

**Claude-owned technical design:** persisted event schema and delivery state; scheduler/realtime trigger; per-session idempotency; multi-tab/device behaviour; expiry/renewal race handling; Notification Centre visibility/resolution; accessible banner/countdown; offline/foreground recovery; and acceptance tests. Developer independently validates after handoff. RMP-23 remains PARTIALLY RESOLVED; the broader event catalogue, external email/provider decisions, delivery SLAs and other open notification requirements are unchanged.

## Product Owner decision approved — 2 January 2027: initial-CA consequence reminder and fallback notifications

**Status: CONFIRMED — supporting RMP-03/RMP-18/RMP-24 workflow.** The 48-hour initial-CA consequence response window requires one internal in-app reminder at 24 elapsed hours and a private in-app operational notification when the two-founder fallback queue is activated.

- Generate the 24-hour reminder from persisted server-side case/timer state, not client clicks or a client-side timer. Send it once per case/decision window only if no reasoned consequence decision has been recorded and the fallback has not already been activated.
- Keep the canonical in-app Notification Centre as the reminder history. Use an idempotency/deduplication key bound to the case and response-window instance; do not create duplicates across tabs/devices or retries.
- On an immediate conflict/recusal/subject/known-absence trigger or 48-hour expiry, create the corresponding restricted COC task and private in-app operational notice for the eligible founder decision workflow. Do not place complaint details, reporter identity, sensitive evidence or internal notes in notification previews or URLs; link only to an authenticated, server-authorised case queue.
- Notifications must respect case eligibility, conflict declarations, role/account state and case-scoped access. A notification does not itself grant access or authorise a decision.
- This decision requires the in-app channel only. It does not select an external email/SMS/WhatsApp/push provider or require external email delivery. Existing RMP-23 channel approvals and constraints remain unchanged.

Claude owns server-side event generation, idempotency, delivery state, notification visibility/resolution and secure routing design. Developer independently validates privacy, access checks, duplicate suppression, outage/retry and audit behaviour after handoff. This is requirements documentation, not implementation evidence.
