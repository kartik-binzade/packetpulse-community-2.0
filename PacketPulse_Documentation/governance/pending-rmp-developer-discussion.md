# PacketPulse 2.0 — Pending RMP Developer & Internal Team Discussion Brief

**Document status:** RMP-03 requirements approved; RMP-09/RMP-11/RMP-12 partially resolved; RMP-15/RMP-16/RMP-17/RMP-18/RMP-19/RMP-23/RMP-24/RMP-26 partially resolved after Product Owner decisions of 23 December 2026; RMP-27 governance baseline approved 21–22 December 2026; Claude owns technical design and implementation; Developer independently validates after handoff  
**Prepared:** 3 December 2026  
**Owner for final decisions:** Community Admin / Product Owner  
**Audience:** Developer, Community Admin, internal operations and relevant reviewers  
**Purpose:** Explain every currently open or partially resolved RMP, recommend practical defaults, and prepare the decisions and technical questions needed before implementation.

> **Important:** RMP-03 has been explicitly approved by the Product Owner on 4 December 2026 and is recorded in the canonical specification. This brief now gives developers its approved requirements and implementation-validation checks. RMP-09, RMP-11 and RMP-12 remain open/partially resolved. Recommendations for RMP-15/16/17/18/19/23/24/26 listed in their canonical specifications were explicitly accepted on 23 December 2026 and must be treated as approved product-policy baselines; remaining open items are identified in those specifications.

## Application repository and delivery ownership — confirmed 25 December 2026

