# RMP-18 — Technical Q&A Forum

**Status:** PARTIALLY RESOLVED — forum-first direction, core Q&A interactions and access/moderation boundaries confirmed 24 December 2026; detailed interaction lifecycle, moderation operations, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 24 December 2026  
**Scope:** Structured technical questions, answers, comments, helpful voting, accepted answers, topic taxonomy, search/filter/discovery, moderation, content lifecycle and knowledge reuse. Native in-product social groups, group directory and group membership management are outside current product scope.

## 1. Purpose and product fit

Define PacketPulse's structured technical Q&A forum: Members raise technical questions, provide answers, comment for clarification, vote that a question/answer is helpful, and identify an accepted answer. The forum turns useful contributions into searchable, reusable technical knowledge rather than duplicating real-time WhatsApp group conversations already used by the community. Community participation must reward usefulness—not raw activity or engagement for its own sake. WhatsApp groups remain external community channels; PacketPulse does not create or manage equivalent native groups or automatically sync WhatsApp messages.

This specification does not introduce a new role or approve public access to protected community spaces.

## 2. Existing constraints

- Pending Members can read only content explicitly published as public. They cannot participate in protected community spaces. Protected participation requires Approved Member access.
- Existing roles remain unchanged. Community Admin controls global governance; Volunteers moderate only individually assigned actions in assigned spaces; Admins act only within explicit grants.
- Content contribution is separate from managed-content publication. RMP-08/RMP-06 govern managed assets such as Courses, Learning Resources and Blogs. Ordinary Q&A/discussion participation follows its own permissions.
- RMP-11 rewards helpful technical contribution only under its approved event model; raw post volume, clicks and time spent are excluded. Do not invent point values or public activity scores.
- Private personal data, candidate records, internal notes and restricted HR information must not be copied into public community content.

## 3. Confirmed forum functional baseline

### 3.1 Questions and answers

A question should capture title, problem/context, technical subject/tags, relevant technology/vendor/version, environment details where safe, steps attempted, expected versus actual result, sanitized logs/output, visibility, author, created/updated times and lifecycle status.

Support multiple answers and comments on both questions and answers. A comment is a short clarification/discussion contribution, not a substitute for a full answer. Use one comment level only: comments attach to a question or answer; comments do not nest/reply to other comments. The question owner may mark one answer as accepted. Acceptance is a resolution indicator independent of the question's Open/Closed lifecycle; an Open question can continue receiving answers and comments after an answer is accepted. Only one answer may be accepted at a time. While the question is Open, its owner may change or withdraw the accepted selection. Positive-only **Helpful** voting is available on questions and answers (not comments), with at most one active vote per Approved Member per item. Members may withdraw their own Helpful vote; there is no downvote/dislike score. A vote expresses usefulness, not correctness, endorsement, verified expertise or skill attainment. Authors may edit their own question, answer or comment while the parent question is Open; preserve edit history and an updated timestamp. Hard-delete/tombstone behaviour for published contributions remains OPEN under RMP-10/RMP-26. The detailed lifecycle and interaction rules are confirmed in the 24 December 2026 decision below.

Encourage sanitisation warnings for IP addresses, usernames, credentials, customer/employer names, public IPs where sensitive, and proprietary configuration. The product must not rely only on a warning; provide report/hide and moderator review.

### 3.2 Forum topics, categories and content organisation

Organise forum questions through the seven CONFIRMED RMP-17 learning domains as the initial top-level technical categories. Add relevant subtopics and approved canonical-skill tags as the detailed RMP-17 catalogue is finalised. Each question may also carry relevant technology/vendor/platform/version tags and a clear question status. Categories and tags classify forum content; they do not create groups, group membership, user roles or access grants. Forum filtering and discovery must enforce the underlying content visibility permission.

### 3.3 Forum content lifecycle and discovery

Use the confirmed question lifecycle: **Draft → Open → Closed → Archived**, with reopening from Closed to Open by the question owner unless a moderation lock or archive restriction applies. Draft is author-only and not indexed or notified. Open is published under its explicit audience and permits answers, comments and Helpful votes. Closed remains readable to its authorised audience but is read-only: no new answers, comments, votes or author edits. Archived is also read-only and preserves its original audience boundary; no automatic inactivity-based archival is approved. Archive authority, restoration and timing remain OPEN for permission/retention design. Resolution is a separate derived indicator: **Unanswered** (no published answers), **Answered** (one or more published answers, none accepted) or **Solved** (one accepted answer). Therefore a question may be both Open and Solved. Moderation states/actions (Under Review, Hidden, Locked, Restored/Unlocked) are independent overlays, not question lifecycle states. Preserve authorship and edit history. Deletion, hiding, locking, closing, archiving and account sanctions are separate actions with separate permissions.

