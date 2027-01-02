# RMP-18 — Technical Q&A Forum

**Status:** PARTIALLY RESOLVED — forum-first direction, Q&A lifecycle/interactions, reporting/moderation, content withdrawal/removal/archival, CA-subject complaint assignment, no-automatic-stay/interim-relief rule, independent reviewer pool, two-of-three pool appointment/revalidation, authoritative finding/advisory sanction split, two-founder CA-consequence fallback and 48-hour initial-CA response rule confirmed 24 December 2026–2 January 2027; 8-day report decision, 12-day appeal decision and 7-day appeal filing rules confirmed 31 December 2026; insufficient-founder-quorum safeguards, reviewer-pool member removal/term, case assignment/selection, all-reviewers-unavailable fallback, individual-content/report-evidence retention mapping, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 31 December 2026  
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

Support multiple answers and comments on both questions and answers. A comment is a short clarification/discussion contribution, not a substitute for a full answer. Use one comment level only: comments attach to a question or answer; comments do not nest/reply to other comments. The question owner may mark one answer as accepted. Acceptance is a resolution indicator independent of the question's Open/Closed lifecycle; an Open question can continue receiving answers and comments after an answer is accepted. Only one answer may be accepted at a time. While the question is Open, its owner may change or withdraw the accepted selection. Positive-only **Helpful** voting is available on questions and answers (not comments), with at most one active vote per Approved Member per item. Members may withdraw their own Helpful vote; there is no downvote/dislike score. A vote expresses usefulness, not correctness, endorsement, verified expertise or skill attainment. Authors may edit their own question, answer or comment while the parent question is Open; preserve edit history and an updated timestamp. Physical purge timing, retention and backup/index/cache propagation for published contributions remain OPEN under RMP-10/RMP-26. Visible treatment after approved removal is CONFIRMED: no placeholder, tombstone, empty card or visible stub. The detailed lifecycle and interaction rules are confirmed in the 24 December 2026 decision below.

Encourage sanitisation warnings for IP addresses, usernames, credentials, customer/employer names, public IPs where sensitive, and proprietary configuration. The product must not rely only on a warning; provide report/hide and moderator review.

### 3.2 Forum topics, categories and content organisation

Organise forum questions through the seven CONFIRMED RMP-17 learning domains as the initial top-level technical categories. Add relevant subtopics and approved canonical-skill tags as the detailed RMP-17 catalogue is finalised. Each question may also carry relevant technology/vendor/platform/version tags and a clear question status. Categories and tags classify forum content; they do not create groups, group membership, user roles or access grants. Forum filtering and discovery must enforce the underlying content visibility permission.

### 3.3 Forum content lifecycle and discovery

Use the confirmed question lifecycle: **Draft → Open → Closed → Archived**, with reopening from Closed to Open by the question owner unless a moderation lock or archive restriction applies. Draft is author-only and not indexed or notified. Open is published under its explicit audience and permits answers, comments and Helpful votes. Closed remains readable to its authorised audience but is read-only: no new answers, comments, votes or author edits. Archived is also read-only and preserves its original audience boundary; no automatic inactivity-based archival is approved. Archive authority, restoration and timing remain OPEN for permission/retention design. Resolution is a separate derived indicator: **Unanswered** (no published answers), **Answered** (one or more published answers, none accepted) or **Solved** (one accepted answer). Therefore a question may be both Open and Solved. Moderation states/actions (Under Review, Hidden, Locked, Restored/Unlocked) are independent overlays, not question lifecycle states. Preserve authorship and edit history. Deletion, hiding, locking, closing, archiving and account sanctions are separate actions with separate permissions.

Provide forum-local full-text search and filters for the seven learning domains, topic/approved skill tags, technology/vendor/platform/version, question status and date. Provide useful sort orders such as newest, recently active, unanswered and most helpful. Do not infer technical correctness from votes or accepted status. RMP-22 remains the cross-platform discovery workstream; RMP-18 must not select a global search index or recommendation algorithm.

### 3.4 Reporting, moderation, appeals and safeguarding

**Reporting access and intake**

- Reporting is a safety function, not a forum contribution. Any signed-in account (including a Pending Member) may report an item it is already authorised to view. A Pending Member may report only explicitly Public content. An unauthenticated visitor must sign in before submitting an in-product report; this does not grant access to protected content or permission to participate.
- Reports may be raised against a question, answer, comment or a specific conduct concern linked to a forum interaction. The target record is attached automatically; do not require the reporter to copy or re-publish the content.
- A report requires one reason category and may include a short explanation. Categories: harassment/threats/discriminatory conduct; personal information/doxxing/confidential information or exposed credentials/secrets; unsafe, malicious or materially misleading technical guidance; spam/scam/impersonation/repeated abuse; copyright/licence/attribution concern; materially outdated or harmful guidance; and Other.
- Do not provide arbitrary report attachments or unreviewed external previews. The reporter must not paste a password, API key, private key, access token or other secret into the report description. The system records the target reference and only the minimum necessary context for review.
- A submission creates a private report record and gives the reporter an acknowledgement. Reports, reporter identity, descriptions, evidence, reviewer notes and decisions are not public and are not visible to the reported author. Duplicate reports may be grouped against the same target, but each report remains attributable/auditable; report volume alone must not determine whether content is hidden or a Member is sanctioned.

**Triage and case handling**

- Report lifecycle: **New → In Triage → In Review → Decision Recorded → Closed**. A case may enter **Escalated to CA** from any pre-closure state when a CA decision or urgent governance action is required. Record assignee, status, priority, decision, reason and timestamps.
- Use two triage priorities: **Urgent** for credible threats/immediate safety risk, exposed credentials/secrets, doxxing or sensitive personal-data exposure, active account compromise, malware/abusive technical activity, repeated serious abuse or a report involving a Volunteer/Admin; **Standard** for other reports. Priority controls queue ordering only; it is not a response-time commitment.
- Reviewers assess the target content and context. A report does not automatically hide, lock, delete or sanction. Do not use report count or Helpful votes as an enforcement threshold.
- Record a reasoned disposition: no action; content guidance/correction requested; recoverable hide; discussion lock; restore/unlock; refer/escalate to CA; or another action explicitly permitted by the reviewer's grant. Keep the report decision separate from the target content's lifecycle and moderation overlay.

**Authority and containment**

