# PacketPulse 2.0 — Product Guide

**Owner:** Product Owner  
**Status:** Living canonical product specification  
**Reviewed:** 2026-12-21

## Product identity

PacketPulse 2.0 is an IT skills-development, technical knowledge-sharing and career platform focused on network engineering and related IT disciplines: network security; systems and infrastructure; cloud and platform infrastructure; DevOps, SRE and IT automation; IT support and service management; and related IT technical operations. Members use it for structured courses, learning paths and technical resources; hands-on labs; assessments and skill evidence; a searchable technical Q&A forum with questions, answers, comments, helpful votes, accepted answers and topic-based discovery; articles and events; mentoring, professional profiles and connections; and governed IT career opportunities. WhatsApp groups remain external community communication channels; PacketPulse does not provide equivalent native group management or automatic message synchronization under current scope. RMP-07 recruitment scope is separate: recruitment is limited to the seven approved IT job families, excludes pure software/application-development roles and includes infrastructure-focused DevOps/SRE. This recruitment restriction does not create a blanket exclusion of software topics from learning or knowledge-sharing.

**Tagline:** Connect, Learn & Grow Together.

**Core loop:** Learn → Practice → Prove → Verify → Connect → Get hired → Grow.

**Release direction — CONFIRMED:** PacketPulse is being planned for one full-scale production release, not an MVP, pilot or phased/partial public release. Internal development may proceed iteratively, but the target release scope remains complete and production-ready.

PacketPulse is not simply a recruitment portal or discussion forum: its value comes from connecting structured learning, hands-on practice, skill evidence, technical knowledge exchange, professional development and IT career opportunities.

## Value by audience

- **Learners and engineers:** build practical capability and present evidence rather than relying only on unverified resume claims.
- **Recruiters and employers:** discover relevant candidates with reviewable, permissioned evidence.
- **Members and knowledge contributors:** share technically useful knowledge, resolve questions, mentor and build professional relationships.
- **Platform operations:** manage quality, safety, scoped duties, permissions and traceable review.

The primary Member audience includes CCNA/CCNP learners; Freshers and early-career NOC, Network Support, SD-WAN and network engineers; and working engineers in firewall, cloud, security, automation and troubleshooting. Other participants include knowledge contributors, designated Mentors/Instructors, Volunteers with scoped community duties, authorised platform operators and IT recruiters/employers. This is a product audience statement, not proof of market validation.

## Product principles

1. Features should support the capability-growth loop.
2. Evidence precedes verified labels.
3. Automation must be governed, explainable, policy-versioned, appealable and reversible.
4. Trust, privacy and consent belong in the flow, not in afterthoughts.
5. Shared identity, skills, permissions and reusable system contracts should remain coherent.
6. Accessibility, clarity and emotional consideration are product quality; avoid manipulative engagement.
7. Reward helpful knowledge contribution, not raw activity.
8. Keep internal automation invisible to ordinary users: show normal product outcomes and necessary actions, not the background mechanisms that produced them.

The shared automation and workflow-governance specification is maintained in [RMP-27 — Automation & Workflow Governance](../governance/rmp-27-automation-workflow-governance.md). **RMP-27 is PARTIALLY RESOLVED:** the Product Owner approved the cross-module governance baseline on 21 December 2026 and the delivery/UX rules on 22 December 2026. Claude owns the complete technical design and implementation; the Developer independently reviews and validates the completed work at the end. Remaining module-specific policy decisions stay OPEN and return to the Product Owner. Ordinary users see seamless product outcomes, not internal automation mechanics. This approval does not prove implementation. Module-specific RMPs remain authoritative for their own business rules and approval boundaries.

## Evidence and trust vocabulary

Keep these concepts distinct:

- Self-declared skill
- Assessment evidence
- Verified skill
- Institute-delivered courses and training
- Official vendor / professional certifications
- Employment evidence
- Community contribution and reputation

A skill is not verified merely because it appears on a profile. A badge, score, readiness indicator, recruiter-facing claim or completion state requires a real supporting record, defined criteria and appropriate audience permissions.

Do not promise placement, recruiter readiness, match certainty, security guarantees, live/synced status or AI certainty without substantiation.

## Community knowledge network

Community knowledge is organised primarily through a structured technical Q&A forum: Members raise questions, submit answers, comment, cast positive Helpful votes and identify accepted answers. Forum discovery uses the seven confirmed RMP-17 learning domains, approved skill tags when available, technology/vendor/platform/version metadata, status filters and search. Case studies, articles, events and mentoring remain separate community capabilities. WhatsApp groups remain external; native in-product social-group creation, discovery, membership and group chat are outside current scope. A useful taxonomy connects forum contributions to learning resources, practice scenarios, assessments and skills.

Technical content should identify its audience and outcome, use reliable documentation or reproducible labs, review commands/terminology/security, carry appropriate level and topic tags, and be maintained or archived as technology changes.

### Resource Library subject taxonomy

**Owner-approved — 10 December 2026:** The initial Resource Library uses these top-level technical subject categories:

1. Network Engineering, Operations & Support
2. Network Security & Security Operations
3. Systems & Infrastructure
4. Cloud & Platform Infrastructure
5. DevOps, SRE & IT Automation
6. IT Support & Service Management
7. Other Related IT Technical Operations

This taxonomy classifies the technical subject of a resource. It is separate from the approved resource types (what kind of resource it is) and does not change the RMP-07 IT recruitment job-family taxonomy. The Resource Library quality-review standard and source/rights-evidence policy are owner-approved under RMP-11; supported upload formats and constraints await developer recommendation.


### Content ownership and delegated content management

**RMP-08 — Resolved (revised):** Admins may own and manage content only within the content scope and actions explicitly delegated by Community Admin. Community Admin is the global content owner and may create, edit, publish, unpublish, archive, withdraw or remove platform content directly, without approval from anyone. Community Admin may initially delegate selected content-management actions to up to 10 normal Admins. Each grant defines the content/module/record scope and permitted actions, including managed content types such as Courses, Learning Resources and Blogs. A grant may allow these types and actions separately. Once granted, the Admin may perform those operations without case-by-case Community Admin approval. The grant is revocable and auditable; the Admin remains a normal Admin and gains no global authority.

