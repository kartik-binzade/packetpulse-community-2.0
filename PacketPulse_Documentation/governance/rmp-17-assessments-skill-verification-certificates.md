# RMP-17 — Assessments, Skill Verification & Certificates

**Status:** PARTIALLY RESOLVED — assessment/credential baseline, taxonomy hierarchy, four-level competency framework and seven initial learning domains approved by 24 December 2026; candidate disciplines/skills, per-skill criteria, technical design and validation remain open  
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

OPEN: detailed discipline and canonical-skill catalogue beneath the seven CONFIRMED initial learning domains; per-skill competency statements and measurable evidence criteria for each applicable level; proposed initial-release catalogue coverage; detailed item formats and item-bank security; manual-review rubric/workflow; assessment time limits and accessibility accommodations; assessment-specific scoring implementation; appeal deadlines and reviewer independence; exact certificate templates and verification-page fields; credential revocation/correction workflow; evidence storage/retention implementation; concurrency/idempotency; recruiter-facing field mapping; integration with RMP-15/16/11. The taxonomy hierarchy, four-level framework and seven initial learning domains are CONFIRMED on 24 December 2026; candidate disciplines, canonical skills, detailed criteria and release coverage remain RECOMMENDED/OPEN.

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

The Developer owns the technical review of the RECOMMENDED v0.2 skill catalogue before detailed catalogue approval. Review the 52 candidate canonical skills and proposed 22-skill core subset for scope clarity, duplication/overlap, feasibility, proposed IDs/lifecycle, skill-specific L1–L4 criteria, valid evidence routes, assessment/rubric mappings and RMP-07/RMP-15/RMP-16/RMP-11 boundaries. Return a written findings/recommendations report directly to the Product Owner, clearly separating verified facts, technical risks, suggested changes and unanswered questions. The Developer may recommend additions/removals/merges and a complete production-release coverage proposal, but must not approve the catalogue or change the seven confirmed domains or other Product Owner decisions. The Product Owner decides the detailed canonical skills, criteria and release coverage. After the Product Owner approves the required scope, Claude retains architecture/design and implementation ownership. The Developer then independently validates the completed implementation and evidence after handoff.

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

The Developer reviews the v0.1 draft against the approved PacketPulse learning scope, RMP-07 recruitment boundaries, RMP-15 outcomes, RMP-16 P1/P2/P3 technical feasibility and RMP-17 evidence rules. The Developer reports additions/removals/merges with reasons, canonical-skill boundaries, proposed identifiers, valid L1–L4 evidence routes, cross-RMP mappings and production-release coverage recommendations directly to the Product Owner. This is a technical review only: it does not approve changes to confirmed policy or the catalogue. The Product Owner decides what becomes confirmed. The Developer independently validates implementation after Claude's handoff.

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


## RECOMMENDED skill catalogue refinement — v0.2 (24 December 2026)

**Status: RECOMMENDED — not approved as the canonical production skill inventory or launch coverage.** The seven top-level learning domains and the four competency-level names are already CONFIRMED. This v0.2 refines candidate canonical skills, identifies a proposed core assessment-ready subset and gives example skill-specific criteria. It is a Product Owner review draft and a technical refinement input for Claude; it does not create Member-facing verified skills, guarantee that every skill is supported by an RMP-16 lab, or reduce the complete production-release scope.

### 1. Canonical skill identity and lifecycle — recommended

