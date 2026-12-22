# RMP-18 — Community Q&A, Discussions & Groups

**Status:** PARTIALLY RESOLVED — community participation and moderation baseline owner-approved 23 December 2026; detailed group/safety rules, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** Questions, answers, discussions, groups/spaces, participation, moderation, content lifecycle and knowledge reuse.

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

## Product Owner decisions approved — 23 December 2026

The Product Owner approves the following community participation baseline, subject to the existing role, content and privacy governance:

1. **Participation and audience:** Only Approved Members may create questions, answers, discussions, react or participate in protected community spaces. Visitors and Pending Members may read only content explicitly designated and published as Public. Public visibility is an explicit content-level choice, not the default for every question or group.
2. **Audience enforcement:** Every question, discussion and group must declare its audience. Restricted-group membership is checked on every read/action. Private content, group identity, reporter details and moderation notes must not leak through direct URLs, public APIs, search indexes, notifications or previews.
3. **Accepted answers and edits:** The question owner may mark an answer as accepted. This is a community-selected resolution, not a platform guarantee of technical correctness. Preserve edit history and updated timestamps. A resolved/closed question may be reopened when material new information changes the issue or resolution.
4. **Reactions and reputation:** Use at most a simple helpful reaction for ordinary community feedback. Do not create a public popularity score, raw-post-volume reward or unapproved reputation/leaderboard system. RMP-11 remains the separate, approved qualifying-contribution model.
5. **Groups:** Group creation and administrative actions belong to Community Admin or an Admin with the exact active delegated grant. A group must state its purpose, audience and membership rule. It may be configured for eligible Approved-Member discovery/joining or for restricted invitation/approval. Joining a group never grants wider platform permissions.
6. **Moderation:** Apply the existing RMP-03/RMP-06 scope: Volunteers may hide/restore or lock/unlock only for individually granted actions in assigned spaces. Volunteers do not gain permanent deletion or account-sanction authority. Escalation and global authority remain with Community Admin. Appeals/reconsideration must be available; no moderation response-time SLA is promised by this decision.
7. **Attachments and external previews:** Do not enable arbitrary file/media attachments. Any future attachment feature requires a developer-validated safe allowlist, scanning, storage/access, size controls and RMP-10 retention design. Disable external link previews until their privacy/security leakage is assessed and approved.
8. **Direct messaging:** Member-to-Member direct messages and group chat are not included in this RMP baseline. RMP-23 continues to govern the Member-to-Community-Admin message route and notifications.
9. **Safety and lifecycle:** Preserve authorship and moderation traceability. Reporting routes must cover exposed secrets, unauthorised personal data, unsafe/inaccurate technical advice, harassment and rights complaints. Detailed retention follows RMP-10; safeguarding/emergency policy follows RMP-26.

**Remaining OPEN / technical work:** precise group membership/defaults and discovery behaviour; allowed threaded-comment details; block/mute policy; appeal review steps and escalation; emergency procedures; content export/retention implementation; safe attachment formats if later enabled; search/index authorization; report evidence access; and moderation audit/performance testing. Claude owns technical design and implementation; Developer validation follows handoff.
