**Document status:** Owner-approved requirements — implementation validation pending
**Owner approval:** 4 December 2026; Mentor / Instructor clarification approved 6 December 2026
**Scope:** Mentor / Instructor eligibility; Volunteer role lifecycle and moderation authority; Community Admin governance; founder-controlled emergency recovery.

## 1. Purpose and role model

RMP-03 defines the eligibility, appointment, duties, permissions, review, resignation and removal rules for Mentor / Instructor and Volunteer responsibilities, together with Community Admin appointment, continuity and emergency recovery.

There is one community-support role name: **Volunteer**. There is no separate Moderator role. Volunteers may perform moderation actions only through individually assigned, scoped permissions. The Community Admin (CA) role is separate and carries community-governance authority.

This document records approved product requirements. It is not evidence that the application has implemented or passed security validation for these requirements.

## 2. Mentor / Instructor

- Mentor and Instructor are one combined role, not separate roles.
- The role is not selectable during initial registration.
- For a Member-initiated request, more than two years of relevant professional experience is the normal eligibility guideline; the CA makes the final decision rather than applying it as an automatic form-validation rule.
- A Member may request the role after the Member profile has successfully completed review and approval. LinkedIn profile information and relevant professional experience details are reviewed using the existing approved Member profile; the role request must not duplicate shared profile or resume data.
- The CA may also proactively nominate or designate any Member whose profile has successfully completed review and approval and whom the CA personally knows. This CA-initiated route is not restricted by the more-than-two-years guideline and does not require a separate Member application.
- The CA makes the final appointment decision and approves the role grant and its explicit learner/session scope.
- The role does not automatically grant content ownership, assessment authoring, grading, result override or broad access to Member personal information.

## 3. Volunteer eligibility and appointment

### 3.1 Eligibility

Only an **Approved Member** may become a Volunteer. A pending, rejected, suspended or deactivated Member is not eligible while in that state.

A Member becomes eligible to submit a Volunteer request or receive a CA nomination only after at least **24 hours** have elapsed from the timestamp when the Member profile is approved. The period starts at profile approval, not account creation, and applies equally to Member-initiated requests and CA-initiated nominations.

The CA considers:

- Constructive participation in the community.
- Good conduct and respectful behavior.
- Reliability and responsibility.
- Willingness to help other Members.
- Ability to follow community guidelines and moderation instructions.

### 3.2 Appointment routes

An Approved Member may request to become a Volunteer, or a CA may proactively nominate an Approved Member. A request or nomination does not guarantee appointment; the CA makes the final decision.

### 3.2.1 Volunteer request / nomination details

For a Member-initiated request, keep the form short and flexible. The two required prompts are:

- **Areas Where I Can Help:** allow multiple selections, free text and custom values. Examples may include Member support, onboarding assistance, community engagement, report review, moderation support, events and resource coordination; this is not a closed list.
- **Motivation and Proposed Contribution:** a short free-text response describing the Member's intended contribution.

Optional prompts may include previous volunteering or community-support experience, preferred community spaces or activities, previous moderation experience, availability or preferred time commitment, languages and additional notes. These prompts remain optional and adaptable; they are not rigid eligibility requirements.

Reuse relevant information from the Member's existing approved profile and resume. Do not duplicate identity/contact details, LinkedIn information or the resume already collected for Member profile completion. A CA-initiated nomination may use the same flexible intake details where helpful, but does not require the Member to submit a self-request form. The CA may request clarification where needed.

The request or nomination is considered by the CA and does not itself grant Volunteer status or moderation access. The CA makes the final appointment decision. Existing onboarding, confidentiality acknowledgement, orientation and explicit action/community-space assignment requirements remain mandatory before moderation permissions activate.

### 3.3 Onboarding and activation

Before receiving moderation permissions, an appointed Volunteer must:

1. Accept the Volunteer responsibilities and community guidelines.
2. Acknowledge confidentiality requirements and responsible handling of Member information.
3. Complete basic orientation covering permitted actions, prohibited actions and escalation procedures.
4. Receive explicit community-space assignments and individual permissions from a CA.
5. Have the appointment, onboarding completion, space assignments and permission grants recorded.

