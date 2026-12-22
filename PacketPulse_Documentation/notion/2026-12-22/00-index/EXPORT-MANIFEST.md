# Live Notion snapshot manifest — 22 December 2026

- Snapshot: `2026-12-22`
- Source: live PacketPulse Notion workspace
- Export format: Notion-flavoured Markdown page fetches; JSON database row exports; Markdown schema notes.
- Status: **PARTIAL** — 26 Notion pages and two database exports were committed. One Notion attachment remains unexported.
- Notion page fetches returned `verification.state = unverified` in the retrieved metadata. The fetch responses did not expose `truncated`, `unknown_block_count` or `unknown_block_ids`; therefore the snapshot preserves the content returned by the connector but cannot certify that all nested blocks/attachments were returned.

## Page inventory

### 00-index
- Documentation Home — `00-index/Documentation Home.md` — `34f520a4-e113-8308-8bfa-01aac2ceca12`

### 01-product-and-journeys
- Product Guide — `01-product-and-journeys/Product Guide.md` — `424520a4-e113-8129-8e1b-c37f1430bb11`
- Users, Screens & Page Flows — `01-product-and-journeys/Users, Screens & Page Flows.md` — `424520a4-e113-8182-8dea-e2b0206e838c`

### 02-governance
- Platform Governance & Admin Permissions — `02-governance/Platform Governance & Admin Permissions.md` — `43b520a4-e113-8178-9eeb-f0f7209b181d`
- RMP-03 Volunteer & Community Admin Governance — `02-governance/RMP-03 Volunteer & Community Admin Governance.md` — `42c520a4-e113-814b-8906-dcbd1b0d9d64`
- RMP-09 Registration & Authentication — `02-governance/RMP-09 Registration & Authentication.md` — `42c520a4-e113-81d6-b3b2-d11c45ecd381`
- Activity Analytics & Resource Library — `02-governance/Activity Analytics & Resource Library.md` — `43b520a4-e113-81e4-a700-c614eb2ba09f`
- Data Governance, Privacy & Trust — `02-governance/Data Governance, Privacy & Trust.md` — `43b520a4-e113-8137-a8d2-f94bad89fc72`
- RMP-27 Automation & Workflow Governance — `02-governance/RMP-27 Automation & Workflow Governance.md` — `43d520a4-e113-8180-8181-c90e53830f5d`

### 03-rmp-specifications
- Pending RMP Developer & Internal Team Discussion Brief — `03-rmp-specifications/Pending RMP Developer & Internal Team Discussion Brief.md` — `42b520a4-e113-81c6-9873-cb1697cfdf26`
- RMP-15 Learning & Course Management — `03-rmp-specifications/RMP-15 Learning & Course Management.md` — `439520a4-e113-8164-b06a-c2f254af96ed`
- RMP-16 Practical Labs & Lab Management — `03-rmp-specifications/RMP-16 Practical Labs & Lab Management.md` — `439520a4-e113-8136-adb0-f777fdfc05b9`
- RMP-17 Assessments, Skill Verification & Certificates — `03-rmp-specifications/RMP-17 Assessments, Skill Verification & Certificates.md` — `439520a4-e113-816b-8e3f-e4d15a8eb5ed`
- RMP-18 Community Q&A, Discussions & Groups — `03-rmp-specifications/RMP-18 Community Q&A, Discussions & Groups.md` — `439520a4-e113-8138-964a-ca648df84677`
- RMP-19 Mentoring, Sessions & Events — `03-rmp-specifications/RMP-19 Mentoring, Sessions & Events.md` — `439520a4-e113-81b1-88f7-d477f84af532`
- RMP-23 Messaging & Notification Centre — `03-rmp-specifications/RMP-23 Messaging & Notification Centre.md` — `439520a4-e113-812e-ace7-c1d08f020aec`
- RMP-24 Community Operations Centre — `03-rmp-specifications/RMP-24 Community Operations Centre.md` — `439520a4-e113-8186-be6b-f74b295c3f25`
- RMP-26 Community Policies, Privacy & Trust — `03-rmp-specifications/RMP-26 Community Policies, Privacy & Trust.md` — `439520a4-e113-81f4-ad4f-f81d9e3c37f1`
- Critical RMP Prioritisation — `03-rmp-specifications/Critical RMP Prioritisation.md` — `439520a4-e113-8140-acd9-f1f8837fce5a`

