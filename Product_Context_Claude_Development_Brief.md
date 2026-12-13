# PacketPulse 2.0 — Product Context & Developer Handover Brief

> **Purpose:** This document is the orientation and reading entry point for the developer briefing. It explains the product, documentation system, governing rules and required greenfield delivery approach.
>
> **Handoff status:** Preparation only. Application implementation must not begin until the open owner decisions and required documentation for the agreed initial scope are complete, the greenfield architecture is approved, and the owner has held the developer briefing and handed over the complete documentation set.
>
> **Implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). This is the designated target for the greenfield application build.
>
> **Confirmed core stack:** Next.js application framework/backend service; PostgreSQL through Supabase; Redis; Vercel and Render; Tailwind CSS. The owner-designated testing URL is **https://test.packetpulse.in/** and the production URL is **https://packetpulse.in/**. The legacy application repository `kartik-binzade/packetpulse` is out of scope and must not be used as a baseline, copied from or modified. Claude may add supporting technologies/services when justified and must document their rationale and impact. Do not replace the confirmed core stack without owner approval.
>
> **Component-library authority:** No component library is fixed. Claude selects the best fit under the Design System Laws, product requirements, accessibility, compatibility, performance, licensing and maintainability criteria.

> **Owner-confirmed design-system delegation (13 December 2026):** After the Phase 3 developer briefing and complete documentation handoff, Claude is delegated to make and implement routine design-foundation, token, theme, typography-detail, layout, component and related UI/UX decisions without per-item owner approval. Preserve the finalized Poppins + Roboto pairing, owner-finalized logo/favicon, confirmed brand-family directions, 4px spacing base, mobile-first/WCAG requirements, English-only product-language scope, DTCG token architecture and confirmed core stack. Product scope, workflows, privacy, permissions, security, financial/provider choices, material costs and production infrastructure remain owner-reserved. The Product Owner intends to review the deployed experience after deployment; technical review, testing and release gates remain mandatory. See [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md) and [Design System Specification](PacketPulse_Documentation/docs/design-system.md) for the full authority and constraints.
>
> **Read this brief as an index only.** The current canonical Git and Notion specifications remain authoritative. Read the dedicated RMP-09 and RMP-03 specifications in full for registration, profile, authentication, account recovery and privileged governance.
>
> **Documentation snapshot / updated:** 13 December 2026  
> **Product owner:** PacketPulse project owner  
> **Product tagline:** *Connect, Learn & Grow Together*

---

## 1. What PacketPulse Is

PacketPulse 2.0 is an engineering community and career-growth platform that connects technical learning, hands-on practice, skill evidence, professional identity, community contribution, and career opportunity.

It is not simply a job board, course catalog, assessment portal, or discussion forum. These capabilities are intended to work together as one trustworthy product experience.

### The core product loop

**Learn → Practice → Prove → Verify → Connect → Get hired → Grow**

- **Learn:** Discover courses, technical resources, explanations, articles, and knowledge shared by the community.
- **Practice:** Apply knowledge through labs, practical exercises, scenarios, and project-oriented learning.
- **Prove:** Demonstrate capability through assessments, work samples, and other defined evidence.
- **Verify:** Where a formal verification process exists, attach the result to an evidence record with a clear source, scope, status, and review history.
- **Connect:** Participate in technical discussions, communities, mentoring, groups, events, and professional networking.
- **Get hired:** Help recruiters and candidates discover relevant opportunities through useful, permission-aware, evidence-backed profiles and workflows.
- **Grow:** Continue learning, contributing, improving capability, and building a professional record.

The loop should be reflected in product architecture, navigation, user journeys, data relationships, and experience design—not implemented as disconnected feature silos.

## 2. Product Value and Audiences

### Primary value

- **Learners and early-career engineers:** A structured path from learning to practical capability and credible career preparation.
- **Experienced engineers:** A way to demonstrate depth, share expertise, contribute to the community, and discover relevant opportunities.
- **Mentors and technical experts:** Tools to share knowledge and build a meaningful contribution record.
- **Instructors and content owners:** Ways to publish, maintain, and review learning resources and practical content.
- **Recruiters and HR teams:** A more relevant candidate-discovery and hiring workflow supported by profile information and reviewable evidence.
- **Administrators and operations teams:** Governed moderation, review, support, policy, and operational controls.

### Community as a knowledge network

The community may include technical Q&A, discussions, articles, case studies, production incidents, groups, events, mentoring, and reusable technical knowledge. Content should connect where useful to learning resources, practice, assessments, and skills.

