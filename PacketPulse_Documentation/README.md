# PacketPulse 2.0

**Connect, Learn & Grow Together.**

PacketPulse is a technical community and career-growth platform that connects learning, hands-on practice, skill evidence, professional identity, community knowledge and opportunity.

## Start here

1. [`governance/Design System Laws.md`](governance/Design%20System%20Laws.md) — binding product-wide design-system standard.
2. [`docs/README.md`](docs/README.md) — document map and source-of-truth policy.
3. [`docs/product.md`](docs/product.md) — product intent and current decisions.
4. [`docs/design-system.md`](docs/design-system.md) — design-system application and audit status.
5. [`docs/user-flows.md`](docs/user-flows.md) — user journeys, behavior and acceptance.
6. [`docs/delivery.md`](docs/delivery.md) — audit-first delivery and phase gates.
7. [`docs/engineering-quality.md`](docs/engineering-quality.md) — cross-cutting engineering quality.

## Documentation versus application

This repository is the **versioned documentation source** for the listed PacketPulse product specifications. Notion remains the collaboration surface and audit tracker; its corresponding pages should link to these Git files rather than duplicate their full contents.

The application repository is the source of truth for implementation. This repository does not establish that a design, feature, test, deployment, or accessibility condition is implemented.

## Current source status

- Governing Laws and current Notion audit were read on **29 November 2026**.
- The accessible Git snapshot was pushed **27 November 2026** and is a historical documentation archive, not current product truth.
- The new package is reconciled to current canonical Notion pages and the 29 November Laws instruction.
- Repository tree inspection found no application source, package manifest, route/model code or runtime instructions in the root snapshot. Do not use this documentation repo to infer app architecture.

## Change discipline

Update the relevant canonical file in the same change as its decision/specification. Keep one topic in one file. Record status, owner, review date and unresolved evidence. Do not copy whole specifications into Notion, release notes, audit logs or handoff files; link to them.
