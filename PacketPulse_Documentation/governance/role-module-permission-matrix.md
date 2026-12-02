# PacketPulse 2.0 — Role × Module × Permission Matrix

**Owner:** Product Owner  
**Status:** Initial permission architecture; confirmed requirements, proposed defaults and open decisions are separated below  
**Created:** 2 December 2026  
**Purpose:** Define role entitlements, module boundaries, actions and data scope. Workflow behaviour remains in [`docs/user-flows.md`](../docs/user-flows.md); product policy remains in [`docs/product.md`](../docs/product.md).

> This is a product requirements specification, not evidence of implemented authorization. Access controls must be enforced server-side and validated against the actual application repository before being considered complete.

## 1. Permission model

PacketPulse must distinguish four concepts:

1. **Account state:** Pending, Approved, Rejected, Suspended or Deactivated.
2. **Role:** The user's assigned responsibility (Member, HR, Mentor, Instructor, Volunteer/Moderator, Admin or Community Admin).
3. **Module entitlement:** Which product areas the role may access.
4. **Action and data scope:** What the user may do and which records/fields they may access.

Effective access is the intersection of account state, active role assignment, enabled module, action permission, record scope and applicable privacy/consent rules. A role name alone must not grant unrestricted access.

### Permission vocabulary

| Code | Permission | Meaning |
|---|---|---|
| V | View | Read or open an allowed record |
| C | Create | Create a record within permitted scope |
| U | Update | Modify a record within permitted scope |
| D | Delete / Archive | Delete or archive where policy permits |
| A | Approve | Make an approval decision |
| Pub | Publish | Make content available to its intended audience |
| Assign | Assign | Assign roles, tasks, owners, reviewers or resources within authority |
| Cfg | Configure / Manage | Change module settings, access or operational configuration |
| X | Export | Export an individual record or filtered batch |
| S | Scoped | Only assigned records, users, teams, organisations or spaces |
| O | Own | Only the user's own records |
| G | Global | Platform-wide scope |
| P | Public read | Read items explicitly published as public |
| — | None | No default permission |

Example: `V/C/U — S` means view, create and update only within assigned scope. Actions not listed require a separate grant.

## 2. Roles and account contexts

| Role / context | Primary responsibility | Access condition |
|---|---|---|
| Public visitor | Discover public content, public vacancy pages and Community Admin contact | No account required for public content |
| Member — Pending | Complete application, monitor status and access public content only | Email verified; approval pending |
| Member — Approved | Learn, practise, demonstrate skills, contribute and explore career opportunities | Member approval completed |
| HR / Recruiter | Manage IT-domain vacancies and discover eligible candidates | Community Admin approval of HR user and relevant organisation; explicit recruitment grant |
| Mentor | Provide assigned mentoring and technical guidance | Explicit Mentor role and scope assignment |
| Instructor / Content Owner | Create and maintain assigned courses, notes, labs and learning content | Explicit role and content-scope assignment |
| Volunteer / Moderator | Support assigned community operations and moderation | Explicit role and assigned spaces/tasks |
| Admin | Perform delegated operational or platform work | Community Admin approval plus explicit module, action and data-scope grants |
| Community Admin / SuperAdmin | Govern and operate the entire platform | Highest platform authority |

Fresher and Experienced are Member tracks/profile contexts, not separate RBAC roles. A user must not receive elevated permissions simply by selecting a Member track or entering a job title.

## 3. Account-state access gates

| Account state | Permitted access | Not permitted |
|---|---|---|
| Public visitor | Public blogs, public technical notes, public resources and Community Admin public identity/contact | Protected Member, recruiter, moderation, administration and internal operations modules |
| Member — Pending | Own registration/application/status; public blogs, notes and resources; Community Admin contact | Protected community participation, practice, assessments, verified-skill features, candidate tools and internal modules |
| Member — Approved | Member modules enabled for the account, subject to role and module permissions | HR, Mentor, Instructor, Moderator, Admin or SuperAdmin privileges unless separately assigned |
| HR — Pending | Application and status; public content | Recruitment dashboard, JD management, candidate search, resume access and recruiter exports |
| HR — Approved | Explicitly assigned HR/recruitment modules and organisation-scoped records | Other organisations' private records, internal operations and global platform administration |
| Admin — Pending | Application and status; public content | Admin dashboards, user administration and Community Operations Centre |
| Admin — Approved | Explicitly delegated modules, actions and record scope | Unassigned modules/data, global role control or SuperAdmin powers |
| Suspended / Deactivated | Minimum status, support or appeal route explicitly enabled | Normal protected modules and privileged actions |
| Rejected | Rejection/status information and any approved appeal or resubmission route | Protected modules |

