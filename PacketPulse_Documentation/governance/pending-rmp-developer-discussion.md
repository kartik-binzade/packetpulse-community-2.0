# PacketPulse 2.0 — Pending RMP Developer & Internal Team Discussion Brief

**Document status:** Discussion draft — recommendations are not owner-approved policy  
**Prepared:** 3 December 2026  
**Owner for final decisions:** Community Admin / Product Owner  
**Audience:** Developer, Community Admin, internal operations and relevant reviewers  
**Purpose:** Explain every currently open or partially resolved RMP, recommend practical defaults, and prepare the decisions and technical questions needed before implementation.

> **Important:** This brief does not close or change any RMP. The Role × Module × Permission Matrix remains the current source of truth for requirement status. Items marked **Confirmed** are already documented as owner-confirmed or established requirements. Items marked **Recommendation** are proposals for discussion. They become policy only after Community Admin explicitly accepts them and the canonical documentation is updated.

## 1. Executive summary

The current permission matrix identifies four remaining items:

| RMP | What it is about | What is already settled | What remains open |
|---|---|---|---|
| RMP-03 | Mentor / Instructor and Volunteer / Moderator role lifecycle | Mentor / Instructor eligibility and approval; Volunteer / Moderator eligibility and limited initial duties | Volunteer onboarding, review checkpoints, renewal/revocation, and criteria for adding moderation powers |
| RMP-09 | Mandatory fields by role and registration stage | Separate email and phone OTP; disposable-email controls; optional resume parsing; Admin review and LinkedIn cross-check where visible | Exact mandatory fields at registration and at later profile-completion stages, including by role |
| RMP-11 | Meaningful Member activity and Community Admin activity view | 21-day rolling window; four activity categories; real-time platform-wide view for Community Admin; no raw-click metrics, composite score or public leaderboard | Exact qualifying events, evidence/quality rules, deduplication and whether any category weighting is needed |
| RMP-12 | Finance, payment collection, transaction ledger and records | Community Admin owns Finance; optional read-only Admin dashboard grant; gateway-based automated payment verification; external transaction entry; invoice/document email requirements | Provider, payment methods, integration and reconciliation design, invoice/tax implementation, exception/refund handling and other finance operations |

**Recommended order of discussion**

1. Agree the role lifecycle and moderation boundary for RMP-03.
2. Approve a two-stage registration/profile model for RMP-09.
3. Agree a small, evidence-based event catalogue for RMP-11, without a score or ranking.
4. Ask the developer for a payment-provider and architecture comparison for RMP-12; Community Admin then makes the owner decisions.

## 2. How to read this brief

- **Confirmed:** Already present in the current permission matrix or product decisions. Do not reopen it accidentally.
- **Recommendation:** A proposed default to reduce ambiguity and implementation rework. It is not approved yet.
- **Developer assessment:** Feasibility, architecture, effort, cost, risks and limitations the developer should investigate.
- **Owner decision:** A product, operational or financial choice that must return to Community Admin for explicit approval.

The developer may recommend a technical solution, but must not independently choose a business policy, grant a role, approve a payment provider, or decide financial/tax treatment on behalf of Community Admin.

---

## 3. RMP-03 — Mentor / Instructor and Volunteer / Moderator lifecycle

### What this RMP means

RMP-03 defines how a Member becomes a Mentor / Instructor or a Volunteer / Moderator, what evidence is required, what happens after approval, and how much authority the person receives.

The key distinction is that **being accepted as a volunteer must not automatically make someone a moderator**. Volunteer responsibilities and moderation powers are separate levels of trust and must be granted separately.

### Confirmed requirements already documented

**Mentor / Instructor**

- Mentor and Instructor are one combined role, not two separate roles.
- The role is not selectable during initial registration.
- An eligible Member must have more than two years of experience.
- An eligible Member may request the role; Community Admin may also assign it proactively.
- LinkedIn profile and professional experience details are the initial evidence.
- Community Admin makes the final eligibility decision and approves the role grant and explicit learner/session scope.
- The role does not automatically grant content ownership, assessment authoring, grading or broad access to Member personal information.

**Volunteer / Moderator**

- Only an Approved Member may request or be nominated.
- The person should demonstrate constructive participation, good conduct, reliability and willingness to help.
- No fixed minimum membership period has been decided.
- Community Admin makes the final decision and grants a defined initial scope.
- Initial approval provides limited volunteer duties. Moderation powers may be added only after onboarding/review and through a separate explicit scope.
- Permanent content deletion and account suspension are privileged actions, not default volunteer permissions.

### What is still open

