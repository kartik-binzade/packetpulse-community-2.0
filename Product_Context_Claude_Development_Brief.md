# PacketPulse 2.0 — Product Context & Claude Development Brief

> **Purpose:** This README is the entry point for any developer or AI coding agent—especially Claude—working on PacketPulse 2.0. It explains the product, the documentation system, the governing rules, and the expected development approach.
>
> **Read this file first, then read every applicable Git and Notion document linked or referenced below before making implementation decisions.**
>
> **Registration/authentication authority:** For any signup, profile, login, password recovery or privileged-account recovery work, read the dedicated RMP-09 and RMP-03 specifications in full. RMP-09 owns the exact Member field labels and identifiers; do not rename or recreate them in this brief or other summaries.
>
> **Documentation snapshot / updated:** 4 December 2026  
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

Claude and every contributor must preserve these principles throughout planning, design, implementation, and review:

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

PacketPulse has detailed documentation in both Notion and Git. Claude must read and follow **both surfaces**. This README is an orientation and index, not a replacement for the underlying specifications.

### Required reading sequence

Before coding, Claude must:

1. Read this README completely.
2. Read the repository's documentation index (`PacketPulse_Documentation/docs/README.md`) and root README.
3. Read the canonical product, design-system, user-flow, delivery and engineering-quality documents, plus the Role × Module × Permission Matrix.
4. For account, registration, profile, authentication or recovery work, read [RMP-09 — Registration, Profile, Login & Account Recovery](PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md) and [RMP-03 — Volunteer & Community Admin Governance](PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md) in full. Read RMP-03 whenever changing Community Admin or founder recovery behavior.
5. Read the corresponding current Notion canonical pages, including the Product Guide, dedicated RMP-03 and RMP-09 pages, latest owner decisions, amendments, audit findings and relevant discussions or linked evidence.
6. Read the original Design System Laws source and the current Laws Adoption & Full Audit register.
7. Review dated exports, historical packages, source crosswalks and change logs where needed to understand provenance or resolve a conflict. Treat dated exports as historical, not current instructions.
8. Inspect the actual application repository and compare its code, schema, dependencies, routes, assets, tests and runtime behavior against the documentation.
9. Record any mismatch, missing decision or unresolved question before implementing the affected scope.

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

The application repository—not the documentation repository, Notion, a prototype, or an archived ZIP—is the source of truth for what is actually implemented.

Claude must verify the current repository, branch, commit, working tree, framework, package versions, database schema, integrations, build system, deployment configuration, and tests. Do not claim an audit or implementation is complete without direct evidence.

### Conflict and change handling

- Apply the Design System Laws wherever relevant.
- Use the current Laws Audit Register for recorded interpretation, evidence, and disposition.
- Use the Product Guide and owner-approved canonical Notion decisions for product intent and policy.
- Use the Design System & UX Guide for application of design principles, not as a competing authority.
- Use Users, Screens & Page Flows for functional and workflow behavior.
- Use Delivery Plan for sequence and gates.
- Use the Quality Guide for cross-cutting engineering discipline.
- Use Git for committed, reviewable snapshots and history; use Notion for living collaboration and current decisions.
- Git and Notion do **not** synchronize automatically. Any change in one must be deliberately reconciled to the other.
- Preserve original research, approved decisions, dated exports, and audit evidence. Supersede rather than silently erase meaningful history.
- If a decision is ambiguous, contradictory, absent, or unsupported, document it as an open question/blocker. Do not invent a product-owner decision.

## 6. Design System and UX Expectations

The final design direction is governed by the Laws and the current audit—not by historical palette approvals, old mockups, or a previously “locked” visual direction.

Claude must:

- Audit existing brand assets, logos, favicon, colors, typography, themes, foundations, components, patterns, and layouts before selecting or replacing them.
- Treat historical visual explorations and palette values as evidence/candidates, not automatically final constraints.
- Establish a machine-readable token source compatible with the Laws, using the required token hierarchy and generated outputs.
- Use semantic tokens and consistent component APIs; avoid uncontrolled hard-coded visual values.
- Align design and implementation component names, props, variants, states, and behavior.
- Prefer composition and clear, typed APIs over giant configurable components.
- Audit existing components and actual usage before creating new abstractions.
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

The stack mentioned in the handoff is an **audit baseline**, not an immutable architecture or proof of the current application state. Claude must inspect the actual repository before choosing to retain, refactor, or replace it.

The documented baseline mentions Next.js, an existing backend service, PostgreSQL/Supabase, Redis, Vercel, and Render. Validate each of these against actual source, dependency manifests, configuration, database migrations, deployment files, and running behavior. Do not assume every listed service is currently active or correctly integrated.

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

The current documentation records a **Flowbite** component-library direction over shadcn in the consolidated engineering standard. Tailwind Play CDN / CDN-only styling is prototype-only; production should use a proper compiled, optimized CSS/build pipeline. Confirm the committed canonical engineering guide and current audit before implementing or changing this direction. A third-party library is not PacketPulse's design authority: adapt it to the Laws, semantic tokens, accessibility, and component contracts.

## 9. Claude's Required Development Method

The owner wants Claude to **begin developing PacketPulse 2.0 as a complete product from the ground up**, guided by all Git and Notion documentation—not merely continue writing documentation or produce isolated UI mockups.

“From scratch” means build the product foundation and coherent implementation from the approved product requirements. It does **not** mean blindly deleting an existing repository, ignoring reusable code, discarding history, or assuming the architecture without inspection.

### Stage A — Repository and documentation reconnaissance

Before modifying code:

1. Confirm the application repository and documentation repository are correctly identified.
2. Inspect the full file tree and working state.
3. Read all project instructions, README files, canonical docs, Laws, audit register, and relevant Notion amendments.
4. Inspect package manifests, app entry points, routes, components, services, data models, migrations, assets, environment-variable names (never expose secret values), scripts, tests, and deployment configuration.
5. Map actual dependencies and relationships between files and subsystems.
6. Run available setup/build/type/lint/test commands where safe; record the results and failures.
7. Compare actual state with documented intent. Identify obsolete code, missing capabilities, architectural issues, conflicts, and reusable assets.
8. Produce an evidence-based baseline and phase-by-phase implementation plan.

### Stage B — Resolve the foundation before layering features

For each phase defined in the current Delivery Plan:

- **Planned intent:** requirements, user value, scope, acceptance criteria, dependencies, and risks.
- **Observed state:** actual files, symbols, routes, components, schema, services, configuration, and tests.
- **Gap and conflict:** what differs, is missing, is obsolete, or violates the Laws.
- **Decision:** documented choice, migration, refactor, replacement, or open question.
- **Correction:** update inaccurate source documentation and architecture/data/design records before implementation.
- **Plan:** sequence the implementation into reviewable tasks.
- **Validation:** specify tests, build checks, accessibility/security checks, and acceptance evidence.
- **Gate:** do not enter full implementation of the affected phase until its audit is accepted and blockers are resolved or explicitly approved.

Do not invent phases or bypass the actual handoff sequence. If foundational issues are found, repair them before adding new features.

### Stage C — Implement the product incrementally

Develop in coherent, vertical slices that connect UI, business logic, data, authorization, and tests. Do not create disconnected static screens that only resemble a finished product.

For each slice:

1. Trace it to the documented requirement and user flow.
2. Define data/API/component contracts before coupling layers.
3. Implement the complete happy path and meaningful edge/error states.
4. Apply design tokens and shared components.
5. Add authorization, privacy, validation, and observability.
6. Add or update automated tests and relevant manual validation.
7. Update documentation and implementation status in the same phase.
8. Demonstrate the result against acceptance criteria.

Prioritize a stable, end-to-end foundation before expanding breadth. Keep decisions and assumptions visible.

### Stage D — Review after every phase

After implementation, compare the actual result with:

- The audited phase plan and acceptance criteria.
- Product and architecture decisions.
- User flows and screen/state requirements.
- Design System Laws and approved design-system contracts.
- Actual tests and runtime behavior.

Record deviations and evidence. Correct them or obtain a documented, owner-approved exception. Run applicable build, type-check, lint, unit, integration, end-to-end, accessibility, migration, security, and regression checks. Update as-built documentation in the same phase.

**A phase is not complete merely because code was written or a screen renders.** It is complete when requirements, implementation, tests, documentation, and evidence agree.

## 10. Required Working Artifacts

Claude should maintain, within the repository's established conventions:

- Repository and subsystem map.
- Requirement-to-screen/API/data/test traceability.
- Phase audit and discrepancy register.
- Architecture and data-model decisions.
- Open questions, assumptions, risks, and owner decisions.
- Implementation plan and phase status.
- Test/validation evidence.
- Change log and as-built documentation.
- Git/Notion reconciliation notes when canonical documentation changes.

Use existing identifiers and templates from the Delivery Plan rather than inventing a competing tracking system.

## 11. Definition of Done

A feature, component, or phase is not “done” until applicable criteria are satisfied:

- It fulfills a documented user need and acceptance criterion.
- Its design and implementation comply with the Laws and canonical decisions.
- Its data model, API, permissions, and lifecycle are correct.
- Its loading, empty, error, success, and edge states are addressed.
- It is responsive and accessible, with required evidence.
- It uses the established tokens and component contracts.
- It has relevant tests and passes applicable checks.
- Security, privacy, and operational risks are addressed.
- Documentation and source-of-truth records are updated.
- The implementation has been reviewed against the plan and actual behavior.
- Any deviation is corrected or explicitly approved and recorded.

## 12. Repository and Git Discipline

- Confirm the correct repository before changing files.
- Preserve user changes and inspect `git status` before work.
- Do not delete, rewrite, or replace existing source without an evidence-based plan.
- Prefer small, reviewable commits with meaningful messages.
- Do not commit secrets, credentials, private user data, build artifacts, or generated files unless the repository explicitly requires them.
- Keep source files and generated outputs distinct.
- Do not claim a push, deployment, test, audit, or integration succeeded unless it was actually verified.
- The documentation repository is for documentation/provenance; the application repository contains implementation.
- Reconcile documentation updates between Git and Notion deliberately; they do not sync automatically.

## 13. Immediate Instruction to Claude

**Start the PacketPulse 2.0 product development process now.**

Do not stop at summarizing the documentation, proposing a generic roadmap, or creating another design-only deliverable. Begin with the required repository reconnaissance and phase audit, then establish the clean, maintainable product foundation and proceed through the documented delivery phases.

Follow every applicable Git and Notion document, including the original Design System Laws and current audit register. Where the documentation or code conflicts, report the evidence, reconcile the source, and resolve the issue before building on it. Do not silently invent requirements or mark unverified work complete.

At the start of the work, report:

1. Which repositories and branches were inspected.
2. Which documentation sources were read.
3. What the actual application stack and current implementation are.
4. The main discrepancies and blockers.
5. The first audited phase and its acceptance criteria.
6. The first concrete implementation slice you will deliver.

Then execute the work, validate it, and keep the documentation and implementation synchronized.

---

## 14. Important Status Disclaimer

This README describes product context and the required development contract. It is **not** proof that the application repository has already been audited, that every design-system Law has been implemented, that all Notion exports have been reconciled with Git, or that any feature is production-ready.

Verify current repository state, Notion page revisions, Git commits, and audit evidence before making those claims.

