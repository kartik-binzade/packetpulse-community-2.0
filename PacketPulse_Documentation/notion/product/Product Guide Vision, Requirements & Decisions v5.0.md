---
title: "PacketPulse 2.0 — Product Guide: Vision, Requirements & Decisions"
version: "5.0"
status: "Living product specification"
owner: "Product Owner"
reviewed: "2026-11-29"
source: "Reconciled from legacy v4.2 (2026-10-24), current Notion Product Guide (2026-11-29), current Design System & UX Guide, Design System Laws, and Laws Audit Register"
---

# PacketPulse 2.0 — Product Guide
## Vision, Requirements & Decisions

> **Authority:** The Design System Laws and current Laws Audit Register govern this document. The current Notion Product Guide is the canonical living product source. This file is a versioned Git snapshot of that source, not a competing authority. If a conflict appears, follow the Laws, then the current audit disposition and owner-approved product decisions. Do not treat historical approvals, prototype artifacts, or this export as proof of production implementation.

## 1. Purpose and scope

This guide defines PacketPulse's product intent, value, capability boundaries, product-level invariants and decisions. It does not define the design-token system, detailed component contracts, screen-by-screen journeys, engineering architecture, or phase execution. Those belong to their canonical documents.

PacketPulse 2.0 is a technical community and career-growth platform for networking, cloud, security and adjacent engineering professionals. It connects useful community knowledge, learning, practical work, credible evidence, professional relationships and career opportunity.

**Tagline:** Connect, Learn & Grow Together.

**Product loop:** Learn → Practice → Prove → Verify → Connect → Get hired → Grow.

Community and career growth are both core. PacketPulse is not merely a job board, course catalogue, assessment site or recruiter database.

## 2. Users and value

The product serves:
- Learners, freshers and early-career engineers building confidence and practical capability.
- Working engineers deepening expertise or exploring a career move.
- Mentors and technical contributors sharing knowledge.
- Instructors and content owners maintaining learning resources.
- Recruiters and hiring teams evaluating relevant, consented candidate evidence.
- Operations, moderators and administrators maintaining safety, quality and trust.

The product should help:
- **Members:** learn, practice, present credible evidence, control their professional visibility and pursue opportunities without unsupported promises.
- **Recruiters:** review relevant candidates and evidence within authorized access, with transparent status and process.
- **Community:** preserve useful technical knowledge and recognize helpful contribution without rewarding spam or raw activity.
- **Operations:** manage review and moderation with clear responsibility, traceability and appropriate appeal.

User personas, detailed journeys and screen acceptance belong to the canonical **Users, Screens & Page Flows** document.

## 3. Product principles

1. **Capability before claims.** A profile may express a skill; evidence and verification are separate states.
2. **Evidence is specific and explainable.** A label must disclose what was checked, by whom or by which approved process, under which criteria, and its validity where applicable.
3. **Human accountability for consequential outcomes.** AI or automation may assist, summarize, flag or recommend, but must not independently make consequential hiring, verification, financial, access or account decisions unless a separately approved policy explicitly defines a safe, auditable scope. Human review remains accountable.
4. **Consent and privacy are product behavior.** Explain what information is shared, with whom, for what purpose and for how long; make withdrawal and visibility controls understandable.
5. **Member dignity and autonomy.** Avoid shame, coercive funnels, false scarcity, misleading urgency, manipulative retention, arbitrary scores and dark patterns.
6. **Useful community over engagement volume.** Favor accurate answers, maintained resources, constructive mentoring and meaningful connections.
7. **One coherent platform.** Shared identity, skill vocabulary, permission model and system foundations; domain modules may differ in workflow but not in trust standards.
8. **Accessible, truthful and resilient.** Product states must be understandable, recoverable and usable across devices and assistive technologies.
9. **Build from evidence.** Distinguish confirmed product intent, planned work, proposals, prototype-only behavior and verified production implementation.

## 4. Product outcomes and measurement

Use these as outcome categories; establish baselines from trustworthy product analytics before setting numerical targets.