- Use a stable ID pattern `PP.<DOMAIN>.<DISCIPLINE>.<NNN>` (examples: `PP.NET.ADDR.001`, `PP.SEC.ACL.001`, `PP.SYS.LINUX.001`). The exact code registry and final IDs require Claude's duplicate/overlap review and Product Owner approval.
- A canonical skill record should include: stable ID; display name; concise definition; inclusion/exclusion boundary; domain and discipline; aliases/synonyms; vendor/platform/version applicability tags; supported competency levels; versioned observable criteria; accepted evidence types; prerequisite/related-skill links; linked course outcomes, lab tasks and assessment versions; owner/reviewer; lifecycle state and audit history.
- IDs must be immutable after approval. A rename changes the display name/alias, not the ID. A materially different competency may require a new skill ID/version; merged or retired IDs remain reserved and traceable and must never be silently reused.
- Keep vendor, product, platform, CLI dialect and version as applicability metadata where the underlying competency is the same. Create distinct canonical skills only when observable performance/evidence materially differs.
- Recommended lifecycle: Proposed → Owner Approved → Published → Deprecated/Retired. Do not expose Proposed skills as verified-skill options. Version competency criteria; historical verification must remain linked to the exact skill-criteria and assessment versions used.

### 2. Recommended candidate canonical-skill register

The register contains **52 candidate canonical skills** grouped under the seven CONFIRMED domains. Scope statements are boundary descriptions, not complete competency rubrics. These 52 entries are proposed taxonomy records only; they are not an approved production inventory or verified-skill catalogue. `Core` means recommended for detailed initial content/evidence mapping; `Extended` means a candidate catalogue item for broader coverage. Neither label is an approved release commitment.

#### Domain 1 — Network Engineering & Connectivity

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.NET.ADDR.001` | IPv4 Addressing & Subnetting | Address planning, masks/prefixes, subnetting, host/gateway allocation and validation. | Core |
| `PP.NET.ADDR.002` | IPv6 Addressing Fundamentals | IPv6 notation, prefixing, address types and foundational subnet planning; no claim of RMP-16 P1 IPv6 lab support. | Extended |
| `PP.NET.SW.001` | Ethernet Switching & VLANs | Access/trunk concepts, VLAN membership, SVI/inter-VLAN concepts and logical verification within supported profiles. | Core |
| `PP.NET.ROUTE.001` | Static & Default Routing | Route selection, static/default route configuration and deterministic path troubleshooting. | Core |
| `PP.NET.ROUTE.002` | OSPF Single-Area Operations | Area 0 fundamentals, neighbour eligibility/state, cost and route selection only within supported logical-model scope. | Core |
| `PP.NET.ROUTE.003` | BGP Fundamentals | BGP concepts, peer relationships, path attributes and basic policy reasoning; advanced production routing is not implied. | Extended |
| `PP.NET.SVC.001` | Core Network Services | DHCP, DNS and NTP roles, basic configuration/diagnosis and service dependencies. | Core |
| `PP.NET.WAN.001` | WAN & SD-WAN Operations | WAN connectivity concepts, edge topology, path policy and operational fault isolation. | Extended |
| `PP.NET.WLAN.001` | Wireless LAN Operations | WLAN components, SSID/security concepts, channel/interference fundamentals and troubleshooting. | Extended |
| `PP.NET.OBS.001` | Network Traffic & Packet Analysis | Capture interpretation, protocol flow and traffic diagnosis; RMP-16 P1 does not currently include packet capture. | Extended |

#### Domain 2 — Network Security & Secure Access

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.SEC.ACL.001` | Network ACL Design & Verification | Ordered allow/deny policy, direction, matching, implicit deny and rule verification. | Core |
| `PP.SEC.FW.001` | Firewall Policy Administration | Zones, rule intent, object/service matching, rule ordering and policy verification. | Core |
| `PP.SEC.NAT.001` | NAT/PAT Configuration & Troubleshooting | Source NAT/PAT concepts, translation scope and logical verification; advanced DNAT is not implied. | Core |
| `PP.SEC.SEG.001` | Network Segmentation | Trust zones, VLAN/subnet boundaries, permitted flows and segmentation validation. | Extended |
| `PP.SEC.VPN.001` | VPN & IPsec Operations | Remote/site-to-site VPN concepts, peer/phase parameters, routing and common fault diagnosis. | Extended |
| `PP.SEC.AAA.001` | AAA & Network Access Control | Authentication, authorisation, accounting, identity integration and access-policy outcomes. | Extended |
| `PP.SEC.HARD.001` | Secure Network-Device Administration | Management-plane access, secure protocols, credential hygiene, least privilege and hardening checks. | Extended |

