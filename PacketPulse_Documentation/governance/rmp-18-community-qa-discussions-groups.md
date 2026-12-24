# RMP-18 — Community Q&A, Discussions & Groups

**Status:** PARTIALLY RESOLVED — community participation/moderation baseline approved 23 December 2026; group access and membership model additionally approved 24 December 2026; operational edge cases, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 24 December 2026  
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

Support topic-based discussions and groups/spaces for relevant technical communities. Every group declares its purpose, audience, accountable CA/Admin owner, membership mode, moderation scope, content types and applicable retention/archival treatment. Group creation and administration are restricted to Community Admin or a normal Admin with an exact active RMP-08 grant covering the relevant group actions and records; role titles alone do not create authority.

The Product Owner-approved membership modes and safe defaults are recorded in the 24 December 2026 decision below. Group directory visibility, membership state and content access are distinct controls. Private/restricted membership is checked server-side on every read and action; group-contained content can never be exposed more broadly than its parent group's access boundary. Joining a group never grants permissions outside that group or to another PacketPulse module.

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
- Approved Members may participate only in groups where they hold active membership under the group's configured mode. Approval state is checked on every access/action; stored membership cannot bypass account-state restrictions.
- A group's directory visibility, membership workflow and content access are separately evaluated. Group-contained content is capped by the parent group's access boundary and may be narrower, never broader. A group member sees only that group's permitted content, not other groups or platform modules by implication.
- Leaving or being removed from a group immediately ends future access to its member-only content, membership list and group-only functions. Historical contributions and moderation/audit records are preserved under the existing content lifecycle and RMP-10 retention rules; leaving does not automatically delete authored content.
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
11. A newly created group remains Draft and non-discoverable until an authorised CA/Admin has configured its purpose, audience, membership mode, owner and moderation scope, then explicitly publishes it.
12. Discoverable/open-join groups appear only to signed-in Approved Members; only Approved Members may join. A successful join activates membership only after server-side account-state and group-mode checks.
13. Approval-required groups may be listed to Approved Members, but group content stays hidden until a join request is approved by CA or an Admin with an exact active membership-management grant.
14. Invite-only groups do not appear in general group discovery. Only active members and specifically authorised CA/Admin managers see group details; a specifically invited Approved Member may see the minimum invitation details needed to accept or decline.
15. Group-contained content, membership lists and group metadata are never exposed to public visitors or Pending Members. A content item cannot override or widen its parent group's access boundary; public content must be published outside the restricted group under the existing explicit-public rules.
16. Leaving or removal immediately revokes group access but does not automatically delete historical authored contributions or required audit records.
17. Group membership grants no role, permission, access to another group, access to a separate module, or group-administration capability.

## 6. Open decisions and developer assessment

OPEN: exact threaded-comment/reply behaviours and edit/delete boundaries; membership-request/invitation state transitions and any expiry/reminder rules; rejoin rules after voluntary departure or removal; detailed group-manager action catalogue and any delegated record-scope granularity; group archival/closure and content disposition; appeal/reconsideration workflow details; block/mute policy; content export; report-evidence access; retention implementation and deletion propagation; safe attachment formats only if a future feature is separately approved; external-link preview assessment; abuse escalation and emergency procedures under RMP-26. The group access modes, safe draft default, role authority, visibility separation, membership access rules and leave/removal preservation policy are CONFIRMED on 24 December 2026.

Developers should assess permission model, search/index leakage, abuse controls, moderation audit, notifications and high-volume discussion performance. No global recommendation engine or private direct-message system is approved by this RMP.

## 7. Change control

This specification contains confirmed Product Owner policy and remaining OPEN technical/operational details. The dated decision records identify binding product policy; unapproved details remain OPEN. Claude owns technical design and implementation within confirmed scope. Developer validation follows completed handoff. This document does not establish that community features exist in production.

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


## Product Owner decisions approved — 24 December 2026: group visibility and membership model

**Status: CONFIRMED — initial group access model.** This decision extends, and does not replace, the previously approved 23 December 2026 community participation and moderation baseline.

### 1. Three group membership modes