### 04-design-and-ux
- Design System & UX Guide — `04-design-and-ux/Design System & UX Guide.md` — `424520a4-e113-81d1-a6ff-d3757d2fb3a2`
- Design System Laws Adoption & Full Audit — `04-design-and-ux/Design System Laws Adoption & Full Audit.md` — `427520a4-e113-81ee-9f3b-d9489b4817c7`

### 05-engineering-quality
- Design & Engineering Quality Guide — `05-engineering-quality/Design & Engineering Quality Guide.md` — `427520a4-e113-8148-bd6e-c42654217593`

### 06-delivery-and-handoff
- Delivery Plan & Claude Handoff — `06-delivery-and-handoff/Delivery Plan & Claude Handoff.md` — `424520a4-e113-8188-aaf3-e5f4c7ecc570`

### 08-supporting-strategy
- Creative UX, Visual Identity & Content Direction — `08-supporting-strategy/Creative UX, Visual Identity & Content Direction.md` — `43b520a4-e113-812a-9204-ed996ad42d3d`
- Illustration & Artifact Ideas Review — `08-supporting-strategy/Illustration & Artifact Ideas Review.md` — `43b520a4-e113-812c-993f-efe575797205`
- Phase 1 Working Specification — `08-supporting-strategy/Phase 1 Working Specification.md` — `43b520a4-e113-8155-aba4-f0ed81d21ace`

## Database exports
- `07-registers-and-trackers/Document Hub Registry.json`: 11 rows; `has_more=false`; source `collection://2a8520a4-e113-804a-81a5-000b62b417c0`.
- `07-registers-and-trackers/Documentation Readiness & Decision Tracker.json`: 47 rows; `has_more=false`; source `collection://42d520a4-e113-8104-bca9-000b5a64ea79`.
- `07-registers-and-trackers/Notion Database Schemas.md`: both live schemas.

## Exceptions and exclusions
1. The Pending RMP Developer Brief contains a Notion file reference: `notion-file-block://42b520a4-e113-81e1-b0f5-d2059e825e06/2b650a16-b699-44b5-aaed-94779a8df1cd?space_id=e96520a4-e113-817a-bb13-000328a9e7b1&name=packetpulse-pending-rmp-developer-discussion.md`. The file-content connector returned an empty result. A local runtime copy was inspected but not committed to Git. The attachment identifies itself as a 3 December 2026 discussion draft and contains superseded RMP-03 Volunteer/Moderator wording and a 21-day RMP-11 activity window; treat it as historical only, not current policy. See `attachments/Pending RMP Developer Brief attachment — export pending.md`. The live page's full Markdown is exported, but this attachment is not.
2. RMP-20, RMP-21, RMP-22 and RMP-25 were not exported as standalone specs because they were deferred as standalone specifications. Do not create empty files.
3. The ChatGPT Project Continuity Log is excluded because it is a ChatGPT-only handover aid, not a product/developer authority.
4. Existing `2026-11-30/` and legacy `product/` exports were not changed.

## Instructions for Claude
Claude has Git access only. Read this dated snapshot alongside current canonical Git files under `docs/` and `governance/`; do not treat the Notion snapshot as a replacement or assume it automatically overrides Git. Compare sources, record conflicts and report missing/stale context. The tracker is a status/evidence register, not a full requirements specification. Refresh Notion snapshots in a new dated directory when owner decisions change; never overwrite this snapshot.