#### Domain 3 — Systems & Compute Infrastructure

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.SYS.LINUX.001` | Linux System Administration | Users/groups, permissions, packages, services, processes, logs, storage and routine operations. | Core |
| `PP.SYS.WINDOWS.001` | Windows Server Administration | Server roles, services, local administration, storage, updates and operational diagnostics. | Core |
| `PP.SYS.IDENTITY.001` | Directory & Identity Services | Directory concepts, users/groups, authentication, policy and identity lifecycle; no assumption of a specific product. | Extended |
| `PP.SYS.SERVICE.001` | Infrastructure Service Operations | Service configuration, dependency awareness, availability checks and routine recovery. | Extended |
| `PP.SYS.HARD.001` | Operating-System Patching & Hardening | Patch planning, baseline configuration, vulnerability remediation and change/rollback considerations. | Extended |
| `PP.SYS.DIAG.001` | System Troubleshooting & Performance Diagnosis | CPU, memory, storage, process and service symptoms; evidence-led diagnosis and resolution. | Core |

#### Domain 4 — Virtualisation, Storage & Data-Centre Operations

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.VDC.VM.001` | Hypervisor & Virtual-Machine Lifecycle | VM resource sizing, provisioning, snapshots/checkpoints, lifecycle and operational safety. | Core |
| `PP.VDC.VNET.001` | Virtual Networking | Virtual switches, port groups, virtual interfaces, segmentation and connectivity troubleshooting. | Core |
| `PP.VDC.STOR.001` | Block & File Storage Administration | Volume/share concepts, capacity, access, performance and basic storage operations. | Extended |
| `PP.VDC.SAN.001` | SAN/NAS Operations | Storage fabric/protocol concepts, presentation/mapping, multipathing and operational monitoring. | Extended |
| `PP.VDC.BACKUP.001` | Backup, Restore & Recovery | Backup scope, schedules, retention concepts, restore validation and recovery objectives. | Core |
| `PP.VDC.DC.001` | Data-Centre Compute Operations | Rack/asset/power/cooling awareness, compute capacity, hardware lifecycle and operational procedures. | Extended |

#### Domain 5 — Cloud & Platform Infrastructure

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.CLD.FOUND.001` | Cloud Foundations & Shared Responsibility | Service/deployment models, tenancy, shared-responsibility boundaries, regions/zones and core architecture. | Core |
| `PP.CLD.COMPUTE.001` | Cloud Compute & Storage Administration | Instance/workload lifecycle, storage choices, availability and cost/security considerations. | Extended |
| `PP.CLD.NET.001` | Cloud Network Configuration | VPC/VNet, subnets, routes, security boundaries and connectivity patterns. | Core |
| `PP.CLD.IAM.001` | Cloud Identity & Access Management | Principals, roles/policies, least privilege, federation concepts and access troubleshooting. | Core |
| `PP.CLD.SEC.001` | Cloud Security Configuration | Baseline controls, encryption choices, exposure reduction and security posture checks. | Extended |
| `PP.CLD.OBS.001` | Cloud Logging & Monitoring | Logs, metrics, alerts, diagnostic correlation and service-health interpretation. | Extended |
| `PP.CLD.CONT.001` | Container-Platform Infrastructure Operations | Image/workload concepts, orchestration primitives, networking, storage and platform health; not application feature development. | Extended |

#### Domain 6 — Infrastructure Automation, DevOps & SRE

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.AUT.SCRIPT.001` | IT Operations Scripting | Safe Bash/PowerShell/Python scripting for repeatable infrastructure/operations tasks; not a general application-development credential. | Core |
| `PP.AUT.API.001` | API-Driven Infrastructure Automation | Authentication-safe API use, structured data, pagination, error handling and idempotent operations. | Core |
| `PP.AUT.IAC.001` | Infrastructure as Code | Declarative infrastructure definitions, state, plan/review, drift and controlled changes. | Core |
| `PP.AUT.CONFIG.001` | Configuration Management | Desired state, inventories, reusable configuration, idempotency and drift remediation. | Extended |
| `PP.AUT.CICD.001` | Infrastructure Delivery Pipelines | Pipeline stages, approvals, test gates, secrets handling and deployment/rollback controls for infrastructure. | Extended |
| `PP.AUT.OBS.001` | Infrastructure Observability | Metrics, logs, traces, alert quality, service indicators and diagnostic correlation. | Extended |
| `PP.SRE.REL.001` | Reliability & Capacity Engineering | Availability/reliability objectives, capacity, resilience, failure domains and service-level reasoning. | Extended |
| `PP.SRE.INC.001` | Infrastructure Incident Diagnosis & Response | Triage, severity, evidence collection, escalation, mitigation, recovery and post-incident learning. | Extended |