Appointment alone does not grant moderation access. Moderation permissions become active only after onboarding is complete and the CA explicitly assigns them.

## 4. Volunteer permission model

### 4.1 Individual grants and assigned spaces

The CA individually assigns the actions and community spaces needed for each Volunteer’s responsibilities. Volunteers may moderate only the spaces explicitly assigned to them. They do not receive automatic access to all community spaces.

Different Volunteers may receive different permissions. Different permission sets do not create seniority or a hierarchy.

The system must enforce each permission and its space scope on the server side. Hiding a control in the interface is not an authorization control.

### 4.2 Permitted moderation actions

Where the CA has explicitly granted the action for an assigned space, a Volunteer may:

- Review reports.
- Hide inappropriate posts, comments or other supported content.
- Restore hidden content, subject to the conflict rule in Section 5.
- Lock and unlock discussions.
- Record incidents and escalate concerns.
- Assist Members and support assigned community activities, events and resources.

A reason must be recorded when content is hidden. Hidden content must remain recoverable. Actions and subsequent restoration or reversal must be auditable.

### 4.3 Actions not granted to Volunteers

Volunteers must not:

- Permanently delete community content.
- Suspend, deactivate or restrict Member accounts.
- Change Member roles or permissions.
- Grant, modify or revoke another person's permissions.
- Perform unrestricted account administration.
- Change global platform configuration.
- Access Finance or restricted HR records unless a separate, applicable permission is explicitly approved under the relevant governance rules.

Serious incidents, including threats, harassment, repeated abuse, privacy violations, account compromise and disputes involving the Volunteer, must be escalated to a CA.

## 5. Volunteer-to-Volunteer moderation conflicts

There is no hierarchy between Volunteers. One Volunteer cannot overrule or reverse another Volunteer's moderation decision merely because they also hold the Volunteer role.

When a Volunteer wants to challenge, reverse or modify another Volunteer's moderation action:

1. The Volunteer must notify a CA and provide the relevant context.
2. The CA reviews the original action and the proposed change.
3. **CA approval is mandatory before the action is reversed or modified.**
4. The CA makes the final decision.
5. The original action, challenge, CA decision, reason, approving CA and timestamps must be recorded.

Example: if Volunteer A hides a post and Volunteer B believes it should be visible, B must notify the CA. B cannot restore the post until the CA approves the change.

This rule applies regardless of which Volunteer performed the original action. A Volunteer may not settle a disagreement by independently changing another Volunteer's moderation action.

## 6. Review schedule and automatic reminders

- The first Volunteer review is due **15 days after appointment**.
- Subsequent reviews are due every **90 days**.
- The CA may initiate an additional review at any time following a serious incident, repeated concern, inactivity, a change in responsibilities or another relevant issue.
- The platform must automatically prepare review reminders. The CA must be able to see upcoming, due and overdue reviews and previous review outcomes.

Review outcomes may include continuing the appointment unchanged, changing responsibilities or permissions, providing guidance/training, temporarily suspending permissions, or revoking the appointment. The CA must record the outcome and any permission changes.

## 7. Volunteer appointment duration, resignation and removal

### 7.1 Appointment duration

A Volunteer appointment has no fixed expiry date. It continues until the Volunteer resigns or the CA revokes the appointment, subject to the required review cycle.

### 7.2 Resignation

A Volunteer who wishes to resign must inform the CA through **WhatsApp or email**. The CA should acknowledge the resignation, confirm its effective date and arrange a handover where practical. There is no mandatory notice period; immediate resignation is permitted.

When the appointment ends, all Volunteer permissions and assigned-space access must be revoked.

### 7.3 Temporary suspension and revocation

The CA may temporarily suspend some or all Volunteer permissions, immediately restrict access where needed to protect Members or the platform, modify responsibilities, reinstate permissions after review, or revoke the Volunteer appointment.

The decision, reason, date, affected permissions and reviewing CA must be recorded. The Volunteer should be informed of the decision and reason unless doing so could compromise an investigation or community safety. Moderation history must be preserved.