1. What onboarding must a newly approved volunteer complete?
2. When should the first performance/conduct review happen?
3. What evidence shows that the volunteer is ready for moderation responsibilities?
4. Which moderation actions may be granted at each stage?
5. How often should a volunteer/moderator grant be reviewed or renewed?
6. What conditions require immediate restriction or revocation?
7. Who records the review outcome and how is the person notified?

### Recommendation — use a staged lifecycle

| Stage | Recommended process | Permission boundary |
|---|---|---|
| 1. Request / nomination | Approved Member submits a request or is nominated; purpose, relevant contribution and availability are recorded | No new permission while pending |
| 2. Community Admin review | Check conduct, reliability, contribution history, motivation and conflicts of interest | Community Admin approves or rejects |
| 3. Basic onboarding | Accept the code of conduct and confidentiality expectations; explain privacy, reporting, escalation, respectful communication and incident documentation | No moderation powers yet |
| 4. Initial volunteer period | Assign a small set of clear tasks in named spaces, such as event support, resource organisation or welcoming new members | Limited volunteer task permissions only |
| 5. First checkpoint | Review completed tasks, reliability, communication, judgement and any reported concerns | Continue, coach, pause or end volunteer access |
| 6. Separate moderator assessment | Consider only volunteers who have completed onboarding and demonstrated sound judgement; discuss the exact spaces and actions required | No automatic elevation; Community Admin must issue a separate moderation grant |
| 7. Ongoing review | Review the active scope and conduct at a fixed interval; renew, narrow or revoke as appropriate | Time-bounded, scoped and auditable grant |

### Proposed onboarding checklist

Before any assigned volunteer task begins, require acknowledgement/training covering:

- PacketPulse community rules and respectful conduct.
- Confidentiality and appropriate handling of Member information.
- What information must never be copied, exported or shared outside the platform.
- How to receive, record and escalate a concern or report.
- How to avoid acting on personal disputes or conflicts of interest.
- The boundary between offering guidance and making an official moderation decision.
- How to document an action and when to ask Community Admin for help.

A short acknowledgement plus a practical scenario walkthrough should be sufficient for the initial volunteer scope. Do not turn this into a lengthy certification process unless the actual duties justify it.

### Proposed moderation progression

**Level A — Volunteer (initial grant):** Assigned non-moderation tasks. May flag or refer a concern if that action is explicitly granted, but cannot hide content, punish users or decide account sanctions.

**Level B — Limited Moderator (separate grant):** May review reports and take only the explicitly granted low-risk actions in named community spaces. A possible first grant is report triage and temporary containment, with a clear escalation path.

**Reserved to Community Admin unless a separate future policy is approved:** Permanent deletion, account suspension/deactivation, role revocation and broad platform-wide moderation. A moderator must not be able to expand their own scope or grant permissions to another person.

### Proposed review and revocation defaults

These are starting proposals for discussion, not existing policy:

- First checkpoint: after approximately 30 days or after the first three assigned tasks, whichever occurs later.
- Ongoing review: every 90 days while the role remains active.
- Grant review: record the person, spaces, actions, approver, start date, review/expiry date and outcome.
- Immediate restriction: suspected misuse of access, privacy breach, harassment, conflict-of-interest abuse or other serious conduct concern. Community Admin investigates and decides the final action.
- Non-renewal or revocation: inactivity against agreed duties, repeated unreliability, conduct concerns, role no longer needed, or failure to follow onboarding rules.
- Preserve an audit record of the grant and revocation; do not retain unnecessary access after revocation.

### Developer assessment and acceptance checks

The developer should confirm that the system can:

1. Store Volunteer / Moderator as an approved role grant with its own state and scope.
2. Separate volunteer task permissions from moderation permissions.
3. Represent individual moderation actions and allowed community spaces, rather than a single unrestricted “moderator” switch.
4. Record approver, reason, grant date, review/expiry date, scope changes and revocation.
5. Enforce expiry/revocation server-side and invalidate existing sessions or access where required.
6. Prevent a Volunteer / Moderator from changing their own permissions or escalating another account.
7. Keep high-impact actions such as permanent deletion and account suspension outside the default moderator grant.
8. Show Community Admin the current grant, review history and outstanding review date.

**RMP-03 owner decisions for the meeting**

- Approve or amend the staged lifecycle.
- Decide whether the suggested 30-day/three-task first checkpoint and 90-day review are suitable.
- Decide which low-risk moderator actions may be available at the first elevated stage.
- Confirm whether any action must always remain Community Admin-only.

---

## 4. RMP-09 — Registration fields, verification and profile completion

### What this RMP means