For managed community content assets—including Courses, Learning Resources and Blogs—only Community Admin or a normal Admin with the relevant explicit, active grant may create or publish the content. Members, HR users, Mentors / Instructors, Volunteers / Moderators and other contributors may submit content or change requests where their role permits, but contribution permissions do not grant content-management or publication authority. Ordinary Q&A, discussions and community participation remain governed by their separate permissions. An Admin without the relevant content grant must refer the action to Community Admin or request a separate grant. Content actions and versions remain auditable; the audit record is traceability, not approval.

**RMP-16 Practical Labs — Admin-only shared authoring/import:** Importing lab packages, adding or changing shared labs, topologies, logical devices, device profiles, CLI catalogues, tasks, validation cases, visual assets and publication state is restricted to Community Admin or a normal Admin with the exact active RMP-08 module/action/lab-or-asset scope. Admin role alone does not grant these actions. Members may only interact with published labs inside their own attempts; those changes must remain isolated to their own session/checkpoint and must never modify shared lab definitions. HR, Mentors / Instructors and Volunteers receive no lab-authoring/import rights through their respective roles. Every shared-lab mutation must be server-authorized, scoped, versioned and audited.

**RMP-16 external lab import — CONFIRMED product boundary:** External lab import is conversion-only. PacketPulse may parse supported topology metadata and supported configuration into its own logical topology and normalized device state; it must not run source emulators, virtual appliances, vendor OS images or external lab infrastructure. EVE-NG is the first proposed source for conversion. Exact ZIP/XML/configuration compatibility, supported versions, parser coverage and resource limits remain subject to developer validation. Packet Tracer native-file parsing remains gated by written Cisco approval and legal review.

**RMP-14 — Resolved (revised):** Community Admin is the highest authority and never needs anyone's approval. Community Admin may initially delegate selected user-management, content-management and operational actions to up to 10 normal Admins. The initial grant is the authorisation; Admins execute included operations without case-by-case Community Admin approval. Their authority remains limited to the active grant.

**RMP-06 — Resolved:** Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate. No more than 10 normal Admin appointments may be active at one time. Five selectable permission groups are available—user and account management, content management, community moderation, recruitment operations, and Community Operations Centre operations—but these are categories, not blanket grants. Each grant specifies the exact modules, actions, data/record scope and limits. Admin grant management, role/permission administration and global policy/security configuration remain Community Admin-only.

Example subject taxonomy: networking fundamentals; WAN/routing/VPN/SD-WAN; security/firewall/policy/NAT; platforms such as Cisco, PAN-OS, FortiGate and Linux; operations such as troubleshooting, packet capture, monitoring, documentation and change management. These are examples of scope, not a frozen taxonomy.

## Opportunity and recruitment content

A shared vacancy should verify its source/employer and application route, and state role, skills, experience, location, work mode, employment type and deadline where known. Cite the source, remove unnecessary personal data, close stale listings and never imply placement guarantees.

Do not publish CVs, screenshots, DOB, employer information or other personal information without appropriate permission and a product-supported reason. HR/recruiter email addresses and phone/mobile/WhatsApp details included in a JD are not public: show them only to Approved Members under the resolved RMP-13 access rule.

## Product governance

Owner approval remains required for product scope, core workflows, privacy, permissions, security policy and consequential user-facing behavior. Routine UI/UX and implementation refinements may be delegated within the Laws and documented constraints.

A prototype or design review means “reviewed for disposition,” not production, legal, security, provider or deployment approval.

## Measurement

Prefer useful return, maintained resources, learning/practice completion, questions resolved, verified opportunities and meaningful connections. Do not optimize raw activity contests or attention metrics without evidence of user benefit.

## Historical items that must not be treated as current

Prior dated cost, schedule, server/licence, visual identity, palette and prototype statements are historical unless re-verified and explicitly re-adopted. The 28 November v8.0 export is a dated baseline. The 29 November Laws instruction supersedes prior visual lock/finalization language.


## Owner-confirmed scope additions — 2 December 2026

**Status:** Owner-confirmed product requirements. Detailed role/module permissions, field-level access, acceptance criteria and implementation design remain to be specified. This section records scope; it is not evidence that the capabilities are implemented.

### 1. Platform roles and role assignment

PacketPulse supports these user roles and responsibilities:

- **Community Member:** uses learning, practice, assessments, professional profile, community and career features according to approval and permissions.
- **HR / Recruiter:** manages IT-domain job descriptions and uses authorised candidate discovery and recruitment workflows.
- **Mentor / Instructor:** one combined role that supports assigned Members through mentoring, technical guidance and instruction. It is not available as an initial registration choice. More than two years of relevant professional experience is the normal guideline for a Member-initiated request; the Community Admin may proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows, without applying the two-year guideline as a hard restriction. The CA makes the final appointment decision and assigns explicit learner/session scope. It does not confer content ownership.
- **Volunteer:** supports assigned community operations and performs moderation only through individually assigned actions in explicitly assigned community spaces. Only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated; this applies to both Member-initiated requests and CA nominations. The flexible request form requires Areas Where I Can Help and Motivation and Proposed Contribution; previous community-support experience, preferred spaces/activities, moderation experience, availability, languages and notes are optional. Existing approved Member-profile and resume information is reused rather than duplicated. Community Admin makes the final appointment decision. Required onboarding and confidentiality acknowledgement, orientation and explicit action/community-space grants must be completed before moderation permissions activate. There is no separate Moderator role. Full requirements are in [RMP-03 — Volunteer & Community Admin Governance](../governance/rmp-03-volunteer-community-admin-governance.md).
- **Admin:** performs selected user-management, content-management, moderation, recruitment-operations and Community Operations Centre responsibilities only when Community Admin has explicitly granted the relevant module, action and data/record scope. Only an Approved Member may request or be nominated for Admin appointment. The minimal Member request form requires Requested Responsibility Group(s) and a short Reason / Proposed Contribution; a CA nomination records the same information internally. Both routes remain pending until CA action and grant no access by themselves. The CA alone approves/rejects and creates the exact scoped grant. A selected group is not a blanket permission. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or change permissions, cannot sub-delegate and do not become Community Admin.
- **Community Admin / SuperAdmin:** holds the highest platform-governance authority and is the global owner of users, content, permissions and operations. Community Admin can act directly without anyone's approval and alone creates, scopes, changes and revokes Admin permission grants. Community Admin may initially delegate selected management responsibilities to at most 10 normal Admins.