Provide forum-local full-text search and filters for the seven learning domains, topic/approved skill tags, technology/vendor/platform/version, question status and date. Provide useful sort orders such as newest, recently active, unanswered and most helpful. Do not infer technical correctness from votes or accepted status. RMP-22 remains the cross-platform discovery workstream; RMP-18 must not select a global search index or recommendation algorithm.

### 3.4 Safety and moderation

Provide report reasons, user-facing confirmation, review queues, moderator reason codes, action history and escalation to Community Admin. Moderation should support hide/restore and lock/unlock only for the Volunteers explicitly granted those actions and spaces. Permanent deletion and Member-account sanctions remain outside Volunteer permission.

Apply anti-spam/rate limits, duplicate reporting safeguards, safe link/media handling and escalation for threats, harassment, exposed secrets or unauthorised personal information. Appeals/review of moderation actions must be available through a clearly defined process. Existing CA authority and cross-Volunteer reversal approval remain unchanged.

### 3.5 Knowledge quality

Encourage answers to include assumptions, relevant versions, reproducible steps, verification and source links. Mark answers as community-provided and time-sensitive where appropriate; do not imply that acceptance guarantees technical correctness. Provide a way to flag outdated or unsafe guidance and route it to review.

## 4. Access and data boundaries

- Public visitors and Pending Members may read only forum content explicitly classified and rendered Public. Public visibility is never inferred from a question's domain or tag.
- Only Approved Members may create questions, submit answers, comment, cast helpful votes or select an accepted answer in protected forum areas. Each request rechecks current account approval and content permissions server-side.
- A question or answer may be explicitly published as public only under the existing public-content controls. Public APIs, search, result snippets, metadata, notification payloads and caches must contain no protected content or private contributor/report details.
- HR approval does not grant general access to private Member forum discussions or raw assessment evidence. Mentor/Instructor participation remains within approved learner/session scope; the title alone grants no publication or moderation power.
- Volunteers moderate only individually assigned actions and spaces under RMP-03/RMP-06. Admins act only under exact RMP-08 module/action/record grants. Community Admin retains global governance authority.
- No Member-to-Member direct messaging, native group chat, group directory or group membership management is included in this forum scope. WhatsApp group activity remains external and is not automatically imported or synced.
- No arbitrary file attachments or unreviewed external link previews. Future attachment/preview support requires a separate approved safety, rights, malware, privacy and retention design.
- Public APIs, search indexes, notifications and previews must not leak restricted question/answer text, reporter identity, internal moderation notes or other protected data.

## 5. Recommended acceptance criteria

1. Pending Members cannot create, answer, react or participate in protected spaces through UI or API.
2. Every question/discussion has a defined audience and lifecycle.
3. An accepted answer is clearly labelled as community-selected, not automatically verified.
4. Users can report unsafe, inaccurate or privacy-violating content.
5. Volunteer controls appear and execute only for granted actions in granted spaces.
6. Moderation actions record actor, reason, scope, affected content and timestamp.
7. Protected forum questions/answers and reporter/moderation data are not exposed through direct URLs, search, filters, snippets, APIs, caches or notifications.
8. Sensitive data and secrets can be reported and hidden promptly under the approved process.
9. Content edits and moderation outcomes preserve traceability.
10. Helpful votes are positive-only, limited to one active vote per Approved Member per question or answer. There is no downvote/dislike score and no raw vote/post-volume popularity score.
11. The question owner may identify one answer as accepted. Acceptance is a user-selected resolution, not technical verification, certification or a guarantee of correctness.
12. Forum domain/category, tag, technology/vendor/version, status and date filters must enforce the content's access boundary. Filtering or search must not reveal restricted titles, counts, snippets or contributor details.
13. A question or answer can be public only through explicit public classification and the applicable publication controls; protected content remains protected across APIs, search, caches, notifications and direct URLs.
14. All contributions preserve authorship, version/edit history and moderation traceability under the applicable RMP-10/RMP-26 rules.

## 6. Open decisions and developer assessment

OPEN: published-content deletion/tombstone and withdrawal rules; treatment of accepted answers when their content is materially edited or removed; archive permission, restoration workflow and any eligibility/timing rule; detailed audience/publication authority for individual questions; category/subtopic/tag governance and canonical-skill tag availability; search/index implementation and ranking under RMP-22; report-evidence access; moderation queue operations, appeal/reconsideration and emergency escalation under RMP-26; content export; retention implementation/deletion propagation under RMP-10; attachment or link-preview policy (currently disabled); anti-spam/rate limits and anti-vote manipulation controls; notification catalogue/preferences for forum events; and performance/security validation. The lifecycle states, derived resolution indicator, single-level comments, author edit boundary, owner-controlled closure/reopening, accepted-answer behaviour and reversible Helpful vote are CONFIRMED on 24 December 2026.