- Community Admin retains global moderation and escalation authority. A Volunteer may review reports and may hide/restore content or lock/unlock discussions only where the CA has individually granted that exact action for the assigned forum space. Every hide requires a reason; hidden content remains recoverable. Volunteers cannot permanently delete content or suspend, deactivate or otherwise sanction Member accounts.
- Normal Admins may review or act only under an exact active RMP-08 module/action/record grant. Admin role alone is not permission. HR and Mentor/Instructor roles do not confer general moderation authority.
- A Volunteer must escalate serious incidents—including threats, harassment, repeated abuse, privacy violations, account compromise and disputes involving a Volunteer—to a CA. A Volunteer cannot reverse or modify another Volunteer's moderation action without CA approval. Record the original action, challenge, CA decision, reason, approver and timestamps.
- Urgent reports involving exposed credentials/secrets, doxxing, credible threats or active compromise must be escalated to a CA promptly. An authorised reviewer may apply a recoverable hide or discussion lock as immediate containment within their granted scope, then escalate; do not wait for a full investigation before containing an ongoing exposure. Do not permanently delete evidence or impose account sanctions through Volunteer permissions. Where a credential is exposed, show the reporter/affected Member a concise instruction to revoke or rotate it with the issuing service; never repeat the secret in a notification.
- A report about the reviewer must be reassigned/escalated so the subject does not review or close their own case. A report involving a Volunteer goes to the CA. For a report involving a CA, assign another available, active, non-conflicted CA; the subject CA recuses from assignment, restricted evidence access, review, direction, decision and appeal. This case-specific route among existing CAs was confirmed by the Product Owner on 30 December 2026. If every other active CA is conflicted or unavailable, keep the case Escalated to CA without assigning it to the subject CA; this exceptional fallback remains OPEN.

**Appeals and reconsideration**

- A Member directly affected by a moderation action may submit one formal appeal per moderation decision, linked to the original report/action, within **7 calendar days (7 × 24 hours)**. The filing window starts at the server-recorded timestamp when the decision notice is available in the canonical in-app Notification Centre **and** the secure appeal-only route is available to that Member. Store and calculate the clock in UTC; the deadline is inclusive through the exact due timestamp. Merely sending an email or generating an inaccessible notice does not start the clock.
- A restriction or suspension must not remove the affected Member's ability to appeal. Provide a secure, authenticated appeal-only route that does not restore broader community access. If that route is unavailable because of a verified platform fault, do not let the filing window expire during the unavailable period; extend the deadline by the verified outage duration or accept the appeal as timely.
- A late formal appeal may be accepted by a CA for a reasonable, documented exceptional ground (for example, platform/access failure, failure of notice availability, or another circumstance that materially prevented timely filing). Record the ground, decision-maker, timestamp and reason. Do not require unnecessary sensitive evidence. Late acceptance does not change the **12-calendar-day (12 × 24 hours)** appeal-decision target, measured from the server-recorded appeal submission timestamp.
- Permitted appeal grounds include factual error, relevant evidence not considered, misapplication of policy, disproportionate action, procedural error or material new evidence. The submission form should collect only the necessary explanation and references to existing records; arbitrary file attachments remain disabled.
- The original reporter is not automatically a party to another Member's sanction. The reporter may request reconsideration of the report outcome when they provide material new information, using the privacy-safe route and status notice; this is separate from the affected Member's formal appeal and does not disclose private information or internal sanctions.
- One formal appeal is permitted per moderation decision. A further reconsideration of that same decision requires materially new evidence or exceptional circumstances and CA approval with a recorded reason.
- Filing an appeal does **not** automatically suspend, pause, reverse or reduce the underlying moderation action. The action and its restrictions remain in force while the appeal is reviewed unless an authorised, non-conflicted CA expressly grants temporary interim relief or the appeal outcome changes the action.
- A non-conflicted CA with the required authority who did not make the challenged decision may grant temporary interim relief only after an independent, documented risk assessment. Consider whether the original action may be incorrect or disproportionate and whether the proposed change creates any material safety, security or community risk. Record evidence, risk assessment, rationale, scope, decision-maker, effective time, duration/review point, affected access/content, notification and audit. Use the narrowest practical, reversible and time-bounded adjustment. Interim relief does not decide the appeal or pause the 12-day appeal-decision clock.
- Urgent safety/security containment remains active unless an authorised, non-conflicted CA explicitly changes it after reassessing the current risk. Filing an appeal alone never restores hidden content, unlocks a discussion or reinstates a restricted/suspended account.
- Appeal lifecycle: **Submitted → In Review → Decision Recorded → Closed**. The appeal is a separate auditable record linked to the original report and moderation decision.
- A Volunteer cannot decide an appeal against their own action. CA reviews appeals and resolves Volunteer-to-Volunteer conflicts. Where a normal Admin has a relevant grant, that grant does not remove CA authority over serious incidents or the mandatory cross-Volunteer approval rule.
- Notify the affected author of an action with the action type, concise reason category and available appeal route, without disclosing reporter identity, private evidence or internal notes. Notify the reporter of receipt and a suitably limited status/closure update; do not reveal personal data, account sanctions or confidential case details.

**Evidence, privacy and operational boundaries**

- Reporter identity, contact details, submitted narrative, evidence and internal moderation notes are restricted data. Volunteers see only the target/context and report information necessary for their assigned review; reporter identity is hidden from the reported user and is not exposed to Volunteers by default. CA and explicitly authorised reviewers receive only the detail required for the case.
- Keep a tamper-evident audit trail for report creation, access, assignment, status changes, evidence views, moderation actions, CA approvals, appeals and final outcomes. Capture actor, action, target, scope, reason, timestamp and result. Do not put report descriptions, secrets, reporter identity or internal notes into public search, analytics, general notifications or unrelated logs.
- Use the canonical in-app Notification Centre for report acknowledgements and workflow updates under RMP-23. Notification content must be minimal and privacy-safe. Do not introduce WhatsApp/SMS/push or new external providers for moderation reports without separate approval.
- Evidence preservation, export, deletion, backup propagation and retention remain governed by RMP-10 and any specific applicable legal requirement. This decision creates no new retention period, legal reporting deadline or response SLA. The separate Grievance, Reporting, Content Removal & Appeals Procedure v0.2 is an internal draft marked NOT EFFECTIVE / NOT FOR PUBLICATION; do not implement or publish its proposed legal deadlines or contact placeholders from this RMP.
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