**RMP-02 — Resolved:** One account may hold multiple roles simultaneously while retaining one account and one Member identity; duplicate accounts are not required for additional responsibilities. Each additional role must be requested or explicitly assigned and approved by Community Admin through a separate grant. The process records the requested role, role-specific eligibility/organisation details, purpose, module/action permissions, record/data scope, approver, decision time and any review/expiry condition. A pending or rejected request does not change existing active permissions. After approval, only the approved grant becomes active; permissions are calculated from the set of active explicit grants, without automatically widening data scope, and privacy rules or explicit denials take precedence. Role addition, scope change, rejection and revocation are audit logged. Fresher and Experienced Professional are Member profile categories, not independent RBAC roles.

HR, Admin, Mentor / Instructor and Volunteer role grants require explicit Community Admin approval and scope assignment. **HR application fields — owner-approved 6 December 2026:** the separate HR request form requires Organisation / Employer Name, Organisation Website, Applicant's Designation, Relationship to Organisation and Authority to Recruit, IT Recruitment Scope, and Job Family and Designation. Organisation LinkedIn URL, Supporting Verification Document and Additional Verification Notes are optional. Common identity/contact/LinkedIn information remains part of the shared registration flow and must not be duplicated. The detailed HR form workflow and field contract are maintained in [Users, Screens & Page Flows](user-flows.md). Mentor and Instructor are one combined role; there is no separate Instructor or Instructor / Content Owner role. Mentor / Instructor is not offered during initial registration: public registration creates a Member account only. More than two years of relevant professional experience is the normal guideline for a Member-initiated Mentor / Instructor request; the role becomes active only after Community Admin approval and assignment of an explicit learner/session scope. The request uses the approved Member profile and a flexible form. Community Admin may also proactively designate any Member whose profile has successfully completed review and approval and whom the CA personally knows; this route is not restricted by the two-year guideline. The CA makes the final appointment decision. Volunteer eligibility and governance are resolved under RMP-03: only Approved Members with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated, whether Member-initiated or CA-nominated; onboarding is mandatory before moderation permissions; the CA assigns individual actions and spaces; Volunteers may hide/restore content and lock/unlock discussions only where granted; cross-Volunteer moderation reversals require prior CA approval; permanent deletion and Member-account sanctions are not Volunteer permissions; reviews occur after 15 days and every 90 days thereafter with automatic reminders; resignation is notified to the CA through WhatsApp or email; and the CA controls suspension/revocation. See [the complete RMP-03 governance specification](../governance/rmp-03-volunteer-community-admin-governance.md).

### 2. Approval and module-access policy

- Public `/join` registration creates a Member account only; it does not offer HR or Mentor / Instructor as initial roles. Member onboarding has two stages: initial account registration (name, email, primary phone, LinkedIn Profile URL, password and confirmation, with separate email/phone OTP checks) followed by required professional profile completion. The field labels, stable identifiers, conditional fields, validation and login/recovery requirements are defined only in [RMP-09 — Registration, Profile, Login & Account Recovery](../governance/rmp-09-registration-profile-authentication.md).
- HR applicants use a separate isolated URL that is not linked or directly exposed on the public website. The application is visible to Community Admin, who can review it, forward it for internal review where needed, and approve or reject the HR profile and scoped HR role grant. HR access remains pending until approval.
- A newly registered Member must complete the required Member profile and submit it for Community Admin approval before receiving full protected-module access. This is an intentional admission safeguard to protect community quality by screening spam accounts and applications that do not appear aligned with the engineering-community purpose. Community Admin may delegate the specific Member-approval action to a trusted Admin through an explicit, scoped, revocable and auditable `member.approve` grant; general Admin status does not include this authority, and delegated Admins cannot sub-delegate it.
- While approval is pending, the Member may access only content explicitly published as public: public blogs, public technical notes and public resources.
- Pending Members cannot use protected Member modules, including community participation, practice, assessments, recruitment-facing features or other restricted modules.
- Public-content access does not constitute account approval or grant any protected permission.
- Once approved, the Member receives the applicable Member modules, subject to role permissions and platform/module availability.
- HR users and Admin users must be approved by Community Admin before receiving their respective modules. HR approval includes the relevant user/organisation details and an explicit module-access assignment.
- Rejected, suspended, deactivated and information-required states must be handled distinctly, with appropriate explanation and recovery or review paths.

This policy supersedes any earlier broad assumption that skippable onboarding should itself grant community access while approval is pending. Personalisation steps may remain skippable where appropriate, but required profile information and approval cannot be bypassed to access protected modules.

### 3. Member profile and skill evidence

The standard Member profile is completed in Stage 2 of the two-stage RMP-09 flow. The required fields are Professional Category (Fresher or Experienced Professional), Total Professional Experience, Education and Qualifications, Technical Skills, Areas of Interest and Current Location. Experienced Professionals must also provide their current or most recent designation and organization; a temporary gap between jobs does not change the category. Work Preferences, Courses & Institute Training, and Official Professional Certifications are optional repeatable sections. Internships and projects are not separate structured Stage 2 fields; Members may describe them in the mandatory Resume/CV. Resume/CV upload is mandatory for Member Stage 2 profile submission; resume parsing remains optional and requires Member review/correction. LinkedIn Profile URL remains mandatory for both categories and is collected during Stage 1. The [RMP-09 specification](../governance/rmp-09-registration-profile-authentication.md) remains the field-level source of truth.

Email/password login is required. Non-Community-Admin accounts may recover a password using OTP sent to their registered verified email or phone. Community Admin recovery is governed separately by RMP-03. The complete field-level contract is [RMP-09 — Registration, Profile, Login & Account Recovery](../governance/rmp-09-registration-profile-authentication.md); do not duplicate field definitions here.

Claimed skills must remain self-declared until supported by the relevant assessment or other approved evidence. Assessment attempts and results must be recorded. A skill badge or verified-skill status may be awarded only when the defined passing criteria are met and a supporting evidence record exists. Resume contents, contact details, location and other personal information must be disclosed to recruiters only through approved, permissioned and consent-aware workflows.

### 4. Learning, practice and assessment journey

The learning pathway is:

**Learn concepts → Practice → Assessment → Evidence / Badge → Career readiness.**

