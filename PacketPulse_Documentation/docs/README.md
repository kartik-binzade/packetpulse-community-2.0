# Documentation map and source-of-truth rules

**Status:** Active documentation index  
**Purpose:** Define the current authority order, canonical file for each topic and maintenance rules for this planning/documentation repository.

## Repository purpose and boundary

This repository owns PacketPulse Community 2.0 planning and documentation: product requirements, governance, user flows, design standards, engineering guidance, delivery planning and developer handoff.

It does **not** contain application implementation. Application code, runtime configuration and implementation evidence belong in separately maintained implementation repositories. Keep this repository focused on current product and engineering documentation.

## Authority and source ownership

1. **Live Notion owner decisions and specifications** — current owner-approved decisions, collaborative requirements, open questions and audit evidence.
2. **Current GitHub `main` documentation** — versioned requirements, governance, design, workflow, engineering and delivery specifications.
3. **Notion Documentation Readiness & Decision Tracker** — current task status, owners, priorities, approvals and evidence references. It is the single existing project tracker.
4. **Design System Laws** — binding authority for design, UX, accessibility and design-system quality.

GitHub and Notion are maintained separately. A change to one does not automatically update the other. Reconcile both when a change affects their shared content and read back each updated source.

## One-topic ownership

| Topic | Canonical Git source | Related Notion source |
| --- | --- | --- |
| Product purpose, scope and product decisions | [docs/product.md](product.md) | [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11) |
| Users, journeys, screens, routes and workflow behavior | [docs/user-flows.md](user-flows.md) | [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c) |
| Roles, permissions and record scope | [governance/role-module-permission-matrix.md](../governance/role-module-permission-matrix.md) | [Platform Governance & Admin Permissions](https://app.notion.com/p/43b520a4e11381789eebf0f7209b181d) |
| Volunteer and Community Admin governance | [governance/rmp-03-volunteer-community-admin-governance.md](../governance/rmp-03-volunteer-community-admin-governance.md) | [RMP-03](https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64) |
| Registration, profile, login and account recovery | [governance/rmp-09-registration-profile-authentication.md](../governance/rmp-09-registration-profile-authentication.md) | [RMP-09](https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381) |
| Activity analytics and Resource Library | [governance/pending-rmp-developer-discussion.md](../governance/pending-rmp-developer-discussion.md), with module sources linked there | [RMP-11](https://app.notion.com/p/43b520a4e11381e4a700c614eb2ba09f) |
| Finance requirements and developer assessment | [governance/pending-rmp-developer-discussion.md](../governance/pending-rmp-developer-discussion.md) | [Pending RMP Developer Brief](https://app.notion.com/p/42b520a4e11381c69873cb1697cfdf26) |
| Design-system law and accessibility authority | [governance/Design System Laws.md](../governance/Design%20System%20Laws.md) | [Design System Laws Audit](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) |
| Applied design system and UX | [docs/design-system.md](design-system.md) | [Design System & UX Guide](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2) |
| Cross-cutting engineering quality | [docs/engineering-quality.md](engineering-quality.md) | [Design & Engineering Quality Guide](https://app.notion.com/p/427520a4e1138148bd6ec42654217593) |
| Cross-module automation and workflow governance | [governance/rmp-27-automation-workflow-governance.md](../governance/rmp-27-automation-workflow-governance.md) | [RMP-27 — Automation & Workflow Governance](https://app.notion.com/p/43d520a4e11381808181c90e53830f5d) |
| Delivery phases, readiness and handoff | [docs/delivery.md](delivery.md) | [Delivery Plan & Claude Handoff](https://app.notion.com/p/424520a4e1138188aaf3e5f4c7ecc570) |
| Current task status and evidence references | Not duplicated in Git | [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) |

Detailed field contracts, scoring rules, event definitions, data lifecycle requirements and other module-specific details remain in their dedicated specifications. Other documents should summarize only what is necessary and link to the canonical source.

## Design-document reading order

For design or UX work, read in this order:

1. [Active Design System Laws](../governance/Design%20System%20Laws.md).
2. [Applied Design System Specification](design-system.md).
3. [Users, Screens & Page Flows](user-flows.md).
4. Relevant Product Guide and RMP specifications.
5. Live Notion Design System Laws Audit when checking current findings, evidence or validation status.

The [UI/UX Best Practices — Psychology, Behavioral Concepts, Visual Composition & Layout Patterns](../governance/uiuxbestpractices-psychology-behavior-visual-layout.md) is a supporting reference for psychology, behavioral concepts, visual composition and layout patterns. Its principles are contextual heuristics; the Design System Laws and approved product requirements remain authoritative.

## Working and update rules

- Before a task, inspect the relevant current Git files, live Notion pages and existing tracker record.
- Identify the canonical owner of each affected fact before editing.
- Keep active documentation limited to current requirements, decisions, specifications and necessary implementation/validation criteria.
- Replace superseded statements instead of appending decision histories, changelogs or obsolete alternatives.
- Do not duplicate detailed content across the Product Guide, User Flows, permission matrix, RMP specifications and developer brief. Link to the owning source.
- Do not create a new tracker, index, specification or handoff file when an appropriate current document or tracker already exists.
- Update the existing tracker when task status or evidence changes.
- Obtain explicit Product Owner authorization before modifying GitHub or Notion.
- After an authorized change, read back the affected Git and Notion sources and verify their consistency.
- Keep requirements, recommendations, developer assessment, implementation and validation as separate states. Documentation alone does not establish implementation.

## Delivery and handoff

The existing [Delivery & Handoff](delivery.md) document owns the delivery sequence, phase gates and handoff requirements. Use the existing Notion [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) for current work status. Do not create a second roadmap or task tracker.

Claude's implementation start is governed by the file-by-file product-context intake gate in Delivery & Handoff: read the full active documentation set and live Notion sources separately, inspect the designated application repository read-only, and maintain a source-linked context package inside that application repository before changing code. The package must remain current throughout implementation.