The Product Owner-approved independent-reviewer fallback direction is CONFIRMED on 31 December 2026: a pre-approved pool of at least two independent reviewers, with temporary case-specific authority/access and no permanent PacketPulse role, is used when no other active CA is eligible. The two-founder CA-consequence fallback and the 48-hour initial-CA response window are CONFIRMED by the Product Owner decisions dated 2 January 2027. The following details remain OPEN for explicit governance approval: reviewer-pool member removal authority and appointment term/revalidation cadence; reviewer selection/assignment; decision-response target for the two-founder queue after fallback activation; safeguards if fewer than two non-conflicted founders are available; and the fallback if the entire reviewer pool is conflicted/unavailable. Technical implementation/validation of the confirmed no-automatic-stay and CA-granted interim-relief policy; report-evidence preservation, retention/deletion/export and backup mapping under RMP-10; detailed security/incident runbook and any external reporting obligation under applicable law; detailed COC queue and assignment UX under RMP-24; additional reviewer conflict-of-interest edge cases beyond the confirmed recusal rule; anti-abuse/rate limits and duplicate report handling implementation; notification event catalogue/preferences under RMP-23; operational readiness/CA coverage validation before publicly advertising the targets; and implementation/security validation. The report reasons, report and appeal state flows, urgency classification, authority boundaries, privacy restrictions, audit events, urgent containment, CA-subject complaint routing, 8-day report decision target, 12-day appeal decision target and 7-day appeal filing window are CONFIRMED by the dated Product Owner decisions in this specification. The earlier 24 December no-SLA position is historical and superseded.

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
6. **Moderation:** Apply the existing RMP-03/RMP-06 scope: Volunteers may hide/restore or lock/unlock only for individually granted actions in assigned spaces. Volunteers do not gain permanent deletion or account-sanction authority. Escalation and global authority remain with Community Admin. Appeals/reconsideration must be available. This 23 December baseline did not establish response-time targets; see the Product Owner-approved report/appeal decision dated 31 December 2026 below.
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
- **Comments:** Approved Members can comment on questions and answers to clarify, discuss or improve the technical explanation. Exact threading depth, edit windows, deletion/purge and notification rules remain OPEN.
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
- Published-content physical purge timing, individual-content retention and implementation of the confirmed author-withdrawal/accepted-answer rules remain subject to RMP-10/RMP-26 technical mapping. No visible placeholder or tombstone is displayed. Closing a question must never be used as a substitute for a deletion/privacy request.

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

### 8. Still OPEN / implementation and governance mapping

Content withdrawal/removal/archival policy and no-placeholder presentation are CONFIRMED by the Product Owner on 25 December 2026. Remaining OPEN: exact content/media/index/cache/report-evidence retention mapping and any RMP-10 schedule adjustment; legal/controller review of contribution retention and Former Member attribution; detailed removal/archive UX and queue workflow; exact RMP-08 grant configuration; exact public-publication authority for questions; category/tag governance; notification catalogue; anti-vote manipulation controls; CA-conflict fallback; operational deadlines (no SLA approved); and implementation/security validation.

Claude owns technical design and implementation of the confirmed rules. The Developer independently validates the implementation and reports directly to the Product Owner. RMP-18 remains PARTIALLY RESOLVED; this decision does not claim implementation.


## Product Owner decisions approved — 24 December 2026: forum reporting, moderation and appeals workflow

**Status: CONFIRMED — RMP-18 reporting and moderation baseline.** This decision is subject to the existing RMP-03 Volunteer authority, exact RMP-08 Admin grants, RMP-10 data governance, RMP-23 notification rules and RMP-26 privacy/safeguarding controls.

### 1. Reporting

- Any signed-in account may report content it is authorised to view. Pending Members may report only explicitly Public items. Unauthenticated visitors must sign in to submit an in-product report. Reporting does not grant access to protected content or normal forum participation rights.
- Reports target a question, answer, comment or conduct concern linked to a forum interaction. Capture the target record automatically; require a reason category and allow an optional short explanation.
- Approved report categories: harassment/threats/discriminatory conduct; personal information/doxxing/confidential information/exposed credentials or secrets; unsafe, malicious or materially misleading technical guidance; spam/scam/impersonation/repeated abuse; copyright/licence/attribution concern; materially outdated or harmful guidance; Other.
- No arbitrary report attachments or unreviewed link previews. Do not ask reporters to paste secrets or re-publish content. Record only the minimum necessary target reference and review context.
- Reports, reporter identity, narratives, evidence and internal notes are private. Reporter identity is never shown to the reported user and is hidden from Volunteers by default. A report acknowledgement is provided; report count alone cannot cause automatic hiding or sanctions.

### 2. Report lifecycle and triage

- Report states: **New → In Triage → In Review → Decision Recorded → Closed**. **Escalated to CA** may be entered from any pre-closure state. Record assignee, priority, status, decision, reason and timestamps.
- **Urgent** priority covers credible threats/immediate safety risk, exposed credentials/secrets, doxxing/sensitive personal-data exposure, active account compromise, malware/abusive technical activity, repeated serious abuse and reports involving a Volunteer/Admin. Other reports are **Standard**. Priority is queue ordering only, not an SLA.
- Report submission alone does not automatically hide/lock/delete content or sanction an account. Review context and apply a reasoned decision. Report count and Helpful votes are not enforcement thresholds.
- Decision outcomes include no action; correction/guidance requested; recoverable hide; discussion lock; restore/unlock; CA escalation; or another action explicitly granted to the reviewer.

### 3. Moderation authority and urgent containment

- Community Admin retains global moderation and escalation. Volunteers may review reports and perform only the individually granted hide/restore or lock/unlock actions within assigned spaces. Hiding requires a reason; hidden content remains recoverable. Volunteers cannot permanently delete content or sanction Member accounts.
- Admins require exact active RMP-08 action and record-scope grants. HR and Mentor/Instructor roles do not inherit moderation authority.
- Serious incidents must be escalated to a CA. A Volunteer may apply a recoverable hide or lock for immediate containment only when that exact action is granted, then escalate promptly. A credential-exposure case should advise the affected person to revoke/rotate the credential with the issuing service; the secret must not be repeated in notifications.
- No Volunteer may reverse another Volunteer's action without CA approval. A reviewer must not review or close a report about themselves. Reports involving Volunteers go to a CA. Reports involving a CA go to a different non-conflicted CA where available; the no-independent-CA fallback remains OPEN.

### 4. Appeals and privacy-safe notifications

- A person directly affected by a moderation action may appeal/reconsider it. A reporter may request reconsideration with material new information. Appeals are separate records linked to the original report/action.
- Appeal states: **Submitted → In Review → Decision Recorded → Closed**. Volunteers cannot decide appeals against their own action. CA handles appeals and Volunteer conflicts.
- Notify an affected author of the action, concise reason category and appeal route without disclosing reporter identity, private evidence or internal notes. Give reporters an acknowledgement and a limited status/closure update without disclosing another person's private details or sanctions.
- Use in-app notifications under RMP-23. No unapproved messaging channel, public report status or sensitive notification preview.

### 5. Audit, evidence and non-SLA boundary

- Audit report creation/access, assignment, status, evidence access, moderation action, CA approval, appeal and outcome with actor, target, scope, reason, timestamp and result.
- Reporter identity/evidence/internal notes stay restricted. Volunteers receive only the minimum context necessary for their assigned review. Search, analytics, notifications and ordinary logs must not expose report details or secrets.
- RMP-10 governs evidence retention, deletion, export and backup treatment. This approval defines no new retention period or legal deadline. At the time, it did not set a moderation response SLA; report/appeal resolution targets were subsequently approved on 31 December 2026 in the later decision below. The Grievance, Reporting, Content Removal & Appeals Procedure v0.2 remains an internal draft marked NOT EFFECTIVE / NOT FOR PUBLICATION; its proposed deadlines and contact placeholders are not product requirements.