RMP-09 answers two different questions:

1. What information must a person provide to create and verify an account?
2. What additional information is required later for a specific role or feature?

These should not automatically become one large registration form. Initial public registration creates a Member account. HR, Mentor / Instructor, Volunteer / Moderator and Admin responsibilities are separate requests or grants that require Community Admin review.

### Confirmed requirements already documented

- Initial registration fields include first name, last name, email, primary contact number (WhatsApp preferred), LinkedIn profile details and role-specific information where necessary.
- Email and phone each require a separate OTP challenge at initial registration.
- Every registration route, including the isolated HR application route, must reject malformed email addresses, domains not configured to receive email and known disposable/temporary email domains.
- Legitimate personal and work email addresses are allowed; an employer-issued address is not mandatory.
- OTP proves control of the email address or phone number. It does not prove legal identity or professional history.
- Resume verification is not required.
- Resume upload/parsing may be optional. If parsing is used, the Member must review and correct the extracted fields before submission.
- An Admin reviews submitted profile details for completeness and consistency and checks professional claims against LinkedIn where those details are visible.
- Information not visible on LinkedIn remains Member-provided unless independently corroborated. It must not be labelled independently verified merely because a LinkedIn URL was reviewed.
- The exact mandatory role-specific fields remain open.

### What is still open

1. Which fields are mandatory before the initial Member application can be submitted?
2. Which fields can be completed after account creation?
3. Which fields are needed only when a person requests HR, Mentor / Instructor, Volunteer / Moderator or Admin access?
4. Which profile fields are mandatory only when a Member enables Open to recruiters?
5. What should happen when a LinkedIn profile is private, unavailable or incomplete?
6. Which fields should be Admin-reviewed, and which can remain Member-provided?

### Recommendation — separate registration from profile completion

Use three stages rather than asking every applicant for every possible field.

#### Stage A — minimum initial Member registration

**Recommended required fields**

| Field | Recommendation | Reason |
|---|---|---|
| First name | Required | Basic account identity |
| Last name | Required | Basic account identity |
| Email address | Required; verify by OTP | Account communication and channel control |
| Primary phone number | Required; verify by separate OTP | Account contact and channel control |
| LinkedIn profile details / URL | Required as currently stated; define the exact input format | Professional profile reference for later review |

The exact meaning of “LinkedIn profile details” should be agreed: preferably collect the profile URL and any additional details only if the reviewer needs them. Do not make resume upload a registration requirement.

**Do not add role-specific fields to the public Member registration form by default.** A person is registering as a Member at this stage. Collect additional information only when the person later requests a role or feature that needs it.

#### Stage B — Member profile completion

After registration, allow the Member to complete professional and learning information progressively. A proposed field catalogue is:

- Current/recent designation and employer.
- Total experience and relevant technical experience.
- Technical skills, vendors and technologies.
- Current city/region and work preferences.
- Resume upload, optional.
- Learning interests and mentoring interests, where relevant.
- Recruiter-facing fields such as current/last CTC, expected CTC and notice/availability only when the Member chooses to complete the Recruiter-Ready Profile and enables Open to recruiters.

These are proposed profile fields, not a declaration that every field must be mandatory. Keep sensitive details out of the standard profile unless there is a clear product need and an explicit owner decision.

#### Stage C — additional-role application

Collect role-specific details at the point the person requests or is nominated for that role:

| Role request | Proposed additional information | Existing eligibility / approval rule |
|---|---|---|
| HR / Recruiter | Organisation name and website/domain, applicant's position, hiring purpose, relevant business contact and requested recruitment scope | Community Admin approval of the HR user and organisation; explicit recruitment grant |
| Mentor / Instructor | Relevant experience, professional history, LinkedIn evidence, technical areas, mentoring interests/availability and requested learner/session scope | More than two years' experience; Community Admin makes the final decision |
| Volunteer / Moderator | Motivation, contribution examples, availability, relevant skills and acknowledgement of community/confidentiality rules | Approved Member only; Community Admin approval; limited volunteer scope initially |
| Admin | Reason for access, requested operational responsibility and proposed module/action/data scope | Community Admin approval and explicit delegated scope; no self-grant |

The table is a proposed data-collection design. The exact required fields for each role still need owner approval.

### Recommendation — show the evidence status honestly

Avoid a single vague “verified profile” label. Use field-level or section-level review states such as:

- **Member-provided:** entered by the Member.
- **Imported — awaiting Member confirmation:** extracted from an optional resume parse.
- **Reviewed against LinkedIn:** reviewer could see the corresponding claim on LinkedIn.
- **Not independently corroborated:** information was not visible on LinkedIn or another evidence source.
- **Needs clarification:** inconsistency, missing detail or inaccessible profile requires follow-up.