- Designated application/implementation repository: [`packetpulse-community/packetpulse-site`](https://github.com/packetpulse-community/packetpulse-site). The planning/documentation repo remains `kartik-binzade/packetpulse-community-2.0` only.
- Legacy `kartik-binzade/packetpulse` remains explicitly excluded; do not inspect or use it.
- The Product Owner/documentation operator and ChatGPT in this workspace have no application-repository access. Claude will have direct Git access to `packetpulse-community/packetpulse-site` for intake, implementation changes and commits. Do not claim this documentation workflow inspected or changed application source.
- Claude remains the application implementation owner. Claude and the Developer jointly assess repository constraints, technical feasibility, architecture, risks, target branch, branch-protection/pull-request workflow if applicable, commit identity/attribution and validation handoff conventions. Claude's direct Git access enables its implementation ownership; it does not remove the Developer's independent validation role.
- Claude implements and commits confirmed scope directly through its Git access after the context-complete gate. The exact branch/PR/commit conventions remain PENDING CLAUDE + DEVELOPER ASSESSMENT.
- After Claude completes implementation and provides evidence, the Developer independently validates; findings return to Claude for correction and Developer revalidation. The Developer does not implement feature changes or modify Claude's work before the independent validation step.

This repository identity resolves the prior application-repository identification blocker. It does not mean the application repository was inspected, that Claude's context intake is complete, or that any implementation/validation has occurred.

## Product Owner-approved Claude Git branch / PR and Developer validation workflow — CONFIRMED 30 December 2026

- Recommend protect the application integration/release branch (expected `main`, subject to repository inspection); no routine direct feature push, force-push or bypass of PR controls.
- Claude creates short-lived feature/fix branches for cohesive RMP work packages, authors all implementation and correction commits, and opens a PR with RMP/source traceability, affected journeys/modules, acceptance criteria, migrations, security/privacy/accessibility impact, automated/manual test evidence, known gaps and rollback/recovery notes.
- Claude assesses the repository's actual CI and proposes suitable reproducible checks; do not pre-name or assume existing workflows/checks.
- Developer independently validates the exact PR head SHA against approved requirements and relevant positive/negative, permission, privacy/security, accessibility/responsive, regression and recovery scenarios. Developer records findings/evidence and does not edit implementation.
- Claude makes corrections on the same branch. A new head SHA requires revalidation. Recommend merge only after applicable checks pass and Developer approval is recorded for the exact SHA. Claude merges if allowed; otherwise an authorised maintainer performs merge-only after sign-off.
- If PR enforcement is unavailable, retain branches and written Developer sign-off linked to exact commit before integration. No Claude self-approval and no Developer-authored implementation fixes.
- Product Owner approved this collaboration/validation workflow on 30 December 2026. Claude and Developer jointly assess actual default/base branch, branch rules/permissions, CI checks, reviewer/merge permissions, commit identity/signing, merge strategy and evidence location. This technical setup remains pending; no application-repo settings are claimed to have been inspected or changed by this documentation work.

## Immediate Developer assessment — RMP-17 skill catalogue v0.2 (Critical / pre-approval)

**Assignment:** Developer performs the pre-approval technical review and submits a written findings/recommendations report directly to the Product Owner. This is an assessment task, not implementation, policy approval or independent post-implementation validation. The existing ownership decision in the canonical RMP-17 specification (24 December 2026) remains authoritative.

### Locked baseline — do not reopen

- Preserve the seven Product Owner-approved learning domains and the approved hierarchy `Technical Domain → Discipline / Subject Area → Canonical Skill → Observable Competency Statements`.
- Preserve the four approved competency-level names: L1 Foundation, L2 Working, L3 Advanced, L4 Expert. Level criteria are per canonical skill; do not infer that every skill must support every level, or create an overall averaged IT score.
- Keep the 52 candidate catalogue and 22-skill core subset RECOMMENDED / OPEN. The core subset is a detailed-review priority, not an approved launch list or permission to reduce complete production-release scope.
- Keep RMP-07 recruitment job families distinct from learning domains. Their mapping is many-to-many discovery/evidence relevance only; it does not alter recruitment eligibility or scope.
- RMP-16 remains a logical-only network simulation with a bounded supported feature/CLI matrix. It does not provide live vendor OS execution, real VM/hypervisor/cloud/endpoint environments, arbitrary Member script execution or P1 packet capture unless separately approved and implemented.

### Required review

1. **Full 52-candidate register:** inspect each candidate ID, name, domain/discipline, scope boundary and Core/Extended label. Identify duplicates, overlaps, gaps, ambiguous scope, wrong domain placement, overly vendor/version-specific records and concepts that should be one generic skill with applicability tags. Recommend keep, merge, split, rename, retire/remove or add, with evidence and rationale.
2. **Canonical identity and lifecycle:** assess ID grammar, uniqueness, immutability, aliasing, versioning, merge/retirement traceability, ownership and Proposed → Owner Approved → Published → Deprecated/Retired lifecycle. Identify collisions and future extensibility risks; do not reserve final IDs as approved records.
3. **22-core competency criteria:** for each of the 22 proposed core candidates, propose observable, measurable criteria for applicable L1–L4 levels; explicitly mark unsupported/non-applicable levels with rationale. Avoid vague verbs such as 'understands' without an observable demonstration. Criteria must be skill-specific and versionable.
4. **Evidence validity:** for every proposed level, specify the evidence artifact/source, whether it is persisted and attributable, who evaluates it, what rubric/critical criteria apply, and what it can validly prove. Distinguish knowledge checks, scenario tasks, deterministic logical-lab evidence, reviewed artefacts and human-reviewed integrated cases. Identify criteria that cannot be validly demonstrated by current product capabilities; do not invent an environment or infer verified skill from attendance/course completion/lab completion/a generic pass.
5. **Assessment/rubric fit:** recommend valid assessment forms, rubric dimensions, critical failures, assessment-specific pass logic, attempt/retake implications and human-review needs. Preserve the approved rule that there is no universal score threshold or attempt limit across unrelated assessments, and no blanket invasive proctoring. Do not turn a recommendation into a global scoring policy.
6. **Cross-RMP integrity:** map candidates to RMP-15 course outcomes/completion evidence, RMP-16 supported tasks/features/evidence, RMP-17 assessment/credential records, RMP-11 qualifying events and RMP-07 recruitment families. Identify unmapped/unsupported items and double-counting risk. RMP-15 completion and RMP-16 lab practice remain separate from skill verification. RMP-11 keeps its four approved categories and weights; no extra skill-verification category or second credit for an issued credential.
7. **Complete production-release coverage proposal:** recommend the complete canonical skill inventory and content/evidence coverage required for one production-ready release. Distinguish essential initial release coverage from later post-release expansion if useful, but do not recast the 22-core subset as an MVP/pilot or treat all remaining skills as automatically deferred. Explain gaps, dependencies, authoring effort and delivery risks.

### Required written report format

- Executive recommendation: whether v0.2 is fit for Product Owner decision, and what must change first.
- 52-row audit: proposed ID/name, disposition, scope issue, duplicate/overlap, recommended correction and rationale.
- 22-core criteria/evidence matrix: skill ID, applicable levels, observable criteria, evidence artifact/source, environment capability, assessment format, rubric/critical criteria, evaluator and evidence limitations.
- Cross-module matrix: RMP-07 / RMP-15 / RMP-16 / RMP-17 / RMP-11 links and any missing or invalid evidence path.
- Production-release coverage proposal: complete inventory, required content/evidence, gaps, dependencies and later-expansion distinction.
- Risk and decision register: verified facts from current specs; assumptions; technical risks; proposed changes; unresolved questions; and Product Owner decisions needed.

### Decision and ownership boundaries

- The Developer's report is advisory. The Developer must not approve the candidate catalogue, the 22-core subset, any skill ID/name, detailed criteria/evidence or release coverage; the Product Owner decides those items.
- Do not change the seven confirmed domains or competency-level framework during this review. Raise any genuinely necessary conflict as a separate, explicit recommendation.
- The Developer must not implement catalogue/assessment features as part of this review. After Product Owner approval of detailed requirements, Claude owns architecture/design and all application implementation. The Developer later independently validates Claude's completed implementation.
- Do not claim the review has begun or finished until the Developer supplies the report. Track as a separate Critical Developer Assessment while the parent RMP-17 Product Owner decision remains In Progress.

## 1. Executive summary

The current permission matrix records RMP-03 as resolved at the requirements level; RMP-09, RMP-11 and RMP-12 remain open or partially resolved. RMP-27 is partially resolved: its cross-module governance baseline was approved on 21 December 2026 and delivery/UX ownership was confirmed on 22 December 2026. Claude owns technical design and implementation; the Developer validates the completed work at the end. Only the reserved Product Owner decisions remain open:

| RMP | What it is about | What is already settled | What remains open |
|---|---|---|---|
| RMP-03 | Mentor / Instructor, Volunteer and Community Admin governance | Owner-approved 4 December 2026, with 6 December 2026 role clarifications: Mentor / Instructor flexible request form and CA designation route; Volunteer requests and CA nominations only after 24 hours from Member profile approval (not account creation); CA final appointment | Developer implementation and security validation only; no RMP-03 owner-policy decision remains open |
| RMP-09 | Registration, profile, login and account recovery | Owner-confirmed two-stage Member flow; core field labels/identifiers; Fresher and Experienced Professional categories; mandatory LinkedIn and Member resume; qualifying professional-experience rules; separate optional institute-training and official-certification sections; HR, Mentor / Instructor and Volunteer request forms owner-approved; minimal Admin request / nomination policy approved 7 December 2026; email/password login with mandatory role-based MFA; no inactivity-based session expiry and a 48-hour absolute session lifetime for all account categories (revised 24 December 2026); non-CA password recovery by email or phone OTP; CA recovery under RMP-03; OTP, password and MFA policies owner-confirmed 7 December 2026; session policy revised 24 December 2026; Member-assisted recovery for combined loss of both registered contact channels and all MFA authenticators approved 7 December 2026; Member-only MFA-only-loss recovery using an existing registered, verified contact channel approved 8 December 2026 | Developer design/security assessment and acceptance tests for approved Member assisted recovery; implementation/testing of both Member recovery paths and the approved validation/error-message policy; security review and validation |
| RMP-11 | Meaningful Member activity, weighted Member scoring and community leaderboard | No time-based activity cutoff; real-time qualifying activity data required after source persistence; four categories and 30/40/25/5 weights for full-scale production release; overall plus Fresher/Experienced Professional leaderboards; CA publish/hide; all four qualifying-event rules; Helpful Technical Contribution workflow and non-incentive boundary; four resource types and seven subject categories; quality-review gates/rubric/type-specific checks/outcomes; rights-evidence policy; Approved-Member-only resource audience; Member-facing leaderboard fields/privacy contract all owner-approved 10 December 2026 | Developer assessment: safe file formats/MIME types, size limits and upload handling; source declarations/evidence capture/private storage/access; reviewer workflow, version-linked audit, complaints/re-review and RMP-10 retention/deletion; event schema/source linkage/server timestamps/idempotency/deduplication/retries; score normalization/scale/event values/caps and no/incomplete/unavailable activity, new-Member/profile-change, recalculation and tie handling; dashboard freshness and server-side publication/audience/delegated-scope enforcement; implementation and validation evidence |
| RMP-12 | Finance, payment collection, transaction ledger and records | Community Admin owns Finance; optional read-only Admin dashboard grant; gateway-based automated payment verification; external transaction entry; invoice/document email requirements | Provider, payment methods, integration and reconciliation design, invoice/tax implementation, exception/refund handling and other finance operations |
| RMP-27 | Automation & workflow governance | Product Owner approved the cross-module governance baseline on 21 December 2026 and delivery/UX ownership on 22 December 2026. Claude owns the complete technical solution and implementation; automation mechanics remain invisible to ordinary users and business outcomes remain clear. New implementation-start instruction: Claude must first read every active/current product documentation file individually and completely, reconcile live Notion records separately, inspect the designated application repository read-only, and commit a maintained product-context package inside that application repository. Only after the context-complete gate does Claude start building confirmed scope. | Claude maintains the file-read ledger, source SHAs, product/domain and requirements maps, application architecture map, open/decision register and build/acceptance plan in the application repository; then implements the full production product. Owner-reserved decisions remain with Product Owner and block only affected features. Developer independently validates the completed implementation at the end; no preliminary Developer design gate and no second kickoff approval for already-authorised scope. |

**Recommended order of discussion**

1. Validate implementation feasibility and acceptance evidence for owner-approved RMP-03; do not reopen its approved policy without returning a proposed change to Community Admin.
2. Implement the owner-confirmed RMP-09 baseline from its dedicated specification and return only the remaining role-specific/recruiter-ready and security-parameter questions for owner review.
3. Implement the owner-approved RMP-11 event/evidence and Resource Library rights-evidence policies; return the remaining score normalization, event values and dashboard proposals for owner decision. The 30/40/25/5 weighted score and leaderboard structure are approved; per-event point values/normalization remain unapproved.
4. Ask the developer for a payment-provider and architecture comparison for RMP-12; Community Admin then makes the owner decisions.

## 2. How to read this brief

- **Confirmed:** Already present in the current permission matrix or product decisions. Do not reopen it accidentally.
- **Recommendation:** A proposed default to reduce ambiguity and implementation rework. It is not approved yet.
- **Developer assessment:** Feasibility, architecture, effort, cost, risks and limitations the developer should investigate.
- **Owner decision:** A product, operational or financial choice that must return to Community Admin for explicit approval.

The developer may recommend a technical solution, but must not independently choose a business policy, grant a role, approve a payment provider, or decide financial/tax treatment on behalf of Community Admin.

---

## 3. RMP-03 — Owner-approved Mentor / Instructor, Volunteer and Community Admin governance

**Status:** Resolved at the requirements level — owner-approved 4 December 2026. Implementation and security validation remain pending.

### Confirmed Mentor / Instructor requirements

- Mentor and Instructor are one combined role, not separate roles.
- The role is not selectable during initial registration.
- For a Member-initiated request, more than two years of relevant professional experience is the normal guideline, not a rigid automatic rejection threshold. The request form remains concise and flexible; it uses the approved Member profile and resume rather than duplicating shared data. The core prompts are mentoring/instruction areas and proposed contribution/motivation; experience context is drawn from the approved profile, with optional prompts for teaching background, learner levels, contribution types, languages, delivery mode, availability and sample materials.
- The CA may proactively nominate or designate any Member whose profile has successfully completed review and approval and whom the CA personally knows. This CA-initiated route is not restricted by the two-year guideline and does not require a separate Member application.
- The CA makes the final appointment decision and approves the role and explicit learner/session scope.
- The role does not automatically grant content ownership, assessment authoring, grading, overrides or broad access to Member personal information.

### Approved Volunteer governance

**Role name and eligibility**
- The sole community-support/moderation role name is **Volunteer**. There is no separate Moderator role.
- Only an Approved Member with at least 24 hours elapsed since Member profile approval (not account creation) may request or be nominated; this applies to both Member-initiated requests and CA nominations.
- **Owner-approved flexible request / nomination form (6 December 2026):** the two required prompts are **Areas Where I Can Help** (multiple selections plus free text/custom values; examples are non-exhaustive) and **Motivation and Proposed Contribution** (short free text). Optional prompts may cover previous volunteering/community-support experience, preferred spaces/activities, moderation experience, availability/time commitment, languages and additional notes. Reuse the existing approved Member profile and resume; do not duplicate identity/contact/LinkedIn/resume fields. A CA nomination may use the same intake details where helpful but does not require a Member self-request. Requests/nominations do not grant Volunteer status or moderation access; CA makes the final appointment decision. Existing onboarding, confidentiality, orientation and explicit action/space grants remain mandatory before moderation access.
- The CA assesses constructive participation, good conduct, reliability, willingness to help and ability to follow community guidelines.
- The CA makes the final appointment decision.

**Onboarding and activation**
- Before moderation access, a Volunteer must accept Volunteer responsibilities and community guidelines, acknowledge confidentiality and responsible handling of Member information, complete basic orientation, and receive explicit action and community-space assignments from a CA.
- Appointment alone does not grant moderation permissions.

**Permission model**
- The CA assigns individual actions and one or more specific community spaces. A Volunteer can moderate only assigned spaces; the backend enforces the scope.
- Where explicitly granted, actions include report review, hiding/restoring recoverable content and locking/unlocking discussions.
- Hiding content requires a recorded reason. Hidden content remains recoverable.
- Volunteers cannot permanently delete content, suspend/deactivate/restrict Member accounts, change Member roles/permissions, grant/revoke permissions, perform unrestricted account administration or change global platform configuration.
- Serious incidents, including threats, harassment, repeated abuse, privacy violations, account compromise or disputes involving a Volunteer, are escalated to the CA.
- There is no hierarchy between Volunteers. A Volunteer challenging, reversing or modifying another Volunteer's moderation action must notify the CA and obtain CA approval before the action changes. The original action, challenge, approval, reason and timestamps must be logged.

**Review, resignation and removal**
- Initial review: 15 days after appointment. Subsequent reviews: every 90 days.
- Additional CA-initiated reviews are allowed at any time.
- Automatic review reminders and upcoming/due/overdue visibility for the CA are required.
- Volunteer appointments have no fixed expiry date.
- A Volunteer resigns by notifying the CA through WhatsApp or email. There is no mandatory notice period; immediate resignation is permitted.
- The CA may suspend some/all permissions, change responsibilities, reinstate access after review or revoke the appointment. Reasons, dates and affected permissions must be logged; preserve moderation history.
- On resignation/revocation, all Volunteer permissions and assigned-space access are removed. Revocation of Volunteer status does not automatically revoke Approved Member status.

### Approved Community Admin governance

- Maximum active CAs: **5**. Initial active CAs: **1**.
- The only initially provisioned CA account is **kartikbinzade@gmail.com**.
- Founder identities: **kartikbinzade@gmail.com**, **packetpulse25@gmail.com** and **packetpulse@outlook.com**. These three addresses are controlled by three different people. The founder allowlist does not automatically create three CA accounts.
- An additional CA must be an Approved Member, already a Volunteer, have completed Volunteer onboarding and be explicitly appointed.
- CA appointment/removal requires authorization by another CA; the initial single-CA bootstrap exception allows the first CA to authorize appointment of the second CA.
- At least one active CA must remain. A CA resigning notifies the other CAs through WhatsApp or email and arranges handover. A sole CA must appoint an eligible replacement before resignation takes effect.
- Emergency recovery is used only when an actual access/continuity issue occurs. At least two of the three founder identities must authorize independently using **authenticator-app MFA or email OTP**. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator. Each approval must come from a different person. All recovery attempts, authorizations and actions are logged.
- Ordinary Admins, Volunteers and developers cannot independently authorize or bypass emergency CA recovery.

### Developer implementation and acceptance checks

The developer must map the approved requirements to application routes, APIs, database policies, storage and runtime behaviour, then demonstrate:

1. No separate Moderator role exists in the application role model or grants.
2. Volunteer appointment is limited to Approved Members and the assigned onboarding state gates moderation access.
3. Individually granted moderation actions and assigned-space scopes are checked server-side.
4. Volunteers cannot perform permanent deletion, Member-account sanctions, role changes or permission administration.
5. A Volunteer cannot reverse another Volunteer's moderation action without a recorded CA approval.
6. Every moderation action, conflict, CA decision, permission grant/change/revocation and review is audit logged.
7. The 15-day initial and 90-day recurring review dates are scheduled and reminders are visible to the CA; overdue reviews are identifiable.
8. Resignation, suspension and revocation remove the appropriate Volunteer access without automatically changing Member approval state.
9. The five-active-CA maximum is race-safe; initial provisioning creates only one CA account for kartikbinzade@gmail.com.
10. Additional CA eligibility and appointment/removal safeguards are enforced, including the one-CA bootstrap exception and the at-least-one-CA continuity rule.
11. Emergency recovery requires two distinct founder identities, each independently authenticated using authenticator-app MFA (Google Authenticator or Microsoft Authenticator) or email OTP; attempts and actions are logged.
12. Ordinary Admins, Volunteers and developers cannot initiate an unauthorized CA appointment or bypass the recovery policy.

**Implementation status must remain separate from requirements status:** RMP-03 is resolved as a product decision, but it must not be labelled implemented or validated until the developer supplies test evidence from the actual application.


## 4. RMP-09 — Registration, profile, login and account recovery

**Status:** Partially resolved — the core Member onboarding and authentication requirements were owner-confirmed on 4 December 2026. Remaining field groups and implementation parameters are listed in the canonical RMP-09 specification.

The complete field-level contract is maintained in [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md). This dedicated document is the single source of truth for UI labels, stable field identifiers, input types, required/optional/conditional rules, workflow stages and authentication behavior. Do not copy its detailed field catalogue into this discussion brief or other documents.

### Owner-confirmed requirements

- Two-stage Member flow: **Stage 1 — Initial Account Registration** followed by **Stage 2 — Professional Profile Completion**.
- Stage 1 includes first name, last name, email, primary contact number, LinkedIn Profile URL, password and confirmation. LinkedIn Profile URL is mandatory for both Member categories. Separate email and phone OTP checks are required.
- Stage 2 requires Professional Category (exactly **Fresher** or **Experienced Professional**), qualifying total professional work experience, education/qualifications, technical skills, areas of interest, current location and a resume/CV upload. Experienced Professionals additionally provide their current/most recent designation and organization. Work preferences, Courses & Institute Training and Official Professional Certifications are optional repeatable profile sections. Details of internships and academic projects are not collected in separate fields; HR may assess them from the resume.
- Qualifying professional work experience includes genuine full-time, part-time, fixed-term, contract and freelance/client engagements with work responsibilities or deliverables. Internships, academic projects, personal labs, self-learning, training courses, professional certifications and volunteer technical contributions do not add to the professional-experience total. A Member with only these forms of exposure remains a Fresher.
- Resume/CV is mandatory for Member Stage 2 submission; parsing remains optional and requires Member review/correction. The upload and parse result do not independently verify the claims. HR applications do not require a resume; Admin profiles may provide one optionally. Mentor / Instructor and Volunteer role requests use the shared Member resume. Admin reviews submitted profile details and cross-checks professional claims against LinkedIn where visible; information not visible there remains Member-provided unless independently corroborated.
- Protected Member access remains unavailable until required Stage 2 information is submitted and the Member is approved.
- **HR application fields — owner-approved 6 December 2026:** Organisation / Employer Name, Organisation Website, Applicant's Designation, Relationship to Organisation and Authority to Recruit, IT Recruitment Scope, and Job Family and Designation are required. Organisation LinkedIn URL, Supporting Organisation-Verification Document and Additional Verification Notes are optional. The field contract is maintained in [Users, Screens & Page Flows](../docs/user-flows.md); common identity/contact/LinkedIn fields remain part of shared registration.
- Login uses registered email address and password followed by mandatory MFA for every Member, HR, Admin and Community Admin sign-in. Members may use a passkey (preferred) or authenticator-app TOTP. HR, Admin and Community Admin must use phishing-resistant passkey/WebAuthn with server-side user-verification validation or a compatible FIDO2/WebAuthn hardware security key; TOTP-only, email OTP and SMS OTP are not acceptable as their sole second factor. Where an account has multiple roles, enforce the strongest applicable requirement. Remembered-device status must not bypass MFA on a new sign-in. This owner decision does not change the separate RMP-03 two-founder emergency Community Admin recovery procedure.
- Every non-Community-Admin account can recover its password using OTP sent to either its registered, verified email address or registered, verified primary phone number. The owner-confirmed OTP policy (7 December 2026) applies to registration and recovery: 6 numeric digits; 10-minute validity; 5 incorrect attempts per code; 60-second resend cooldown; send caps of 3 per 15 minutes, 5 per hour and 10 per 24 hours per account/destination/purpose; 10 cumulative failures in a rolling 30-minute window trigger a 15-minute verification pause. Resends invalidate the previous code and do not reset cumulative failures. The owner-approved password policy is 8–16 characters, with at least one uppercase letter, one lowercase letter, one digit and one special character, plus common/compromised-password blocklisting; use Argon2id with unique salts, do not force periodic changes, and require changes on suspected compromise. The owner has accepted this as a deliberate deviation from current NIST/OWASP guidance; see the canonical RMP-09 specification.
- **Member assisted recovery — owner-confirmed 7 December 2026:** when a Member loses access to both registered, verified contact channels and all registered MFA authenticators, self-service recovery is unavailable. The Member must use assisted recovery with independent identity verification and Community Admin approval before any recovery contact, credential or MFA change. An alternative reachable contact is for case communications only until verified; each replacement recovery channel must pass its own OTP verification. Revoke inaccessible/suspected-compromised factors and existing sessions, then require fresh role-appropriate MFA before restoring protected access. The approval is Member-specific; exact evidence standards, verification/reviewer method, fraud controls, secure evidence handling, audit design and acceptance tests remain for developer assessment. This does not change RMP-03 or approve an HR/Admin extension.
- **Member MFA-only-loss recovery — owner-confirmed 8 December 2026:** if a Member loses all registered MFA authenticators but can still access at least one existing registered, verified email or phone channel, require registered email/password authentication plus a fresh six-digit OTP sent to that existing channel. Apply the owner-approved OTP controls; do not use an arbitrary new contact or OTP alone, and do not change the password. After both checks succeed, revoke all registered MFA authenticators and all existing sessions, notify the Member through existing registered channel(s) where available, and require fresh MFA enrollment appropriate to all active roles before protected access. Keep any recovery handoff restricted to MFA enrollment only and audit without logging secrets. This policy does not extend to HR/Admin or alter RMP-03. If the Member cannot authenticate with the registered password, this path is unavailable and OTP-only recovery is prohibited; any alternative requires separate owner approval.
- Community Admin accounts are excluded from ordinary self-service recovery. The separate RMP-03 emergency recovery rule requires two distinct founder identities to authorize independently using authenticator-app MFA or email OTP. Authenticator-app MFA must support Google Authenticator and Microsoft Authenticator; it does not replace the two-founder approval rule.

### Developer work and remaining items

1. Implement the exact UI labels and stable field identifiers in the canonical RMP-09 field tables. Do not rename fields or create aliases without owner approval.
2. Implement the owner-approved HR, flexible Mentor / Instructor, flexible Volunteer and minimal Admin request / nomination form contracts from [Users, Screens & Page Flows](../docs/user-flows.md) and the RMP-03 governance specification. Keep all role-request fields in their respective role-request workflows, not in public Member signup. Mentor / Instructor and Volunteer requests must reuse approved Member-profile data and the shared resume, support optional/free-text details, and preserve the CA's final appointment and scope decision. Volunteer nomination must preserve Approved Member eligibility after at least 24 hours have elapsed from Member profile approval (not account creation), CA final appointment, and existing onboarding/confidentiality/orientation and explicit action/space gates before moderation access. Admin request and nomination routes are limited to Approved Members; the minimal request captures only Requested Responsibility Group(s) and Reason / Proposed Contribution, while the CA nomination captures the same information internally. Both remain pending until CA action; only the CA can approve/reject and create the exact Admin grant. Enforce the maximum of 10 active normal Admin appointments server-side; a selected group is not a permission grant.
3. Implement RMP-05 recruiter profile visibility without duplicating recruiter-only data in public signup. The owner-approved scope is that, when the Member is currently **Approved** and has enabled **Open to recruiters**, authorised HR / Recruiter users with the relevant approved candidate-search permission and organisation/data scope may view all professional details across every defined recruiter-profile field group: professional identity; experience/employment; skills/qualifications; compensation; availability; location/work preferences; and candidate contact. One profile-level opt-in covers these routine professional details; do not require separate field-by-field consent prompts. Exact residential address, date of birth, government identity numbers/documents and alternate personal contacts remain excluded by default. Enforce the eligibility, consent, HR permission and organisation/data-scope gates server-side for search and direct profile access. Whenever Approved status is lost, including suspension, reset the persisted **Open to recruiters** preference to **OFF**; if Approved status is restored, keep it OFF until the Member explicitly opts in again.
4. Implement the approved Courses & Institute Training and Official Professional Certifications entry fields and keep the two record types separate.
5. Enforce the resume/CV requirement by workflow: mandatory for Member profiles (shared by Mentor / Instructor and Volunteer role requests), not required for HR applications, and optional for Admin profiles.
6. Implement and test the owner-confirmed OTP and password policies in the canonical RMP-09 specification. For OTP, test expiry, single-use/replay protection, resend invalidation, per-code and cumulative attempt limits, layered rate controls and cooldowns. For passwords, test inclusive 8–16 character boundaries, each mandatory character class, blocklist rejection, no silent truncation, secure Argon2id storage and reset behaviour. Do not silently change approved values or rules.
7. Implement mandatory ordinary sign-in MFA according to the owner-approved role policy: Member passkey or authenticator-app TOTP; HR/Admin/Community Admin phishing-resistant passkey/WebAuthn with user verification or FIDO2/WebAuthn security key. Test role enforcement (including multi-role accounts), absence of email/SMS OTP as the sign-in second factor, no remembered-device bypass, secure enrollment, authenticator revocation and failure handling. Preserve the separate RMP-03 two-founder CA emergency recovery rule.
8. Assess and document the residual differences between the owner-approved 8–16 character/four-class password policy and current NIST/OWASP guidance. NIST permits an eight-character minimum when a password is part of MFA, but the mandatory composition rules and 16-character maximum remain deviations. Do not change the owner-approved password rules without approval.
9. Implement and test the revised owner-approved session policy for every account category: **no inactivity-based expiry**; terminate each session after 48 hours from session creation, regardless of activity. User activity does not extend the absolute lifetime. Successful full reauthentication using email/password and required role-based MFA creates a renewed session with a new 48-hour absolute lifetime. Enforce absolute expiry and security-driven invalidation server-side; test absolute expiry during active use, reauthentication renewal, explicit logout and session revocation. Assess/document the additional idle-session risk and proportionate step-up authentication for high-risk actions without reintroducing a blanket inactivity logout. Also issue exactly one server-authoritative in-app warning 10 minutes before `expires_at`, with a countdown and context-aware save/review and early reauthentication actions. Record it in the Notification Centre through RMP-23; no email/push/SMS/WhatsApp for this warning. Test idempotency per session, multi-tab behavior, early reauthentication/supersession, background/offline resume, clock skew, expiry during save, direct API rejection at expiry, and preservation of confirmed persisted work. No grace period, no save-based extension and no auto-submission.
10. Implement and test both owner-confirmed Member recovery paths: (a) assisted recovery for combined loss of both registered, verified contact channels and all registered MFA authenticators, and (b) MFA-only-loss self-service recovery when at least one existing registered, verified contact channel remains accessible. For (a), return the proposed independent identity-evidence standard, verification/reviewer workflow, anti-fraud safeguards, secure evidence handling, audit events and acceptance tests before finalising technical details. For (b), require registered email/password plus a purpose-specific six-digit OTP to an existing registered, verified channel; do not accept OTP alone or arbitrary new contacts; preserve the password; revoke all registered MFA factors and all existing sessions after verification; require fresh role-appropriate MFA before protected access; notify and audit without logging secrets; and keep any handoff restricted to factor enrollment. This path does not cover a Member unable to authenticate with the registered password and does not extend to HR/Admin or alter RMP-03. Implement the owner-approved validation/error-message policy (10 December 2026), maintain a shared message catalogue, and test corrective field-level feedback, generic/non-enumerating authentication and recovery responses, OTP state messages, secret clearing and accessible error handling. Email/phone OTP password recovery must not silently disable or bypass mandatory MFA.
11. Demonstrate server-side approval gates, safe authentication/recovery responses, OTP abuse controls, secure password handling, MFA enforcement, session timeout enforcement and the separate founder-controlled CA recovery path with test evidence.

RMP-09 remains **Partially resolved**. OTP, password-strength, mandatory role-based sign-in MFA and session timeout policies are owner-confirmed; developer implementation, feasibility review and security validation remain pending. The revised session policy, approved on 24 December 2026, has no inactivity-based expiry and retains a 48-hour absolute lifetime for every account category; the Developer must document the NIST/OWASP deviation and risk controls. The Member assisted-recovery policy for combined loss of both registered, verified contact channels and all registered MFA authenticators was owner-confirmed on 7 December 2026; developer design of the evidence standard, review/fraud controls, audit and acceptance tests remains pending. The Member-only MFA-only-loss recovery path using registered email/password plus an OTP to an existing registered, verified contact channel was owner-confirmed on 8 December 2026; implementation, secure enrollment handoff and acceptance testing remain pending. The validation/error-message policy was owner-approved on 10 December 2026; implementation and accessibility/security testing remain pending. Neither Member recovery policy extends to HR/Admin or changes Community Admin recovery under RMP-03. The profile-category and experience-classification decisions recorded above are owner-confirmed. The Recruiter-Ready Profile field scope is confirmed under RMP-05. Requirements approval is not evidence of implementation or security validation.

---

## 5. RMP-11 — Meaningful Member activity, real-time data and scoring

### What this RMP means

RMP-11 defines how PacketPulse records meaningful recent participation and uses that evidence for Member scoring and community leaderboards. It is intended to show whether Members are learning, practising, demonstrating skills and helping the community—not merely whether they logged in or spent time on the platform. Scores and ranks must remain explainable, evidence-backed and tied to the approved activity categories; they are not a measure of a person's worth or professional value.

### Confirmed requirements already documented

- There is no time-based activity cutoff. All qualifying events remain eligible irrespective of age.
- **Real-time activity availability is a confirmed product requirement.** Make every qualifying event available in the Community Admin activity view and applicable published Member-facing leaderboard in real time after its source record is successfully persisted. Do not batch or defer qualifying activity visibility. Developers must measure and evidence end-to-end source-persistence-to-dashboard/leaderboard latency and validate the implementation without weakening the requirement.
- The four scoring categories and approved full-scale production-release weights are:
  1. **Learning milestones — 30%.**
  2. **Practical lab progress/completion — 40%.**
  3. **Assessment activity — 25%.**
  4. **Helpful technical contributions — 5%.**
- Calculate an overall weighted Member score and provide one overall leaderboard across the PacketPulse Member community.
- Also provide separate experience-group leaderboards for Members classified under the existing profile categories **Fresher** and **Experienced Professional**. The same score formula and weights apply to all views; the experience classification determines group placement only and does not itself add or subtract score.
- Community Admin controls Member-facing publication through a publish/hide setting and may switch it on or off at any time. When hidden, Members cannot view the leaderboard; Community Admin retains the internal platform-wide activity view. When published, the leaderboard is visible to signed-in PacketPulse Members, not unauthenticated internet visitors.
- Do not use logins, raw clicks, time spent or raw post volume as meaningful activity measures or score inputs. Qualifying activity data must be available in real time as source records are persisted; return measured freshness/latency and a proposed target for owner approval.
- Normal Admin analytics, if delegated, remain within the exact delegated scope and do not inherit Community Admin's global view or publication control.
- Learning milestone event rules are owner-approved — 10 December 2026: count completion of a defined learning module, a defined lesson milestone/checkpoint, or a structured learning path, only after completion is persisted in the platform source record linked to the Member and relevant learning item with a server-recorded timestamp. Exclude lesson openings, repeated lesson views, page refreshes and time spent. No per-event points or normalization were approved.
- Practical Lab event rules are owner-approved — 10 December 2026: count a saved lab checkpoint, validated task result or completed practical exercise only when the meaningful milestone is successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise must have supporting evidence in the lab record. Exclude lab launches, reconnects, ordinary autosave activity and reopening an existing task. No per-event points or normalization are approved.
- Assessment event rules are owner-approved — 10 December 2026: count a submitted assessment attempt with a recorded outcome, or completion of a required assessment step, only after the submission or step is successfully recorded with a saved outcome or completion record linked to the Member and relevant assessment. Exclude opening an assessment page, abandoned attempts and repeated client-side events. No per-event points or score normalization are approved.
- Helpful Technical Contribution workflow, initial eligible resource categories and Member-facing communication boundary are owner-approved (10 December 2026): an Approved Member may submit original resources they created/own, including personal notes, lab guides and troubleshooting write-ups, or third-party material where they are authorised to share it. Encourage original Member-created material; third-party material must retain source/author attribution and relevant licence, permission or other authority-to-share information. The approved initial eligible resource types are (1) technical notes and study guides; (2) lab guides, practical exercises and troubleshooting write-ups; (3) technical tutorials and case studies; and (4) curated external technical references and documentation links. Exclude executable files, binaries and unreviewed software packages from the initial submission scope. The four eligible resource types and the seven top-level technical subject categories are approved as separate classifications; neither approval defines an upload extension/MIME-type allowlist. Submission alone is not publication or a qualifying activity event. Community Admin, or a normal Admin with an active explicit content-management grant for the relevant resource type and review/approval/publication actions, reviews it. Only approved and published resources count for internal RMP-11 analytics, and are visible only to signed-in Approved Members—not public visitors or Pending Members. Normal Admin status alone is insufficient; existing RMP-08/RMP-06 grant boundaries apply. Do not tell or market Members that submission, approval or publication earns points, activity credit, rewards, badges or leaderboard advantage; do not expose the internal event-to-score mapping. Member-facing language should encourage knowledge sharing for community benefit and show only normal review status/feedback. Supported file formats and technical handling and detailed persisted event records remain open; the source/rights-evidence policy is owner-approved and its implementation remains for developer assessment. The initial Resource Library quality-review standard is separately owner-approved (10 December 2026) and is specified below. No per-event points or normalization are approved.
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

The RMP-11 source/attribution/licence/permission/authority-to-share policy is owner-approved and specified below. Supported file extensions/MIME types, file-size limits and upload handling remain open pending developer recommendation.

### Owner-approved Resource Library rights-evidence policy — implementation input (10 December 2026)

Implement the confirmed source classifications and evidence requirements in the Product Guide and User Flows. The source classification values are: original/self-created; original/collaborative; employer/client-created; third-party licensed; third-party permission/public domain; and link-only external reference.

Return a technical proposal covering:

- Submission fields and validation for each source classification, including the Member declaration and limited, non-exclusive PacketPulse hosting/display permission.
- Evidence capture for collaborative contributors; employer/client rights-holder permission; third-party licence name/version, URL and restrictions; permission scope/expiry; and the basis for public-domain claims.
- The link-only path for external references, including canonical source metadata and clear prevention of treating the link as permission to copy or upload the underlying content.
- Private storage and access controls for declarations and permission documents, restricted to Community Admin and reviewers with an active explicit content-management grant for the relevant resource type and review/approval/publication actions.
- A version-linked audit record for source classification, declarations, attribution/source, licence/permission references, evidence location, reviewer, decision, date and reason.
- Handling of missing/unclear rights, rights-holder complaints, withdrawal/re-review, and evidence retention/deletion under RMP-10.
- Separation of Member declarations from independently verified evidence. Do not imply that a declaration alone proves legal ownership or authority.
- How required attribution is shown with the published resource while private permission documents and unnecessary personal information remain hidden.

Final Member-facing legal wording requires review before use as binding submission terms. Do not choose or infer a file-extension/MIME allowlist, file-size limit or upload policy from this decision; return a separate safe-upload recommendation for owner review.

- **Owner-approved Resource Library subject taxonomy — 10 December 2026:** the initial top-level technical subject categories are Network Engineering, Operations & Support; Network Security & Security Operations; Systems & Infrastructure; Cloud & Platform Infrastructure; DevOps, SRE & IT Automation; IT Support & Service Management; and Other Related IT Technical Operations. This subject taxonomy is separate from the four approved resource types and does not alter the RMP-07 IT recruitment job-family taxonomy. The Resource Library quality-review standard and source/rights-evidence policy are owner-approved; supported upload formats and constraints await developer recommendation.


### What is still open

1. Which file extensions/MIME types and upload constraints should be supported for the already-approved resource categories? The initial eligible categories and the exclusion of executable files, binaries and unreviewed software packages are approved; the file-format allowlist is not. The source/rights-evidence policy is now approved; its implementation is a developer assessment, not an open owner decision.
2. How should repeated attempts, duplicate events, retries and automated actions be handled?
3. How should the developer implement the owner-approved quality gates, six review dimensions, resource-type-specific minimums and three review outcomes, and what persisted review evidence should be retained? The criteria and review authority are owner-approved; the technical workflow, evidence/audit model and enforcement remain for developer assessment.
4. How should each category's raw activity be normalized into a comparable category score before the approved weights are applied?
5. What score scale, per-event values, caps, decay/recalculation behavior and minimum-evidence rules should be used?
6. How should no activity, incomplete evidence, unavailable categories, ties, newly joined Members and profile-category changes be handled?
7. How will the developer enforce the already-approved CA publish/hide authority, record its audit history, and enforce signed-in Member-only access server-side?
8. What does “real-time” mean in measurable technical terms, and what dashboard/event freshness target is achievable?
9. How will the developer enforce delegated Admin analytics access against each active module/action/data-record grant while preserving Community Admin's platform-wide internal view?

### Recommendation — use an evidence-based event catalogue

Start with a small set of events that can be objectively recorded. Map each event to one approved category and define its evidence and score contribution. The developer must return a transparent, reproducible scoring proposal for owner review; do not invent event values or normalization rules in implementation.

| Category | Qualifying events / status | Do not count as meaningful activity by themselves |
|---|---|---|
| Learning milestones | **CONFIRMED — 10 December 2026:** completion of a defined learning module; completion of a defined lesson milestone/checkpoint; completion of a structured learning path. Count only after completion is persisted in the platform source record linked to the Member and relevant learning item, with a server-recorded timestamp. No per-event points or normalization are approved. | Opening a lesson, repeated lesson views, page refreshes or time spent |
| Practical lab progress/completion | **CONFIRMED — 10 December 2026:** a saved lab checkpoint, validated task result, or completed practical exercise. Count only when the meaningful milestone is successfully persisted in the lab record linked to the Member and relevant lab/task, with a server-recorded timestamp. A validated result or completed exercise requires supporting evidence in the lab record. | Lab launches, reconnects, ordinary autosave activity or reopening an existing task |
| Assessment activity | **CONFIRMED — 10 December 2026:** a submitted assessment attempt with a recorded outcome, or completion of a required assessment step, only after successful recording with a saved outcome or completion record linked to the Member and relevant assessment. | Opening an assessment page, an abandoned attempt or repeated client-side events |
| Helpful technical contributions | **CONFIRMED — 10 December 2026:** an Approved Member's resource request counts only after Community Admin, or a normal Admin with an active explicit grant for the relevant resource type and review/approval/publication actions, approves and publishes it. The initial eligible resource types are technical notes and study guides; lab guides, practical exercises and troubleshooting write-ups; technical tutorials and case studies; and curated external technical references and documentation links. Executable files, binaries and unreviewed software packages are excluded from the initial scope. Published resources are visible only to signed-in Approved Members, not public visitors or Pending Members. The Resource Library quality-review standard and rights-evidence policy are owner-approved; supported file formats remain open pending developer recommendation. | Unreviewed submissions, raw post/reply volume, views, reactions alone, executable files, binaries, unreviewed software packages or unpublished/rejected resources |

The event catalogue should define qualifying evidence in each module. An assessment event must be tied to a successfully recorded submission with a saved outcome or a required-step completion record linked to the Member and relevant assessment; a lab event must be tied to a persisted checkpoint or completion; a Helpful Technical Contribution must be tied to an Approved Member's resource request, a recorded review decision by the CA or appropriately delegated Admin, and a published resource record. Developer assessment must define the event-record fields, server timestamps, deduplication and retry handling.

### Approved full-scale production scoring and leaderboard direction

The Product Owner approved a weighted Member score and a community leaderboard for the full-scale production release. The weights are fixed for this release scope:

| Category | Weight |
|---|---:|
| Learning milestones | 30% |
| Practical lab progress/completion | 40% |
| Assessment activity | 25% |
| Helpful technical contributions | 5% |
| **Total** | **100%** |

The full-scale production release must include:

- One overall leaderboard covering the PacketPulse Member community.
- Separate **Fresher** and **Experienced Professional** leaderboards, using the existing Member experience classification. The classification determines which group view a Member appears in; it is not a score multiplier or bonus.
- The same weighted score model across the overall and group views.
- A Community Admin publish/hide control that can be switched at any time. When disabled, the leaderboard is hidden from Members; the CA's internal activity view remains available. When enabled, it is visible to signed-in PacketPulse Members and not exposed to unauthenticated internet visitors.
- Community Admin's internal analytics view must include category breakdowns and qualifying-event/source evidence sufficient to explain how scores were produced, subject to the applicable privacy rules and delegated Admin access scope. This detail is internal and is not part of the Member-facing leaderboard display.

The developer must propose—not silently decide—the score scale, category normalization, event values, caps, no-activity/incomplete-evidence treatment, recalculation behavior, ties and minimum evidence. The proposal must address fairness between Freshers and Experienced Professionals and avoid using years of experience as an unapproved score multiplier. Any material alteration to the approved 30/40/25/5 weights requires further owner approval.

Leaderboard scores are progress/participation indicators only. They must not automatically determine role grants, recruitment eligibility, moderation actions, account sanctions or other consequential decisions. Do not interpret the absence of a recent activity event as proof of poor performance; working professionals have different schedules. All qualifying activity remains eligible irrespective of age, and the activity view must reflect persisted qualifying events in real time.

### Recommended event record

For each qualifying event, the developer should propose a record containing:

- Unique event ID and a deduplication key.
- Member/account ID.
- Category and event type.
- Server-recorded event timestamp.
- Source module and source-record reference.
- Completion/result state.
- Evidence reference or quality-review state where applicable.
- Scope/organisation/community-space information needed for delegated visibility.

Do not copy unnecessary content into the analytics event. Link to the source record and enforce the same access rules as the source module.

### Recommended dashboard behaviour

Community Admin internal view:

- Show the real-time platform-wide activity view and reflect every qualifying event after its source record is persisted. Apply no time-based cutoff; do not batch or defer activity visibility.
- Show four category indicators, the overall weighted score model and its underlying qualifying events/evidence.
- Provide the overall leaderboard and the two experience-group views (Fresher and Experienced Professional).
- Include the publication control and current publication state. The CA can publish or hide the Member-facing leaderboard at any time; record who changed the setting, when, and the prior/new state.
- Allow filtering by date, category and relevant platform area. Provide source-record links only where access is authorised.
- Hiding the Member-facing leaderboard must not remove the CA's internal analytics access.

Member-facing leaderboard:

- Show no leaderboard while CA publication is off.
- When published, show the overall Member leaderboard and the separate experience-group views to signed-in PacketPulse Members only.
- Do not expose the leaderboard through unauthenticated pages, public APIs, search indexing, metadata or caches.
- **CONFIRMED Member-facing display (20 December 2026):** Show only rank, the platform-configured Member display name, overall weighted score and leaderboard-data last-refreshed date/time (not a Member activity timestamp). Do not show category-level score summaries, event-level point values/details, individual learning/lab/assessment activity, source/evidence links, or private learner/profile data (including contact, compensation, employer/client or recruiter-only information). Keep category breakdowns and qualifying-event evidence in the CA's internal analytics view. Do not expose the internal event-to-score mapping or imply contribution rewards, points, badges or leaderboard advantage.

Delegated Admin analytics:

- Show only the specific teams, spaces, records or categories included in the grant.
- Do not inherit the platform-wide Community Admin view or gain the ability to publish/hide the Member leaderboard.

**Proposed technical interpretation of “real-time”:** event-driven updates, with a measurable freshness target agreed by the developer. A reasonable starting target to evaluate is a dashboard update within 60 seconds for 95% of qualifying events. This is a proposal for technical review, not a confirmed product SLA.

### Developer assessment and acceptance checks

The developer should confirm that the system can:

1. Emit scoring events only after the corresponding action and source record are persisted successfully.
2. Maintain an explicit event catalogue, evidence rule and mapping to one of the four approved score categories.
3. Prevent duplicate counting from retries, repeated webhooks, replay or client resubmission.
4. Preserve all qualifying activity without a time-based cutoff. Make qualifying activity available in real time after source persistence; do not batch or defer it. Return the end-to-end latency, persistence, retention/performance and recalculation design with measurable acceptance evidence. Do not propose alternative time windows or introduce period-based exclusion.
5. Produce deterministic, explainable category scores and the weighted overall score using the approved 30/40/25/5 weights; return the proposed normalization, caps, no/incomplete-activity treatment and tie rules for owner approval.
6. Populate the overall leaderboard and the Fresher / Experienced Professional group leaderboards using the existing profile classification, without experience-based score multipliers.
7. Enforce the CA publish/hide setting server-side, make the Member-facing leaderboard unavailable whenever publication is off, and preserve CA internal activity visibility.
8. Restrict published leaderboard access to signed-in PacketPulse Members; prevent exposure through unauthenticated routes, APIs, search indexing, metadata and caches.
9. Record an auditable history for CA publication changes, including actor, timestamp and previous/new state.
10. Enforce delegated Admin analytics scope; no global visibility or leaderboard publication authority is inherited.
11. Measure dashboard freshness and report actual latency; the proposed 60-second/95th-percentile target remains a technical proposal, not an approved SLA.
12. Exclude logins, raw clicks, time-spent and raw post volume from activity scoring.
13. Enforce the approved Member-facing display contract (rank, configured Member display name, overall weighted score and leaderboard-data last-refreshed date/time (not a Member activity timestamp) only); do not expose category summaries, event/evidence details, individual learning/lab/assessment activity or private learner/contact/compensation/employer/recruitment-only data.
14. Confirm that leaderboard position/score does not automatically trigger role, recruitment, moderation or account decisions.
15. Ensure the internal dashboard and Member-facing leaderboard follow the project's mobile-first responsive/accessibility requirements, including responsive behavior at 320 CSS pixels; controls must be keyboard-operable with visible focus, readable contrast and appropriate semantic labels. Applicable WCAG 2.2 AA text-resizing criteria remain in scope; a separate full-page 200% browser-zoom checkpoint is not required.

**RMP-11 remaining owner decisions — handled directly by Community Admin, category by category**

- The source/rights-evidence policy for Helpful Technical Contributions is now owner-approved. Have the developer assess its submission fields, evidence capture, private storage/access, reviewer/audit workflow, resource-version linkage and RMP-10 retention/deletion handling. Also have the developer recommend a safe supported file-format allowlist and technical upload constraints; the initial resource types, seven subject categories and exclusion of executable files, binaries and unreviewed software packages are already owner-approved. The submission/review/publication workflow, reviewer authority under RMP-08/RMP-06 and Approved-Member-only audience are also owner-approved.
- Apply the approved quality-review checklist to determine publication suitability; only Community Admin or a normal Admin with the relevant active explicit content-management grant may review and publish. Do not add a numeric quality score or Member-facing reward.
- Review and approve the developer's score normalization, category point values, caps, no/incomplete-activity treatment, recalculation and tie proposals. The 30/40/25/5 weights and overall/experience-group leaderboard structure are already approved.
- Confirm the detailed publication/access acceptance criteria if developer review identifies a material issue. CA's publish/hide authority and Member-only publication scope are already approved.
- Accept or change the proposed 60-second/95th-percentile freshness target after technical assessment.

---

## 6. RMP-12 — Finance, payments, invoices and reconciliation

### What this RMP means

RMP-12 defines how PacketPulse records income and expenses, collects fees for platform services, verifies payments, issues receipts/invoices, retains supporting documents and controls access to financial information.

This item needs both **owner decisions** and **developer assessment**. The developer should recommend viable providers and architecture; Community Admin must select and approve the business rules and provider before implementation.

### Confirmed requirements already documented

**Ownership and access**

- Community Admin owns the Finance area and has full finance-management access.
- Community Admin may grant a named normal Admin the explicitly scoped, read-only permission **finance.dashboard.view**.
- No Admin sees finance by default.
- Dashboard-only access does not permit transaction creation, editing, deletion, verification, reconciliation, refunding, exporting or payment-configuration changes.
- Finance grants and access must be revocable and auditable.

**Platform-collected fees**

- Fees collected from Members for PacketPulse services must be reflected accurately in the Finance ledger.
- Each fee must be linked to the relevant Member and service/purpose and recorded at the actual amount and status.
- Do not create a second manual ledger entry for the same platform-collected fee.
- An approved payment gateway must execute payment processing and settlement. PacketPulse does not hold funds or operate a wallet.
- Gateway-routed payments must be verified by an authenticated server-to-server notification/webhook or server-side status check.
- The server must validate authenticity and match the transaction/order ID, amount, currency, Member and service before marking a payment successful.
- Processing must be idempotent. Browser redirects, client-side success messages, screenshots and Member-submitted references alone are not proof of payment.
- Failed, cancelled, expired, pending and refunded states must remain distinguishable.

**External transactions and documents**

- Community Admin manually records income and expenses made outside PacketPulse unless a separate supported integration is approved.
- The actual transaction date/time must be distinct from the time the record is entered into PacketPulse.
- Transaction records should capture amount/currency, direction, purpose, counterparty/Member where relevant, payment method/reference, status and supporting document where available.
- Applicable income invoices/receipts go to the payer's registered email and a copy to **packetpulse@outlook.com**.
- Every income and expense invoice/document must also be sent or forwarded to the official email for central recordkeeping.
- Supplier expense invoices should be retained and associated with the relevant expense record.
- Budgets, reimbursements, refunds/chargebacks, exact invoice numbering/tax fields and accounting/tax reporting remain separate decisions.

### What is still open

1. Which payment provider should PacketPulse use, and why?
2. What are the provider's fees, settlement process, supported methods and technical limits?
3. Which payment methods should be enabled at launch?
4. Should static UPI IDs or direct bank transfers be supported at all? If yes, how will they be reconciled and confirmed?
5. What webhook/API verification architecture will be used?
6. How will payment status, ledger entries, settlement and gateway fees be represented?
7. What invoice/receipt numbering and tax/business fields are required?
8. How will email delivery, retries, failures and duplicate receipts be handled?
9. What is the process for refunds, partial refunds, chargebacks and disputed payments?
10. Which reports, reconciliation tools, budgets or reimbursements are in the initial scope?

### Recommendation A — ask the developer for a provider comparison, not an immediate selection

Ask the developer to compare a small shortlist of providers against these requirements:

| Evaluation area | What the developer should verify |
|---|---|
| Payment methods | Required options for PacketPulse's intended users, including UPI and any other methods the owner wants to support |
| API and payment creation | Server-side order/payment creation, payment links and unique provider transaction references |
| Payment verification | Signed/authenticated webhooks plus server-side status lookup; documented retry behaviour |
| Settlement | Settlement timing, settlement reports, payout references, deductions and reconciliation support |
| Refunds and disputes | API and dashboard support for full/partial refunds, disputes and chargebacks; costs and limitations |
| Testing | Sandbox/test mode, test credentials and documented failure scenarios |
| Security and operations | Signature verification guidance, API-key handling, logs, support process and production controls |
| Commercial terms | Setup/maintenance costs, transaction fees, taxes on provider charges, settlement-related fees and other applicable costs |
| Integration effort | SDK/API quality, webhook reliability, documentation, expected development and maintenance effort |

Do not select a provider based only on brand familiarity or the headline transaction fee. The recommendation should show total cost, technical fit, operational risk and any unsupported requirements.

### Recommendation B — keep payment attempts, ledger transactions and settlements distinct

The developer should propose a data model that distinguishes:

1. **Payment attempt/order:** What a Member tried to pay for, the amount requested, the service/purpose and the internal/provider order IDs.
2. **Verified payment:** The provider-confirmed result, actual paid amount, currency, provider reference and verification time.
3. **Finance ledger entry:** The financial record linked to the Member/service and the verified payment or manually recorded external transaction.
4. **Settlement/reconciliation record:** What the provider actually settled, when it settled and what fees/deductions were applied.

This avoids treating a browser return page as proof, or confusing a successful payment with the later settlement into the Community Admin's merchant account.

The developer should also explain whether the ledger is append-only or uses reversal/adjustment entries for corrections. Silent overwriting of financial history should not be the default.

### Recommendation C — use an explicit payment state model

Proposed minimum payment states:

- Created / initiated.
- Pending confirmation.
- Successful / verified.
- Failed.
- Cancelled.
- Expired.
- Refund pending.
- Partially refunded.
- Refunded.
- Disputed / chargeback, if supported by the chosen provider.

The developer should map the provider's actual statuses to these internal states and preserve the provider's raw reference/status for troubleshooting. Do not collapse all unsuccessful outcomes into one generic status.

For reliable verification, the server should:

1. Create the order using a unique internal payment-attempt ID.
2. Store the expected Member, service, amount and currency before sending the Member to the provider.
3. Receive the provider notification and verify its signature/authenticity.
4. Match the provider order/transaction ID, expected amount, currency, Member and service.
5. Query the provider server-side when required by the provider's documented flow.
6. Update the payment state and ledger in an idempotent operation.
7. Record the event, verification timestamp and provider reference.
8. Reconcile the payment against settlement reports.

A repeated webhook or retry must not create a second ledger entry or duplicate receipt.

### Recommendation D — do not treat unsupported direct transfers as automatically verified

A static UPI ID or bank transfer outside a supported integration cannot provide the same automated confirmation as a provider-verified transaction.

**Recommended safe default:** do not mark such a payment as automatically successful. Either keep that payment route disabled initially, or record it as awaiting manual reconciliation until Community Admin checks an authoritative bank/provider record and explicitly records the outcome. The chosen route and manual-control procedure require owner approval.

### Recommendation E — make invoice and document handling traceable

For applicable income transactions, design the platform to create or attach the required invoice/receipt and send:

- The payer/Member copy to the registered email address.
- A central copy to **packetpulse@outlook.com**.

For every income or expense document, retain the transaction link, document/invoice reference, recipient or supplier, sent/received time and delivery status. For supplier expenses, support upload/association when the invoice was received outside the platform.

Before implementation, Community Admin and the appropriate finance/accounting reviewer should decide:

- Required invoice/receipt fields.
- Numbering convention.
- Whether documents are invoices, receipts or both for different transaction types.
- Tax/business details that must be shown.
- Whether generation is automated or an existing external invoice is attached.
- Document retention and correction/cancellation process.

Do not invent tax fields or tax treatment in the code. Obtain the required fields and rules from the responsible finance/accounting reviewer and have Community Admin approve the product requirement.

Email delivery should use a queue with retry and failure tracking. A failed email must not erase or reverse the verified payment. Store the document and delivery status so an authorised operator can investigate and resend without issuing accidental duplicates.

### Recommendation F — define the first release boundary

A sensible initial release for discussion is:

**Initial release**

- Community Admin Finance access and the optional read-only dashboard grant.
- One owner-approved gateway.
- Server-side payment initiation and authenticated verification.
- Payment status history and idempotent ledger recording.
- Payer receipt/invoice delivery and central official-email copy, once the required fields are approved.
- Manual recording of external income/expenses with supporting-document association.
- Basic reconciliation view and audit history.

**Defer until separately decided**

- Budgets and budget approvals.
- Reimbursements.
- Advanced accounting/tax reports.
- Automated bank-feed integrations for non-gateway payments.
- Any automated refund or chargeback action until its approval, authorization and accounting rules are defined.

Refund and chargeback **status visibility** may still be required for payment accuracy even if the actual refund workflow is not in the first release.

### Developer assessment and acceptance checks

The developer should return:

1. A provider comparison with documented methods, API/webhook capabilities, fees, settlement and refund support.
2. A proposed payment, ledger, invoice/document and settlement data model.
3. An end-to-end sequence diagram for order creation, webhook verification, status check, ledger update, receipt generation and email delivery.
4. A list of security controls for webhook authenticity, secret storage, idempotency, permissions and audit logs.
5. A reconciliation method for provider settlement reports and unmatched transactions.
6. A direct-transfer recommendation explaining whether reliable confirmation is technically available.
7. A failure-mode list: delayed/missing webhook, duplicate webhook, wrong amount/currency, payment succeeded but browser closed, email failure, settlement mismatch, refund, partial refund and chargeback.
8. A delivery estimate, maintenance estimate, provider fees and known constraints.
9. A sandbox test plan and evidence that no client-side signal alone can mark a payment successful.
10. Confirmation that the developer's proposal does not make PacketPulse a wallet or a holder of Member funds.

**RMP-12 owner decisions for the meeting**

- Select the provider only after reviewing the developer comparison.
- Approve which payment methods are enabled at launch.
- Decide whether non-gateway UPI/bank transfers are disabled or manually reconciled.
- Approve the initial invoice/receipt fields and numbering approach after finance/accounting review.
- Decide the refund/partial-refund/chargeback process.
- Decide whether budgets and reimbursements are in scope now or deferred.
- Approve the exact read-only dashboard information available to any delegated Admin.

---

## 6A. RMP-15 — Recorded course-session media and MEGA S4

### Owner-confirmed product capability

RMP-15 now confirms Admin-managed recorded sessions as lesson media. Authorised course-content managers must be able to (1) upload a video file for PacketPulse-managed playback or (2) add a supported external video/embed URL. The workflow inherits course/module/lesson/major section-topic context, asks for minimal necessary inputs, prefills reliable metadata and requires the relevant rights/recording-use confirmation. Existing RMP-08 content-type/action/record-scope permissions apply; Admin status alone is insufficient. The course/lesson audience and course-version rules remain authoritative.

### Product Owner conditional architecture decision — 23 December 2026

- MEGA S4 is the **preferred conditional object-storage integration direction** for recorded-session media. The developer-proposed MEGA Pro Lite offer is quoted as 750 GB storage and 12 TB transfer; it has **not** been purchased or activated.
- The quoted 12 TB Cloud Drive transfer allowance is not S4 API streaming egress. MEGA distinguishes Cloud Drive transfer from S4 object-storage egress. S4 is subject to its separate 5× stored-data monthly fair-use threshold; confirm whether the Pro Lite allocation is shared, how average S4 stored data is measured, its measurement window and actual included S4 quota with MEGA in writing. Do not size streaming capacity using 12 TB.
- MEGA's S4 Additional Terms include a Service Provider Exception for customers using S4 to provide services to their own end users. PacketPulse must obtain written MEGA approval explicitly covering its Member-facing recorded-course-media use and the associated takedown/abuse/compliance responsibilities **before production use**. Confirm whether Pro Lite is suitable or Business/Pro Flexi/another plan is required. S4 access being enabled is not proof that the service-provider use is authorised.
- S4 is not MEGA consumer Drive's zero-knowledge/UCE model. Include provider-managed encryption, key/credential custody, data location, access logging, takedown operations, end-user terms and indemnity in the security/contract assessment.

### Final project-completion assessment and handoff — MEGA S4

At the final project-completion handoff, Claude must provide the technical assessment and implementation evidence below. The Developer then independently reviews and validates the completed handoff:

1. Obtain the written Service Provider Exception approval and account/plan suitability confirmation from MEGA. Record exact scope, conditions, user-facing service allowance, takedown/abuse process, notice handling and liabilities.
2. Confirm plan quotas in writing: Cloud Drive versus S4, shared versus separate storage allocation, S4 egress formula/measurement period, fair use/overage/limits, API/request constraints, regional availability, price/tax/renewal/support/account recovery.
3. Implement a provider-neutral media-storage adapter. MEGA S4 is the first candidate, not a hard-coded permanent dependency. PacketPulse owns canonical media metadata and access decisions.
4. Prove private-bucket/IAM design, server-side credential storage, single/multipart uploads, interruption/retry/abort/cleanup, checksum validation, browser CORS and the chosen backend-mediated or presigned PUT/multipart upload path. S4 does not support presigned POST; do not use it.
5. Design around documented S4 multipart deviations: non-final parts at least 5 MB, consistent preceding part sizes, no re-upload of an uploaded part, and supported checksum headers. Do not assume full AWS S3 compatibility.
6. Prove byte-range/206 playback and seeking, short-lived signed GET expiry/renewal, authorization revocation, cache/CORS behaviour and concurrent playback. S4 GetObject does not support normal S3 versionId reads; use immutable application-level object keys and media revision records.
7. Define original preservation, probing/transcoding/packaging, rendition/thumbnail generation, caption/transcript association, player delivery and whether a separate CDN/gateway is needed. MEGA S4 is storage, not PacketPulse's media-processing or authorization layer.
8. Test security/privacy implications of non-UCE encryption, recording rights/participant-consent handling, India and expected Member-region latency, realistic concurrency, storage/egress headroom, monitoring/alerts and quota exhaustion recovery.
9. Define separate backup/restore and RMP-10 deletion controls, and demonstrate provider export/exit without changing course/lesson records.
10. Return a costed suitability comparison if MEGA's written approval, Pro Lite terms, S4 quota, performance or security controls do not meet requirements. Do not buy or create a production dependency by assumption.

The Developer independently validates the completed implementation after Claude's handoff. Product Owner approval is required for any alternative provider/plan commitment, material cost, change to privacy/consent/permission, or consequential user-facing change.

**Timing agreed with Product Owner:** The consolidated MEGA/S4 assessment and status update is scheduled for the end of project completion, after Claude's implementation/handoff package is available. It is not an immediate blocker for unrelated development. Keep storage integration provider-neutral during implementation; do not make S4 a production dependency or serve Member-facing media through it before all production gates are satisfied. MEGA purchase, written Service Provider Exception approval, plan/quota confirmation, proof of concept and independent validation remain outstanding. See the canonical [RMP-15 specification](rmp-15-learning-course-management.md) for the full decision and source references.

---
### RMP-09 session-policy change — Product Owner approved 24 December 2026

The 1-hour inactivity timeout has been removed for every account category. The 48-hour absolute lifetime remains. Activity does not extend the absolute lifetime; full reauthentication with registered email/password and required role-based MFA renews the session. Enforce absolute expiry, explicit logout and security-driven revocation server-side. Do not reintroduce a blanket idle logout. This is a deliberate deviation from NIST SP 800-63B-4 AAL2 inactivity (SHOULD ≤1 hour) and overall timeout (SHOULD ≤24 hours) recommendations, and from OWASP's recommendation to use both idle and absolute expiration. Do not claim AAL2 compliance/certification. Claude must assess/document idle-session risk and proportionate high-risk step-up controls, returning any new user-facing policy or consequential friction to the Product Owner.


### RMP-09 / RMP-23 — 10-minute session-expiry warning (Product Owner approved 24 December 2026)

Implement one in-app `session.expiry_warning` event per authenticated session at ten minutes before the server-recorded 48-hour `expires_at`. Display an accurate countdown in the active session and record the event in the canonical Notification Centre. The event is essential and cannot be disabled by optional preferences, but it is in-app only; it does not approve email, push, SMS, WhatsApp or browser push.

The warning must use server-authoritative expiry and event idempotency, be scoped to the exact session, synchronise same-session tabs without duplicates, and resolve/supersede when the user completes early full reauthentication. Reconcile backgrounded/offline tabs on resume/reconnect; show actual remaining time or route to sign-in if already expired. Dismissing or saving does not extend the session. At expiry, invalidate without grace period.

Integrate with RMP-15/16/17: contextual save/checkpoint only where an existing supported action is available; claim saved only after server confirmation; preserve confirmed persisted work. Session expiry is not lesson completion, lab result or assessment submission. Never auto-submit/score an assessment; preserve attempt/outcome history and respect the assessment's separate published time/attempt rules. No generic save-all action.

Acceptance evidence must cover: exactly 10-minute trigger; one event per session; idempotent scheduler/retry; multi-tab and multiple-session isolation; countdown clock drift; browser suspension/offline; early reauthentication and warning suppression/resolution; notification preference behavior; accessible banner and focus; contextual save confirmation; unsaved-state warnings; submission/expiry race; absolute expiry and direct API denial; persisted-work recovery after reauthentication; and no hidden expiry grace period.

## 7. Cross-RMP implementation principles

These principles apply across RMP-03, RMP-09, RMP-11, RMP-12 and RMP-27:

1. **No implied permissions:** Role names do not automatically grant extra module access or data scope.
2. **Server-side enforcement:** Hiding a button or field in the UI is not authorization. Enforce role, account state, action, record scope and consent on the server.
3. **Least privilege:** Start with the smallest useful permission and add scope only after an explicit approval.
4. **Auditability:** Record approvals, reviews, permission changes, financial status changes and revocations with actor and timestamp.
5. **Separate policy from implementation:** The developer may propose how to implement a requirement, but Community Admin approves the product and business rule.
6. **No silent closure:** Keep the relevant RMP marked open/partially resolved until the owner decision is recorded and the canonical matrix/product/flow documentation is updated.
7. **Requirements are not implementation evidence:** A written rule is not proof that the application enforces it. Test the actual routes, APIs, database policies, storage and runtime behaviour.

## 8. Suggested meeting agenda

| Agenda item | Desired outcome |
|---|---|
| RMP-03 | Validate implementation approach and acceptance evidence for owner-approved Volunteer/CA governance |
| RMP-09 | Agree initial Member fields, later profile fields and role-request form fields |
| RMP-11 | Complete remaining event/evidence decisions and review scoring normalization and freshness target; approved score weights remain 30/40/25/5 |
| RMP-12 | Assign developer to return provider/architecture comparison; identify owner decisions that must follow |
| RMP-27 | Claude delivers the full technical design and implementation within approved constraints; return only reserved product-policy decisions to the Product Owner. The Developer independently reviews and validates the completed handoff at the end |
| Documentation | Record accepted decisions, rejected alternatives, owner and date; update canonical documents only after approval |

## 9. Decision record template

Complete this section during or immediately after the meeting. “Accepted” must mean explicitly approved by Community Admin, not merely technically feasible.

| RMP | Decision / agreed default | Owner | Developer action | Status |
|---|---|---|---|---|
| RMP-03 | Approved specification dated 4 December 2026 | Community Admin | Implement and validate approved Volunteer/CA governance, access control, reminders, audit trail and recovery | Resolved — implementation validation pending |
| RMP-09 | Owner-approved baseline dated 4 December 2026; remaining owner questions are listed in the dedicated RMP-09 specification | Community Admin | Implement the canonical field/authentication contract; return remaining role-specific and security-parameter questions | Partially resolved — baseline approved |
| RMP-11 | Learning, Practical Lab and Assessment events; resource-contribution workflow; seven subject categories; quality gates, six review dimensions, type-specific minimums, three review outcomes and rights-evidence policy approved 10 December 2026; scoring/dashboard decisions remain open | Community Admin | Return resource review and rights-evidence implementation workflow/schema, permissions, private evidence storage/access, safe upload handling, event persistence, idempotency/deduplication, retry handling, score mapping and dashboard/freshness technical assessment | Partially resolved |
| RMP-12 | To be completed after provider/architecture review | Community Admin | Return provider comparison, architecture, costs, risks and test plan | Open |
| RMP-27 | Cross-module governance baseline approved 21 December 2026; delivery and UX rule approved 22 December 2026. Claude owns the technical solution and implementation; ordinary users must not see internal automation mechanics | Community Admin | Claude: complete technical design, implementation, tests, traceability, security/privacy evidence and operational handoff. Developer: independently review and validate the completed implementation, return findings to Claude and revalidate fixes. Product Owner: decide reserved policy/privacy/permission/provider/cost questions only | Partially resolved — baseline approved; Claude delivery and final Developer validation pending |

### Required close-out after the meeting

- Record the decision, rationale, alternatives considered, owner and decision date for each RMP.
- Mark each item resolved only when its outstanding owner decisions are explicitly accepted.
- Update the Role × Module × Permission Matrix and any affected Product Guide/User Flows sections.
- Convert accepted decisions into developer tickets with acceptance criteria and test cases.
- Keep implementation/validation status separate from the requirements decision status.

## 10. Canonical references

- [Role × Module × Permission Matrix](role-module-permission-matrix.md) — current RMP status register and permission requirements.
- [RMP-03 — Volunteer & Community Admin Governance](rmp-03-volunteer-community-admin-governance.md) — owner-approved requirements and implementation acceptance checks.
- [RMP-09 — Registration, Profile, Login & Account Recovery](rmp-09-registration-profile-authentication.md) — single source of truth for Member registration, profile fields, login and recovery.
- [RMP-27 — Automation & Workflow Governance](rmp-27-automation-workflow-governance.md) — owner-approved cross-module baseline, Claude technical/implementation ownership, seamless end-user UX and final Developer validation.
- [Product Guide](../docs/product.md) — product scope and confirmed policies.
- [Users, Screens & Page Flows](../docs/user-flows.md) — workflow and screen behaviour.
- Notion [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11).
- Notion [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c).

**Current status:** RMP-03 is resolved at the requirements level (owner-approved 4 December 2026); implementation and security validation remain pending. RMP-05 Decisions 1, 2 and 3 (Approved-status eligibility, resetting recruiter visibility to OFF after any loss of Approved status, and full professional-profile visibility for authorised HR after Member opt-in) were owner-approved on 7 December 2026. RMP-05 application-level enforcement evidence remains outstanding. RMP-09 remains partially resolved for authentication/recovery parameters and implementation validation; RMP-11 remains partially resolved; Learning milestone, Practical Lab and Assessment event rules, plus the Member resource-contribution review/publication workflow and Approved-Member-only audience, were owner-approved on 10 December 2026. Supported file formats/technical upload handling, implementation of the owner-approved source/attribution/licence/permission/authority-to-share policy, review-record implementation and scoring/dashboard details remain open; RMP-12 remains open/partially resolved pending developer review; RMP-27 is partially resolved after the 21 December 2026 governance-baseline approval and 22 December 2026 delivery/UX clarification. Claude owns technical design and implementation; the Developer's independent validation follows at the end. Reserved Product Owner decisions remain open. Recommendations for unresolved items remain recommendations, not owner approvals.

## Owner decision update — 23 December 2026

The Product Owner approved additional product-policy baselines in RMP-15, RMP-16, RMP-17, RMP-18, RMP-19, RMP-23, RMP-24 and RMP-26. Their canonical Git specifications carry the full decisions and remaining-open registers. These RMPs are **PARTIALLY RESOLVED**, not fully resolved: policy baselines are approved, while technical design/implementation, legal review and independent validation remain outstanding.

### Current decision boundaries

- **RMP-15:** D1–D8 and D7A–D7D remain confirmed. Voluntary path migration, impact preview, evidence-preserving progress mapping, material course-versioning, archival, prerequisite and persisted-completion rules are additionally approved. Detailed mapping and implementation remain open.
- **RMP-16:** Logical-only lab boundaries, repeat practice, evidence-preserving reset/resume, deterministic validation, no hidden lab score/automatic skill award, rights/provenance and no unapproved paid gate remain CONFIRMED. Product Owner scope approved 27 December 2026: IOS/IOS-XE-style logical router/L2-L3 switch; FortiOS-style logical firewall; Linux networking endpoint; Windows PowerShell networking endpoint; logical DHCP/DNS service objects; P1 IPv4/VLAN/access-trunk/SVI/inter-VLAN/static-default/single-area OSPF/ARP-MAC/ACL/basic firewall/SNAT-PAT/DHCP/DNS/logical diagnostics; and six P2 capabilities in the same full production release—basic STP/RSTP, EtherChannel/LACP, multi-area OSPF, basic eBGP, logical IPsec site-to-site and provider-neutral VPC/VNet. P3 specialist capabilities and additional vendors are outside the initial supported matrix. Product Owner decisions 30 December 2026: no NTP object, no wireless SSID/VLAN mapping and no EVE-NG conversion importer requirement in the first release; native PacketPulse authoring/manual authoring is the initial path; future EVE-NG conversion needs separate scope approval and must remain conversion-only; Packet Tracer native import stays disabled. Claude owns technical feasibility/design/implementation; Developer independently validates. Remaining work is technical schema/CLI/protocol/compatibility, resource/evidence/retention/support, implementation and validation—not further owner scope decisions except any material change Claude identifies.
- **RMP-17:** Assessment types, assessment-specific rubrics/attempt rules, scoped authoring, no universal threshold, fair handling of technical failure, appeals, proportionate integrity, no blanket invasive proctoring, separate skill/credential types and minimum public verification are approved. On 24 December 2026, the hierarchical skill taxonomy structure and four-level competency framework (L1 Foundation, L2 Working, L3 Advanced, L4 Expert) were also approved. The initial skill catalogue, per-skill competency/evidence criteria, item/security schema, scoring implementation and credential details remain open.
- **RMP-18:** Forum-first technical Q&A is confirmed; native social groups and WhatsApp sync are out of scope. Question lifecycle Draft → Open → Closed → Archived; resolution Unanswered/Answered/Solved is separate; single-level comments; one owner-selected accepted answer; positive-only withdrawable Helpful votes; approved report/moderation/appeal workflow and strict public/private access. On 25 December 2026, the Product Owner also confirmed published-content withdrawal/removal/archival policy: authors may request removal of their own published questions/answers/comments for review; archive only Closed questions, by CA or exact active RMP-08 Admin grant; archive retains same audience and is restored to Closed; permanent removal requires CA final authority, with Admin execution only under explicit exact-action/record grant; Volunteers never permanently delete; no visible tombstone, `[Content removed]` label, placeholder or stub; omit approved-removed items entirely from Member/public-facing surfaces; review dependent answers/comments individually rather than cascade-delete all; clear accepted answer after hide/removal/material technical edit and require explicit re-acceptance; generic Former Member attribution for lawfully retained contributions after account deletion; restricted content-removal ledger replay before backups/replicas return to service. RMP-10 remains unchanged for account deletion (CA approval, live profile removal, existing 90-day deletion audit/backup boundaries, deletion replay before restore, CA-only human retained-record/restore access). No fixed retention period is newly approved for individual posts/report evidence; Claude maps all content/media/index/cache/notification/evidence/backup stores to RMP-10 and returns conflicts to PO. Claude implements only the confirmed policy; Developer independently validates. On 30 December 2026, Product Owner confirmed the normal CA-subject complaint route: assign it to another available, active, non-conflicted CA; the subject CA recuses from assignment, case/evidence access, review, direction, decision and appeal. This uses existing CAs, not an external reviewer or new role; assignment and access are audited. If every other active CA is unavailable/conflicted, keep the case Escalated to CA; do not assign it to the subject CA to meet the approved target. The 8/12-day targets remain the normal internal targets, and the exceptional no-eligible-reviewer state may produce a recorded SLA breach. On 31 December 2026, Product Owner confirmed the fallback mechanism: a pre-approved pool of at least two independent reviewers, not a permanent PacketPulse role and with no standing access, is used when no other active CA is eligible. Reviewer access is temporary, case-scoped, requires acceptance plus conflict/confidentiality checks, is audited and revoked after the assignment/appeal work ends subject to RMP-10. The reviewer may investigate, hear parties, examine necessary evidence, record findings and issue a reasoned case report; no general COC/Finance/HR/admin or CA permission authority is granted. The reviewer’s finding on facts established and whether policy was breached is the authoritative first-instance case finding, using Substantiated/Partially substantiated/Unsubstantiated/Inconclusive with reasons and evidence record, subject to the applicable appeal. Corrective-action/sanction recommendations are advisory only. A finding does not itself suspend/remove a CA or change CA grants. Product Owner decision confirmed 1 January 2027: the initial CA account identified in RMP-03 Section 8.2 is the primary authority to decide and execute proportionate CA suspension, removal or CA-permission changes arising from a Substantiated or Partially substantiated finding when available and non-conflicted. The initial CA records a separate reasoned decision and full audit. **Exceptional two-founder fallback — CONFIRMED 2 January 2027:** if the initial CA is the subject, materially conflicted, recused or unavailable within the case decision period, at least two of the three configured founder identities in RMP-03 Section 8.3 may jointly decide and execute only the consequence. Approvals must be from two distinct, independently authenticated and non-conflicted people; the initial CA is excluded when the initial-CA trigger applies, and any founder who is complainant/respondent/witness/materially involved or otherwise conflicted recuses. Both founders review the authoritative independent-review finding, affected CA response and proposed consequence; they do not investigate or alter the finding. **CONFIRMED initial-CA response timer (2 January 2027):** for a `Substantiated` or `Partially substantiated` finding when the initial CA remains eligible, start a 48-hour elapsed-calendar-hour consequence timer only when the complete package (authoritative finding, material evidence, affected CA response and proposed consequence) is available in the restricted COC queue and the canonical in-app notice is available. Record UTC start/due timestamps. Send one in-app Notification Centre reminder at 24 hours, deduplicated per case/decision window. No external email provider or channel is selected or required by this decision. A reasoned consequence decision, including reasoned no further action, must be recorded by 48 hours; opening/acknowledging the package or an incomplete draft does not stop the timer. If no reasoned decision exists at expiry, automatically activate the restricted two-founder queue for this case only. Complaint-subject/conflict/recusal or documented unavailability known to prevent action within the full 48-hour window triggers immediate fallback without waiting. A verified platform fault blocking access pauses the timer only for the verified outage; ordinary delay, weekends and holidays do not extend it. Expiry never auto-sanctions or closes the report. The timer does not pause/reset/extend the separate 8-day report-disposition target; the reviewer finding is the report disposition and the consequence is a linked governance action. Record trigger/eligibility, conflicts/recusals, both approvals/authentication, response, rationale/proportionality, exact consequence, effective time, duration/review, notification and audit. This is separate from emergency CA access recovery and grants no general CA powers. Product Owner decision 31 December 2026: each reviewer appointment and periodic revalidation requires at least two approvals from the three configured founder identities, representing two distinct people, independently authenticated under RMP-03. Implicated, conflicted or candidate founders recuse and cannot count. Maintain at least two eligible reviewers; if two eligible non-conflicted founder approvals are unavailable, do not complete the appointment/revalidation. Reviewer-pool appointment/revalidation is a separate authority from emergency CA recovery. The distinct 2 January 2027 exception permits two non-conflicted founders to decide only the CA consequence when the initial CA cannot act; it does not authorise founders to investigate or decide the complaint's factual/policy finding. Still OPEN: reviewer-pool member removal authority and appointment term/revalidation cadence; case assignment/selection authority and exact independent appeal route/reviewer assignment for a reviewer finding; safeguards if fewer than two non-conflicted founders are available; and fallback if all pool members are conflicted/unavailable. RECOMMENDED, not approved: use recorded availability/rotation for case assignment and a different pool reviewer for appeal. On 31 December 2026, Product Owner approved the internal decision targets: report disposition within 8 calendar days (8×24 hours) from server-recorded report submission; appeal determination within 12 calendar days (12×24 hours) from server-recorded appeal submission. Affected Members have 7 calendar days (7×24 hours) to file a formal appeal. The filing clock starts only when the decision notice is available in the canonical in-app Notification Centre and the secure appeal-only route is available; use UTC, exact deadline inclusive. Restrictions must not block the appeal-only route. A verified platform fault extends the filing window by the unavailable period or the appeal is accepted as timely. CA may accept a late appeal for a reasonable, documented exceptional ground. One formal appeal per decision; further reconsideration needs material new evidence or exceptional circumstances and CA approval. Reporter reconsideration based on material new information is separate and privacy-limited. Permitted grounds include factual error, omitted evidence, policy misapplication, disproportionality, procedural error or material new evidence; arbitrary attachments remain disabled. Urgent reports retain prompt triage/immediate reversible containment. No auto-close on target breach; record reason, escalate, preserve the case and give privacy-safe status updates. Public guaranteed-SLA publication is conditional on CA roster/queue/notification/monitoring/appeal-independence and operational-capacity verification. The earlier no-SLA position is superseded. The Product Owner confirmed on 31 December 2026 that appeal filing does not automatically suspend/reverse/vary the action; it remains in force pending decision. A non-conflicted CA with required authority may grant narrow, reversible/time-bounded interim relief only after independent documented risk assessment: a reasonable basis the action may be incorrect/disproportionate and no material safety/security/community risk. The original decision-maker cannot decide the appeal or approve own interim relief. Urgent safety/security containment remains unless an authorised non-conflicted CA explicitly changes it after risk assessment. Record evidence, rationale, scope, duration/review point, decision-maker, timestamp and audit trail. Final appeal outcome remains separate. Claude implements relief permissions/state/audit/review; Developer independently validates. Remaining technical/operational work OPEN: RMP-10 report-evidence/content retention/deletion/export/backup map; legal/controller review of contribution retention/Former Member attribution; detailed UX/queue/grant configuration; incident runbook/any applicable external reporting duty; rate-limit/duplicate-handling/notification implementation; operational readiness validation and security/implementation validation.
- **RMP-19:** The 23 December 2026 mentoring/session/event policy baseline is CONFIRMED: CA-appointed/scoped Mentors; no automatic matching; Member requests/selects only already-assigned Mentors; in-product scheduling with explicit timezone; secure participant-only external links; disclosed configurable cancellation rules/no automatic penalties; attendance separate from booking; private Mentor notes; explicit event audience; and no paid sessions before RMP-20/RMP-12. Claude owns timezone/concurrency, booking states, attendance exceptions, retention, safeguarding integration, accessibility, notifications and permission design; Developer validates after handoff.
- **RMP-23:** The 23 December notification baseline and 24 December session-expiry warning are CONFIRMED. Member-to-Member DMs, group chat, read receipts and general attachments are excluded. Verified email may carry essential notices; SMS/WhatsApp/push remain disabled until separately approved. Claude owns event catalogue, provider comparison, delivery/retry/idempotency, retention, preferences, inbox and session-warning implementation; provider/channel/SLA changes return for Owner approval.
- **RMP-24:** One permission-filtered COC with the approved functional areas, strict grants, CA-only-by-default internal notes, RMP-11 analytics constraints, separate Finance boundary and Claude-owned implementation IA are approved. Routes, queues, record models and operational details remain open.
- **RMP-26:** The 18+ initial product boundary remains CONFIRMED. Product Owner decision 30 December 2026: no extra age check and no DOB/identity-document collection solely for the 18+ boundary during internal hobby/testing/prototype/synthetic-data use. Before public registration with real users or a concrete age-triggering feature/market, revisit actual requirements and the minimum proportionate approach. This is not legal sign-off. Actual data-flow mapping, policy wording, retention and applicable obligations remain open; broad multi-country review remains deferred.

### RMP-17 — Skill taxonomy and competency framework (Product Owner approved 24 December 2026)

Confirmed framework: **Technical Domain → Discipline / Subject Area → Canonical Skill → Observable Competency Statements**. Four common levels: **L1 Foundation, L2 Working, L3 Advanced, L4 Expert**. Levels apply independently to each canonical skill and require skill-specific observable criteria and evidence; do not create an overall averaged IT competency score or equate a skill level with job seniority, experience years or Member category.

RMP-07's seven approved IT job families are recruitment classifications only. Claude may map canonical skills to relevant job families/designations for discovery, but must not make the skill taxonomy identical to the recruitment list or use it to restrict learning topics. Learning may include related software/scripting/programming content without expanding pure software/application-development recruitment scope.

The seven top-level initial learning domains are CONFIRMED by the Product Owner on 24 December 2026: Network Engineering & Connectivity; Network Security & Secure Access; Systems & Compute Infrastructure; Virtualisation, Storage & Data-Centre Operations; Cloud & Platform Infrastructure; Infrastructure Automation, DevOps & SRE; IT Support, Endpoint & Service Operations. A refined RECOMMENDED catalogue v0.2 is recorded in RMP-17: proposed stable-ID scheme, 52 candidate canonical skills with scope boundaries, 22 proposed core skills for detailed design, four anchor L1–L4 examples, evidence-route safeguards, RMP-07 crosswalk and RMP-15/16/17/RMP-11 boundaries. **Developer review assignment:** the Developer reviews all 52 candidates and 22 core priorities against approved learning scope, RMP-16 P1/P2/P3 feasibility and RMP-17 evidence rules; returns additions/removals/merges with reasons, final proposed ID registry/lifecycle, per-skill L1–L4 criteria and acceptable evidence, assessment/rubric mappings, and a report on skills/levels without valid evidence routes. Explicitly distinguish PacketPulse logical network simulation from real VM, cloud, endpoint, hypervisor or arbitrary-script execution; do not invent lab support or use unsafe execution to close a catalogue gap. Identify duplicates, overlaps, prerequisites, missing coverage and recommended complete production-release coverage. The Developer reports findings and recommendations directly to the Product Owner; the Developer does not approve catalogue content or change the seven confirmed domains. The 52 candidates and 22 core subset remain RECOMMENDED/OPEN, not approved inventory or release commitment. Following Product Owner approval of detailed scope, Claude owns technical architecture/design and implementation; the Developer independently validates the completed implementation and reports validation to the Product Owner. Do not reopen or rename the seven confirmed domains without a separate change proposal and approval. Do not adopt SFIA, NICE or another external framework without separate Product Owner approval. Course/lab completion, self-declaration, job titles, years of experience, external certificates or AI suggestions alone must not create verified skills.

The Product Owner must approve the detailed catalogue and any external-framework adoption. For RMP-17, the Developer performs the pre-approval technical review and reports directly to the Product Owner. After approval, Claude owns technical design/implementation; the Developer independently validates after handoff.

### Delivery ownership and gate correction

Claude owns technical architecture/design, application implementation, implementation-side tests, implementation evidence and handoff within confirmed scope. **RMP-17 exception:** the Developer performs the pre-approval technical review of the recommended skill catalogue as recorded in the RMP-17 decision above and reports directly to the Product Owner; this is not a transfer of application implementation ownership. Other technical assessment/design tasks remain Claude-owned unless explicitly assigned otherwise. After Claude completes implementation/handoff, the Developer independently reviews and validates the implemented product and evidence, returns implementation findings to Claude for correction, revalidates fixes and reports the validation result directly to the Product Owner. Product Owner decisions remain reserved for policy, permissions, privacy/consent, provider/channel, material cost, core technology and consequential user-facing changes.

No new application implementation or independent validation is claimed by this documentation update. The separate application repository context-complete gate remains mandatory; once satisfied, Claude begins confirmed work without another kickoff approval.