A beginner must learn the relevant concepts before entering the associated practice path. A Member who already knows the subject may skip the concept-learning material and proceed to practice. Skipping learning content does not bypass required assessment criteria for a badge or verified-skill claim. Passing criteria, assessment integrity, retakes and badge validity must be defined per assessment.

### 5. IT-only recruitment scope

**RMP-07 — Resolved: Flexible IT role-family taxonomy**

HR / Recruiter users may create and publish job descriptions only for IT technical and operations roles aligned with PacketPulse audiences. The recruitment taxonomy uses broad, extendable job families rather than a closed list of exact designations:

- **Network Engineering, Network Operations and Support:** NOC, routing/switching, WAN, SD-WAN and network support.
- **Network Security and Security Operations:** firewall, VPN, access control and security operations.
- **Systems and Infrastructure:** Windows/Linux administration, servers, virtualization, storage and data-centre operations.
- **Cloud and Platform Infrastructure:** cloud operations and cloud networking.
- **DevOps, Site Reliability and IT Automation:** infrastructure automation, configuration management, monitoring and platform operations.
- **IT Support and Service Management:** help desk, desktop, endpoint, field support and IT service operations.
- **Other Related IT Technical Operations:** a flexible category for relevant technical/operations roles not yet represented by a named family.

The structured family supports discovery and filtering, but the exact role/designation remains flexible and may be entered as a custom title. Optional specialization and seniority/level fields allow distinctions such as **Network Engineer L1**, **Network Engineer L2**, **Senior Network Engineer** or **Firewall Engineer L3**. An otherwise in-scope IT vacancy must not be rejected only because its exact designation is absent from a predefined list. The taxonomy can expand as relevant IT operations roles emerge.

Pure software/application-development vacancies remain outside the intended recruitment scope. DevOps, SRE, infrastructure engineering and automation roles remain eligible when their primary duties concern infrastructure, platforms, reliability or IT operations rather than application/software feature development.

### 6. Job-description creation and lifecycle

- HR may enter a raw/pasted job description. PacketPulse should automatically structure and format it into standard JD fields.
- Automated extraction must not invent missing details. HR must review, correct and confirm the structured JD before publication.
- Structured JD fields should capture a primary IT job family for consistent discovery/filtering, the exact role/designation title (free text), and optional specialization and seniority/level (for example L1/L2, Senior or Lead), alongside responsibilities, required/preferred skills, technology/vendor, experience range, location, work mode, employment type and requirement deadline where applicable.
- HR may prepare and manage its organisation's JD records within the HR grant. HR submits JD content publication, modification and removal to Community Admin unless the same account separately holds an explicit Admin content-management grant for that JD scope. Community Admin may act directly or delegate the relevant JD content actions to an Admin; once delegated, the Admin performs those operations without case-by-case Community Admin approval. Shared links must resolve to the canonical JD page on PacketPulse; the external post is a discovery route, not a separate application/data source.
- **RMP-13 — Resolved: Published JD visibility and contact privacy.** Published JD pages are publicly readable through the canonical PacketPulse URL. Unauthenticated visitors and Pending Members see a public-safe version with HR/recruiter email addresses and phone/mobile/WhatsApp contact details redacted. Only Approved Members can view those contact details and apply to the vacancy. HR must review and confirm the structured JD before publication; PacketPulse must not publish raw pasted JD text directly. Contact details must be removed from the public representation and protected by server-side access checks, not merely hidden visually. Preserve the approved contact details in the authorised JD record so they are available to Approved Members.
- HR may update separate operational vacancy metadata: status, fulfilment state and deadline. HR may pause, fulfil, close, cancel or allow a vacancy to expire within its approved recruitment scope. These operational lifecycle updates do not change JD content or publish/unpublish/remove the JD.
- When a similar opening returns, HR may reopen or republish it with modified requirements. Preserve the previous JD version and its history; do not silently overwrite the historical requirement.

### 7. Recruiter candidate discovery

**RMP-05 — Partially resolved: Recruiter-Ready Profile**

To reduce repeated screening questions, each Member can maintain one structured Recruiter-Ready Profile and enter common hiring details once. The Member controls discoverability through a single **Open to recruiters** setting. When enabled, approved HR / Recruiter users with the relevant candidate-search permission can view the standard hiring information below. This is not a public profile and is not visible to other Members through recruiter visibility.

**Owner-confirmed eligibility and consent rules — 7 December 2026:** Only a Member whose account/profile state is currently **Approved** may enable **Open to recruiters**. Pending Members cannot enable it or appear in recruiter discovery. When a Member loses Approved status for any reason, including suspension, the system must automatically reset the saved **Open to recruiters** setting to **OFF** and suppress recruiter discovery and direct profile access. If Approved status is later restored, the setting must remain **OFF**; the previous opt-in must not reactivate, and the Member must explicitly enable it again. Enforce the status and consent rules server-side for both search results and direct profile access.

The profile supports:

- **Professional identity:** name, LinkedIn profile, resume/CV, current or most recent designation and employer.
- **Experience and employment:** total and relevant experience, employment history and role responsibilities.
- **Skills and qualifications:** technical skills, technologies/platforms, education and certifications, with assessment outcomes and verified skills clearly distinguished from self-declared claims.
- **Compensation:** current or last CTC, fixed/variable split where provided, and expected CTC or range.
- **Availability:** notice period, whether notice is being served, last working day and earliest joining/availability date.
- **Location and work preferences:** current city/region, preferred locations, relocation preference, remote/hybrid/onsite preference, preferred role and employment type.
- **Contact:** candidate email and primary mobile/WhatsApp number.

**Owner-approved recruiter-visible scope — 7 December 2026:** When the Member's account/profile status is currently **Approved** and the Member has enabled **Open to recruiters**, authorised HR / Recruiter users who also hold the relevant approved candidate-search permission and organisation/data scope may view **all professional details across every field group listed above**, not just the professional-identity fields. The single profile-level opt-in covers these routine professional details; separate field-by-field consent prompts are not required. Members may leave fields blank, update their details or turn recruiter visibility off. Exact residential address, date of birth, government identity numbers/documents and alternate personal contacts are excluded from the standard recruiter profile and are not disclosed by default.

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