**Public-content rule:** Pending Members may read only items explicitly published as Public. Public access to a resource does not make its authoring workspace, learning pathway, assessment, comments, community interaction or associated private records public.

External JD shares must resolve to the canonical PacketPulse JD URL. Whether the JD page itself is readable without sign-in or by a pending Member remains open decision RMP-13; application and candidate actions require the appropriate approved account.

## 4. Role × module access matrix

`P` = public read; `O` = own records; `S` = assigned scope; `G` = global authority.

| Role / context | Public content & contact | Member account & profile | Learning, practice & assessments | Community & mentoring | Content authoring | Recruitment / JDs | Moderation | Platform governance | Community Operations Centre | Analytics & exports |
|---|---|---|---|---|---|---|---|---|---|---|
| Public visitor | P; contact Admin | — | P content only | — | — | P published JDs | — | — | — | — |
| Member — Pending | P; contact Admin | V/C/U — O application only | P content only | — | — | — (JD page visibility pending RMP-13) | — | — | — | Own status only |
| Member — Approved | P | V/C/U — O | V/use; attempt own assessments; view own evidence | V/C/U — own contributions and permitted spaces | — unless separately assigned Instructor | View/apply to published JDs; recruiter visibility is opt-in | — | — | — | Own progress and own-data export |
| HR — Approved | P | Own HR/organisation records; candidate V only if eligible and consented | P content unless separately Member | — unless separately Member | — | V/C/U — S to own organisation's JDs; candidate discovery within grant | — | — | — | Own recruitment reporting and scoped export |
| Mentor — Assigned | P | Assigned mentee fields only where needed and permitted | Own Member access only if separately assigned; mentoring context | V/C/U — S mentoring and assigned spaces | — unless separately Instructor | — unless separately HR | — unless separately Moderator | — | Assigned session/task records if granted | Assigned mentoring measures if granted |
| Instructor — Assigned | P | Own account; learner data only as needed and permitted | Manage assigned learning content; learner results only within explicit teaching scope | Contribute as Member only if separately approved | V/C/U — S; Pub only with explicit grant | — | — unless separately Moderator | — | Assigned content/scheduling records if granted | Assigned content/learning measures if granted |
| Volunteer / Moderator — Assigned | P | Limited identity data needed for assigned moderation | Own Member access only if separately assigned | V/moderation actions — S; contribution if also approved Member | — unless separately assigned | — | V and approved moderation actions — S | — | Assigned volunteer tasks/resources if granted | Assigned moderation measures if granted |
| Admin — Delegated | P | V/U/A only where explicitly delegated and S | Only delegated modules/actions and S | Only delegated modules/actions and S | Only delegated modules/actions and S | Only delegated recruitment operations and S | Only delegated moderation actions and S | No global authority; narrow explicit grants only | V/C/U/A/Pub/X only for delegated modules/actions and S | Scoped V/X where delegated |
| Community Admin / SuperAdmin | P | G | G | G | G | G | G | G | G | G |

### Role composition

This matrix defines each role independently. **Multiple roles on one account are a proposed architecture choice, not yet an owner-confirmed rule.** Until confirmed, do not assume roles automatically merge privileges. If multiple roles are enabled, the recommended rule is to calculate access from explicitly active roles and delegated grants, preserve narrow data scopes and let explicit denials take precedence.

## 5. Module action and data-scope rules

### 5.1 Public site and published content
- Public visitors and pending Members may view only items explicitly published as Public.
- Public access includes public blogs, public technical notes, public resources.
- Draft, scheduled, internal, restricted or unpublished content is not public.
- Only an authorised publisher may change visibility or publish an item. Community Admin has global publication/configuration authority.