### 6. Remaining OPEN

Independent review route for a report involving a CA when no other non-conflicted CA is available; exact report/appeal deadlines and any staffed response SLA; RMP-10 evidence retention/deletion/export mapping; detailed incident runbook and any applicable external reporting duty; COC queue/assignment UX under RMP-24; further conflict-of-interest edge cases; implementation of rate limits/duplicate handling/notifications; and technical/security validation.

Claude owns technical design and implementation within this confirmed scope. The Developer independently validates the completed implementation and reports directly to the Product Owner. RMP-18 remains PARTIALLY RESOLVED; this approval does not claim implementation or validation.


## Product Owner decision approved — 25 December 2026: forum content withdrawal, removal, archival and retention

**Status: CONFIRMED — Product Owner approval.** The Product Owner approved the eight recommendations and the dependency/retention clarifications below. This decision extends RMP-18 only. It does not amend, replace or reinterpret the existing RMP-10 account-deletion, export, backup, restoration or retained-record requirements.

### 1. Separate content operations

- **Discard Draft:** an author may discard their own unpublished Draft. It is not a published-content removal case. Any associated temporary media is removed from active storage under the applicable storage lifecycle.
- **Hide / unhide:** a reversible moderation action for containment. Hidden content is unavailable in ordinary Member/public views, direct content access, feeds, search results, snippets and future notifications; it remains available only to authorised reviewers as required for the case. Hiding is not deletion.
- **Close:** the existing question-owner lifecycle action; makes the question read-only but does not hide, archive or delete it.
- **Archive / restore:** a read-only knowledge-management state, distinct from moderation and deletion.
- **Withdraw / remove:** a request to remove published content from active use, reviewed and decided under this section. It is not the same as closing, archiving or reporting.
- **Permanent deletion:** irreversible removal, distinct from reversible hiding and archival. Volunteers never receive this permission.

### 2. Archive and restore authority

- A question must be **Closed** before it can be archived. The question owner may request archival.
- Community Admin may approve and perform archive/restore actions. A normal Admin may perform them only under an explicit active RMP-08 grant from Community Admin that covers the exact action and record scope. Role title alone is not authority; grants are auditable, revocable and cannot be sub-delegated.
- Archived questions and their answers remain read-only, retain the original audience/access boundary and are labelled Archived. They are omitted from active feeds by default but remain discoverable only to the same authorised audience through search or an explicit include-archived filter.
- Restore an archived question to **Closed**, never automatically to Open. The question owner may then reopen it under the existing lifecycle unless a moderation lock or other restriction applies.
- Preserve the original content version/history and accepted-answer relationship while archiving. No automatic inactivity-based archival or expiry is permitted.

### 3. Author withdrawal and published-content removal

- An author may submit a removal request for their own published question, answer or comment at any time, including when the parent question is Closed or Archived. The request has a reason category and optional short explanation; the target is attached automatically; no arbitrary attachments are accepted.
- A normal request creates a private review case and acknowledgement; it does not automatically hide or delete the content. An authorised moderator may apply an immediate recoverable hide only where safety/privacy containment is warranted and the exact hide action is granted.
- Requests involving exposed credentials, personal data, threats, unsafe guidance or rights concerns use the existing RMP-18 report/urgent-escalation path. Reporter/requester identity, evidence and internal notes remain restricted.
- A Member may request removal of another user's contribution only through the report/rights/privacy route. Members cannot withdraw or edit another author's content.
- Community Admin retains final authority for permanent removal. A normal Admin may execute it only under an explicit active RMP-08 grant from Community Admin that expressly includes permanent content removal and the relevant record scope. Every approval/execution is audited. Volunteers cannot permanently delete content or sanction accounts.

### 4. Visible result and dependent contributions

- On approved permanent removal, remove the content body and prior revisions from active Member-facing views, direct URLs, search indexes, previews, caches, feeds and future notifications. Do not copy removed body text, credentials, personal information or report evidence into ordinary audit logs.
- Do not display a **[Content removed]** label, tombstone, placeholder, empty card or visible stub. After approved removal, the item is absent from all Member/public-facing forum surfaces. Thread layouts omit the item without revealing its former presence, original content, author, requester/reporter or removal reason.
- Removing a question does **not** automatically cascade-delete every answer or comment. Review each dependent contribution individually. Preserve an answer only if it remains independently intelligible, lawful, privacy-safe, rights-compliant and useful without reproducing or revealing the removed question. Sanitise or remove dependent comments/answers that quote, reconstruct or disclose the removed material, expose personal data/secrets, violate rights, or cannot safely stand without the removed question. Do not display a placeholder or visible stub for any removed dependent contribution; omit it from the rendered thread.
- Keep minimal restricted audit metadata: target reference, action, reason category, actor, authority/grant, approver where applicable, timestamp and outcome. Keep any necessary case evidence separately under restricted access and the applicable RMP-10/legal retention rules. Do not retain the full deleted body indefinitely merely for audit convenience.

### 5. Accepted-answer and resolution handling

- If an accepted answer is hidden, withdrawn or permanently removed, clear its accepted state and immediately recalculate the question's Unanswered/Answered/Solved indicator using only currently published answers. Notify the question owner with a privacy-safe explanation.
- If a hidden/removed answer is later restored, do not silently restore its accepted status. The question owner must explicitly accept it again while the question is Open.
- A material edit that changes the technical solution, recommended configuration, safety implications or correctness of an accepted answer clears acceptance pending explicit re-acceptance by the question owner. Cosmetic spelling, formatting or clarity edits that do not change technical meaning preserve acceptance. The author must not classify a substantive technical change as cosmetic.

### 6. Member account deletion and retained contributions

- A Member account-deletion request remains separate from a forum contribution-removal request. RMP-10's Community Admin approval, live account/profile removal, deletion-related audit/security retention and backup/restore rules continue unchanged.
- Account deletion alone does not automatically remove every authored forum contribution, where continued retention/use remains authorised and the Member has not requested removal of those contributions.
- For contributions lawfully retained after account deletion, remove the public profile link and identifying profile/contact fields. Replace visible author attribution with generic **Former Member** attribution. Do not retain a publicly accessible link to the deleted account or expose the Member's former display name, email, phone, LinkedIn URL or profile details through the contribution.
- Any internal linkage to the deleted account may remain only where strictly necessary and permitted under RMP-10/legal retention requirements, with restricted CA-only human access where it forms part of retained post-deletion records. Otherwise dissociate it. This policy does not authorise retaining a deleted profile.
- If the Member requests removal of specific or all authored forum contributions, assess those items under the published-content removal workflow above. The account-deletion UI/policy must explain the distinction before confirmation.

