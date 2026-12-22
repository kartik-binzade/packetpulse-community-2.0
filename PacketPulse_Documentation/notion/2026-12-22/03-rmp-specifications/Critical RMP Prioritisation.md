<!-- Notion snapshot | source_id: 439520a4-e113-8140-acd9-f1f8837fce5a | source_url: https://app.notion.com/p/439520a4e1138140acd9f1f8837fce5a?pvs=204 | last_edited: 2026-12-17T06:06:07.741Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/439520a4e1138140acd9f1f8837fce5a as of 2026-12-17T06:06:07.759Z:
<page url="https://app.notion.com/p/439520a4e1138140acd9f1f8837fce5a">
<ancestor-path></ancestor-path>
<properties>
{"title":"Critical RMP Prioritisation — RMP-16 to RMP-26"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Status:</b> RECOMMENDED priority baseline — pending Product Owner confirmation<br /><b>Reviewed:</b> 17 December 2026<br /><b>Purpose:</b> Select the critical requirements workstreams that should be specified next without changing the confirmed release direction.

## 1. Release boundary

The canonical Product Guide confirms one full-scale production release, not an MVP, pilot or phased/partial public release. This prioritisation therefore controls the order and depth of requirements work; it does not remove or cancel any confirmed product scope.

A critical priority means the capability is necessary to deliver a core product loop, make an already-approved role or workflow usable, establish trustworthy evidence, or operate the platform safely. Priority is a recommendation, not an approval of detailed requirements.

## 2. Critical sequence — recommended

| Priority | RMP | Reason |
| --- | --- | --- |
| Critical | RMP-16 — Practical Labs & Lab Management | Practice is a core step in the Learn → Practice → Prove → Verify journey. Practical lab progress also has an approved 40% share in the RMP-11 activity model. |
| Critical | RMP-17 — Assessments, Skill Verification & Certificates | Assessments are the evidence boundary between self-declared skills and verified skills, badges, credentials and recruiter-facing evidence. |
| Critical | RMP-18 — Community Q&A, Discussions & Groups | Technical knowledge exchange and community participation are central product value, not an optional social add-on. |
| Critical | RMP-19 — Mentoring, Sessions & Events | The approved Mentor / Instructor role has assigned learner and session scope; operational workflows are needed to make that role usable. |
| Critical | RMP-23 — Messaging & Notification Centre | Verification, approval, role requests, moderation, mentoring and other stateful workflows need reliable, privacy-safe communication. |
| Critical | RMP-24 — Community Operations Centre Workflows | Community Admin and scoped Admins need operational queues and controlled workflows to govern users, content, moderation, team and sessions. |
| Critical | RMP-26 — Community Policies, Privacy Notices & Trust | Privacy, consent, community safety, data-use transparency and policy governance are production-readiness foundations. Existing legal-review blockers must remain visible. |

## 3. Deferred as standalone RMP specifications

These workstreams remain on the broader roadmap and are not deleted. Their standalone specifications should wait until the dependencies below are clearer.

- <b>RMP-20 — Services Catalogue, Pricing & Entitlements:</b> defer until the open RMP-12 finance/provider/payment-route assessment informs service purchase, entitlement, refund and settlement design.
- <b>RMP-21 — Member Dashboard & Progress Centre:</b> define progress and evidence inside RMP-15/16/17 first; consolidate the presentation after the source records and user tasks are known. RMP-11's approved Community Admin analytics and Member-facing leaderboard rules remain separate and unchanged.
- <b>RMP-22 — Search, Discovery & Recommendations:</b> retain necessary local browse, search and filters inside each module, including existing resource and recruiter discovery. Defer a cross-platform ranking/recommendation system until indexed data, consent, freshness and explainability are specified.
- <b>RMP-25 — Public Website & Information Architecture:</b> the public/protected boundary, Member registration, public-safe resources and JD visibility are already represented in the canonical Product Guide and Users, Screens & Page Flows. Avoid duplicating them in a new standalone specification; add only genuine gaps to those existing sources.

## 4. Cross-RMP constraints

1. Preserve the existing role model: Member, HR / Recruiter, Mentor / Instructor, Volunteer, Admin and Community Admin / SuperAdmin. Do not invent another role.
2. Community Admin retains ultimate authority. Normal Admin permissions require explicit module, action and data/record scope; no blanket group grants or sub-delegation.
3. Mentor / Instructor status does not grant course or content publication rights. Managed-content actions remain governed by RMP-08 and RMP-06.
4. Pending Members retain only the existing public-content access. Protected community, lab and assessment capabilities require the relevant approved access.
5. Keep self-declared skills, course completion, lab evidence, assessment evidence, verified skills, certificates and employment evidence distinct.
6. Preserve RMP-10 export/deletion/retention rules, RMP-13 public JD redaction, RMP-11 scoring/event rules and RMP-12 finance boundaries.
7. Server-side access enforcement, auditability, accessible states, safe failure/recovery and evidence-backed status are required. A screen or document is not proof of implementation.
8. Do not select vendors, providers, cloud lab platforms, messaging channels or external meeting tools in these RMP drafts. Developers should assess feasible options and trade-offs.

## 5. Change control

The seven critical RMPs are recommended draft specifications. Their proposed defaults remain OPEN until the Product Owner explicitly confirms them. Developer feasibility, security, privacy and implementation validation are separate gates. The four deferred workstreams remain Not Started / lower priority until dependencies or release needs justify reopening them.
</content>
</page>