1. **Discoverable — open join:** The group appears in the group directory for signed-in Approved Members. An Approved Member may join directly. Membership becomes active only after the server confirms current Approved status and the group's active/published state.
2. **Discoverable — approval required:** The group appears in the group directory for signed-in Approved Members. An Approved Member may submit a join request. The request does not grant access; membership becomes active only after Community Admin or an Admin with the exact active group-membership approval grant approves it. Until approval, the Member cannot read group content or member lists.
3. **Invite-only — not discoverable:** The group does not appear in general group discovery and its name/details are not exposed to non-members. Community Admin or an Admin with the exact active group-invitation grant may issue an invitation to a specifically identified Approved Member. The recipient sees only the minimum invitation information needed to accept or decline. Invitation or notification delivery does not grant access; the recipient must accept while still Approved.

### 2. Safe creation and publication defaults

- A newly created group starts as **Draft and non-discoverable**. It has no join flow, invitation flow or Member-visible content until an authorised manager completes the required group configuration and explicitly publishes it.
- Before publication, the group must have a clear purpose, audience, authorised CA/Admin owner, one of the three membership modes and an assigned moderation scope. Existing RMP-10/RMP-26 retention and safety rules remain applicable; this decision does not create a new retention period.
- A group is not public merely because it is discoverable to Approved Members. Public visitors and Pending Members do not receive a group directory or group membership access under this decision.

### 3. Authority and permission boundaries

- Group creation, publication, configuration, join-request decisions, invitation issue/revocation and group-member administration are actions for Community Admin or a normal Admin with the exact active RMP-08 grant for the relevant action and group/record scope.
- Admin role alone is insufficient. The selected RMP-06 permission category is not a blanket grant. Normal Admins cannot grant or change permissions, self-escalate or sub-delegate.
- Volunteer moderation remains limited to individually assigned actions and assigned spaces under RMP-03/RMP-06. Volunteer status alone does not grant group creation, membership approval, invitations or membership administration.
- Mentor / Instructor, HR and ordinary Member status do not grant group-administration authority. Group membership itself grants no platform role, broader permission, access to another group or access to another module.

### 4. Separate visibility, membership and content access

- **Directory visibility** determines whether an eligible Approved Member can discover the group listing. **Membership state** determines whether the Member belongs to the group. **Content access** determines which records the Member can read or act on. These checks are distinct and server-enforced.
- Group-contained content, member lists and group metadata are not visible to public visitors or Pending Members. Within a group, a content item may be narrower than the group's membership audience but must never be more widely visible than the parent group. A public-safe item intended for public access must be separately published outside the restricted group under the existing explicit-public content rules.
- Every read, list, search, preview, notification, API request and action must enforce current account status, active membership, item-level restrictions and the applicable role/action grant. Direct URLs and stale search/cache results cannot bypass these checks.
- Private group names/details must not leak through general search, public APIs, broad notifications or external previews. An invitation may expose only the minimum group information to its specifically addressed Approved Member.

### 5. Leaving, removal and account-state changes

- A Member may leave a group. Community Admin or an Admin with the exact active membership-management grant may remove a Member from a group.
- Leaving or removal immediately ends future access to the group's member-only content, membership list and group-only actions. The next request must be denied even if a stale page, browser tab, cached result or direct URL remains open.
- Leaving or removal does not automatically delete the Member's historical contributions. Preserve authorship, edit history and moderation/audit records according to the existing content lifecycle and RMP-10 retention/deletion rules. Any later content removal follows its own permission and moderation policy.
- Current Approved status is required for protected group participation. If account status ceases to be Approved, group access is denied regardless of any stored membership. This decision does not define a separate account-restoration or automatic rejoining rule.

### 6. Technical work and approval boundary

Claude must implement the approved modes and server-side checks without changing their policy meaning. Developer validates directory leakage, direct-ID/URL access, membership transitions, invitation authorization, account-state changes, cache/notification behaviour, leave/removal revocation and preservation of historical contributions.

**Still OPEN:** detailed membership/invitation state machine, invitation expiry/reminders, rejoin behavior, complete group-manager action list and record-scope model, group archival/closure/content disposition, threaded-comment details, block/mute, appeal workflow, retention implementation and test evidence. These details must not be inferred from the three approved modes.

RMP-18 remains PARTIALLY RESOLVED. This approval does not claim implementation or validation.