### 7. RMP-10 backup, audit and retention alignment

- RMP-10 remains unchanged for Member account deletion: CA approval; live account/profile removal; the existing 90-calendar-day retention/purge boundary for deletion-related audit/security records; backup copies containing deleted account data only until scheduled expiry and never beyond the RMP-10 post-deletion limit; reapplication of approved account-deletion records before restored backups return to service; and CA-only human access to retained post-deletion records/restoration.
- Approved individual forum-content removals must not reappear after backup restoration. Maintain a durable, restricted content-removal ledger containing only the minimum identifiers/metadata necessary to reapply approved removals. Before a backup, replica or restored environment is returned to service, replay applicable removal records and verify that removed content/revisions are not re-exposed through primary storage, search/indexes, caches, previews or feeds.
- The removal ledger is not a second content archive and must not store removed bodies or secrets. Human access to backup/removal-ledger recovery operations is restricted to Community Admin; narrowly scoped non-interactive service identities may perform the replay and verification functions.
- No new fixed retention duration is created for individual-content removal or report evidence by this decision. Do not automatically apply RMP-10's 90-day account-deletion period to every post or case. Claude must map content versions, media, indexes, caches, notifications, restricted removal metadata, report evidence and backup replicas to the existing retention schedule and return any policy conflict to the Product Owner before implementation.

### 8. Implementation and remaining OPEN

The following policy points are now CONFIRMED: closed-only archival; CA or exact-grant Admin archive/restore authority; author removal requests with review; no visible tombstone, placeholder or stub after approved removal; no automatic cascade deletion with per-dependent-item review; accepted-answer clearing after hide/removal/material technical edit; generic Former Member attribution for lawfully retained content after account deletion; CA final authority with exact RMP-08 delegation possible for Admin permanent removal; and removal-ledger replay before restored backup/replica use.

OPEN: exact content/media/index/cache/report-evidence retention mapping and any required RMP-10 schedule adjustment; legal/controller review of contribution retention and Former Member attribution; detailed UI/queue/workflow design; exact RMP-08 grant configuration and approval UX; and implementation/security validation. No new fixed retention period, response SLA or legal deadline is set here.

Claude owns technical design and implementation within this confirmed scope, including the restore-time removal replay design. The Developer independently validates the completed implementation and reports directly to the Product Owner. RMP-18 remains PARTIALLY RESOLVED; this decision does not prove implementation or validation.

## Product Owner decision approved — 30 December 2026: complaints involving a Community Admin

**Status: CONFIRMED.** When a complaint/report concerns a Community Admin (CA), assign the case to another available, active CA who is not implicated and has no conflict of interest. The community operating model is expected to have multiple CAs, so the implicated CA is not the only route for review.

- The CA who is the subject of the complaint must recuse from the case. They must not assign it, review it, access restricted report evidence/internal notes, direct the reviewer, decide the outcome or handle an appeal arising from it.
- The case is allocated to another available non-conflicted CA using the existing CA authority and RMP-24 Operations Centre assignment workflow. If more than one eligible CA is available, assign one who is available and has no conflict; record assignee, assignment reason, timestamps and every access/decision in the audit trail.
- This is a case-specific assignment among existing CAs. It does not create an external reviewer, a new permanent role or a delegation of CA authority to a Volunteer/Admin who lacks the required grant.
- If every other active CA is unavailable or conflicted, keep the case in `Escalated to CA` without allowing the implicated CA to handle it. Do not assign the case to the implicated CA merely to meet a deadline. The ordinary report/appeal decision targets approved on 31 December 2026 continue to apply to assignable cases; this exceptional no-eligible-reviewer state may cause a recorded SLA breach and must remain open/escalated until an eligible CA is available. The exceptional all-CAs-unavailable fallback remains OPEN for a separate Product Owner decision; do not invent an external adjudicator.

The existing report lifecycle, privacy restrictions, independent-reviewer recusal rule, urgent containment powers and no-SLA policy remain unchanged. RMP-03 CA roster/governance limits remain unchanged (maximum five active CAs and at least one active CA); this decision does not modify appointment or recovery rules.

**Remaining RMP-18 open items:** exceptional all-CAs-unavailable/conflicted fallback; report/appeal deadlines and staffed SLA; RMP-10 report-evidence retention/deletion/export/backup mapping; detailed incident runbook and any applicable external reporting duty; RMP-24 queue/assignment UX; anti-abuse/rate-limit and duplicate-report implementation; RMP-23 notification mapping; and implementation/security validation.

## Product Owner decision approved — 31 December 2026: report and appeal decision targets

**Status: CONFIRMED — Product Owner approval.** Adopt the following maximum internal service-level targets for the RMP-18 report and appeal workflows:

1. **Report decision: maximum 8 calendar days.** A report must receive a recorded, reasoned disposition within 8 calendar days (8 × 24 hours) from the server-recorded report-submission timestamp.
2. **Appeal decision: maximum 12 calendar days.** A submitted appeal must receive a recorded appeal determination within 12 calendar days (12 × 24 hours) from the server-recorded appeal-submission timestamp.

### Clock, scope and handling rules

- These are elapsed calendar-day targets, not working-day targets. The system must store the authoritative receipt timestamps in UTC and calculate the due instant from that timestamp; display the deadline in the user's applicable locale/timezone.
- The 8-day target measures the time to a recorded report disposition/decision; the 12-day target measures the time to a recorded appeal determination. The separate 7-calendar-day filing window for a formal appeal is established by the Product Owner decision dated 31 December 2026 below.
- Urgent reports retain priority over Standard reports. Triage and any necessary immediate, reversible containment must occur promptly and must not wait for the 8-day decision deadline. The 8-day target remains the normal maximum for recording the case disposition.
- A case must not be automatically closed, hidden, dismissed or treated as resolved merely because a deadline is approaching or has passed. If a target is at risk or breached, record the reason, preserve the case, escalate through the CA workflow and give the reporter/parties a privacy-safe status update where appropriate.
- For a CA-subject complaint, never assign the case or restricted consequence decision to the implicated/conflicted CA. Use the confirmed independent reviewer pool and RMP-03 consequence authority: the initial CA is primary when eligible; immediate conflict/recusal/complaint-subject/documented-unavailability triggers route directly to the restricted two-founder queue; otherwise the complete reviewer decision package starts the 48-hour initial-CA timer, with one reminder at 24 hours and automatic case-specific fallback at expiry if no reasoned decision is recorded. The verified-platform-outage pause, UTC timestamps and audit requirements are defined in RMP-03 Section 8.5 and RMP-24. The timer does not pause, reset or extend the 8-day report-disposition target; preserve the report and record/escalate any missed target. Expiry never auto-imposes a sanction.
- No statutory, law-enforcement, safeguarding or emergency-response deadline is replaced or relaxed by these internal targets. Urgent safety/security actions must follow applicable obligations and the confirmed urgent-containment process.