### 5.2 Member profile and approval
- Members may view and update their own permitted profile/application data.
- Pending Members may submit required information and view application status; this does not grant protected-module access.
- Community Admin has global account-administration authority.
- **Confirmed approval authority:** Community Admin owns Member approval and may delegate the specific `member.approve` action to a trusted Admin. The grant must be explicit, scoped to the Member-approval work assigned, revocable by Community Admin and recorded in the audit history. Only an Admin with this active grant may approve Members; general Admin status is insufficient. Delegated Admins cannot further delegate this permission.
- HR sees candidate information only as allowed by recruiter visibility, consent and the specific HR grant.
- Mentors, Instructors and Moderators receive only the profile fields needed for assigned work.
- HR and Admin role applications require Community Admin approval. HR approval includes relevant organisation details/verification and explicit recruitment module grants.
- Mentor, Instructor and Volunteer/Moderator access must be explicitly assigned; their precise onboarding/approval workflow remains open.

### 5.3 Learning, practice, assessment and skill evidence
- Approved Members may consume learning content, complete practice, attempt assessments and view their own outcomes.
- Pending Members may read only public blogs, public technical notes and public resources. Courses, learning paths and interactive learning content are not included in the confirmed pending-access allowance unless explicitly approved as public.
- A Member may skip concept-learning content where the learning path permits, but cannot bypass required assessment criteria for a verified skill or badge.
- Instructors may create and maintain assigned learning content. Assessment authoring, grading, overrides and result publication require explicit permissions; they are not implied by the Instructor title.
- HR may use eligible assessment evidence for candidate filtering but cannot edit assessment attempts, grades, evidence or verified-skill status.
- A verified skill/badge requires a real evidence record and defined criteria.

### 5.4 Community participation and mentoring
- Approved Members may create and manage their own permitted contributions and participate in enabled community spaces.
- Volunteers/Moderators may review reports and perform only assigned moderation actions in assigned spaces.
- Mentors may access assigned mentoring records and the minimum mentee details needed for the assignment.
- Mentor access does not imply broad access to a Member's resume, private contacts, home location or recruitment data.
- Moderation decisions and content changes must be traceable. Permanent deletion or account suspension is privileged, not a default Volunteer permission.

### 5.5 Content management and publishing
- Instructors/Content Owners may create and edit assigned drafts and submit content for review.
- Publishing is separate from authoring. A user may publish only when explicitly granted `Pub` for the relevant content type and scope.
- Admins may review/publish only where the corresponding action is delegated. Community Admin has global content authority.
- Apply independent review to restricted or high-impact content where the content policy requires it.

### 5.6 HR recruitment and job descriptions
- HR users may manage JDs belonging to their approved organisation and assigned recruitment scope.
- Raw JD text may be automatically structured, but HR must review and confirm the result before publication. Missing values remain blank or flagged; the system must not invent them.
- Only approved IT-domain vacancies may be published. Software/application-development vacancies are outside the intended scope.
- Published JDs may be shared externally, but links must resolve to the canonical PacketPulse JD page.
- HR can revise deadlines/status and mark a requirement fulfilled, closed, cancelled, paused or expired.
- Reopening a vacancy must preserve the previous version/history.
- HR discovers candidates only through permitted filters and Member visibility/consent. Assessment filtering must distinguish self-declared claims from recorded results and verified skills.
- HR cannot approve Members, alter Member profiles, award badges or change assessment results.

### 5.7 Candidate and personal-data visibility

The following is the initial field-access boundary. Final disclosure must be specified in the candidate-visibility and consent design.

| Data category | Member | HR / Recruiter | Mentor | Instructor | Volunteer / Moderator | Admin | Community Admin |
|---|---|---|---|---|---|---|---|
| Own contact details | V/U — O | Own HR details; candidate contact only with explicit permission | No by default | No by default | No by default | Only if delegated | G |
| Resume / CV | V/U — O | Eligible visible candidates only; permitted purpose | No by default | No by default | No | Only if delegated | G |
| Current / preferred location | V/U — O | Only opted-in recruiter-visible fields | Minimum assigned context if needed | No by default | No by default | Only if delegated | G |
| Home location / alternate contact | V/U — O | No by default | No | No | No | Explicit operational grant only | G |
| Claimed skills | V/U — O | V for eligible candidates, labelled self-declared | Relevant assigned context | Relevant assigned context | No by default | Scoped | G |
| Assessment attempts / outcomes | Own records | Relevant evidence for eligible candidates; read-only | Only if assigned and needed | Assigned learners/results if permitted | No | Scoped | G |
| Verified skills / badges | Own and permitted public status | V for eligible candidate evidence | Relevant assigned context | Assigned assessment scope | No | Scoped | G |
| Employment evidence / certificates | V/U — O | Only with explicit visibility and purpose | No by default | No by default | No | Scoped | G |
| Community contributions | Own; public items per visibility | Public/eligible contributions only | Assigned context | Public/assigned content context | Assigned moderation context | Scoped | G |