Developers should assess permission model, search/index leakage, abuse controls, moderation audit, notifications and high-volume discussion performance. No global recommendation engine or private direct-message system is approved by this RMP.

## 7. Change control

This specification contains confirmed Product Owner policy and remaining OPEN technical/operational details. The latest dated Product Owner decision in this file supersedes the earlier native-group membership model for current product scope; the older group-mode approval is retained only as historical audit context and is not an implementation requirement. Claude owns technical design and implementation within confirmed forum scope. Developer validation follows completed handoff. This document does not establish that forum features exist in production.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves the following community participation baseline, subject to the existing role, content and privacy governance:

1. **Participation and audience:** Only Approved Members may create questions, answers, discussions, react or participate in protected community spaces. Visitors and Pending Members may read only content explicitly designated and published as Public. Public visibility is an explicit content-level choice, not the default for every question or group.
2. **Audience enforcement:** Every question, answer and comment has an explicit visibility/audience boundary. Access is checked on every read/action. Protected question/answer content, reporter details and moderation notes must not leak through direct URLs, public APIs, search indexes, notifications or previews.
3. **Accepted answers and edits:** The question owner may mark an answer as accepted. This is a community-selected resolution, not a platform guarantee of technical correctness. Preserve edit history and updated timestamps. A resolved/closed question may be reopened when material new information changes the issue or resolution.
4. **Reactions and reputation:** Use at most a simple helpful reaction for ordinary community feedback. Do not create a public popularity score, raw-post-volume reward or unapproved reputation/leaderboard system. RMP-11 remains the separate, approved qualifying-contribution model.
5. **Forum moderation and administration:** Forum content moderation follows RMP-03/RMP-06 and RMP-08. Community Admin retains global governance; Volunteers may moderate only individually assigned actions in assigned spaces; Admins act only within exact active module/action/record grants. No native group creation, membership or group-administration actions are in current product scope.
6. **Moderation:** Apply the existing RMP-03/RMP-06 scope: Volunteers may hide/restore or lock/unlock only for individually granted actions in assigned spaces. Volunteers do not gain permanent deletion or account-sanction authority. Escalation and global authority remain with Community Admin. Appeals/reconsideration must be available; no moderation response-time SLA is promised by this decision.
7. **Attachments and external previews:** Do not enable arbitrary file/media attachments. Any future attachment feature requires a developer-validated safe allowlist, scanning, storage/access, size controls and RMP-10 retention design. Disable external link previews until their privacy/security leakage is assessed and approved.
8. **Direct messaging:** Member-to-Member direct messages and group chat are not included in this RMP baseline. RMP-23 continues to govern the Member-to-Community-Admin message route and notifications.
9. **Safety and lifecycle:** Preserve authorship and moderation traceability. Reporting routes must cover exposed secrets, unauthorised personal data, unsafe/inaccurate technical advice, harassment and rights complaints. Detailed retention follows RMP-10; safeguarding/emergency policy follows RMP-26.

**Remaining OPEN / technical work:** exact comment/reply nesting and notification behaviour; question/answer edit and deletion boundaries; accepted-answer change/reopen/close transitions; vote withdrawal/change and anti-abuse; question lifecycle state machine; category/tag governance; search/index implementation and ranking; block/mute; appeal/reconsideration and emergency escalation under RMP-26; content export/retention; report evidence; attachment/link-preview policy if later considered; and moderation audit/performance testing. Claude owns forum technical design and implementation; Developer validation follows handoff.


## Historical Product Owner decision — 24 December 2026: group visibility and membership model (SUPERSEDED)

**Historical status: SUPERSEDED for current product scope by the later Product Owner forum-first decision dated 24 December 2026.** Preserve this record for audit only. The three native in-product group modes below must not be implemented unless the Product Owner separately reopens that scope. This decision extends, and does not replace, the previously approved 23 December 2026 community participation and moderation baseline.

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


## Product Owner decision approved — 24 December 2026: forum-first community model (supersedes native groups)

**Status: CONFIRMED — current product direction.** The Product Owner approved PacketPulse as a structured technical Q&A forum rather than a native WhatsApp-style group platform. The 24 December 2026 three-group-mode decision above is explicitly SUPERSEDED for current scope and retained as historical audit context only.

### 1. Product scope