Revoking Volunteer status does not automatically revoke the person's Approved Member status.

## 8. Community Admin limits and provisioning

### 8.1 Maximum number

PacketPulse may have a maximum of **five active Community Admins**. Initially, there must be **one active CA**. The backend must enforce the five-CA limit, including against simultaneous appointment attempts.

### 8.2 Initial Community Admin

The first and only initially provisioned CA account is:

- [**kartikbinzade@gmail.com**](mailto:kartikbinzade@gmail.com)

### 8.3 Configured founder identities

The configured founder identities are:

- [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com)
- [packetpulse25@gmail.com](mailto:packetpulse25@gmail.com)
- [packetpulse@outlook.com](mailto:packetpulse@outlook.com)

These three email identities are controlled by three different people. They form the founder identity allowlist for the agreed founder-controlled governance and emergency-recovery rules. The allowlist does not automatically create three CA accounts or grant CA status. Initially only [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com) is provisioned as CA.

### 8.4 Eligibility and appointment of additional CAs

An additional CA must:

- Be an Approved Member.
- Already hold the Volunteer role.
- Have completed Volunteer onboarding.
- Be considered suitable and trusted by the existing CA team.
- Receive an explicit CA appointment.

Volunteer status alone never grants CA privileges.

Active CAs have equal authority for normal community administration. An existing active CA other than the candidate must authorize an appointment. The candidate cannot approve their own appointment. **Initial bootstrap exception:** because the platform starts with one CA, the initial CA may authorize appointment of the second CA. The five-active-CA limit always applies. Appointment decisions and approvals must be audit logged.

Active CAs have equal authority for normal community administration. This does not create a Volunteer hierarchy.

### 8.5 CA removal

A CA cannot authorize their own removal.