**RMP-03 Community Admin governance — Resolved:** PacketPulse has a maximum of five active Community Admins and starts with one. The first and only initially provisioned CA account is `kartikbinzade@gmail.com`. The configured founder identities are `kartikbinzade@gmail.com`, `packetpulse25@gmail.com` and `packetpulse@outlook.com`; they are controlled by three different people and do not automatically create three CA accounts. An additional CA must be an Approved Member who is already an onboarded Volunteer. CA appointment/removal requires authorization by another CA, with the agreed initial single-CA bootstrap exception for appointing the second CA. At least one CA must remain active; resignation requires WhatsApp/email notice to the other CAs and an orderly handover. Emergency recovery is used only when an issue occurs and requires two of the three founder identities to authorize independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. Email inbox access alone is insufficient; each authorization must come from a different person. Recovery activity is audited and cannot be independently authorized by ordinary Admins, Volunteers or developers. See [RMP-03 governance](../governance/rmp-03-volunteer-community-admin-governance.md).

- Users, accounts, approvals, roles and module permissions.
- Content and community operations.
- Platform analytics and activity reporting.
- Feature/module availability and configuration.
- Administrative access delegation.
- Individual-record and batch data exports. Community Admin may export all available platform records and detail fields across modules and data categories without internal role/module/record-scope restrictions. HR candidate export is a separately approved feature limited to eligible, Approved Members who meet relevant skill-evidence criteria and have enabled Open to recruiters.

**RMP-06 — Resolved:** Community Admin alone creates, issues, changes, scopes, renews and revokes Admin permission grants. No more than 10 normal Admin appointments may be active at one time. Normal Admins cannot grant or revoke permissions, change their own grants or another Admin's grants, or sub-delegate.

Delegation is organised into five selectable permission groups: user and account management; content management; community moderation; recruitment operations; and Community Operations Centre operations. These are selection categories, not blanket grants. Community Admin specifies the exact modules, actions, data/record scope and limits for each grant. Groups may be partially granted; group membership alone implies no permissions. Once granted, Admins perform included operations without case-by-case Community Admin approval. Role/permission administration, Admin grant management, global policy/security configuration and sub-delegation remain Community Admin-only. A recruitment-operations grant does not automatically confer the HR role or access to candidate personal data. Finance, internal notes and sensitive personal/contact records in the Community Operations Centre require their own explicit inclusion. All grants and actions remain auditable, permission-controlled and traceable.

Community Admin receives a real-time, platform-wide activity view. **Real-time availability of qualifying activity data is a product requirement:** qualifying events must become available in the activity dashboard and applicable published Member-facing leaderboard in real time after their source records are successfully persisted. There is no time-based activity cutoff; all qualifying events remain eligible irrespective of age. Do not batch or defer qualifying activity visibility. Developers must measure and evidence end-to-end source-persistence-to-dashboard/leaderboard latency and provide implementation validation without weakening the real-time requirement. Activity signals focus on learning milestones, practical lab progress/completion, assessment activity and helpful technical contributions—not logins, raw clicks, time spent or raw post volume.

For the full-scale production release, calculate a weighted overall Member score using these approved category weights: **Learning milestones 30%**, **Practical lab progress 40%**, **Assessment activity 25%**, and **Helpful technical contributions 5%**. Provide one community-wide overall leaderboard and separate experience-group leaderboards for Members classified as **Fresher** and **Experienced Professional**. The same scoring model and weights apply to all three views; experience classification determines group placement and does not itself add or subtract score.

Community Admin controls Member-facing leaderboard publication and can publish or hide it at any time. When hidden, the leaderboard is unavailable to Members; Community Admin retains the internal platform-wide activity view. When published, it is visible to signed-in PacketPulse Members and is not exposed to unauthenticated internet visitors. Normal Admins may see analytics only within explicitly delegated scope and do not inherit Community Admin's global view or leaderboard publication control.

**CONFIRMED — Member-facing leaderboard display (20 December 2026):** When the CA has published the leaderboard, show only each Member's rank, platform-configured Member display name, overall weighted score and the leaderboard data last-refreshed date/time (not a Member activity timestamp). Do not show category-level score summaries, event-level point values or details, individual learning/lab/assessment activity, source/evidence links, or private learner/profile data (including contact, compensation, employer/client or recruiter-only information). Keep category breakdowns, qualifying-event evidence and detailed analytics in the Community Admin's internal view; delegated Admin access remains limited to explicit grant scope. Do not expose the internal event-to-score mapping or imply contribution rewards, points, badges or leaderboard advantage.

Owner-approved Learning milestone event rules — 10 December 2026: count completion of a defined learning module, completion of a defined lesson milestone or checkpoint, and completion of a structured learning path. Count an event only after its completion is persisted in the platform source record linked to the Member and relevant learning item, with a server-recorded timestamp. Exclude simply opening a lesson, repeated lesson views, page refreshes and time spent. These are qualifying-event rules only; no per-event point values or normalization have been approved.

Owner-approved Practical Lab event rules — 10 December 2026: count (1) a saved lab checkpoint, (2) a validated task result, and (3) a completed practical exercise. Count only meaningful milestones successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise must have supporting evidence in the lab record. Exclude lab launches, reconnects, ordinary autosave activity and reopening an existing task. These are qualifying-event rules only; no per-event point values or score normalization have been approved.

Owner-approved Assessment event rules — 10 December 2026: count (1) a submitted assessment attempt with a recorded outcome and (2) completion of a required assessment step. Count an event only after the submission or required step is successfully recorded, with a saved outcome or completion record linked to the Member and relevant assessment. Exclude opening an assessment page, abandoned attempts and repeated client-side events. These are qualifying-event rules only; no per-event point values or score normalization have been approved.

Owner-approved Helpful Technical Contribution rule — 10 December 2026: an Approved Member may submit a resource they created or own, such as personal technical notes, lab guides or troubleshooting write-ups, and may also submit third-party material where they are authorised to share it. Encourage original Member-created material; third-party items must retain source/author attribution and include the relevant licence, permission or other authority-to-share information. Submission alone does not publish the resource and does not count as a qualifying activity event. Community Admin, or a normal Admin with an active explicit content-management grant covering the relevant resource type and review/approval/publication actions, reviews the submission. Only after approval and publication does it count as a qualifying Helpful Technical Contribution for internal RMP-11 analytics. Approved resources are visible only to signed-in Approved Members; they are not visible to public visitors or Pending Members. This follows RMP-08 content governance; a normal Admin's role alone is not sufficient.

