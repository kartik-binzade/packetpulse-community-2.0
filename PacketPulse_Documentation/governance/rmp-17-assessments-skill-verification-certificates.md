# RMP-17 — Assessments, Skill Verification & Certificates

**Status:** PARTIALLY RESOLVED — assessment and credential baseline approved 23 December 2026; skill taxonomy structure and four-level competency framework additionally approved 24 December 2026; initial skill catalogue, per-skill criteria, technical design and validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 24 December 2026  
**Scope:** Assessment design, attempts, scoring, evidence, verification, certificates, retakes, appeals and controlled reviewer access.

## 1. Purpose and product fit

Define how PacketPulse evaluates knowledge and practical capability, records reliable evidence and issues truthful completion or competency credentials. The system must preserve the distinction between a Member's self-declared skills, course completion, lab activity, assessment evidence, verified skills, certifications and employment evidence.

This specification combines existing constraints, Product Owner-confirmed policies and explicitly open recommendations. Confirmed decisions are listed in the dated approval records below; unapproved details remain OPEN. It does not approve a particular assessment engine, proctoring system, external credential standard or certificate template.

## 2. Existing constraints

- The Product Guide defines **Learn concepts → Practice → Assessment → Evidence / Badge → Career readiness**. Members may skip concept material where allowed, but cannot bypass required assessment criteria for a verified-skill claim.
- Assessment attempts and outcomes must be recorded. A badge or verified-skill label requires defined passing criteria and a supporting evidence record.
- Pending Members cannot use protected assessments. Protected access requires the relevant Member approval and permissions.
- RMP-11 assessment events are owner-approved: a submitted attempt with a recorded outcome, or completion of a required assessment step. Opening an assessment, abandoned attempts and repeated client-side events are excluded.
- RMP-15 owns course/path completion and its unresolved certificate/credential implications. RMP-16 owns lab execution and lab evidence. Completion in either module must not automatically verify a skill.
- HR may use eligible assessment outcomes for candidate filtering only under the approved recruiter-visibility and data-scope rules; HR cannot edit attempts, grades, evidence or verified-skill status.

## 3. Recommended assessment model

### 3.1 Assessment definition

Each assessment should have a stable ID, purpose, mapped skill/competency, target level, prerequisites, instructions, assessment type, version, question/task set, scoring rubric, pass criteria, allowed attempts, availability window, result disclosure, review policy and owner.

Recommended supported categories:
- knowledge checks (for example, multiple-choice or short response);
- scenario-based troubleshooting and decision tasks;
- practical tasks linked to an RMP-16 lab;
- reviewer-evaluated submissions where objective automated marking is unsuitable.

Do not treat format as proof of validity. Every assessment must map to a stated learning outcome or competency and define what the result supports.

### 3.2 Versioning and integrity

Published assessment versions should be immutable. Corrections or changed skill standards create a new version and preserve prior attempt/result records. Randomised question selection, item pools, time limits and other integrity controls may be used where the assessment design justifies them.

**Recommended default:** no blanket webcam, biometric or invasive proctoring requirement. Use proportionate integrity controls based on credential risk, threat model, privacy impact and accessibility. Any proctoring or identity-checking feature needs explicit owner approval and developer/privacy review.

### 3.3 Attempt lifecycle

Recommended states: Available → In Progress → Submitted → Auto-evaluated or Awaiting Review → Passed / Not Passed / Invalidated. Show expired, withdrawn, interrupted and technical-failure states distinctly where applicable.

Each attempt must record Member, assessment/version, start and submission times, answers or task evidence as appropriate, evaluation method, rubric version, result, reviewer (if any), and audit history. A client-side success message is not a recorded submission. Submission should be idempotent and protected against replay or duplicate grading.

### 3.4 Scoring and pass criteria

The assessment owner must define the scoring rubric and pass threshold before publication. Criteria should be outcome-based and consistent for the same assessment version. For manual or practical review, provide rubric dimensions and evidence requirements rather than an unexplained subjective pass/fail.

Do not create a universal score threshold across unrelated skills. Do not expose question banks, answer keys or protected grading metadata to unauthorised users.

### 3.5 Retakes, appeals and corrections