**G (global) does not mean unrestricted publication.** Community Admin may administer platform records and exports, but personal-data handling, retention, deletion and disclosure must still follow applicable law and recorded product policy. Authentication secrets and credentials are never ordinary export fields.

### 5.8 Moderation
- Volunteers/Moderators: view reports, triage and perform approved actions within assigned spaces.
- Admins: broader moderation only where delegated.
- Community Admin: global moderation, escalation and policy configuration.
- Member suspensions, role removals, high-impact takedowns and permanent deletion are reserved to Community Admin or a specifically delegated Admin grant.
- Preserve moderation reason, actor, timestamp, affected item, decision and appeal/reversal history.

### 5.9 Platform governance and module configuration
- Community Admin can manage users, roles, approvals, permissions, module availability, content, analytics and Admin delegation across the platform.
- Admins have no global permission authority. They may perform only specific delegated role/module/record actions.
- HR, Mentors, Instructors and Volunteers cannot grant themselves or others elevated permissions.
- Module availability and per-user access are separate controls: a module may be enabled platform-wide while still restricted to approved roles.

### 5.10 Community Operations Centre
Community Admin has global access to the operational workspace, including:
- Internal team, volunteers, responsibilities and contact records.
- Internal resources and operational records.
- Content planning and scheduling.
- Sessions, mentoring, training, webinars and events.
- Finance records and operational finance management.
- Internal notes, meeting records and documentation.
- Blogs, technical notes and other community content operations.
- Internal tasks, ownership, deadlines and team coordination.

Admins may receive delegated access to selected modules, actions and records. Finance, personal/contact data and internal notes are restricted by default. Other roles receive no internal-operations access unless separately delegated.

### 5.11 Analytics
- Community Admin: platform-wide analytics.
- Admin: analytics within delegated scope.
- HR: its organisation's recruitment/JD/candidate workflow analytics.
- Instructor: assigned content/learning measures only when granted.
- Mentor/Moderator: assigned operational measures only when granted.
- Member: own progress and evidence.
- "Most active users" must be measured over a defined period and distinguish meaningful learning, assessment completion and helpful contribution from raw clicks or posting volume.

### 5.12 Exports
- Community Admin can export individual records or batches of platform records and available detail fields for platform administration.
- Admins can export only records/fields within explicitly delegated scope.
- HR can export its own JDs, organisation records and candidate data it is permitted to access.
- Members can export their own profile and personal records through an appropriate self-service route.
- Other roles have no default bulk-export permission.
- Every export records actor, time, scope, filters, data categories and outcome. Downloads require appropriate access controls and expiry.
- Passwords, password hashes, session tokens, API keys, secret keys and other authentication secrets are never exportable.

### 5.13 Audit history
Audit events record actor, action, target, timestamp, result and relevant scope. Sensitive events include approval/rejection, role and permission changes, module configuration, relevant profile/resume access, JD publishing/status changes, moderation, finance changes, exports, deletion and suspension. Community Admin can review global history; Admins can review only delegated scope. Actors cannot silently alter the audit history of their own actions.

## 6. Decision and status register

### Owner-confirmed requirements

