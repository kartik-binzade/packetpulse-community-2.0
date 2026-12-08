# PacketPulse 2.0 — Engineering Quality

**Owner:** Product Owner / Engineering stewardship  
**Status:** Cross-cutting quality standard  
**Reviewed:** 2026-12-08

## Purpose and authority

This document owns general engineering quality, code review and operational discipline. It does not restate product requirements, design-system specifications, user flows or delivery sequencing.

The Design System Laws and current Laws Audit Register take precedence. Product policy is in [`product.md`](product.md); detailed UI and component contracts are in [`design-system.md`](design-system.md); phase gates are in [`delivery.md`](delivery.md).

## Architecture and maintainability

- Prefer the smallest coherent architecture supported by actual product needs.
- Audit before adding abstractions, packages, services, directories or components.
- Keep responsibilities explicit and dependencies understandable.
- Avoid duplicate sources of truth, shadow implementations and copied component forks.
- Use the owner-confirmed PacketPulse 2.0 core technology stack as the implementation baseline. Do not replace or remove a confirmed core technology without owner approval.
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

## Confirmed core technology stack and implementation choices

The following core technologies are **CONFIRMED by the Product Owner**:

| Area | Confirmed technology |
|---|---|
| Application framework and backend service | Next.js |
| Database | PostgreSQL through Supabase |
| Cache | Redis |
| Hosting/deployment platforms | Vercel and Render |
| Frontend styling | Tailwind CSS |
| Project domain | `packetpulse.in` |

The application is a greenfield build in [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site). This stack is the agreed baseline from the prior developer discussion and is not merely an audit candidate. **Owner-confirmed operational status (8 December 2026):** the existing core stack and the Vercel/Render deployment setup are already configured and working; the project domain `packetpulse.in` has also been tested successfully by the project team. This is an owner-reported project status, not an independent infrastructure audit performed by this documentation update. Treat the existing working configuration as the starting operating environment; do not recreate or reconfigure it unnecessarily. During handoff, the developer should understand and preserve the current setup, and verify specific configuration details only when a change or troubleshooting task requires it.

Additional technologies, libraries or services may be introduced when a real implementation need justifies them. Document the requirement served, alternatives considered, compatibility, security/privacy impact, licensing, cost, operational burden and maintenance implications. Do not add dependencies or services without a clear reason. A proposed addition that changes financial/provider policy, materially changes personal-data handling, creates a new external commitment or changes a confirmed core technology must be escalated for the required owner decision. Routine supporting implementation choices may be made within the confirmed baseline and approved product constraints.

## Frontend styling and component-library selection

Use Tailwind CSS for utility-based styling with a production CSS compilation/optimization step (Tailwind CLI or the Next.js build pipeline). CDN-only styling is not the production standard. Keep PacketPulse semantic tokens and documented component contracts as the design authority; do not scatter raw values or uncontrolled one-off overrides.

**No component library is prescribed.** Claude is delegated to evaluate and select the component library that best fits the product requirements and Design System Laws, or to use tailored PacketPulse components where that is the better option. The selection must be justified against accessibility, responsive behavior, interaction states, API/composition quality, compatibility with Next.js and Tailwind CSS, bundle/performance impact, maintenance, provenance and licensing. Do not hard-code Flowbite, shadcn/ui or another library as a mandatory choice. A chosen library is a supporting source, not PacketPulse's design authority; adapt it to the approved tokens, accessibility requirements and documented component contracts.

### Custom styles and tokens

Maintain a small, versioned PacketPulse stylesheet for semantic-token mappings and justified overrides. Generate CSS variables from the canonical DTCG token source; do not scatter raw hex values or one-off overrides. Never edit vendor files directly. Document overrides and review them on dependency upgrades.

### Integration and quality checks

Before adopting a supporting package or service, verify its current compatibility, license, security posture, accessibility, responsive behavior, bundle/runtime impact, operational cost and maintenance status. Confirm that it works with the agreed Next.js, Supabase PostgreSQL, Redis, Vercel/Render and Tailwind CSS baseline. Do not interpret this review as permission to replace any confirmed core technology.

Reference:
- Tailwind CSS documentation: https://tailwindcss.com/docs

## Evidence discipline

A file existing is not proof that a feature works. A passing automated check is not proof of complete accessibility or security. State exactly what was inspected, tested and observed; preserve known issues and unverified areas.
