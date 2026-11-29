# PacketPulse 2.0 — Documentation Home

## Consolidation map — committed and verified

This project is consolidating the requested topics into the existing canonical Git documents rather than creating a parallel design handbook.

- Design/UX, identity, semantic colour/themes, foundations, components/patterns, motion, responsive layout, content, resources/media, accessibility and design-system governance → `PacketPulse_Documentation/docs/design-system.md`.
- Roles, screens/routes/windows, nested flows, account journey, edge states and workflow acceptance → `PacketPulse_Documentation/docs/user-flows.md`.
- Tailwind CSS, selected Flowbite library, CDN/build boundary, custom styles and integration gate → `PacketPulse_Documentation/docs/engineering-quality.md`.
- Product policy → `docs/product.md`; delivery/handoff → `docs/delivery.md`; live evidence/status → Laws Audit Register.

**Status:** The consolidated Markdown documents are committed in Git and their current file contents have been verified. The owner manually committed and pushed the consolidated files; the three canonical Git documents were fetched and verified on 30 November 2026. Keep Notion's detailed content as the living decision and evidence record. Do not convert it to pointer-only pages until a deliberate content-level crosswalk identifies and preserves unique decisions, tables, source evidence and traceability.

# PacketPulse 2.0 — Documentation Home

## Document registry

[PacketPulse — Document Hub](https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a?pvs=21) is the document inventory and lifecycle tracker. Use this page as the curated navigation and authority index; use the Hub to track document names, categories and lifecycle status. The Hub is not a second documentation source.

<aside>
⚖️

**READ FIRST — Binding source of truth**

The original project source file **Design System [Laws.md source reference](https://app.notion.com/p/PacketPulse-Design-System-Laws-Adoption-Full-Audit-427520a4e11381ee9f3bd9489b4817c7?pvs=21)** is binding across the entire PacketPulse product and delivery lifecycle: planning, architecture, documentation, code, design, UX, testing and releases. The Laws and the current audit register supersede conflicting guidance. The original file is preserved in project source; a direct Notion attachment link is still pending, so do not treat the filename as a clickable URL.

[PacketPulse — Design System Laws Adoption & Full Audit](https://app.notion.com/p/PacketPulse-Design-System-Laws-Adoption-Full-Audit-427520a4e11381ee9f3bd9489b4817c7?pvs=21) — current Notion reconciliation, conflicts, dispositions and evidence status.

</aside>

## Canonical PacketPulse documents

Each document has one purpose. Keep detail in its canonical home; link here rather than copy it.

1. [Product Guide — Vision, Requirements & Decisions](https://app.notion.com/p/PacketPulse-2-0-Product-Guide-424520a4e11381298e1bc37f1430bb11?pvs=21) — product purpose, scope, policies, owner decisions and requirements.
2. [Design System & UX Guide](https://app.notion.com/p/PacketPulse-2-0-Design-System-UX-Guide-424520a4e11381d1a6ffd3757d2fb3a2?pvs=21) — design-system application, foundations, tokens, components, UX and accessibility; subordinate to Laws.
3. [Users, Screens & Page Flows](https://app.notion.com/p/PacketPulse-2-0-Users-Screens-Page-Flows-424520a4e11381828deae2b0206e838c?pvs=21) — user roles, journeys, screens, states, permissions and acceptance behavior.
4. [Delivery Plan & Claude Handoff](https://app.notion.com/p/PacketPulse-2-0-Delivery-Plan-Claude-Handoff-424520a4e1138188aaf3e5f4c7ecc570?pvs=21) — phased plan, audit-before-build gates, handoff and post-build review.
5. [Design & Engineering Quality Master Guide](https://app.notion.com/p/Design_and_Engineering_Quality_Master_Guide-454520a4e1138231874f012732b428a6?pvs=21) — cross-cutting engineering quality, code review and delivery standards; subordinate to Laws and audit.
6. [Laws Audit Register](https://app.notion.com/p/PacketPulse-Design-System-Laws-Adoption-Full-Audit-427520a4e11381ee9f3bd9489b4817c7?pvs=21) — single live record of Law adoption, contradictions, evidence, actions and completion status.

## Git documentation reference map

Use the version-controlled documentation repository for reviewable file history and release snapshots. These paths are **consolidated reference documents**, not guaranteed verbatim exports of the full Notion pages. The Notion pages remain the living collaboration documents; the application repository is authoritative for implementation.

| Notion page / topic | Git file | When to consult |
| --- | --- | --- |
| Product Guide | `PacketPulse_Documentation/docs/product.md` | Versioned product intent, scope and decisions |
| Design System & UX Guide | `PacketPulse_Documentation/docs/design-system.md` | Versioned design-system application and UX guidance |
| Design System Laws | `PacketPulse_Documentation/governance/Design System Laws.md` | Binding governing standard; use with the live Laws Audit Register |
| Users, Screens & Page Flows | `PacketPulse_Documentation/docs/user-flows.md` | Versioned roles, journeys, screens and acceptance behavior |
| Delivery Plan & Claude Handoff | `PacketPulse_Documentation/docs/delivery.md` | Versioned phases, gates and handoff |
| Design & Engineering Quality Master Guide | `PacketPulse_Documentation/docs/engineering-quality.md` | Versioned cross-cutting engineering and quality standard |
| Documentation map / authority / migration rules | `PacketPulse_Documentation/docs/README.md` | Find the canonical file, understand authority and reconcile before migration |
| Notion export policy | `PacketPulse_Documentation/notion/README.md` | Understand export provenance, update rules and limitations |

**How to use the two surfaces:** consult Notion for current working decisions, discussions, audit findings and owner-approved updates; consult Git for committed, reviewable snapshots and change history. Before replacing a detailed Notion page with a short pointer, reconcile all unique decisions, tables, evidence and traceability against its Git counterpart and record the migration. Git edits do not automatically update Notion, and Notion edits do not automatically update Git.

**Conflict handling:** the Design System Laws govern design-system and quality conflicts; the live Laws Audit Register records current findings and dispositions. Product-owner-approved canonical Notion decisions are the active working record until explicitly reconciled and versioned in Git. The app repository determines what is actually implemented.

## Source-of-truth boundaries

- **Design System Laws source file:** governing standard. Preserve the original source; amend only through a separately approved superseding source. Its direct Notion attachment link is pending.
- **Laws Audit Register:** current reconciliation, decisions, findings and evidence. Do not copy its register into other pages.
- **Product Guide:** current product intent and owner-approved decisions.
- **Design System & UX Guide:** current design-system application, not a competing authority.
- **Users, Screens & Page Flows:** functional behavior and UX acceptance.
- **Delivery Plan & Handoff:** phase sequencing, audit-before-build, implementation and review.
- **Master Guide:** cross-cutting engineering quality; must not restate or override product-specific canonical decisions.
- **Git documentation:** versioned, reviewable history and release artifacts. Repository implementation remains the source of truth for actual code. Notion is the living product documentation workspace.

## Maintenance and deletion policy

Every document must have one clear purpose, canonical location, owner, status and last-reviewed date. Prefer links to canonical content. When superseding a document, preserve useful decisions and history, inspect inbound references, point readers to the replacement, then archive or delete only after the loss/link check is recorded. Do not delete original research, source attachments or approved decisions merely because they are old; mark them as historical evidence.

**Current repository status — 29 November 2026:** The documentation repository has been cleaned and pushed manually by the owner. The `notion/` directory and README are in place; canonical Notion exports and further documentation alignment are still being completed. This index does not claim that application source code or implementation has been audited. Inspect the live Git repository and commit history for current repository contents; Notion remains the living product documentation workspace.