The contribution classification is an internal analytics rule, not a user incentive. Do not tell or market Members that submitting, obtaining approval for, or publishing a resource earns points, activity credit, rewards, badges or leaderboard advantage. Member-facing copy should encourage knowledge sharing for the benefit of the community and should not expose the internal event-to-score mapping. Show ordinary submission/review/publication status and constructive review feedback, not reward messaging. The initial eligible resource-type scope is owner-approved (10 December 2026): (1) technical notes and study guides; (2) lab guides, practical exercises and troubleshooting write-ups; (3) technical tutorials and case studies; and (4) curated external technical references and documentation links. Exclude executable files, binaries and unreviewed software packages from the initial submission scope. The four eligible resource types and the seven top-level technical subject categories are approved as separate classifications; neither approval defines an upload extension/MIME-type allowlist. Supported file formats and technical handling and detailed event-record implementation remain open for developer assessment. Source/attribution/licence/permission/authority-to-share evidence is confirmed in the RMP-11 Rights-evidence policy below. The Resource Library quality-review standard is owner-approved (10 December 2026) and is specified below. No per-event point values or score normalization are approved.

### Resource Library quality-review standard — RMP-11

**CONFIRMED — owner-approved 10 December 2026.** The initial Resource Library uses mandatory publication gates, six qualitative review dimensions, resource-type-specific minimum expectations and three standard review outcomes. This is a checklist and documented judgement process, not a numeric quality score or public rating system.

**Mandatory publication gates — all must pass**

1. **Community relevance:** The resource must fit PacketPulse's approved IT technical subject scope and provide a useful learning, practical or reference outcome.
2. **Ownership and sharing rights:** The submitter must have created/own the resource or be authorised to share it. Third-party material must retain source/author attribution and relevant licence, permission or other authority-to-share information. The exact source classifications, declarations and evidence requirements are confirmed in the RMP-11 Rights-evidence policy below.
3. **Technical integrity:** No materially incorrect, misleading or unsupported technical claims, commands, configuration examples or conclusions.
4. **Security and privacy:** No exposed credentials, secrets, confidential employer/client information or unauthorised personal data.
5. **Scope and content safety:** The resource must fit one of the four approved resource types and the Resource Library's approved technical subject taxonomy. Executable files, binaries and unreviewed software packages remain excluded from the initial submission scope.

**Six quality dimensions**

- **Technical accuracy:** Correct commands, configurations, terminology, explanations and technical conclusions.
- **Practical usefulness:** Helps someone learn, implement, troubleshoot or understand a real technical problem.
- **Completeness and context:** Supplies enough context and information for the stated purpose.
- **Reproducibility and evidence:** Steps, outputs, examples or references sufficiently support the claims and allow a reader to verify or follow the work where applicable.
- **Clarity and organisation:** Logical structure, readable language, useful headings, diagrams and examples.
- **Currency and maintainability:** Identifies relevant product/software versions and does not present known-outdated instructions as current.

**Resource-type-specific minimum expectations**

- **Technical notes and study guides:** Clear topic and learning objective; correct concept explanations; useful examples, diagrams or configurations where relevant; prerequisites where needed; references for externally sourced technical information.
- **Lab guides and practical exercises:** Required environment and prerequisites; clear step-by-step instructions; expected results or outputs; verification procedure; cleanup or rollback instructions where applicable.
- **Troubleshooting write-ups:** Symptoms and environment/context; diagnostic process; root cause; resolution; verification; prevention or recurrence guidance where relevant.
- **Technical tutorials and case studies:** Realistic scenario/problem; objective and constraints; technical approach; implementation or analysis; results; lessons learned.
- **Curated external technical references and documentation links:** Relevant, working source link; original author/publisher identified; attribution and applicable licence/permission or sharing authority; concise explanation of why the reference is useful. Prefer authoritative vendor, standards-body or recognised technical sources.

The rubric is applied proportionately to the resource type and intended audience. A resource is not rejected merely because its author is a beginner or its presentation is visually simple; technical value and the applicable criteria matter more than design polish.

**Review outcomes**

- **Approve and publish:** All mandatory gates pass and the resource meets the applicable minimum quality expectations.
- **Needs revision:** Deficiencies are correctable; the reviewer provides specific, actionable feedback.
- **Reject:** The resource is outside scope, materially inaccurate, unsafe, unauthorised or otherwise unsuitable for publication.

Record the reviewer, decision date, outcome, reason and relevant feedback. A published resource may be reviewed again when reported as inaccurate, outdated or unsafe. Any resulting unpublish, withdrawal or content action remains subject to RMP-08/RMP-06 authority and the active grant scope.

Only Community Admin, or a normal Admin with an active explicit content-management grant for the relevant resource type and review/approval/publication actions, may review and publish. Submission remains distinct from approval and publication. Only an approved and published resource qualifies for internal RMP-11 analytics. Member-facing messaging must continue to omit points, rewards, badges, activity credit and leaderboard advantage.

The RMP-11 source/attribution/licence/permission/authority-to-share evidence policy is confirmed below. Supported file extensions/MIME types, file-size limits and upload handling remain open pending developer recommendation.

### Rights-evidence policy — RMP-11

**CONFIRMED — owner-approved 10 December 2026.** Every Resource Library submission must declare its source classification and the submitter's authority to share it. The evidence required is proportionate to the source:

1. **Original — self-created:** The submitter declares that they created the resource or own the relevant rights, are authorised to submit it, and have not included undisclosed employer/client-owned or third-party material. This declaration is the normal initial evidence for an ordinary original submission; additional evidence may be requested where ownership is unclear or challenged.
2. **Original — collaborative:** Identify the contributors/authors and record that the submitter is authorised to share the complete work on behalf of the relevant contributors or rights holders. The reviewer may request confirmation from other rights holders where authority is unclear.
3. **Employer/client-created:** Identify the organisation or rights holder and provide written permission or other appropriate evidence of authority. The evidence must cover hosting and display to signed-in Approved Members and disclose applicable restrictions. Authorship or employment alone is not proof of redistribution authority.
4. **Third-party licensed:** Record the original author/publisher, canonical source URL, licence name/version and licence URL, required attribution statement, and relevant restrictions. The reviewer checks that the licence permits the intended PacketPulse hosting and Approved-Member display.
5. **Third-party permission or public domain:** For permission-based sharing, record the rights holder, material covered, permission evidence, whether hosting/display and any modification are permitted, restrictions and any expiry. For a public-domain claim, identify the basis/source supporting that status so the reviewer can assess it; public availability alone is not proof of public-domain status.
6. **Link-only external reference:** This is the preferred default for curated external documentation and references. Record the title, author/publisher, canonical URL, access date or version where available, and a short explanation of usefulness. Linking to the source does not authorise copying, uploading, adapting or redistributing the linked material.