| Outcome | Useful measures |
|---|---|
| Members reach a meaningful first step | Time to first useful action; onboarding completion; profile completion with abandonment reasons |
| Learning leads to capability | Course/path completion; practice attempts; feedback usefulness; skill evidence created |
| Evidence earns trust | Evidence review quality; verification appeal/reversal rate; evidence expiry and renewal |
| Community knowledge compounds | Questions receiving useful answers; accepted/helpful answer rate; resource freshness; repeat contributors |
| Career flow is fair and legible | Time to first application update; stage duration; candidate-reported clarity; recruiter response quality |
| Trust is preserved | Consent completeness; unauthorized access incidents; privacy requests completed; moderation resolution time |
| Product is usable | Task success; accessibility defects; mobile performance; error and recovery rates |

Do not optimize solely for daily active users, time spent, notification clicks, badge count or raw contribution volume. Instrumentation must avoid unnecessary personal data; analytics consent and retention follow the applicable privacy policy and canonical security/privacy requirements.

## 5. Capability map

This is a product capability inventory, not a claim that any capability is currently implemented. Production status must be established by direct repository and runtime evidence.

### 5.1 Identity and professional profile
- Account registration, authentication, account recovery and verified contact channels.
- Progressive profile creation and editing; member-controlled visibility.
- Resume/CV assistance may extract candidate fields, but the member reviews and confirms every value before it becomes profile data.
- Profile completeness is informational. It must not imply recruiter readiness, hiring probability or skill verification.
- Sensitive information is private by default and collected only where a clear product purpose exists.

### 5.2 Skills and evidence
Keep these concepts distinct:
- **Self-declared skill:** member-entered claim, not independently checked.
- **Assessment evidence:** result from a defined, versioned assessment and its validity rules.
- **Practice evidence:** work or lab submission reviewed against a rubric.
- **Certification evidence:** credential details checked under a documented verification process.
- **Experience evidence:** employment/project evidence reviewed under a documented policy.
- **Verified skill:** a status derived from specific accepted evidence and recorded review criteria.
- **Community contribution/reputation:** evidence of helpful participation; not a substitute for technical verification or employment credentials.

Evidence records need provenance, criteria/policy version, status, reviewer or approved process, timestamps, expiry/revocation where relevant, and an appeal/correction route. A pass or badge must never appear without its underlying evidence record.

### 5.3 Learn and Practice
- Courses, resources, learning paths, live sessions and progress support.
- Practice scenarios and labs should state learning outcomes, prerequisites, environment/access requirements, constraints and review method.
- At launch, written or safely simulated scenarios may be used where a real lab runtime is not yet justified and secured.
- Content has an accountable owner, source/attribution, rights, review date, difficulty/topic/skill tags, publication state and maintenance path.
- Outdated or unsafe content is corrected, clearly retired or archived; it must not silently remain recommended.

### 5.4 Assessments and verification
- Assessments define skill scope, level, version, eligibility, attempt/retake rules, pass criteria, validity and accommodations before a user begins.
- Results explain the outcome and useful next steps without exposing protected assessment material.
- Verification uses documented criteria, consistent reviewer controls, reasons for adverse decisions, evidence preservation and appeal/revocation/expiry handling.
- Assessment success alone does not automatically equal a broader professional or employment claim.

### 5.5 Community and knowledge
- Technical Q&A, production-issue discussions, expert design discussions, articles/resources, groups/events and mentoring may support the community.
- Users must be reminded not to publish credentials, secrets, customer data, confidential configurations or personal information.
- Moderation actions follow published rules, proportionate responses, recorded reasons and an appeal path.
- Reputation reflects helpfulness and quality, not posting frequency or popularity alone.
- Technical content should be checked against reliable documentation or reproducible evidence and maintained as technologies change.