Community contribution or reputation must **not** be conflated with verified skills, certificates, assessment results, employment evidence, or other formal credentials. Each has a different meaning and evidence standard.

## 3. Product Principles

Every contributor must preserve these principles throughout planning, design, implementation and review:

1. Features should support the capability-growth loop and a clear user need.
2. Evidence must precede verified claims or verified labels.
3. Verification must be explainable, scoped, traceable, and based on an identifiable process.
4. Automation must be governed, policy-versioned, explainable, reviewable, appealable where appropriate, and reversible.
5. Trust, privacy, consent, security, and user control are product foundations—not late-stage additions.
6. Reuse shared account, identity, permission, skill, token, and component concepts consistently.
7. Design for accessible, clear, spacious, emotionally considerate task completion.
8. Do not use manipulative engagement mechanics, false urgency, deceptive status, or dark patterns.
9. Reward useful contribution and knowledge quality rather than raw activity or vanity metrics.
10. Prefer durable, maintainable, scalable product foundations over local patches and throwaway architecture.

## 4. Documentation Is the Product's Development Contract

PacketPulse has detailed documentation in both Notion and Git. The developer must read and follow **both surfaces**. This brief is an orientation and index, not a replacement for the underlying specifications.

### Required reading sequence

Before the developer handoff meeting, the owner and project team must:

1. Finalize or explicitly defer the owner decisions that affect the agreed initial delivery scope.
2. Reconcile the current Notion source pages with the versioned Git documentation.
3. Complete the required product, governance, user-flow, design-system, accessibility, security/privacy, architecture, data/API, quality, delivery and acceptance documentation for that scope.
4. Record recommendations, assumptions, open decisions, developer-review items, dependencies and risks without presenting them as approvals.
5. Prepare the complete current documentation set and identify the authoritative source for each topic.

At the handoff meeting, the developer must:

6. Review this brief and the complete current Git and Notion documentation set.
7. Confirm understanding of the approved scope, architecture, permissions, security/privacy rules, acceptance criteria and change-control process.
8. Raise conflicts or missing technical details before implementing the affected scope.
9. Claude begins the greenfield implementation in [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site) only after the owner confirms that the briefing and documentation handoff are complete. The developer reviews Claude's technical proposals and implementation; developer review does not replace Product Owner approval for owner-controlled decisions.

The repository must be built from the approved requirements and approved greenfield architecture. Do not treat an earlier application implementation or its technical choices as an approved baseline.

Do not rely only on a summarized handoff, a previous AI conversation, a README excerpt, or an old ZIP snapshot. Read the source documents themselves.

## 5. Documentation Authority and Source-of-Truth Boundaries

The documentation system has distinct responsibilities. Do not treat every file as interchangeable or allow duplicate specifications to drift.

### Governing standard

**Design System Laws** are binding across the PacketPulse product and delivery lifecycle, including planning, architecture, documentation, code, design, UX, testing, releases, and maintenance. Applicable Laws must be implemented; a conflict is not permission to ignore them.

The current **Design System Laws Adoption & Full Audit** register records interpretation, conflicts, dispositions, evidence, remediation, and current status. It must distinguish requirements, observed state, decisions, recommendations, and items not yet verified.

### Canonical Notion documents

| Notion document | Its responsibility |
|---|---|
| **PacketPulse 2.0 — Documentation Home** | Curated index, authority map, navigation, maintenance and migration rules |
| **PacketPulse 2.0 — Product Guide** | Product identity, vision, value, scope, policies, requirements, and owner-approved product decisions |
| **PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance** | Dedicated Volunteer lifecycle, Community Admin appointment/continuity governance and founder-controlled emergency recovery |
| **PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery** | Dedicated Member registration fields, staged profile completion, login and password-recovery policy |
| **PacketPulse 2.0 — Design System & UX Guide** | Design-system application, visual/interaction direction, foundations, tokens, components, patterns, UX, and accessibility; subordinate to the Laws |
| **PacketPulse 2.0 — Users, Screens & Page Flows** | User groups, journeys, routes/screens, permissions, states, nested navigation, workflow contracts, and acceptance behavior |
| **PacketPulse 2.0 — Delivery Plan & Claude Handoff** | Delivery phases, sequencing, audit-before-build gates, handoff, implementation discipline, and post-build review |
| **PacketPulse 2.0 — Design & Engineering Quality Guide** | Cross-cutting engineering quality, architecture and implementation discipline, code review, testing, and quality standards; it must not override product-specific canonical decisions |
| **PacketPulse — Design System Laws Adoption & Full Audit** | Live Laws interpretation, conflict register, audit evidence, remediation, and status |
| **PacketPulse — Document Hub** | Document inventory and lifecycle tracking; it is a registry, not a competing specification |

