# RMP-26 — Community Policies, Privacy Notices & Trust

**Status:** PARTIALLY RESOLVED — initial product-policy baseline owner-approved 23 December 2026; legal review, OPEN-20 and implementation validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 23 December 2026  
**Scope:** Community standards, privacy and data-use notices, consent records, policy lifecycle, user rights, moderation review and trust communications.

## 1. Purpose and production importance

Define how PacketPulse explains its rules, handles personal information, records consent and maintains a safe technical community. Trust requirements must be visible in the product flows, not treated as footer-only documentation.

This RMP is a product-governance and requirements draft, not legal advice, a legal compliance certification or final binding Terms/Privacy wording. Applicable legal counsel review remains required before publishing binding terms or launching features that depend on unresolved legal choices.

## 2. Existing constraints and blockers

- The Product Guide requires privacy, consent, explainability, appealability and reversibility to be designed into workflows.
- RMP-10 controls export, deletion and retention; RMP-13 governs public JD redaction; RMP-11 governs analytics and Member-facing leaderboard disclosure; RMP-06/RMP-08 govern permissions and content authority.
- The current Users, Screens & Page Flows document records an OPEN-20 legal sign-off production blocker for the age-related registration rule. Its current flow specifies an 18+ prototype gate and blocks under-18 users, while production legal sign-off remains outstanding. Do not present the prototype rule as a final legal determination.
- Resource rights/attribution and restricted permission evidence are already addressed by the owner-approved RMP-11 Resource Library rules. RMP-26 must link to and preserve those rules rather than replace them.

### Recommended 20-country jurisdiction review shortlist — RECOMMENDED

The following is a prioritised country-level legal-review pool for potential service availability and future market entry. It is not a claim that these jurisdictions are risk-free, legally equivalent, or approved for launch. This is a curated shortlist, not a numeric ranking.

**Core markets already identified by the Product Owner**
1. **India** — primary legal-review market, based on the Product Owner's estimate that approximately 90% of expected users are in India and that the community organisers are based in India.
2. **United States** — additional known market; assess applicable federal requirements and state-by-state privacy, consumer, age-assurance and online-safety requirements.
3. **Brazil** — additional known market; specifically assess the ECA Digital, its territorial/likely-access scope, child and adolescent safety duties, and age-assurance requirements. The approved 18+ product boundary must not be treated as a substitute for this legal assessment.

**Recommended additional candidate markets**
4. Denmark  
5. Norway  
6. Finland  
7. Sweden  
8. Iceland  
9. Luxembourg  
10. Netherlands  
11. Germany  
12. Ireland  
13. Estonia  
14. Switzerland  
15. United Kingdom  
16. Canada  
17. Australia  
18. New Zealand  
19. Japan  
20. Republic of Korea (South Korea)

**Selection basis:** The shortlist uses several separate indicators rather than a single "trusted country" rating: the World Justice Project Rule of Law Index 2026; Freedom House Freedom on the Net 2025; the International Telecommunication Union Global Cybersecurity Index 2024; the EU/EEA GDPR framework; and the European Commission's current adequacy decisions for specified international personal-data transfers. The WJP's 2026 top five are Denmark, Norway, Finland, Sweden and Luxembourg. GDPR applies throughout the European Economic Area. The Commission's adequacy list includes Japan, New Zealand, the Republic of Korea, Switzerland and the United Kingdom; Canada's decision is limited to commercial organisations, and the United States decision is limited to organisations participating in the EU-US Data Privacy Framework. An adequacy decision is a data-transfer determination for its defined scope, not a general country-safety certificate or approval for PacketPulse.