### 5.6 Jobs and recruitment
- Job records describe role, skills, experience, location/work mode, employment type, compensation disclosure where applicable, source/employer, application route and deadline.
- Employer/company legitimacy and job authenticity are reviewed before publication under an operational policy.
- Candidate, job and application are separate product entities; application-specific state and history belong to the application.
- Candidate status must be truthful, visible to the candidate and updated when a meaningful action occurs. Never invent a recruiter decision or imply progress that has not happened.
- Shortlisting, forwarding and rejection are permission-controlled, auditable and human-accountable.
- Recruiters see only candidates and fields authorized for their organization and job. Date of birth, private notes, credentials and unrelated personal information are not exposed.
- Candidate protections include clear visibility controls, the ability to exclude specified employers where supported, a route to report misuse, and a reasonable expectation of status updates.
- No placement, interview or employment guarantee is implied by a profile, badge, assessment or platform membership.

### 5.7 Payments and commercial services
- Paid courses, sessions, services or placement-related charges must be clearly identified before commitment.
- Display the full payable amount and applicable taxes/fees before checkout; provide a receipt, refund/dispute route and accessible payment status.
- Use provider-hosted payment collection where appropriate; never store raw payment-card credentials. Verify provider-side payment events and process them idempotently.
- Commercial terms must not silently change a member's ranking, evidence status or access to fair recruitment consideration.
- The legacy guide records a candidate-paid placement-fee concept. Treat it as a **restricted, not launch-enabled** commercial policy until legal review, regional eligibility, explicit informed consent, employer-paid alternatives, post-joining timing, refund/dispute protections and operational separation from screening are validated. No fee may be charged for screening or forwarding, and fee acceptance must not influence hiring decisions. This is the safe product disposition, not legal advice.

### 5.8 Notifications and communication
- Notifications are event-based, useful, preference-aware and deliverable across approved channels.
- Separate essential transactional/security notices from optional community digests and marketing.
- WhatsApp or other external channels require channel-specific opt-in and approved provider/template setup.
- Respect quiet hours and reasonable frequency limits except narrowly defined critical events.
- Message previews and subjects must not disclose resumes, compensation, private reviewer notes or sensitive assessment details.
- Users can manage preferences and withdraw optional channel consent without losing access to unrelated core functionality.

### 5.9 Operations, governance and administration
- Provide controlled queues for content, verification, moderation, company/job review, support and financial exceptions as needed by the approved scope.
- Admin actions affecting people, evidence, money, permissions or visibility require authorization, reason where consequential, actor/time/context logging and review/appeal where appropriate.
- Privileged access is least-privilege, protected by strong authentication and periodically reviewed.
- Audit records must be tamper-resistant and must not become a second store of unnecessary sensitive content.
- Operational integrations are aids; the application’s approved system of record remains authoritative. Do not copy resumes, contact details, compensation or sensitive candidate notes into general task tools.

### 5.10 AI and automation
- AI outputs are clearly identified as generated or assisted, with uncertainty surfaced where material.
- Users and authorized reviewers can inspect, correct, dismiss or override suggestions.
- No AI-only rejection, hiring shortlist/forward decision, skill verification, account suspension/deletion, role/permission change, refund approval or price/fee change.
- Automation is bounded by documented permissions, test cases, monitoring, audit records, rollback and a named accountable owner.
- Do not use AI to infer sensitive traits or fabricate candidate fit, skill confidence, user progress or recruiter intent.

## 6. Product invariants

These rules apply across modules and must be testable:

1. No verified state without a traceable evidence record and defined criteria.
2. No private candidate/profile/file access without server-enforced authorization and purpose.
3. No recruiter access beyond the approved organization/job scope and consent/visibility rules.
4. No consequential workflow state without a recorded event or authorized decision.
5. No AI/automation action outside its explicit, auditable permission boundary.
6. No payment marked successful based only on a client/browser redirect.
7. No user-facing claim of “implemented,” “verified,” “secure,” “live,” “approved” or “available” without evidence appropriate to that claim.
8. No inaccessible status, error, action or essential information conveyed only by color, animation or hover.
9. No destructive or adverse action without the applicable reason, history and recovery/appeal mechanism.
10. No personal-data collection or retention without a defined purpose, notice, lawful basis/consent as applicable, access controls and retention/deletion rule.