The full Notion pages are living collaboration and decision records. Their latest owner-approved content and amendments must be consulted before implementation.

### Canonical Git documentation

The documentation repository contains consolidated, reviewable Markdown references. Use the actual repository tree and `docs/README.md` to confirm paths.

Expected canonical mapping:

| Topic | Canonical Git document |
|---|---|
| Product intent, scope, and policy | `PacketPulse_Documentation/docs/product.md` |
| Member registration, profile fields, login and account recovery | `PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md` |
| Volunteer and Community Admin governance / privileged recovery | `PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md` |
| Role × module × action permissions and data scope | `PacketPulse_Documentation/governance/role-module-permission-matrix.md` |
| Design system, visual/UX application, components, and accessibility | `PacketPulse_Documentation/docs/design-system.md` |
| User roles, journeys, screens, states, and acceptance | `PacketPulse_Documentation/docs/user-flows.md` |
| Delivery sequence, gates, and handoff | `PacketPulse_Documentation/docs/delivery.md` |
| Engineering quality and implementation standards | `PacketPulse_Documentation/docs/engineering-quality.md` |
| Binding Design System Laws | `PacketPulse_Documentation/governance/Design System Laws.md` |
| Original Design System Laws backup/reference | `PacketPulse_Documentation/governance/Design System Laws-(Origin).md` (unchanged; not the active standard) |
| Notion export provenance and handling | `PacketPulse_Documentation/notion/README.md` and dated export folders, if present |

### Registration, login and account recovery contract (RMP-09)

For Member signup, profile, login and password-recovery work, the dedicated RMP-09 specification is authoritative for the field-level and authentication contract. Claude must:

- Preserve its exact UI field labels, stable field identifiers, input types, required/optional/conditional status and category values. Do not rename, alias, omit or silently add fields.
- Implement the two required stages: initial account registration, then professional profile completion. The required LinkedIn Profile URL applies to both Fresher and Experienced Professional categories.
- Keep the Member categories exactly **Fresher** and **Experienced Professional**. Do not add Student, Self-employed or Not currently employed as categories. A job gap does not turn an Experienced Professional into a Fresher.
- Implement initial separate email OTP and phone OTP verification, email/password login, and non-Community-Admin password recovery through OTP sent to either the registered verified email or registered verified phone.
- Keep successful authentication separate from Member approval: login must not bypass profile submission, approval or server-side role/module access gates.
- Keep Community Admin recovery separate from ordinary user recovery. Follow RMP-03's two-distinct-founder approval rule; authenticator-app MFA must support Google Authenticator and Microsoft Authenticator or approved email OTP as the independent identity factor. MFA does not replace the two-founder requirement.
- Treat the numeric OTP limits, password-strength policy and other items identified as open in RMP-09 as implementation parameters for recommendation/review; do not invent them as owner-approved product policy.
- Keep the detailed field tables in RMP-09 only. Product, flow, permission, README and handoff files should summarize and link rather than maintain duplicate field lists.

These Git documents are **consolidated reference documents** and may not be verbatim copies of every Notion page. Their content must be reconciled against the complete Notion source before treating a migration as complete.

### Application source of truth

The designated implementation repository is [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). Once development begins, it is the source of truth for what is actually implemented. The documentation repository and Notion define approved requirements and decisions; they are not evidence that code or runtime behavior exists.

The greenfield build must follow the separately owner-approved architecture. The repository designation does not approve framework, package, database, service, hosting or deployment choices. Do not treat an earlier application implementation or its technical choices as the baseline. After the formal handoff, verify the target repository's branch and working state before creating the agreed clean implementation baseline. Report actual code, test and runtime evidence; do not claim an audit or implementation is complete without it.

### Conflict and change handling

