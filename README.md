# PacketPulse 2.0

**Connect, Learn & Grow Together.**

PacketPulse is a technical community and career-growth platform connecting learning, hands-on practice, skill evidence, professional identity, community knowledge and opportunity.

This repository is the **project documentation and provenance repository**. It is not the application source-code repository.

**Developer handoff entry point:** read [Product Context & Developer Handover Brief](Product_Context_Claude_Development_Brief.md) when preparing for the developer briefing. It is an orientation and index, not a substitute for the canonical specifications. The implementation repository is [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site).

## Start here

Read these in order:

1. **[Design System Laws](PacketPulse_Documentation/governance/Design%20System%20Laws.md)** — active PacketPulse-adapted, binding design-system standard. It governs planning, design, UX, documentation, implementation quality, testing and releases.
2. **[Documentation map and authority](PacketPulse_Documentation/docs/README.md)** — canonical file ownership, precedence, migration and reconciliation rules.
3. **[Product Guide](PacketPulse_Documentation/docs/product.md)** — product intent, scope, principles and decisions.
4. **[Design System & UX](PacketPulse_Documentation/docs/design-system.md)** — how the Laws apply to design foundations, tokens, components and UX.
5. **[Users, Screens & Page Flows](PacketPulse_Documentation/docs/user-flows.md)** — user groups, journeys, functional behavior and acceptance.
6. **[Delivery Plan & Handoff](PacketPulse_Documentation/docs/delivery.md)** — documentation-first greenfield delivery, developer briefing, full documentation handoff and phase gates.
7. **[Engineering Quality](PacketPulse_Documentation/docs/engineering-quality.md)** — cross-cutting engineering and review standards.
8. **[Notion export policy](PacketPulse_Documentation/notion/README.md)** — export provenance, synchronization and preservation rules.

The [documentation package README](PacketPulse_Documentation/README.md) is the entry point inside the documentation folder. This repository-root README provides the wider project context.

## Source-of-truth and authority

Use the following boundaries; do not treat every file as equally authoritative:

- **Design System Laws:** `PacketPulse_Documentation/governance/Design System Laws.md` is the active, PacketPulse-adapted binding standard. The file suffixed `(Origin)` is preserved unchanged as backup/reference only. Conflicting legacy design or quality guidance must be corrected or explicitly superseded.
- **Notion Laws Audit Register:** live record of audit findings, evidence, dispositions and remediation status.
- **Canonical Notion pages:** living working documentation and owner-approved current decisions. The Git versions are reviewable snapshots/consolidated references and may not be verbatim exports.
- **Canonical files under `PacketPulse_Documentation/docs/`:** versioned specifications. Keep each topic in its designated file and preserve decision history.
- **Application implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site) is the designated target and becomes the source of truth for what is actually implemented once development begins. Verify code, routes, models, dependencies, tests and runtime behavior there.
- **Historical exports, prototypes, discussions and research:** provenance or inspiration only; they are not automatically current requirements.

When sources conflict, follow the Laws for governed design-system/quality matters, consult the live audit register for current findings, and resolve product decisions through the owner-approved canonical Notion record. Reconcile and version the resolution in Git. Never infer implementation or compliance from documentation alone.