### Operational-readiness condition

- The 8-day and 12-day targets are CONFIRMED product requirements and internal service targets. Before advertising them publicly as guaranteed SLAs, the community must verify CA roster coverage, case assignment/escalation coverage, weekend/holiday handling, appeal independence, notification, audit and queue-monitoring capabilities, and operational capacity to meet the targets. Record that readiness assessment before publication; do not silently weaken or change the approved targets.
- Claude must implement server-side receipt timestamps, due-date calculation, due/overdue states, reminders/escalation, audit events, dashboard monitoring and privacy-safe status updates within RMP-18/RMP-23/RMP-24. The Developer independently validates correctness, permissions, time calculations, urgent handling and SLA reporting after handoff.

These targets supersede the earlier 24 December 2026 no-SLA position. They do not approve a public Grievance/Reporting procedure or draft contact/deadline wording; the existing procedure remains NOT EFFECTIVE / NOT FOR PUBLICATION until separately reviewed and approved.

## Product Owner decision approved — 31 December 2026: seven-day appeal filing window and safeguards

**Status: CONFIRMED — Product Owner approval.** An affected Member has **7 calendar days (7 × 24 hours)** to submit a formal appeal against a moderation decision.

### 1. Start and calculation of the filing window

- The filing clock starts at the server-recorded UTC timestamp when both (a) the decision notice is available to the affected Member in the canonical in-app Notification Centre and (b) the secure appeal-only route is available to that Member.
- Calculate the deadline as the start timestamp plus exactly 7 × 24 hours. The Member may submit through the exact deadline timestamp (inclusive). Display the due time in the Member's applicable locale/timezone.
- Generating an email or notification that is not actually available in the Member's canonical account/appeal route does not start the clock.
- An account suspension/restriction must not block access to the appeal-only route. The Member must be able to authenticate and submit an appeal without regaining access to the wider community.
- If a verified platform fault prevents use of the appeal route, the affected period must not consume the filing window: extend the deadline by the verified unavailable duration or accept the appeal as timely. Record the outage/extension and its timestamps.

### 2. Late appeals and appeal limits

- A CA may accept a late appeal where a reasonable, documented exceptional circumstance materially prevented timely filing. Examples include platform/access failure or failure to make the notice/appeal route available. Record the reason, decision-maker, timestamp and outcome; request only the minimum information needed.
- Permit one formal appeal per moderation decision. A further reconsideration of the same decision requires materially new evidence or exceptional circumstances and CA approval with a recorded reason.
- A formal appeal may state factual error, omitted/relevant evidence, misapplication of policy, disproportionate action, procedural error or material new evidence. Collect a concise explanation and references to existing records; do not enable arbitrary file attachments.
- Filing an appeal does **not** automatically suspend, reverse or vary the underlying moderation action. The original action remains in effect while the appeal is reviewed; filing alone does not reinstate content/access or stop an active restriction/suspension.
- A non-conflicted CA with the required authority may grant **temporary interim relief** while an appeal is pending only after an independent, documented risk assessment. The CA must have a reasonable basis to believe the original action may be incorrect or disproportionate, assess the impact of continuing the action, and determine that the proposed temporary change does not create a material safety, security or community risk. Record the evidence considered, rationale, scope, duration/review point, decision-maker and timestamp. Interim relief is temporary and is not the appeal determination or a permanent reversal.
- The original decision-maker must not independently decide the appeal or approve their own interim-relief request. Apply the existing CA conflict/recusal and assignment rules; an implicated or conflicted CA must not grant relief.
- Urgent safety/security containment remains in force unless an authorised, non-conflicted CA explicitly changes it after assessing the current risk. Appeals do not automatically restore hidden content, unlock discussions or reinstate a suspended/restricted account. Any interim change must be narrowly scoped, reversible where practicable, time-bounded or subject to a recorded review point, and auditable.
- The final appeal outcome remains a separate decision: reject and maintain the original action; partially allow and modify it proportionately; or allow and correct the original decision/restore eligible content or access where appropriate.

### 3. Reporter reconsideration is separate

- The original reporter may request reconsideration of the report outcome when they provide material new information. This is not an appeal of another Member's sanction and does not make the reporter a party to confidential account measures.
- Give the reporter only a privacy-safe route/status update. Do not disclose the affected Member's private information, internal notes or sanctions. Material-new-information requests are recorded as linked reconsideration records and handled under the existing 12-calendar-day decision target when formally submitted; they do not give the reporter access to another Member's appeal.

### 4. Reviewer independence and existing service targets

- The original decision-maker must not decide the appeal. Apply the existing CA authority and conflict-of-interest rules. A CA-subject complaint is routed to another available, non-conflicted CA; if every other CA is conflicted/unavailable, retain the case as Escalated to CA under the still-open exceptional fallback, and never assign it to the implicated CA merely to meet a deadline.
- The already approved internal targets remain unchanged: report disposition within 8 calendar days of report submission; appeal determination within 12 calendar days of appeal submission. The 12-day clock starts from the server-recorded appeal submission timestamp, including a late appeal once submitted/registered.
- Urgent reports still receive prompt triage and immediate reversible containment where necessary. An expired filing window or missed target must never auto-close, hide or dismiss a report/appeal.
- Publicly advertising guaranteed SLAs remains conditional on documented operational readiness, CA coverage, independent appeal capacity, notifications, monitoring and queue controls.

**No change:** report/appeal lifecycle, restricted evidence/privacy, RMP-10 retention/deletion, disabled arbitrary attachments, Member-to-Member messaging prohibition, and the Grievance/Reporting Procedure v0.2 NOT EFFECTIVE / NOT FOR PUBLICATION status remain unchanged.

**Implementation ownership:** Claude implements the notice-availability timestamp, appeal-only access under restrictions, filing deadline and outage extension, late-appeal exception record, single-appeal/reconsideration controls, due/overdue state, 12-day decision clock and audit/notification behaviour. The Developer independently validates after handoff. This decision is policy approval, not implementation evidence.

## Product Owner decision approved — 31 December 2026: effect of filing an appeal and interim relief

**Status: CONFIRMED — Product Owner approval.** Filing a formal appeal does not automatically suspend, reverse or otherwise vary the moderation action. The action remains in force while the appeal is independently reviewed.

### 1. No automatic stay or reinstatement

- Filing an appeal alone does not restore hidden content, unlock a discussion, restore wider community access or end a restriction/suspension.
- The original moderation decision remains effective pending the recorded appeal determination unless an authorised, non-conflicted CA explicitly grants temporary interim relief or later changes the decision through the appeal outcome.

