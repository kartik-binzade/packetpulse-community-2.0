# PacketPulse Community 2.0 — Delivery & Handoff

**Status:** Active delivery and readiness plan  
**Purpose:** Define the route from approved product requirements to a complete production release and verified handoff.

## 1. Delivery objective

Deliver one complete, production-ready PacketPulse Community 2.0 release. Internal work may be iterative, but the public product is not scoped as an MVP, pilot or partial release.

This repository is for planning and documentation only. It owns requirements, governance, design and engineering guidance, delivery planning and handoff material. Application implementation is maintained separately; do not place application source code or runtime configuration in this repository.

## 2. Canonical sources and delivery control

Use the owning source for each topic:

- [Product Guide](product.md) — product intent, scope and confirmed product decisions.
- [Users, Screens & Page Flows](user-flows.md) — journeys, screens, routes, states and workflow acceptance.
- [Role × Module × Permission Matrix](../governance/role-module-permission-matrix.md) — roles, actions, record scope and authorization boundaries.
- [Individual RMP specifications](../governance/) — detailed module requirements and acceptance criteria.
- [Design System Laws](../governance/Design%20System%20Laws.md) and [Design System Specification](design-system.md) — design-system and UX authority.
- [Engineering Quality Guide](engineering-quality.md) — cross-cutting engineering, testing and quality requirements.
- [Pending RMP Developer Discussion](../governance/pending-rmp-developer-discussion.md) — technical assessments and remaining Product Owner decisions.
- [Critical RMP Prioritisation](../governance/critical-rmp-prioritisation.md) — recommended sequencing; recommendations remain unapproved until the Product Owner confirms them.

The existing [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) remains the single live project tracker for the Product Owner/documentation operator. Claude has Git access only and must use the latest dated JSON export under [the Notion snapshot folder](../notion/2026-12-22/07-registers-and-trackers/) for point-in-time task status, priority, owner-approval flags and evidence references. The tracker is not a requirements specification or proof of implementation. Do not create another roadmap or task database.

### 2.1 Designated application repository and access boundary

