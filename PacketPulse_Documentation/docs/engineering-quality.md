# PacketPulse 2.0 — Engineering Quality

**Owner:** Product Owner / Engineering stewardship  
**Status:** Cross-cutting quality standard  
**Reviewed:** 2026-11-30

## Purpose and authority

This document owns general engineering quality, code review and operational discipline. It does not restate product requirements, design-system specifications, user flows or delivery sequencing.

The Design System Laws and current Laws Audit Register take precedence. Product policy is in [`product.md`](product.md); detailed UI and component contracts are in [`design-system.md`](design-system.md); phase gates are in [`delivery.md`](delivery.md).

## Architecture and maintainability

- Prefer the smallest coherent architecture supported by actual product needs.
- Audit before adding abstractions, packages, services, directories or components.
- Keep responsibilities explicit and dependencies understandable.
- Avoid duplicate sources of truth, shadow implementations and copied component forks.
- Treat the current stack as an audit baseline, not a permanent constraint.
- Document consequential architecture decisions with context, alternatives, impact and evidence.

## Security and privacy

- Enforce authorization server-side for every protected route/action; UI-only checks are insufficient.
- Minimize collection and exposure of personal data; respect consent and visibility.
- Private documents require private storage, appropriately short-lived access links and access controls/logging.
- Validate uploaded file type using content/signature as well as declared MIME; apply malware scanning and sensitive-data controls appropriate to the service.
- Validate external URLs/embeds; use provider allowlists, CSP and sandboxing; assess SSRF and tracking risks.
- Protect secrets and environment configuration; never commit credentials.
- Review dependencies, provenance and licenses before adoption.

## Reliability and user recovery

- Model failure, timeout, partial completion, retry, cancellation and interruption.
- Avoid misleading “saved,” “synced,” “verified,” “secure” or “complete” states without backend evidence.
- Preserve user work where possible and make recovery understandable.
- Use feature flags, staged rollout and rollback for consequential changes where appropriate.

## Quality and review

Every change should have a clear user/product purpose, limited scope, readable implementation, appropriate tests and updated canonical documentation.

Review:
- Correctness and edge cases.
- Data integrity and permission boundaries.
- Accessibility and design-system compliance for UI changes.
- Performance and low-end/low-bandwidth considerations.
- Observability and safe error handling.
- Dependency and licensing impact.
- Documentation, migration and release impact.

## Frontend styling and component-library decision

**Decision:** Use Tailwind CSS with Flowbite as a candidate component source, subject to application-repository audit and integration approval. Flowbite is not PacketPulse's design authority; audit adopted components for accessibility, behavior, API, license and version, then adapt them to PacketPulse semantic tokens and documented APIs. Do not import its visual theme wholesale.

### Production and CDN boundary

Use Tailwind CSS utilities with a production CSS compilation/purge step (Tailwind CLI or the application's existing build pipeline). CDN usage is for prototypes or constrained demos only. Tailwind's Play CDN is development-only; Flowbite recommends compiled/purged Tailwind for production.

Flowbite CDN can serve a simple no-build HTML prototype, but CDN-only does not provide the complete governed pipeline: DTCG token generation, unused CSS removal, robust theme/plugin integration, typed component APIs, alignment among the approved design specification, token definitions and application code, browser-rendered validation, or automated lint/test/release gates. Therefore **CDN-only/no-build is not the production standard**. If the app cannot compile CSS, document CDN usage as temporary/constrained and define remediation before scaling.

### Custom styles and tokens

Maintain a small, versioned PacketPulse stylesheet for semantic-token mappings and justified overrides. Generate CSS variables from the canonical DTCG token source; do not scatter raw hex values or one-off overrides. Never edit vendor files directly. Document overrides and review them on dependency upgrades.

### Integration gate

Inspect the actual application repository (framework, Tailwind version, build, deployment and current component library) before installing, replacing or duplicating packages. Verify Flowbite version/license, JavaScript requirements, CSP/CDN availability, accessibility, responsive behavior, bundle/CSS size and performance. This decision does not claim the stack is already installed.

References:
- Tailwind Play CDN: https://tailwindcss.com/docs/installation/play-cdn
- Flowbite CDN quickstart: https://flowbite.com/docs/getting-started/quickstart/
- Flowbite optimization: https://flowbite.com/docs/customize/optimization/

## Evidence discipline

A file existing is not proof that a feature works. A passing automated check is not proof of complete accessibility or security. State exactly what was inspected, tested and observed; preserve known issues and unverified areas.
