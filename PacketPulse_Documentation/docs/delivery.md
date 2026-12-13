# PacketPulse 2.0 — Delivery & Handoff

**Owner:** Product Owner / Delivery stewardship  
**Status:** Canonical documentation-first greenfield delivery guide  
**Reviewed:** 2026-12-13

## Project repositories

- **Documentation repository:** [kartik-binzade/packetpulse-community-2.0](https://github.com/kartik-binzade/packetpulse-community-2.0) — canonical versioned product, governance, design, workflow, quality and delivery documentation.
- **Implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site) — owner-designated target for the greenfield application build.

These repositories have separate responsibilities. The Owner-confirmed core technology baseline is:

| Area | Confirmed choice |
|---|---|
| Application framework and backend service | Next.js |
| Database | PostgreSQL through Supabase |
| Cache | Redis |
| Hosting/deployment platforms | Vercel and Render |
| Frontend styling | Tailwind CSS |
| Testing domain | [test.packetpulse.in](https://test.packetpulse.in/) |
| Production domain | [packetpulse.in](https://packetpulse.in/) |

This baseline was agreed with the developer and is CONFIRMED. **Owner-confirmed operational status (8 December 2026):** the existing core stack and Vercel/Render deployment setup are already configured and working, and the project team has tested `packetpulse.in` successfully. This is the owner's reported operational status; this documentation update does not claim an independent infrastructure test. **Deployment domain direction — owner-provided (11 December 2026):** `https://test.packetpulse.in/` is the designated testing URL and `https://packetpulse.in/` is the designated production URL. These are target environment roles; this documentation update does not independently verify DNS, TLS, routing, application deployment or environment isolation for the test URL. The developer should preserve the existing working setup and inspect its actual configuration after handoff only as needed to understand, maintain or change it—do not re-provision or reconfigure it as part of a greenfield code build unless a documented requirement justifies doing so. Claude may add supporting technologies, libraries or services when justified by implementation requirements. Document their purpose, alternatives, compatibility, security/privacy, license, cost and operational impact. Do not replace a confirmed core technology or unnecessarily disturb the working deployment/domain configuration without owner approval. Consequential provider, financial, privacy or data-handling decisions remain subject to their relevant owner-approval gates.

## Non-negotiable greenfield and handoff conditions

PacketPulse 2.0 will be implemented from scratch using the current owner-approved documentation as its requirements baseline. Do not adopt an earlier application implementation, its architecture, code, dependencies, routes, data models, components or other implementation artifacts as the starting point. The legacy repository `kartik-binzade/packetpulse` is out of scope: do not use it as a baseline, copy from it or modify it. The only designated application target is [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site).

**Do not begin application implementation until all of the following are complete:**

1. Open owner decisions affecting the agreed initial delivery scope are resolved and recorded as CONFIRMED, or the owner has explicitly approved their deferral and documented the scope boundary. Routine design-system choices covered by the explicit Claude delegation in Working authority are not separate owner-decision blockers and do not require item-by-item approval.
2. Current Notion decisions and the versioned Git documentation are reconciled. The applicable product, governance, user-flow, design-system, security, quality, delivery and acceptance documentation is complete enough to implement without inventing product policy.
3. Greenfield architecture and technical-design decisions needed for the initial scope are documented. Recommendations remain recommendations until the owner approves consequential choices.
4. A developer briefing meeting is held. The owner and developer review the delivery scope, key decisions, open/deferred items, architecture, acceptance criteria, risks and implementation sequence.
5. The complete current documentation set is handed to the developer, with the canonical Notion and Git locations identified.

Repository identification alone is not permission to start coding. Do not silently convert an OPEN or PENDING DEVELOPER REVIEW item into an approved requirement.

### Authentication and account-governance source requirements

Before implementing or changing Member signup, profile completion, login or password recovery, read [RMP-09 — Registration, Profile, Login & Account Recovery](../governance/rmp-09-registration-profile-authentication.md) in full. It is the only detailed source for exact Member field labels, stable identifiers, input types, required/conditional rules and authentication behavior.

Before implementing or changing Community Admin authentication, account recovery, founder authorization or privileged continuity controls, also read [RMP-03 — Volunteer & Community Admin Governance](../governance/rmp-03-volunteer-community-admin-governance.md). Keep its founder-controlled recovery safeguards separate from ordinary account recovery. Use the [Role × Module × Permission Matrix](../governance/role-module-permission-matrix.md) for account-state and access gates.

These are requirements sources, not implementation evidence. Test the delivered behavior before reporting completion.

## Phase sequence and gates

### Phase 0 — Close owner decisions and confirm scope

- Read the Design System Laws, current Laws Audit Register and all applicable canonical product/governance documents.
- Review the RMP register and identify every OPEN and PENDING DEVELOPER REVIEW item affecting the initial implementation scope.
- Obtain owner decisions for policy, workflow, privacy, permission, security and consequential user-facing questions.
- Where an item is intentionally deferred, record the owner-approved scope boundary, rationale, dependencies and conditions for reopening it.
- Preserve distinctions between CONFIRMED, RECOMMENDED, OPEN, PENDING DEVELOPER REVIEW and RESOLVED.

**Gate:** no unresolved in-scope owner decision is silently passed to the developer as if it were approved.

### Phase 1 — Complete and reconcile the requirements documentation

- Confirm that each requirement has one canonical home and stable traceability.
- Reconcile current Notion pages with their versioned Git references; preserve unique decisions, rationale, evidence and history.
- Complete the product, roles/permissions, user flows, design-system, accessibility, security/privacy, data-lifecycle, quality, delivery and acceptance documentation needed for the agreed scope.
- Identify assumptions, external dependencies, risks and out-of-scope items explicitly.
- Confirm that developer-facing summaries link to the detailed canonical specifications rather than creating competing versions.

**Gate:** the developer can trace the agreed scope from approved requirement to user flow, permission/data rule and acceptance evidence.

### Phase 2 — Greenfield architecture and technical design

- Use the owner-confirmed Next.js, Supabase PostgreSQL, Redis, Vercel, Render and Tailwind CSS baseline.
- Define and document the application boundaries, data model, APIs, identity/authentication, authorization, file handling, external integrations, observability, backup/recovery and operational controls required by the initial scope. Record the existing Vercel/Render and `packetpulse.in` configuration as the operational starting point; do not treat its setup as an outstanding task. Preserve the owner-designated `test.packetpulse.in` testing target and document its environment configuration separately from production; verify the actual setup after handoff rather than assuming that the test environment is already deployed or validated.
- Evaluate any additional libraries or services for compatibility with the confirmed baseline, security, accessibility, license, maintainability, performance, cost and operational fit.
- Keep the component-library choice open: Claude selects the best fit against product requirements and the Design System Laws, documenting the rationale and alternatives.
- Distinguish owner-approved decisions from technical recommendations, assumptions and questions requiring owner approval.
- Do not replace confirmed core technologies or bypass owner approval for consequential provider, financial, privacy or data-handling decisions.
- Record consequential decisions with rationale, alternatives, trade-offs, security/privacy impact and acceptance/verification criteria.

**Gate:** the initial-scope architecture and critical technical choices are documented and have the required owner approval. Any intentionally deferred decision has an explicit safe boundary.

### Phase 3 — Developer briefing and documentation handoff

- Hold a structured meeting with the owner and developer before implementation starts.
- Walk through product intent, scope, roles, user journeys, approved requirements, security/privacy boundaries, design-system Laws, architecture, data/API contracts, open/deferred decisions, risks and delivery gates.
- Hand over the complete current documentation set from the documentation repository, together with links to the living Notion sources and audit register.
- Confirm the developer understands the authoritative source for each topic, the change-control rules, the first implementation scope and its acceptance criteria.
- Record meeting outcomes, clarifications, assigned actions and any newly opened decisions in the appropriate canonical records.

**Gate:** the owner confirms that the developer briefing and documentation handoff are complete. No implementation is implied before this gate.

### Phase 4 — Greenfield repository foundation and implementation

- Claude performs the greenfield implementation in [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site), following the owner-approved architecture and repository setup. The developer reviews Claude's proposed and completed changes before acceptance.
- Establish the project foundation from scratch. Do not copy prior application code or assume a pre-existing architecture, data model, route structure, component system or dependency set is approved.
- Implement coherent vertical slices that connect UI, business logic, data, authorization and tests.
- Apply the approved design-system constraints and the design/token/component decisions Claude is expressly delegated to complete under [design-system.md](design-system.md). Claude may refine recommended starter mappings and select routine design/implementation details without per-item owner approval, while preserving the owner-confirmed brand, typography, logo/favicon, 4px spacing, accessibility, responsiveness and token-architecture constraints.
- Include validation, loading, empty, error, success, disabled, permission, verification, interruption and recovery states where relevant.
- Enforce permissions, privacy and data-lifecycle rules server-side.
- Keep implementation, tests and the relevant as-built documentation synchronized.

**Gate:** each delivered slice meets its approved scope, acceptance criteria, security/privacy requirements and applicable quality checks.

### Phase 5 — Quality, release and as-built review

- Test functional behavior, accessibility, responsive/reflow, performance, security and privacy.
- Review dependencies, licensing, build and deployment configuration, environment handling, backup/recovery and operational readiness. Preserve the owner-confirmed working Vercel/Render and `packetpulse.in` setup unless an approved change or evidenced technical issue requires modification. Review the testing target `test.packetpulse.in` separately from the production target `packetpulse.in`; do not claim either application deployment is validated without direct evidence.
- Use feature flags, rollback and release notes where appropriate.
- Compare actual implementation with the approved plan, Laws, decisions, architecture and design.
- Correct deviations or record evidence-based rationale and obtain owner approval where required; routine design-system choices within Claude's explicit delegation do not require per-item owner approval.
- Deploy only after the required developer review, test evidence, accessibility/security/privacy checks and release criteria are satisfied. Use the approved deployment process and environment roles; do not bypass safeguards.
- After deployment, provide the Product Owner with the deployed URL/environment, release commit, concise change summary, key design/token decisions, browser-rendered evidence, test results and known limitations. The Product Owner's intended design/UX review is post-deployment, not an intermediate approval gate.
- Record post-deployment owner feedback and track any requested corrections through the normal change process. Owner review does not substitute for technical review or required release checks.
- Update canonical documentation to reflect actual shipped behavior, while keeping requirements and implementation evidence distinct.

**Gate:** release evidence, unresolved risks, known issues and operational ownership are explicit. Do not make unsupported production-readiness claims.

## Reporting and evidence

For each implementation phase or slice, report:

- The canonical requirements and decisions applied.
- The exact implementation files and change/commit references.
- What is implemented, partially implemented, missing or unverified.
- Tests and validation actually performed, with observed results.
- Security, privacy, accessibility and operational evidence relevant to the scope.
- Deviations, assumptions, unresolved decisions and owner actions.

Do not claim a test passed, a control is effective, or a feature is complete unless the evidence was actually obtained and reviewed.

## Working authority

The Product Owner governs product scope, core workflows, privacy, permissions, security policy, financial/provider commitments and consequential user-facing behavior. Routine design-system decisions and their implementation are expressly delegated to Claude within the scope and fixed constraints below; they do not require separate owner approval one item at a time.

**Owner-confirmed delegation — design foundations and tokens (13 December 2026):** After the Phase 3 developer briefing and complete documentation handoff gate, Claude has authority to make and implement the remaining routine design-system and UI-foundation decisions independently. This includes the detailed token values, semantic mappings, theme construction, typography weights/scales, spacing/layout, breakpoints/density, radius/borders/elevation, motion, iconography, component contracts and component-library implementation needed to deliver a coherent production system. Claude should choose the best compliant option, record material rationale and trade-offs, and validate it rather than return routine visual choices for approval.

**Fixed owner-approved constraints:** Claude must preserve the confirmed brand-family directions and their intended roles, the Poppins + Roboto family pairing and English-only current product-language scope, the owner-finalized logo/favicon assets, the 4px spacing base, mobile-first responsiveness, WCAG 2.2 AA, code-first/no-Figma workflow, DTCG-compatible primitive → semantic → component token architecture, the confirmed core technology stack and Payments Indigo module boundary. Recommended starter shades and semantic mappings may be refined where evidence, OKLCH review or accessibility testing requires it; do not change owner-selected brand endpoints or module ownership without approval.

**Autonomy boundary:** Claude must not use this delegation to change product scope, user journeys or business rules; authentication, authorization or role permissions; privacy/consent or data-retention rules; security policy; core stack; payment/finance/provider decisions; material costs or external commitments; production domain/infrastructure configuration; or other consequential owner-reserved behavior. Escalate those matters for the required owner decision. Keep existing repository, deployment and change-control gates in force.

**Owner review point:** The Product Owner intends to review the completed design-system and user experience after the application has been deployed to the approved environment. Do not require routine intermediate design approvals. This post-deployment review does not waive the developer's technical review, required testing, WCAG/accessibility and security/privacy checks, release criteria or rollback safeguards.

The documentation repository is the requirements and decision record; the implementation repository is the source of truth for what is actually built. Neither substitutes for the other.

## Implementation and technical-review responsibilities

- **Product Owner:** owns product scope, user-facing outcomes, policy, privacy, permissions, security rules and consequential decisions; has delegated routine design-system choices and implementation to Claude as stated above; reviews the deployed experience after deployment.
- **Planning and documentation support:** ChatGPT supports product analysis, requirements clarification, technical-option framing and maintenance of the canonical documentation. It does not independently approve product policy or replace the owner as decision authority.
- **Claude — implementation:** only after the Phase 3 briefing and complete handoff gate, Claude implements the greenfield application in `packetpulse-community/packetpulse-site`. Within the explicit design-system delegation, Claude independently completes the design foundations and token system and selects routine design/implementation details without per-item owner approval. Claude maintains the approved fixed constraints, documents material decisions/assumptions/trade-offs, and escalates matters outside the delegation rather than silently deciding them.
- **Developer — technical review:** the developer independently reviews Claude's technical proposals and implementation for correctness, architecture fit, security/privacy, scalability, performance, maintainability, accessibility, testing and operational quality. Review findings and required corrections must be recorded with evidence. Developer review does not replace Product Owner approval for owner-reserved decisions.
- **Post-deployment owner review:** after deployment and completion of the release checks, provide the Product Owner with the deployed URL/environment, release commit, concise change summary, key design/token decisions, screenshots or browser-rendered evidence, validation results and known limitations. Capture owner feedback as review findings and track corrective work through the normal process.
- **Acceptance and evidence:** code generation, deployment or developer review alone is not proof of complete acceptance. Completion requires the applicable criteria, completed technical review, actual test/runtime evidence, as-built documentation and the post-deployment owner review outcome.