Reference indicators:
- [World Justice Project — Rule of Law Index 2026](https://worldjusticeproject.org/news/wjp-rule-law-index-2026-global-press-release)
- [Freedom House — Freedom on the Net 2025](https://freedomhouse.org/report/freedom-net/2025)
- [ITU — Global Cybersecurity Index 2024](https://www.itu.int/epublications/publication/global-cybersecurity-index-2024/)
- [European Commission — EU data-protection legal framework](https://commission.europa.eu/law/law-topic/data-protection/legal-framework-eu-data-protection_en)
- [European Commission — Adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)

**Mandatory release gate:** Keep every listed jurisdiction at RECOMMENDED / legal review required. Before enabling registration, marketing, recruitment, payments or other locally relevant services in a country, qualified counsel must assess the actual legal entity and controller, territorial scope, privacy and data-subject rights, cross-border transfers and localisation, age/child-safety rules, intermediary/platform and content duties, consumer and marketing rules, recruitment/employment obligations where applicable, intellectual property, taxes/payments where applicable, required local contact/representation, language/accessibility and incident-response duties. The Product Owner must separately approve the country for launch after receiving the written assessment. The shortlist itself does not authorise market entry.

This is a jurisdictional market-entry control, not a nationality-based trust rating. Do not approve, reject, rank or restrict an individual Member solely because of nationality or residence in one of these countries. The product's approved 18+ initial scope remains a product decision and does not remove the need to assess local child-safety or age-assurance law.

## 3. Recommended policy inventory

Maintain separate, versioned policy documents or policy sections for:
1. Terms of use and platform participation conditions.
2. Privacy notice and personal-data handling.
3. Community guidelines and acceptable-use rules.
4. Content submission, rights, attribution and removal process.
5. Consent and recruiter visibility explanation.
6. Data retention, export, account deletion and backup handling.
7. Cookies, analytics and optional communications where applicable.
8. Reporting, moderation, appeals and safety escalation.
9. Age eligibility and any guardian/under-18 handling, only after legal review.

Do not combine all policies into one vague acceptance checkbox. Explain the purpose and consequence of each material consent or acknowledgement in the relevant workflow.

## 4. Consent and policy acknowledgement

**Recommended baseline:** record the exact policy/notice version, user/account, action (accepted, acknowledged, opted in/out), timestamp, collection context, locale where supported and evidence of the UI wording shown. Preserve prior acceptance records when a policy changes.

Distinguish:
- acceptance required to create/use an account;
- acknowledgement of community conduct rules;
- optional consent such as recruiter visibility;
- optional communication preferences;
- author declarations or rights permissions for submitted content.

Do not treat a policy update as blanket consent to a new use of data. For materially changed purpose, disclosure or user rights, define whether renewed consent or acknowledgement is required after legal review.

## 5. Privacy and transparency requirements

For every important personal-data category, document:
- purpose and lawful/approved product need;
- source and collection point;
- fields and sensitivity;
- intended audience and role/record scope;
- whether optional or required;
- retention/deletion rule and backup implications;
- disclosure/export destinations;
- user controls and support route.

The product should explain profile visibility and recruiter access before opt-in; keep Pending/Approved status effects explicit; avoid public exposure of CVs, contacts, compensation, employer/client details and internal notes; and maintain server-side access checks. Data minimisation applies to notifications, search indexes, logs, analytics and backups, not only visible pages.

RMP-10 remains the source for export/deletion/retention execution, including CA approval and the 90-calendar-day purge rule for deletion-related audit/security records and affected backups. Do not redefine it here.

## 6. Community safety, reporting and appeal

Provide clear reporting routes for harassment, spam, impersonation, unsafe technical advice, exposed secrets, copyright/rights complaints and unauthorised personal information. Explain what information is collected, who can review it, possible outcomes and how a user can appeal or request reconsideration.

Moderation authority must follow RMP-03 and the active RMP-06 grant. Volunteers cannot permanently delete content or impose account sanctions. Preserve evidence proportionately, restrict reporter identity and private notes, and document emergency escalation. Avoid promising a response time until the operating model is approved.

## 7. Policy lifecycle and governance

Recommended lifecycle: Draft → Product/Privacy Review → Legal Review where required → Owner Approved → Published/Effective → Superseded/Archived.

Every version should identify policy owner, version, effective date, change summary, audience, required acknowledgement, review trigger and related product flows. Keep prior versions accessible for audit, but do not keep a superseded notice presented as current.

The Community Admin retains global governance authority. Routine wording/layout implementation may be delegated only within approved constraints; changes to data use, consent, privacy, legal position, permissions or consequential user expectations require explicit owner approval and any required legal review.

## 8. Recommended acceptance criteria

1. Users can access current policies before and during relevant signup/use flows.
2. Material optional consent (for example, Open to recruiters) is separate, understandable and revocable according to its approved rule.
3. The system records the exact policy/consent version and event needed to evidence the user's action.
4. Privacy notices accurately describe actual product behaviour; no unsupported security or compliance guarantees appear.
5. Public pages, search, APIs, notifications and caches enforce the existing privacy boundaries.
6. Users can find reporting, support and appeal routes appropriate to the action.
7. Policy changes preserve prior versions and identify whether re-acknowledgement is required.
8. RMP-10 export/deletion/retention and RMP-13 JD privacy are referenced rather than contradicted.
9. OPEN-20 remains blocked from production closure until the required legal assessment and owner disposition are recorded.
10. Product, legal and developer review evidence is recorded separately from documentation completion.

## 9. Open decisions and legal/developer review

OPEN: exact legal entity/controller and contact details; applicable jurisdictions; age eligibility and under-18 handling; privacy notice content and data/legal basis; cookie/analytics controls; policy retention and acceptance evidence; content licence/permission terms; moderation appeal and emergency escalation; report retention; data-subject request process; breach/incident communication; legal review owner and sign-off evidence; language/localisation; accessibility of policy/consent flows.

Legal counsel should determine applicable legal obligations and review binding wording. Developers should map actual collection, processing, access, exports, logs, backups, third-party processors and deletion behaviour against the notice. Do not declare compliance from this document alone.

## 10. Change control

All proposed policy structures and workflow defaults remain OPEN. OPEN-20 legal sign-off remains an explicit production blocker until resolved through the proper review. This document does not approve final legal terms, privacy wording or implementation.

## Product Owner decisions approved — 23 December 2026

The Product Owner approves the following initial product-policy baseline. It is not a legal opinion, final legal terms or a compliance certification.

1. **Initial age eligibility:** The initial production-release product boundary is 18+ registration. Do not build an under-18 registration, guardian or parental-consent journey into this release. This is a product-scope decision pending legal counsel's review of the actual legal entity, activities, launch jurisdictions and release date; it must not be represented as a universal legal requirement or as completed legal sign-off.
2. **OPEN-20 blocker:** Age eligibility and related legal/privacy review remain a production blocker until qualified legal counsel provides a written assessment and the Product Owner records the final disposition. If counsel identifies a different obligation or required control, return it to the Product Owner; do not silently alter eligibility or collect more identity data.
3. **Policy separation:** Maintain distinct, versioned Terms of Use, Privacy Notice and Community Guidelines/Acceptable Use. Rights/attribution, consent, retention/deletion and optional communication settings must be explained in their relevant policy/workflow rather than bundled into one vague acceptance checkbox.
4. **Consent separation:** Keep mandatory account acceptance separate from optional Open to Recruiters consent, optional communication preferences and content-owner/authority-to-share declarations. Do not treat one consent as permission for an unrelated purpose. Record the exact version, user/account, action, timestamp and collection context.
5. **Data transparency:** Maintain a data inventory for each material data category covering purpose, source, sensitivity, required/optional status, audience/role scope, retention, disclosure/export, deletion and third-party recipients. The published notice must match observed product behaviour.
6. **Age assurance minimisation:** Use the least intrusive age-assurance mechanism that legal counsel approves. Do not collect or retain full identity documents or exact date of birth solely because an age gate exists without a documented, approved need and retention basis.
7. **Content rights:** A submitter must declare ownership or authority to share original, collaborative, employer/client-created or third-party material and provide relevant attribution/licence/permission evidence where applicable. PacketPulse receives only the limited hosting/display permission expressly described in counsel-reviewed terms; Member ownership is not transferred by default.
8. **Safety and appeals:** Provide reporting and appropriate appeal/reconsideration routes. Keep reports, review, moderation decisions, appeals and emergency escalation distinct and auditable. Authority follows RMP-03 and active RMP-06 grants. Do not promise an operational response SLA until approved and staffed.
9. **Data rights and incidents:** Design access/correction/deletion requests, retention evidence, incidents and breach communications against counsel-confirmed jurisdictional duties and RMP-10. Do not publish unsupported legal/security guarantees or commit to unverified timelines.
10. **Analytics and cookies:** Do not introduce non-essential tracking, behavioural profiling or targeted advertising without prior privacy/legal assessment, an approved purpose and required user controls.
11. **Accessibility and language:** Policy and consent flows must be mobile-usable, accessible and understandable. Localisation follows approved launch jurisdictions/languages.

**Remaining OPEN / legal and technical work:** legal entity/controller/contact details; confirmed launch jurisdictions; written age-eligibility/legal review and OPEN-20 closure; final notice/terms wording and data/legal bases; applicable cookie/analytics rules; exact retention/acceptance evidence and data-subject request handling; content licence wording; report/appeal/emergency escalation details; breach/incident process; localisation and accessibility validation; and developer mapping of actual data collection, processors, APIs, logs, backups, exports and deletion behaviour. No compliance conclusion or implementation validation is recorded by this addendum.