- Apply the Design System Laws wherever relevant.
- Use the current Laws Audit Register for recorded interpretation, evidence, and disposition.
- Use the Product Guide and owner-approved canonical Notion decisions for product intent and policy.
- Use the Design System & UX Guide for application of design principles, not as a competing authority.
- Use Users, Screens & Page Flows for functional and workflow behavior.
- Use Delivery Plan for sequence and gates.
- Use the Quality Guide for cross-cutting engineering discipline.
- Use the canonical Git files for versioned specifications and history; use the Notion app for living collaboration, current decisions and the audit register.
- During the current documentation phase, read and update live Notion pages through the Notion app only. Files under `PacketPulse_Documentation/notion/` are dated exports, not live pages; leave them unchanged. The owner will refresh and push those export snapshots manually later.
- Git and Notion do **not** synchronize automatically. Reconcile a living-page change into the relevant canonical Git specification when versioned guidance changes, and refresh dated Notion exports only through the owner's later export/push process.
- Preserve original research, approved decisions, dated exports, and audit evidence. Supersede rather than silently erase meaningful history.
- If a decision is ambiguous, contradictory, absent, or unsupported, document it as an open question/blocker. Do not invent a product-owner decision.

## 6. Design System and UX Expectations

The final design direction is governed by the Laws and the current audit—not by historical palette approvals, old mockups, or a previously “locked” visual direction.

Claude must:

- Use the current owner-approved Design System Laws and Design System & UX Guide as the design authority. Establish the new implementation's assets, tokens, foundations, components, patterns and layouts from those sources; do not assume a prior application's components or implementation are approved or reusable.
- Treat historical visual explorations and palette values as evidence/candidates, not automatically final constraints.
- Establish a machine-readable token source compatible with the Laws, using the required token hierarchy and generated outputs.
- Use semantic tokens and consistent component APIs; avoid uncontrolled hard-coded visual values.
- Align design and implementation component names, props, variants, states, and behavior.
- Prefer composition and clear, typed APIs over giant configurable components.
- Define and document the greenfield component contracts before implementation. Reuse only shared patterns and assets explicitly approved in the current design documentation or selected through the approved architecture/design process.
- Include documentation, ownership, lifecycle, accessibility, and validation in component completion.
- Apply accessible color, typography, focus, keyboard, responsive, reduced-motion, and interaction behavior.
- Use visual creativity purposefully; do not copy inspiration references as templates or add decorative complexity without user value.
- Preserve user context and autonomy in navigation, forms, dialogs, onboarding, and feedback.
- Make loading, empty, error, success, disabled, permission, verification, and other relevant states explicit and truthful.

**Accessibility:** WCAG 2.2 AA is a release gate under the Laws. Automated checks alone are insufficient; validate applicable keyboard, focus, contrast, screen-reader, responsive/reflow, target-size, and reduced-motion behavior with evidence.

## 7. Functional Experience and Trust Boundaries

The canonical flow guide describes journeys including:

- Signup, onboarding, interests/goals, profile readiness, and visibility preview.
- Learning resource discovery, course/resource detail, practice/lab, assessment, and evidence/skill status.
- Community discovery, search, question/article creation, answering/contribution, and reusable knowledge.
- Career and opportunity discovery, candidate profiles, evidence review, and recruiter/human workflows.
- Resource upload, validation, detail/reader, save/share, feedback, moderation, versioning, and attribution.
- Account settings, privacy, visibility, security, recovery, and access control.

The guide also defines user groups, screen families, nested navigation, parent-context preservation, URL/history behavior, and privacy boundaries. Read the full flow document; this list is not a substitute for its screen-by-screen and state-level requirements.

Trust requirements:

- Explain what profile or document information is visible, to whom, and why.
- Do not expose CVs, certificates, contact data, employer details, or private resources without permission.
- Verification must link to evidence and clearly distinguish pending, passed, failed, expired, revoked, or other documented states where applicable.
- Community reputation, assessment outcome, verified skill, certification, and employment evidence must remain distinct.
- Enforce authorization on the server/API—not only by hiding UI controls.
- Protect uploads, private storage, external embeds, and sensitive data according to the security and delivery documentation.

## 8. Engineering and Architecture Expectations

The Product Owner has confirmed the core stack that was previously agreed with the developer:

- **Application framework/backend service:** Next.js.
- **Database:** PostgreSQL through Supabase.
- **Cache:** Redis.
- **Hosting/deployment platforms:** Vercel and Render.
- **Frontend styling:** Tailwind CSS.
- **Testing URL:** https://test.packetpulse.in/.
- **Production URL:** https://packetpulse.in/.

Use this as the fixed core baseline for the greenfield implementation. Claude may add other technologies, libraries or services where implementation needs justify them; document the requirement, alternatives, compatibility, security/privacy impact, license, cost and operational implications. Do not replace the confirmed core stack without owner approval. Provider choices that carry separate product, finance, privacy or data-handling decisions remain governed by their applicable RMP/owner-approval process.

