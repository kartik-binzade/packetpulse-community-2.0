# PacketPulse Community 2.0 — Product Context & Developer Handover Brief

**Purpose:** A concise orientation and reading order for product and engineering contributors. This brief links to canonical requirements; it does not replace them.

## 1. Product overview

PacketPulse is an IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. Its connected product areas include structured courses and learning paths, technical resources, hands-on labs, assessments and skill evidence, technical Q&A and troubleshooting, articles, groups and events, mentoring, professional identity and connections, and governed IT career opportunities. IT recruitment remains separately bounded by RMP-07's seven approved IT job families.

**Learn → Practice → Prove → Verify → Connect → Get Hired → Grow.**

It serves Members, Mentors/Instructors, HR/Recruiters, Volunteers, Admins and Community Admins. The product combines structured learning, practical labs, assessments, evidence-backed skills, technical knowledge-sharing, mentoring, recruitment and community operations. It is not merely a job portal.

The release objective is one complete production-ready product. Internal development may be iterative; scope must not be silently reduced to an MVP, pilot or partial public release.

## 2. Repository and delivery boundary

The PacketPulse Community 2.0 repository containing this brief is for planning and documentation only. It owns current product requirements, governance, user flows, design standards, engineering guidance and delivery/handoff documentation. Application implementation is maintained separately.

Do not add application source code, runtime configuration or implementation artifacts to this planning repository. Do not inspect or use excluded repositories or files as product, architecture or implementation sources.

Application code changes must not begin until Claude has completed the mandatory file-by-file intake of the complete active product-documentation set and live Notion sources, inspected the designated application repository read-only, and committed a maintained product-context package there. Claude then starts implementation for confirmed, ready scope under the start gate in [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md). This Product Owner direction authorizes Claude to proceed after that gate without requesting a second kickoff approval or preliminary Developer architecture review. Any owner-reserved decision still requires explicit Product Owner disposition; it blocks only the affected feature or workflow, not unrelated confirmed work.

### Responsibility split

- **Product Owner:** approves product scope, policy, consequential decisions, exceptions and release disposition.
- **ChatGPT:** supports product analysis, requirements, architecture/UX guidance, documentation and handoff; it does not own application implementation or code changes.
- **Claude:** owns implementation-level technical feasibility/design needed to deliver approved scope, all application implementation/code changes in the separate application repository, and implementation-side tests and evidence. Claude returns owner-reserved decisions for Product Owner approval.
- **Developer:** independently reviews and validates the completed implementation against approved requirements, architecture, Design System Laws and acceptance criteria. The Developer records findings; Claude owns implementation corrections, followed by Developer revalidation.
- Claude's tests and evidence are not a substitute for independent Developer validation. Product Owner approval remains separate from both.

## 3. Read the canonical sources

Read current content from GitHub `main` and the corresponding live Notion pages before starting work.