The Laws govern design-system, accessibility and delivery controls; the current Users/Screens & Page Flows document defines detailed workflow states and screen-level acceptance.

## 7. Product boundary and release posture

The product roadmap should follow dependency and trust, not a legacy release number:

- **Foundation:** identity, profile, consent/privacy controls, shared taxonomy, community, content governance, notifications, moderation and secure operations.
- **Capability evidence:** learning, practice, assessments and evidence/verification.
- **Career opportunity:** employer/job governance, applications, recruiter access, status transparency and offers.
- **Ecosystem expansion:** analytics, integrations, advanced automation and additional services only after the core data and trust controls are stable.

This sequence is a planning baseline. Actual phases, dependencies, exit criteria and audit records live in **Delivery Plan & Claude Handoff**. Do not copy its task lists or claim a phase is underway/completed without repository evidence.

### Explicit initial non-goals
- Publicly indexed member profiles by default.
- AI making consequential decisions about people.
- Unbounded production lab runtimes without a security/cost model.
- Native mobile applications before the responsive web experience is validated.
- Unreviewed third-party course/content marketplace.
- Video interviewing or complex scheduling integrations before the core application flow works.
- Referral/reward mechanics designed around sign-up volume rather than meaningful participation.

## 8. Decision log — reconciled product defaults

This log replaces the old cross-document DEC/CON/OPEN ledger as the active product decision summary. Detailed audit findings and supersession history remain in the Laws Audit Register. The following dispositions are adopted for the revised guide; where a choice requires external legal, security or implementation evidence, the safe default is to hold the affected capability rather than imply approval.

| ID | Current decision/default | Rationale |
|---|---|---|
| PD-01 | Product identity and capability-growth loop remain as stated in §1 | Reaffirmed in the current canonical Product Guide and 29 Nov source review |
| PD-02 | The uploaded Design System Laws govern all design and delivery concerns; this guide does not duplicate their detailed standards | One authoritative standard prevents contradictory copies |
| PD-03 | The named technology stack is an audit baseline, not a fixed decision; validate actual code, dependencies and data relationships before recommending architecture changes | Current Delivery/Product guidance explicitly requires audit-first and durable correction |
| PD-04 | Private-by-default professional profile; no public indexing at launch; employer-specific exclusion should be supported where feasible and tested | Minimizes exposure and protects members exploring opportunities |
| PD-05 | Separate self-declared, assessment, practice, certification, experience, verified-skill and contribution records | Different evidence types prove different things and must not be conflated |
| PD-06 | Verification criteria and policy versions are explicit; adverse decisions include a reason and an appeal/correction route | Consistency, accountability and trust |
| PD-07 | Human accountability remains mandatory for consequential hiring, verification, financial and privileged-access decisions | Prevents opaque or unreviewable automation from affecting opportunity or money |
| PD-08 | Recruiter access is scoped to an approved organization, relevant job and authorized candidate fields; every sensitive file access is logged | Least privilege and purpose limitation |
| PD-09 | Candidate-paid placement fee is not enabled at launch pending legal and operational validation; if later enabled, it must be post-joining, transparent, consented, region-eligible and independent of screening | Reduces worker-fee, fairness and trust risks while preserving the historical proposal for review |
| PD-10 | Payment provider selection remains open pending current capability, contract, tax, webhook and operational audit; hosted checkout and verified idempotent events are product requirements | Avoids choosing a vendor from stale recommendations |
| PD-11 | Adopt these initial configurable defaults for product testing: assessments allow 3 attempts per 90 days, 7-day retake gap after failure, 70% pass mark (per-assessment range 60–80%), 24-month validity and no proctoring at launch; non-critical notifications cap at 3/member/day with 21:00–08:00 IST quiet hours; moderation reports target 24-hour acknowledgement, urgent safety/security reports 4 hours, appeals 5 working days by a different reviewer. Calibrate from pilots; legal retention periods remain counsel-validated | Resolves the legacy open values into testable starting policies while keeping them configurable and subject to evidence/accessibility review |
| PD-12 | Collect only profile fields with a clear purpose; do not expose date of birth or compensation by default; prefer age eligibility confirmation over retaining full DOB when feasible | Data minimization and candidate safety |
| PD-13 | Prototype and mockup status never proves production implementation or compliance | Accurate documentation and release integrity |
| PD-14 | Product analytics use privacy-minimized events and consent controls for non-essential tracking | Measurement without unnecessary personal-data collection |
| PD-15 | Community moderation is proportionate, documented, appealable and designed to protect both safety and legitimate participation | Fair enforcement and healthy community |
| PD-16 | Product defaults favor meaningful outcomes, autonomy and truthful progress over engagement manipulation | Owner-confirmed user-first direction (27 Nov) |