This makes the review meaningful without implying that OTP or a LinkedIn profile proves every claim.

### Recommended review workflow

1. Member completes the initial fields and passes both OTP checks.
2. The application enters the review queue; protected Member modules remain unavailable until approval.
3. Admin checks all submitted profile details for completeness and consistency.
4. Admin compares relevant professional claims against LinkedIn where visible and records the outcome.
5. If information is materially inconsistent or the profile cannot be reviewed, Admin requests clarification or alternative evidence.
6. Community Admin, or an Admin with the explicit scoped Member-approval grant, records the approval decision.
7. The Member may then complete optional profile fields and role-specific requests without duplicating the initial account.

### Developer assessment and acceptance checks

The developer should confirm that the system can:

1. Represent initial registration, profile completion and additional-role requests as separate form/workflow stages.
2. Apply the same email/phone verification rules to every registration entry point.
3. Maintain and update a disposable-domain blocklist or equivalent classification, while allowing legitimate personal and work addresses.
4. Enforce separate OTP verification, expiry, resend limits and abuse/rate controls.
5. Prevent an unverified application from entering the normal approval queue.
6. Store resume parse output separately from Member-confirmed profile values, preserving corrections and source labels.
7. Record who reviewed a profile, when, which information was checked and the review outcome.
8. Support “needs clarification” without silently granting protected access.
9. Keep role-specific fields conditional on a role request rather than requiring them from every new Member.
10. Protect private and recruiter-only fields server-side according to Member consent and the approved HR scope.

**RMP-09 owner decisions for the meeting**

- Confirm the exact minimum Stage A Member registration fields.
- Confirm which Stage B profile fields are optional, required later or required only for a feature.
- Approve the proposed role-specific field groups or amend them.
- Confirm whether an inaccessible LinkedIn profile triggers clarification, alternative evidence or a different review route.

---

## 5. RMP-11 — Meaningful Member activity and the 21-day view

### What this RMP means

RMP-11 defines what counts as meaningful recent participation. It is intended to help Community Admin understand whether Members are learning, practising, demonstrating skills and helping the community—not merely whether they logged in or spent time on the platform.

It is an activity and operational visibility requirement, not a Member ranking system or a measure of personal worth.

### Confirmed requirements already documented

- Use one **21-day rolling activity window**.
- Community Admin receives a **real-time, platform-wide activity view** as qualifying events are recorded.
- Initial activity categories are:
  1. Learning milestones.
  2. Practical lab progress/completion.
  3. Assessment activity.
  4. Helpful technical contributions.
- Do not use logins, raw clicks, time spent or post volume as meaningful activity measures.
- Do not create a single composite score or public leaderboard under the current decision.
- Normal Admin analytics, if delegated, remain within the exact delegated scope.
- The exact events, evidence/quality rules and any category weighting remain open.

### What is still open

1. Which specific user actions qualify within each category?
2. What evidence proves that an event actually happened?
3. How should repeated attempts, duplicate events and automated actions be handled?
4. What makes a technical contribution “helpful” rather than simply published?
5. Should categories be weighted? If so, why and for what operational purpose?
6. What does “real-time” mean in measurable technical terms?
7. What should the dashboard show to Community Admin and to any delegated Admin?

### Recommendation — use an evidence-based event catalogue

Start with a small set of events that can be objectively recorded. Treat categories separately and do not calculate a single Member score.

| Category | Candidate qualifying events | Do not count as meaningful activity by themselves |
|---|---|---|
| Learning milestones | Completion of a defined module, lesson milestone or learning checkpoint; recorded completion of a structured learning path | Opening a lesson, repeated views, page refreshes or time spent |
| Practical lab progress/completion | A saved lab checkpoint, validated task result, completed practical exercise or other persisted lab milestone | Launching a lab, reconnecting, autosave events or repeatedly reopening the same task |
| Assessment activity | A submitted assessment attempt with a recorded outcome; completion of a required assessment step | Opening an assessment page, an abandoned attempt or repeated client-side events |
| Helpful technical contributions | A contribution accepted as a solution, explicitly marked helpful by an authorised reviewer/recipient, or approved as a useful technical resource | Raw post/reply count, views, reactions alone or repeated low-value posts |

The event catalogue should define qualifying evidence in each module. For example, an assessment event should be tied to a saved attempt/result; a lab event should be tied to a persisted checkpoint or completion; a helpful contribution should have a quality signal rather than counting every post.

### Recommendation — no weights or composite score in the first version