No component library is prescribed. Claude must choose the most suitable option—or build focused PacketPulse components where appropriate—based on requirements, Design System Laws, accessibility, API quality, Next.js/Tailwind compatibility, performance, provenance/licensing and long-term maintenance. Do not treat Flowbite or any other library as mandatory.

The owner confirms that the existing core stack and Vercel/Render deployment configuration are already set up and working, and that `packetpulse.in` was tested successfully by the project team. The owner-designated testing URL is `test.packetpulse.in`; its deployment, DNS, TLS, routing and environment isolation must be inspected after handoff rather than assumed to be configured or validated. Treat the production setup as the existing operational baseline. Do not ask the developer to provision the already configured core services or repeat domain setup as a new task. During handoff, the developer should review the actual configuration to understand how it is used and preserve it; modify it only when a documented requirement or evidenced issue requires a change. The reported status comes from the owner/team and has not been independently tested by this documentation update.

The engineering approach must prioritize:

- Clear boundaries, maintainability, and separation of concerns.
- Correct data models, relationships, constraints, migrations, indexes, ownership, and lifecycle.
- Secure authentication, authorization, privacy, validation, and error handling.
- Typed, consistent APIs and documented contracts.
- Reusable components and shared product primitives.
- Observability, resilience, performance, and operational readiness.
- Dependency health, version compatibility, and documented decisions.
- Tests that verify real acceptance criteria and important failure paths.
- Production build discipline and truthful completion claims.

The current Engineering Quality document contains candidate implementation guidance. Treat an item marked candidate or RECOMMENDED as a proposal, not as an approved technology choice. Confirm library, framework and build-pipeline choices during greenfield architecture review; adapt any approved third-party source to the Laws, semantic tokens, accessibility requirements and documented component contracts.

## 9. Required Greenfield Development Method

The owner has designated [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site) as the implementation repository. The build is greenfield and documentation-first.

**Claude must not begin application implementation until the owner has completed the required open decisions and documentation, held the developer briefing meeting, and handed over the complete documentation set. The developer reviews Claude's proposed technical design and implementation, and raises findings for correction or owner decision as appropriate.** The repository assignment alone is not a coding authorization or architecture approval.

### Stage A — Complete the owner decisions and requirements baseline

- Read the current continuity record, Product Guide, Design System Laws and Laws Audit Register.
- Read all applicable canonical Git and Notion specifications, including user flows, permissions, RMP specifications, design-system and engineering-quality guidance.
- Review OPEN and PENDING DEVELOPER REVIEW items affecting the agreed initial delivery scope.
- Obtain owner decisions or explicit owner-approved deferrals. Never convert a recommendation or developer proposal into an owner decision.
- Confirm requirements, role/data scope, user journeys, privacy/security boundaries and acceptance criteria.

### Stage B — Complete greenfield technical documentation

- Derive architecture options from approved requirements and quality constraints.
- Document the proposed application boundaries, framework/runtime, data model, APIs, identity/authentication, authorization, storage, external integrations, observability, hosting/deployment, backup/recovery and operational controls for the initial scope.
- Evaluate technical alternatives and trade-offs. Mark recommendations and assumptions clearly; obtain owner approval for consequential choices.
- Complete the design, security/privacy, data/API, test strategy, release and operations documentation needed for the initial scope.
- Reconcile the final Git documents with the current Notion source pages.

### Stage C — Developer briefing and full documentation handoff

- Attend the owner-led developer briefing before coding.
- Review the full current documentation set, not only this brief or a summarized task.
- Confirm the source of truth for each requirement and decision, the approved architecture, initial scope, acceptance criteria, delivery sequence and change-control procedure.
- Raise conflicts, ambiguity, missing constraints and implementation risks before beginning affected work.
- Record meeting outcomes, clarifications and assigned actions in the relevant canonical project records.

### Stage D — Establish the greenfield implementation foundation

After the owner confirms the handoff is complete:

- Claude works in [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site).
- Confirm the branch, working state and repository access; then establish the clean implementation foundation according to the approved architecture.
- Do not copy earlier application code or assume prior data models, routes, components, dependencies, services or deployment choices are approved. Do not access or modify the legacy `kartik-binzade/packetpulse` application repository.
- Claude implements the greenfield application foundations, design tokens, component contracts, data/API boundaries, security controls, CI and test tooling as defined by the approved documentation. Integrate with and preserve the already configured/working Vercel and Render setup and production `packetpulse.in` domain; do not recreate infrastructure or domain configuration unnecessarily. Keep `test.packetpulse.in` separate as the designated testing target and verify its environment configuration before claiming readiness.
- The developer reviews Claude's foundation and subsequent implementation changes against the approved architecture and acceptance requirements, records technical findings and confirms that corrections/evidence are complete before phase acceptance.