- PacketPulse provides a technical forum where Approved Members can raise questions, provide answers, comment for clarification, cast helpful votes and identify an accepted answer.
- The forum is organised by technical domain/category, topic/skill tags when approved, technology/vendor/platform/version metadata and question status. Users can search, filter and sort to find relevant existing knowledge before posting.
- The seven CONFIRMED RMP-17 learning domains are the initial top-level technical forum categories. RMP-17 individual candidate skills and detailed catalogue remain unapproved; skill filters/tags must use only approved canonical skills once available. Do not silently substitute the RMP-07 recruitment taxonomy or the separate Resource Library taxonomy.
- WhatsApp groups already used by the community remain external communication channels. PacketPulse does not create/manage equivalent native groups, group directories, membership modes, group chats or automatic WhatsApp message synchronization under current scope. This decision does not select a WhatsApp integration.

### 2. Confirmed core interactions

- **Questions and answers:** Approved Members can create technical questions and submit answers. Questions should capture a clear title, problem/context, relevant technical domain/tags, technology/vendor/version where applicable, expected versus actual result, troubleshooting already attempted and safely sanitised supporting text/output.
- **Comments:** Approved Members can comment on questions and answers to clarify, discuss or improve the technical explanation. Exact threading depth, edit windows, deletion/tombstone and notification rules remain OPEN.
- **Helpful voting:** Use a positive-only **Helpful** vote on questions and answers, with at most one active vote per Approved Member per item. No downvote/dislike score. A vote indicates perceived usefulness, not correctness, endorsement, verified expertise or skill attainment. Vote changes/withdrawal and anti-manipulation details remain OPEN.
- **Accepted answer:** The question owner may mark one answer as the accepted solution. This is the owner's selected resolution, not a PacketPulse guarantee, independent verification or formal skill credential. Reopening or changing the accepted answer remains OPEN.
- **Search, filters and sort:** Provide forum-local search and filters for the seven learning domains, relevant topic/approved skill tags, technology/vendor/platform/version, question status and date. Provide useful sort orders such as newest, recently active, unanswered and most helpful. Search results and counts must obey the same access controls as the underlying records.

### 3. Access, privacy and safety boundaries retained

- Public visitors and Pending Members may read only content explicitly classified and rendered Public. Only Approved Members may ask, answer, comment or vote in protected forum areas.
- Existing explicit-public publication, server-side authorization, privacy, moderation, anti-abuse and RMP-10/RMP-26 retention/safeguarding rules remain unchanged.
- No Member-to-Member direct messages, native group chat, arbitrary file attachments or unreviewed external link previews are added.
- Volunteer moderation remains individually scoped under RMP-03/RMP-06. Admin moderation/publication actions require exact RMP-08 grants. HR access does not grant general access to private Member discussions.
- Helpful votes, answer acceptance and raw post counts do not create new RMP-11 scoring categories or verified-skill claims. Existing RMP-11 qualifying-event catalogue and weights remain unchanged; no double counting.
- Contributions retain authorship and edit/moderation traceability subject to approved retention/deletion rules. Public/private boundaries apply to APIs, search, filters, snippets, caches, notifications and direct URLs.

### 4. Historical group approval and implementation boundary

- The previously approved Discoverable/open-join, Discoverable/approval-required and Invite-only/not-discoverable native group modes are SUPERSEDED for current product scope. Do not build group directory, group creation, join requests, group invitations, membership administration or group-contained content access based on that historical decision.
- The previously approved safeguards remain relevant where they are general access/safety controls: Approved-Member participation, explicit public classification, exact RMP-08 grants, scoped Volunteer moderation, server-side authorization, non-leakage and preservation of authored history.
- No WhatsApp import/sync, native group migration or automated cross-posting is implied. Any future integration or revival of native groups requires a separate Product Owner scope decision.

### 5. Remaining OPEN details

Comment/reply threading and notifications; question/answer edit and deletion boundaries; accepted-answer changes and question reopen/close workflow; vote withdrawal/change and abuse controls; detailed category/tag administration; canonical-skill integration after RMP-17 approval; moderation/report queues, appeals and emergency escalation; search implementation/ranking under RMP-22; content export; retention implementation; and detailed technical design/validation remain OPEN.

Claude owns technical design and implementation within this confirmed forum scope. The Developer independently reviews/validates the completed implementation and reports directly to the Product Owner. This is a product-scope decision and does not claim implementation.

RMP-18 remains PARTIALLY RESOLVED.


## Product Owner decisions approved — 24 December 2026: question lifecycle and interaction rules

**Status: CONFIRMED — core forum lifecycle.** These rules extend the forum-first decision above. They do not re-open or revive the superseded native-group model.

