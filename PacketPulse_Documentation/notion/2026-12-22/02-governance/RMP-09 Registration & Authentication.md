<!-- Notion snapshot | source_id: 42c520a4-e113-81d6-b3b2-d11c45ecd381 | source_url: https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381?pvs=204 | last_edited: 2026-12-19T17:32:21.551Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381 as of 2026-12-19T17:32:21.551Z:
<page url="https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381">
<ancestor-path>
<parent-page url="https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11" title="PacketPulse 2.0 — Product Guide"/>
<ancestor-2-data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0" name="PacketPulse — Document Hub"/>
<ancestor-3-database url="https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a" title=""/>
</ancestor-path>
<properties>
{"title":"PacketPulse 2.0 — RMP-09 Registration, Profile, Login & Account Recovery"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
> <b>Consolidation note — 19 December 2026:</b> This dedicated RMP-09 specification remains preserved in full as the original detailed field/security source record. Its current content is reproduced in [Member Identity, Profile & Recruitment](https://app.notion.com/p/43b520a4e11381e1a33ec711cb784802), the consolidated view for RMP-05, RMP-07, RMP-09 and RMP-13. The original RMP identifier, owner approvals, stable field labels/identifiers, all 12 sections and developer acceptance criteria remain intact. RMP-09 remains <b>Partially resolved</b>; developer implementation, recovery design and security/accessibility validation remain pending.

<b>Document status:</b> Owner-confirmed baseline requirements; remaining role-specific and implementation parameters are listed in Section 11<br /><b>Owner decision date:</b> 4 December 2026<br /><b>Additional owner approval:</b> Mandatory ordinary sign-in MFA policy and Member assisted recovery for combined loss of both registered contact channels and all MFA authenticators approved 7 December 2026; Member MFA-only-loss recovery using an existing registered, verified channel approved 8 December 2026<br /><b>Owner:</b> Community Admin / Product Owner<br /><b>Purpose:</b> Single source of truth for Member registration fields, Member profile completion, login, password recovery and the boundary between ordinary account recovery and privileged Community Admin recovery.

> This document defines product requirements and a stable field-label/identifier contract. It is not evidence that the application has implemented or passed security validation. Do not create parallel copies of this specification in other documents; link to this file instead.

## 1. Core decisions

1. Member onboarding has two stages: <b>Stage 1 — Initial Account Registration</b> and <b>Stage 2 — Professional Profile Completion</b>.
2. Public registration creates a Member account only. HR, Mentor / Instructor, Volunteer and Admin are separate role requests/appointments and must not be offered as initial public-registration roles.
3. The required Member professional categories are exactly <b>Fresher</b> and <b>Experienced Professional</b>. They are profile categories, not RBAC roles.
4. LinkedIn Profile URL is mandatory for both Freshers and Experienced Professionals.
5. Separate email OTP and phone OTP verification are mandatory during initial registration.
6. Member login uses the registered email address and password.
7. For every non-Community-Admin account, Forgot Password offers recovery by OTP to either the registered, verified email address or registered, verified phone number.
8. Community Admin accounts do not use the ordinary self-service password-recovery flow. Their emergency recovery follows the founder-controlled 2-of-3 procedure in the RMP-03 specification.
9. A Member must submit the required Stage 2 profile and receive approval before protected Member modules are enabled. Successful registration, OTP verification or login does not itself grant protected access.

## 2. Registration and account lifecycle

### Stage 1 — Initial Account Registration

Stage 1 collects identity/contact details, the LinkedIn reference and the password used for email-and-password login. Both OTP checks must succeed.

| UI field label | Stable field identifier | Input type | Required | Rule |
| --- | --- | --- | --- | --- |
| First Name | <code>first_name</code> | Text | Yes | Required for every Member |
| Last Name | <code>last_name</code> | Text | Yes | Required for every Member |
| Email Address | <code>email</code> | Email | Yes | Must pass syntax, receiving-domain and disposable-domain checks; verify by email OTP |
| Primary Contact Number | <code>primary_phone</code> | Phone | Yes | WhatsApp preferred; verify by a separate phone OTP |
| LinkedIn Profile URL | <code>linkedin_url</code> | URL | Yes | Required for Freshers and Experienced Professionals |
| Password | <code>password</code> | Password | Yes | Must satisfy the owner-confirmed 8–16 character password policy in this section; never store or log plaintext |
| Confirm Password | <code>confirm_password</code> | Password | Yes | Must match Password; transient confirmation only, not a profile/database field |

<b>Owner-confirmed password policy — 7 December 2026</b>

This policy applies whenever a Member or other non-Community-Admin account creates or changes its password, including registration and password recovery:

- <b>Length:</b> minimum 8 and maximum 16 characters, inclusive.
- <b>Mandatory character classes:</b> at least one uppercase English letter (A–Z), one lowercase English letter (a–z), one digit (0–9) and one special character/symbol. No additional composition classes are required.
- Accept supported punctuation/symbol characters and do not silently truncate input. The interface must clearly communicate the 8–16 character range and each mandatory character class.
- Reject common, expected and known-compromised passwords using a maintained blocklist.
- Do not require routine periodic password changes. Require a change when compromise is suspected or confirmed.
- Store passwords using Argon2id with a unique salt and a benchmarked secure work factor. Never store or log plaintext passwords or use a fast general-purpose hash such as plain SHA-256 for password storage.

<b>Security-standard deviation requiring developer assessment:</b> The owner-approved 8–16 character policy with mandatory character classes remains a deliberate deviation from current NIST SP 800-63B-4 / OWASP guidance. NIST permits a minimum of 8 characters when the password is part of a multi-factor authentication process; PacketPulse has now approved mandatory MFA for ordinary sign-in. However, NIST advises against mandatory character-class composition and recommends permitting maximum password lengths of at least 64 characters, so the approved composition rules and 16-character maximum remain deviations. Do not silently change the owner-approved password policy. The developer must document these residual differences and assess any further mitigations.

<b>OTP verification controls</b>

| UI field label | Stable field identifier | Input type | Required | Rule |
| --- | --- | --- | --- | --- |
| Email Verification Code | <code>email_otp</code> | One-time code | Yes | Verify control of the submitted email address |
| Phone Verification Code | <code>phone_otp</code> | One-time code | Yes | Independently verify control of the submitted phone number |

OTP inputs are transient verification values, not permanent profile fields. Store verification outcomes/timestamps as system-managed state, not the OTP itself.

<b>Registration validation</b>

- Apply the email checks to every registration path, including the separate isolated HR application route: reject malformed addresses, domains not configured to receive email and known disposable/temporary email domains.
- Maintain an up-to-date disposable-domain blocklist or equivalent provider classification.
- Legitimate personal and work email addresses are allowed. An employer-issued/corporate email address is not mandatory.
- Normalize and validate phone numbers consistently; WhatsApp is preferred but the primary contact number remains the field's purpose.
- Email and phone verification are separate mandatory checks. OTP proves control of a communication channel; it does not prove legal identity or professional history.
- Do not place an unverified registration into the normal approval queue.
- Apply the owner-confirmed OTP security parameters above to both registration email/phone verification and non-Community-Admin password-recovery OTPs.

<b>Owner-confirmed OTP security parameters — 7 December 2026</b>

- <b>Code format:</b> exactly 6 numeric digits, generated using a cryptographically secure random generator. Treat the code as a string so leading zeroes are preserved.
- <b>Validity:</b> 10 minutes from issuance.
- <b>Single use:</b> each code can be successfully used once only. Maintain no more than one active code per account, verification purpose and destination. A resend invalidates the previous code immediately.
- <b>Attempts per code:</b> after 5 incorrect entries, invalidate that code/challenge. A resend does not reset the cumulative failure counter.
- <b>Resend cooldown:</b> 60 seconds between sends.
- <b>Send limits:</b> maximum 3 sends in 15 minutes, 5 sends in one hour and 10 sends in 24 hours, scoped per account, destination and purpose.
- <b>Cumulative failed verification:</b> after 10 failed OTP entries in a rolling 30-minute window, pause OTP verification for that account and purpose for 15 minutes. Do not permanently lock the account because of OTP failures.
- <b>Layered abuse controls:</b> enforce limits across account, destination, IP/device and provider/global levels. Network/provider-level controls supplement, and do not replace, the per-account/destination limits above.
- Never log OTP values or store them in plaintext. Protect OTPs in transit and at rest, and record verification outcomes/timestamps rather than the submitted code.

These are owner-approved product/security parameters. The developer must implement them, assess delivery/provider constraints, and provide abuse-case and acceptance-test evidence. Any proposed deviation requires renewed owner approval.

### Stage 2 — Professional Profile Completion

After Stage 1 and successful OTP verification, the Member completes the professional profile. Stage 2 is required for Member approval. The required general fields apply to both Member categories, with the experienced-work-history fields conditional as shown below.

| UI field label | Stable field identifier | Input type | Required | Rule |
| --- | --- | --- | --- | --- |
| Professional Category | <code>professional_category</code> | Single-select | Yes | Exact options and stored values below |
| Total Professional Experience (Years) | <code>professional_experience_years</code> | Number | Yes | Fresher enters 0; Experienced Professional supplies qualifying professional work experience only; internships, projects, labs, training and certifications do not add to this total |
| Education and Qualifications | <code>education_qualifications</code> | Repeatable structured entries | Yes | Record formal education and academic qualifications with the institution; keep official vendor / professional certifications in their separate field below |
| Technical Skills | <code>technical_skills</code> | Multi-value tags/text | Yes | Member-declared skills; do not label verified from self-declaration |
| Areas of Interest | <code>areas_of_interest</code> | Multi-value tags/text | Yes | At least one area is required |
| Current Location | <code>current_location</code> | Structured location | Yes | City, state/region and country; do not request a precise home/street address for this baseline |
| Current / Most Recent Designation | <code>current_or_most_recent_designation</code> | Text | Conditional | Required for Experienced Professional |
| Current / Most Recent Organization | <code>current_or_most_recent_organization</code> | Text | Conditional | Required for Experienced Professional; provide the most recent organization if not currently employed |
| Work Preferences | <code>work_preferences</code> | Multi-select / structured preferences | No | Optional |
| Courses & Institute Training | <code>institute_training_records</code> | Repeatable structured entries | No | Optional; each added entry must contain the required provider, course, subject, dates and status details below |
| Official Professional Certifications | <code>professional_certifications</code> | Repeatable structured entries | No | Optional; use for formally awarded global / vendor / professional credentials, separate from institute-delivered courses and training |
| Resume / CV | <code>resume_file</code> | File upload | Yes | Required for Member Stage 2 profile submission; resume parsing remains optional |

<b>Courses & Institute Training entry details</b>

This section is optional and repeatable. When a Member adds an entry, the following details are required:

- Institute / Training Provider Name (<code>provider_name</code>).
- Course / Training Name (<code>course_name</code>).
- Subject / Technology Area (<code>subject_area</code>).
- Start Date (<code>start_date</code>).
- Completion Date or Expected Completion Date (<code>completion_or_expected_date</code>).
- Training Status (<code>training_status</code>): Completed or In Progress.
- Completion Certificate / Credential Awarded (<code>completion_certificate_awarded</code>): Yes or No.
- Completion Certificate / Credential Name (<code>completion_certificate_name</code>): required when a completion certificate or credential was awarded.

Optional details:

- Institute / Training Provider Website (<code>provider_website</code>).
- Delivery Mode (<code>delivery_mode</code>): Online, Classroom or Hybrid.
- Certificate / Completion Document (<code>completion_document</code>).
- Credential or Certificate ID (<code>credential_id</code>), when provided.
- Verification URL (<code>verification_url</code>), when available.
- Additional Notes (<code>notes</code>).

A course-completion or institute-issued participation certificate remains evidence of that course or training. It is not the same as an official vendor / professional certification listed below.

<b>Official Professional Certification entry details</b>

This section is optional and repeatable. It is reserved for formally awarded certifications issued by a global technology vendor or recognised professional certification body. Examples include Cisco CCNA, CCNP and CCIE, and Palo Alto Networks PCNSE. These credentials must not be entered as institute-level courses or training.

Required details for each entry:

- Certifying Vendor / Professional Body (<code>issuing_body</code>).
- Official Certification Name (<code>certification_name</code>).
- Date Awarded / Issued (<code>issue_date</code>).

Optional details:

- Valid Until / Expiry Date (<code>valid_until</code>), where the issuing body's credential has an expiry.
- Credential / Certification ID (<code>credential_id</code>).
- Official Credential Verification URL (<code>verification_url</code>).
- Certificate File (<code>certificate_file</code>).
- Additional Notes (<code>notes</code>).

Only an awarded credential belongs in this section. Exam preparation or a training course belongs in Courses & Institute Training until the certification is actually awarded. Member-entered certification details and uploaded files remain self-declared unless independently verified.

<b>Professional category options</b>

| UI option | Stable stored value |
| --- | --- |
| Fresher | <code>fresher</code> |
| Experienced Professional | <code>experienced_professional</code> |

Rules:

- Do not add Student, Self-employed or Not currently employed as category choices.
- A person who has gained qualifying professional work experience remains an <b>Experienced Professional</b>, even during a period without a current employer. Use the most recent designation and organization where applicable; do not make employment status a category.
- Category movement is one-way: a Fresher may become an Experienced Professional after gaining qualifying professional work experience; an Experienced Professional must not be changed back to Fresher through ordinary profile editing. Any correction of a mistaken category is an Admin-reviewed data correction, not a user self-service downgrade.
- Count genuine professional engagements with defined work responsibilities or deliverables, including full-time, part-time, fixed-term, contract and genuine freelance / client engagements, toward professional experience. Record the organisation / client, designation, engagement type, dates and responsibilities as employment history. Do not count overlapping periods more than once.
- Do not add structured internship placements, academic / college projects, personal labs, self-learning, courses, institute training, professional certification study or volunteer technical contributions to the professional-experience total. These may provide relevant exposure for HR to assess separately, but they are not professional employment tenure for PacketPulse's Fresher / Experienced Professional classification.
- A Member whose only experience consists of internships, academic projects, labs, self-learning, institute training or certifications remains a <b>Fresher</b> until they gain qualifying professional work experience.
- Academic / college projects and internships are not separate structured profile fields. HR may review those details when they appear in the mandatory resume / CV.
- A Fresher is not required to invent an employer or designation. Their education, institution / qualification, declared skills, areas of interest, location, resume and LinkedIn profile form the profile evidence for review.
- Experienced Professionals provide their total qualifying professional work experience and current / most recent designation and organisation. If they are between jobs, they remain in the Experienced Professional category and provide their most recent professional details.
- Technical skills and interests are self-declared. They must remain distinct from assessment results, verified skills, professional certifications and employment evidence.

### Mandatory resume upload and optional parsing

- Every Member must upload a resume / CV to complete Stage 2 and submit the professional profile. The upload is mandatory, not a substitute for Member approval and not proof that every statement in the document is true.
- Resume parsing is optional. If parsing is offered, retain extracted values separately until the Member reviews and confirms / corrects them.
- Do not silently overwrite Member-entered values with parse output.
- A parsed value, Member confirmation or uploaded resume is not independent verification of employment, education, skill or certification claims. Reviewers must distinguish Member-provided information from separately corroborated evidence.
- Resume / CV requirements for other role workflows are defined in Section 9; HR applications are exempt and Admin profiles may provide a resume optionally.

## 3. Member profile review and approval

1. The Member completes Stage 2 and submits the profile.
2. The account enters <b>Pending Approval</b>. Protected Member modules remain unavailable.
3. An assigned Admin reviews all submitted profile details for completeness and consistency.
4. The reviewer checks professional claims against the submitted LinkedIn profile where the corresponding information is visible. Record the LinkedIn URL, reviewer, review timestamp, outcome and relevant notes.
5. If the LinkedIn profile is inaccessible, private, incomplete or materially inconsistent, request clarification or alternative evidence. Information not visible on LinkedIn remains Member-provided unless separately corroborated; do not describe it as independently verified.
6. Community Admin, or an Admin with the explicit scoped <code>member.approve</code> grant, records the Member approval decision.
7. Approval enables the Member modules allowed by the Member role, account state and current product permissions. Approval does not automatically assign HR, Mentor / Instructor, Volunteer, Admin or Community Admin permissions.

<b>Access gate:</b> Stage 1 completion, OTP verification, profile completion, account login and public-content access are not substitutes for Member approval. Pending Members may access only items explicitly published as public, including public blogs, public technical notes, public resources and published JD pages with recruiter/HR email and phone details redacted. Protected Member modules and vacancy application remain unavailable until approval.

## 4. Login

| UI field label | Stable field identifier | Input type | Required | Rule |
| --- | --- | --- | --- | --- |
| Email Address | <code>email</code> | Email | Yes | Registered account email |
| Password | <code>password</code> | Password | Yes | Password associated with that account |

- Login method remains <b>registered email address + password</b>, followed by mandatory MFA.
- <b>Owner-confirmed ordinary sign-in MFA — 7 December 2026:</b> MFA is mandatory for Member, HR, Admin and Community Admin sign-ins. The password remains the first factor; MFA is an additional factor and does not replace the approved email/password login.
- <b>Member:</b> a WebAuthn/passkey is preferred. A standards-based authenticator-app TOTP factor is an allowed alternative.
- <b>HR, Admin and Community Admin:</b> require a phishing-resistant WebAuthn/passkey with server-side user-verification validation, or a compatible FIDO2/WebAuthn hardware security key. TOTP-only, email OTP and SMS OTP are not acceptable as the sole second factor for these privileged accounts.
- Where an account holds multiple roles, enforce the strongest MFA requirement associated with any active role. A remembered-device setting must not bypass mandatory MFA on a new sign-in.
- Do not substitute passwordless email OTP as the ordinary login method. Registration and password-recovery email/phone OTPs remain separate from ordinary sign-in MFA.
- This decision does not change the separate RMP-03 two-distinct-founder Community Admin emergency recovery procedure.
- Successful authentication establishes a signed-in session only. It does not change Pending Approval to Approved or bypass role/module permissions.
- Use safe, non-enumerating failure responses; do not disclose whether an email address has an account.

<b>Owner-confirmed session timeout policy — 7 December 2026</b>

The following limits apply uniformly to every individual authenticated session, regardless of whether the account is Member, HR, Admin or Community Admin:

| Timeout type | Owner-approved limit | Enforcement |
| --- | --- | --- |
| Inactivity timeout | <b>1 hour</b> | End the session after 1 continuous hour without qualifying user activity |
| Maximum / absolute session lifetime | <b>48 hours</b> | End the session 48 hours after creation, even if the user remains active |

- Enforce both limits server-side. The earlier limit wins: a session ends when either its inactivity timeout or absolute lifetime is reached.
- Qualifying user activity resets only the 1-hour inactivity timer. It does not extend the 48-hour absolute lifetime.
- The absolute timer is per session and starts when the authenticated session is created. Successful full reauthentication using registered email/password and the required role-based MFA resets both timers for the renewed session.
- When either limit expires, invalidate the session server-side. The user must authenticate again with email/password and the required role-based MFA; do not silently continue the expired session.

<b>Standards note:</b> The 1-hour inactivity limit matches the NIST SP 800-63B-4 AAL2 recommended maximum. The 48-hour absolute lifetime is longer than the AAL2 recommended overall timeout of no more than 24 hours. This is an explicit PacketPulse owner-approved setting and a deliberate departure from that AAL2 benchmark; it does not imply that PacketPulse has been assessed or certified at AAL2.

## 5. Password recovery — non-Community-Admin accounts

Every non-Community-Admin account (including ordinary Members and other non-CA roles) uses the standard Forgot Password flow.

| UI field label | Stable field identifier | Input type | Required | Rule |
| --- | --- | --- | --- | --- |
| Recovery Method | <code>recovery_method</code> | Single-select | Yes | Email OTP or Phone OTP |
| Recovery Verification Code | <code>recovery_otp</code> | One-time code | Yes | Verify using the selected registered, verified contact |
| New Password | <code>new_password</code> | Password | Yes | Set the replacement password after successful OTP verification; it must satisfy the owner-confirmed password policy in Section 2 |
| Confirm New Password | <code>confirm_new_password</code> | Password | Yes | Must match New Password; transient confirmation only |

<b>Recovery Method options</b>

| UI option | Stable stored value | Destination |
| --- | --- | --- |
| Email OTP | <code>email_otp</code> | The account's registered, verified email address |
| Phone OTP | <code>phone_otp</code> | The account's registered, verified primary phone number |

- The user chooses either registered email or registered phone as the recovery channel.
- Do not send recovery codes to an arbitrary user-entered destination.
- The selected contact must already be verified and associated with the account.
- A new password may be set only after successful recovery OTP verification.
- Apply the same owner-confirmed OTP security parameters in Section 2 to password-recovery OTPs. Codes remain single-use and are sent only to the selected registered, verified contact. Use generic responses that do not reveal whether an account exists.
- The OTP numeric values and password policy are owner-confirmed in Section 2. Mandatory ordinary sign-in MFA is owner-confirmed in Section 4. Completing email/phone OTP password recovery must not silently remove, replace or bypass a registered MFA factor. The owner-confirmed Member MFA-only-loss recovery path applies when all registered MFA authenticators are lost but at least one originally registered, verified contact channel remains accessible; the requirements are set out below. The separate combined-loss case, where the Member cannot access either registered recovery channel and has lost all registered MFA authenticators, follows the assisted-recovery policy below. Additional session/device controls remain subject to developer assessment. The validation/error-message policy was owner-approved on 10 December 2026; implementation and accessibility/security testing remain pending. Do not weaken the approved email/phone recovery choices or the mandatory MFA requirement.

### Owner-confirmed Member MFA-only-loss recovery — registered contact remains accessible — 8 December 2026

This policy applies when a Member has lost access to all registered MFA authenticators but can still access at least one email address or phone number already registered and verified on the account. It is separate from the combined-loss assisted-recovery case below.

- <b>Authenticate the Member:</b> require the Member to enter the registered email address and current account password. Both must be successfully verified before continuing.
- <b>Verify an existing recovery channel:</b> send a fresh, purpose-specific six-digit OTP to one of the account's existing registered, verified email or phone channels. Apply all owner-confirmed OTP security parameters in Section 2, including expiry, single use, resend invalidation, attempt limits, cooldowns and layered rate controls. Do not send the code to an arbitrary new or user-entered destination.
- <b>Require both checks:</b> successful password authentication and successful OTP verification are both mandatory. OTP alone must never authorize recovery or substitute for MFA during ordinary sign-in. This flow does not reset or change the Member's password.
- <b>Revoke the lost factors and sessions:</b> after both checks succeed, revoke all registered MFA authenticators for the account and invalidate all existing authenticated sessions. Notify the Member through existing registered channel(s) where delivery is available. Any restricted handoff needed to complete enrollment of a replacement factor must be limited to MFA enrollment and must not provide access to protected modules or records.
- <b>Re-enroll MFA before access:</b> require the Member to enroll and successfully verify a new MFA authenticator before restoring protected access. Apply the approved MFA policy for every active role; multi-role accounts must satisfy the strongest applicable requirement.
- <b>Audit securely:</b> record the recovery request, password reauthentication outcome, OTP challenge outcome and destination reference, factor/session revocations, new-factor enrollment and completion result. Never log passwords, OTP values, private keys or authenticator secrets.
- <b>Scope and fallback:</b> this is a Member-specific recovery policy. It does not extend to HR/Admin accounts or alter the separate Community Admin recovery process under RMP-03. If no originally registered, verified contact channel remains accessible, use the separate combined-loss assisted-recovery policy below. If the Member cannot authenticate with the registered password, this self-service path is unavailable; OTP-only recovery is prohibited, and any alternative route requires a separate owner decision.

### Owner-confirmed assisted recovery for a Member — combined-loss case — 7 December 2026

This policy applies to a Member account when the Member has lost access to <b>both registered, verified recovery channels</b> and <b>all registered MFA authenticators</b>. It is a Member-specific decision and does not alter the separate Community Admin recovery procedure under RMP-03.

- <b>No ordinary self-service recovery:</b> the combined-loss case cannot be completed through the existing email/phone OTP self-service flow. A newly supplied destination, possession of a new device or knowledge of account details must not by itself restore access.
- <b>Initiate an assisted request:</b> the Member supplies an account identifier and an alternative reachable email address or phone number for recovery-case communications. This alternative contact is unverified at this stage; it is not proof of identity and must not immediately become an account recovery destination.
- <b>Independently verify account ownership:</b> the recovery reviewer must assess independently verifiable evidence against existing account records. A Member-provided resume, LinkedIn profile or other self-declared profile information alone is not conclusive identity evidence. Possession of the new contact channel alone proves only control of that channel, not account ownership.
- <b>Community Admin approval is mandatory:</b> after independent verification, Community Admin must approve the assisted recovery before account recovery contacts, credentials or MFA enrollment are changed. Ordinary Admins, Volunteers and developers cannot independently approve the recovery or bypass this control.
- <b>Verify replacement contact channels:</b> after approval, each replacement email address and/or phone number intended for future recovery must be separately verified using the owner-confirmed OTP controls in Section 2. OTP verification proves control of the replacement channel only; it does not replace the independent identity review or Community Admin approval.
- <b>Re-secure the account:</b> revoke existing authenticated sessions and revoke registered MFA authenticators that the Member cannot access or that are suspected to be compromised. Require fresh enrollment and successful use of MFA permitted by the account's active roles before restoring protected access. Multi-role accounts must meet the strongest active-role MFA requirement. Password recovery and replacement contact verification must not silently bypass mandatory MFA.
- <b>Audit the recovery:</b> record the request, identity-review outcome, reviewer and Community Admin approver, timestamps, replacement contact changes, session/factor revocations, MFA re-enrollment and final outcome. Never log passwords, OTP values, private keys or authenticator secrets.

The developer must return the proposed acceptable evidence standard, independent verification method, reviewer workflow, anti-fraud and abuse controls, secure evidence handling, audit design and testable acceptance criteria. Those technical details and validation evidence remain pending; this owner decision does not select a third-party identity-proofing provider or prescribe specific identity documents. Do not extend this Member-specific decision to HR/Admin accounts or change the RMP-03 Community Admin recovery process without separate owner approval.

## 6. Community Admin recovery — privileged exception

Community Admin accounts are excluded from the ordinary self-service email/phone password-recovery flow above.

Use the approved emergency CA recovery procedure in [RMP-03 — Volunteer & Community Admin Governance](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md). The relevant requirements are:

- Emergency recovery is activated only for an actual CA access or administrative-continuity issue.
- At least <b>two of the three configured founder identities</b>, controlled by three different people, must jointly authorize recovery. The two authorizations must be from two different people and independently authenticated.
- Each participating founder authenticates using an approved factor: authenticator-app MFA or email OTP. Email inbox access by itself is not two approvals.
- Authenticator-app MFA must support <b>Google Authenticator</b> and <b>Microsoft Authenticator</b>.
- MFA is an additional identity-verification option; it does not replace or bypass the two-distinct-founder approval requirement.
- Ordinary Admins, Volunteers and developers cannot independently authorize or bypass CA recovery.
- Log every recovery attempt, founder authorization, authentication method, action and outcome.

The RMP-03 document is the source of truth for founder identities, CA continuity, appointment limits and the emergency recovery procedure. This RMP-09 document references that rule rather than duplicating the full governance model.

## 7. Stable field-name contract for implementation

The UI labels and <code>snake_case</code> identifiers in Sections 2, 4 and 5 are the canonical documentation-level field contract for this workflow.

- Preserve the identifiers exactly in forms, validation schemas, API payloads and persistence mapping unless the Product Owner explicitly approves a change.
- Do not create parallel aliases for the same field.
- OTP inputs, password confirmations and recovery selections are transient workflow inputs; do not store them as ordinary Member profile attributes.
- System-managed verification timestamps, review metadata, approval state and audit events must be stored separately from user-entered profile fields.
- Treat the field tables as the canonical definition. Product Guide, permission matrix, workflow overview and developer brief must summarize and link here, not copy a second detailed field catalogue.

## 8. Minimum developer acceptance checklist

- [ ] Stage 1 and Stage 2 are separate, resumable workflow stages.
- [ ] Initial public registration creates a Member account only.
- [ ] Stage 1 field labels, identifiers, required flags and password confirmation match this document.
- [ ] LinkedIn Profile URL is required for both Fresher and Experienced Professional.
- [ ] Email and phone OTP are separately verified before the registration can proceed to profile submission/review.
- [ ] Email syntax, receiving-domain and disposable-domain checks apply on every registration route, including the isolated HR route.
- [ ] Stage 2 required/conditional/optional fields match Section 2.
- [ ] Professional category offers only Fresher and Experienced Professional with the exact stored values.
- [ ] Experienced Professional category is not downgraded through ordinary profile editing; job gap does not change the category.
- [ ] A resume / CV upload is mandatory for Member Stage 2 submission; resume parsing remains optional and preserves Member review / correction.
- [ ] Courses & Institute Training and Official Professional Certifications are separate repeatable optional sections with the required entry details specified in Section 2.
- [ ] Professional experience classification excludes internships, academic projects, labs, self-learning, institute training, professional certification study and volunteer technical contributions; qualifying full-time, part-time, fixed-term, contract and genuine freelance / client work is included.
- [ ] The Member cannot access protected modules before approval, even after successful login.
- [ ] Profile review records reviewer, LinkedIn URL, timestamp, outcome and notes; claims not visible on LinkedIn are not marked independently verified.
- [ ] Login uses registered email plus password.
- [ ] Forgot Password for non-CA accounts offers Email OTP and Phone OTP to existing verified contacts only.
- [ ] Recovery OTP expiry, single-use behavior, attempt/resend limits, rate controls and enumeration-safe responses are implemented.
- [ ] CA accounts are excluded from ordinary self-service recovery; the RMP-03 2-of-3 founder recovery and supported authenticator apps are enforced.
- [ ] Passwords are stored using the application's approved secure password-hashing mechanism; plaintext passwords and OTP values are not logged or stored as profile fields.
- [ ] Server-side access checks enforce account approval and role/module permissions; hiding controls in the UI is not sufficient.

## 9. Out of scope / separate specifications

- Role-specific application fields are collected in their respective role-request workflows, not added wholesale to public Member signup. The HR-specific field set and flexible Mentor / Instructor and Volunteer request-form structures were owner-approved on 6 December 2026. The minimal Admin request / nomination workflow was owner-approved on 7 December 2026: only Approved Members may request or be nominated; the Member request form requires Requested Responsibility Group(s) and a short Reason / Proposed Contribution; a CA nomination records the same information internally. Both routes remain pending until CA action; only the CA approves/rejects and creates the final scoped Admin grant. The full role-form workflow details are maintained in [Users, Screens & Page Flows](https://app.notion.com/p/424520a4e11381828deae2b0206e838c).
- Resume / CV policy by role workflow: mandatory for Member Stage 2 profiles; the shared Member resume is used for Mentor / Instructor and Volunteer role requests; not required for HR applications; optional for Admin profiles. The Community Admin role is appointment-governed and does not create a separate public resume-registration route.
- Recruiter-facing fields and the <b>Open to recruiters</b> visibility choice remain governed by the Recruiter-Ready Profile policy (RMP-05). The owner-confirmed eligibility and consent rules are: Only a Member whose account/profile state is currently <b>Approved</b> may enable <b>Open to recruiters</b>. Pending Members cannot enable it or appear in recruiter discovery. When a Member loses Approved status for any reason, including suspension, the system must automatically reset the saved <b>Open to recruiters</b> setting to <b>OFF</b> and suppress recruiter discovery and direct profile access. If Approved status is later restored, the setting must remain <b>OFF</b>; the previous opt-in must not reactivate, and the Member must explicitly enable it again. Enforce the status and consent rules server-side for both search results and direct profile access. Do not duplicate or expose those private fields in public registration.
- Ordinary sign-in MFA is owner-confirmed for all account categories under Section 4. This is separate from founder-controlled emergency Community Admin recovery, where authenticator-app MFA remains an approved factor under the RMP-03 two-of-three procedure.
- Changes to role eligibility, recruiter visibility/consent, account deletion or privileged governance must be made in their respective canonical specifications.

## 10. Security and privacy invariants

- Server-side validation and authorization are required. Front-end-only validation or hidden controls are not security boundaries.
- Never expose passwords, OTPs, authenticator seeds or recovery secrets in logs, analytics, exports or recruiter-facing profile data.
- Do not use OTP verification as proof of identity, employment history, education or skill.
- Do not treat LinkedIn visibility or resume parsing as proof of every profile claim.
- Do not grant permissions or protected-module access from profile-category selection, a job title, successful login or a parsed resume.
- Recruiter discovery and profile access require the Member's <b>Open to recruiters</b> opt-in, current Approved account/profile status and the HR user's approved permission/organisation scope. Enforce all gates server-side for both search and direct record access; a non-Approved status overrides any saved preference.
- Keep the Member's entered profile data, imported values, reviewer observations and independently corroborated evidence distinguishable.

### Validation and error-message policy — owner-approved 10 December 2026

This policy applies to Member registration, professional-profile completion, sign-in, OTP verification and account recovery. It does not change the owner-approved field requirements, OTP limits, password rules, MFA requirements, session limits or recovery eligibility.

- <b>Ordinary form validation:</b> Show a clear, field-specific and corrective message beside the affected field. State what must be corrected. Preserve non-secret inputs when validation fails.
- <b>Authentication and account recovery:</b> Use generic, non-enumerating responses. Do not reveal whether an account exists, whether a contact destination is registered, or which part of a credential was correct.
- <b>Password guidance:</b> Display the approved 8–16 character and four-class requirements before submission. Feedback may identify which requirement is unmet, but must never echo or expose the submitted password.
- <b>OTP feedback:</b> Distinguish an incorrect code, expired code, per-code attempt limit, resend cooldown and temporary verification pause. Explain the next permitted action without disclosing account existence.
- <b>Accessibility:</b> Associate each field error programmatically with its field; make errors perceivable to screen readers; move focus to an error summary or the first invalid field after a failed submission where appropriate; never rely on colour alone. The behaviour must remain clear on mobile.
- <b>Secret handling:</b> Clear password and OTP inputs after a security-sensitive failure. Preserve non-secret inputs where safe. Never expose or log passwords, OTPs, authenticator secrets or recovery secrets.
- <b>Consistency:</b> Maintain a shared message catalogue and consistent meaning across registration, login, OTP and recovery screens. Stylistic wording refinements are allowed if they preserve the approved meaning and security behaviour. Any change that could reveal account existence, expose a secret or alter an approved security rule requires owner/security review.

Suggested baseline messages:

| Situation | Baseline message |
| --- | --- |
| Required field missing | This field is required. |
| Invalid email | Enter a valid email address. |
| Invalid phone | Enter a valid phone number, including country code. |
| Password requirements not met | Use 8–16 characters and include at least one uppercase letter, one lowercase letter, one number and one symbol. |
| Common or compromised password | Choose a different password. This password is too common or appears in a known compromised-password list. |
| Incorrect OTP | That code could not be verified. Check it and try again. |
| Expired OTP | This code has expired. Request a new code. |
| OTP attempt limit reached | Too many incorrect attempts. Request a new code. |
| Verification temporarily paused | Verification is temporarily paused. Try again later. |
| Resend cooldown | You can request another code after the resend cooldown. |
| Login failure | Email or password is incorrect. |
| Password-recovery request | If the account and selected contact method are eligible, we will send a verification code. |

These baseline messages are implementation guidance under the approved policy, not a change to any authentication or recovery rule.

## 11. Remaining decisions and implementation parameters

RMP-09's core public Member registration, profile completion, email/password login with mandatory role-based MFA, owner-confirmed session timeouts, password-recovery channels, OTP security parameters and password policy are owner-confirmed. The Member-specific assisted recovery policy for combined loss of both registered, verified contact channels and all registered MFA authenticators was approved on 7 December 2026. The Member-only MFA-only-loss recovery policy, where at least one originally registered, verified contact channel remains accessible, was approved on 8 December 2026. The validation/error-message policy is owner-approved (10 December 2026) and is no longer an open owner decision. The following developer assessment remains open:

1. Developer design and security assessment of the approved Member assisted-recovery process for combined loss, including acceptable independent identity evidence, verification method, reviewer workflow, anti-fraud safeguards, secure evidence handling, audit design and acceptance tests.

The developer must implement and test the owner-confirmed OTP, password, MFA and session timeout policies, the approved Member MFA-only-loss recovery path and the approved combined-loss assisted-recovery flow; document the remaining NIST/OWASP deviations (including the 48-hour absolute session lifetime); and return technical choices, risks, mitigations and acceptance tests for the remaining developer-assessment items. The Member recovery policies do not extend to HR/Admin accounts or change Community Admin recovery under RMP-03. Do not change approved field names, stage boundaries, category options, existing recovery channels, OTP limits, password limits/composition rules, MFA role requirements or Community Admin recovery safeguards without explicit owner approval.

## 12. Status and canonical references

<b>RMP-09 — Partially resolved.</b> The two-stage Member registration, updated profile field catalogue, separate institute-training and official-certification sections, qualifying professional-experience classification, mandatory Member resume, LinkedIn requirement, email/password login with mandatory role-based MFA, owner-confirmed session timeouts, non-CA recovery choices, CA recovery boundary, OTP security parameters and password policy are owner-confirmed. OTP, password, mandatory MFA and session timeout parameters were approved on 7 December 2026. The Member-specific assisted-recovery policy for combined loss of both registered, verified contact channels and all registered MFA authenticators was approved on 7 December 2026. The Member-only MFA-only-loss recovery policy, requiring registered email/password plus a six-digit OTP to an existing registered, verified channel and fresh role-appropriate MFA enrollment before protected access, was approved on 8 December 2026. Mandatory MFA applies to all ordinary Member, HR, Admin and Community Admin sign-ins: Members may use a passkey (preferred) or authenticator-app TOTP; HR, Admin and Community Admin must use phishing-resistant passkey/WebAuthn with user verification or a FIDO2/WebAuthn hardware security key. The strongest requirement applies to accounts with multiple roles. Session limits are 1 hour inactivity and 48 hours maximum absolute lifetime for every account category. The validation/error-message policy was owner-approved on 10 December 2026; developer implementation and accessibility/security testing remain pending. The assisted-recovery evidence standard, technical design, implementation and security validation remain pending; the Member-specific policies do not extend to HR/Admin or change RMP-03 Community Admin recovery.

Related canonical documents:

- [Role × Module × Permission Matrix](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/role-module-permission-matrix.md) — account state, role and module-access gates.
- [RMP-03 — Volunteer & Community Admin Governance](https://rmp-03-volunteer-community-admin-governance.md) — founder identities and privileged CA recovery.
- [Product Guide](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/product.md) — product policy summary.
- [Users, Screens & Page Flows](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md) — screen and interaction flow.
- [Pending RMP Developer & Internal Team Discussion Brief](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/pending-rmp-developer-discussion.md) — remaining developer assessment and cross-RMP meeting items.

<b>Notion working references</b>

- <mention url="https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11">PacketPulse 2.0 — Product Guide</mention>
- <mention url="https://app.notion.com/p/424520a4e11381828deae2b0206e838c">PacketPulse 2.0 — Users, Screens & Page Flows</mention>
- <mention url="https://app.notion.com/p/42b520a4e11381c69873cb1697cfdf26">PacketPulse 2.0 — Pending RMP Developer & Internal Team Discussion Brief</mention>
- <mention url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64">PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance</mention>

<b>Versioned GitHub source:</b> [rmp-09-registration-profile-authentication.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md)
</content>
</page>