### 2. CA-granted temporary interim relief

- A non-conflicted CA with the required authority may temporarily modify or suspend a moderation action while the appeal is pending only after an independent, documented risk assessment.
- The CA must have a reasonable basis to believe the original action may be incorrect or disproportionate, assess the impact of continuing the action and determine that the proposed temporary change does not create a material safety, security or community risk.
- The original decision-maker must not independently decide the appeal or approve their own interim-relief request. Apply existing conflict/recusal/assignment rules; a conflicted or implicated CA cannot grant relief.
- Record the evidence considered, reasons, decision-maker, scope of relief, start timestamp, duration or review point, affected content/access, notification and subsequent review/outcome. Use the narrowest practical, reversible and time-bounded adjustment.
- Interim relief is not the appeal determination and must not be represented as a permanent reversal or exoneration. At the review point, the authorised CA must record whether it ends, changes or continues pending the final appeal outcome.

### 3. Urgent safety and security

- Existing urgent safety/security containment remains active unless an authorised, non-conflicted CA explicitly changes it after assessing the current risk. A pending appeal does not itself weaken urgent containment.
- Do not restore dangerous content, remove a protective lock or reinstate a restricted account solely because an appeal was submitted. Any exception must satisfy the interim-relief test above and be auditable.

### 4. Final appeal outcomes

- **Rejected:** original moderation action remains in effect.
- **Partially allowed:** authorised CA modifies the action proportionately and records what changes.
- **Allowed:** correct the original decision and restore eligible content/access where appropriate, subject to other valid safety/security restrictions and the recorded decision.

This decision does not alter the approved 7-day appeal filing window, 8-day report-decision target or 12-day appeal-decision target; the late-appeal/outage safeguards; the right to secure appeal-only access during restrictions; reporter reconsideration privacy; existing CA authority/roster limits; RMP-10 evidence/retention rules; or the Grievance/Reporting Procedure v0.2 NOT EFFECTIVE / NOT FOR PUBLICATION status.

**Implementation ownership:** Claude implements interim-relief permissions, conflict checks, risk-assessment/reason records, scope/time limit/review reminders, action state changes, notification and audit trails. The Developer independently validates permissions, reversibility, urgent-safety handling, due states and evidence after handoff. This is policy approval, not implementation evidence.

## Product Owner decision approved — 31 December 2026: independent reviewer pool for CA-subject complaints

**Status: CONFIRMED — fallback mechanism and scope.** If a complaint/report concerns a Community Admin and no other active CA is available, non-conflicted and able to take the case, route it to a pre-approved pool of independent reviewers. The pool must contain at least **two eligible reviewers** so that the process is not dependent on one person.

### 1. Nature of the reviewer capacity

- This is a standing, pre-approved pool of independent people, not a new permanent PacketPulse role (not a new CA, Admin, Volunteer or Moderator role).
- A pool member receives no standing platform access. Access is granted only after accepting a specific case, completing a case-specific conflict declaration and receiving a narrow, temporary case grant.
- The subject CA must not select, appoint for that case, assign, supervise, remove or veto the reviewer; must not access the restricted case/evidence/internal notes; and must not direct or influence the investigation or finding.
- The reviewer must be independent of the complaint and its parties, with no material personal, professional, financial or governance conflict. Confidentiality and conflict declarations are required before any access.

### 2. Temporary, case-specific authority and access

- The confirmed direction is to give the reviewer authority only to investigate the assigned CA-subject complaint under a documented mandate: review relevant evidence, request necessary information, hear the complainant and respondent, record findings and produce a reasoned case report.
- Access is limited to the assigned case, minimum necessary evidence and authorised party submissions. No general Operations Centre, Member, HR, Finance, unrelated moderation or bulk-export access is granted.
- Access is time-limited to the assignment and revoked when the case/appeal work ends, subject to RMP-10 evidence-retention rules. All access, evidence views, submissions, actions, reassignment, decisions and revocation are audited.
- The affected CA must receive a fair opportunity to respond to material allegations before an adverse finding, without exposing confidential reporter identity or unrelated evidence.
- The reviewer pool does not acquire general enforcement, account, role, permission or platform-administration authority merely by being assigned.

### 3. Confirmed appointment and finding methods; remaining recommended operating design

- **CONFIRMED appointment and revalidation authority:** each reviewer-pool appointment and each periodic revalidation of a pool member requires approval by at least **two of the three configured founder identities**, representing two distinct people and authenticated independently under the approved RMP-03 founder-authentication controls. A founder who is implicated, conflicted, or is the reviewer candidate must recuse and cannot count toward the two approvals. The pool must retain at least two eligible reviewers; if two eligible, non-conflicted founder approvals are not available, the appointment/revalidation is not completed and the case remains on the approved escalation path. This is a specific authority for the independent reviewer pool only. It does not extend the existing two-of-three emergency CA-recovery power and does not authorise complaint adjudication by founders or CA suspension/removal.
- Recommended case routing: after the COC records that every other active CA is conflicted/unavailable, route the case to an available pool member by recorded rotation/availability. The reviewer must accept the case and re-confirm no conflict before access is activated. If the first reviewer declines or is unavailable, route to the next eligible pool member.
- **CONFIRMED — authoritative finding, advisory corrective action:** the independent reviewer issues one reasoned case finding: `Substantiated`, `Partially substantiated`, `Unsubstantiated` or `Inconclusive`. The finding determines, for the purposes of the complaint record, what facts are established on the evidence reviewed and whether the relevant policy was breached. It is the authoritative first-instance case finding, not merely advice, and remains subject to any appeal accepted under the applicable RMP-18 appeal process. The reviewer records the evidence relied on, material facts, policy provisions considered, reasoning, limitations and any evidence gaps.
- Any proposed warning, corrective measure, restriction, sanction, CA suspension/removal or CA-grant change is a **recommendation only**. The reviewer cannot impose, execute or direct those consequences. They require a separate, expressly authorised, non-conflicted governance decision under RMP-03 and the approved permission model. That authority route remains OPEN where existing CA-removal approval cannot operate without involving a conflicted CA. A finding by itself does not change a CA's role, grants, access or status.
- Recommended appeal independence: any appeal of the independent review finding is assigned to a different pool member who had no involvement in the original investigation.

### 4. Enforcement authority — CONFIRMED; conflict and continuity edge cases remain OPEN

