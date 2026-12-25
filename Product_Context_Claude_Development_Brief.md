# PacketPulse Community 2.0 — Product Context & Developer Handover Brief

**Purpose:** A concise orientation and reading order for product and engineering contributors. This brief links to canonical requirements; it does not replace them.

## 1. Product overview

PacketPulse is an IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. Its connected product areas include structured courses and learning paths, technical resources, hands-on labs, assessments and skill evidence, technical Q&A and troubleshooting, articles, groups and events, mentoring, professional identity and connections, and governed IT career opportunities. IT recruitment remains separately bounded by RMP-07's seven approved IT job families.

**Learn → Practice → Prove → Verify → Connect → Get Hired → Grow.**

It serves Members, Mentors/Instructors, HR/Recruiters, Volunteers, Admins and Community Admins. The product combines structured learning, practical labs, assessments, evidence-backed skills, technical knowledge-sharing, mentoring, recruitment and community operations. It is not merely a job portal.

The release objective is one complete production-ready product. Internal development may be iterative; scope must not be silently reduced to an MVP, pilot or partial public release.

## 2. Repository and delivery boundary

The PacketPulse Community 2.0 repository containing this brief is for planning and documentation only. It owns current product requirements, governance, user flows, design standards, engineering guidance and delivery/handoff documentation. Application implementation is maintained separately in the designated repository [`packetpulse-community/packetpulse-site`](https://github.com/packetpulse-community/packetpulse-site), confirmed by the Product Owner on 25 December 2026.

Do not add application source code, runtime configuration or implementation artifacts to this planning repository. Do not inspect or use excluded repositories or files as product, architecture or implementation sources. The legacy `kartik-binzade/packetpulse` repository is explicitly excluded and must not be inspected, copied from or used as a baseline.

The Product Owner/documentation operator and ChatGPT in this workspace do not have access to the application repository. Claude will have direct Git access to `packetpulse-community/packetpulse-site` for repository intake, implementation changes and commits. Do not claim that ChatGPT or this documentation workflow inspected or changed application source. Claude and the Developer jointly assess the target branch, branch-protection/pull-request workflow if applicable, commit identity/attribution and handoff conventions.

Application code changes must not begin until Claude completes the mandatory file-by-file intake of the complete active canonical Git documentation set and latest available dated Notion page/database snapshots stored in Git, directly inspects the designated application repository read-only during intake, assesses snapshot freshness/exceptions, and commits a maintained product-context package there. After the context-complete gate, Claude uses its direct Git access to implement confirmed, ready scope under [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md). Claude and the Developer jointly assess technical feasibility, architecture and repository constraints; Claude remains the implementation owner. The Developer independently validates only after Claude presents completed implementation/evidence; findings return to Claude for correction and the Developer revalidates. This Product Owner direction authorizes Claude to proceed after the context-complete gate without a second kickoff approval or preliminary Developer architecture approval. Owner-reserved decisions still require explicit Product Owner disposition and block only affected features/workflows, not unrelated confirmed work.

### Recommended application Git collaboration workflow — RECOMMENDED / NOT YET APPROVED

For `packetpulse-community/packetpulse-site`, the delivery recommendation is a protected integration/release branch (expected `main`, subject to repository inspection), short-lived Claude-owned feature/fix branches, and one pull request per cohesive work package. Claude authors all implementation and correction commits with truthful identity/provenance, references the owning RMP and acceptance scope, and includes relevant changes, migration, security/privacy/accessibility, test, known-gap and rollback evidence in the PR.

Claude assesses the actual repository/CI and proposes appropriate automated checks; do not assume workflows or check names before inspection. The Developer independently validates the exact PR head SHA against approved requirements and relevant functional, negative, authorization, privacy/security, accessibility/responsive, regression and recovery cases. The Developer records findings but does not modify implementation code. Claude fixes on the same branch; any new head SHA requires Developer revalidation. Recommend merge only after applicable checks pass and Developer approval is recorded for that exact SHA. Claude merges if permitted; if repository rules require another maintainer to merge, that person performs merge-only after Developer sign-off.

If PR enforcement is unavailable, retain the branch-based process and recorded Developer sign-off tied to the exact commit before integration. No self-approval and no Developer-authored implementation fixes. Product Owner approval for policy/scope remains separate.

This is a recommendation, not approved repository policy. Claude and the Developer jointly assess default/base branch, branch protection/rulesets, CI checks, reviewer and merge permissions, commit identity/signing, merge strategy and evidence location. Do not claim application-repository inspection or configuration from this documentation work.

### Responsibility split

- **Product Owner:** approves product scope, policy, consequential decisions, exceptions and release disposition.
- **ChatGPT:** supports product analysis, requirements, architecture/UX guidance, documentation and handoff; it does not own application implementation or code changes.
- **Claude:** owns implementation-level technical feasibility/design needed to deliver approved scope, all application implementation/code changes in the separate application repository, and implementation-side tests and evidence. Claude returns owner-reserved decisions for Product Owner approval.
- **Developer:** independently reviews and validates the completed implementation against approved requirements, architecture, Design System Laws and acceptance criteria. The Developer records findings; Claude owns implementation corrections, followed by Developer revalidation.
- Claude's tests and evidence are not a substitute for independent Developer validation. Product Owner approval remains separate from both.

## 3. Canonical sources and how to use Git and Notion snapshots

Claude has Git access only. Do not instruct Claude to retrieve or inspect live Notion pages; that access is not available to Claude. The dated Notion snapshot under `PacketPulse_Documentation/notion/` is the Notion material available to the Git-only handoff.

Read current content from GitHub `main` and the latest available dated Notion snapshot as two separate source sets. They serve different purposes and must be reconciled, not merged into an assumed single authority.

| Concern | Canonical working Git source |
| --- | --- |
| Product vision, scope and decisions | [Product Guide](PacketPulse_Documentation/docs/product.md) |
| Users, journeys, screens and behavior | [Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md) |
| Roles, permissions and data scope | [Role × Module × Permission Matrix](PacketPulse_Documentation/governance/role-module-permission-matrix.md) |
| Volunteer and CA governance | [RMP-03](PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md) |
| Registration, profile and authentication | [RMP-09](PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md) |
| Learning and courses | [RMP-15](PacketPulse_Documentation/governance/rmp-15-learning-course-management.md) — Admin-managed uploaded video or supported external embeds; MEGA S4 is the preferred conditional object-storage direction, subject to written Service Provider Exception approval and technical validation |
| Practical labs | [RMP-16](PacketPulse_Documentation/governance/rmp-16-practical-labs-lab-management.md) |
| Assessments and skill verification | [RMP-17](PacketPulse_Documentation/governance/rmp-17-assessments-skill-verification-certificates.md) |
| Community Q&A and groups | [RMP-18](PacketPulse_Documentation/governance/rmp-18-community-qa-discussions-groups.md) |
| Mentoring, sessions and events | [RMP-19](PacketPulse_Documentation/governance/rmp-19-mentoring-sessions-events.md) |
| Messaging and notifications | [RMP-23](PacketPulse_Documentation/governance/rmp-23-messaging-notification-centre.md) |
| Community Operations Centre | [RMP-24](PacketPulse_Documentation/governance/rmp-24-community-operations-centre-workflows.md) |
| Automation and workflow governance | [RMP-27](PacketPulse_Documentation/governance/rmp-27-automation-workflow-governance.md) |
| Analytics, Resource Library and Finance technical discussions | [Pending RMP Developer Discussion](PacketPulse_Documentation/governance/pending-rmp-developer-discussion.md) and the RMP-11 Notion snapshot |
| Data governance and privacy | [RMP-26](PacketPulse_Documentation/governance/rmp-26-community-policies-privacy-trust.md) |
| Design and accessibility authority | [Design System Laws](PacketPulse_Documentation/governance/Design%20System%20Laws.md) |
| Applied design specification | [Design System](PacketPulse_Documentation/docs/design-system.md) |
| Engineering quality | [Engineering Quality Guide](PacketPulse_Documentation/docs/engineering-quality.md) |
| Delivery phases and handoff | [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md) |

Use the [Documentation README](PacketPulse_Documentation/docs/README.md) to identify the owning Git source for other topics. Detailed field tables, event definitions, scoring rules, module contracts and acceptance criteria remain in their dedicated current Git specifications.

### 3.1 Source-use contract: current Git documentation

Treat current Git files under `PacketPulse_Documentation/docs/` and `PacketPulse_Documentation/governance/` on `main` as the primary implementation working set. They define the consolidated, version-controlled requirements, constraints, role/action/record permissions, approved journeys, design authority, engineering expectations and acceptance criteria. Read each complete relevant file individually. Follow each document's status labels: CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW, PARTIALLY RESOLVED or RESOLVED. A recommendation is not an approval, and a documented requirement is not proof of implementation.

### 3.2 Source-use contract: Notion exports stored in Git

The files under `PacketPulse_Documentation/notion/YYYY-MM-DD/` are immutable point-in-time exports from the live Notion workspace. Use them to:

- verify what a Notion page contained at the recorded export time;
- inspect explicit Product Owner decisions, approval wording, decision rationale and unresolved questions captured in that page;
- compare Notion page last-edited metadata and source IDs with the canonical Git specification;
- identify drift, omitted decisions, stale Git wording, missing pages and documentation gaps;
- inspect the Document Hub registry for the Notion document inventory/lifecycle and the tracker export for task status, owner-approval requirements, priorities and evidence references.

Do not use the dated snapshots as live Notion access, do not assume they auto-update, and do not edit an old snapshot to make it appear current. Read the snapshot's `00-index/EXPORT-MANIFEST.md` first. It records the source date, page inventory, database exports, known omissions and connector limitations. The current `2026-12-22` export is marked PARTIAL; assess the recorded attachment and retrieval exceptions for relevance to the work package rather than claiming full source coverage.

The JSON Document Hub export is a source inventory, not a requirements specification. The JSON Documentation Readiness & Decision Tracker export is a point-in-time work/status/evidence register, not the full requirements source, not an approval by itself, and not evidence that implementation or validation has occurred. Read the linked canonical requirement page for actual requirements. Use the schema export to interpret tracker property meanings; do not infer missing business rules from database fields.

### 3.3 Conflict, freshness and authority handling

The live Notion workspace remains the Product Owner's current decision workspace, but Claude cannot query it directly. The dated export is evidence of what was retrieved at that time, not proof that no later Notion change exists. Record the snapshot date, its Git commit/HEAD, page ID, page last-edited time and retrieval metadata in the context intake ledger.

When the snapshot captures an explicit owner-approved decision that is not yet reflected in the canonical Git specification, do not disregard it merely because Git is behind. Record the mismatch and decision evidence, map the impact, and request the authorised documentation reconciliation where needed. Do not independently rewrite the planning repository or Notion. A newer page edit, a RECOMMENDED proposal, a tracker task status or an unverified page does not by itself establish owner approval.

If approval wording, source freshness, page identity, attachment coverage or precedence is ambiguous, record the exact conflict and source links and return it to the Product Owner. Block only the affected requirement/workflow; continue unrelated confirmed work where dependencies permit. Never silently choose a side, convert a recommendation to CONFIRMED, or invent a missing decision.

A refreshed Notion export must be prepared by the Product Owner/documentation operator with live Notion access and committed into a new dated folder. Claude must not attempt to bypass this boundary by searching for live Notion access. Until a refreshed snapshot is supplied, flag any suspected post-snapshot decision as a freshness limitation.

### 3.4 Mandatory source files for Claude intake

1. Current canonical Git sources under `docs/` and `governance/`, inventoried from the [Documentation README](PacketPulse_Documentation/docs/README.md).
2. [Notion export rules](PacketPulse_Documentation/notion/README.md).
3. The latest dated Notion [export manifest](PacketPulse_Documentation/notion/2026-12-22/00-index/EXPORT-MANIFEST.md), followed by the relevant page exports in that snapshot.
4. The Document Hub and Documentation Readiness & Decision Tracker JSON exports and their schema notes under `PacketPulse_Documentation/notion/2026-12-22/07-registers-and-trackers/`.
5. The current delivery gate in [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md).

If a later dated snapshot exists, use the latest one and still inspect its completeness/exception notes. Preserve and do not modify earlier snapshots.

### 3.5 Mandatory file-by-file intake and application-repository context

Claude must read the complete active/current product documentation file by file before changing application code. Begin with this handover brief, the Documentation README and the Notion README/manifest; then inventory and read every active/current canonical Git file under `PacketPulse_Documentation/` individually, including all current RMPs and supporting product, flow, governance, permission, design, engineering-quality, privacy/security/data, delivery and developer-assessment documents. Read the relevant dated Notion page exports separately, not in place of their canonical Git specifications. Read the tracker JSON separately for status/evidence context, not as requirements. Do not substitute summaries, excerpts, search results or previous chat context for the full documents. Record each file's path/blob SHA/topic/RMP/read status/date and each Notion page ID/URL/source last-edited time/snapshot folder/retrieval metadata. Record every exception, conflict or unresolved item.

Claude must then inspect the currently designated application repository read-only before coding and create or update a version-controlled product-context package inside that application repository, using its existing documentation conventions (for example, docs/project-context/ if no suitable location exists). The package must include a context index, complete source-intake ledger, product/domain map, requirements and module traceability, user-flow/permission/UX map, as-is architecture map, open/decision register and implementation/acceptance plan. Link to canonical sources rather than copying whole specifications; keep the context updated as requirements, decisions, architecture and implementation change.

**Navigation ownership:** Claude owns the implementation-level information architecture and complete screen/route map derived from the approved [Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md), Product Guide, permission matrix and applicable RMPs. The application-repository context package must include stable screen IDs, route paths, screen/parent-child hierarchy, audience/account-state navigation presentation, protected-route permission mapping, responsive desktop/mobile navigation, breadcrumbs/back/history/deep links, nested drawers/sheets/dialogs, context preservation and route-to-requirement/test traceability. The current user-flow specification is the source requirement, but it is not yet a complete implementation route catalogue. Claude must fill that implementation map during context intake and design; do not ask the Product Owner to draw every page or menu.

**Build-start rule:** when the full active-source intake is complete (or documented exceptions have assessed impact), the latest available Notion snapshot and tracker exports have been reconciled with canonical Git, the application repository baseline is documented, the context package is committed, and the first work packages are mapped to confirmed requirements and acceptance evidence, Claude begins building the confirmed scope. This Product Owner direction authorizes Claude to proceed after that gate without a second kickoff approval or preliminary Developer architecture review. Any owner-reserved decision still requires explicit Product Owner disposition; it blocks only the affected feature or workflow, not unrelated confirmed work.

## 4. Product governance and security baseline

Roles are Member, HR/Recruiter, Mentor/Instructor, Volunteer, Admin and Community Admin/SuperAdmin (CA). One account may hold multiple approved roles, with separate scoped grants. Fresher and Experienced Professional are Member categories, not roles. There is no separate Moderator role.

Current governance limits: exactly one initially provisioned CA, maximum five active CAs and maximum ten active normal Admin appointments. CA controls Admin grants; every grant defines module, action and data/record scope. Admin status never implies blanket access or sub-delegation. Sensitive data and Finance require explicit grants.

HR uses an isolated, non-public route and requires CA approval. Recruitment is IT-only. Mentor/Instructor is one combined CA-designated role with assigned learner/session scope. Volunteer access requires Approved Member eligibility, CA appointment and required onboarding; moderation actions are individually scoped.

All authorization and privacy boundaries must be enforced server-side. UI visibility is not a security control. Apply least privilege, explicit consent where required, auditability, secure file handling and the approved data lifecycle.

## 5. Confirmed product requirements and unresolved work

- **RMP-07:** seven approved IT recruitment job families; free-text designations and optional specialization/seniority; exclude pure software/application development and include infrastructure-focused DevOps/SRE.
- **RMP-09:** two-stage Member registration/profile flow; separate email and phone OTP verification before review; Stage 2 resume required, parsing optional with Member review; protected access requires approval. The dedicated RMP-09 specification owns exact fields and authentication rules. Session policy: no inactivity-based expiry; 48-hour absolute lifetime for every authenticated account category. Show one server-driven in-app warning 10 minutes before expiry, recorded in the RMP-23 Notification Centre; contextual save/review and early password+MFA reauthentication; no extension or grace period; preserve only server-confirmed work. See RMP-09/RMP-23 and User Flows.
- **RMP-10:** controlled operational exports and CA-approved Member deletion; live-system removal and 90-day purge requirements apply. See the dedicated data-governance source.
- **RMP-11:** all qualifying activity remains eligible regardless of age; qualifying data must become available in real time after source-record persistence, without batching/deferment. Confirmed weights are Learning 30%, Practical Labs 40%, Assessments 25%, Helpful Technical Contributions 5%. CA controls publication; published leaderboards are for signed-in Members and show only the approved limited display fields. Claude must provide implementation-level technical proposals for unresolved scoring normalization, event values, upload constraints and measurable freshness options; Product Owner approval is required for reserved choices. The Developer independently reviews and validates the implemented design and behavior afterwards.
- **RMP-12:** Finance remains OPEN/partially resolved. CA owns Finance; optional Admin dashboard access is read-only and explicitly granted. Claude's implementation-level provider/route/reconciliation/technical assessment and proposal, followed by Product Owner decisions on provider, routes, tax/invoices, refunds and chargebacks, are required before implementation of those choices. The Developer reviews and validates the resulting implementation afterwards.
- **RMP-13:** public-safe JDs are readable by visitors and Pending Members without HR contacts; only Approved Members see contacts and apply. Server-side redaction is required.
- **RMP-15:** Admin-managed recorded-session media supports both uploaded video and supported external embeds, with minimal authoring inputs and inherited course/topic metadata. MEGA S4 is the Product Owner's preferred conditional object-storage direction; MEGA Pro Lite (750 GB / 12 TB Cloud Drive transfer as quoted) is not purchased. The 12 TB Cloud Drive transfer is not S4 egress. Written MEGA Service Provider Exception approval, exact plan/quota confirmation and Claude's technical validation are mandatory before Member-facing production use. See the canonical RMP-15 specification. The consolidated MEGA/S4 assessment and Developer status update are scheduled for the end of project completion, after Claude's implementation handoff; this is not an immediate blocker for unrelated development. Keep the storage adapter provider-neutral and do not activate Member-facing S4 delivery until contractual, quota, security/performance and independent validation gates are satisfied.
- **RMP-18:** Confirmed scope is a forum-first technical Q&A capability (native groups/WhatsApp sync are out of scope), with Draft → Open → Closed → Archived lifecycle, separate Unanswered/Answered/Solved resolution, single-level comments, owner-selected accepted answers, positive Helpful votes, scoped moderation/reporting/appeals and privacy/access rules in the canonical RMP-18. **On 25 December 2026, the Product Owner approved the content withdrawal/removal/archive policy:** author removal requests with review; archive only Closed questions under CA or exact-grant RMP-08 Admin authority; restore to Closed; CA final authority for permanent removal with exact-grant Admin execution only where explicitly delegated; never Volunteer permanent deletion; no visible [Content removed] label, tombstone, placeholder or stub; omit removed item entirely from all Member/public-facing surfaces; dependency review for each answer/comment rather than automatic cascade; clear accepted-answer state after hide/removal/material technical edit; generic Former Member attribution for lawfully retained contributions after account deletion; and a restricted removal ledger replayed before affected backups/replicas return to service. RMP-10 remains unchanged: CA-approved Member account deletion, live account/profile removal, existing 90-day deletion-audit/backup boundaries, reapplication of deletion records before restore, CA-only human access to retained post-deletion records/restoration. **Do not infer a new fixed retention duration for individual forum content or report evidence**; Claude must map content/media/index/cache/notification/evidence/backup retention to the existing RMP-10 schedule and return any policy conflict to the Product Owner. See RMP-18 and User Flows.
- **RMP-17:** Confirmed: taxonomy **Technical Domain → Discipline/Subject Area → Canonical Skill → Observable Competency Statements**; four per-skill levels **L1 Foundation / L2 Working / L3 Advanced / L4 Expert**; and seven initial domains **Network Engineering & Connectivity; Network Security & Secure Access; Systems & Compute Infrastructure; Virtualisation, Storage & Data-Centre Operations; Cloud & Platform Infrastructure; Infrastructure Automation, DevOps & SRE; IT Support, Endpoint & Service Operations**. These domain names must not be silently renamed or treated as RMP-07 recruitment families. RMP-17 contains a **RECOMMENDED v0.2 catalogue**: 52 candidate canonical skills with scope boundaries, 22-skill core subset for detailed review, four anchor L1–L4 examples, evidence safeguards, recruitment crosswalk and cross-RMP mappings. All individual skills, IDs, detailed criteria, 22-core prioritisation and release coverage remain RECOMMENDED/OPEN; no Member-facing verification may be created from the draft. **The Developer owns the RMP-17 technical review before detailed catalogue approval and reports findings/recommendations directly to the Product Owner.** The review covers merge/overlap, IDs/lifecycle, per-skill criteria/evidence/assessment mapping, full-release coverage and unsupported evidence routes—especially because RMP-16 is logical-only and does not provide real VM/cloud/endpoint execution or arbitrary script execution. Do not treat the catalogue as approved or silently change the seven domains. After the Product Owner approves the detailed requirements, Claude owns architecture/design and application implementation; the Developer independently validates the completed implementation and reports results to the Product Owner. No external competency framework is adopted. See the canonical RMP-17 specification.
- **RMP-23:** The in-app Notification Centre is the canonical notification history. A new essential, session-scoped `session.expiry_warning` event is confirmed once per authenticated session at 10 minutes before the server-authoritative expiry timestamp; this warning is in-app only and does not authorise external channels.
- **RMP-24:** Community Operations Centre detailed workflows remain OPEN/recommended pending Product Owner review.

Use the existing tracker for current task states. Do not copy task lists or invent statuses in this brief. A confirmed requirement is not proof of implementation.

## 6. Design-system authority and delegated work

The active [Design System Laws](PacketPulse_Documentation/governance/Design%20System%20Laws.md) govern design and UX. Apply mobile-first responsive design, WCAG 2.2 AA, the approved 4px spacing base, semantic tokens and responsive reflow at 320 CSS pixels. Do not require a separate full-page 200% browser-zoom checkpoint; retain text-resizing support required by WCAG 2.2 AA.

The Product Owner has delegated routine design-system foundation, token, theme, typography-detail, layout and component decisions to Claude after the Phase 3 briefing and complete handoff. This includes implementation-level route/screen architecture and navigation design within the already-approved user journeys: page/route hierarchy, screen IDs, menu groupings, responsive desktop/mobile navigation, breadcrumbs/back/history/deep links and nested surfaces. Preserve the approved brand direction, Poppins + Roboto pairing, logo/favicon assets, 4px base, accessibility constraints and token architecture. The Product Owner retains authority over product scope, new capabilities, materially changed user journeys, audience/access rules, privacy, permissions, security policy, core technology choices, Finance/provider decisions and other consequential owner-reserved matters. Navigation visibility is never a substitute for server-side authorization. Claude must record any material product-level gap and return it for owner disposition rather than inventing a new journey or access rule.

## 7. Engineering and change-control expectations

- Treat the current Product Guide, User Flows, permission matrix, RMPs, Design System Laws and Engineering Quality Guide as the requirements baseline.
- Keep one source of truth per topic; link instead of copying.
- Distinguish CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW, PARTIALLY RESOLVED and RESOLVED.
- Claude's technical recommendations do not approve product policy. Return owner-reserved decisions to the Product Owner.
- Use the existing Notion Documentation Readiness & Decision Tracker; do not create a parallel tracker.
- Do not modify GitHub or Notion without explicit Product Owner authorization.
- Claude has no live Notion access: after an owner-authorized planning-document change, Claude may update only the authorized Git source and must provide the exact proposed Notion delta and tracker impact to the Product Owner/documentation operator. That operator updates live Notion and the existing tracker, prepares a new dated snapshot, and verifies both systems. Do not assume synchronization or edit a dated snapshot to simulate it.
- Keep active documents limited to current requirements and specifications. Replace superseded text; do not append decision histories, changelogs or outdated alternatives.
- Keep requirements, technical design, implementation and validation separate.
- Maintain the file-by-file product-context package inside the separate application repository; keep its source snapshot, intake ledger, requirement traceability, decision register and as-built architecture current as implementation proceeds.
- Begin code changes only after the context-complete gate in Delivery & Handoff is satisfied. Claude owns implementation; Developer independent validation remains after completion.
- Report only implementation and test results supported by direct evidence.