- **Ordinary CA removal, outside the independent-review enforcement route:** at least one other active CA must approve the removal. The affected CA's administrative access must be revoked when removal takes effect, and the reason, approving CA and timestamp must be recorded.
- **Primary CA-consequence authority arising from an independent-review finding under RMP-18 — Product Owner decision confirmed 1 January 2027:** when available and non-conflicted, only the initial CA account expressly identified in Section 8.2 may decide and execute a CA suspension, removal or CA-permission change arising from a `Substantiated` or `Partially substantiated` finding. The initial CA independently decides the proportionate consequence and records reasons, finding reference, evidence considered, exact affected permissions/status, effective time, duration/review condition, notification and audit trail.
- **Exceptional two-founder fallback — Product Owner decision confirmed 2 January 2027:** if the initial CA is the complaint subject, personally/materially conflicted, has recused, or is unavailable to act within the 48-hour response window defined below (subject to immediate routing triggers), the CA consequence may instead be decided and executed jointly by **at least two of the three configured founder identities** in Section 8.3. They must be two distinct people, independently authenticated under the existing founder-authentication controls, and each must be non-conflicted and not implicated in the complaint. The initial CA is excluded from the two approvals whenever the initial CA is the subject, conflicted, recused or is the unavailable person.
- **Initial CA consequence-decision timer — Product Owner decision confirmed 2 January 2027:** where the initial CA remains eligible, the 48-hour elapsed-calendar-hour timer applies only to a `Substantiated` or `Partially substantiated` independent-review finding requiring a CA-consequence decision. Start the timer only when the complete reviewer decision package—authoritative finding, material evidence relied on, affected CA's response, and proposed consequence/recommendation—is available in the initial CA's restricted COC decision queue and the canonical in-app notice is available. Record the start and due timestamps in UTC; the due time is exactly 48 hours after the start. Send one in-app reminder through the canonical Notification Centre at 24 hours, deduplicated per case/decision window. No external email provider or channel is selected or required by this decision. By the deadline, the initial CA must record a reasoned consequence decision, including a reasoned no-further-action decision where appropriate. Opening/acknowledging the package or saving an incomplete draft does not count.
- **Timer expiry:** if no reasoned consequence decision is recorded by 48 hours, treat the initial CA as unavailable for this case only and automatically activate the restricted two-founder decision queue. Expiry does not suspend, remove, change permissions or impose any other sanction automatically, and does not change the initial CA's general role or status.
- **Immediate fallback:** do not wait for the 48-hour timer if the initial CA is the subject, declares a material conflict or recuses, or has documented unavailability known to prevent a decision within the full 48-hour window. Record the trigger and a minimal supporting reference; do not record unnecessary medical or private personal details. A short absence that does not prevent a decision by the deadline is not, by itself, an immediate trigger.
- **Verified platform outage:** if a verified platform fault prevents access to the complete package or prevents a decision being submitted, pause the timer only for the verified period of loss of access, resume it when access is restored, and audit the outage and adjusted due time. Ordinary delay, weekends and holidays do not extend the timer; no discretionary extension is permitted.
- **Relationship to report SLA:** the 48-hour consequence timer is separate from and does not pause, reset or extend the RMP-18 8-calendar-day report-disposition target. The independent reviewer's reasoned finding is the report disposition for that target; the CA consequence is a linked, separately tracked governance action. A missed or at-risk 8-day target must still be recorded and escalated. Any founder who is the complainant, respondent, witness, materially involved in the events or otherwise has a material personal/professional/financial/governance conflict must recuse and cannot count. Both approving founders must review the authoritative independent-review finding, the affected CA's response and the proposed proportionate consequence; they decide only the consequence, not the investigation or factual/policy finding. Record each approval/authentication, recusal, evidence/finding reference, response considered, rationale/proportionality, exact affected permissions/status, effective time, duration/review condition, notifications and audit trail. This is a narrow CA-consequence authority only; it does not grant CA status, general CA powers or ordinary COC administration to founders, and it is separate from the two-of-three emergency CA access/administrative-continuity recovery process.
- **Insufficient eligible founders:** if two distinct, non-conflicted founder approvals cannot be obtained, no substitute authority is created. No other CA, independent reviewer, Admin, Volunteer or developer may act. Preserve evidence and existing urgent-safety controls, record the unresolved consequence and escalate for a further Product Owner governance decision. The accused CA must never decide their own case.
**Initial-CA consequence response window — Product Owner decision confirmed 2 January 2027:**

- **Immediate founder-queue trigger:** do not start or wait out the initial-CA response timer if the initial CA is the subject of the complaint, declares/has a material conflict, recuses, or has a documented absence/unavailability overlapping the decision window. Route the completed reviewer finding and case package directly to the restricted two-founder queue.
- **Timer start:** where none of the immediate triggers applies, start a maximum **48 consecutive elapsed calendar-hour** response window only when both (a) the complete consequence decision package is accessible in the initial CA's restricted COC queue and (b) the corresponding in-app notice is available in the canonical Notification Centre. The package must include the authoritative reviewer finding/reasons, relevant evidence, the affected CA's response and the case information needed to decide a proportionate consequence.
- **No acknowledgement requirement:** opening or acknowledging the notice is not required to start the clock and does not pause, reset or extend it. The initial CA must record a reasoned consequence decision in the case record; a reasoned decision to take no further action also counts. Merely opening, viewing, acknowledging the task or saving an incomplete draft is not a decision.
- **24-hour reminder:** if the case remains pending at 24 elapsed hours, issue one in-app reminder to the initial CA through the canonical Notification Centre. Deduplicate the reminder per case/decision window. This is an internal operational reminder, not a public or Member-facing notice, and does not select or require an external email provider.
- **48-hour expiry:** if no reasoned consequence decision is recorded by the response-window deadline, automatically route the case to the restricted founder decision queue requiring two eligible founder approvals. This transition activates the fallback only; it does not impose or execute a sanction. Preserve the original case and all evidence.
- **Keep the report and consequence clocks separate:** the authoritative independent-review finding is the report disposition measured against the original server-recorded submission timestamp + 8 calendar days. The CA consequence is a linked, separately tracked governance action; its 48-hour response window may run after the report disposition and never resets, pauses or extends the 8-day report target. If the report target is missed, record and escalate that breach under RMP-18; never auto-close or dismiss the case because either clock expires.
- **Verified platform outage:** if a verified platform-side fault prevents access to the restricted decision package/queue, pause only the 48-hour initial-CA response timer for the proven inaccessible interval and record the outage evidence and timestamps. This does not move the original 8-day report deadline; any resulting report-target breach must be recorded and escalated.
- The two-founder consequence decision remains subject to the conflict, independent authentication, evidence review, affected-CA response, proportionality and audit requirements above. No consequence is automatic at timer expiry.