#### Domain 7 — IT Support, Endpoint & Service Operations

| Proposed ID | Candidate canonical skill | Scope boundary | Coverage recommendation |
|---|---|---|---|
| `PP.ITS.ENDPOINT.001` | Endpoint Provisioning & Lifecycle | Device onboarding, configuration, handover, refresh, return and secure decommissioning. | Core |
| `PP.ITS.MGMT.001` | Endpoint Configuration & Management | Policy/profile deployment, inventory, compliance state and managed configuration. | Extended |
| `PP.ITS.OS.001` | Desktop Operating-System Troubleshooting | Common desktop OS, connectivity, profile, update, driver and application-support diagnostics. | Core |
| `PP.ITS.SEC.001` | Endpoint Security Operations | Endpoint protection state, encryption, update hygiene, alert triage and containment coordination. | Extended |
| `PP.ITS.SD.001` | Service Desk & Request Fulfilment | Ticket intake, categorisation, prioritisation, diagnosis, resolution notes and closure quality. | Core |
| `PP.ITS.INC.001` | IT Incident, Problem & Change Handling | Incident/problem/change distinction, impact/risk, communication, approval and record quality. | Extended |
| `PP.ITS.REMOTE.001` | Remote End-User Support | Secure remote assistance, user communication, consent, diagnosis and session closure. | Extended |
| `PP.ITS.ASSET.001` | IT Asset & Configuration Management | Asset lifecycle, inventory accuracy, configuration items and relationship/ownership records. | Extended |

### 3. Recommended core assessment-ready subset for detailed design

The following 22 candidate skills are recommended as the first subset for Claude's detailed criteria/evidence design because they cover each confirmed domain and map to common infrastructure learning outcomes. `Core` is a prioritisation recommendation for catalogue/content design, not an approved launch commitment and not a statement that a particular lab, simulator, cloud account or live infrastructure environment exists.

| Domain | Proposed core skill IDs |
|---|---|
| Network Engineering & Connectivity | `PP.NET.ADDR.001`, `PP.NET.SW.001`, `PP.NET.ROUTE.001`, `PP.NET.ROUTE.002` |
| Network Security & Secure Access | `PP.SEC.ACL.001`, `PP.SEC.FW.001`, `PP.SEC.NAT.001` |
| Systems & Compute Infrastructure | `PP.SYS.LINUX.001`, `PP.SYS.WINDOWS.001`, `PP.SYS.DIAG.001` |
| Virtualisation, Storage & Data-Centre Operations | `PP.VDC.VM.001`, `PP.VDC.VNET.001`, `PP.VDC.BACKUP.001` |
| Cloud & Platform Infrastructure | `PP.CLD.FOUND.001`, `PP.CLD.NET.001`, `PP.CLD.IAM.001` |
| Infrastructure Automation, DevOps & SRE | `PP.AUT.SCRIPT.001`, `PP.AUT.API.001`, `PP.AUT.IAC.001` |
| IT Support, Endpoint & Service Operations | `PP.ITS.ENDPOINT.001`, `PP.ITS.OS.001`, `PP.ITS.SD.001` |