### 8.1 Operational defaults adopted for the first policy/test cycle

These defaults supersede the old [REVIEW] labels in v4.2. They are configurable product policy, not a claim that they are implemented or legally certified.

- **Assessment:** 3 attempts in a rolling 90 days; 7-day wait after failure; 70% default pass mark with per-assessment range 60–80%; 24-month evidence validity; 60-day expiry reminder; no proctoring at launch. Show rules before attempt and provide an accommodation route.
- **Notifications:** 21:00–08:00 IST quiet hours; maximum 3 non-critical messages per member/day; optional community digest; WhatsApp opt-in; critical security or imminent interview/offer notices may bypass quiet hours only when genuinely time-sensitive.
- **Moderation:** acknowledge standard reports within 24 hours and urgent exposed-credential/harassment reports within 4 hours; appeal reviewed by a different authorized person within 5 working days. Use proportionate actions, reasons and graduated restrictions; suspension for serious/repeated cases requires a second reviewer.
- **Company/job trust:** work-email and company identity checks are a starting signal, not proof by themselves; review company legitimacy and the first job before publication, label agencies transparently, and record reviewer/outcome.
- **Pricing:** do not invent or hard-code prices. Show tax-inclusive payable total before commitment; product owner/finance sets price schedules with version/effective date. Publish refund and dispute terms before sale.
- **Retention:** do not adopt the old table's blanket periods as law. Define purpose-based schedules with counsel, tax/accounting and security owners; deletion/erasure requests must be honored subject to documented legal holds and backup rotation.

## 9. Risks and controls

| Risk | Product control |
|---|---|
| Legacy documentation or prototype diverges from production | Audit actual repository/runtime; mark implemented only with evidence |
| Sensitive profile/resume/certificate exposure | Private storage, server authorization, purpose-scoped access, short-lived links and access logs |
| Misleading verification or recruiter claims | Evidence provenance, criteria, policy version, expiry and truthful labels |
| Unfair or opaque hiring automation | Human accountability, explainability, audit, appeal and no AI-only adverse decisions |
| Candidate-paid fees create legal or trust risk | Keep disabled until counsel/region review and safeguards; separate from screening |
| Stale or unsafe technical content | Named owner, source/rights, review and retirement workflow |
| Community abuse or disclosure of secrets | Posting guidance, reporting, moderation queue, proportionate enforcement and appeal |
| Scope or architecture grows without evidence | Laws-led phase audit, dependency review, acceptance gates and post-build review |
| Documentation drifts | Update canonical source and change record; reconcile Git snapshot on intentional export |

## 10. Legacy v4.2 section-by-section audit disposition

The 24 October 2026 source was audited against the uploaded Laws, the current Notion Product Guide and Design System & UX Guide (both read 29 November 2026), the Laws Audit Register and the current repository/documentation boundary. This table records the disposition of every original top-level section and its significant subsections; it is not a reproduction of the old content.

