# PacketPulse 2.0

**Connect, Learn & Grow Together.**

PacketPulse is an IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. It connects structured learning, hands-on practice, assessments and skill evidence, technical knowledge exchange, mentoring, professional development and governed IT career opportunities.

## Start here

1. [Design System Laws](governance/Design%20System%20Laws.md) — active PacketPulse-adapted, binding design-system standard.
2. [Design System Laws (Origin)](governance/Design%20System%20Laws-%28Origin%29.md) — unchanged backup and reference only.
3. [`docs/README.md`](docs/README.md) — document map and source-of-truth policy.
4. [`docs/product.md`](docs/product.md) — product intent and current decisions.
5. [`docs/design-system.md`](docs/design-system.md) — design-system application and audit status.
6. [`docs/user-flows.md`](docs/user-flows.md) — user journeys, behavior and acceptance.
7. [`docs/delivery.md`](docs/delivery.md) — documentation-first greenfield delivery, developer handoff and phase gates.
8. [`docs/engineering-quality.md`](docs/engineering-quality.md) — cross-cutting engineering quality.
9. [`governance/uiuxbestpractices-psychology-behavior-visual-layout.md`](governance/uiuxbestpractices-psychology-behavior-visual-layout.md) — supporting reference for psychology, behavioral concepts, visual composition and layout patterns, including the 30 Laws of UX and 13 Laws of UI; not a PacketPulse governing standard.

## Design document map and authority

| Design document | Purpose | Authority |
|---|---|---|
| [`governance/Design System Laws.md`](governance/Design%20System%20Laws.md) | PacketPulse-wide design and UX principles, binding standards, accessibility, interaction, component and design governance. | **Active governing standard** |
| [`docs/design-system.md`](docs/design-system.md) | Applied PacketPulse design specification: confirmed identity/palette direction, recommended token mappings, themes, foundations, components and validation requirements. | **Canonical applied specification** |
| [`governance/uiuxbestpractices-psychology-behavior-visual-layout.md`](governance/uiuxbestpractices-psychology-behavior-visual-layout.md) | Psychology, behavioral concepts, visual composition, layout patterns, Laws of UX/UI, examples and review guidance. | **Supporting heuristic reference only**; it does not override PacketPulse Laws or product requirements. |
| [`governance/Design System Laws-(Origin).md`](governance/Design%20System%20Laws-%28Origin%29.md) | Preserved original source for provenance and historical comparison. | **Historical backup/reference only**; not the active PacketPulse standard. |

**Approved workflow — code-first, no Figma:** approved written decisions/specifications → DTCG-compatible JSON token source (to be established) → generated CSS/platform tokens → typed components and APIs → rendered screens, states and validation. Figma files, libraries, plugins, synchronization and Figma/code parity are not part of this workflow.

**Palette status:** the selected brand families and Light Canvas direction are owner-confirmed. Intermediate ramps and semantic mappings in the applied design specification remain explicitly recommended until the required OKLCH, rendered and WCAG validation is complete. Documentation does not prove token or application implementation.
## Dedicated governance specifications

- [`governance/role-module-permission-matrix.md`](governance/role-module-permission-matrix.md) — role, module, action and data-scope boundaries.
- [`governance/rmp-03-volunteer-community-admin-governance.md`](governance/rmp-03-volunteer-community-admin-governance.md) — owner-approved Volunteer and Community Admin governance, including privileged emergency recovery.
- [`governance/rmp-09-registration-profile-authentication.md`](governance/rmp-09-registration-profile-authentication.md) — single source of truth for Member registration fields, profile completion, login and password recovery. Do not duplicate its field tables in overview or handoff documents.
- [`governance/rmp-27-automation-workflow-governance.md`](governance/rmp-27-automation-workflow-governance.md) — proposed cross-module automation, event orchestration, human-approval boundaries, AI safeguards, audit and failure-recovery governance; currently OPEN pending owner approval and developer assessment.

## Documentation versus application

This repository is the **versioned documentation source** for the listed PacketPulse product specifications. `governance/Design System Laws.md` is the active adapted standard; `governance/Design System Laws-(Origin).md` is its unchanged backup/reference. Notion remains the living collaboration surface and audit tracker; its corresponding pages should link to these Git files rather than duplicate their full contents.

The owner-designated application repository is [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). It is the source of truth for implementation once development begins. This documentation repository does not establish that a design, feature, test, deployment, or accessibility condition is implemented.

The owner-confirmed core stack is **Next.js (application framework/backend service), PostgreSQL through Supabase, Redis, Vercel, Render and Tailwind CSS**. The owner-designated deployment targets are **testing: https://test.packetpulse.in/** and **production: https://packetpulse.in/**. Claude chooses the component library; none is hard-coded. Supporting technologies/services may be added when justified, but the confirmed core stack cannot be replaced without owner approval. Target URL roles do not independently establish DNS, TLS, routing, environment isolation or application deployment readiness.

Implementation is gated on completion of the open in-scope owner decisions and required documentation, followed by the developer briefing and full documentation handoff.

## Current source status

- Use the current `main` branch of this repository for versioned PacketPulse product, governance, workflow, design, engineering-quality and delivery documentation.
- Use the linked live Notion pages for current owner decisions, collaborative requirements, open questions and audit evidence. GitHub and Notion do not synchronize automatically; reconcile them deliberately when shared requirements change.
- Use the existing Notion Documentation Readiness & Decision Tracker for task status, priorities, owner approvals and evidence.
- Use each dedicated RMP as the detailed owner for its requirement. The Product Guide and User Flows summarize and connect requirements; they do not replace field-level or module-specific RMP contracts.
- Historical exports, dated snapshots and commit-pinned artifacts are preserved for provenance. They are not current requirements unless a current canonical source explicitly adopts them.
- This repository is documentation/planning only. Application architecture, implementation and runtime readiness must be assessed in the separately designated application repository; do not infer them from this repository.


## Change discipline

Update the relevant canonical file in the same change as its decision/specification. Keep one topic in one file. Record status, owner, review date and unresolved evidence. Do not copy whole specifications into Notion, release notes, audit logs or handoff files; link to them.

For Member registration, profile fields, login and account recovery, use `governance/rmp-09-registration-profile-authentication.md` as the only detailed field-level contract. Root-level Claude instructions and other summaries must point to that file instead of recreating its fields or changing their identifiers.
