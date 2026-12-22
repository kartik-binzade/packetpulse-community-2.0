<!-- Notion snapshot | source_id: 439520a4-e113-8138-964a-ca648df84677 | source_url: https://app.notion.com/p/439520a4e1138138964aca648df84677?pvs=204 | last_edited: 2026-12-17T06:06:07.741Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/439520a4e1138138964aca648df84677 as of 2026-12-17T06:06:07.780Z:
<page url="https://app.notion.com/p/439520a4e1138138964aca648df84677">
<ancestor-path></ancestor-path>
<properties>
{"title":"RMP-18 — Community Q&A, Discussions & Groups"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Status:</b> OPEN — recommended draft; no detailed requirements owner-confirmed<br /><b>Priority:</b> Critical (recommended)<br /><b>Owner:</b> Product Owner<br /><b>Reviewed:</b> 17 December 2026<br /><b>Scope:</b> Questions, answers, discussions, groups/spaces, participation, moderation, content lifecycle and knowledge reuse.

## 1. Purpose and product fit

Define the core technical knowledge network where Members ask questions, share troubleshooting experiences, discuss incidents and collaborate around technical topics. Community participation is a core product value and must support useful, searchable knowledge—not raw activity or engagement for its own sake.

This specification does not introduce a new role or approve public access to protected community spaces.

## 2. Existing constraints

- Pending Members can read only content explicitly published as public. They cannot participate in protected community spaces. Protected participation requires Approved Member access.
- Existing roles remain unchanged. Community Admin controls global governance; Volunteers moderate only individually assigned actions in assigned spaces; Admins act only within explicit grants.
- Content contribution is separate from managed-content publication. RMP-08/RMP-06 govern managed assets such as Courses, Learning Resources and Blogs. Ordinary Q&A/discussion participation follows its own permissions.
- RMP-11 rewards helpful technical contribution only under its approved event model; raw post volume, clicks and time spent are excluded. Do not invent point values or public activity scores.
- Private personal data, candidate records, internal notes and restricted HR information must not be copied into public community content.

## 3. Recommended functional baseline

### 3.1 Questions and answers

A question should capture title, problem/context, technical subject/tags, relevant technology/vendor/version, environment details where safe, steps attempted, expected versus actual result, sanitized logs/output, visibility, author, created/updated times and lifecycle status.

Support answers and threaded clarification under the question. The question owner may mark an answer as the accepted solution; this indicates the author's selected resolution, not a PacketPulse guarantee or verified vendor answer. Allow edits with visible updated time/version history. A resolved/closed question may be reopened where new information materially changes the outcome.

Encourage sanitisation warnings for IP addresses, usernames, credentials, customer/employer names, public IPs where sensitive, and proprietary configuration. The product must not rely only on a warning; provide report/hide and moderator review.

### 3.2 Discussions and groups

Support topic-based discussions and groups/spaces for relevant technical communities. Recommended first principle: every space has a declared purpose, audience, owner, membership/access rule, moderation scope, content types, retention/archival rule and discoverability state.

Do not assume every group is public or that joining a group grants access to all its records. Private/restricted spaces require explicit membership checks on every request. Group creation and group-administration authority remain open; they do not arise automatically from Mentor, Volunteer or Admin role titles.

### 3.3 Content lifecycle and discovery

Recommended lifecycle: Draft → Published → Locked/Resolved → Archived, with Hidden/Under Review available as moderation states. Preserve authorship and edit history. Deletion, hiding, locking and account sanctions are separate actions with separate permissions.

Provide module-local browse, search and filters for topic, technology, status and date where useful. RMP-22 remains the proposed cross-platform discovery workstream; this RMP must not select a global search index or recommendation algorithm.

### 3.4 Safety and moderation

Provide report reasons, user-facing confirmation, review queues, moderator reason codes, action history and escalation to Community Admin. Moderation should support hide/restore and lock/unlock only for the Volunteers explicitly granted those actions and spaces. Permanent deletion and Member-account sanctions remain outside Volunteer permission.

Apply anti-spam/rate limits, duplicate reporting safeguards, safe link/media handling and escalation for threats, harassment, exposed secrets or unauthorised personal information. Appeals/review of moderation actions must be available through a clearly defined process. Existing CA authority and cross-Volunteer reversal approval remain unchanged.

### 3.5 Knowledge quality

Encourage answers to include assumptions, relevant versions, reproducible steps, verification and source links. Mark answers as community-provided and time-sensitive where appropriate; do not imply that acceptance guarantees technical correctness. Provide a way to flag outdated or unsafe guidance and route it to review.

## 4. Access and data boundaries

- Public visitors and Pending Members see only content explicitly marked and rendered Public.
- Approved Members may participate in spaces allowed by their account and membership permissions.
- HR access does not grant general community access or permission to view private Member discussions.
- Mentor / Instructor may participate and guide assigned learners but gains no content-management or assessment-authority rights by the title alone.
- Volunteer moderation is server-enforced by action and space; Admin scope is explicit; Community Admin retains global authority.
- Public APIs, search indexes, notifications and previews must not leak restricted discussion text, private group names, reporter identity or moderation notes.

## 5. Recommended acceptance criteria

1. Pending Members cannot create, answer, react or participate in protected spaces through UI or API.
2. Every question/discussion has a defined audience and lifecycle.
3. An accepted answer is clearly labelled as community-selected, not automatically verified.
4. Users can report unsafe, inaccurate or privacy-violating content.
5. Volunteer controls appear and execute only for granted actions in granted spaces.
6. Moderation actions record actor, reason, scope, affected content and timestamp.
7. Private groups and their contents are not exposed by direct URLs, search or notifications.
8. Sensitive data and secrets can be reported and hidden promptly under the approved process.
9. Content edits and moderation outcomes preserve traceability.
10. Contribution and reputation do not use raw post volume or unapproved scoring.

## 6. Open decisions and developer assessment

OPEN: whether Q&A is public-readable or signed-in-only by default; allowed reactions/comments; group creation and membership approval; group discovery; accepted-answer edit/reopen rules; moderation SLAs and appeals; reputation treatment; file/media attachments; retention and deletion; user blocking; external link previews; content export; abuse escalation and emergency procedures.

Developers should assess permission model, search/index leakage, abuse controls, moderation audit, notifications and high-volume discussion performance. No global recommendation engine or private direct-message system is approved by this RMP.

## 7. Change control

All requirements are recommendations and remain OPEN. Confirm visibility, group governance and moderation edge cases before implementation. This document does not establish that community features exist in production.
</content>
</page>