The implementation is a **greenfield build** based on current owner-approved requirements and the confirmed core stack: **Next.js, PostgreSQL through Supabase, Redis, Vercel, Render and Tailwind CSS**. The owner-designated deployment targets are **testing: [test.packetpulse.in](https://test.packetpulse.in/)** and **production: [packetpulse.in](https://packetpulse.in/)**. The legacy application repository `kartik-binzade/packetpulse` is out of scope and must not be used as a baseline, copied from or modified. Claude may add justified supporting technologies/services; no component library is mandated, and Claude selects the best fit under the Design System Laws and quality requirements. Do not replace the confirmed core stack without owner approval. Do not start implementation until open owner decisions in the agreed initial scope and the required documentation are complete, followed by the developer briefing and handover of the complete documentation set.

## Canonical documentation map

| Topic | Versioned Git file |
|---|---|
| Product intent and decisions | `PacketPulse_Documentation/docs/product.md` |
| Member registration, profile fields, login and account recovery | `PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md` |
| Volunteer and Community Admin governance / privileged recovery | `PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md` |
| Role, module, action permissions and data scope | `PacketPulse_Documentation/governance/role-module-permission-matrix.md` |
| Design-system application and UX | `PacketPulse_Documentation/docs/design-system.md` |
| Binding design-system governance | `PacketPulse_Documentation/governance/Design System Laws.md` |
| Original Laws source (backup/reference only) | `PacketPulse_Documentation/governance/Design System Laws-(Origin).md` |
| Roles, journeys, screens and acceptance | `PacketPulse_Documentation/docs/user-flows.md` |
| Delivery phases and handoff | `PacketPulse_Documentation/docs/delivery.md` |
| Engineering quality and review | `PacketPulse_Documentation/docs/engineering-quality.md` |
| File ownership, authority and migration | `PacketPulse_Documentation/docs/README.md` |
| Notion exports and preservation policy | `PacketPulse_Documentation/notion/README.md` |

The Notion Documentation Home maintains links to the corresponding living pages and this file map. Use the [Notion Documentation Home](https://app.notion.com/p/34f520a4e11383088bfa01aac2ceca12) for navigation and the [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) for live audit status.

## Working method

Before implementation:

1. Read the Laws and all relevant current canonical Git and Notion documentation.
2. Close the owner decisions required for the agreed initial scope; keep recommendations, OPEN items and developer-review items clearly distinguished.
3. Complete and reconcile the requirements, user-flow, design-system, security/privacy, quality, architecture and acceptance documentation needed for that scope.
4. Hold the developer briefing and hand over the complete documentation set.
5. Start the greenfield build in the designated application repository using only the owner-approved requirements and architecture.
6. Validate actual behavior with tests and evidence; report what was and was not verified.


During implementation, Claude builds the approved greenfield application in the designated implementation repository; the developer reviews Claude's technical proposals and changes. Product Owner approval remains required for owner-controlled decisions and consequential deviations. See the Delivery Plan for the responsibility boundaries and review evidence requirements.

The product's trust boundary matters: self-declared skills, assessment evidence, verified skills, certificates, employment evidence and community reputation are distinct. Do not claim verification, accessibility, production readiness, test success or deployment without traceable evidence. Favor truthful progress, privacy, user autonomy and respectful, non-coercive UX.

## Repository contents and limitations

The current repository is organized around:

- `PacketPulse_Documentation/docs/` — consolidated canonical specifications.
- `PacketPulse_Documentation/governance/` — governing Laws.
- `PacketPulse_Documentation/notion/` — selected Notion-origin exports and their policy.
- `PacketPulse_Documentation/REPOSITORY_MANIFEST.tsv` — inventory of packaged files.
- `PacketPulse_Documentation/*SHA256*` — integrity/checksum records for applicable source and package files.

This repository does **not** contain application source or establish the implementation stack. The separate target is [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). Its designation does not itself approve the technical architecture; the current greenfield architecture must be documented and approved before implementation begins.

## Synchronization and history

Git and Notion do not synchronize automatically:

- A Notion edit must be reconciled into the relevant Git file and committed when it changes versioned guidance.
- A Git edit must be reflected in Notion when the living page, audit record or owner decision needs updating.
- Export files are snapshots. Refresh them intentionally and preserve provenance.
- Before making a Notion page pointer-only, reconcile all unique decisions, tables, evidence and traceability. Do not delete original source material until loss and reference checks are complete.
- Preserve historical artifacts and checksums; clearly label superseded material rather than presenting it as current.

Living Notion pages are read and updated through the Notion app. The dated exports under `PacketPulse_Documentation/notion/` remain snapshots and are not edited as substitutes for live Notion updates; the owner will refresh and push those exports manually later. A Notion edit must be deliberately reconciled into the relevant versioned Git file when it changes versioned guidance, and a Git edit must be reflected in Notion when the living page, audit record or owner decision needs updating. The owner manually manages Git commits and pushes. Connector-based review or edits must not be described as a push unless a commit/push result confirms it.

## Current snapshot note

As of **11 December 2026**, the implementation target remains [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). The legacy `kartik-binzade/packetpulse` application repository is excluded. The delivery process is documentation-first and greenfield: complete in-scope owner decisions and required documentation, then hold the developer briefing and hand over the full documentation set before implementation starts. The owner-designated deployment targets are `https://test.packetpulse.in/` for testing and `https://packetpulse.in/` for production. The owner previously confirmed (8 December) that the core stack and Vercel/Render setup are configured and working and that `packetpulse.in` was tested by the project team; the test-domain target has not been independently verified by this documentation update. Preserve the existing operational setup. This update does not modify application code or independently test infrastructure/domain behavior.

## Product principle

PacketPulse is not merely a job board. Its intended growth loop is:

**Learn → Practice → Prove → Verify → Connect → Get hired → Grow**

Build a coherent, accessible, trustworthy platform—not disconnected screens or unsubstantiated claims.