### 4. Competency criteria design — recommended method and anchor examples

Every canonical skill must define observable criteria at the levels it supports. Do not assume that every skill must have all four levels, or that one assessment format/evidence source proves every level. The same pass threshold must not be reused across unrelated skills.

**Common evidence progression (guidance only):**

- **L1 Foundation:** accurate concept/terminology recognition, interpretation of basic states/outputs and completion of clearly guided foundational tasks. Evidence can include knowledge checks and short structured interpretation tasks.
- **L2 Working:** correct performance of routine tasks in a defined context, selection of appropriate procedure, execution/configuration where supported and validation of expected result. Evidence can include a deterministic lab for supported RMP-16 features, structured scenario tasks or a reviewed artefact.
- **L3 Advanced:** independent planning, multi-step configuration/troubleshooting, interpretation of non-trivial evidence, handling of common exceptions and explanation of trade-offs. Evidence should combine a realistic scenario/practical task with a rubric for reasoning and results.
- **L4 Expert:** resolution of complex/ambiguous constraints, architecture or optimisation decisions, risk/reliability trade-offs and justified alternatives. Evidence normally needs an integrated case and a human-reviewed rubric or equivalent robust assessment. A simulated RMP-16 task alone must not be represented as proof of production-vendor expertise.

**Anchor example A — `PP.NET.ADDR.001` IPv4 Addressing & Subnetting:**

| Level | Candidate observable criteria |
|---|---|
| L1 Foundation | Identify IPv4 address, prefix/mask, network/host portions, private/public ranges and basic gateway purpose; correctly interpret simple supplied addressing. |
| L2 Working | Calculate required subnets/host capacity for a stated requirement; allocate non-overlapping prefixes and host/gateway addresses; validate usable ranges and basic reachability in a supported logical topology. |
| L3 Advanced | Design a multi-subnet plan against host growth, summarisation and segmentation constraints; detect overlap/mask/gateway errors; troubleshoot route/subnet mismatch using outputs and explain the correction. |
| L4 Expert | Evaluate competing address plans across multiple sites/constraints, growth, summarisation, resilience and operational policy; justify a scalable plan and migration/risk trade-offs. |

**Anchor example B — `PP.SEC.ACL.001` Network ACL Design & Verification:**

| Level | Candidate observable criteria |
|---|---|
| L1 Foundation | Interpret source, destination, protocol, port, action, direction and the meaning of ordered rules/implicit deny. |
| L2 Working | Build and verify a simple least-privilege ACL against a written traffic requirement; demonstrate permitted and denied cases in the supported logical model. |
| L3 Advanced | Troubleshoot rule ordering, shadowing, overly broad matches and multi-subnet policy interactions; revise the policy while preserving required flows. |
| L4 Expert | Design a multi-zone policy under least-privilege, operational, audit and change-risk constraints; defend segmentation/rule strategy and provide validation/rollback evidence. |

**Anchor example C — `PP.SYS.LINUX.001` Linux System Administration:**

| Level | Candidate observable criteria |
|---|---|
| L1 Foundation | Explain users/groups, permissions, processes, services, packages, filesystems and logs; interpret basic read-only command output. |
| L2 Working | Perform routine account/permission, package, service and log tasks in an approved environment; verify the resulting state and record the change. |
| L3 Advanced | Diagnose a multi-symptom service or resource problem using logs/process/storage evidence; apply a controlled correction, validate recovery and explain impact/rollback. |
| L4 Expert | Design and justify a secure, maintainable Linux service/host operating approach under availability, capacity, access and recovery constraints; review complex failures and systemic improvements. |

**Anchor example D — `PP.VDC.VM.001` Hypervisor & Virtual-Machine Lifecycle:**