| Concern | Canonical source |
| --- | --- |
| Product vision, scope and decisions | [Product Guide](PacketPulse_Documentation/docs/product.md) |
| Users, journeys, screens and behavior | [Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md) |
| Roles, permissions and data scope | [Role × Module × Permission Matrix](PacketPulse_Documentation/governance/role-module-permission-matrix.md) |
| Volunteer and CA governance | [RMP-03](PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md) |
| Registration, profile and authentication | [RMP-09](PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md) |
| Automation and workflow governance, technical implementation and seamless end-user behavior | [RMP-27](PacketPulse_Documentation/governance/rmp-27-automation-workflow-governance.md) |
| Analytics and Resource Library technical review | [Pending RMP Developer Discussion](PacketPulse_Documentation/governance/pending-rmp-developer-discussion.md) and live [RMP-11](https://app.notion.com/p/43b520a4e11381e4a700c614eb2ba09f) |
| Data governance and privacy | [RMP-26](PacketPulse_Documentation/governance/rmp-26-community-policies-privacy-trust.md) and live Notion data-governance requirements |
| Design and accessibility authority | [Design System Laws](PacketPulse_Documentation/governance/Design%20System%20Laws.md) |
| Applied design specification | [Design System](PacketPulse_Documentation/docs/design-system.md) |
| Engineering quality | [Engineering Quality Guide](PacketPulse_Documentation/docs/engineering-quality.md) |
| Delivery phases and handoff | [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md) |
| Current task status and evidence | [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) |

Use the [Documentation README](PacketPulse_Documentation/docs/README.md) to identify the owner of any additional topic. Detailed field tables, event definitions, scoring rules and module contracts remain in their dedicated specifications.

### 3.1 Mandatory file-by-file intake and application-repository context

Claude must read the complete active/current product documentation file by file before changing application code. Begin with this handover brief and the Documentation README; then inventory and read every active/current file under PacketPulse_Documentation individually, including all current RMPs and supporting product, flow, governance, permission, design, engineering-quality, security/privacy/data, delivery and assessment documents. Read corresponding live Notion sources and the existing tracker separately because GitHub and Notion do not sync. Do not rely on summaries, excerpts, previous chat context or a small curated subset instead of the full documents. Record the planning repository main-branch snapshot SHA, each file path/blob SHA/read status/date and every exception, conflict or unresolved item.

Claude must then inspect the currently designated application repository read-only before coding and create or update a version-controlled product-context package inside that application repository, using its existing documentation conventions (for example, docs/project-context/ if no suitable location exists). The package must include a context index, complete source-intake ledger, product/domain map, requirements and module traceability, user-flow/permission/UX map, as-is architecture map, confirmed/open/conflicting decision register and implementation/acceptance plan. Link to canonical sources rather than copying whole specifications; keep the context updated as requirements, decisions, architecture and implementation change.

**Navigation ownership:** Claude owns the implementation-level information architecture and complete screen/route map derived from the approved [Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md), Product Guide, permission matrix and applicable RMPs. The application-repository context package must include stable screen IDs, route paths, screen/parent-child hierarchy, audience/account-state navigation presentation, protected-route permission mapping, responsive desktop/mobile navigation, breadcrumbs/back/history/deep links, nested drawers/sheets/dialogs, context preservation and route-to-requirement/test traceability. The current user-flow specification is the source requirement, but it is not yet a complete implementation route catalogue. Claude must fill that implementation map during context intake and design; do not ask the Product Owner to draw every page or menu.

**Build-start rule:** when the full active-source intake is complete (or documented exceptions have assessed impact), Notion and the tracker are reconciled, the application repository baseline is documented, the context package is committed, and the first work packages are mapped to confirmed requirements and acceptance evidence, Claude begins building the confirmed scope. This Product Owner direction does not approve any unresolved policy, permission, privacy/consent, provider, cost or consequential user-facing decision. Isolate only the affected work while continuing unrelated confirmed work where dependencies permit.

## 4. Product governance and security baseline

Roles are Member, HR/Recruiter, Mentor/Instructor, Volunteer, Admin and Community Admin/SuperAdmin (CA). One account may hold multiple approved roles, with separate scoped grants. Fresher and Experienced Professional are Member categories, not roles. There is no separate Moderator role.

Current governance limits: exactly one initially provisioned CA, maximum five active CAs and maximum ten active normal Admin appointments. CA controls Admin grants; every grant defines module, action and data/record scope. Admin status never implies blanket access or sub-delegation. Sensitive data and Finance require explicit grants.

HR uses an isolated, non-public route and requires CA approval. Recruitment is IT-only. Mentor/Instructor is one combined CA-designated role with assigned learner/session scope. Volunteer access requires Approved Member eligibility, CA appointment and required onboarding; moderation actions are individually scoped.

All authorization and privacy boundaries must be enforced server-side. UI visibility is not a security control. Apply least privilege, explicit consent where required, auditability, secure file handling and the approved data lifecycle.

## 5. Confirmed product requirements and unresolved work

- **RMP-07:** seven approved IT recruitment job families; free-text designations and optional specialization/seniority; exclude pure software/application development and include infrastructure-focused DevOps/SRE.
- **RMP-09:** two-stage Member registration/profile flow; separate email and phone OTP verification before review; Stage 2 resume required, parsing optional with Member review; protected access requires approval. The dedicated RMP-09 specification owns exact fields and authentication rules.
- **RMP-10:** controlled operational exports and CA-approved Member deletion; live-system removal and 90-day purge requirements apply. See the dedicated data-governance source.
- **RMP-11:** all qualifying activity remains eligible regardless of age; qualifying data must become available in real time after source-record persistence, without batching/deferment. Confirmed weights are Learning 30%, Practical Labs 40%, Assessments 25%, Helpful Technical Contributions 5%. CA controls publication; published leaderboards are for signed-in Members and show only the approved limited display fields. Claude must provide implementation-level technical proposals for unresolved scoring normalization, event values, upload constraints and measurable freshness options; Product Owner approval is required for reserved choices. The Developer independently reviews and validates the implemented design and behavior afterwards.
- **RMP-12:** Finance remains OPEN/partially resolved. CA owns Finance; optional Admin dashboard access is read-only and explicitly granted. Claude's implementation-level provider/route/reconciliation/technical assessment and proposal, followed by Product Owner decisions on provider, routes, tax/invoices, refunds and chargebacks, are required before implementation of those choices. The Developer reviews and validates the resulting implementation afterwards.
- **RMP-13:** public-safe JDs are readable by visitors and Pending Members without HR contacts; only Approved Members see contacts and apply. Server-side redaction is required.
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
- After authorized documentation changes, update the relevant Git and Notion sources, update the existing tracker and verify readback.
- Keep active documents limited to current requirements and specifications. Replace superseded text; do not append decision histories, changelogs or outdated alternatives.
- Keep requirements, technical design, implementation and validation separate.
- Maintain the file-by-file product-context package inside the separate application repository; keep its source snapshot, intake ledger, requirement traceability, decision register and as-built architecture current as implementation proceeds.
- Begin code changes only after the context-complete gate in Delivery & Handoff is satisfied. Claude owns implementation; Developer independent validation remains after completion.
- Report only implementation and test results supported by direct evidence.