### 1. Question lifecycle

| State | Meaning and permitted behaviour |
|---|---|
| **Draft** | Not published. Visible only to its author and authorised moderation/operations personnel. It is not searchable, indexed for other Members, or included in notifications. No answers, comments or Helpful votes. |
| **Open** | Published under its explicit audience. Approved Members with access may answer, comment and cast Helpful votes. The question owner may edit the question, manage its accepted answer and close it. |
| **Closed** | Remains readable to its authorised audience and retains its answers, comments, votes and history. It is read-only: no new answers, comments, Helpful votes or author edits. The question owner may reopen it unless an independent moderation lock or archive restriction prevents that action. |
| **Archived** | Read-only historical record; preserves its original audience/access boundary and contribution history. It is not automatically archived merely because of inactivity. Archive authority, restoration and eligibility/timing rules remain OPEN. |

Normal owner-controlled transitions are Draft → Open (publish), Open → Closed (owner closes), and Closed → Open (owner reopens). Archive is a separate authorised operation; who may archive/restore and when remains OPEN pending permission and retention design. Closing a question is not the same as hiding, deleting or archiving it.

### 2. Resolution indicator is separate from lifecycle

- **Unanswered:** no published answers.
- **Answered:** one or more published answers exist, but none is accepted.
- **Solved:** one answer is marked accepted by the question owner.

These are derived resolution indicators, not separate lifecycle states. An Open question can be Answered or Solved and may continue receiving contributions. Acceptance does not automatically close or lock a question.

### 3. Answers and accepted solution

- Approved Members may submit multiple answers while the question is Open and their account/content permissions remain valid.
- Only the question owner may mark an answer as accepted. There is at most one accepted answer at a time.
- While the question is Open, its owner may change or withdraw the accepted selection. If the question is Closed, the owner must reopen it before changing the selection.
- Acceptance records the owner's selected resolution; it is not a technical correctness guarantee, independent review, verified skill, assessment result or credential.

### 4. Comments

- Approved Members may comment on a question or an answer while the parent question is Open.
- Comments are for clarification, follow-up context and discussion. A complete technical solution belongs in a separate answer.
- Use a single comment level. Comments attach directly to a question or answer; comment-on-comment replies/nested comment threads are not supported in the approved model.
- Comments are not independently Helpful-voted. Helpful voting applies only to questions and answers.

### 5. Editing and history

- An author may edit their own question, answer or comment while the parent question is Open. Users cannot edit another Member's contribution through ordinary participation permissions.
- Preserve authorship, edit history/version traceability and an updated timestamp. Public/private access rules apply to every revision and revision-history view.
- Closed or Archived questions do not permit ordinary author edits. A correction requires the question to be reopened by its owner or an authorised moderation/operations action within scope.
- Published-content hard deletion, author withdrawal, tombstone wording and accepted-answer treatment after a material edit/removal remain OPEN under RMP-10/RMP-26. Closing a question must never be used as a substitute for a deletion/privacy request.

### 6. Helpful votes

- An Approved Member may have at most one active positive **Helpful** vote on each question and each answer.
- The Member may withdraw their own Helpful vote. No downvote/dislike option or negative score is provided.
- Helpful votes cannot be cast on comments. A closed or archived question and its answers are read-only, so no new votes are accepted there.
- Voting is idempotent per Member/item and must not produce duplicate active votes. Further anti-manipulation/rate-limit controls remain for technical design.
- Helpful vote counts do not establish correctness or skill and do not create new RMP-11 scoring categories or duplicate qualifying activity.

### 7. Moderation is a separate overlay

- Under Review, Hidden, Locked, Restored and Unlocked are moderation states/actions, not question lifecycle states.
- Existing RMP-03/RMP-06 rules remain: Volunteers may hide/restore or lock/unlock only for individually granted actions in assigned spaces. Admins need exact active grants; Community Admin retains global governance.
- A moderation lock cannot be overridden by the question owner reopening the question. Only an authorised moderator/CA with the appropriate grant can remove that lock. Hiding does not erase authorship or retention obligations.

### 8. Still OPEN

Published contribution deletion/withdrawal/tombstones; archive authority/restoration/eligibility; material edits to accepted answers; exact public-publication authority for questions; detailed category/tag administration; forum notification catalogue; moderation queue and appeals; retention/export; anti-vote manipulation limits; and technical implementation/validation remain OPEN.

Claude owns technical design and implementation of the confirmed rules. The Developer independently validates the implementation and reports directly to the Product Owner. RMP-18 remains PARTIALLY RESOLVED; this decision does not claim implementation.