| Level | Candidate observable criteria |
|---|---|
| L1 Foundation | Explain hypervisor/VM relationships and CPU, memory, storage, virtual NIC and snapshot/checkpoint purposes. |
| L2 Working | Complete a documented VM provisioning/configuration/lifecycle scenario in an authorised training environment; validate resource and network settings. |
| L3 Advanced | Diagnose resource contention, snapshot/storage growth or virtual-network faults; recommend safe corrective action and capacity trade-offs. |
| L4 Expert | Design a resilient virtualisation resource/placement and recovery approach for stated workloads, failure domains, capacity and operational constraints; justify trade-offs and limitations. |

**Evidence boundary:** RMP-16 is a logical-only network simulation with a bounded command/feature catalogue; it is not a VM, hypervisor, cloud, endpoint or real vendor OS runtime. Use RMP-16 lab evidence only for mapped features that the supported logical model can validly demonstrate. For other candidate skills, Claude must propose appropriate course-linked knowledge/scenario assessment, authorised reviewed artefacts or another separately approved evidence environment. Do not execute arbitrary Member scripts or create live cloud/vendor accounts merely to satisfy a skill catalogue entry.

### 5. Cross-domain capabilities — recommend embedding them in skill rubrics

Use troubleshooting/root-cause analysis; change-impact and rollback planning; technical documentation/runbooks; monitoring/alert interpretation; secure handling of credentials/configuration; and evidence-based escalation as reusable rubric dimensions where relevant. Do not create a generic cross-domain badge or verified soft-skill credential by default. A separate canonical skill should be created only when it has an independently clear scope, observable criteria and evidence model.

### 6. RMP-07 recruitment crosswalk — preserve boundary

Use many-to-many mappings for discovery and evidence relevance only:

| RMP-07 recruitment family | Candidate learning-skill mappings |
|---|---|
| Network Engineering, Network Operations and Support | Network Engineering & Connectivity; selected IT Support/Service Operations skills. |
| Network Security and Security Operations | Network Security & Secure Access; relevant Network Engineering and Systems skills. |
| Systems and Infrastructure | Systems & Compute Infrastructure; Virtualisation, Storage & Data-Centre Operations. |
| Cloud and Platform Infrastructure | Cloud & Platform Infrastructure; relevant Network, Systems and Automation skills. |
| DevOps, Site Reliability and IT Automation | Infrastructure Automation, DevOps & SRE; selected Cloud/Platform and Systems skills. |
| IT Support and Service Management | IT Support, Endpoint & Service Operations; selected Systems and Network troubleshooting skills. |
| Other Related IT Technical Operations | Map to a specifically defined canonical skill/domain with an explicit rationale; do not infer equivalence from a custom job title. |

These are recruitment discovery mappings, not job eligibility rules or a limit on Member learning. Pure software/application-development vacancy restrictions remain in RMP-07. Infrastructure scripting/automation and educational software topics remain possible within learning scope.

### 7. RMP-15/16/17/11 evidence and credential safeguards

- RMP-15 course/path completion and certificates remain achievement records under the original published version/criteria; they are not skill verification by themselves. D3B–D3D remain authoritative for historical certificates and credential-dependent reassessment.
- RMP-16 saved checkpoints, validated task results and completed exercises are practical evidence only. Lab completion does not automatically issue a skill/competency credential. The Product Owner confirmed the initial RMP-16 production-release scope on 27 December 2026: four bounded simulated profile families, logical DHCP/DNS service objects, the P1 foundation and six bounded P2 capabilities (basic STP/RSTP, EtherChannel/LACP, multi-area OSPF, basic eBGP, logical IPsec site-to-site and provider-neutral VPC/VNet). This is approved product scope, not evidence of implementation or capability availability. RMP-17 skill/evidence mappings may use only capabilities declared, implemented and independently validated in RMP-16; real VM/cloud/endpoint OS/script/packet-capture claims remain outside the logical simulator unless a separate valid evidence route is approved.
- RMP-17 verified-skill decisions require a versioned canonical skill, applicable level criteria, mapped assessment version, evidence references, outcome/evaluator and auditable decision record. A generic pass, attendance, self-declaration or external certificate entry is not sufficient by itself.
- RMP-11's four approved analytics categories/weights remain unchanged: Learning 30%, Practical Labs 40%, Assessments 25%, Helpful Technical Contributions 5%. Do not add a fifth skill-verification category or double-count a skill credential as a separate qualifying event. Only the existing source-record events count under their approved rules.
- HR may use only eligible recruiter-visible evidence fields for currently Approved, opted-in Members and only for the approved candidate-search purpose/scope. Do not expose raw answers, private reviewer notes, answer keys or unrelated evidence. Public credential verification remains minimum-disclosure only.