- **RMP-01 — Resolved:** Community Admin is the authority for Member approval and may delegate the specific `member.approve` action to a trusted Admin. The grant must be explicit, scoped, revocable by Community Admin and auditable. General Admin status does not include approval rights, and delegated Admins cannot sub-delegate this permission.
- Member approval is mandatory before full protected-module access.
- Pending Members may read public blogs, public notes and public resources only; JD sharing must use canonical PacketPulse links; page visibility is pending RMP-13.
- HR and Admin users require Community Admin approval before their respective access is granted.
- HR recruitment is IT-domain only; software/application-development vacancies are excluded.
- HR can manage JDs, review structured JD formatting, set deadlines and fulfilment status, and reopen/revise a later requirement while preserving history.
- HR candidate discovery supports role, technology/vendor, experience, location and relevant assessment-result filtering.
- Community Admin identity is visible to everyone, with in-platform messaging and official email `packetpulse@outlook.com`.
- Community Admin has global platform and Community Operations Centre authority.
- Admins may receive scoped access to selected operational modules.
- Community Admin can perform individual and batch exports and review platform activity; administrative actions and sensitive exports require traceable history.

### Proposed defaults in this first matrix
- Provide a public Community Admin contact entry point for visitors, with spam controls and a reviewable inbox.
- Use deny-by-default permissions and assigned record/data scopes.
- Separate content authoring from publishing.
- Do not disclose private contact details, home location or alternate contact to HR by default.
- Keep Volunteer moderation scoped and reversible where possible.
- Log sensitive exports; never export authentication secrets.
- Admin permissions are explicitly delegated and do not inherit SuperAdmin authority.

### Open owner decisions

| ID | Decision required | Safe default pending decision |
|---|---|---|

| RMP-02 | Can one account hold multiple roles at once? | Explicit grants only; do not assume automatic privilege union |
| RMP-03 | What approval/eligibility process applies to Mentor, Instructor and Volunteer/Moderator? | Community Admin assigns role and scope explicitly |
| RMP-04 | Can an unauthenticated visitor send an in-platform message to Community Admin? | Public contact entry point with abuse controls; confirm sender-authentication policy |
| RMP-05 | Which exact profile fields can HR see, and which require separate Member consent? | No private contact/home-location/alternate-number disclosure by default |
| RMP-06 | Which Admin grants are delegable, and can an Admin sub-delegate? | Community Admin delegates; Admin cannot sub-delegate by default |
| RMP-07 | What is the approved IT vacancy taxonomy, including DevOps, cloud, automation and adjacent roles? | Clearly in-scope IT infrastructure/operations roles only |
| RMP-08 | Which content types require review before publication, and who can publish? | Author submits; publishing requires explicit grant |
| RMP-09 | Which Member fields and identity/resume checks are mandatory before approval? | Required profile complete; claimed skills remain unverified until evidence |
| RMP-10 | What exactly is included in "every detail" export and what are retention/deletion rules? | Export permitted operational fields; never credentials/secrets; enforce privacy/retention |
| RMP-11 | Which activity events define "most active" and over what periods? | Multiple meaningful measures; avoid a single raw-click ranking |
| RMP-12 | Which finance workflows are in scope: tracking, approvals, budgets, reimbursements, invoices or payments? | Internal finance records until process/authority is specified |\n| RMP-13 | Are published JD detail pages readable to unauthenticated visitors and pending Members, or should the shared PacketPulse link require sign-in/approved Member access? | Keep the canonical PacketPulse URL; do not grant pending Members JD access by assumption; decide public preview vs approved-member gate |

## 7. Validation required before implementation

1. Confirm the open owner decisions or record an accepted default.
2. Map each module/action to actual app routes, APIs, server-side policies and data models.
3. Audit authorization middleware, database policies, storage/download access and background jobs in the application repository.
4. Test direct API and object-ID access, not only hidden UI controls.
5. Test pending, approved, rejected, suspended and deactivated states.
6. Test cross-organisation HR access, candidate consent revocation, Mentor/Instructor scope and delegated Admin boundaries.
7. Test individual/batch export permissions, audit history and secret-field exclusion.
8. Record evidence and acceptance results. Do not mark the matrix implemented or security-validated until the application repository and runtime are inspected.

## 8. Source references

- [Product Guide](../docs/product.md) — product scope, owner decisions and policy.
- [Users, Screens & Page Flows](../docs/user-flows.md) — account journeys, route behaviour, states and workflow acceptance.
- [Design System Laws](Design%20System%20Laws-(Origin).md) — binding cross-product quality and governance.
- Notion [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11), [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c), and [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) — living decisions and evidence status.