### 8.6 CA resignation and continuity

A CA wishing to resign must inform the other active CAs through WhatsApp or email. A handover should be arranged. At least one active CA must remain at all times. If there is only one active CA, that CA must appoint an eligible replacement before resignation takes effect.

## 8.7 Independent reviewer pool for exceptional CA-subject complaints — appointment, finding and consequence boundaries confirmed

RMP-18 confirms a pre-approved pool of at least two independent reviewers for a CA-subject complaint when no other active CA is available, non-conflicted and able to take the case. A pool member is not a new permanent PacketPulse role and receives no standing access. Only a temporary, narrowly scoped, audited case grant may be issued after case acceptance and conflict/confidentiality checks.

The independent reviewer may investigate the assigned complaint, examine only necessary evidence, hear the complainant/respondent, record findings and provide a reasoned case report under the assigned mandate. The reviewer does not receive general CA, Admin, Volunteer, Operations Centre, Finance, HR, account-sanction or permission-management authority.

**CONFIRMED — finding versus consequence:** the reviewer issues the authoritative first-instance finding on the facts established and whether the relevant policy was breached (`Substantiated`, `Partially substantiated`, `Unsubstantiated` or `Inconclusive`), with reasons and evidence record, subject to the applicable appeal. Any recommended corrective action or sanction is advisory only. A reviewer finding does not itself suspend/remove a CA or change CA grants; those consequences require a separate authorised, non-conflicted governance decision.

**Preserved governance boundaries:** the maximum of five active CAs, requirement to keep at least one active CA, CA eligibility/appointment requirements and the three-founder emergency recovery process remain unchanged. Section 8.5 retains the initial CA as the primary authority for CA consequences arising from an independent-review finding, and now defines a narrow exception: if the initial CA is the subject, conflicted, recused or unavailable, at least two distinct, independently authenticated, non-conflicted founder identities may jointly decide and execute only the consequence. This is a separate, expressly approved authority; it does not change the emergency recovery process, authorise complaint investigation/adjudication by founders, or grant founders general CA powers.

**CONFIRMED — independent reviewer-pool appointment/revalidation:** each reviewer appointment and periodic revalidation requires at least two approvals from the three configured founder identities, representing two distinct people and independently authenticated under the approved RMP-03 founder-authentication controls. Any founder who is implicated, conflicted or is the reviewer candidate must recuse and cannot count toward the two approvals. Maintain at least two eligible reviewers; if two eligible, non-conflicted founder approvals are unavailable, do not complete the appointment/revalidation. This is a separate, expressly approved reviewer-pool authority only. It does not expand emergency CA recovery and does not authorize founders to adjudicate a complaint or suspend/remove a CA.

**Still OPEN:** decision-response period/target for the two-founder queue after fallback activation; safeguards if fewer than two non-conflicted founders are available; reviewer-pool member removal authority and appointment term/revalidation cadence; case assignment/selection and the exact independent appeal route/reviewer assignment; and fallback if all pool members are conflicted/unavailable. The two-founder fallback is limited to CA consequences arising from an independent-review finding under RMP-18. The reviewer cannot independently suspend/remove a CA or change CA grants.

See RMP-18 for the complaint/appeal process and RMP-24 for COC assignment, case records and temporary access controls.
## 9. Emergency Community Admin recovery

Emergency recovery authority belongs to the three configured founder identities listed in Section 8.3.