### 8. Developer technical review package and Product Owner decision

The Developer must review v0.2 and report directly to the Product Owner:

1. Add/remove/merge/rename recommendations for candidate skills with explicit rationale and duplicate/overlap analysis.
2. A canonical data dictionary and final proposed immutable ID registry under the seven confirmed domains.
3. Skill-specific L1–L4 observable criteria and eligible evidence types for each of the 22 recommended core candidates; identify levels that do not apply and explain why.
4. Assessment format, rubric dimensions, critical criteria and evidence requirements for the 22 candidates, respecting no universal pass threshold.
5. Explicit mapping proposals to RMP-15 outcomes, RMP-16 supported features/tasks and RMP-17 assessment versions; flag areas where no valid practical environment/evidence route currently exists.
6. The RMP-07 many-to-many crosswalk and recruiter-visibility implications; no change to recruitment scope.
7. A content/coverage gap report and a recommended complete production-release catalogue/content coverage plan, distinct from later-maintenance ideas and not a partial public release proposal.

The Developer's review is advisory and must not silently change or approve the RECOMMENDED catalogue. The Product Owner approves the detailed canonical skills, criteria and complete production-release coverage. After that approval, Claude owns technical architecture/design and application implementation. The Developer independently validates the completed implementation and evidence after handoff and reports findings directly to the Product Owner. No candidate skill IDs, candidate skill names beyond the seven confirmed domains, 22-skill core prioritisation, level criteria or evidence routes in this v0.2 are approved by this document.


## Product Owner decision approved — 24 December 2026: Developer-led RMP-17 review and validation

**Status: CONFIRMED — ownership and reporting workflow.** The Developer is responsible for reviewing the RECOMMENDED RMP-17 v0.2 catalogue and its technical feasibility, then reporting the findings and recommendations directly to the Product Owner.

- Review all 52 candidate skills and the proposed 22-skill core subset for scope clarity, duplication/overlap, taxonomy/ID quality, domain fit, per-skill L1–L4 measurability, assessment/rubric suitability, evidence validity, accessibility and technical feasibility.
- Verify every proposed evidence route against actual approved product boundaries and capabilities, especially RMP-16's logical-only network simulation. Identify any skill/level for which the current product has no valid practical or assessment evidence route; do not invent capabilities or use unsafe execution to fill gaps.
- Review mappings across RMP-07 recruitment, RMP-15 course outcomes, RMP-16 lab tasks/evidence, RMP-17 assessments/credentials and RMP-11 qualifying-event rules. Preserve the separation between recruitment job families and learning domains and do not add an analytics category or double-count events.
- Recommend additions, removals, merges, scope changes, stable-ID/lifecycle changes, level applicability, evidence and assessment criteria, and an initial production-release coverage proposal. Separate findings supported by existing decisions from assumptions and recommendations.
- Report a written review to the Product Owner with decisions needed, technical risks, gaps, rationale and recommended resolutions. The Developer does not approve the catalogue or change the seven confirmed domains; Product Owner approval remains required for detailed canonical skills, criteria and release coverage.
- After the Product Owner approves the detailed requirements, Claude retains ownership of technical architecture/design and application implementation. The Developer independently validates the completed implementation, acceptance evidence and fixes after handoff, then reports the validation result directly to the Product Owner.

This changes the RMP-17 review assignment only. It does not transfer Claude's application implementation ownership, change the general delivery boundary or claim that review, implementation or validation has already occurred. RMP-17 remains PARTIALLY RESOLVED.
