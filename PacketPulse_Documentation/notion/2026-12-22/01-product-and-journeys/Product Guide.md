<!-- Notion snapshot | source_id: 424520a4-e113-8129-8e1b-c37f1430bb11 | source_url: https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11?pvs=204 | last_edited: 2026-12-22T01:41:25.684Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11 as of 2026-12-22T05:49:54.128Z:
<page url="https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11" icon="📘">
<ancestor-path>
<parent-data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0" name="PacketPulse — Document Hub"/>
<ancestor-2-database url="https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a" title=""/>
</ancestor-path>
<properties>
{"Category":["Strategy doc"],"Created by":"user://2a8d872b-594c-811d-b559-00022e65742c","Created time":"2026-11-26T07:51:11.044Z","Doc name":"PacketPulse 2.0 — Product Guide","Last edited by":"user://2a8d872b-594c-811d-b559-00022e65742c","Last updated time":"2026-12-22T01:41:25.684Z","Status":"Active","url":"https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"📘"}</iconMetadata>
<content>
## Palette direction update — 1 December 2026

The owner selected Indigo Dusk as the primary brand direction (#1E1B4B to #6366F1), Forest Atelier as the replacement forest accent (#0F2F1F, #1F5C3A, #7FB069), and Studio Black / Graphite (#000000, #1F1F23, #3F3F46) in place of the former Matte Black canvas treatment. The three gradients are scoped visual treatments, not universal component backgrounds. Preserve the existing Payments Indigo as a module-specific palette. Signal Lime (#C7FE53) remains a selective high-attention accent.

## Palette direction follow-up — 5 December 2026

The owner approved a white/near-white Light Canvas direction. The recommended initial mapping is #F8FAFC for the main light canvas, #FFFFFF for raised content surfaces, #F1F5F9 for subtle/recessed surfaces and #E2E8F0 for decorative separation. These exact shade assignments and the broader semantic mappings are recommendations authorized for documentation and remain subject to OKLCH derivation, browser-rendered application review, token integration and WCAG 2.2 AA validation. The detailed neutral ramp, Indigo action ramp, status colors and semantic token candidates are maintained in the [Design System & UX Guide](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2) and [versioned Git design-system specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md).<br /><b>Document control:</b> Owner: Product Owner \| Status: Living canonical \| Last reviewed: 2026-12-21

<callout icon="⚖️" color="purple_bg">
<b>Binding design-system authority — 29 November 2026</b>

The owner has directed full implementation of the uploaded Design System Laws across PacketPulse, including re-opening and changing earlier approved directions where the Laws or evidence require it. The Laws and full-audit record now supersede conflicting legacy guidance in this page. Prior decisions remain historical; they are not exemptions.

Audit and remediation cover palette/color roles, tokens, typography, logo and assets, foundations, components/APIs/states, patterns, accessibility, responsive behavior, workflows/screens, design-specification/token/code/rendered-UI alignment, documentation, governance and metrics. Do not call an item complete without direct evidence and validation.

Current audit record: [PacketPulse — Design System Laws Adoption & Full Audit](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7)
</callout>

> <b>Canonical page status:</b> Living Product Guide. The audited v8.0 full-length Markdown release and source crosswalk are the companion export; this page records the active product direction and governance.

# Product Guide — Vision, Requirements and Decisions

<b>Status:</b> Current canonical Product Guide

## Purpose and product identity

PacketPulse 2.0 is an IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. Members use it for structured courses, learning paths and technical resources; hands-on labs; assessments and skill evidence; technical Q&A, troubleshooting discussions, articles, groups and events; mentoring, professional profiles and connections; and governed IT career opportunities. RMP-07 recruitment scope is separate: recruitment is limited to the seven approved IT job families, excludes pure software/application-development roles and includes infrastructure-focused DevOps/SRE. This recruitment restriction does not create a blanket exclusion of software topics from learning or knowledge-sharing. Tagline: <b>Connect, Learn & Grow Together</b>. The product loop is Learn → Practice → Prove → Verify → Connect → Get hired → Grow.

<b>Release direction — CONFIRMED:</b> PacketPulse is being planned for one full-scale production release, not an MVP, pilot or phased/partial public release. Internal development may proceed iteratively, but the target release scope remains complete and production-ready.

## Core value

- Members: build practical capability and present supporting assessment or skill evidence rather than relying only on unverified resume claims.
- Recruiters: relevant candidates with visible, reviewable evidence.
- Knowledge contributors: share useful technical knowledge and build reusable community knowledge.
- Platform operations: governed review, moderation duties, permissions and audit trails.

## Product principles

1. Features support the capability-growth loop.
2. Evidence precedes verified labels.
3. Automation is governed, explainable, policy-versioned, appealable and reversible.
4. Trust, privacy and consent are designed into flows.
5. Shared account, skills, permissions, tokens and reusable components.
6. Accessible, spacious, emotionally considerate UX; avoid manipulative engagement.
7. Reward helpful knowledge contribution, not raw activity.
8. Keep internal automation invisible to ordinary users: show normal product outcomes and necessary actions, not the background mechanisms that produced them.

<b>Cross-module automation governance:</b> The shared automation and workflow-governance proposal is maintained in [RMP-27 — Automation & Workflow Governance](https://app.notion.com/p/43d520a4e11381808181c90e53830f5d) and its [canonical GitHub specification](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-27-automation-workflow-governance.md). RMP-27 is PARTIALLY RESOLVED: the Product Owner approved the cross-module governance baseline on 21 December 2026 and the delivery/UX rules on 22 December 2026. Claude owns complete technical design and implementation; the Developer independently reviews and validates the completed work at the end. Remaining module-specific policy decisions stay OPEN and return to the Product Owner. Ordinary users see seamless product outcomes, not internal automation mechanics. This does not prove implementation. Existing module RMPs remain authoritative for their own rules and approval boundaries.

## Community as knowledge network

Community includes technical Q&A, production incidents, expert discussion, case studies, articles, groups, events and mentoring. Taxonomy connects contributions to courses, practice scenarios, assessments and skills. Community reputation remains distinct from verified skills, certifications and employment evidence.

### Resource Library subject taxonomy

<b>Owner-approved — 10 December 2026:</b> The initial Resource Library uses these top-level technical subject categories:

1. Network Engineering, Operations & Support
2. Network Security & Security Operations
3. Systems & Infrastructure
4. Cloud & Platform Infrastructure
5. DevOps, SRE & IT Automation
6. IT Support & Service Management
7. Other Related IT Technical Operations

This taxonomy classifies the technical subject of a resource. It is separate from the approved resource types (what kind of resource it is) and does not change the RMP-07 IT recruitment job-family taxonomy. The Resource Library quality-review standard and source/rights-evidence policy are owner-approved under RMP-11; supported upload formats and constraints await developer recommendation.

### Content ownership and delegated content management

<b>RMP-08 — Resolved (revised):</b> Admins may own and manage content only within the content scope and actions explicitly delegated by Community Admin. Community Admin is the global content owner and may create, edit, publish, unpublish, archive, withdraw or remove platform content directly, without approval from anyone. Community Admin may initially delegate selected content-management actions to up to 10 normal Admins. Each grant defines the content/module/record scope and permitted actions, including managed content types such as Courses, Learning Resources and Blogs. A grant may allow these types and actions separately. Once granted, the Admin may perform those operations without case-by-case Community Admin approval. The grant is revocable and auditable; the Admin remains a normal Admin and gains no global authority.

For managed community content assets—including Courses, Learning Resources and Blogs—only Community Admin or a normal Admin with the relevant explicit, active grant may create or publish the content. Members, HR users, Mentors / Instructors, Volunteers / Moderators and other contributors may submit content or change requests where their role permits, but contribution permissions do not grant content-management or publication authority. Ordinary Q&A, discussions and community participation remain governed by their separate permissions. An Admin without the relevant content grant must refer the action to Community Admin or request a separate grant. Content actions and versions remain auditable; the audit record is traceability, not approval.

<b>RMP-16 Practical Labs — Admin-only shared authoring/import:</b> Importing lab packages, adding or changing shared labs, topologies, logical devices, device profiles, CLI catalogues, tasks, validation cases, visual assets and publication state is restricted to Community Admin or a normal Admin with the exact active RMP-08 module/action/lab-or-asset scope. Admin role alone does not grant these actions. Members may only interact with published labs inside their own attempts; those changes must remain isolated to their own session/checkpoint and must never modify shared lab definitions. HR, Mentors / Instructors and Volunteers receive no lab-authoring/import rights through their respective roles. Every shared-lab mutation must be server-authorized, scoped, versioned and audited.

<b>RMP-16 external lab import — CONFIRMED product boundary:</b> External lab import is conversion-only. PacketPulse may parse supported topology metadata and supported configuration into its own logical topology and normalized device state; it must not run source emulators, virtual appliances, vendor OS images or external lab infrastructure. EVE-NG is the first proposed source for conversion. Exact ZIP/XML/configuration compatibility, supported versions, parser coverage and resource limits remain subject to developer validation. Packet Tracer native-file parsing remains gated by written Cisco approval and legal review.

<b>RMP-14 — Resolved (revised):</b> Community Admin is the highest authority and never needs anyone's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to 10 normal Admins. The initial grant is the authorisation; Admins execute included operations without case-by-case Community Admin approval. Their authority remains limited to the active grant.

## Scope and governance notes

- <b>Owner-confirmed core technology baseline:</b> Next.js (application framework/backend service), PostgreSQL through Supabase, Redis, Vercel, Render and Tailwind CSS. This is the starting baseline for implementation design. Claude may assess supporting technologies and integration details, and may recommend changes supported by evidence, compatibility, security, performance, maintainability and migration analysis. Replacing any confirmed core technology requires explicit Product Owner approval. The confirmed baseline does not prove current application implementation or deployment readiness.
- Approved Prototype means include for review, not production/legal/security approval or proof of implementation.
- Automated skill-verification modes may be tested under controlled policy and feature flags; hiring, financial and sensitive account decisions remain separately governed and human-confirmed absent explicit approval.
- The guide records requirements, IDs, decision references, risk register and change history. The production repository audit is separate and is required before claiming implementation.

## Current documentation structure

This guide is one of four canonical PacketPulse 2.0 documents. Notion is the living product workspace; Git is the versioned documentation repository; the application repository is the implementation source of truth.

## Design principle update — 27 Nov 2026

PacketPulse design decisions must begin with the user's context, task, psychological friction, trust needs and autonomy—not a visual trend. Make clarity, evidence, dignity, belonging and meaningful progress part of the product experience. Avoid manipulative retention, false urgency, arbitrary scores and misleading status. Creative artifacts and micro-animations must have a clear user purpose, accessible states, reduced-motion behavior and validation criteria. This is an owner-confirmed direction; it does not approve a new theme or claim implementation.

## Canonical product guidance

This is the current Product Guide. Keep finalized decisions and active requirements here; do not repeat superseded drafts or compare options after a decision is approved. Maintain one active Notion document for each subject.

PacketPulse: “Connect, Learn & Grow Together.” IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines, using the approved Resource Library subject taxonomy. Primary Member audiences: CCNA/CCNP learners; Freshers and early-career NOC, Network Support, SD-WAN and network engineers; and working engineers in firewall, cloud, security, automation and troubleshooting. Other participants include knowledge contributors, designated Mentors / Instructors, Volunteers with scoped community duties, governed platform operators, and authorised IT recruiters/employers. Public visitors and Pending Members can explore public-safe material; Member, HR and operational access remains approval- and scope-controlled.

Core loop: Learn → Practice → Prove → Verify → Connect → Get hired → Grow. Community knowledge is durable product value, not merely a jobs portal.

Principles: useful learning before promotion; separate self-declared skills, assessment evidence, verified skills, certifications, employment evidence and contribution/reputation; verification must be real and explainable; no unsupported badges, scores, placement guarantees or recruiter-ready claims. Proposals remain proposals until approved; personal finance/planning is not confirmed scope. Owner approval is required for scope, workflows, privacy, permissions and consequential user-facing behavior; Claude can propose improvements and choose implementation details within delegated scope.

Community operations: validate technical content against reliable documentation or reproducible labs; define audience/outcome; review commands, terminology and security; publish with level/tags and maintain/archive as technology changes. Resource taxonomy covers fundamentals (Ethernet, switching, VLAN, trunking, routing, ACL, STP), WAN (static, OSPF, BGP, MPLS, VPN, SD-WAN), security (firewall, policy, NAT, VPN), platforms (Cisco IOS/IOS-XE/NX-OS, PAN-OS, FortiGate, Linux), and operations (troubleshooting, packet capture, monitoring, documentation, change management).

Labs disclose prerequisites, access/environment, schedule, practice outcomes and support. Historical Palo Alto/Panorama weekday 8:30 PM and ₹2,000/month server plus ₹2,000 one-time licence figures are archival and must be verified. Vacancy sharing verifies source/employer/application route and role, skills, experience, location, work mode, type/deadline; remove unnecessary personal data, cite source, close stale listings, never promise placements. Do not publish CVs, screenshots or employer information publicly without appropriate permission and a product-supported reason. HR/recruiter email addresses and phone/mobile/WhatsApp details included in published JDs are hidden from public visitors and Pending Members; only Approved Members can view them under RMP-13. Measure useful return, maintained resources, lab completion, questions resolved, verified opportunities and meaningful connections—not raw activity contests.

Source policy: owner attachments dated 24 Nov 2026, 25–27 Nov records and v7/v8 consolidated exports are preserved as historical source snapshots. v8.0 (28 Nov) is a dated four-document baseline—not the current post-Laws source of truth. The uploaded Laws and Laws Audit Register now govern reconciliation; this Product Guide is canonical for current product intent and owner decisions. Notion is the living workspace, Git the versioned documentation/history repository, and the application repo the implementation source of truth. Prototype approval is not production/legal/security/provider/deployment approval. Use Retain / Refine / Restrict / Replace / Archive. No implementation/test/deployment claim without direct evidence. Preserve unresolved conflicts and history, but correct active docs/code against the Laws and audit.

## Historical cross-source product audit — v8.0 (28 November 2026; not current implementation/compliance evidence)

The four consolidated guides were checked against the 24 Oct team baseline (including its fifth UI Component Design System), recovery-page source package, 25 Nov discussion and handoff files, 26 Nov Approved Prototype Review Build (including resource/identity and media/nested UX discussions, review register, technical source register, component registry additions and asset manifests), both visual-identity packages, SCR-003 starter, 27 Nov current decisions v1.1 and v7.0 consolidated files. The source audit/crosswalk and preserved source archives accompany v8.0.

### Current product and experience authority

PacketPulse remains a technical community and career-growth platform connecting learning, practice, evidence, verification, professional connection and opportunity. Community knowledge is durable product value. The product-wide owner principle (27 Nov) is to improve the experience of the person using the product, not impress an observer. Apply cognitive-load reduction, autonomy, truthful progress/evidence, transparent trust, dignity/belonging and ethical attention. Validate design hypotheses; avoid false urgency, shame, arbitrary scores and manipulative retention.

The 29 Nov owner instruction supersedes the prior Violet-led/Signal Grove finalization and earlier visual lock decisions: brand, palette, typography, logo/assets, tokens, themes and all design-system directions are reopened for audit under the uploaded Design System Laws. Prior values are historical evidence, not immutable requirements. Claude is authorized to audit and revise visual/UI design within this mandate; product scope, core workflows, privacy, permissions, security policy and consequential user-facing behavior remain owner-governed.

### Product evidence and trust boundary

Self-declared skills, assessment evidence, verified skills, certifications, employment evidence and community contribution are distinct. Automation must be governed, explainable, policy-versioned, appealable and reversible. Prototype approval is not production/legal/security/provider/deployment approval. No implementation or outcome claims without app-repository evidence.

## Git documentation reference

<b>Versioned reference:</b> <code>PacketPulse_Documentation/docs/product.md</code>

Use this file for the committed, reviewable documentation snapshot and change history. This Notion page is the living working document; the Git file is a consolidated reference, not necessarily a verbatim export. Keep unique current decisions, evidence and traceability intact when reconciling the two. Changes in Notion do not sync to Git, and Git changes do not sync to Notion. For repository-wide authority and migration rules, consult <code>PacketPulse_Documentation/docs/README.md</code>.

## Owner-confirmed scope additions — 2 December 2026

<b>Status:</b> Owner-confirmed product requirements. Detailed role/module permissions, field-level access, acceptance criteria and implementation design remain to be specified. This section records scope; it is not evidence that the capabilities are implemented.

### 1. Platform roles and role assignment

PacketPulse supports these user roles and responsibilities:

- <b>Community Member:</b> uses learning, practice, assessments, professional profile, community and career features according to approval and permissions.
- <b>HR / Recruiter:</b> manages IT-domain job descriptions and uses authorised candidate discovery and recruitment workflows.
- <b>Mentor / Instructor:</b> one combined role that supports assigned Members through mentoring, technical guidance and instruction. It is not available as an initial registration choice. More than two years of relevant professional experience is the normal guideline for a Member-initiated request; the Community Admin may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows, without applying the two-year guideline as a hard restriction. The CA makes the final appointment decision and assigns explicit learner/session scope. It does not confer content ownership.
- <b>Volunteer:</b> supports assigned community operations and moderation. Only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated; this applies to both Member-initiated requests and CA nominations. Eligibility is also based on constructive participation, good conduct, reliability and willingness to help. The flexible request form requires Areas Where I Can Help and Motivation and Proposed Contribution; previous community-support experience, preferred spaces/activities, moderation experience, availability, languages and notes are optional. Existing approved Member-profile and resume information is reused rather than duplicated. Community Admin makes the final appointment decision and grants a defined scope. New volunteers start with limited duties; moderation permissions activate only after onboarding, confidentiality acknowledgement, orientation and an explicit action/community-space grant.
- <b>Admin:</b> performs selected user-management, content-management, moderation, recruitment-operations and Community Operations Centre responsibilities only when Community Admin has explicitly granted the relevant module, action and data/record scope. Only an Approved Member may request or be nominated for Admin appointment. The minimal Member request form requires Requested Responsibility Group(s) and a short Reason / Proposed Contribution; a CA nomination records the same information internally. Both routes remain Pending until CA action and grant no access by themselves. The CA alone approves/rejects and creates the exact scoped grant. A selected group is not a blanket permission. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or change permissions, cannot sub-delegate and do not become Community Admin.
- <b>Community Admin / SuperAdmin:</b> holds the highest platform-governance authority and is the global owner of users, content, permissions and operations. Community Admin can act directly without anyone's approval and alone creates, scopes, changes and revokes Admin permission grants. Community Admin may initially delegate selected management responsibilities to at most 10 normal Admins.

<b>RMP-02 — Resolved:</b> One account may hold multiple roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required for additional responsibilities. Each additional role must be requested or explicitly assigned and approved by Community Admin through a separate grant. The request records the requested role, purpose, role-specific eligibility/organisation details and requested scope. While pending or after rejection, existing active roles and permissions remain unchanged. Approval creates a separate active grant defining module/action permissions, record/data scope, approver, decision time and any review/expiry condition. Effective access is calculated from active, explicitly approved grants; combining roles does not widen record scopes, override explicit denials or bypass privacy/consent rules. Role additions, scope changes, decisions and revocations are audit logged. Fresher and Experienced Professional remain Member profile categories/profile contexts, not independent RBAC roles.

HR, Admin, Mentor / Instructor and Volunteer role grants require explicit Community Admin approval and scope assignment. HR approval checks the owner-approved HR application field contract in the [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c) specification: Organisation / Employer Name, Organisation Website, Applicant's Designation, Relationship to Organisation and Authority to Recruit, IT Recruitment Scope, and Job Family and Designation are required; Organisation LinkedIn URL, Supporting Verification Document and Additional Verification Notes are optional. Common identity/contact/LinkedIn information remains part of shared registration and is not duplicated. Mentor and Instructor are one combined role; there is no separate Instructor or Instructor / Content Owner role. Mentor / Instructor is not offered during initial registration: public registration creates a Member account only. More than two years of relevant professional experience is the normal guideline for a Member-initiated Mentor / Instructor request. The request uses the approved Member profile and flexible request form. Community Admin may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; this CA-initiated route is not restricted by the two-year guideline. The CA makes the final appointment decision and assigns explicit learner/session scope. Volunteer eligibility and governance are resolved under RMP-03: only Approved Members with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated, whether Member-initiated or CA-nominated; onboarding and confidentiality acknowledgement are mandatory before moderation access; the CA individually assigns actions and spaces; Volunteers may hide/restore content and lock/unlock discussions only where explicitly granted; a Volunteer must obtain CA approval before reversing or modifying another Volunteer's moderation action; permanent deletion and Member-account sanctions are not Volunteer permissions; reviews are due 15 days after appointment and every 90 days thereafter with automatic reminders; there is no fixed appointment expiry; resignation is notified to the CA through WhatsApp or email; and the CA controls suspension/revocation. See <mention url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance</mention> for the full policy.

### 2. Approval and module-access policy

- Public <code>/join</code> registration creates a Member account only; it does not offer HR or Mentor / Instructor as initial roles. Member onboarding has two stages: initial account registration (name, email, primary phone, LinkedIn Profile URL, password and confirmation, with separate email/phone OTP checks) followed by required professional profile completion. The exact field labels, stable identifiers, required/conditional rules and authentication behavior are maintained in the single-source <mention url="https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381">PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery</mention> specification and its [versioned GitHub source](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md).
- HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR access remains pending until approval.
- A newly registered Member must complete the required Member profile and submit it for Community Admin approval before receiving full protected-module access. This is an intentional admission safeguard to protect community quality by screening spam accounts and applications that do not appear aligned with the engineering-community purpose. Community Admin may delegate the specific <code>member.approve</code> action to a trusted Admin through an explicit, scoped, revocable and auditable grant. General Admin status does not include this authority, and delegated Admins cannot sub-delegate it.
- While approval is pending, the Member may access only content explicitly published as public: public blogs, public technical notes and public resources.
- Pending Members cannot use protected Member modules, including community participation, practice, assessments, recruitment-facing features or other restricted modules.
- Public-content access does not constitute account approval or grant any protected permission.
- Once approved, the Member receives the applicable Member modules, subject to role permissions and platform/module availability.
- HR users and Admin users must be approved by Community Admin before receiving their respective modules. HR approval includes the relevant user/organisation details and an explicit module-access assignment.
- Rejected, suspended, deactivated and information-required states must be handled distinctly, with appropriate explanation and recovery or review paths.

This policy supersedes any earlier broad assumption that skippable onboarding should itself grant community access while approval is pending. Personalisation steps may remain skippable where appropriate, but required profile information and approval cannot be bypassed to access protected modules.

### 3. Member profile and skill evidence

The standard Member profile is completed in Stage 2 of the two-stage RMP-09 flow. Required fields are Professional Category (Fresher or Experienced Professional), Total Professional Experience, Education and Qualifications, Technical Skills, Areas of Interest and Current Location. Experienced Professionals also provide their current or most recent designation and organization; a temporary employment gap does not change the category. Work Preferences are optional. Internships and Projects are not separate structured Stage 2 fields; Members may describe them in the mandatory Resume/CV. Resume/CV upload is required for Member Stage 2 profile submission; resume parsing remains optional. LinkedIn Profile URL remains mandatory for both categories and is collected during Stage 1.

Login uses the registered email address and password. Non-Community-Admin accounts may recover a password using OTP sent to their registered, verified email address or primary phone number. Community Admin recovery is governed separately by RMP-03. The complete field-level contract is maintained in the single-source <mention url="https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381">PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery</mention> specification and its [versioned GitHub source](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md).

Claimed skills must remain self-declared until supported by the relevant assessment or other approved evidence. Assessment attempts and results must be recorded. A skill badge or verified-skill status may be awarded only when the defined passing criteria are met and a supporting evidence record exists. Resume contents, contact details, location and other personal information must be disclosed to recruiters only through approved, permissioned and consent-aware workflows.

### 4. Learning, practice and assessment journey

The learning pathway is:

<b>Learn concepts → Practice → Assessment → Evidence / Badge → Career readiness.</b>

A beginner must learn the relevant concepts before entering the associated practice path. A Member who already knows the subject may skip the concept-learning material and proceed to practice. Skipping learning content does not bypass required assessment criteria for a badge or verified-skill claim. Passing criteria, assessment integrity, retakes and badge validity must be defined per assessment.

### 5. IT-only recruitment scope

<b>RMP-07 — Resolved: Flexible IT role-family taxonomy</b>

HR / Recruiter users may create and publish job descriptions only for IT technical and operations roles aligned with PacketPulse audiences. The recruitment taxonomy uses broad, extendable job families rather than a closed list of exact designations:

- <b>Network Engineering, Network Operations and Support:</b> NOC, routing/switching, WAN, SD-WAN and network support.
- <b>Network Security and Security Operations:</b> firewall, VPN, access control and security operations.
- <b>Systems and Infrastructure:</b> Windows/Linux administration, servers, virtualization, storage and data-centre operations.
- <b>Cloud and Platform Infrastructure:</b> cloud operations and cloud networking.
- <b>DevOps, Site Reliability and IT Automation:</b> infrastructure automation, configuration management, monitoring and platform operations.
- <b>IT Support and Service Management:</b> help desk, desktop, endpoint, field support and IT service operations.
- <b>Other Related IT Technical Operations:</b> a flexible category for relevant technical/operations roles not yet represented by a named family.

The structured family supports discovery and filtering, but the exact role/designation remains flexible and may be entered as a custom title. Optional specialization and seniority/level fields allow distinctions such as <b>Network Engineer L1</b>, <b>Network Engineer L2</b>, <b>Senior Network Engineer</b> or <b>Firewall Engineer L3</b>. An otherwise in-scope IT vacancy must not be rejected only because its exact designation is absent from a predefined list. The taxonomy can expand as relevant IT operations roles emerge.

Pure software/application-development vacancies remain outside the intended recruitment scope. DevOps, SRE, infrastructure engineering and automation roles remain eligible when their primary duties concern infrastructure, platforms, reliability or IT operations rather than application/software feature development.

### 6. Job-description creation and lifecycle

- HR may enter a raw/pasted job description. PacketPulse should automatically structure and format it into standard JD fields.
- Automated extraction must not invent missing details. HR must review, correct and confirm the structured JD before publication.
- Structured JD fields should capture a primary IT job family for consistent discovery/filtering, the exact role/designation title as free text, and optional specialization and seniority/level (for example L1/L2, Senior or Lead), alongside responsibilities, required/preferred skills, technology/vendor, experience range, location, work mode, employment type and requirement deadline where applicable.
- HR may prepare and manage its organisation's JD records within the HR grant. HR submits JD content publication, modification and removal to Community Admin unless the same account separately holds an explicit Admin content-management grant for that JD scope. Community Admin may act directly or delegate the relevant JD content actions to an Admin; once delegated, the Admin performs those operations without case-by-case Community Admin approval. Shared links must resolve to the canonical JD page on PacketPulse; the external post is a discovery route, not a separate application/data source.
- <b>RMP-13 — Resolved: Published JD visibility and contact privacy.</b> Published JD pages are publicly readable through the canonical PacketPulse URL. Unauthenticated visitors and Pending Members see a public-safe version with HR/recruiter email addresses and phone/mobile/WhatsApp contact details redacted. Only Approved Members can view those contact details and apply to the vacancy. HR must review and confirm the structured JD before publication; PacketPulse must not publish raw pasted JD text directly. Contact details must be removed from the public representation and protected by server-side access checks, not merely hidden visually. Preserve the approved contact details in the authorised JD record so they are available to Approved Members.
- HR may update separate operational vacancy metadata: status, fulfilment state and deadline. HR may pause, fulfil, close, cancel or allow a vacancy to expire within its approved recruitment scope. These operational lifecycle updates do not change JD content or publish/unpublish/remove the JD.
- When a similar opening returns, HR may reopen or republish it with modified requirements. Preserve the previous JD version and its history; do not silently overwrite the historical requirement.

### 7. Recruiter candidate discovery

<b>RMP-05 — Partially resolved: Recruiter-Ready Profile</b>

To reduce repeated screening questions, each Member can maintain one structured Recruiter-Ready Profile and enter common hiring details once. The Member controls discoverability through a single <b>Open to recruiters</b> setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission can view the standard hiring information below. This is not a public profile and is not visible to other Members through recruiter visibility.

<b>Owner-confirmed eligibility and consent rules — 7 December 2026:</b> Only a Member whose account/profile state is currently <b>Approved</b> may enable <b>Open to recruiters</b>. Pending Members cannot enable it or appear in recruiter discovery. When a Member loses Approved status for any reason, including suspension, the system must automatically reset the saved <b>Open to recruiters</b> setting to <b>OFF</b> and suppress recruiter discovery and direct profile access. If Approved status is later restored, the setting must remain <b>OFF</b>; the previous opt-in must not reactivate, and the Member must explicitly enable it again. Enforce the status and consent rules server-side for both search results and direct profile access.

The profile supports:

- <b>Professional identity:</b> name, LinkedIn profile, resume/CV, current or most recent designation and employer.
- <b>Experience and employment:</b> total and relevant experience, employment history and role responsibilities.
- <b>Skills and qualifications:</b> technical skills, technologies/platforms, education and certifications, with assessment outcomes and verified skills clearly distinguished from self-declared claims.
- <b>Compensation:</b> current or last CTC, fixed/variable split where provided, and expected CTC or range.
- <b>Availability:</b> notice period, whether notice is being served, last working day and earliest joining/availability date.
- <b>Location and work preferences:</b> current city/region, preferred locations, relocation preference, remote/hybrid/onsite preference, preferred role and employment type.
- <b>Contact:</b> candidate email and primary mobile/WhatsApp number.

<b>Owner-approved recruiter-visible scope — 7 December 2026:</b> When the Member's account/profile status is currently <b>Approved</b> and the Member has enabled <b>Open to recruiters</b>, authorised HR / Recruiter users who also hold the relevant approved candidate-search permission and organisation/data scope may view <b>all professional details across every field group listed above</b>, not just the professional-identity fields. The single profile-level opt-in covers these routine professional details; separate field-by-field consent prompts are not required. Members may leave fields blank, update their details or turn recruiter visibility off. Exact residential address, date of birth, government identity numbers/documents and alternate personal contacts are excluded from the standard recruiter profile and are not disclosed by default.

Authorised HR users must be able to discover eligible recruiter-visible Members through profile and resume search/filtering, including combinations of:

- Role/designation and relevant job category.
- Technical skills, technology and vendor/platform.
- Years-of-experience range.
- Current/preferred location.
- Certification and other relevant professional criteria.
- Assessment status/results for required skills.

Recruiters must be able to identify Members who have passed the assessments relevant to the required skills of a vacancy, rather than relying only on self-declared CV/profile keywords. HR access remains limited to approved recruitment permissions, assigned organisation/data scope and permitted purpose. Candidate views and sensitive profile access must be traceable.

### 8. Community Admin authority and platform governance

Community Admin / SuperAdmin is the highest platform authority and must be able to govern and manage the platform as a whole, including:

<b>RMP-03 Community Admin governance — Resolved:</b> PacketPulse permits at most five active CAs and starts with one. The only initially provisioned CA account is [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com). The founder identities are [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com), [packetpulse25@gmail.com](mailto:packetpulse25@gmail.com) and [packetpulse@outlook.com](mailto:packetpulse@outlook.com); they are controlled by three different people and do not automatically create three CA accounts. Additional CAs must be Approved Members who already hold Volunteer status and have completed onboarding. CA appointment/removal requires authorization by another CA, with the initial one-CA bootstrap exception for appointing the second CA. At least one CA must remain active. CA resignation is notified to the other CAs through WhatsApp or email and requires handover; a sole CA must appoint a replacement before resignation takes effect. Emergency recovery is used only when an actual issue occurs and requires two of the three founder identities to authorize independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. Email inbox access alone is insufficient; the two approvals must come from different people. All recovery activity is audited. Ordinary Admins, Volunteers and developers cannot independently authorize recovery. See <mention url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance</mention>.

- Users, accounts, approvals, roles and module permissions.
- Content and community operations, performed directly by Community Admin or by Admins within the management permissions initially delegated to them.
- Platform analytics and activity reporting.
- Feature/module availability and configuration.
- Administrative access delegation.
- Individual-record and batch data exports. Community Admin may export all available platform records and detail fields across modules and data categories without internal role/module/record-scope restrictions. HR candidate export is separately enabled only after Community Admin approves the feature for the relevant HR account/organisation, and is limited to eligible, Approved Members who meet relevant assessed/verified-skill criteria and have enabled <b>Open to recruiters</b>.

<b>RMP-06 — Resolved:</b> Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate.

Delegation is organised into five selectable permission groups: user and account management; content management; community moderation; recruitment operations; and Community Operations Centre operations. These are selection categories, not blanket grants. Community Admin specifies the exact modules, actions, data/record scope and limits for each grant. Groups may be partially granted; group membership alone implies no permissions. Once granted, Admins perform included operations without case-by-case Community Admin approval. Role/permission administration, Admin grant management, global policy/security configuration and sub-delegation remain Community Admin-only. A recruitment-operations grant does not automatically confer the HR role or access to candidate personal data. Finance, internal notes and sensitive personal/contact records in the Community Operations Centre require their own explicit inclusion. All grants and actions remain auditable, permission-controlled and traceable.

<b>RMP-10 — Resolved:</b> Community Admin may export all available platform records and detail fields across all modules and data categories without internal role/module/record-scope restrictions; exports remain auditable and authentication secrets remain excluded. HR candidate export requires explicit Community Admin approval to enable the feature for the relevant HR account/organisation and is limited to eligible, Approved Members with relevant assessed/verified skill evidence who have enabled Open to recruiters. Members have no general export permission and may download only their own assessment certificates. A Member must notify Community Admin to request account deletion; Community Admin approval is required before deletion. After execution, remove account/profile data from live systems; retain deletion-related audit and security records for 90 calendar days from the deletion timestamp, then purge. Use encrypted daily incremental/snapshot backups and weekly full backups, a rolling 90-day window, an isolated immutable copy, automated integrity checks and quarterly sample restore tests; reapply deletion records before any restore is put back into service. Only Community Admin may access retained post-deletion records or initiate restoration; automated backup/expiry jobs use restricted non-interactive service identities.

Community Admin receives a real-time, platform-wide activity view. <b>Real-time availability of qualifying activity data is a product requirement:</b> qualifying events must become available in the activity dashboard and applicable published Member-facing leaderboard in real time after their source records are successfully persisted. There is no time-based activity cutoff; all qualifying events remain eligible irrespective of age. Do not batch or defer qualifying activity visibility. Developers must measure and evidence end-to-end source-persistence-to-dashboard/leaderboard latency and provide implementation validation without weakening the real-time requirement. Activity signals focus on learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions—not logins, raw clicks, time spent or raw post volume.

For the full-scale production release, calculate a weighted overall Member score using these approved category weights: <b>Learning milestones 30%</b>, <b>Practical lab progress 40%</b>, <b>Assessment activity 25%</b>, and <b>Helpful technical contributions 5%</b>. Provide one community-wide overall leaderboard and separate experience-group leaderboards for Members classified as <b>Fresher</b> and <b>Experienced Professional</b>. The same scoring model and weights apply to all three views; experience classification determines group placement and does not itself add or subtract score.

Community Admin controls Member-facing leaderboard publication and can publish or hide it at any time. When hidden, the leaderboard is unavailable to Members; Community Admin retains the internal platform-wide activity view. When published, it is visible to signed-in PacketPulse Members and is not exposed to unauthenticated internet visitors. Normal Admins may see analytics only within explicitly delegated scope and do not inherit Community Admin's global view or leaderboard publication control.

<b>CONFIRMED — Member-facing leaderboard display (20 December 2026):</b> When the CA has published the leaderboard, show only each Member's rank, platform-configured Member display name, overall weighted score and the leaderboard data last-refreshed date/time (not a Member activity timestamp). Do not show category-level score summaries, event-level point values or details, individual learning/lab/assessment activity, source/evidence links, or private learner/profile data (including contact, compensation, employer/client or recruiter-only information). Keep category breakdowns, qualifying-event evidence and detailed analytics in the Community Admin's internal view; delegated Admin access remains limited to explicit grant scope. Do not expose the internal event-to-score mapping or imply contribution rewards, points, badges or leaderboard advantage.

Owner-approved Learning milestone event rules — 10 December 2026: count completion of a defined learning module, completion of a defined lesson milestone or checkpoint, and completion of a structured learning path. Count an event only after its completion is persisted in the platform source record linked to the Member and relevant learning item, with a server-recorded timestamp. Exclude simply opening a lesson, repeated lesson views, page refreshes and time spent. No per-event point values or score normalization are approved by this decision.

Owner-approved Practical Lab event rules — 10 December 2026: count (1) a saved lab checkpoint, (2) a validated task result, and (3) a completed practical exercise. Count only meaningful milestones successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise must have supporting evidence in the lab record. Exclude lab launches, reconnects, ordinary autosave activity and reopening an existing task. These are qualifying-event rules only; no per-event point values or score normalization have been approved.

Owner-approved Assessment event rules — 10 December 2026: count (1) a submitted assessment attempt with a recorded outcome and (2) completion of a required assessment step. Count an event only after the submission or required step is successfully recorded, with a saved outcome or completion record linked to the Member and relevant assessment. Exclude opening an assessment page, abandoned attempts and repeated client-side events. These are qualifying-event rules only; no per-event point values or score normalization have been approved.

Owner-approved Helpful Technical Contribution rule — 10 December 2026: an Approved Member may submit a resource they created or own, such as personal technical notes, lab guides or troubleshooting write-ups, and may also submit third-party material where they are authorised to share it. Encourage original Member-created material; third-party items must retain source/author attribution and include the relevant licence, permission or other authority-to-share information. Submission alone does not publish the resource and does not count as a qualifying activity event. Community Admin, or a normal Admin with an active explicit content-management grant covering the relevant resource type and review/approval/publication actions, reviews the submission. Only after approval and publication does it count as a qualifying Helpful Technical Contribution for internal RMP-11 analytics. Approved resources are visible only to signed-in Approved Members; they are not visible to public visitors or Pending Members. This follows RMP-08 content governance; a normal Admin's role alone is not sufficient.

The contribution classification is an internal analytics rule, not a user incentive. Do not tell or market Members that submitting, obtaining approval for, or publishing a resource earns points, activity credit, rewards, badges or leaderboard advantage. Member-facing copy should encourage knowledge sharing for the benefit of the community and should not expose the internal event-to-score mapping. Show ordinary submission/review/publication status and constructive review feedback, not reward messaging. The initial eligible resource-type scope is owner-approved (10 December 2026): (1) technical notes and study guides; (2) lab guides, practical exercises and troubleshooting write-ups; (3) technical tutorials and case studies; and (4) curated external technical references and documentation links. Exclude executable files, binaries and unreviewed software packages from the initial submission scope. The four eligible resource types and the seven top-level technical subject categories are approved as separate classifications; neither approval defines an upload extension/MIME-type allowlist. Supported file formats and technical handling and detailed event-record implementation remain open for developer assessment. Source/attribution/licence/permission/authority-to-share evidence is confirmed in the RMP-11 Rights-evidence policy. The Resource Library quality-review standard is owner-approved (10 December 2026) and is specified below. No per-event point values or score normalization are approved.

### Resource Library quality-review standard — RMP-11

<b>CONFIRMED — owner-approved 10 December 2026.</b> The initial Resource Library uses mandatory publication gates, six qualitative review dimensions, resource-type-specific minimum expectations and three standard review outcomes. This is a checklist and documented judgement process, not a numeric quality score or public rating system.

<b>Mandatory publication gates — all must pass</b>

1. <b>Community relevance:</b> The resource must fit PacketPulse's approved IT technical subject scope and provide a useful learning, practical or reference outcome.
2. <b>Ownership and sharing rights:</b> The submitter must have created/own the resource or be authorised to share it. Third-party material must retain source/author attribution and relevant licence, permission or other authority-to-share information. The exact source classifications, declarations and evidence requirements are confirmed in the RMP-11 Rights-evidence policy below.
3. <b>Technical integrity:</b> No materially incorrect, misleading or unsupported technical claims, commands, configuration examples or conclusions.
4. <b>Security and privacy:</b> No exposed credentials, secrets, confidential employer/client information or unauthorised personal data.
5. <b>Scope and content safety:</b> The resource must fit one of the four approved resource types and the Resource Library's approved technical subject taxonomy. Executable files, binaries and unreviewed software packages remain excluded from the initial submission scope.

<b>Six quality dimensions</b>

- <b>Technical accuracy:</b> Correct commands, configurations, terminology, explanations and technical conclusions.
- <b>Practical usefulness:</b> Helps someone learn, implement, troubleshoot or understand a real technical problem.
- <b>Completeness and context:</b> Supplies enough context and information for the stated purpose.
- <b>Reproducibility and evidence:</b> Steps, outputs, examples or references sufficiently support the claims and allow a reader to verify or follow the work where applicable.
- <b>Clarity and organisation:</b> Logical structure, readable language, useful headings, diagrams and examples.
- <b>Currency and maintainability:</b> Identifies relevant product/software versions and does not present known-outdated instructions as current.

<b>Resource-type-specific minimum expectations</b>

- <b>Technical notes and study guides:</b> Clear topic and learning objective; correct concept explanations; useful examples, diagrams or configurations where relevant; prerequisites where needed; references for externally sourced technical information.
- <b>Lab guides and practical exercises:</b> Required environment and prerequisites; clear step-by-step instructions; expected results or outputs; verification procedure; cleanup or rollback instructions where applicable.
- <b>Troubleshooting write-ups:</b> Symptoms and environment/context; diagnostic process; root cause; resolution; verification; prevention or recurrence guidance where relevant.
- <b>Technical tutorials and case studies:</b> Realistic scenario/problem; objective and constraints; technical approach; implementation or analysis; results; lessons learned.
- <b>Curated external technical references and documentation links:</b> Relevant, working source link; original author/publisher identified; attribution and applicable licence/permission or sharing authority; concise explanation of why the reference is useful. Prefer authoritative vendor, standards-body or recognised technical sources.

The rubric is applied proportionately to the resource type and intended audience. A resource is not rejected merely because its author is a beginner or its presentation is visually simple; technical value and the applicable criteria matter more than design polish.

<b>Review outcomes</b>

- <b>Approve and publish:</b> All mandatory gates pass and the resource meets the applicable minimum quality expectations.
- <b>Needs revision:</b> Deficiencies are correctable; the reviewer provides specific, actionable feedback.
- <b>Reject:</b> The resource is outside scope, materially inaccurate, unsafe, unauthorised or otherwise unsuitable for publication.

Record the reviewer, decision date, outcome, reason and relevant feedback. A published resource may be reviewed again when reported as inaccurate, outdated or unsafe. Any resulting unpublish, withdrawal or content action remains subject to RMP-08/RMP-06 authority and the active grant scope.

Only Community Admin, or a normal Admin with an active explicit content-management grant for the relevant resource type and review/approval/publication actions, may review and publish. Submission remains distinct from approval and publication. Only an approved and published resource qualifies for internal RMP-11 analytics. Member-facing messaging must continue to omit points, rewards, badges, activity credit and leaderboard advantage.

The RMP-11 source/attribution/licence/permission/authority-to-share evidence policy is confirmed below. Supported file extensions/MIME types, file-size limits and upload handling remain open pending developer recommendation.

### 9. Community Admin identity and contact

<b>RMP-04 — Resolved:</b> The identity/designation of Community Admins must be visible to everyone on the platform. Only users signed in with a verified PacketPulse account may send a message to Community Admin through PacketPulse itself, subject to anti-abuse controls. Unauthenticated public visitors cannot send in-platform messages; they may use the published official email contact:

[<b>packetpulse@outlook.com</b>](mailto:packetpulse@outlook.com)

In-platform messaging requires a signed-in, verified PacketPulse account and anti-abuse controls. Unauthenticated visitors are directed to the official email contact rather than an in-platform message form. The public contact identity must not expose private personal contact details.

### 10. Community Operations Centre

Community Admin must have an additional operational workspace for managing the internal work of the community and its team. It includes, at minimum:

- Internal team, volunteers, responsibilities and contact records.
- Internal resources and operational records.
- Content planning and scheduling.
- Sessions, mentoring, training, webinars and events.
- Finance records and operational finance management.
- Internal notes, meeting records and documentation.
- Blogs, notes and other community content operations.
- Internal tasks, ownership, deadlines and coordination.

Community Admin controls access to this workspace and may delegate selected Community Operations Centre modules, actions and records through the explicit RMP-06 grant process. Tasks, events, resources and team coordination can be selected separately. Finance, internal notes and sensitive personal/contact records remain excluded unless Community Admin explicitly includes them in the grant.

#### Finance management — RMP-12 (OPEN — partially resolved; developer review pending)

- <b>Finance ownership:</b> Community Admin has full access to the Finance area and owns finance configuration, transaction records and operational management.
- <b>Delegated dashboard viewing:</b> Community Admin may grant a named normal Admin the specific <code>finance.dashboard.view</code> permission. No Admin sees finance information by default. The grant is individually assigned, explicitly scoped and revocable by Community Admin. Dashboard viewing alone does not permit creating, editing, deleting, verifying, reconciling, refunding, exporting transactions or changing payment instructions. It does not grant access to other finance actions or records beyond the stated dashboard scope.
- <b>Platform-collected user fees:</b> Fees collected from Members for PacketPulse services must be reflected accurately in the Finance ledger, linked to the relevant Member and service/purpose, using the actual transaction amount and status. Do not create duplicate manual entries for the same platform fee.
- <b>Payment gateway and payment methods:</b> Integrate an approved payment gateway for platform-collected service fees. The gateway executes payment and settlement; PacketPulse does not hold funds or operate a wallet. Use gateway-generated payment links or traceable UPI/QR/bank payment instructions that the gateway can identify and verify. Community Admin maintains payment configuration. A static UPI ID or direct bank transfer outside the gateway cannot be assumed to be automatically verifiable; do not mark it paid unless an authorised gateway/bank integration provides confirmation. Keep unsupported direct-transfer routes disabled or separately governed until a reliable verification/reconciliation method is defined.
- <b>External transactions:</b> Community Admin may manually add and manage transactions made outside PacketPulse, including lab-session and other community/service-related income or expenses. The record must distinguish the actual transaction date/time from the time the record was entered into PacketPulse.
- <b>Minimum transaction record:</b> Internal transaction ID; transaction source (platform-collected or manually recorded external); income/expense direction; actual amount and currency; transaction date/time; recording date/time; purpose/service/event; related Member or counterparty where applicable; payment method; UPI reference/UTR or bank transaction reference where available; status; supporting receipt/invoice/proof where available; and the actor who created or changed the record.
- <b>Invoice and receipt delivery:</b> Generate or obtain an invoice/receipt for each applicable income transaction. Email the Member/payer's copy to their registered email address and send a copy to PacketPulse's official email, [<b>packetpulse@outlook.com</b>](mailto:packetpulse@outlook.com). Every income and expense invoice/document must also be sent or forwarded to the official email for central recordkeeping. For expenses, retain the supplier-issued invoice and associate it with the relevant expense record; Community Admin may upload it when received outside the platform. Store invoice number/document reference, linked transaction, recipient, sent/received timestamp and delivery status. Do not expose one Member's invoice to another Member.
- <b>Automatic payment verification:</b> For gateway-routed payments, update payment status automatically from an authenticated server-to-server gateway notification/webhook or a server-side gateway status check. Verify notification authenticity and match gateway transaction/order ID, amount, currency, Member and service before marking the transaction successful. Processing must be idempotent so duplicate notifications cannot create duplicate ledger entries or invoices. Browser redirects, client-side success messages, screenshots or Member-submitted references alone are not proof of payment. Failed, cancelled, expired, pending and refunded states must remain distinct. Gateway selection and provider-specific integration details remain to be specified.
- <b>Audit and truthfulness:</b> Record transaction creation, edits, status changes, gateway verification and access grants in the audit history; retain gateway transaction/reference IDs and verification timestamps.
- <b>Boundary:</b> Initial scope includes transaction recording, tracking and reporting, plus payment-gateway integration for platform-collected fees and automatic payment verification. The gateway performs actual payment processing/settlement; PacketPulse does not hold funds, initiate bank transfers itself or operate a wallet. External transactions made outside PacketPulse remain manually recorded by Community Admin unless a separate supported integration is approved. Arbitrary static UPI/account transfers must not be labelled automatically verified without a gateway/bank confirmation source. Budgets, reimbursement workflows, refunds/chargebacks, formal invoice numbering/tax fields and accounting/tax reporting require separate owner decisions; invoice/receipt generation and email delivery are included for applicable income transactions.

<b>RMP-12 status — OPEN (partially resolved):</b> The high-level requirements above are recorded, but payment-gateway provider selection and the remaining technical/operational decisions are deferred until reviewed with the developer. No provider, provider-specific integration architecture, cost, direct-transfer reconciliation method, invoice/tax implementation, refund/chargeback workflow, budget or reimbursement workflow is selected or approved. Developer recommendations must return to Community Admin for an explicit owner decision before implementation.

### 11. Governance, privacy and auditability

- Apply least-privilege access by role, module and sensitive data scope.
- Record who approved or changed an account, role, permission, module, JD, content item or operational record.
- Maintain auditable history for sensitive changes, deletion/deactivation, account-deletion requests/approvals and data exports. Members have no general data-export permission; they may download only their own issued assessment certificates.
- After account deletion, remove account/profile data from live systems. Retain deletion-related audit and security records for 90 calendar days from the recorded deletion timestamp, then purge. Backups use encrypted daily incremental backups/snapshots and weekly full backups, with a rolling 90-day retention window and an isolated immutable copy. Verify integrity automatically and conduct a sample restore test quarterly. Reapply approved deletion records before a restored backup is returned to service. Only Community Admin may access retained post-deletion audit, backup and security records or initiate restoration; automated backup, verification and expiry jobs use narrowly scoped non-interactive service identities.
- Community Admin may export all available platform records and detail fields without internal role/module/record-scope restrictions; exports remain auditable and securely handled. HR candidate export requires explicit Community Admin approval to enable the feature for the relevant HR account/organisation and is limited to eligible, Approved Members with relevant assessment/verified-skill evidence who enabled <b>Open to recruiters</b>. Admin exports remain limited to delegated scope.
- Keep Member self-declaration, assessment evidence, verified skill, certification, employment evidence and community contribution distinct.
- Do not claim implementation, verification, publication, fulfilment or export success without system evidence.

<b>Follow-on specification:</b> Create a complete Role × Module × Permission matrix defining who may view, create, edit, approve, publish, assign, suspend, export and administer each module and data category.

## Role × Module × Permission specification — current source

The detailed role, account-state, module, action and record/data-scope matrix is maintained in the [current Role × Module × Permission Matrix — Git](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/role-module-permission-matrix.md). That versioned specification is the canonical permission source. The [Platform Governance & Admin Permissions — Notion source index](https://app.notion.com/p/43b520a4e11381789eebf0f7209b181d) provides RMP-01/02/03/06/08/14 status and navigation. The User Flows page owns journeys and screen behavior; it no longer carries a copied permission matrix. These sources record requirements, not proof of application implementation.

<page url="https://app.notion.com/p/42b520a4e11381c69873cb1697cfdf26">
PacketPulse 2.0 — Pending RMP Developer & Internal Team Discussion Brief
</page>

<page url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">
PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance
</page>

<page url="https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381">
PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery
</page>

<page url="https://app.notion.com/p/439520a4e1138164b06ac2f254af96ed">
RMP-15 — Learning & Course Management
</page>

## Learning and course management requirements

The detailed, evolving learning and course-management requirements are maintained in [RMP-15 — Learning & Course Management](https://app.notion.com/p/439520a4e1138164b06ac2f254af96ed). RMP-15 is in progress; only explicitly confirmed decisions in that specification are approved. Proposed and selected-but-unconfirmed options remain open.

<b>Recommended critical next RMP sequence:</b> RMP-16 Practical Labs; RMP-17 Assessments and Skill Verification; RMP-18 Community Q&A and Discussions; RMP-19 Mentoring and Sessions; RMP-23 Messaging and Notifications; RMP-24 Community Operations Centre; and RMP-26 Policies, Privacy and Trust. This is a prioritisation recommendation, not approval of their detailed requirements. RMP-20, RMP-21, RMP-22 and RMP-25 remain on the roadmap but are deferred as standalone specifications. See [Critical RMP Prioritisation](https://app.notion.com/p/439520a4e1138140acd9f1f8837fce5a).

<page url="https://app.notion.com/p/439520a4e1138140acd9f1f8837fce5a">
Critical RMP Prioritisation — RMP-16 to RMP-26
</page>

<page url="https://app.notion.com/p/439520a4e1138136adb0f777fdfc05b9">
RMP-16 — Practical Labs & Lab Management
</page>

<page url="https://app.notion.com/p/439520a4e113816b8e3fe4d15a8eb5ed">
RMP-17 — Assessments, Skill Verification & Certificates
</page>

<page url="https://app.notion.com/p/439520a4e1138138964aca648df84677">
RMP-18 — Community Q&A, Discussions & Groups
</page>

<page url="https://app.notion.com/p/439520a4e11381b188f7d477f84af532">
RMP-19 — Mentoring, Sessions & Events
</page>

<page url="https://app.notion.com/p/439520a4e113812eace7c1d08f020aec">
RMP-23 — Messaging & Notification Centre
</page>

<page url="https://app.notion.com/p/439520a4e1138186be6bf74b295c3f25">
RMP-24 — Community Operations Centre Workflows
</page>

<page url="https://app.notion.com/p/439520a4e11381f4ad4ff81d9e3c37f1">
RMP-26 — Community Policies, Privacy Notices & Trust
</page>

<page url="https://app.notion.com/p/43b520a4e11381789eebf0f7209b181d">
PacketPulse 2.0 — Platform Governance & Admin Permissions (RMP-01/02/03/06/08/14)
</page>

<page url="https://app.notion.com/p/43b520a4e11381e1a33ec711cb784802">
PacketPulse 2.0 — Member Identity, Profile & Recruitment (RMP-05/07/09/13)
</page>
</content>
</page>

<parent-data-source-schema url="collection://2a8520a4-e113-804a-81a5-000b62b417c0">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
These columns are read-only, so don't set them: "Created by", "Last edited by", "Created time", "Last updated time".
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://2a8520a4-e113-804a-81a5-000b62b417c0" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Created by" TEXT,
	"Last edited by" TEXT,
	"Status" TEXT, -- one of ["Active", "Historical", "Superseded", "Archived"]
	"Created time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Last updated time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was last edited.
	"Category" TEXT, -- JSON array with zero or more of ["Proposal", "Notes", "Strategy doc", "Planning"]
	"Doc name" TEXT
)
</sqlite-table>
</parent-data-source-schema>