**Limited permission to operate PacketPulse:** As a condition of submission, the Member grants PacketPulse a limited, non-exclusive permission, only to the extent the Member has authority to grant it, to store/host, reproduce for platform operation and backups, technically process/format, and display the authorised resource to signed-in Approved Members. PacketPulse's service providers may process it only as needed to operate the service. This does not transfer ownership and does not authorise public distribution, commercial resale, advertising use or AI-model training. Third-party material may be submitted only where the rights basis permits the required PacketPulse operations and audience.

Rights declarations and permission documents are private evidence available only to Community Admin and appropriately delegated reviewers. Published resources show the attribution required by the applicable rights basis, not private permission documents or unnecessary personal information. A Member declaration is evidence of the Member's assertion, not independent verification. Unclear rights, missing evidence or an unresolved rights-holder complaint must keep the resource unpublished or trigger re-review; unauthorised sharing is rejected. Record the source classification, declaration, attribution/source details, applicable licence or permission reference, evidence location, reviewer, decision, date and reason against the relevant resource/version. Apply RMP-08/RMP-06 authority to review and publication actions, and RMP-10 retention/deletion controls to stored evidence.

Final Member-facing legal wording must be reviewed before it is used as binding submission terms. This policy does not approve a file-extension/MIME allowlist, file-size limit or upload handling; those remain subject to developer recommendation.

### 9. Community Admin identity and contact

**RMP-04 — Resolved:** The identity/designation of Community Admins must be visible to everyone on the platform. Only users signed in with a verified PacketPulse account may send a message to Community Admin through PacketPulse itself, subject to anti-abuse controls. Unauthenticated public visitors cannot send in-platform messages; they may use the published official email contact:

**packetpulse@outlook.com**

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

- **Finance ownership:** Community Admin has full access to the Finance area and owns finance configuration, transaction records and operational management.
- **Delegated dashboard viewing:** Community Admin may grant a named normal Admin the specific read-only `finance.dashboard.view` permission. No Admin sees finance information by default. The grant is individually assigned, explicitly scoped and revocable by Community Admin. Dashboard viewing alone does not permit creating, editing, deleting, verifying, reconciling, refunding, exporting transactions or changing payment instructions. It does not grant access to other finance actions or records beyond the stated dashboard scope.
- **Platform-collected user fees:** Fees collected from Members for PacketPulse services must be reflected accurately in the Finance ledger, linked to the relevant Member and service/purpose, using the actual transaction amount and status. Do not create duplicate manual entries for the same platform fee.
- **Payment gateway and payment methods:** Integrate an approved payment gateway for platform-collected service fees. The gateway executes the payment and settlement; PacketPulse does not hold funds or operate a wallet. Use gateway-generated payment links or traceable UPI/QR/bank payment instructions that the gateway can identify and verify. Community Admin maintains the payment configuration. A static UPI ID or direct bank transfer outside the gateway cannot be assumed to be automatically verifiable; do not mark it as paid unless an authorised gateway/bank integration provides confirmation. Keep any unsupported direct-transfer route disabled or separately governed until a reliable verification/reconciliation method is defined.
- **External transactions:** Community Admin may manually add and manage transactions made outside PacketPulse, including lab-session and other community/service-related income or expenses. The record must distinguish the actual transaction date/time from the time the record was entered into PacketPulse.
- **Minimum transaction record:** Internal transaction ID; transaction source (platform-collected or manually recorded external); income/expense direction; actual amount and currency; transaction date/time; recording date/time; purpose/service/event; related Member or counterparty where applicable; payment method; UPI reference/UTR or bank transaction reference where available; status; supporting receipt/invoice/proof where available; and the actor who created or changed the record.
- **Invoice and receipt delivery:** Generate or obtain an invoice/receipt for each applicable income transaction. Email the Member/payer's copy to their registered email address and send a copy to PacketPulse's official email, **packetpulse@outlook.com**. Every income and expense invoice/document must also be sent or forwarded to the official email for central recordkeeping. For expenses, retain the supplier-issued invoice and associate it with the relevant expense record; Community Admin may upload it when received outside the platform. Store invoice number/document reference, linked transaction, recipient, sent/received timestamp and delivery status. Do not expose one Member's invoice to another Member.
- **Automatic payment verification:** For gateway-routed payments, update payment status automatically from an authenticated server-to-server gateway notification/webhook or a server-side gateway status check. Verify the notification's authenticity and match the gateway transaction/order ID, amount, currency, Member and service before marking the transaction successful. Processing must be idempotent so duplicate notifications cannot create duplicate ledger entries or invoices. Browser redirects, client-side success messages, screenshots or Member-submitted references alone are not proof of payment. Failed, cancelled, expired, pending and refunded states must remain distinct. Gateway selection and provider-specific integration details remain to be specified.
- **Audit and truthfulness:** Record creation, edits, status changes and access grants are auditable; retain gateway transaction/reference IDs and verification timestamps.
- **Boundary:** Initial scope includes transaction recording, tracking and reporting, plus integration with a payment gateway for platform-collected fees and automated payment verification. The gateway performs the actual payment processing/settlement; PacketPulse does not hold funds, initiate bank transfers itself or operate a wallet. External transactions made outside PacketPulse remain manually recorded by Community Admin unless a separate supported integration is approved. Arbitrary static UPI/account transfers must not be labelled automatically verified without a gateway/bank confirmation source. Budgets, reimbursement workflows, refunds/chargebacks, formal invoice numbering/tax fields and accounting/tax reporting require separate owner decisions; invoice/receipt generation and email delivery are included for applicable income transactions.