The current owner decision already rules out a single composite score and public leaderboard. My recommendation is to go one step further for the first implementation:

- Show category-specific activity and the underlying event history.
- Do not assign weights across learning, labs, assessments and contributions.
- Do not rank Members against each other.
- Do not treat inactivity within a 21-day period as proof of poor performance; working professionals may have different schedules.
- Keep the view for operational understanding and support, not automatic role, recruitment, disciplinary or account decisions.

If a future need for weighting is raised, define the purpose, evidence and possible bias first, then return it to Community Admin for approval.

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

Community Admin view:

- Default to the current 21-day rolling window.
- Show the four categories separately.
- Show the latest qualifying events and enough detail to understand the evidence.
- Allow filtering by date, category and relevant platform area.
- Provide a path to the source record only where Community Admin is allowed to view it.
- Do not present a leaderboard or a single “engagement score”.

Delegated Admin view:

- Show only the specific teams, spaces, records or categories included in the grant.
- Do not inherit the platform-wide Community Admin view.

**Proposed technical interpretation of “real-time”:** event-driven updates, with a measurable freshness target agreed by the developer. A reasonable starting target to evaluate is a dashboard update within 60 seconds for 95% of qualifying events. This is a proposal for technical review, not a confirmed product SLA.

### Developer assessment and acceptance checks

The developer should confirm that the system can:

1. Emit events only after the corresponding action is persisted successfully.
2. Maintain an explicit event catalogue and category mapping.
3. Prevent duplicate counting from retries, repeated webhooks or client resubmission.
4. Apply the 21-day rolling window using reliable server timestamps.
5. Separate event occurrence time from processing/display time where useful.
6. Show category breakdowns and source evidence without calculating a composite score.
7. Enforce Community Admin global visibility and delegated Admin scope server-side.
8. Measure dashboard freshness and report actual latency.
9. Exclude raw logins, clicks, time-spent and post volume from meaningful activity.
10. Avoid exposing private learner, assessment or contribution details to an Admin who lacks access to the underlying record.

**RMP-11 owner decisions for the meeting**

- Approve or amend the candidate qualifying-event catalogue.
- Decide how a contribution becomes “helpful” (for example, explicit reviewer decision, accepted solution or another evidence rule).
- Confirm that category weights remain unused in the first version.
- Accept or change the proposed 60-second/95th-percentile freshness target.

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

## 7. Cross-RMP implementation principles

These principles should apply to all four items:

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
| RMP-03 | Agree volunteer lifecycle, first review point, moderation progression and reserved actions |
| RMP-09 | Agree initial Member fields, later profile fields and role-request form fields |
| RMP-11 | Agree qualifying event catalogue, evidence rules, no-weighting default and freshness target |
| RMP-12 | Assign developer to return provider/architecture comparison; identify owner decisions that must follow |
| Documentation | Record accepted decisions, rejected alternatives, owner and date; update canonical documents only after approval |

## 9. Decision record template

Complete this section during or immediately after the meeting. “Accepted” must mean explicitly approved by Community Admin, not merely technically feasible.

| RMP | Decision / agreed default | Owner | Developer action | Status |
|---|---|---|---|---|
| RMP-03 | To be completed in meeting | Community Admin | Confirm permission model, grant expiry/review and audit support | Open |
| RMP-09 | To be completed in meeting | Community Admin | Confirm staged form design, conditional fields and verification controls | Open |
| RMP-11 | To be completed in meeting | Community Admin | Return event schema, deduplication and freshness estimate | Open |
| RMP-12 | To be completed after provider/architecture review | Community Admin | Return provider comparison, architecture, costs, risks and test plan | Open |

### Required close-out after the meeting

- Record the decision, rationale, alternatives considered, owner and decision date for each RMP.
- Mark each item resolved only when its outstanding owner decisions are explicitly accepted.
- Update the Role × Module × Permission Matrix and any affected Product Guide/User Flows sections.
- Convert accepted decisions into developer tickets with acceptance criteria and test cases.
- Keep implementation/validation status separate from the requirements decision status.

## 10. Canonical references

- [Role × Module × Permission Matrix](role-module-permission-matrix.md) — current RMP status register and permission requirements.
- [Product Guide](../docs/product.md) — product scope and confirmed policies.
- [Users, Screens & Page Flows](../docs/user-flows.md) — workflow and screen behaviour.
- Notion [Product Guide](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11).
- Notion [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c).

**Current status after preparing this discussion brief:** RMP-03, RMP-09, RMP-11 and RMP-12 remain open or partially resolved. This brief proposes discussion defaults; it does not close them.
