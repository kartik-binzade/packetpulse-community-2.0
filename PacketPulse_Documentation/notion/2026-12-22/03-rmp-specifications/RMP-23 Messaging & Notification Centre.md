<!-- Notion snapshot | source_id: 439520a4-e113-812e-ace7-c1d08f020aec | source_url: https://app.notion.com/p/439520a4e113812eace7c1d08f020aec?pvs=204 | last_edited: 2026-12-17T06:06:07.741Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/439520a4e113812eace7c1d08f020aec as of 2026-12-17T06:06:07.792Z:
<page url="https://app.notion.com/p/439520a4e113812eace7c1d08f020aec">
<ancestor-path></ancestor-path>
<properties>
{"title":"RMP-23 — Messaging & Notification Centre"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Status:</b> OPEN — recommended draft; no detailed requirements owner-confirmed<br /><b>Priority:</b> Critical (recommended)<br /><b>Owner:</b> Product Owner<br /><b>Reviewed:</b> 17 December 2026<br /><b>Scope:</b> System notifications, in-app notification centre, operational inbox, delivery channels, preferences, templates, retries and anti-abuse.

## 1. Purpose and product fit

Provide dependable communication for important platform events: registration and verification, Member/HR/role decisions, content and moderation outcomes, mentoring/session changes, application updates, account security and Community Admin operations.

Notifications and private messaging are different capabilities. This RMP prioritises a trustworthy notification system and the already-defined Member-to-Community-Admin contact workflow. It does <b>not</b> assume that unrestricted Member-to-Member direct messaging is required.

## 2. Existing constraints

- RMP-04 permits in-platform messages to Community Admin only from signed-in, verified PacketPulse accounts, with anti-abuse controls. Public visitors are directed to the official public contact email; private personal contact details must not be exposed.
- RMP-09 defines email and phone OTP verification; RMP-03 defines Volunteer reminders and governance notices; RMP-19 defines session/event communications.
- In-app messaging and notification delivery must respect role grants, account state, consent and data scope.
- No external email/SMS/WhatsApp provider or paid communication integration is selected by this RMP.

## 3. Recommended functional baseline

### 3.1 Notification event model

Create notifications from persisted server-side business events, not from client clicks. Each event should have an event type, actor/system source, recipient, related record, created time, priority, template/version, delivery state and deduplication key.

Recommended categories:

- <b>Security and account:</b> email/phone verification, password/recovery, security changes and relevant account-state alerts.
- <b>Approval and governance:</b> Member profile decisions, HR/role requests, Admin/Volunteer appointment, clarification requests and grant changes.
- <b>Learning and evidence:</b> course/lab/assessment milestones and material reassessment requirements, where the Member-facing notification is appropriate.
- <b>Community and moderation:</b> answer or discussion activity, reports, moderation decisions and required appeals.
- <b>Sessions and events:</b> requests, confirmations, reschedules, cancellations, reminders and event updates.
- <b>Operations:</b> assigned tasks and due/overdue operational work for authorised users.

### 3.2 Channels and priority

<b>Recommended default:</b> maintain an in-app notification centre as the canonical user-visible history. Use email for essential account/security and workflow notifications where an address is verified. Keep SMS, WhatsApp, push and third-party channels disabled until their provider, consent, cost, delivery and recovery implications are reviewed and approved.

Separate mandatory transactional notices from optional informational/community updates. Users may tune non-essential categories and frequency; they must not be able to silently disable legally or security-critical notices. Do not promise delivery merely because a message was queued.

### 3.3 Delivery and reliability

Track Queued → Sending → Sent/Delivered where the provider supports evidence, Failed, Retrying and Suppressed states. Distinguish provider acceptance from actual delivery. Apply idempotency/deduplication, bounded retry with backoff, expiry for stale notices, bounce/suppression handling, provider outage recovery and dead-letter visibility for operators.

Do not expose sensitive payloads in email subjects, push previews or public notification URLs. Link users to an authenticated, permission-checked destination.

### 3.4 Preferences and templates

Provide per-user preferences for optional categories and channels. Record the preference version and change time. Use accessible, plain-language templates with event context, action needed, deadline if known and a safe authenticated route. Keep templates versioned and reviewed. Avoid manipulative urgency or excessive reminders.

### 3.5 In-platform messages and operational inbox

Keep the existing Member-to-CA message workflow as a controlled operational inbox with spam/rate controls, clear submission/delivery/failure states, triage, assignment where authorised, status and audit.

Member-to-Member DMs, group chat, read receipts, attachments and message editing/deletion are <b>OPEN</b> and are not included by default. A future decision must define safety, blocking, retention, evidence, consent and abuse handling before such capability is enabled.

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

## 6. Open decisions and developer assessment

OPEN: exact event catalogue and priority matrix; which events require email; delivery SLAs; retry/expiry policy; user preference defaults; notification retention; daily digest/frequency controls; email provider; push/SMS/WhatsApp eligibility; templates and languages; CA inbox assignment/closure; operational broadcast authority; message attachment policy; Member-to-Member DM requirement; anti-abuse escalation.

Developers should compare provider options only after defining volume, reliability, compliance, delivery evidence, data location, cost and operational ownership. No provider/channel is approved here.

## 7. Change control

All requirements are recommendations and remain OPEN. RMP-04's verified-account-to-CA messaging rule is existing policy and must be preserved. This draft does not authorise a general chat product or external notification integration.
</content>
</page>