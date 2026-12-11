# Documentation map and source-of-truth rules

**Owner:** Product Owner  
**Status:** Canonical documentation index  
**Reviewed:** 2026-12-11

## Authority order

1. **[Design System Laws](../governance/Design%20System%20Laws.md)** — active PacketPulse-adapted binding standard. It applies across planning, design, code, UX, tests, release and maintenance. The [Origin](../governance/Design%20System%20Laws-%28Origin%29.md) is preserved unchanged as backup/reference only.
2. **Notion Laws Audit Register** — live audit findings, reconciliation, evidence, actions and status. It does not replace the Laws.
3. **Canonical product and governance specifications in this repository** — owner-approved product policy, workflows, roles, permissions and detailed topic contracts.
4. **Implementation repository** — [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site), the owner-designated target for the greenfield application build; actual code, configuration, dependencies, runtime behavior and test evidence live there.
5. **Historical exports, prototypes and discussions** — provenance and context only; not current authority unless explicitly re-adopted.

## Repository boundaries and developer handoff

- **Documentation repository:** [kartik-binzade/packetpulse-community-2.0](https://github.com/kartik-binzade/packetpulse-community-2.0). It owns the versioned product, governance, design, workflow, quality and delivery documentation.
- **Implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). This is the owner-designated target for the greenfield application build.
- **Legacy application repository:** `kartik-binzade/packetpulse` is out of scope. Do not use it as a baseline, copy from it or modify it.
- Keep the documentation and implementation repositories separate. The owner-confirmed core stack is Next.js (application framework/backend service), PostgreSQL through Supabase, Redis, Vercel, Render and Tailwind CSS. The owner-designated deployment targets are `https://test.packetpulse.in/` for testing and `https://packetpulse.in/` for production; target designation does not independently establish deployment or environment readiness.
- Build from the current owner-approved requirements and separately approved greenfield architecture. Do not treat any earlier application implementation or its technical choices as the baseline for this build.
- No component library is prescribed; Claude selects the best fit under the Design System Laws and documented quality criteria.
- Supporting technologies, libraries and services may be added when justified, with rationale and impact documented. Do not replace the confirmed core stack without owner approval; separate product/provider/finance/privacy decisions still require their relevant approval.
- **Handoff gate:** complete the open owner decisions and required documentation first; then hold the developer briefing and hand over the complete current documentation set. Implementation starts after that handoff, not merely because the repository has been identified.

## One-topic ownership