**CONFIRMED 25 December 2026:** The designated application/implementation repository is [`packetpulse-community/packetpulse-site`](https://github.com/packetpulse-community/packetpulse-site), and Claude's direct Git access for intake, implementation and commits is confirmed. The target/base branch, branch-protection/PR workflow, commit identity/attribution and validation handoff conventions remain for Claude and the Developer to assess and record before implementation.

- `kartik-binzade/packetpulse-community-2.0` remains the planning/documentation repository only. Do not place application code or runtime configuration here.
- `kartik-binzade/packetpulse` is the legacy platform/repository and is excluded completely. Do not inspect it, copy from it, or use it as a product, architecture or implementation source.
- The Product Owner/documentation operator and ChatGPT in this workspace do not have access to `packetpulse-community/packetpulse-site`. Claude will have direct Git access to the application repository for its required read/intake work and implementation commits. Do not claim that this assistant or the documentation workflow inspected or changed application source.
- **Implementation ownership:** Claude owns technical design and all feature implementation/code changes in `packetpulse-community/packetpulse-site`, plus implementation-side tests and evidence. Claude and the Developer jointly assess repository constraints, technical feasibility, architecture, delivery risks and implementation choices. Claude's Git access supports its implementation ownership.
- Claude and the Developer must assess the target branch, branch-protection/pull-request workflow if applicable, commit identity/attribution and validation handoff conventions. The recommended workflow is documented below as RECOMMENDED / NOT YET APPROVED; these operational details do not make the Developer the feature implementer.
- **Independent validation remains separate:** after Claude completes and presents its implementation and test evidence, the Developer independently reviews and validates it. Findings return to Claude; Claude makes the corrections; the Developer revalidates. The Developer must not silently become the feature implementer or alter Claude's work before the independent review and then present that as independent validation.
- If repository protections or branch policies constrain Claude's direct commits, Claude and the Developer must assess and document the supported branch/PR workflow while preserving independent Developer validation. Return any material access or governance blocker to the Product Owner; do not silently reassign feature implementation to the Developer.

**Current status:** repository identity CONFIRMED; Claude's direct Git access for intake and implementation CONFIRMED; target branch, branch-protection/PR workflow if applicable, commit attribution and handoff conventions PENDING CLAUDE + DEVELOPER ASSESSMENT. This documentation workflow has not inspected or changed application source.

### 2.1.1 Product Owner-approved application Git collaboration workflow — CONFIRMED 30 December 2026

**Status: CONFIRMED — Product Owner approval on 30 December 2026.** This workflow applies only to `packetpulse-community/packetpulse-site`. Claude's direct Git access and implementation ownership remain confirmed. This approves the collaboration and validation controls, not any claim that application-repository settings have already been inspected or configured.

1. **Protected integration branch.** Treat `main` as the integration/release branch, subject to Claude confirming the repository's actual default branch and deployment model. Recommend no routine direct feature pushes to `main`, no force-push and no branch deletion that bypasses an open PR. Enable branch protection/rulesets where the repository's GitHub plan and permissions support them.
2. **Claude-owned short-lived branches.** Claude creates a branch from the current integration branch for each cohesive feature, fix or technical work package. Suggested names: `feat/rmp-17-skill-catalogue`, `fix/rmp-09-session-policy`, `test/rmp-16-lab-validation`, `chore/build-pipeline`. Avoid mixing unrelated RMPs in one PR unless a documented dependency requires it.
3. **Claude-authored commits and traceability.** Claude makes all implementation and correction commits. Use small, reviewable commits with a consistent prefix such as `feat(RMP-17): ...`, `fix(RMP-09): ...`, `test(RMP-16): ...` or `refactor(...): ...`. Preserve truthful author/committer identity and commit provenance; do not use shared credentials or attribute commits to the Developer when Claude made them. Each PR/commit should reference the owning RMP, approved decision/source and acceptance scope.
4. **Pull request as the validation boundary.** Claude opens a PR into the integration branch when the work package is ready for independent validation. The PR describes scope, RMP/source links, affected journeys/routes/modules, acceptance criteria, data/schema migrations, security/privacy/accessibility impact, automated test results, manual test notes, known limitations and rollback/recovery considerations. Keep unrelated changes out of the PR.
5. **Automated checks.** Claude assesses the actual stack and CI capability, then proposes appropriate reproducible checks (for example lint/format, type/build, unit, integration, end-to-end, migration and dependency/security checks). Require applicable checks to pass before merge where repository controls support it. Do not invent the current test stack, workflows or required-check names before inspecting the repository.
6. **Independent Developer validation.** The Developer validates the exact PR head commit against approved RMP requirements and acceptance criteria, including relevant positive, negative, role/permission, privacy/security, responsive/accessibility, regression and recovery cases. The Developer reviews/runs tests and records evidence on the PR or linked validation record; the Developer does not commit fixes or modify Claude's implementation.
7. **Correction and revalidation loop.** The Developer reports findings as review comments or a change request. Claude makes the corrections on the same branch and pushes new commits. Any new head commit invalidates the previous validation of that exact commit; the Developer rechecks affected and regression-critical scope and records the validated commit SHA.
8. **Merge gate.** Merge only when the applicable automated checks pass and the Developer records independent approval for the exact head SHA. Claude performs the merge where repository permissions permit. If GitHub rules require a separate maintainer to press Merge, that person performs only the merge operation after the recorded Developer approval; they do not take over implementation. Product Owner approval remains separately required for any owner-reserved policy/scope decision.
9. **Release and audit evidence.** Record PR URL, base/head branch, final head and merge SHAs, Claude commit identity, CI results, Developer validator, validation date, findings/corrections and any approved exception. Deployment/release controls remain governed by the delivery/release plan and are not defined by this branch recommendation.

**Fallback if PR enforcement is unavailable:** retain the same branch-based workflow and a recorded Developer sign-off tied to the exact commit SHA before integration. Do not silently replace independent validation with Claude self-approval or Developer-authored code changes.

**Items for joint technical assessment:** confirm actual default/base branch; whether `main` is already protected; GitHub ruleset/branch-protection capabilities and reviewer permissions; whether Developer can approve but not push; CI workflows and required checks; merge permissions/strategy; commit-signing/identity constraints; and the evidence location. Keep each implementation choice RECOMMENDED until the actual repo is inspected and Product Owner dispositions any governance choice requiring approval.

**Policy status:** CONFIRMED by Product Owner on 30 December 2026. **Repository implementation status:** PENDING CLAUDE + DEVELOPER ASSESSMENT. Claude and the Developer must inspect the actual application repository and establish the default/base branch, available protection/rulesets, required CI checks, reviewer/merge permissions, commit identity/signing, merge strategy and evidence location. Adapt only where actual platform constraints require it and return any material change to the Product Owner. No application-repository setting, branch, CI workflow or test is claimed to have been inspected or configured by this documentation update.

### 2.2 Source-use contract for the Git-only Claude handoff

- **Canonical current Git documentation** under `docs/` and `governance/` is Claude's primary working specification for product scope, confirmed requirements, journeys, role/action/record permissions, design laws, engineering constraints and acceptance criteria. Claude must read the complete relevant files from `main`.
- **Dated Notion exports at `notion/YYYY-MM-DD/`** are point-in-time snapshots of the live Notion workspace. Claude uses them to verify captured Product Owner decisions and their explicit status/rationale, source page identity and last-edited metadata, detect drift against Git, and identify missing or newer owner decisions that need reconciliation. They are not live Notion access and do not auto-update.
- **Document Hub JSON** is a snapshot of Notion's document inventory and lifecycle metadata. **Documentation Readiness & Decision Tracker JSON** is a snapshot of tasks, workstream status, owner-approval requirements, priorities and evidence references. Neither database export replaces the owning RMP or proves implementation/validation. The schema export explains the database properties.
- Read [Notion README](../notion/README.md) and the latest [snapshot manifest](../notion/2026-12-22/00-index/EXPORT-MANIFEST.md) before reading page exports. The 22 December 2026 snapshot is marked PARTIAL and contains one known attachment exception. Assess its impact for the affected work; do not claim full Notion export coverage.
- The Product Owner/live Notion workspace remains the current decision workspace. A dated snapshot proves only what the connector returned at its recorded retrieval time. An explicitly owner-approved Notion decision captured in the snapshot must not be ignored merely because Git has not caught up. Record the mismatch and source evidence; do not independently rewrite planning docs or upgrade recommendations to approval. A newer page timestamp, tracker status or RECOMMENDED text alone does not establish approval.
- Where approval, freshness or precedence is unclear, record the exact sources and return the issue to the Product Owner. Block only the affected feature/workflow; unrelated confirmed work may proceed. Claude must not attempt to access live Notion. A refreshed export must be prepared by the Product Owner/documentation operator with live access and committed into a new dated folder.

## 3. Decision and readiness rules

Keep the following states distinct:

- **CONFIRMED:** explicitly approved by the Product Owner.
- **RECOMMENDED:** proposal only; not approved.
- **OPEN:** decision outstanding.
- **PENDING DEVELOPER REVIEW:** technical assessment or implementation recommendation required.
- **PARTIALLY RESOLVED:** some decisions are confirmed while material questions remain open.
- **RESOLVED:** no material decision remains open within the stated scope.

A technical recommendation does not approve product policy. Technical feasibility does not authorize a product change. A documented requirement does not prove implementation. Do not pass unresolved in-scope decisions to implementation as if they were approved.

### Delivery ownership

- **Product Owner:** owns product scope, policy and consequential decisions; approves reserved choices, exceptions and release disposition.
- **ChatGPT:** supports product analysis, requirements, architecture/UX guidance, documentation and handoff. It does not own application implementation or code changes.
- **Claude:** owns implementation-level technical feasibility/design and all feature implementation/code changes in the designated application repository, plus implementation-side tests and evidence. Claude and the Developer jointly assess repository constraints, feasibility, architecture, risks and the authorized execution/commit workflow. Claude returns product-policy or other owner-reserved decisions for Product Owner approval; it does not decide them independently.
- **Developer:** independently reviews and validates Claude's completed implementation against approved requirements, architecture, Design System Laws, security/privacy expectations and acceptance criteria. The Developer records findings; findings go to Claude, who owns the implementation corrections; the Developer then independently revalidates. Claude and the Developer jointly assess feasibility and technical constraints, but Developer validation remains independent and occurs after Claude's implementation.
- **Evidence boundary:** Claude's test results are implementation evidence, not independent validation. Developer review/validation results must be recorded separately. Neither replaces Product Owner approval where it is required.

## 4. Delivery phases and gates

### Phase 0 — Confirm release scope and owner decisions

- Read the current canonical Git Product Guide, User Flows, permission matrix, applicable RMP specifications and Design System Laws.
- Review the latest available Notion snapshot manifest, relevant page exports and tracker JSON for owner decisions, OPEN/Waiting for Owner/Waiting for Developer work and source freshness. The live Notion workspace is not accessible to Claude.
- Obtain Product Owner decisions for policy, workflow, privacy, permissions, security and consequential user-facing behavior.
- Where a requirement is intentionally deferred, record the approved scope boundary in its owning specification and update the existing tracker.
- Keep recommended priorities separate from approved release scope.

**Exit gate:** all owner decisions affecting the agreed initial delivery scope are confirmed, or have an explicit Product Owner-approved deferral with a clear boundary.

### Phase 1 — Complete and reconcile requirements documentation

- Ensure each topic has one canonical Git document and an identified live Notion source/page ID where applicable; record its export in the dated Notion snapshot.
- Reconcile the latest available dated Notion page export with the versioned canonical Git specification. The Product Owner/documentation operator maintains live Notion and prepares refreshed snapshots; Claude reads snapshots only. Do not edit or rewrite dated exports. Any required planning-document or Notion change still follows explicit Product Owner authorization.
- Complete the product, role/permission, user-flow, design-system, accessibility, security/privacy, data-lifecycle, quality, delivery and acceptance requirements for the agreed release scope.
- Replace superseded wording and remove duplicated or obsolete active guidance.
- Link developer-facing summaries to detailed specifications instead of reproducing their content.
- Update the existing tracker with current status, priority, owner decision requirements and evidence references.

**Exit gate:** each release requirement can be traced to its owning specification, user flow, permission/data rule and acceptance evidence.

### Phase 2 — Claude's mandatory file-by-file product-context intake

Claude owns this phase. It is the required first activity in the application handoff, before application code changes or feature implementation.

- Capture the current planning/documentation repository, main branch and exact HEAD commit SHA as the Git source snapshot.
- Start with the root Product Context & Developer Handover Brief and the Documentation README. Use the documentation map to inventory every active/current product, flow, governance, RMP, permission, design, engineering-quality, privacy/security/data, delivery, acceptance and developer-assessment file under PacketPulse_Documentation.
- Read the complete content of every inventoried active file individually, one file at a time. Do not substitute handover summaries, excerpts, search results, prior conversation memory or selected lines for the full file. Track each file's path, blob SHA, topic/RMP IDs, full-read status/date and exceptions.
- Read the corresponding Notion page exports in the latest dated Git snapshot separately from the canonical Git specifications, including the Document Hub and tracker JSON exports and schema notes. Record page IDs, source URLs, page last-edited timestamps, snapshot/retrieval dates and material differences. Claude cannot retrieve live Notion. Check the export manifest for truncation/attachment/coverage limitations; where the snapshot may be stale or incomplete for the affected work, record the limitation and request a refreshed export through the Product Owner/documentation operator.
- Exclude superseded or archived requirements from current policy. Do not use any retired or unrelated application repository as an implementation source.
- Reconcile all source requirements into CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW, PARTIALLY RESOLVED and RESOLVED categories. Record contradictions, dependencies, missing details and owner decisions with links to the owning source. Never silently resolve a conflict or upgrade a recommendation to an approval.
- Using its direct Git access, Claude inspects the designated `packetpulse-community/packetpulse-site` repository as the read-only Phase 2 intake: repository instructions, README, structure, framework/runtime, architecture, modules, data model, APIs, authentication/authorization, tests, design system, integrations and deployment/operations. Claude and the Developer jointly assess repository constraints, target branch, branch-protection/pull-request workflow if applicable, commit identity and delivery conventions before implementation. After the context-complete gate, Claude uses its Git access to implement and commit confirmed scope. Do not inspect the excluded legacy `kartik-binzade/packetpulse` repository.
- Create or update a maintained, version-controlled product-context package inside the application repository, following its existing documentation conventions. If there is no suitable location, use a clear project-context directory such as docs/project-context/.

The application-repository context package must include a context index, file-by-file intake ledger, product/domain map, requirement-to-source and requirement-to-module traceability, user-flow/permission/UX map, implementation-specific screen/route inventory and navigation hierarchy, observed application architecture map, confirmed/open/conflicting decision register and implementation/acceptance plan. The navigation map must trace screens/routes to canonical journeys and owning RMPs, include stable IDs, route paths, parent-child relations, approved audience/account-state presentation, protected-route permissions, responsive desktop/mobile patterns, breadcrumbs/back/history/deep links, nested surfaces and context preservation. Link to canonical requirements rather than copying full specifications. Record source paths, page IDs, commit/blob SHAs and read timestamps; do not store secrets or unnecessary personal data.

**Exit gate:** all active canonical Git files have a full-read record or a documented exception whose impact is assessed; the latest available dated Notion page exports and both database exports are checked; the snapshot manifest's coverage/attachment limitations are assessed for the intended work packages; the application repository has been inspected; material conflicts and owner decisions are recorded; the context package is committed and internally consistent. No application feature code is changed during this intake phase.

### Phase 3 — Context reconciliation, technical design and implementation start gate

After the file-by-file intake, Claude must complete the implementation design for the first confirmed work packages. It must cover:

- Application boundaries and service responsibilities.
- Logical data model, relationships, constraints and data lifecycle.
- API contracts, validation, error behavior, state transitions and idempotency.
- Identity, authentication, authorization and server-side permission enforcement.
- File upload, private evidence storage, access and retention.
- External integrations, notifications and payment boundaries.
- Observability, audit events, backup, recovery and operational controls.
- Performance, scalability, accessibility, security and privacy requirements.
- Deployment environments, configuration and release/rollback controls.
- Implementation-specific information architecture: screen/route inventory, route hierarchy, role/account-state navigation presentation, responsive navigation, deep linking, back/history, nested page behavior and traceability to approved journeys.

Claude resolves routine engineering details autonomously within the confirmed technology baseline and owner-approved constraints. It records material decisions/ADRs, dependencies, threat model, data-flow/privacy analysis, test strategy and operating runbooks. It must return only product-policy, permission, privacy/consent, provider/channel, material-cost, core-stack or other owner-reserved decisions to the Product Owner. Routine technical design does not require preliminary Developer approval.

The context-complete implementation gate requires:

- full-read intake coverage for the active/current product-documentation inventory, with any exception and its impact explicitly recorded;
- latest available Notion page snapshots and tracker JSON reconciled separately from canonical Git, with freshness and manifest exceptions assessed;
- every confirmed first-work-package requirement mapped to its canonical source, user flow, permission/data rule, application module and acceptance evidence;
- open decisions, assumptions, conflicts and dependency blockers recorded with owner and affected scope;
- the application repository's as-is architecture documented;
- the application-repository context package committed and ready for ongoing maintenance;
- technical design and implementation sequence sufficiently defined for the first confirmed work packages.

**The Product Owner has directed Claude to begin building after this gate. No second kickoff or preliminary Developer architecture/feasibility approval is required for already-authorised scope.** Claude starts with confirmed, implementation-ready work. An unresolved owner decision blocks only the affected feature, workflow or data use; unrelated confirmed work may proceed where dependencies permit. This does not waive Phase 0 owner decisions, authorize policy by implication, or permit an unresolved feature to be implemented using an assumed policy.

The handoff briefing must establish the planning Git HEAD and latest Notion snapshot used (including its date/manifest and known exceptions), where the maintained application-repository context lives, the completed intake ledger, the first implementation work packages, open decisions and escalation route, test/evidence expectations, and the Developer's later independent review responsibilities. The briefing records readiness and handoff; it is not a new preliminary Developer design gate.

**Exit gate:** the application context-complete checklist is satisfied, the first implementation work packages are mapped to approved requirements and acceptance evidence, and Claude can proceed directly to Phase 4 for confirmed scope.
### Phase 4 — Claude-owned separate application implementation

Application implementation occurs in the separately maintained application repository/repositories, not in this planning/documentation repository. Claude is the implementation owner.

After the Phase 3 gate:

- Claude establishes and maintains the implementation baseline according to the separately approved architecture.
- Claude delivers coherent vertical slices connecting user interface, business logic, data, authorization and tests.
- Claude enforces role, account state, action, consent and record scope on the server.
- Claude implements required loading, empty, validation, success, error, denial, interruption and recovery states.
- Claude applies the Design System Laws and the approved design-system specification.
- Claude translates the canonical User Flows and approved RMP requirements into the complete application navigation architecture and screen/route map. Claude owns route naming, screen IDs, navigation hierarchy, menus, breadcrumbs, responsive navigation, parent-child behavior, deep links, URL/history preservation and implementation tests within the approved journeys. Any proposed material change to a user journey, capability, access rule, privacy boundary or consequential user-facing behavior returns to the Product Owner; routine technical/layout choices do not.
- Claude creates and runs implementation-side tests and supplies reproducible evidence; this does not count as independent Developer validation.
- Claude keeps implementation, tests and relevant as-built documentation aligned.
- Claude escalates product-policy, privacy, permission, security, finance/provider and other owner-reserved decisions for Product Owner disposition.
- Implementation fixes remain Claude-owned. The Developer's post-implementation review does not transfer code ownership.

**Exit gate:** each delivered slice meets its approved requirements to the extent demonstrated by Claude's implementation/test evidence and is ready for independent Developer review. It is not marked independently validated until that review is complete.

### Phase 5 — Developer review, independent validation and production readiness

After Claude presents the implementation and its evidence:

- The Developer independently reviews the application changes, architecture conformance, implementation quality, tests and as-built documentation.
- The Developer validates behavior against the approved requirements, acceptance criteria, Design System Laws, security/privacy boundaries, responsive/accessibility expectations and relevant operational controls.
- The Developer records what was reviewed and tested, observed results, evidence, deviations, unresolved risks and any coverage limitations. Do not infer a pass where a test was not performed.
- Review findings return to Claude. Claude owns the code changes and corrections; the Developer independently revalidates corrected items.
- The Product Owner decides product-policy exceptions, scope changes and other reserved decisions. Technical approval does not substitute for those decisions.
- Confirm all release-critical requirements and risks have evidence-backed dispositions and obtain the required review and release approvals before production deployment.
- Update the owning specifications to reflect actual shipped behavior without treating implementation notes as product-policy changes.

**Exit gate:** independent Developer review/validation evidence is available, material findings are corrected or have an explicitly approved disposition, release-critical risks are resolved or accepted by the appropriate owner, and production readiness is approved.

## 5. Acceptance and reporting

For each work package, keep two distinct reports:

- **Claude implementation report:** owning product/RMP requirements, implementation scope and separate-repository references, code/configuration changes, tests actually run, observed results, evidence, remaining limitations and as-built notes.
- **Developer review/validation report:** code and architecture review performed, acceptance criteria checked, tests independently run or witnessed, observed results, evidence, deviations, risks and validation limitations.
- **Product Owner disposition:** any reserved policy/scope decision, accepted exception or release approval.

Do not report an item as implemented based only on documentation or a design, or as independently validated based only on Claude's test results, a pull request description or an unsupported assertion.

## 6. Current work tracking

Use the existing [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) for current task status and evidence.

Its task statuses are Not Started, In Progress, Waiting for Owner, Waiting for Developer, Ready for Validation and Done. These task statuses do not replace RMP requirement statuses.

Do not duplicate tracker rows in this document. Update the existing task record when status, priority, owner approval or evidence changes. A task is Done only when its stated completion conditions and evidence are satisfied.

## 7. Handoff reference

The [Product Context & Developer Handover Brief](../../Product_Context_Claude_Development_Brief.md) is an orientation and reading-order aid, not a replacement for canonical specifications.

Claude must implement from the current approved product, governance, workflow, design and engineering documents. The Developer uses the same approved sources and Claude's implementation evidence for post-implementation review and independent validation. If a requirement is unclear or sources conflict, stop the affected scope, identify the owning source and return the issue for Product Owner resolution rather than inventing a decision.