### Stage E — Implement complete product journeys incrementally

Claude develops coherent vertical slices that connect UI, business logic, data, authorization and tests. Do not create disconnected static screens that only resemble a finished product. The developer reviews each agreed slice for technical correctness, architecture fit and quality evidence.

For each slice:

1. Trace it to an approved requirement and user flow.
2. Define data, API and component contracts before coupling layers.
3. Implement the complete happy path and meaningful edge/error states.
4. Apply approved design tokens and component contracts.
5. Enforce authorization, privacy, validation and observability.
6. Add or update automated tests and relevant manual validation.
7. Update implementation status and as-built documentation.
8. Demonstrate the result against acceptance criteria.

### Stage F — Developer review after every phase

The developer reviews Claude's actual result against the approved plan, architecture, Product Guide, user flows, Design System Laws, security/privacy rules, tests and runtime behavior. Record deviations and evidence. Correct them or obtain a documented owner-approved exception.

Run applicable build, type-check, lint, unit, integration, end-to-end, accessibility, migration, security and regression checks. Update as-built documentation in the same phase.

**A phase is not complete merely because code was written or a screen renders.** Requirements, implementation, tests, documentation and evidence must agree.

## 10. Required Working Artifacts

Maintain, within the approved repository conventions:

- Requirement-to-screen/API/data/test traceability.
- Approved greenfield architecture and decision records.
- Data model, API and permission contracts.
- Open questions, assumptions, risks, owner decisions and approved deferrals.
- Implementation plan and phase status.
- Test, security, privacy, accessibility and runtime evidence.
- Change log and as-built documentation.
- Git/Notion reconciliation notes whenever canonical documentation changes.

Use existing RMP identifiers and approved project templates. Do not create a competing requirements or decision-tracking system.

## 11. Definition of Done

A feature, component or phase is not complete until applicable criteria are satisfied:

- It fulfills an approved, documented user need and acceptance criterion.
- Its design and implementation comply with the Laws and canonical decisions.
- Its data model, API, permissions and lifecycle are correct.
- Its loading, empty, error, success, permission and edge states are addressed.
- It is responsive and accessible, with required evidence.
- It uses approved tokens and component contracts.
- Relevant tests and checks have actually run and passed.
- Security, privacy and operational risks are addressed.
- Documentation and source-of-truth records are updated.
- The implementation has been reviewed against actual behavior.
- Any deviation is corrected or explicitly approved and recorded.

## 12. Repository and Git Discipline

- **Documentation repository:** [kartik-binzade/packetpulse-community-2.0](https://github.com/kartik-binzade/packetpulse-community-2.0).
- **Implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site).
- Keep documentation and application source responsibilities distinct.
- Begin implementation only after the owner confirms that the developer briefing and complete documentation handoff are finished.
- Confirm repository, branch and working state before making changes.
- Preserve user changes and use small, reviewable commits with meaningful messages.
- Do not commit secrets, credentials, private user data or unintended generated artifacts.
- Do not claim a push, deployment, test, audit or integration succeeded unless it was actually verified.
- Reconcile documentation changes between Git and Notion deliberately; they do not synchronize automatically.

## 13. Instruction Before and After Developer Handoff

**Before the handoff meeting:** do not start application implementation. Read the current documents, help identify unresolved decisions and documentation gaps, and prepare technical recommendations without presenting them as approvals.

**At the handoff meeting:** confirm the owner-approved scope, architecture, required documents, open/deferred items, risks, acceptance criteria and first implementation phase. The owner hands over the complete documentation set and confirms that implementation may begin.

**After handoff:** Claude builds PacketPulse 2.0 from scratch in the designated implementation repository, follows the approved documentation and surfaces conflicts before making consequential assumptions. The developer reviews the implementation, records findings and verifies corrections. Report actual implementation and validation evidence. Product Owner approval remains required for owner-controlled decisions and consequential deviations.

## 14. Important Status Disclaimer

This brief describes product context and the developer handoff contract. It is **not** proof that the developer handoff has occurred, that the application repository has been implemented, that every design-system Law has been implemented, that all Notion sources have been reconciled with Git, or that any feature is production-ready.

Verify current repository state, Notion page revisions, Git commits, and audit evidence before making those claims.