- A CA cannot authorise their own removal. The ordinary RMP-03 rule requiring approval by another active CA continues for CA removal outside this independent-review enforcement route.
- The existing two-of-three founder approval in RMP-03 is limited to emergency CA access/administrative-continuity recovery. It does not currently authorise complaint adjudication, CA discipline, suspension, removal or CA permission changes.
- **CONFIRMED — primary enforcement authority (Product Owner decision 1 January 2027):** for a Substantiated or Partially substantiated independent-review finding concerning a CA, the initial CA account identified in RMP-03 Section 8.2 is the primary authority to decide and execute the resulting CA suspension, removal or CA-permission change when available and non-conflicted. The initial CA records the reason, finding reference, evidence considered, exact affected permissions/status, effective time, duration/review condition, notification and audit trail.
- **CONFIRMED — exceptional two-founder enforcement fallback (Product Owner decision 2 January 2027):** if the initial CA is the complaint subject, personally/materially conflicted, recused or unavailable to act within the 48-hour response window defined in the 2 January 2027 decision below (subject to its immediate routing triggers), the CA consequence may instead be decided and executed jointly by at least two of the three configured founder identities in RMP-03 Section 8.3. The approvals must be from two distinct people, independently authenticated, and each founder must be non-conflicted and not implicated. The initial CA is excluded whenever they are the subject, conflicted, recused or the unavailable person. A founder who is the complainant, respondent, witness, materially involved in the events or otherwise materially conflicted must recuse and cannot count. Both founders review the authoritative independent-review finding, the affected CA's response and the proposed proportionate consequence; they decide only the consequence, not the investigation or factual/policy finding. Record each approval/authentication, recusal, evidence/finding reference, response considered, rationale/proportionality, exact permissions/status affected, effective time, duration/review condition, notifications and audit trail. This is a narrow CA-consequence authority only and is separate from emergency CA access/administrative-continuity recovery; it grants no CA role or general CA powers.
- **CONFIRMED — no eligible two-founder quorum:** if two distinct, non-conflicted founder approvals cannot be obtained, no substitute authority is created. Another CA, reviewer, Admin, Volunteer or developer must not act. Preserve evidence and urgent-safety controls, record the unresolved consequence and escalate for a further Product Owner governance decision. The accused CA must never decide their own case.
- **Still OPEN:** safeguards if fewer than two non-conflicted founders are available; reviewer-pool member removal authority and appointment term/revalidation cadence; payment/expenses if any; legal/contractual confidentiality terms; and the exact independent appeal route/reviewer assignment for the reviewer finding.

The existing RMP-18 8-day report-decision target, 12-day appeal-decision target and 7-day appeal-filing window remain unchanged. Urgent containment rules remain unchanged. This decision approves the fallback mechanism, case-specific scope and the two-of-three founder appointment/revalidation method. The reviewer finding/enforcement split is CONFIRMED: authoritative first-instance factual/policy finding, with corrective-action/sanction recommendations advisory only. The recommended case-assignment/rotation and appeal-review routing details above remain RECOMMENDED pending further Owner approval; reviewer-pool removal authority, appointment term/revalidation cadence, insufficient-founder-quorum safeguards and independent appeal routing remain OPEN. The 48-hour initial-CA response window, 24-hour reminder, immediate conflict/absence triggers and no-automatic-sanction expiry are CONFIRMED. The initial CA remains the primary CA-consequence authority when available and non-conflicted. The 2 January 2027 exception is CONFIRMED: when the initial CA is the subject, conflicted, recused or unavailable, two distinct, independently authenticated, non-conflicted founders may jointly decide and execute only the CA consequence after reviewing the authoritative finding and affected CA response. If two eligible founder approvals cannot be obtained, no other person may inherit the authority; preserve evidence/urgent safeguards and escalate for further Product Owner governance. The response window that determines initial-CA unavailability is CONFIRMED at a maximum of 48 elapsed calendar hours, with immediate conflict/recusal/absence triggers, a 24-hour reminder and earlier fallback activation where needed to protect the existing 8-day report target. The two-founder queue's own decision-response target and safeguards when fewer than two non-conflicted founders are available remain OPEN. No implementation is claimed.

## Product Owner decision approved — 2 January 2027: initial-CA consequence response window

**Status: CONFIRMED — Product Owner approval.** The initial CA has a maximum **48 consecutive elapsed calendar-hour** response window to record a reasoned CA-consequence decision after a completed independent-review package is ready, subject to immediate bypass and the original 8-day report target.

### 1. Immediate founder-queue triggers

Do not start or wait out the 48-hour initial-CA timer if any of the following applies: the initial CA is the complaint subject; the initial CA declares or has a material conflict; the initial CA recuses; or the initial CA has a documented absence/unavailability that overlaps the decision window. Route the complete case package directly to the restricted two-founder consequence queue.

### 2. Timer start and 24-hour reminder

- Where no immediate trigger applies, start the 48-hour clock only when both the complete consequence decision package is accessible in the initial CA's restricted COC queue and the corresponding in-app notice is available in the canonical Notification Centre.
- The package must contain the authoritative independent-review finding and reasons, relevant evidence, the affected CA's response and the information required to decide a proportionate consequence.
- The initial CA does not need to open or acknowledge the notice. Opening, viewing or acknowledging does not pause, reset or extend the clock. Only a reasoned consequence decision recorded in the case record counts as a decision; a reasoned decision to take no further action also counts. An acknowledgement, opened task or incomplete draft does not.
- If the case remains pending at 24 elapsed hours, issue one in-app reminder to the initial CA through the canonical Notification Centre. Deduplicate it per case and decision window. This is an internal operational reminder, not a public or Member-facing notice, and does not select or require an external email provider.

### 3. Expiry, routing and no automatic consequence

- If no reasoned consequence decision is recorded by the response-window deadline, automatically route the case to the restricted founder decision queue requiring two eligible founder approvals. The system activates the approved fallback only; it does not impose or execute a sanction automatically.
- The queue activation, both founder approvals, each authentication, recusal/conflict status, evidence/finding reference, affected CA response, rationale/proportionality, selected consequence, affected permissions/status, effective time, duration/review condition, notifications and audit trail must be recorded.

### 4. Protect the original 8-calendar-day report target

- The authoritative independent-review finding is the report disposition measured against the server-recorded report-submission timestamp plus 8 calendar days. The CA consequence is a linked, separately tracked governance action; its 48-hour response window may run after the report disposition and never resets, pauses or extends the 8-day report target.
- If the 8-day report target is missed, record and escalate the breach, preserve the case and provide a privacy-safe status update where appropriate. Never auto-close, dismiss or treat the report as resolved because time expired.

### 5. Verified platform outage

If a verified platform-side fault prevents access to the restricted case package or decision queue, pause only the 48-hour initial-CA response timer for the proven inaccessible interval and record outage evidence and timestamps. This does not move the original 8-day report due instant; any report-target breach remains recorded and escalated.

### 6. Still OPEN

The decision-response target for the two-founder queue after fallback activation, safeguards if fewer than two non-conflicted founders are available, reviewer-pool member removal/term and the exact independent appeal route remain OPEN. These matters do not change the confirmed initial-CA response window.
