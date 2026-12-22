# Notion Documentation

This directory contains selected exports of documentation originating from the PacketPulse Notion workspace. These exports are versioned snapshots; they do not automatically update when a live Notion page changes.

## Purpose

Preserve Notion-origin documentation for versioned reference, portability and offline access. Keep the provenance and date of each export clear.

## Relationship with other documentation

- `governance/` contains binding product-wide Laws and dedicated governance specifications.
- `docs/` contains consolidated, canonical Git documentation.
- `notion/` contains dated exports of selected Notion pages.
- The repository-root `Product_Context_Claude_Development_Brief.md` is the current root-level developer/Claude orientation and links to the canonical specifications.
- The application repository remains the source of truth for implementation.

## Current canonical registration/authentication references

The current Member registration, profile, login and password-recovery specification is maintained in one dedicated Notion page and one versioned Git file:

- Notion: [RMP-09 — Registration, Profile, Login & Account Recovery](https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381)
- Git: [rmp-09-registration-profile-authentication.md](../governance/rmp-09-registration-profile-authentication.md)

The Product Guide, Users/Screens/Page Flows, role-permission matrix, root README and Claude developer brief should summarize this policy and link to the dedicated source; they must not maintain competing field tables or rename its field identifiers.

Privileged Community Admin emergency recovery is governed separately by:

- Notion: [RMP-03 — Volunteer & Community Admin Governance](https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64)
- Git: [rmp-03-volunteer-community-admin-governance.md](../governance/rmp-03-volunteer-community-admin-governance.md)

## Git-only Claude Notion snapshot handoff

Claude has Git access only and cannot read the live Notion workspace. The dated folder `2026-12-22/` is the point-in-time Notion export prepared for that handoff.

- Start with [the snapshot manifest](2026-12-22/00-index/EXPORT-MANIFEST.md).
- Read the dated Notion pages in their category folders and the JSON database exports under `2026-12-22/07-registers-and-trackers/`.
- The snapshot is marked **PARTIAL**: the manifest records an uploaded attachment that could not be committed in this export run, as well as the limits of the connector's truncation/verification metadata.
- This snapshot does not replace canonical current Git documentation under `docs/` and `governance/`. Claude must reconcile both source sets and report material conflicts or missing context.
- New Notion decisions require a new dated snapshot; never overwrite an existing dated export. Preserve `2026-11-30/` and legacy exports unchanged.

## How Claude must use canonical Git files and Notion exports

Claude has Git access only. Claude must not attempt to open live Notion pages or query the Notion workspace. For Claude, this repository's dated Notion exports are the available point-in-time Notion source material.

**Use current Git files for the working specification.** The active canonical files under `../docs/` and `../governance/` define the current version-controlled product scope, confirmed requirements, journeys, roles/permissions/data scope, detailed module rules, design/accessibility authority, engineering constraints and acceptance criteria. Read the full relevant files from `main`; follow their explicit requirement status. Documentation is not evidence that code exists or has passed validation.

**Use dated Notion page exports for decision provenance and reconciliation.** The Markdown exports preserve the content returned for each Notion page at the recorded snapshot time, including page ID/URL, properties, ancestor metadata, page last-edited time and content structure. Use them to verify captured owner-decision wording/status/rationale, identify differences between Notion and canonical Git, and detect potentially newer decisions or missing requirements. They are not live pages and are not automatically refreshed. A dated snapshot does not automatically override canonical Git merely because its folder date is later.

**Use the database exports for their distinct administrative purposes.**

- `07-registers-and-trackers/Document Hub Registry.json` is a point-in-time inventory of Notion document records, lifecycle status and categories. Use it to identify and cross-check the Notion document set; it is not a product requirement source.
- `07-registers-and-trackers/Documentation Readiness & Decision Tracker.json` is a point-in-time work/status register: tasks, workstreams, approval-required flags, priority, source links and recorded evidence. Use it to understand readiness and open work; it is not the full RMP specification, an approval by itself, or proof of implementation/validation.
- `07-registers-and-trackers/Notion Database Schemas.md` explains the live database properties and types at export time. Use it to interpret the JSON; do not infer missing policy from the schema.

**Reconcile, do not silently merge.** An explicit owner-approved decision in a Notion export must not be disregarded because a Git file has not yet caught up. Record its page ID, page edit time, snapshot date and the conflicting Git path/blob SHA. A newer edit timestamp, a RECOMMENDED proposal, or a tracker status alone is not proof of owner approval. If wording, approval, freshness, source identity or precedence is ambiguous, return the exact conflict to the Product Owner and block only the affected workflow. Do not independently modify the planning repository or Notion unless expressly authorised.

The Product Owner/documentation operator with live Notion access prepares any refreshed export in a new dated folder. Never rewrite an earlier snapshot. Claude records the exact snapshot manifest and Git HEAD used in its context-intake ledger.

## Source and update rules

- These files are Notion-origin exports and should retain their source date and provenance.
- Update an export only when the corresponding Notion source is intentionally exported again and the new snapshot is explicitly committed.
- Do not edit an exported document in Git and assume the change has synchronized back to Notion.
- Do not rewrite a dated export to make it appear current. Preserve its historical state; point developers to the current canonical Git specification and the latest dated snapshot for available Notion evidence. Live Notion URLs in exports identify provenance and are for the Product Owner/documentation operator to open; Claude cannot access them.
- Preserve original document content and relevant attachments.
- Do not treat an old export as proof of current implementation or compliance.
- Where a document conflicts with the Design System Laws, the Laws take precedence; current owner-approved product decisions remain in their designated canonical specifications.

## Claude handoff and historical exports

The dated file `2026-11-30/Delivery Plan & Claude Handoff.md` is retained as a historical Notion export and must not be treated as current instructions. For current development entry instructions, use the repository-root `Product_Context_Claude_Development_Brief.md`, then read the canonical current Git specifications and the latest available dated Notion snapshot. Start with `2026-12-22/00-index/EXPORT-MANIFEST.md` unless a later dated snapshot has been committed.

## Current export status

This directory is a provenance archive of selected Notion-origin snapshots. The files under `2026-11-30/` and the other dated export packages retain the content and metadata captured at their stated export dates; they are not live Notion pages and are not a current inventory of the workspace.

Do not interpret these snapshots as a migration queue, current page-status register or synchronization state. Do not edit them to simulate live Notion changes. When current product decisions or specifications change, update the live Notion source and the owning current Git document separately, then verify both. Preserve dated exports and their provenance; do not remove or rewrite them as part of routine reconciliation.

For Claude's Git-only source map, use the exported [Notion Documentation Home](2026-12-22/00-index/Documentation%20Home.md), the [snapshot manifest](2026-12-22/00-index/EXPORT-MANIFEST.md) and the repository [documentation map](../docs/README.md). The linked live Notion Documentation Home remains available to the Product Owner/documentation operator for direct workspace checks.

