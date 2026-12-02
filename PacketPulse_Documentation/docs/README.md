# Documentation map and source-of-truth rules

**Owner:** Product Owner  
**Status:** Canonical documentation index  
**Reviewed:** 2026-11-29

## Authority order

1. **Design System Laws** — immutable governing standard supplied by the owner. It applies across planning, design, code, UX, tests, release and maintenance.
2. **Notion Laws Audit Register** — live audit findings, reconciliation, evidence, actions and status. It does not replace the Laws.
3. **Canonical product specifications in this repository** — current, version-controlled product and delivery details.
4. **Implementation repository** — actual code, configuration, dependencies, runtime behavior and test evidence.
5. **Historical exports, prototypes and discussions** — provenance and context only; not current authority unless explicitly re-adopted.

## One-topic ownership

| Topic | Canonical home | Not duplicated in |
|---|---|---|
| Product purpose, scope, policy and product decisions | [`product.md`](product.md) | Design guide, handoff, Notion body |
| Design-system rules and applied design direction | [`design-system.md`](design-system.md) + Laws | Product requirements, flow specs |
| User journeys, screens and workflow acceptance | [`user-flows.md`](user-flows.md) | Product overview, design guide |\n| Role × module × action permissions and data scope | [`../governance/role-module-permission-matrix.md`](../governance/role-module-permission-matrix.md) | Product overview, duplicated role tables |
| Delivery sequence, phase gates and handoff | [`delivery.md`](delivery.md) | Engineering standard, audit register |
| Cross-cutting code quality and review | [`engineering-quality.md`](engineering-quality.md) | Product/UX specifications |
| Current Laws findings and evidence status | Notion [Laws Audit Register](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7) | Local copied audit tables |
| Current design/product collaboration index | Notion [Documentation Home](https://app.notion.com/p/34f520a4e11383088bfa01aac2ceca12) | Duplicate Git page content |
| Actual app implementation | Application repository | This documentation repository |

## Notion migration contract

The following Notion pages are currently the detailed living pages that were used to prepare this Git package:

- [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11) → `product.md`
- [Design System & UX Guide](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2) → `design-system.md`
- [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c) → `user-flows.md`
- [Delivery Plan & Claude Handoff](https://app.notion.com/p/424520a4e1138188aaf3e5f4c7ecc570) → `delivery.md`
- [Engineering Quality Master Guide](https://app.notion.com/p/454520a4e1138231874f012732b428a6) → `engineering-quality.md`

**Migration action after upload:** reconcile each full Notion page against its corresponding Git file, then make the Notion page a short pointer to its Git file, with purpose, owner/status and link. Do not paste the full Git file into Notion. Keep the Laws Audit Register and Documentation Home in Notion because they are live workspace/navigation functions; link to them from Git rather than mirror their dynamic contents.

**Migration completeness note:** these files are current, source-grounded consolidated specifications prepared from the accessible Notion page content; they are not a verbatim block-for-block export of every long Notion page or historical attachment. Before replacing a long Notion page with a pointer, compare its remaining sections, decisions, tables and traceability IDs against this Git version and migrate any still-current unique material into its owning file. Do not discard details merely to make the migration appear complete.

## Historical material

Do not move dated exports, discussion transcripts, approved prototype registers, old token snapshots, source manifests, checksum lists or repository bundles into the active docs tree. Preserve them outside the active repository if they are needed for provenance. Historical material must not silently override current guidance.