**Recommended default:** permit reassessment under an explicitly published per-assessment policy; define any attempt limits, waiting period, fee or support exception only after owner review. A technical failure must not be treated as a failed attempt without evidence. Members should be able to request review of an outcome, and authorised reviewers should record the reason and decision. Preserve original attempts and decisions; corrections create traceable subsequent records rather than silently overwriting history.

### 3.6 Skill verification and evidence

A verified-skill record should identify the skill, level/criteria, evidence sources, assessment/version, outcome, evaluator/system, decision timestamp, validity/review policy and visibility scope. A self-declared profile skill remains self-declared until the configured evidence criteria are met.

Assessment completion, a passing score, course completion, lab completion and a verified-skill designation are separate states. Only create a verified-skill record when the approved competency criteria are satisfied.

### 3.7 Certificates and credentials

Keep at least these concepts separate:
- course-completion certificate (evidence that a course's completion requirements were met);
- learning-path-completion certificate (evidence that path requirements were met);
- skill/competency credential (evidence against a defined competency standard);
- external certification entered by the Member (not a PacketPulse-issued award).

Preserve immutable issuance records, unique identifiers, issue date, issuer, criteria/version and supporting evidence reference. A public verification page must reveal only the minimum information needed to confirm authenticity and status. Revocation, correction, expiry and reissue must be auditable and must not rewrite the historical record.

RMP-15 certificate and reassessment boundaries are already owner-confirmed under D3B–D3D: preserve course/path completion certificates as immutable historical evidence under the original criteria; reassessment is triggered by use/claim of an affected competency credential under an updated standard, not mere possession, viewing or downloading; missing required current evidence blocks the credential-dependent claim by default with a controlled, auditable exception path. RMP-17 owns assessment/skill-verification evidence and credential status decisions within those boundaries. See the canonical RMP-15 specification; do not reopen the confirmed rules.

## 4. Permissions, privacy and recruiter use

- Members can view their own attempts, results and certificates, subject to clear state explanations.
- Assessment authors/reviewers require explicit scope and separation from unauthorised result changes.
- Mentor / Instructor status alone grants no assessment authoring, grading, override or publication permission.
- HR can only view evidence fields needed for an approved candidate-search purpose and only for Members currently Approved and opted in to Open to recruiters, within the HR grant/data scope.
- Never expose answer keys, other learners' records, private reviewer notes, personal identifiers or evidence files publicly.
- Apply RMP-10 retention/deletion and export boundaries. Certificates downloadable by Members remain limited to their own permitted records.

## 5. Recommended acceptance criteria

1. Every published assessment has a mapped outcome/skill, version and explicit pass criteria.
2. Attempts and results persist with immutable links to the assessment version and evidence.
3. Abandoned/opened attempts do not count as RMP-11 qualifying events.
4. Duplicate submissions cannot create duplicate attempts or scoring events.
5. A skill remains self-declared until the configured evidence and passing criteria are satisfied.
6. Course/lab completion alone cannot generate a verified-skill status.
7. Certificates accurately identify their type and supporting criteria.
8. Result corrections, appeals, invalidations and credential status changes are auditable.
9. HR access obeys current Member approval, consent and scoped candidate-search permissions server-side.
10. Assessment access and evidence are tested against direct-URL/API permission bypass.

## 6. Open decisions and developer assessment

OPEN: initial domain/discipline/skill catalogue and coverage; per-skill competency statements and measurable evidence criteria for each approved level; detailed item formats and item-bank security; manual-review rubric/workflow; assessment time limits and accessibility accommodations; assessment-specific scoring implementation; appeal deadlines and reviewer independence; exact certificate templates and verification-page fields; credential revocation/correction workflow; evidence storage/retention implementation; concurrency/idempotency; recruiter-facing field mapping; integration with RMP-15/16/11. The taxonomy hierarchy and four-level framework are CONFIRMED on 24 December 2026; the catalogue and each skill's criteria remain OPEN.

Developers should assess versioning, question security, attempt concurrency, scoring integrity, evidence storage, auditability, certificate verification and integration with RMP-15/16/11. No proctoring vendor, credential standard or scoring policy is selected here.

## 7. Change control

This specification contains a mixture of existing product constraints, Product Owner-confirmed decisions and recommendations. The dated Product Owner decision records identify CONFIRMED policy. Any proposal not explicitly approved remains RECOMMENDED or OPEN and must not be treated as a requirement. Technical design, implementation and independent validation are separate states; this document is not proof of implementation or credential validation.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves this assessment and credential policy baseline for PacketPulse 2.0:

1. **Assessment types:** Support knowledge checks, scenario-based troubleshooting/decision tasks, practical tasks linked to RMP-16 labs and reviewer-evaluated submissions where objective automation is unsuitable. Each assessment must map to an identified learning outcome or competency and state what its result does and does not prove.
2. **Authoring and publication:** Community Admin may act globally. A normal Admin may author, change, review or publish only where the exact active RMP-08 grant includes the RMP-17 action and record scope. Mentor / Instructor status alone grants no assessment authoring, grading, override or publication permission.
3. **Assessment-specific rules:** Every published assessment must define and disclose its own rubric, passing criteria, allowed attempts/retakes, any cooldown and result-disclosure policy before the Member begins. There is no universal score threshold or attempt limit across unrelated assessments.
4. **Submission and failure:** Persist each attempt against an immutable assessment version. Submission/evaluation must be idempotent. A verified platform/technical failure must not silently become a failed result or consume an attempt. Preserve original attempts and outcomes; corrections and invalidations create traceable subsequent records.
5. **Review and appeal:** Members may request review of an outcome. A reviewer must have explicit scope and must not receive authority to alter unrelated results or evidence. Record reason, evidence considered, reviewer and decision. Assessment time-limit policy also remains open. Detailed appeal deadlines, reviewer assignment and separation-of-duties controls remain to be specified.
6. **Integrity and proctoring:** Apply proportionate integrity safeguards appropriate to the assessment risk. No blanket webcam, biometric or invasive proctoring requirement is approved. Any individual proctoring/identity-check feature requires separate Product Owner approval and privacy/security review before use.
7. **Skill verification:** A self-declared skill remains self-declared until its defined competency criteria and supporting evidence are met. Course completion, path completion, lab completion, an assessment attempt and a verified-skill decision are distinct records. Only the approved criteria may create a verified-skill record.
8. **Credential types:** Keep course-completion certificates, learning-path-completion certificates, PacketPulse skill/competency credentials and Member-entered external certifications as distinct record types. External certifications entered by a Member are not represented as PacketPulse-issued credentials.
9. **Credential validity:** Do not impose a universal expiry on historical course/path completion certificates. A competency credential may have validity, review, expiry or renewal only where its own published competency standard justifies it. Preserve immutable historical issuance and status changes.
10. **Public verification:** A public verification view may disclose only the minimum information needed to confirm credential authenticity and current status. Do not expose private evidence, answer keys, reviewer notes, personal identifiers or another learner's records.
11. **HR visibility:** HR access remains limited to the approved evidence fields and purposes for a currently Approved Member who has enabled Open to recruiters, within the recruiter's active permission and organisation/data scope. No broader evidence disclosure is approved.
12. **Evidence and retention:** Apply RMP-10 to evidence storage, retention, exports and deletion. Members may access only their own permitted attempts/results/certificates.

**Remaining OPEN / technical work:** recommended candidate disciplines and canonical-skill catalogue beneath the seven CONFIRMED top-level learning domains; per-skill competency statements and evidence criteria; initial launch coverage; item formats and item-bank security; manual-review rubric/workflow; assessment time limits and accommodations; assessment-specific scoring implementation; appeal deadlines and reviewer independence; exact certificate/verification fields and templates; credential revocation/correction details; evidence storage and retention implementation; concurrency/idempotency; recruiter-facing field mapping; and integration with RMP-15/16/11. The taxonomy hierarchy, four-level competency framework and seven initial top-level domains are CONFIRMED; the individual skill catalogue, domain discipline breakdown and launch coverage are not yet approved. No external credential standard, proctoring vendor or universal scoring policy is approved. Claude owns technical design and implementation; Developer validation follows completed handoff.


## Product Owner decision — absolute-session-expiry warning and assessment preservation (24 December 2026)

**Status: CONFIRMED cross-RMP requirement.** RMP-17 assessments use the global RMP-09 session policy: no inactivity-based expiry and a 48-hour absolute lifetime. At 10 minutes before absolute expiry, the active session receives the single in-app warning and Notification Centre event defined by RMP-09/RMP-23.

- Where the assessment workflow supports a persisted draft/answer-save action, the warning must direct the Member to that existing action and show a saved state only after server confirmation. Do not imply that every answer is saved unless the assessment implementation confirms persistence.
- Session expiry is not an assessment submission, evaluation, pass/fail outcome or skill-verification decision. Do not auto-submit, auto-score, or create an outcome solely because the authenticated session expires.
- Preserve attempts, submitted answers/evidence and recorded outcomes that were successfully persisted before expiry. After reauthentication and fresh access/assessment eligibility checks, return the Member to the valid attempt state only where the assessment's own published rules allow it.
- Do not extend the assessment's separately published availability window, time limit, cooldown or attempt policy because of the session warning. Assessment time-limit policy remains an open RMP-17 decision and must be handled separately from the 48-hour authentication lifetime.
- The warning, dismissal, save action and reauthentication do not themselves consume an attempt or create an RMP-11 assessment activity event. Only a successfully persisted assessment submission/outcome or required assessment-step completion qualifies under the existing RMP-11 rules.

**Claude-owned technical design:** draft-answer persistence, save confirmation, recovery/rehydration of an in-progress attempt after reauthentication, races between assessment deadlines and session expiry, idempotent submission and safe route restoration. Do not invent a new assessment time-limit or retake policy. The Developer independently validates after implementation. RMP-17 remains PARTIALLY RESOLVED.


## Product Owner decision approved — 24 December 2026: skill taxonomy and competency-level framework

**Status: CONFIRMED — framework structure and competency-level model.** The initial detailed skill catalogue, per-skill competency criteria and evidence mappings remain OPEN pending Claude's proposal and Product Owner review.

### 1. Skill taxonomy structure

Use a hierarchical, extensible, technology-aware but vendor-neutral structure:

**Technical Domain → Discipline / Subject Area → Canonical Skill → Observable Competency Statements.**

- Each canonical skill must have a stable identifier, clear display name, concise scope/definition and maintained aliases/synonyms for discovery. Keep skills distinct where their observable capability or assessment criteria materially differ; do not create duplicate skill records merely for naming variants.
- Vendor, platform, product, protocol-version or tooling variants may be attached as controlled applicability metadata or mapped variants of the canonical skill. Do not make a vendor badge, product name or vendor certification an automatic substitute for PacketPulse skill verification.
- Competency statements describe observable actions/outcomes that can be assessed. Every level applicable to a skill must have explicit, skill-specific criteria and eligible evidence types before a Member can receive a verified level.
- Maintain explicit mappings, where relevant, between canonical skills and course/path learning outcomes (RMP-15), lab tasks/evidence (RMP-16), assessment versions/rubrics and skill-verification decisions (RMP-17), and relevant RMP-07 recruitment job families/designations. Mappings may be many-to-many and must not be inferred from a title alone.
- Taxonomy identifiers and historical assessment/credential references must remain traceable when definitions change, skills merge or a skill is retired. Do not silently remap old evidence or rewrite past verification decisions.

### 2. Common four-level competency framework

| Level | Name | General evidence expectation |
|---|---|---|
| L1 | **Foundation** | Explains essential concepts and terminology, recognises common components/states, interprets basic outputs and completes clearly guided foundational tasks. |
| L2 | **Working** | Performs routine, well-scoped tasks using documented methods, validates expected results and resolves common issues with limited guidance or reference material. |
| L3 | **Advanced** | Independently plans, configures, tests and troubleshoots multi-step realistic scenarios within the defined skill scope; explains decisions and relevant trade-offs. |
| L4 | **Expert** | Handles complex or ambiguous scenarios, diagnoses less familiar failure modes, designs or optimises integrated solutions, and justifies decisions against technical constraints, reliability and risk. |

The level names are common labels only. Each canonical skill must define its own observable L1–L4 criteria and evidence rubric; the same generic task or pass score must not be assumed to prove the same level across unrelated skills. Where a level is not meaningful for a specific skill, the catalogue must explain the applicable level coverage rather than fabricate a criterion.

### 3. Verification and interpretation boundaries

- Competency level is assigned per canonical skill. A Member may have different levels across different skills; do not create or display a single overall IT competency level by averaging unrelated skills.
- These L1–L4 labels describe demonstrated capability for a specific skill. They are not job seniority, years of experience, fresher/experienced Member category, role level, salary band or employment designation. They do not alter RMP-07's free-text designation or recruitment job-family rules.
- RMP-07's seven approved job families are a recruitment classification. They may be mapped to relevant skills for discovery, but they do not restrict what Members may learn or which skills may exist in the learning taxonomy. Learning may include related programming, scripting and software topics where educationally relevant; this does not expand pure software/application-development recruitment scope.
- Self-declared profile skills remain self-declared. A course/path completion, lab completion/checkpoint, attendance, assessment opening/attempt, job title, years of experience, external certification entry or AI-generated suggestion alone does not create a verified skill or level.
- A verified skill/level requires the published skill-specific competency criteria and its required supporting evidence to be satisfied through an authorised assessment/review process. A passing assessment creates a verified skill only where that assessment version explicitly maps to the skill and level and its approved rubric covers the required criteria.
- No external skill/competency framework is adopted as PacketPulse's authority by this decision. External frameworks may be evaluated as optional cross-reference/mapping sources only; adopting one, claiming equivalence or importing its credential semantics requires a separate Product Owner decision.

### 4. Remaining work and ownership

Claude must propose the initial skill catalogue and domain/discipline coverage based on PacketPulse's approved learning scope, map relevant skills to the seven RMP-07 job families without conflating recruitment and learning scope, draft observable criteria and evidence rubrics for L1–L4, identify cross-RMP mappings to courses/labs/assessments, recommend taxonomy versioning/alias/merge/retirement mechanics, and return gaps/overlaps for Product Owner review. The Product Owner approves the initial catalogue and any external-framework adoption. The Developer independently validates the implemented taxonomy, mapping, evidence and permission behaviour after Claude's handoff.

**RMP-17 remains PARTIALLY RESOLVED.** The taxonomy structure and four-level framework are CONFIRMED; initial catalogue contents, per-skill criteria, evidence standards, assessment details, credential templates and technical implementation remain OPEN. This decision does not claim implementation or validation.


## Initial PacketPulse technical skill catalogue — domain decision and recommended detail (v0.1, 24 December 2026)

<b>Status: PARTIALLY CONFIRMED.</b> The seven top-level learning domains listed in Section A are <b>CONFIRMED — Product Owner approved 24 December 2026</b> as PacketPulse's initial learning taxonomy structure. The proposed disciplines, candidate canonical skills, cross-domain capabilities, recruitment crosswalk details and launch coverage remain <b>RECOMMENDED — not approved</b>. This is not an exhaustive inventory, a launch commitment, a verified-skill list or a requirement that every candidate skill has a lab/assessment at launch.

### A. CONFIRMED initial learning domains and recommended candidate disciplines

| CONFIRMED top-level learning domain | Recommended candidate disciplines / subject areas |
|---|---|
| **1. Network Engineering & Connectivity** | Network foundations and addressing; Ethernet and switching; routing; WAN/SD-WAN; wireless networking; network services; traffic analysis and troubleshooting. |
| **2. Network Security & Secure Access** | Access-control lists and policy; firewalls; NAT/PAT; segmentation; VPN and secure connectivity; AAA/network access control; secure network-device operations. |
| **3. Systems & Compute Infrastructure** | Linux administration; Windows Server administration; directory and identity services; server operating and infrastructure services; system hardening/patching; system diagnostics and performance. |
| **4. Virtualisation, Storage & Data-Centre Operations** | Hypervisor and virtual-machine operations; virtual networking; block/file storage; SAN/NAS; backup and recovery; compute infrastructure lifecycle and data-centre technical operations. |
| **5. Cloud & Platform Infrastructure** | Cloud foundations/shared responsibility; cloud compute and storage; cloud networking; cloud identity and access; cloud security controls; cloud monitoring/logging; infrastructure-oriented container/platform operations. |
| **6. Infrastructure Automation, DevOps & SRE** | Scripting for IT operations; API-based infrastructure automation; infrastructure as code; configuration management; infrastructure delivery pipelines; observability; reliability/capacity engineering; incident diagnosis and response. |
| **7. IT Support, Endpoint & Service Operations** | Endpoint provisioning and management; desktop operating-system support; endpoint security; service desk and request fulfilment; incident/problem/change practices; remote support; IT asset and configuration management. |

These seven top-level domains are CONFIRMED as the initial PacketPulse learning taxonomy structure. They are not a copy of the RMP-07 recruitment job-family list; they are intentionally more granular in some areas (for example, Virtualisation/Storage/Data Centre) and combine technical disciplines differently from recruitment classification. The disciplines listed beside them are candidate groupings only and remain RECOMMENDED. Additional top-level domains may be proposed later through controlled taxonomy change; do not use a permanent vague 'Other' bucket.

### B. Candidate canonical skills (examples for review, not approved records)

| Domain | Candidate canonical skills |
|---|---|
| Network Engineering & Connectivity | IPv4 addressing and subnetting; IPv6 addressing and subnetting; Ethernet switching and VLANs; spanning-tree operation; link aggregation; static/default routing; OSPF; BGP fundamentals; WAN/SD-WAN operations; wireless LAN operations; DHCP/DNS/NTP service operation; packet capture and network traffic analysis. |
| Network Security & Secure Access | ACL design and verification; firewall policy administration; NAT/PAT configuration and troubleshooting; network segmentation; IPsec and remote-access VPN operation; AAA and network access control; secure network-device management and hardening. |
| Systems & Compute Infrastructure | Linux system administration; Windows Server administration; directory and identity service administration; server/service configuration; operating-system patching and hardening; system troubleshooting and performance diagnosis. |
| Virtualisation, Storage & Data-Centre Operations | Hypervisor and virtual-machine lifecycle management; virtual network configuration; block/file storage administration; SAN/NAS operations; backup, restore and recovery; data-centre compute infrastructure operations. |
| Cloud & Platform Infrastructure | Cloud foundations and shared-responsibility controls; cloud compute/storage administration; VPC/VNet network configuration; cloud IAM and policy administration; cloud security configuration; cloud logging and monitoring; container-platform infrastructure operations. |
| Infrastructure Automation, DevOps & SRE | Bash/PowerShell/Python scripting for infrastructure tasks; API-driven infrastructure automation; infrastructure-as-code practices; configuration management; CI/CD for infrastructure changes; infrastructure observability; reliability and capacity engineering; infrastructure incident diagnosis and response. |
| IT Support, Endpoint & Service Operations | Endpoint provisioning and lifecycle management; endpoint configuration/management; desktop OS troubleshooting; service-desk request fulfilment; IT incident/problem/change handling; remote end-user support; IT asset and configuration management. |

Candidate skill names must be refined to avoid duplicates and overly broad records. Language, protocol, vendor, product and version names should normally be applicability tags or variants attached to a canonical skill where the underlying competency is substantially the same. Where the required behaviours or evidence differ materially, Claude should propose separate canonical skills with a clear boundary.

### C. Reusable cross-domain capabilities — proposed

Some capabilities may be mapped across several technical domains rather than forced into one domain:

- Structured technical troubleshooting and root-cause analysis.
- Change-impact analysis, rollback planning and operational risk control.
- Technical documentation, diagrams, runbooks and handover records.
- Monitoring/alert interpretation and evidence-based escalation.
- Incident coordination, technical communication and post-incident learning.
- Security hygiene, least-privilege reasoning and safe handling of credentials/configuration.

Treat these as candidate cross-domain competency groups. Create separate canonical skill records only where scope, observable criteria and evidence can be defined independently; do not award a generic 'professionalism' or soft-skill badge through a technical assessment without a separately approved standard.

### D. Suggested RMP-07 recruitment crosswalk (many-to-many; for discovery only)

| RMP-07 recruitment family | Likely skill-domain mapping | Boundary |
|---|---|---|
| Network Engineering, Network Operations & Support | Network Engineering & Connectivity; selected IT Support/Service Operations skills | Job family remains recruitment classification; it does not determine a Member's complete learning catalogue. |
| Network Security & Security Operations | Network Security & Secure Access; relevant Network Engineering and Systems skills | Security skills may be reused across network, system and cloud contexts. |
| Systems & Infrastructure | Systems & Compute Infrastructure; Virtualisation, Storage & Data-Centre Operations | One recruitment family can map to several learning domains. |
| Cloud & Platform Infrastructure | Cloud & Platform Infrastructure; relevant Network, Systems and Automation skills | Cloud networking and operations can share canonical skills with other domains where competency is genuinely the same. |
| DevOps, Site Reliability & IT Automation | Infrastructure Automation, DevOps & SRE; selected Cloud/Platform and Systems skills | Infrastructure/platform/reliability focus; recruitment remains outside pure application feature development. |
| IT Support & Service Management | IT Support, Endpoint & Service Operations; selected Systems and Network troubleshooting skills | Support skills may be relevant to several technical job families. |
| Other Related IT Technical Operations | Map only to a specifically defined relevant skill/domain | Do not create an unrestricted catch-all verified skill or infer equivalence from a custom job title. |

### E. Catalogue inclusion and quality gates — recommended

Before a candidate skill becomes a published canonical skill, require:

1. A clear stable identity, display name, concise definition, scope and explicit exclusions.
2. Observable competency statements and skill-specific L1–L4 criteria for the levels the skill actually supports.
3. Evidence requirements and assessment methods that can reliably distinguish the claimed level; distinguish knowledge, configuration/practical performance, troubleshooting and operational judgement where relevant.
4. Explicit mappings, where applicable, to RMP-15 course/path outcomes, RMP-16 lab tasks/evidence and RMP-17 assessment versions/rubrics. A mapping alone is not evidence of proficiency.
5. Controlled aliases, vendor/platform/version applicability, related/prerequisite skills and duplicate checks.
6. A named content/technical owner, review/version history and a maintenance/retirement path.
7. A statement of what the skill verification does and does not prove, including any limitations of simulated labs or non-vendor-certified PacketPulse assessments.

Do not publish a verified level until the skill's criteria and supporting assessment/review process are approved and available. A course, lab, attendance record, self-declaration, external certificate or AI-generated suggestion alone is insufficient.

### F. Claude assessment and Product Owner review

Claude should review this draft against the approved PacketPulse learning scope, RMP-07 recruitment boundaries, RMP-15 outcomes, RMP-16 P1/P2/P3 technical feasibility and RMP-17 evidence rules. Return: (a) additions/removals/merges with reasons; (b) canonical-skill boundaries and suggested identifiers; (c) per-skill L1–L4 criteria and valid evidence sources for the proposed initial subset; (d) a crosswalk to course/lab/assessment content; and (e) a realistic initial catalogue coverage proposal, clearly separating launch coverage from later extensions. The Developer independently validates implementation after handoff.

**Owner decision required:** the seven top-level learning domains are CONFIRMED. Candidate discipline breakdowns, canonical skill names, cross-domain capabilities, inclusion gates and launch coverage remain RECOMMENDED pending Claude's refinement and separate Product Owner approval. Do not create Member-facing verified-skill claims from this draft.


## Product Owner decision approved — 24 December 2026: seven initial learning domains

**Status: CONFIRMED.** The Product Owner approved the following seven top-level domains, exactly as drafted, as the initial structure of PacketPulse's learning skill taxonomy:

1. **Network Engineering & Connectivity**
2. **Network Security & Secure Access**
3. **Systems & Compute Infrastructure**
4. **Virtualisation, Storage & Data-Centre Operations**
5. **Cloud & Platform Infrastructure**
6. **Infrastructure Automation, DevOps & SRE**
7. **IT Support, Endpoint & Service Operations**

These are learning taxonomy domains, not RMP-07 recruitment job families. They do not restrict the topics Members may learn; related programming, scripting and software topics may be included where educationally relevant without expanding recruitment to pure software/application-development vacancies.

**Approval boundary:** This decision confirms only the seven top-level domain names and their use as the initial taxonomy structure. It does not approve every discipline listed under a domain, the candidate canonical skill names, a complete skill inventory, per-skill L1–L4 criteria, evidence thresholds, or launch coverage. Those remain RECOMMENDED/OPEN. Claude must refine those details under the seven confirmed domains and return the detailed initial catalogue and proposed release coverage to the Product Owner for approval. The four competency levels and the domain→discipline→canonical skill→observable competency hierarchy remain as previously confirmed.

RMP-17 remains PARTIALLY RESOLVED. No implementation or validation is claimed.
