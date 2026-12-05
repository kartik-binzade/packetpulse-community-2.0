# PacketPulse 2.0 — Delivery & Handoff

**Owner:** Product Owner / Delivery stewardship  
**Status:** Canonical audit-first delivery guide  
**Reviewed:** 2026-11-29

## Non-negotiable start condition

Before implementation, audit the actual application repository phase by phase. Read the Laws, this documentation set and the current Notion Laws Audit Register. Then inspect the real files, folders, dependency graph, runtime, routes, models, data relations, components, naming, design tokens, tests and user flows.

Do not preserve old architecture or folder structure merely because it existed. Do not infer implementation from dated Git documentation or prototype records.

### Authentication and account-governance source requirements

Before implementing or changing Member signup, profile completion, login or password recovery, read [RMP-09 — Registration, Profile, Login & Account Recovery](../governance/rmp-09-registration-profile-authentication.md) in full. It is the only detailed source for the exact Member field labels, stable identifiers, input types, required/conditional rules and authentication behavior. Do not recreate or rename those fields in delivery tickets or implementation notes.

Before implementing or changing Community Admin authentication, account recovery, founder authorization or privileged continuity controls, also read [RMP-03 — Volunteer & Community Admin Governance](../governance/rmp-03-volunteer-community-admin-governance.md). Keep its two-distinct-founder recovery safeguard separate from ordinary non-Community-Admin password recovery. Use the [Role × Module × Permission Matrix](../governance/role-module-permission-matrix.md) for account-state and access gates.

These are requirements sources, not implementation evidence. The application repository must be inspected and behavior must be tested before reporting completion.

## Phase sequence and gates

### Phase 0 — Source and documentation reconciliation
- Read Laws and current audit findings.
- Map each requirement to its single canonical document.
- Identify duplicate, conflicting, stale and missing requirements.
- Correct active documentation before building.
- Record unresolved owner decisions and verified/unverified status.

**Gate:** no conflicting active specification; source ownership and open questions are clear.

### Phase 1 — Repository and architecture audit
- Inventory every relevant directory/file and explain its responsibility.
- Trace imports, routes, modules, models, data relations and service boundaries.
- Confirm framework/runtime/dependency versions and run instructions from manifests and code.
- Review auth, authorization, privacy, storage, uploads, external integrations, performance and maintainability.
- Compare actual design tokens/components against the Laws and current UX specification.
- Inspect tests, CI, deployment configuration and environment handling.

**Gate:** evidence-backed as-is map, gap list, risks and recommended minimal architecture; any needed structural correction is decided before feature implementation.

### Phase 2 — Foundations and design-system remediation
- Audit application assets, repository token definitions, components and repeated patterns using source and browser-rendered UI.
- Establish a DTCG-compatible JSON token source and reproducible build/validation path; verify generated outputs when added.
- Correct semantic-token and component-API drift; validate approved design specifications against browser-rendered screens, component variants/states and responsive behavior.
- Promote only evidence-backed reusable patterns.
- Document ownership, contribution, releases, support and outcome metrics.

**Gate:** foundations and components used by the pilot flow pass accessibility, API, documentation and validation criteria.

### Phase 3 — Implement complete journeys
- Implement approved behavior and all relevant branches/states.
- Apply server-side authorization and privacy rules.
- Include validation, loading/empty/error/recovery and interruption behavior.
- Keep docs, design source and implementation synchronized.

**Gate:** user acceptance, security/privacy review and accessibility evidence for the delivered scope.

### Phase 4 — Quality, release and as-built review
- Test functional behavior, accessibility, responsive/reflow, performance and security.
- Review dependencies and licensing.
- Use feature flags, rollback and clear release notes where appropriate.
- Compare implementation with the approved plan, Laws, decisions and design.
- Fix deviations or document evidence-based rationale and owner approval where needed.
- Update canonical documentation to reflect shipped behavior.

**Gate:** release evidence and known issues are explicit; no unsupported production-readiness claims.

## Reporting format

For each phase, report:

- Inspected sources and exact paths.
- Observed current state (evidence).
- Law/requirement and mismatch.
- Disposition: Retain / Refine / Restrict / Replace / Archive.
- Proposed or completed correction.
- Validation/test evidence.
- Remaining uncertainty and owner decision, if any.

Separate implemented, partially implemented, missing and unverified. Do not claim tests passed unless actually run and results observed.

## Working authority

The owner governs product scope, core workflows, privacy, permissions, security policy and consequential user-facing behavior. Routine UI/UX design and implementation details may be handled autonomously within the Laws and current requirements; meaningful deviations must be recorded.

The accessible Git repository snapshot is a documentation-history repository pushed 27 November 2026, not an inspected application repository. This package therefore contains no app-specific folder architecture, stack lock or invented run command.