| Topic | Canonical home | Not duplicated in |
|---|---|---|
| Product purpose, scope, policy and product decisions | [product.md](product.md) | Design guide, handoff, repeated overview text |
| Design-system rules and applied design direction | [Design System Laws](../governance/Design%20System%20Laws.md) + [design-system.md](design-system.md) | Product requirements, flow specifications |
| General UX/UI principles and heuristic reference | [ux_ui_design_principles_guide.md](../governance/ux_ui_design_principles_guide.md) | Active PacketPulse Laws and applied design specification |
| User journeys, screens and workflow acceptance | [user-flows.md](user-flows.md) | Product overview, design guide |
| Role × module × action permissions and data scope | [role-module-permission-matrix.md](../governance/role-module-permission-matrix.md) | Repeated role/permission matrices |
| Volunteer and Community Admin governance, including privileged recovery | [rmp-03-volunteer-community-admin-governance.md](../governance/rmp-03-volunteer-community-admin-governance.md) | Product summaries and developer brief |
| Member registration, profile fields, login and account recovery | [rmp-09-registration-profile-authentication.md](../governance/rmp-09-registration-profile-authentication.md) | Product summary, user-flow overview, permission matrix, README and developer brief |
| Delivery sequence, phase gates and handoff | [delivery.md](delivery.md) | Engineering standard, audit register |
| Cross-cutting code quality and review | [engineering-quality.md](engineering-quality.md) | Product/UX specifications |
| Current Laws findings and evidence status | Notion [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) | Local copied audit tables |
| Current design/product collaboration index | Notion [Documentation Home](https://app.notion.com/p/34f520a4e11383088bfa01aac2ceca12) | Duplicate Git page content |
| Actual app implementation | [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site) | This documentation repository |

### Design-document reading order

1. **Active governing standard:** governance/Design System Laws.md.
2. **Applied PacketPulse specification:** docs/design-system.md. This is where the selected palette direction and applied design mappings are maintained.
3. **Supporting general reference:** governance/ux_ui_design_principles_guide.md. Use its UX/UI principles as context-dependent heuristics, not as project policy.
4. **Historical source:** governance/Design System Laws-(Origin).md. Preserve for provenance; do not treat it as the active standard.

The approved design workflow is **code-first, no Figma**: written decisions/specifications → DTCG-compatible JSON token source (to be established) → generated CSS/platform tokens → typed components/APIs → rendered screens/states and validation. The owner-confirmed palette direction must remain distinct from recommended token ramps/semantic mappings and from verified implementation.
**RMP-09 field contract:** The dedicated RMP-09 file is the only source for exact UI labels, stable field identifiers, input types, required/optional/conditional rules and authentication behavior. Other documents may summarize access consequences and link to it, but must not maintain a second detailed field list. If a field identifier or owner-confirmed rule needs to change, update the canonical specification first and reconcile its links/summaries deliberately.

## Notion migration contract

The following Notion pages are the living sources used to prepare and maintain this Git package.

**Notion synchronization boundary — owner direction, 11 December 2026:** Read and update living Notion pages through the Notion app. The dated exports under `PacketPulse_Documentation/notion/` are snapshots, not live Notion pages; leave them unchanged when editing current documentation. The owner will refresh and push those export files manually later. Do not treat a Git export edit as a Notion app update, or a Notion app update as an automatic Git synchronization.

- [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11) → product.md
- [RMP-03 — Volunteer & Community Admin Governance](https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64) → ../governance/rmp-03-volunteer-community-admin-governance.md
- [RMP-09 — Registration, Profile, Login & Account Recovery](https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381) → ../governance/rmp-09-registration-profile-authentication.md
- [Design System & UX Guide](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2) → ../governance/Design System Laws.md + design-system.md
- [Design System Laws (Origin)](https://app.notion.com/p/427520a4e11380fd8019d4fd1136470d) → ../governance/Design System Laws-(Origin).md (backup/reference only)
- [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) → live audit evidence and remediation status (not duplicated in Git)
- [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c) → user-flows.md
- [Delivery Plan & Claude Handoff](https://app.notion.com/p/424520a4e1138188aaf3e5f4c7ecc570) → delivery.md
- [Design & Engineering Quality Guide](https://app.notion.com/p/427520a4e1138148bd6ec42654217593) → engineering-quality.md
- [Pending RMP Developer & Internal Team Discussion Brief](https://app.notion.com/p/42b520a4e11381c69873cb1697cfdf26) → ../governance/pending-rmp-developer-discussion.md

**Laws pointer note — owner direction, 11 December 2026:** `governance/Design System Laws.md` is the active adapted standard. The legacy link to the Origin within `docs/design-system.md` is intentionally left unchanged under the owner's explicit instruction not to modify that file; it must not be interpreted as making the Origin the active governing version. The applied design specification remains read-only for this change.

The Notion Product Guide is the parent for the dedicated RMP-03 and RMP-09 specification pages. The detailed RMP specifications own their respective topic requirements; the Product Guide, User Flows, permission matrix and discussion brief contain concise summaries and links only.

**Migration action after upload:** reconcile each full Notion page against its corresponding Git file, then make the Notion page a short pointer to its Git file only where the full content has been reconciled and no unique decision, table, evidence or traceability is lost. Do not paste a full Git file into Notion. Keep the Laws Audit Register and Documentation Home in Notion because they are live workspace/navigation functions; link to them from Git rather than mirror their dynamic contents.

**Migration completeness note:** these files are current, source-grounded consolidated specifications; they are not a verbatim block-for-block export of every long Notion page or historical attachment. Before replacing a long Notion page with a pointer, compare its remaining sections, decisions, tables and traceability IDs against this Git version and migrate any still-current unique material into its owning file. Do not discard details merely to make the migration appear complete.

## Historical material and exports

Do not move dated exports, discussion transcripts, approved prototype registers, old token snapshots, source manifests, checksum lists or repository bundles into the active docs tree. Preserve them for provenance. A dated Notion export remains a historical snapshot even after the live Notion page changes. Historical material must not silently override current guidance.
