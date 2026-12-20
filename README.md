# PacketPulse Community 2.0

This repository is the **planning and documentation workspace** for PacketPulse Community 2.0. It maintains the product requirements, governance, user journeys, design standards, engineering guidance, delivery plan and developer handoff material.

**This repository is not the application implementation.** Application implementation is maintained separately. Keep product planning, requirements and delivery documentation here; do not add application source code or runtime configuration to this repository.

## Start here

1. [Product Guide](PacketPulse_Documentation/docs/product.md) — product purpose, scope, principles and confirmed decisions.
2. [Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md) — roles, journeys, screens, routes, states and workflow behavior.
3. [Role × Module × Permission Matrix](PacketPulse_Documentation/governance/role-module-permission-matrix.md) — permissions, authority and data scope.
4. [Design System Laws](PacketPulse_Documentation/governance/Design%20System%20Laws.md) — binding design, UX and accessibility standard.
5. [Design System Specification](PacketPulse_Documentation/docs/design-system.md) — applied visual system, foundations, tokens and components.
6. [Engineering Quality Guide](PacketPulse_Documentation/docs/engineering-quality.md) — cross-cutting technical and quality requirements.
7. [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md) — delivery phases, readiness gates and developer handoff.
8. [Pending RMP Developer Discussion](PacketPulse_Documentation/governance/pending-rmp-developer-discussion.md) — technical assessments and owner decisions still required.
9. [Critical RMP Prioritisation](PacketPulse_Documentation/governance/critical-rmp-prioritisation.md) — recommended sequencing for the applicable RMP workstreams.

For the complete document map, authority rules and topic ownership, read [PacketPulse Documentation README](PacketPulse_Documentation/docs/README.md).

## Documentation and decision sources

- The live Notion pages are used for owner decisions, active collaboration, audit findings and task status.
- The current `main` branch contains the versioned product and technical documentation.
- GitHub and Notion do not synchronize automatically. Reconcile affected sources deliberately and verify both after an authorized change.
- The [Documentation Readiness & Decision Tracker](https://app.notion.com/p/42d520a4e11381b3a967e8cbb88a60d5) is the existing project tracker. Use it; do not create a parallel roadmap or task database.
- The [ChatGPT Project Continuity Log](https://app.notion.com/p/42f520a4e1138191a1e3cd5350eea5f5) is only a ChatGPT handover aid. It is not a product, design, architecture or developer source.

## Working rules

- Read the relevant current GitHub documents and live Notion pages before making recommendations or edits.
- Keep one canonical source per topic. Link to detailed specifications instead of copying their content.
- Keep active documents limited to current decisions, requirements and specifications. Replace superseded wording; do not append decision histories, changelogs or outdated guidance.
- Distinguish CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW, PARTIALLY RESOLVED and RESOLVED accurately.
- Discussion is not authorization to edit. Make changes only after explicit Product Owner approval.
- Documentation is not implementation evidence. Never claim a feature is built, tested or production-ready without direct evidence.

## Developer handoff

Use [Delivery & Handoff](PacketPulse_Documentation/docs/delivery.md) and the [Product Context & Developer Handover Brief](Product_Context_Claude_Development_Brief.md) as orientation. The detailed product, governance, workflow, design and quality specifications remain authoritative for their respective topics.