| Legacy v4.2 section | Audit disposition |
|---|---|
| §0 Reading rules and cross-document IDs | **Replaced.** Old four-document shared-ID assumptions are no longer the authority; use canonical Notion docs and the Laws Audit Register. Keep status distinctions, but do not infer production state. |
| §1 Revision summary | **Removed as stale release narration.** Replaced by this version's document control and audit appendix. |
| §2 Identity, mission, value, users and principles | **Retained and tightened.** Reconciled with the current Notion Product Guide and owner-confirmed user-first direction; no unsupported audience metrics. |
| §2.5 Community role | **Retained and expanded.** Community knowledge is a durable core value, not a retention gimmick or jobs-only acquisition channel. |
| §3 Goals, numerical targets and non-goals | **Reframed.** Outcome measures retained as categories; unbaselined targets removed. Privacy-first/public-profile and native-app/runtime non-goals retained as initial boundaries. |
| §4 Growth funnel, hypotheses and event list | **Reduced.** Product outcomes retained; detailed acquisition/analytics strategy and event schema belong to product analytics/operations documentation and must be privacy-reviewed. |
| §5 Module inventory and prototype/release claims | **Replaced.** Prototype column and fixed Release 1–4 commitments were not reliable production evidence. Capabilities now appear as an unimplemented-unless-audited inventory and dependency-based planning baseline. |
| §6.1 Identity/onboarding/profile fields and exact validation limits | **Revised.** Preserve progressive profile, reviewed resume extraction, completeness/readiness distinction and consent. Revisit excessive/precise personal-data collection and arbitrary numeric limits; exact screen requirements belong in Flows. |
| §6.2 Skill taxonomy, evidence, badges, assessment and verification | **Retained with stronger evidence boundaries.** Remove ambiguous badge lifecycle/status assumptions; use distinct evidence types, policy version, provenance, validity and appeal. Detailed assessment parameters are not locked here. |
| §6.3 Learning, lab rubric, content lifecycle and prices | **Retained at product level.** Remove prototype-only thresholds and detailed UI/content metadata duplication; canonical content governance and flow acceptance own specifics. |
| §6.4 Community rules, mentoring, reputation and moderation | **Retained and strengthened.** Community guidelines, privacy/security reminders, proportionate moderation, audit and appeal remain; old exact penalty ladder/SLA requires policy validation rather than hard-coded product law. |
| §6.5 Job/application lifecycle, recruiter access, scorecards, interviews, offers and candidate protections | **Retained and normalized.** Preserve candidate/job/application separation, status history, human decisions and restricted recruiter access. Detailed state machine belongs in Users/Screens & Page Flows. No unverified recruiter scoring or status assumptions. |
| §6.6 Fees, payments, billing and refund thresholds | **Restricted/reworked.** Keep transparent commerce and post-joining fee concept only as a disabled, counsel-gated proposal; remove arbitrary percentage/timing/refund rules as active defaults. |
| §6.7 Notifications, security, privacy, AI and language | **Retained by reference and simplified.** Product behavior remains; technical controls, DPDP details, auth/session rules, data retention schedules and design accessibility criteria belong to Laws, Engineering Quality and operational policies. No stale numeric policy copied as final. |
| §7 Role/permission matrix | **Moved to canonical flow/security sources.** Product invariant is server-enforced least privilege; detailed role capability matrix must be maintained once in Users/Screens & Page Flows and implementation security docs. |
| §8 Release scope | **Replaced.** Dependency-based capability sequence retained; old release numbers and prototype-based readiness removed. Delivery Plan owns phase gates. |
| §9 DEC register and §9.1 contradiction table | **Superseded.** Old DEC-001…037 and CON records contained closed, stale or design/architecture decisions. Current defaults are summarized in §8; history/dispositions stay in Laws Audit Register. |
| §10 OPEN recommendations §10.1–10.9 | **Resolved or safely bounded.** Verification semantics and product safety defaults adopted; exact assessment, notification, moderation, retention, provider, pricing, company verification and authentication values are delegated to canonical policy/flow/engineering sources. Fee/provider/data retention require external review; capabilities remain gated. |
| §11 Risk register | **Consolidated.** Retain material risks, remove duplicate implementation tasking, and link to Laws Audit Register/Delivery Plan for live actions. |
| §12 Change log | **Replaced with current version history.** Historical source dates remain provenance; no old release claim is active. |
| §13 Related documents | **Replaced.** Link to the current canonical Notion Documentation Home and its six active references; do not reconstruct the four deleted obsolete docs. |
| §14 and §14.1–14.6 design-system alignment, palette/module identity, component references and handoff board | **Removed from product scope and redirected.** Design tokens, palette, typography, assets, components, states, UX, accessibility and design governance live in the Design System & UX Guide under the Laws. Prior Signal Grove/Violet/color-board decisions are historical, not constraints. |
| Old cross-document ID scheme and “fixed stack/no replacement” language throughout | **Removed/superseded.** Use current audit traceability and inspect actual implementation; do not preserve an architecture merely because v4.2 named it. |
| References to the deleted four legacy companion docs | **Not recreated.** This update uses only the currently active canonical documents. |

