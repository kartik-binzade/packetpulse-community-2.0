<!-- Notion snapshot | source_id: 42c520a4-e113-814b-8906-dcbd1b0d9d64 | source_url: https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64?pvs=204 | last_edited: 2026-12-20T16:33:25.511Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64 as of 2026-12-20T16:33:25.511Z:
<page url="https://app.notion.com/p/42c520a4e113814b8906dcbd1b0d9d64" icon="⚖️">
<ancestor-path></ancestor-path>
<properties>
{"title":"PacketPulse 2.0 — RMP-03 Volunteer & Community Admin Governance"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"⚖️"}</iconMetadata>
<content>
> <b>Source ownership — 20 December 2026:</b> This page remains the complete original owner-approved RMP-03 source record and the dedicated Notion source for RMP-03. The versioned Git specification is [rmp-03-volunteer-community-admin-governance.md](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-03-volunteer-community-admin-governance.md). The [Platform Governance & Admin Permissions](https://app.notion.com/p/43b520a4e11381789eebf0f7209b181d) page is now a concise navigation/status index only; it does not reproduce or supersede this specification. RMP-03 remains resolved at requirements level; application implementation and independent security validation remain separate and pending.

<b>Document status:</b> Owner-approved requirements — implementation validation pending<br /><b>Owner approval:</b> 4 December 2026; Mentor / Instructor clarification approved 6 December 2026<br /><b>Scope:</b> Mentor / Instructor eligibility; Volunteer role lifecycle and moderation authority; Community Admin governance; founder-controlled emergency recovery.

## 1. Purpose and role model

RMP-03 defines the eligibility, appointment, duties, permissions, review, resignation and removal rules for Mentor / Instructor and Volunteer responsibilities, together with Community Admin appointment, continuity and emergency recovery.

There is one community-support role name: <b>Volunteer</b>. There is no separate Moderator role. Volunteers may perform moderation actions only through individually assigned, scoped permissions. The Community Admin (CA) role is separate and carries community-governance authority.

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

Only an <b>Approved Member</b> may become a Volunteer. A pending, rejected, suspended or deactivated Member is not eligible while in that state.

At least 24 hours must have elapsed from the timestamp when the Member profile was approved before the Member may submit a Volunteer request or receive a CA nomination. The period starts at Member profile approval, not account creation, and applies equally to Member-initiated requests and CA-initiated nominations.

The CA considers:

- Constructive participation in the community.
- Good conduct and respectful behavior.
- Reliability and responsibility.
- Willingness to help other Members.
- Ability to follow community guidelines and moderation instructions.

### 3.2 Appointment routes

An Approved Member may request to become a Volunteer, or a CA may proactively nominate an Approved Member. A request or nomination does not guarantee appointment; the CA makes the final decision.

#### Volunteer request / nomination details

For a Member-initiated request, keep the form short and flexible. The two required prompts are:

- <b>Areas Where I Can Help:</b> allow multiple selections, free text and custom values. Examples may include Member support, onboarding assistance, community engagement, report review, moderation support, events and resource coordination; this is not a closed list.
- <b>Motivation and Proposed Contribution:</b> a short free-text response describing the Member's intended contribution.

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
3. <b>CA approval is mandatory before the action is reversed or modified.</b>
4. The CA makes the final decision.
5. The original action, challenge, CA decision, reason, approving CA and timestamps must be recorded.

Example: if Volunteer A hides a post and Volunteer B believes it should be visible, B must notify the CA. B cannot restore the post until the CA approves the change.

This rule applies regardless of which Volunteer performed the original action. A Volunteer may not settle a disagreement by independently changing another Volunteer's moderation action.

## 6. Review schedule and automatic reminders

- The first Volunteer review is due <b>15 days after appointment</b>.
- Subsequent reviews are due every <b>90 days</b>.
- The CA may initiate an additional review at any time following a serious incident, repeated concern, inactivity, a change in responsibilities or another relevant issue.
- The platform must automatically prepare review reminders. The CA must be able to see upcoming, due and overdue reviews and previous review outcomes.

Review outcomes may include continuing the appointment unchanged, changing responsibilities or permissions, providing guidance/training, temporarily suspending permissions, or revoking the appointment. The CA must record the outcome and any permission changes.

## 7. Volunteer appointment duration, resignation and removal

### 7.1 Appointment duration

A Volunteer appointment has no fixed expiry date. It continues until the Volunteer resigns or the CA revokes the appointment, subject to the required review cycle.

### 7.2 Resignation

A Volunteer who wishes to resign must inform the CA through <b>WhatsApp or email</b>. The CA should acknowledge the resignation, confirm its effective date and arrange a handover where practical. There is no mandatory notice period; immediate resignation is permitted.

When the appointment ends, all Volunteer permissions and assigned-space access must be revoked.

### 7.3 Temporary suspension and revocation

The CA may temporarily suspend some or all Volunteer permissions, immediately restrict access where needed to protect Members or the platform, modify responsibilities, reinstate permissions after review, or revoke the Volunteer appointment.

The decision, reason, date, affected permissions and reviewing CA must be recorded. The Volunteer should be informed of the decision and reason unless doing so could compromise an investigation or community safety. Moderation history must be preserved.

Revoking Volunteer status does not automatically revoke the person's Approved Member status.

## 8. Community Admin limits and provisioning

### 8.1 Maximum number

PacketPulse may have a maximum of <b>five active Community Admins</b>. Initially, there must be <b>one active CA</b>. The backend must enforce the five-CA limit, including against simultaneous appointment attempts.

### 8.2 Initial Community Admin

The first and only initially provisioned CA account is:

- [<b>kartikbinzade@gmail.com</b>](mailto:kartikbinzade@gmail.com)

### 8.3 Configured founder identities

The configured founder identities are:

- [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com)
- [packetpulse25@gmail.com](mailto:packetpulse25@gmail.com)
- [packetpulse@outlook.com](mailto:packetpulse@outlook.com)

These three email identities are controlled by three different people. They form the founder identity allowlist for the agreed founder-controlled governance and emergency-recovery rules. The allowlist does not automatically create three CA accounts or grant CA status. Initially only [kartikbinzade@gmail.com](mailto:kartikbinzade@gmail.com) is provisioned as CA.

### 8.4 Eligibility and appointment of additional CAs

Active CAs have equal authority for normal community administration.

An additional CA must:

- Be an Approved Member.
- Already hold the Volunteer role.
- Have completed Volunteer onboarding.
- Be considered suitable and trusted by the existing CA team.
- Receive an explicit CA appointment.

Volunteer status alone never grants CA privileges.

An existing active CA other than the candidate must authorize an appointment. The candidate cannot approve their own appointment. <b>Initial bootstrap exception:</b> because the platform starts with one CA, the initial CA may authorize appointment of the second CA. The five-active-CA limit always applies. Appointment decisions and approvals must be audit logged.

Active CAs have equal authority for normal community administration. This does not create a Volunteer hierarchy.

### 8.5 CA removal

A CA cannot authorize their own removal. At least one other active CA must approve removal. The affected CA's administrative access must be revoked when removal takes effect, and the reason, approving CA and timestamp must be recorded.

### 8.6 CA resignation and continuity

A CA wishing to resign must inform the other active CAs through WhatsApp or email. A handover should be arranged. At least one active CA must remain at all times. If there is only one active CA, that CA must appoint an eligible replacement before resignation takes effect.

## 9. Emergency Community Admin recovery

Emergency recovery authority belongs to the three configured founder identities listed in Section 8.3.

When an actual CA access or administrative-continuity issue requires recovery, <b>at least two of the three founder identities must jointly authorize it</b>. Because the three identities are controlled by three different people, the two approvals must come from two different people and be independently authenticated.

Each participating founder must independently authenticate using an approved factor: <b>authenticator-app MFA or email OTP</b>. Authenticator-app MFA must support <b>Google Authenticator</b> and <b>Microsoft Authenticator</b>. Email inbox access alone is insufficient, and the same person or identity cannot be counted twice. Authenticator-app MFA is an additional verification option; it does not replace or bypass the requirement for two distinct founder approvals.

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

<b>RMP-03 — Resolved (owner-approved 4 December 2026).</b> Requirements are approved; implementation and security validation remain pending.

Related documents:

- Role × Module × Permission Matrix
- Product Guide
- Users, Screens & Page Flows
- Pending RMP Developer & Internal Team Discussion Brief
</content>
</page>