**RMP-12 status — OPEN (partially resolved):** The high-level requirements above are recorded, but the payment gateway provider and remaining technical/operational decisions are deferred until reviewed with the developer. No provider, provider-specific integration architecture, cost, direct-transfer reconciliation method, invoice/tax implementation, refund/chargeback workflow, budget or reimbursement workflow is selected or approved. Developer recommendations must return to Community Admin for an explicit owner decision before implementation.

### 11. Governance, privacy and auditability

- Apply least-privilege access by role, module and sensitive data scope.
- Record who approved or changed an account, role, permission, module, JD, content item or operational record.
- Maintain auditable history for sensitive changes, deletion/deactivation, account-deletion requests/approvals and data exports.
- Members have no general data-export permission; they may download only their own issued assessment certificates.
- A Member must notify Community Admin to request account deletion; explicit Community Admin approval is required before deletion. After execution, remove account/profile data from live systems; retain deletion-related audit and security records for 90 calendar days from the recorded deletion timestamp, then purge. Use encrypted daily incremental/snapshot backups and weekly full backups, a rolling 90-day retention window, at least one isolated immutable copy, automatic integrity checks and quarterly sample restore tests. Reapply approved deletion records before any restored backup returns to service. Only Community Admin may access retained post-deletion audit, backup and security records or initiate restoration; automated backup/verification/expiry jobs use narrowly scoped non-interactive service identities.
- Community Admin may export all available platform records and detail fields without internal role/module/record-scope restrictions; keep exports auditable and securely handled. HR candidate export requires explicit Community Admin approval to enable the feature for the relevant HR account/organisation and is limited to eligible, Approved Members with relevant assessment/verified-skill evidence who enabled Open to recruiters. Admin exports remain limited to delegated scope. Members have no general export permission and may download only their own assessment certificates.
- Keep Member self-declaration, assessment evidence, verified skill, certification, employment evidence and community contribution distinct.
- Do not claim implementation, verification, publication, fulfilment or export success without system evidence.

**Detailed permission specification:** See [Role × Module × Permission Matrix](../governance/role-module-permission-matrix.md). Open decisions in that matrix remain unresolved until explicitly confirmed.

## Learning and course management requirements

The detailed, evolving learning and course-management requirements are maintained in [RMP-15 — Learning & Course Management](../governance/rmp-15-learning-course-management.md). RMP-15 is in progress; only explicitly confirmed decisions in that specification are approved. Proposed and selected-but-unconfirmed options remain open.


## Cross-cutting automation and workflow governance

[RMP-27 — Automation & Workflow Governance](../governance/rmp-27-automation-workflow-governance.md) defines the shared automation and workflow-governance foundation for PacketPulse. The Product Owner confirmed the cross-module governance baseline on 21 December 2026 and delivery ownership plus seamless automation UX on 22 December 2026. **RMP-27 is PARTIALLY RESOLVED:** Claude owns the complete technical design and implementation; the Developer independently reviews and validates the completed implementation at the end. Existing module RMPs remain authoritative for domain rules, permissions, privacy and human approvals.

RMP-27 Section 6 now records the recommended automation patterns, module opportunity register and internal engineering sequence. These module-level opportunities remain **RECOMMENDED / OPEN** wherever the exact domain rule, exception or authority has not already been confirmed. The register is not blanket approval to activate every workflow and does not prove implementation. Ordinary users see truthful product outcomes and necessary actions, not internal automation mechanics. The recommended engineering sequence is an internal delivery approach, not an MVP/pilot or a reduction of the complete production-release scope.

## Critical next RMP sequence — recommended 17 December 2026

**Priority recommendation, not a new owner-approved scope decision.** The confirmed release direction remains one full-scale production release. The criticality assessment selects the next requirements workstreams; it does not reduce or cancel other confirmed product scope.

The recommended critical sequence is:
- [RMP-16 — Practical Labs & Lab Management](../governance/rmp-16-practical-labs-lab-management.md)
- [RMP-17 — Assessments, Skill Verification & Certificates](../governance/rmp-17-assessments-skill-verification-certificates.md)
- [RMP-18 — Technical Q&A Forum](../governance/rmp-18-community-qa-discussions-groups.md)
- [RMP-19 — Mentoring, Sessions & Events](../governance/rmp-19-mentoring-sessions-events.md)
- [RMP-23 — Messaging & Notification Centre](../governance/rmp-23-messaging-notification-centre.md)
- [RMP-24 — Community Operations Centre Workflows](../governance/rmp-24-community-operations-centre-workflows.md)
- [RMP-26 — Community Policies, Privacy Notices & Trust](../governance/rmp-26-community-policies-privacy-trust.md)

RMP-20, RMP-21, RMP-22 and RMP-25 remain on the roadmap but are deferred as standalone specifications: RMP-20 depends on RMP-12 finance/developer decisions; RMP-21 should follow the core progress/evidence records in RMP-15/16/17 and preserve RMP-11; RMP-22 defers cross-platform recommendations while retaining module-level search/filtering; and RMP-25 should extend existing public/protected routes and boundaries in this guide and Users, Screens & Page Flows rather than duplicate them.

The detailed prioritisation rationale and cross-RMP constraints are in [Critical RMP Prioritisation](../governance/critical-rmp-prioritisation.md). All seven new specifications are recommended drafts. Their proposed requirements remain OPEN until explicitly approved; developer feasibility and implementation validation remain separate.


## Owner-confirmed community scope change — 24 December 2026: forum-first model

**CONFIRMED:** PacketPulse's in-product community discussion capability is a structured technical Q&A forum, not a native WhatsApp-style group platform. The earlier same-day approval of three native group membership modes (discoverable/open join, discoverable/approval required, invite-only) is SUPERSEDED for current product scope and retained only in RMP-18 as historical decision context.

The forum supports questions, answers, comments, positive-only Helpful votes, question-owner accepted answers, and forum-local search/filter/sort. The seven confirmed RMP-17 learning domains form the initial top-level technical categories. Detailed skill tags become available only after their RMP-17 catalogue is approved. Public/private access, Approved-Member participation, moderation, privacy, no Member-to-Member DMs, no arbitrary attachments and no unreviewed external previews remain governed by RMP-18 and the existing governance specifications.

WhatsApp groups remain external community channels. No WhatsApp integration, import, message synchronization, native group directory, group membership workflow or group chat is approved. Vote, comment, question lifecycle, moderation and search implementation details remain subject to the RMP-18 specification and technical validation.