When an actual CA access or administrative-continuity issue requires recovery, **at least two of the three founder identities must jointly authorize it**. Because the three identities are controlled by three different people, the two approvals must come from two different people and be independently authenticated.

Each participating founder must independently authenticate using an approved factor: **authenticator-app MFA or email OTP**. Authenticator-app MFA must support **Google Authenticator** and **Microsoft Authenticator**. Email inbox access alone is insufficient, and the same person or identity cannot be counted twice. Authenticator-app MFA is an additional verification option; it does not replace or bypass the requirement for two distinct founder approvals.

Recovery is used only when an issue occurs; no additional routine recovery workflow is required. Recovery must be limited to restoring legitimate CA access or appointing an eligible replacement where necessary. Normal CA eligibility, appointment safeguards and the maximum of five active CAs remain applicable.

Every recovery attempt, founder authorization and successful recovery action must be logged and reviewable. Ordinary Admins, Volunteers and developers cannot independently authorize or bypass emergency CA recovery.

## 10. Audit and security requirements

The platform must preserve traceable records for:

- Volunteer appointment, onboarding completion and role status.
- Community-space assignments and individual permission grants, changes and revocations.
- Moderation actions, affected content/discussions, space, reason, actor, timestamp and outcome.
- Volunteer-to-Volunteer challenges and CA approvals.
- Reviews, reminders, review outcomes, suspension and revocation.
- CA appointment, approval, removal, resignation and handover.
- Founder recovery attempts, each independent authorization, authentication method, action and outcome.

Audit history must not be silently overwritten. Server-side authorization must enforce role state, action permission and assigned-space scope.

## 11. Developer implementation and acceptance checklist

The developer must implement and test, at minimum:

- [ ] One role name: Volunteer; no separate Moderator role.
- [ ] Approved Member-only Volunteer eligibility and request/nomination routes.
- [ ] CA appointment decision and suitability review.
- [ ] Required onboarding acknowledgements and completion state.
- [ ] Individual action grants and assigned-space restrictions.
- [ ] Server-side checks for every moderation action and space.
- [ ] Hide/restore and lock/unlock permissions; permanent deletion and Member-account sanctions denied to Volunteers.
- [ ] CA notification and mandatory approval before a Volunteer reverses or modifies another Volunteer's moderation action.
- [ ] Complete audit history for grants, moderation, conflicts, reviews and revocations.
- [ ] 15-day initial and 90-day recurring review scheduling, with automatic reminders and upcoming/due/overdue views.
- [ ] No fixed Volunteer appointment expiry; WhatsApp/email resignation procedure and prompt access revocation on exit.
- [ ] CA suspension, permission modification and Volunteer revocation workflows.
- [ ] Maximum five active CAs and one initial CA account.
- [ ] Initial CA provisioning only for [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com).
- [ ] Founder identity allowlist does not automatically create CA accounts.
- [ ] Additional CA candidate eligibility: Approved Member, onboarded Volunteer and explicit CA authorization.
- [ ] CA appointment/removal safeguards and the single-CA bootstrap exception.
- [ ] At least one active CA continuity rule and resignation handover.
- [ ] Two-of-three independent founder emergency authorization using authenticator-app MFA or email OTP; support Google Authenticator and Microsoft Authenticator and preserve the two-distinct-founder approval rule.
- [ ] Audit logging and validation of every emergency-recovery approval/action.
- [ ] Denial tests for out-of-scope spaces, ungranted actions, self-escalation, Volunteer account sanctions, CA-limit races and unauthorized recovery.

These are requirements and acceptance criteria. Passing them requires evidence from the actual application routes, APIs, database policies, storage and runtime tests; documentation alone is not implementation evidence.

## 12. Status and related canonical documents

**RMP-03 — Resolved (owner-approved 4 December 2026).** Requirements are approved; implementation and security validation remain pending.

Related documents:

- [Role × Module × Permission Matrix](role-module-permission-matrix.md)
- [Product Guide](../docs/product.md)
- [Users, Screens & Page Flows](../docs/user-flows.md)
- [Pending RMP Developer & Internal Team Discussion Brief](pending-rmp-developer-discussion.md)