## 11. Change control and document ownership

Canonical references (Notion):
- [Documentation Home](https://app.notion.com/p/34f520a4e11383088bfa01aac2ceca12)
- [Current Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11)
- [Design System & UX Guide](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2)
- [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c)
- [Delivery Plan & Claude Handoff](https://app.notion.com/p/424520a4e1138188aaf3e5f4c7ecc570)
- [Engineering Quality Master Guide](https://app.notion.com/p/454520a4e1138231874f012732b428a6)
- [Design System Laws Adoption & Full Audit](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7)

- The current Notion Product Guide is the living product source; this Markdown is an intentional Git snapshot.
- Record product-level changes in the canonical Product Guide first, then export/update this file in the same documentation change.
- Design-system details belong in the Design System & UX Guide and are governed by the Laws; do not copy token tables, component inventories or visual decisions here.
- Screen-specific flows, states, permission matrices and acceptance criteria belong in Users, Screens & Page Flows.
- Phase audits, implementation tasks, technical discovery and post-build evidence belong in Delivery Plan & Claude Handoff and Engineering Quality Master Guide.
- Laws conflicts, audit evidence, supersession and completion status belong in the Laws Audit Register.
- Preserve frozen source/research as provenance; supersede active decisions with a new dated record rather than rewriting historical evidence.
- Do not claim repository, runtime, accessibility, security, legal or feature compliance without direct validation.

## 12. Change summary

### Updated
- Reconciled product identity, mission, community role and user-first principles with the 29 November canonical Notion guide.
- Reorganized capability requirements around product outcomes and trust invariants.
- Strengthened distinctions between self-declared skills, evidence, verification, certifications, experience and community reputation.
- Added explicit candidate privacy, recruiter access, truthful status, human accountability, AI boundaries and safe commercial gating.
- Added a section-by-section disposition audit for the entire legacy v4.2 structure.
- Clarified Notion/Git/application-repository source boundaries and evidence requirements.

### Removed
- Obsolete shared-ID assumptions and references to the deleted companion-document set.
- Dated palette/module/component decisions and design-system duplication from the product guide.
- Prototype-only implementation claims, fixed release commitments and unbaselined numeric KPI targets.
- Arbitrary thresholds, detailed design/technical policies and stale vendor/stack choices presented as final.
- Old DEC/CON/OPEN tables as active authority; historical decisions are superseded and tracked in the Laws Audit Register.

### Decided
- The product's community + capability + career-growth identity remains.
- The existing stack is an audit baseline, not immutable.
- Profiles remain private by default; recruiter access is scoped and logged.
- Consequential hiring, verification, financial and privileged-access decisions require accountable human control.
- Candidate-paid placement fees remain disabled pending legal and operational validation.
- Razorpay is the default India-first provider evaluation, with Cashfree as fallback if it fails audited requirements; this is not a production integration claim.
- Assessment, notification and moderation defaults are now explicit, configurable and testable; legal retention remains counsel-validated.
- Canonical Notion docs own living content; this Git file is a versioned snapshot.

## Version history

- **v5.0 — 2026-11-29:** Full Laws-first reconciliation of legacy v4.2 with current canonical Notion product/design guidance and audit status. Removed duplicated design-system authority, superseded legacy decisions, resolved product defaults and documented remaining evidence/legal gates.
- **v4.2 — 2026-10-24:** Historical source reviewed for this revision; not current authority.
