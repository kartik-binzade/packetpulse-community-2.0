# PacketPulse 2.0 — Illustration & Artifact Ideas Review

**Document type:** Illustration, interaction and UI artifact review
**Version:** Maintained Working Draft 1.0
**Prepared:** 19 December 2026
**Working status:** Creative recommendations for Claude to refine
**Authority:** Proposal only; not an owner-approved product specification
**Audience lens:** Public visitors; Fresher/learner Members; Experienced Professional Members; contributors and Mentors / Instructors; HR / Recruiters / Employers; Volunteers with assigned moderation duties; Admins and Community Admin
**Companion documents:** [Creative UX, Visual Identity & Content Direction](creative-ux-visual-identity-content-direction.md) · [Phase 1 Working Specification](phase-1-working-specification.md)
**Repository path:** `PacketPulse_Documentation/docs/creative-direction/illustration-artifact-ideas-review.md`
**Source baseline reviewed:** Product Guide, Users/Screens & Page Flows, Design System Laws, RMP-05, RMP-11, RMP-15, RMP-16, RMP-17, RMP-19, RMP-23 and current access/privacy rules.

## Creative approach

The interface should speak clearly to the person performing the task. Shared, public, account and hiring workflows should use plain language; recruiter tasks must not depend on networking knowledge. Learning, lab and engineering experiences should preserve accurate technical terminology where it helps the user do real technical work. A technical motif may sit in a secondary caption, illustration detail or optional explainer when it adds meaning.

Examples:

- **Candidate profile:** professional background, skills and supporting evidence; optional `Evidence trace` micro-label.
- **Learning path:** structured learning sequence; optional route illustration.
- **Practical lab:** logical topology and simulated CLI, described accurately rather than hidden behind generic language.
- **Mentor workspace:** assigned learners and sessions; no implied global learner access.
- **Moderation queue:** review items and available actions within assigned spaces.
- **Community Operations Centre:** governed operational work, with global and delegated permissions clearly separated.

The role model has no separate Moderator role: moderation is a set of explicitly assigned Volunteer duties within approved community spaces. The visual vocabulary can use packets, nodes, routes, topology and pulse, but these are design opportunities rather than mandatory motifs. Claude may propose alternatives, combine concepts, or discard an idea if a better treatment serves the task.

**Effort estimates** below are relative UX/engineering estimates, not developer estimates or commitments. **Impact** is a qualitative expectation, not measured product data.

---

# 1. Review of supplied ideas

## A. Anatomy-based UI components

### A1. Packet-anatomy card

**Disposition: REWORK** — the structured header/body/footer is useful, but a literal checksum is the wrong analogy for course progress and could imply integrity verification that does not exist.

- **Plain label:** Learning resource / Course
- **Technical wink:** Packet layout — `Header · Payload · Status`
- **Example:**
  - `Routing Fundamentals`
  - `Intermediate · 6 lessons · VLANs, OSPF`
  - `Understand route selection and common adjacency issues.`
  - Footer: `4 of 6 lessons completed · Continue`
- **Where / audience:** Course catalogue, learning paths, resource cards and related-content panels. Mainly learners; a similar information hierarchy can support recruiter vacancy/candidate cards without exposing the technical metaphor as the primary label.
- **Effort:** Low–medium.
- **Expected impact:** Medium engagement; medium usability through consistent scanning; low–medium retention impact.
- **Refinement note:** Keep the anatomy as an adaptable card pattern, not a fixed packet template for every object. Use actual progress criteria from the course workflow. Course completion must not be presented as assessment success or verified skill.

### A2. Hex-style data rows

**Disposition: REWORK** — useful for genuinely technical values, but hex offsets and a hex-grid background would make ordinary metrics and recruiter data harder to scan.

- **Plain label:** Technical details / Configuration
- **Technical wink:** `Offset · Field · Value` or monospaced protocol fields
- **Example:** `VLAN ID  120` · `Interface  Gi0/1` · `Admin state  Enabled`
- **Where / audience:** Technical resource detail, approved lab configuration/CLI views, and technical evidence detail where supported. Mainly learners and engineers. Recruiter dashboards should use normal labels and values.
- **Effort:** Low for typography/table styling; medium if linked to real structured technical data.
- **Expected impact:** Medium engagement for technical learners; medium trust when values are accurate; neutral recruiter impact.
- **Refinement note:** Use monospace only for commands, addresses, identifiers, offsets and code-like values. A subtle grid may be tried in an illustration, not behind every table. Avoid decorative hex values or fabricated packet data.

### A3. TTL timers

**Disposition: REWORK** — an expiry indicator is useful when a real deadline exists; a generic countdown or limited-offer timer would create false urgency.

- **Plain label:** Expires in / Closes on
- **Technical wink:** `Expiry · TTL` in a secondary technical detail, when relevant
- **Example:** `Verification code expires in 09:42.` / `Applications close on 24 May.`
- **Where / audience:** OTP verification, a genuinely time-bounded session or task if later approved, and vacancy deadline information. Relevant users across the product; tailor the presentation to the current task; strongest trust impact on account and hiring flows.
- **Effort:** Low for a real expiry timestamp; medium for server-synchronised session/task timers.
- **Expected impact:** High trust and task completion when it explains a real limit; negative impact if it is decorative or creates urgency.
- **Refinement note:** Do not use a countdown for job listings or limited offers when a clear date is enough. Lab session TTL/expiry is still subject to RMP-16 developer assessment; do not assume a lab timer policy.

## B. Interactive learning artifacts

### B1. Packet journey explorer

**Disposition: REWORK** — a visual path explorer fits the product, but it must not imply that PacketPulse is transmitting or capturing real packets.

- **Plain label:** Network path
- **Technical wink:** `Logical flow · Hop trace`
- **Example microcopy:** `Follow how a request reaches its destination.` Secondary note: `Illustrative logical flow — not live network traffic.`
- **Where / audience:** A technical explainer, learning resource or a future supported lab view. Mainly learners; recruiters may see a static, plain-language illustration in public content.
- **Effort:** Medium–high depending on interaction and protocol detail.
- **Expected impact:** High learning engagement; medium trust if the simulation boundary is clear.
- **Refinement note:** RMP-16 describes a logical graph with nodes/links and a logical flow data object; it excludes actual packet transmission, packet capture and packet-level performance measurement. Any lab-linked version should stay within the supported logical topology and protocol feature model. Avoid promising a universal vendor forwarding pipeline.

### B2. Header decoder

**Disposition: REWORK** — strong learning interaction, but initially position it as an explainer rather than a graded quiz or real-capture decoder.

- **Plain label:** Header explorer
- **Technical wink:** `Field decoder · MAC / IP / TCP`
- **Example microcopy:** `Select a field to see what it tells you.` / `Source address identifies where the packet originates.`
- **Where / audience:** Resource detail, guided learning content or a future practice module. Learners/engineers only; it is not a recruiter workflow.
- **Effort:** Medium.
- **Expected impact:** High engagement and learning comprehension; limited direct hiring impact.
- **Refinement note:** Use prepared examples and make field semantics accurate. Provide click/tap and keyboard alternatives to drag-and-drop. If it records a graded result or contributes to a credential, that moves into the open RMP-17 assessment requirements.

### B3. Handshake animator

**Disposition: KEEP, WITH REWORKED FAILURE MODES** — the TCP three-way handshake is a strong, bounded explainer and the sequence is recognisable to the technical audience.

- **Plain label:** Connection setup
- **Technical wink:** `SYN → SYN-ACK → ACK`
- **Example microcopy:** `See how a TCP connection is established.` / Toggle label: `Show a failure case`
- **Where / audience:** Networking fundamentals, TCP resources and a future learning pathway. Mainly learners; a simplified static version could appear in public resources.
- **Effort:** Medium.
- **Expected impact:** High engagement; medium–high learning value.
- **Refinement note:** Do not treat a silent drop, timeout, explicit rejection and TCP RST as the same failure. Use distinct scenarios such as `No response`, `Connection reset` and `Connection rejected`, with accurate explanations. Label the animation as a conceptual demonstration, not live traffic.

### B4. Mini packet-capture lab

**Disposition: DROP AS CURRENTLY WORDED; REVISIT AS A SEPARATE CONCEPT** — “packet-capture lab” implies a capability expressly excluded from RMP-16's current P1 boundary.

- **Possible future plain label:** Sample packet inspector
- **Possible technical wink:** `Synthetic trace · Frame details`
- **Example microcopy:** `Inspect this sample exchange and identify the unusual request.`
- **Where / audience:** A future standalone learning exercise, only after its relationship to RMP-16 is clarified. Learners/engineers.
- **Effort:** High.
- **Expected impact:** Potentially high engagement and learning value; high trust risk if the data is mistaken for a real capture.
- **Refinement note:** A future fixed, synthetic dataset could be explored as a read-only learning example, not as a live capture, PCAP importer or real packet simulator. It must be clearly labelled sample data. RMP-16 currently excludes packet capture from P1, so this is not a current lab build recommendation.

### B5. Subnet and MTU playgrounds

**Disposition: REWORK INTO TWO SMALLER TOOLS** — subnet planning and MTU behaviour teach different concepts and deserve separate explanations.

- **Plain label:** Subnet planner / MTU explorer
- **Technical wink:** `CIDR · Prefix · Path MTU`
- **Example microcopy:** `Enter an IPv4 network and prefix to explore the address range.` / `See how the configured MTU affects a path.`
- **Where / audience:** Learning resources, networking fundamentals and possibly future practice modules. Learners/engineers; recruiters may see the resulting topic labels but are unlikely to use the tools.
- **Effort:** Medium for a focused IPv4 subnet tool; medium–high for a technically accurate MTU explorer.
- **Expected impact:** High learning engagement; medium retention through reusable utility.
- **Refinement note:** Keep IPv4 and IPv6 behaviour distinct. RMP-16 currently excludes IPv6 from its P1 feature set and excludes real latency/throughput/packet-loss measurements. Do not present a calculated illustration as a live network measurement. Explain IPv4 fragmentation and IPv6 source-only fragmentation correctly if those concepts are included.

## C. Brand and visual assets

### C1. Packet-trace hero

**Disposition: REWORK** — a packet travelling through nodes can become a recognisable signature, but a perpetual looping animation may distract and imply live network activity.

- **Plain label:** Hero illustration / See the path
- **Technical wink:** `Packet route · Node path`
- **Example copy:** `Understand the network. Shape what comes next.`
- **Where / audience:** Public homepage hero and selected campaign/feature pages. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** Medium.
- **Expected impact:** High brand recognition and engagement; medium trust if clearly illustrative.
- **Refinement note:** Prefer a static-first composition with an optional brief, non-looping route reveal. Keep all important meaning visible without motion. Avoid world maps unless geography is actually relevant; a clean logical topology will be more distinctive.

### C2. Topology illustrations

**Disposition: KEEP** — this is one of the strongest reusable brand assets because it communicates relationships rather than generic technology decoration.

- **Plain label:** How it connects / System overview
- **Technical wink:** `Topology view · Nodes and links`
- **Example copy:** `See how the pieces work together.`
- **Where / audience:** Homepage, domain pages, technical articles, learning paths, logical lab previews and potentially evidence relationships. Relevant users across the product; tailor the presentation to the current task; technical audiences receive the subtle extra detail.
- **Effort:** Medium initially; low–medium for later reuse.
- **Expected impact:** High brand consistency and comprehension; medium–high engagement.
- **Refinement note:** Let each illustration represent a real relationship—device-to-device, skill-to-evidence, or learning-to-opportunity. Avoid random nodes. Use the selected brand palette and semantic colours rather than assigning an unrelated accent colour to every module.

### C3. Ping/pulse loader

**Disposition: REWORK** — the pulse motif is useful for brand feedback, but not as a perpetual loading animation.

- **Plain label:** Loading / Checking connection
- **Technical wink:** `Pulse` or `Reachability check`, only when relevant
- **Example microcopy:** `Loading results…` / `Checking the connection…`
- **Where / audience:** Shared loading, save, verification and status feedback components. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** Low–medium.
- **Expected impact:** Low–medium engagement; high perceived quality when feedback is honest and immediate.
- **Refinement note:** A short pulse can acknowledge a confirmed state change. Use determinate progress when available. Do not run a constant pulse for an unknown-duration task or imply that a real ping/health check is being performed.

### C4. Protocol-flag achievement badges

**Disposition: DROP AS AN ACHIEVEMENT SYSTEM** — SYN/ACK/FIN/RST describe protocol behaviour, not generic course, assignment or approval outcomes.

- **Plain label:** Completed / Approved / Needs review
- **Technical wink:** Reserve protocol flags for actual TCP explanations and diagrams.
- **Example microcopy:** `Course completed` / `Assignment approved` / `Review required`
- **Where / audience:** Product status labels, course progress, submissions and reviewer workflows. Relevant users across the product; tailor the presentation to the current task; clarity is more valuable than a technical joke here.
- **Effort:** Low to replace with a consistent status component.
- **Expected impact:** High trust and comprehension; lower confusion risk.
- **Refinement note:** Do not use FIN for course completion, ACK for assignment approval or RST for rejection. RMP-11 specifically prohibits telling Members that helpful resource submissions earn badges, rewards, activity credit or leaderboard advantage. The approved Member leaderboard is a separate, narrowly defined display; it does not justify arbitrary protocol-themed awards.

## D. Product vocabulary

### D1. “Uptime” streak / “Packet loss” for a missed day

**Disposition: DROP** — it turns attendance into a score and frames absence as failure; it is also an inaccurate use of packet loss.

- **Plain label:** Learning progress / Recent activity
- **Technical wink:** A small milestone route or `Last checkpoint`, not a missed-day joke.
- **Example microcopy:** `Your last saved checkpoint` / `Continue where you left off.`
- **Where / audience:** Member learning and progress areas. Learners/engineers.
- **Effort:** Low to avoid; medium if an existing streak system is already wired.
- **Expected impact:** A progress-centred alternative may improve retention without pressure; streak wording risks trust and negative sentiment.
- **Refinement note:** RMP-11 has explicit qualifying events and excludes logins, clicks, time spent and post volume. Its confirmed score/leaderboard model is separate from a daily attendance streak. Do not imply that missing a day damages a Member's standing.

### D2. Latency badge for fast completion / Throughput for weekly volume

**Disposition: DROP AS A REWARD METRIC** — it misuses network-performance terms and rewards speed or volume rather than demonstrated capability or useful contribution.

- **Plain label:** Assessment result / Learning progress
- **Technical wink:** Use latency/throughput only in actual networking lessons or measured network data.
- **Example microcopy:** `Assessment submitted` / `4 of 6 lessons completed` / `Practical task validated`
- **Where / audience:** Member progress, assessment and activity views. Learners/engineers; recruiter-facing evidence should show relevant outcomes, not weekly volume.
- **Effort:** Low to avoid; medium if a scoring dashboard is built around it.
- **Expected impact:** Higher trust by avoiding misleading awards; neutral-to-positive retention through meaningful progress.
- **Refinement note:** The owner-approved RMP-11 weighted model is Learning 30%, Practical Labs 40%, Assessments 25% and Helpful Technical Contributions 5%. All qualifying activity remains eligible irrespective of age; no time-based activity cutoff applies. Qualifying activity must be available in the Community Admin activity view and applicable published Member-facing leaderboard in real time after source persistence. Score normalization and per-event values remain for developer assessment and owner review. Do not reinterpret this as a speed or throughput contest. The Member leaderboard's visible fields are limited to rank, configured display name, overall weighted score and data freshness.

### D3. Job applications: “In transit → Acknowledged → Delivered”

**Disposition: REWORK** — a route visual is memorable, but these labels are ambiguous for a recruiter and can imply that an employer has received or acted on an application when that has not been confirmed.

- **Plain label:** Application status
- **Technical wink:** `Route status` as a small progress-line motif, not as the status vocabulary itself.
- **Possible status copy:** `Submitted` → `Received` → `In review` → `Decision recorded`.
- **Where / audience:** Member application history and recruiter application workspace, if/when the end-to-end application workflow is specified. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** High because it depends on application records, recruiter actions, transitions, permissions and notifications.
- **Expected impact:** Very high trust and engagement if status is accurate; serious trust risk if inferred or fabricated.
- **Refinement note:** These are proposed labels, not approved workflow states. Show `Received` only after a durable system record confirms receipt; show `In review` only after an authorised recruiter action; show a decision only after it is recorded. The current documentation defines Approved-Member-only JD contact/application access but does not fully define the application pipeline.

### D4. “Pinging…” loader / “Request timed out. Retry?” error

**Disposition: REWORK** — the technical language can be charming in the right diagnostic context, but should not replace clear system feedback.

- **Plain label:** Loading / Try again
- **Technical wink:** `Pinging…` only during an actual reachability check; `Request timed out` only when that request truly timed out.
- **Example microcopy:** `We couldn't load these results. Check your connection and try again.` / `The request timed out. Try again.`
- **Where / audience:** Shared error, loading and retry patterns. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** Low–medium.
- **Expected impact:** High clarity and trust; limited direct engagement impact.
- **Refinement note:** Make technical diagnostics available in details where useful, while keeping the primary message plain. Do not report a network timeout for validation, permission or server-application errors that have a different cause.

## E. Shareable growth assets

### E1. Certificate styled as a packet capture

**Disposition: DROP THE PACKET-CAPTURE CONCEPT; REWORK THE CREDENTIAL DESIGN** — a certificate needs to communicate issuer, credential type, criteria and authenticity, not resemble a network trace.

- **Plain label:** Certificate / Credential
- **Technical wink:** `Issue record · Credential ID · Verification reference` in a restrained metadata strip.
- **Example microcopy:** `Course completion` / `Issued for meeting the course requirements in version X.`
- **Where / audience:** Member credential area and a minimum-disclosure public verification page, if approved. Mainly learners; recruiters may verify authenticity through an authorised route.
- **Effort:** Medium–high.
- **Expected impact:** High trust and professional value if accurate; high reputational risk if credential meaning is unclear.
- **Refinement note:** RMP-17 remains OPEN. It distinguishes course-completion certificates, learning-path-completion certificates, skill/competency credentials and external Member-entered certifications. A design should not begin implying a verified competency until criteria and evidence are defined. RMP-15's certificate/reassessment package also has pending confirmation.

### E2. Public profile “ping” card

**Disposition: DROP THE PUBLIC VERSION; REWORK AS AN AUTHORISED RECRUITER PROFILE CARD** — recruiter visibility is consent- and permission-controlled, not a public contact card.

- **Plain label:** Candidate profile
- **Technical wink:** `Profile packet · Evidence trace` as a quiet secondary label.
- **Example microcopy:** `Professional background, skills and relevant evidence.` / `Visible to authorised recruiters while your profile is open to recruiters.`
- **Where / audience:** Authenticated HR candidate search and profile views. Mainly recruiters; Member privacy controls support the Member audience.
- **Effort:** Medium–high.
- **Expected impact:** Very high recruiter utility and trust; high privacy risk if exposed publicly.
- **Refinement note:** RMP-05 confirms that only currently Approved Members may enable Open to recruiters. Loss of Approved status resets it OFF; restored approval requires fresh opt-in. Authorised HR sees the defined professional profile within approved organisation/data scope. This does not make the profile public or authorise a shareable public link. Any future public share-card needs a separate privacy/consent decision.

---

# 2. Recruiter and employer-specific artifact ideas

These are proposals to close experience gaps around candidate discovery, evidence, vacancy handling and recruiter decision-making. Some are supported by existing product requirements; others depend on open RMPs or further workflow decisions.

## R1. Recruiter candidate discovery

**Disposition: ADD — HIGH PRIORITY** — the candidate-search capability and its core filters are already described; the experience needs a clear, useful recruiter-facing presentation.

- **Plain label:** Find candidates
- **Technical wink:** `Filter by skills, platforms and experience`
- **Example microcopy:** `Search approved, recruiter-visible profiles.` / Filters: `Role`, `Skills`, `Technology`, `Vendor`, `Experience`, `Location`, `Certification`, `Assessment results`.
- **Where / audience:** Approved HR workspace → Candidate search. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** Very high recruiter engagement and hiring utility; high trust if filters reflect real, permissioned data.
- **Refinement note:** Enforce HR approval, candidate-search grant, organisation/data scope, current Member approval and Open to recruiters on both search results and direct profile access. Do not expose Pending Members or non-consenting profiles. RMP-05 owner decisions are complete; developer implementation and server-side validation remain pending.

## R2. Candidate result card

**Disposition: ADD** — recruiters need to scan relevant profiles quickly before opening full details.

- **Plain label:** Candidate profile
- **Technical wink:** `Profile snapshot · Evidence markers`
- **Example content:** `Network Engineer` · `4 years' experience` · `Mumbai` · `Routing · Firewall · SD-WAN` · `Open to recruiters` (where appropriate). Skill labels distinguish `Member-declared` from actual assessment evidence.
- **Where / audience:** Candidate search results. Recruiters; the underlying Member profile data remains private and permission-controlled.
- **Effort:** Medium.
- **Expected impact:** High recruiter efficiency and engagement; high trust if the card does not overstate skills.
- **Refinement note:** Avoid a composite `fit score`, AI match percentage or ranking until matching criteria, source data and governance are explicitly defined. Do not expose contact/compensation details in a broad search card unless the authorised detail view requires them.

## R3. Recruiter-ready candidate profile

**Disposition: ADD — HIGH PRIORITY** — a recruiter needs a well-structured view of the professional record, not a raw CV dump.

- **Plain label:** Candidate profile
- **Technical wink:** `Profile record · Supporting evidence`
- **Example sections:** `Professional summary`, `Experience`, `Skills`, `Education`, `Certifications`, `Availability`, `Location & preferences`, `Resume`, `Contact`.
- **Where / audience:** HR candidate detail view. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** Very high recruiter utility and trust; significant retention through repeatable hiring workflow.
- **Refinement note:** The approved RMP-05 profile scope includes professional details across all defined field groups when the Member is Approved and opted in, subject to HR's candidate-search and organisation/data scope. Exact home address, DOB, government identity data and alternate personal contacts remain excluded. Do not make the profile public or infer values when fields are blank.

## R4. Skill evidence panel

**Disposition: ADD, BUT KEEP THE EVIDENCE MODEL PROVISIONAL** — this is one of the most valuable differentiators for recruiters, but RMP-17 has not yet finalised its assessment and credential rules.

- **Plain label:** Skill evidence
- **Technical wink:** `Evidence trace · Assessment record`
- **Example presentation:**
  - `Routing — Member-declared`
  - `OSPF troubleshooting — Assessment result recorded`
  - `Firewall policy — Verified skill` only where the approved criteria and supporting evidence record exist.
- **Where / audience:** Candidate profile, Member skills/evidence view and authorised HR detail. Relevant users across the product; tailor the presentation to the current task; especially recruiters.
- **Effort:** High.
- **Expected impact:** Very high trust and recruiter value; high risk if verification claims are overstated.
- **Refinement note:** Keep self-declared skills, course completion, lab attempts, assessment outcomes, verified skills, external certifications and employment evidence separate. Course/lab completion alone cannot create verified-skill status. RMP-17 must resolve assessment criteria, result disclosure, verification levels, certificate rules and reviewer processes before the final component contract is fixed.

## R5. Resume viewer and evidence access

**Disposition: ADD** — recruiters need a predictable way to inspect the Member's resume while access remains controlled.

- **Plain label:** Resume
- **Technical wink:** `Document record · Version / source`
- **Example microcopy:** `View resume` / `Resume updated on [date]` only if a reliable timestamp exists.
- **Where / audience:** Authorised recruiter candidate profile. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** High recruiter utility and trust.
- **Refinement note:** Use private storage and permission-checked access. Do not expose public URLs or cache resume files. Apply the existing export/deletion/retention rules. Do not imply that the resume or parsed values independently verify claims.

## R6. Role description builder

**Disposition: ADD — HIGH PRIORITY** — the documented HR flow already supports converting raw job-description text into structured, reviewable fields.

- **Plain label:** Create role
- **Technical wink:** `Role brief · Requirement map`
- **Example microcopy:** `Paste a job description to start.` / `Review the structured details before submitting.`
- **Where / audience:** Approved HR workspace → Roles / Job descriptions. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** Very high recruiter efficiency; high trust through structured and reviewable requirements.
- **Refinement note:** Missing/unknown details must remain blank or flagged; the system must not invent skills, experience or employer requirements. HR reviews and confirms the structured JD. Publication remains with Community Admin or an Admin holding the exact content-management grant. Public JD content must be safe and recruiter contacts redacted for public/Pending audiences.

## R7. Vacancy lifecycle panel

**Disposition: ADD** — separate job-content publication from HR's operational vacancy status so the user can understand the two different controls.

- **Plain label:** Role status
- **Technical wink:** `Lifecycle state · Version history`
- **Example copy:** `Open` / `Paused` / `Fulfilled` / `Closed` / `Cancelled` / `Expired`, reflecting the actual stored vacancy state.
- **Where / audience:** HR role list and role detail. Recruiters.
- **Effort:** Medium.
- **Expected impact:** High operational clarity and trust; medium retention.
- **Refinement note:** These operational metadata transitions are already described separately from JD content publishing/unpublishing. Show publication status separately from vacancy fulfilment/closure status. Preserve version and status history; do not let an HR operational status update silently modify published JD content.

## R8. Job-to-skill requirement view

**Disposition: ADD AS A SUPPORTING VIEW** — recruiters benefit from seeing which requirements are declared and which have supporting evidence.

- **Plain label:** Role requirements
- **Technical wink:** `Skill map · Evidence coverage`
- **Example microcopy:** `Required skills` / `Preferred skills` / `Evidence available`.
- **Where / audience:** Role detail and candidate profile comparison. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** High trust and decision quality.
- **Refinement note:** Use only criteria the employer supplied and evidence that the platform actually records. Avoid automatically labelling a candidate `qualified`, `best match` or `90% fit`. Advanced matching logic belongs to a later, explicitly specified discovery/matching capability.

## R9. Application progress view

**Disposition: ADD LATER** — high user value, but the current documentation does not yet define a complete candidate application pipeline or its state transitions.

- **Plain label:** Application status
- **Technical wink:** `Route progress`
- **Example possible copy:** `Submitted` / `Received` / `In review` / `Interview` / `Decision recorded` — illustrative states only, not approved.
- **Where / audience:** Member application history and authorised HR applicant workspace. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** High.
- **Expected impact:** Very high trust and retention if accurate; very high risk if statuses are inferred.
- **Refinement note:** Define who can transition each state, when candidate notifications occur, what an employer acknowledgement means, and how rejected/withdrawn/closed applications behave. Only show state changes after the relevant action is persisted.

## R10. Candidate shortlist and side-by-side comparison

**Disposition: ADD LATER** — useful for real hiring decisions, but needs a defined recruiter workflow and fair comparison model.

- **Plain label:** Compare candidates
- **Technical wink:** `Side-by-side evidence`
- **Example microcopy:** `Compare experience, skills and supporting evidence against this role.`
- **Where / audience:** HR candidate search and role workspace. Recruiters.
- **Effort:** Medium–high.
- **Expected impact:** High recruiter utility and decision quality.
- **Refinement note:** Compare explicit job-related fields and evidence; do not invent a composite score or silently rank people. Define shortlist storage, organisation scope, notes visibility, retention and audit behaviour before implementing.

## R11. Recruiter visibility controls for Members

**Disposition: ADD — HIGH PRIORITY** — the existing `Open to recruiters` rule needs a clear, trustworthy Member-facing presentation.

- **Plain label:** Recruiter visibility
- **Technical wink:** `Profile visibility · Access scope`
- **Example microcopy:** `Open to recruiters` / `Your profile is visible to authorised recruiters when your Member status is Approved.`
- **Where / audience:** Member profile/privacy settings and first-time explanation. Members; indirectly supports recruiters.
- **Effort:** Low–medium for UI, high importance for server-side validation.
- **Expected impact:** Very high trust and candidate supply quality.
- **Refinement note:** Only currently Approved Members can switch it ON. Losing Approved status resets it OFF; approval restoration does not turn it back on. The profile is not public. The authorised HR user must also have the correct permission and organisation/data scope.

## R12. Recruiter updates and notifications

**Disposition: ADD LATER** — useful for application, candidate and vacancy updates, but communication events and channels remain open.

- **Plain label:** Updates
- **Technical wink:** `Event log · Status history`
- **Example microcopy:** `New candidate activity` only when a confirmed event supports it; `Role status updated` after a persisted action.
- **Where / audience:** HR workspace and Member notification centre. Relevant users across the product; tailor the presentation to the current task.
- **Effort:** Medium–high.
- **Expected impact:** High retention and operational reliability.
- **Refinement note:** RMP-23 is an OPEN recommended draft. It does not approve a general Member-to-Member DM system or an email/SMS/WhatsApp provider. Notifications should be generated from persisted events, obey privacy/scope, and never imply delivery merely because a message was queued.

## R13. Interview scheduling and interview records

**Disposition: LATER / NEW WORKFLOW PROPOSAL** — valuable for recruiters, but recruiter interviews should not be assumed to be the same as Mentor sessions or community events.

- **Plain label:** Interview plan
- **Technical wink:** `Schedule record · Session state`
- **Example microcopy:** `Propose a time` / `Confirm interview details` — only after workflow approval.
- **Where / audience:** HR role/candidate workspace. Recruiters and candidates.
- **Effort:** High.
- **Expected impact:** High recruiter utility and retention; high privacy and delivery complexity.
- **Refinement note:** RMP-19 covers mentoring, sessions and events, but does not establish the recruiter interview workflow, calendars, conferencing providers or note-sharing rules. Define those separately before treating scheduling as a feature.

## R14. Candidate export

**Disposition: LATER / RESTRICTED** — useful in some recruitment operations, but not a general download button.

- **Plain label:** Export candidates
- **Technical wink:** `Scoped data export`
- **Example microcopy:** `Request an authorised candidate export.`
- **Where / audience:** HR recruitment operations. Recruiters and authorised administrators.
- **Effort:** High.
- **Expected impact:** Medium–high recruiter utility; very high privacy/governance risk.
- **Refinement note:** RMP-10 requires explicit Community Admin enablement for the relevant HR account/organisation, eligible candidates, approved purpose and permissions. Do not add bulk export by default or expose authentication secrets. All exports must be scoped and auditable.

---


# 3. Additional artifacts across the audience ecosystem

The following extensions make sure the design review covers the wider PacketPulse product, not only recruitment screens. These are design recommendations and dependency notes, not owner-approved feature scope. Existing role, privacy and workflow requirements remain authoritative.

## A. Learner and Fresher experience

### L1. Learning path and progress overview

**Disposition: KEEP / REFINE** — this should be a core learning surface, not a decorative progress dashboard.

- **Plain label:** Learning path / Your progress.
- **Audience:** Freshers, learners and anyone enrolled in a learning path.
- **Where:** Learning home, course/path detail and Member workspace.
- **Visual:** Ordered learning modules, clear current step, real completion state and a direct resume action. Route imagery can support orientation but should not replace text labels.
- **Dependency:** RMP-15 is In Progress. Reusable courses are confirmed, but enrolment, completion, shared progress, reassessment and certificate implications remain partly open. Do not invent progress rules or certificate eligibility.
- **Effort:** Medium.
- **Expected impact:** High learner orientation and continuity.

### L2. Practical lab workspace

**Disposition: KEEP / CONSTRAIN** — a topology canvas and controlled CLI are central to the confirmed logical-practice direction.

- **Plain label:** Practical lab.
- **Technical layer:** Logical topology · device state · simulated CLI.
- **Audience:** Approved Members practising technical tasks.
- **Where:** Lab catalogue, lab attempt and task workspace.
- **Visual:** The topology is the working surface; show meaningful nodes/links, selected device, task context, command area and feedback. Keep controls usable on small screens, even if the canvas needs a deliberate mobile layout.
- **Dependency:** RMP-16 remains OPEN and under developer assessment. Do not imply per-device VMs, vendor OS runtime, actual packet transmission, packet capture or packet-level performance measurement. A logical flow is not a real transmitted packet.
- **Effort:** High.
- **Expected impact:** Very high practical-learning value if the simulation remains coherent and responsive.

### L3. Assessment and skill-evidence record

**Disposition: DEFER DETAILED DESIGN** — a clear evidence record will be important, but the assessment and verification rules are not yet approved.

- **Plain label:** Assessment result / Skill evidence.
- **Audience:** Members; authorised HR may see eligible assessment outcomes within approved candidate scope.
- **Where:** Member profile, assessment history and controlled recruiter profile.
- **Visual:** State the evidence type, assessment identity/version, date, recorded outcome and verification status only when supported by persisted records. Keep course completion, lab completion, assessment result, verified skill and official certification distinct.
- **Dependency:** RMP-17 is OPEN with no detailed requirements owner-confirmed; RMP-15 certificate implications also remain open.
- **Effort:** Medium–high.
- **Expected impact:** Very high trust value once criteria and data access are approved.

## B. Experienced professional and contributor experience

### EP1. Professional profile and evidence timeline

**Disposition: KEEP / REFINE** — help an experienced engineer present their professional information without converting the profile into an unsupported scorecard.

- **Plain label:** Professional profile.
- **Technical layer:** Evidence trace / skill map, only where the evidence model supports it.
- **Audience:** Experienced Professionals and Freshers building a profile; authorised HR under RMP-05.
- **Where:** Member profile, recruiter-visible profile and profile editing.
- **Visual:** Clear sections for professional identity, experience, skills, education/training, certifications, work preferences and evidence. The Member controls recruiter visibility. Avoid public profile cards or inferred proficiency scores.
- **Dependency:** RMP-05 visibility decisions are confirmed but server-side implementation/validation remains pending. The exact RMP-17 evidence model is OPEN.
- **Effort:** Medium–high.
- **Expected impact:** High professional clarity and recruiter trust.

### EP2. Resource contribution and review lifecycle

**Disposition: KEEP** — show the difference between submission, review and publication clearly.

- **Plain label:** Share a resource / Submission status.
- **Audience:** Approved Members who contribute useful technical knowledge; authorised Community Admin or delegated Admin reviewers.
- **Where:** Resource submission, contributor view, review queue and published resource detail.
- **Visual:** A straightforward lifecycle with statuses such as `Submitted`, `Needs revision`, `Approved and published` or `Rejected` only where those transitions exist in the approved workflow. Show constructive feedback. Keep private licence/permission evidence separate from the public resource.
- **Dependency:** RMP-11's resource types, quality gates and rights-evidence policy are owner-approved. Safe upload formats/size constraints, detailed event implementation, evidence persistence and legal wording review remain outstanding. Member-submitted resources are visible only to signed-in Approved Members after approval and publication. Do not market points, rewards, badges or leaderboard advantage.
- **Effort:** Medium–high.
- **Expected impact:** High knowledge quality and contribution clarity.

## C. Mentor, volunteer and operations experience

### M1. Mentor / Instructor assigned-learner workspace

**Disposition: RECOMMEND / DEFER DETAILED WORKFLOW** — provide a dedicated view of the people and sessions the mentor is authorised to support.

- **Plain label:** My learners / Guided sessions.
- **Audience:** Approved Mentor / Instructor role holders.
- **Where:** Mentor workspace and assigned session views.
- **Visual:** Assigned learner list, relevant learning context, upcoming sessions and permitted feedback/action controls. Keep notes scoped; no recruiter visibility by default.
- **Dependency:** Mentor / Instructor is one combined role and receives explicit learner/session scope. RMP-19 is OPEN; scheduling, attendance, notes and feedback details need owner decisions. Mentor status does not grant course ownership, assessment grading, user administration or global learner access.
- **Effort:** Medium–high.
- **Expected impact:** High for mentor task clarity and access safety.

### V1. Volunteer moderation queue

**Disposition: RECOMMEND / KEEP WITH STRICT SCOPE** — a review queue can make assigned moderation work clear without implying broad admin power.

- **Plain label:** Moderation queue.
- **Audience:** Appointed Volunteers performing assigned moderation duties in their assigned spaces.
- **Where:** Volunteer workspace and assigned discussion/resource moderation views.
- **Visual:** Item context, reported/flagged reason where applicable, limited permitted actions, decision feedback and history. Do not show global user-management or permission controls.
- **Dependency:** Follow RMP-03 exactly: Community Admin appointment, onboarding/confidentiality requirements, space/action grants, review cadence and reversal restrictions. Permanent deletion and Member-account sanctions are not Volunteer powers.
- **Effort:** Medium.
- **Expected impact:** High operational clarity and lower moderation error risk.

### O1. Community Operations Centre

**Disposition: KEEP / STRUCTURE BY TASK** — this is the central operating environment for Community Admin and appropriately delegated Admins.

- **Plain label:** Community Operations Centre.
- **Audience:** Community Admin and normal Admins with active scoped grants.
- **Where:** Authenticated operations workspace.
- **Visual:** Task groups for users/accounts, content, moderation, recruitment operations, community operations, schedules/sessions, resources, finance and notes as authorised. Community Admin has global authority; normal Admins see only assigned modules, actions and record/data scope. Finance and sensitive data require explicit grants.
- **Dependency:** Role × Module × Permission Matrix, RMP-06, RMP-08 and relevant RMPs. This concept does not grant blanket Admin access or resolve any open Finance, Messaging, Learning, Labs or Analytics decision.
- **Effort:** High.
- **Expected impact:** Very high operational coherence if scopes remain visible and server-enforced.

### X1. Role-aware navigation and multi-role context

**Disposition: RECOMMEND** — one identity may support multiple approved roles; navigation must not expose permissions a person does not hold.

- **Plain label:** Workspace / Your responsibilities.
- **Audience:** Any account with one or more active approved roles.
- **Where:** Authenticated global navigation and account context.
- **Visual:** Show the current workspace and permitted destinations. A role/workspace switcher may be considered only where more than one active grant exists and the change is explicit. Avoid duplicate identities or an ambiguous role badge without a permission consequence.
- **Dependency:** RMP-02 multi-role account policy and the Role × Module × Permission Matrix. Authorization remains server-side; the UI is not the access control.
- **Effort:** Medium.
- **Expected impact:** High orientation and lower cross-role confusion.

---

# 4. Final priority ranking

This ranking reflects current source maturity and likely user value, not a change to the confirmed full-scale production release direction.

## Build first — foundations that serve the whole product

This is a readiness/value ranking for the design artefacts, not a change to the confirmed full-scale production release or an implementation authorisation.

1. **Shared visual and interaction grammar** — meaningful information cards, section patterns, navigation, status, form feedback and responsive layouts; avoid one generic card template for every object.
2. **Member learning and profile foundations** — course/path cards, truthful progress, Member profile sections, save/review states and `Open to recruiters` controls under their approved rules.
3. **Public knowledge and opportunity presentation** — public-safe resource/blog previews, clear JD cards and accurate vacancy information; enforce the distinct public, Pending Member and Approved Member visibility rules.
4. **Purposeful topology and technical illustration family** — static-first route/topology diagrams that can support learning, practice and brand identity without pretending to show live network traffic.
5. **Truthful status and feedback components** — validation, OTP expiry, save results, submission/review states, access restrictions and error recovery.
6. **Role-aware navigation foundation** — show the current workspace and only the destinations supported by active approved roles/grants.

## Build next — role-specific experiences with strong value and defined dependencies

1. **Recruiter candidate discovery, result cards and profiles** — strong value, but require RMP-05 server-side search/direct-access enforcement and RMP-17 evidence boundaries. Keep search filters and evidence provenance clear; no unapproved fit score.
2. **Role description builder and vacancy lifecycle** — structured HR entry, HR review/confirmation and the existing Community Admin/delegated-Admin publication boundary.
3. **Logical lab workspace** — topology canvas and simulated CLI after RMP-16 developer assessment and detailed validation rules.
4. **Resource contribution/review workflow** — use the approved RMP-11 types, review outcomes and rights-evidence process; await technical upload recommendations and evidence persistence design.
5. **Mentor / Instructor workspace and assigned sessions** — after RMP-19 workflow decisions; preserve learner assignment scope.
6. **Volunteer moderation queue** — follow RMP-03 action/space scope, onboarding and reversal restrictions.
7. **Community Operations Centre modules** — organise CA/admin tasks while enforcing individual grants, especially for finance and sensitive records.
8. **Guided technical interactions** — header explorer, TCP handshake animator, logical network path explorer, subnet planner and MTU explorer; each must be accurate, accessible and aligned with RMP-16 boundaries.

## Later — needs new scope, owner decisions or more mature evidence

1. **Synthetic sample packet inspector** — revisit only as a separate educational concept; not a live capture or current RMP-16 P1 lab.
2. **Assessment/skill-verification visual states** — after RMP-17 defines criteria, scoring, evidence, verification and appeals.
3. **Certificate/credential visual system** — after RMP-15 and RMP-17 define credential types, eligibility, verification and lifecycle.
4. **Application progress pipeline** — define Member/HR states, transitions, acknowledgements and notifications first.
5. **Candidate compare and shortlist** — define criteria, notes, organisation scope, retention and audit.
6. **Recruiter interview scheduling** — specify separately; RMP-19 mentoring/session rules do not automatically define hiring interviews.
7. **Recruiter notification centre enhancements** — dependent on RMP-23 event catalogue, channels, preferences and delivery evidence.
8. **Candidate export** — only through RMP-10's explicit Community Admin enablement and scoped approval workflow.

## Drop or avoid as currently proposed

- Daily `Uptime` streaks and `Packet loss` for missed days.
- `Latency` rewards for fast completion and `Throughput` rewards for weekly volume.
- SYN/ACK/FIN/RST as generic achievement or approval badges.
- A public/shareable recruiter `ping` card exposing candidate details.
- A Wireshark-like live packet-capture lab under the current RMP-16 P1 scope.
- Perpetual pulse loaders, constant packet movement and decorative countdowns.
- `Delivered` as an application status unless the employer's receipt is actually confirmed.

---

# 5. Gimmick, confusion and performance risks

| Risk | Why it matters | Better treatment |
|---|---|---|
| Technical slang as primary labels | Recruiters may not recognise `TTL`, `ACK`, `PCAP` or `throughput` in ordinary workflows. | Plain-language label first; technical hint secondary or contextual. |
| Fake packet capture | Current RMP-16 excludes actual capture and packet-level measurement from P1. | Use explicitly labelled conceptual/logical flows, or defer synthetic trace concepts pending scope review. |
| Incorrect protocol metaphors | FIN is not course completion; RST is not a generic rejection; a timeout is not always a dropped packet. | Use protocol terms only for protocol behaviour. Use ordinary state labels for product workflows. |
| Gamified activity pressure | Daily streaks and volume metrics can reward frequency over useful work or shame a break. | Show meaningful learning milestones and saved progress, not missed-day loss. |
| Unsupported evidence/badges | Course completion, lab attempts and self-declared skills do not establish verified capability. | Separate each evidence type and only show verified status after approved criteria and records exist. |
| Public candidate sharing | Recruiter visibility is private, approved and consent-controlled—not public. | Recruiter-only candidate cards and profile details behind server-side RMP-05 access checks. |
| Fake urgency | Countdown timers can pressure users and weaken trust. | Show actual expiry/deadline dates and timers only for real time-bounded operations. |
| Too much visual texture | Hex grids, node networks, neon, moving packets and data overlays compete with the content. | Use one focal motif per composition; keep topology diagrams purposeful. |
| Always-on animation | Can slow mobile devices, distract from reading and imply live data. | Static-first illustration; short, non-looping motion; reduced-motion alternative. |
| Dense technical tables on recruiter screens | Recruiters need fast scanning of candidate relevance, not raw protocol output. | Keep recruiter views editorial and structured; reveal technical detail only when it helps assess a role requirement. |
| Fake candidate fit score | A composite match percentage would imply an approved and validated matching model. | Display source-backed criteria and evidence separately until matching rules are approved. |
| Overbuilt role dashboards | Too many panels and metrics obscure what each user needs to do. | Centre each workspace on the user's approved tasks: learning/practice, mentoring, moderation, recruitment or operations. |
| Role confusion / implied permissions | Users may assume that a menu item, role label or contribution action grants access they do not have. | Show only active role-specific destinations and explain approval/assignment boundaries. Enforce permissions server-side. |
| One-size-fits-all UX | A learner, mentor, recruiter and moderator do not perform the same tasks or need the same information density. | Share the brand and component principles, but design task-specific workflows and screen hierarchy. |

---

# 6. Audience-aware presentation pattern

The following examples show how the same brand and content principles can serve different tasks without forcing every role into one interface. The technical layer is optional where it adds meaning; technical teaching screens should use accurate technical labels directly.

| Audience / task | Primary label | Optional supporting language or visual | Presentation rule |
|---|---|---|---|
| Fresher / learner | Learning path | Route map · Milestones | Show what comes next and only real progress. |
| Experienced engineer | Practical lab | Logical topology · CLI state | Use accurate network terminology and clearly state simulation boundaries. |
| Member / contributor | Share a resource | Source record · Review trail | Make submission, review and publication distinct; never imply rewards. |
| Mentor / Instructor | My learners | Assigned scope · Session plan | Show only assigned learners and permitted tasks. |
| Volunteer (assigned moderation duties) | Moderation queue | Review item · Action history | Display only granted actions within assigned spaces. |
| Recruiter / HR | Find candidates | Skills · Platforms · Experience | Plain hiring labels, scoped data and evidence provenance. |
| Recruiter / HR | Candidate profile | Evidence trace | Do not invent a match score or expose excluded private data. |
| Admin / Community Admin | Community Operations Centre | Module · Action · Scope | Make global versus delegated authority clear in the workspace. |
| Public visitor / Pending Member | Explore resources / Opportunities | Public-safe content | Show only content published for that audience; Pending access is not full Member access. |

This is a flexible content and visual pattern for Claude to evolve, not a prescribed design-system contract.

---

# 7. Source constraints and dependencies

The following current project records materially affect the recommendations:

- **RMP-05 — Recruiter-Ready Profile:** owner decisions complete for `Open to recruiters`, status reset and authorised HR visibility across the defined professional field groups. Developer implementation and server-side search/direct-access validation remain outstanding. [Notion record](https://app.notion.com/p/42d520a4e11381c3ae66c4dbb20c0ffa)
- **RMP-16 — Practical Labs:** OPEN. The confirmed direction is a logical network practice environment with logical nodes/links and simulated vendor-style CLI. It excludes per-device VMs, actual packet transmission, packet capture and packet-level performance measurement. [Notion specification](https://app.notion.com/p/439520a4e1138136adb0f777fdfc05b9)
- **RMP-17 — Assessments, Skill Verification & Certificates:** OPEN recommended draft. Assessment formats, criteria, score disclosure, verified-skill thresholds, certificates and appeals remain undecided. [Notion specification](https://app.notion.com/p/439520a4e113816b8e3fe4d15a8eb5ed)
- **RMP-15 — Learning & Course Management:** In Progress. Reusable courses are confirmed; other course/path completion, enrolment, certificate and reassessment details remain pending. [Notion specification](https://app.notion.com/p/439520a4e1138164b06ac2f254af96ed)
- **RMP-11 — Activity and Resource rules:** qualifying events, resource categories and Member-facing leaderboard privacy are partly confirmed; implementation, scoring normalisation and other technical details remain open. Helpful contributions must not be marketed as earning badges, rewards, points or leaderboard advantage. [Owner approval record](https://app.notion.com/p/42d520a4e113811b8fa6c449dd0a08f9)
- **RMP-23 — Messaging & Notification Centre:** OPEN recommended draft. No general Member-to-Member messaging or provider/channel assumption should be introduced. [Notion specification](https://app.notion.com/p/439520a4e113812eace7c1d08f020aec)
- **RMP-19 — Mentoring, Sessions & Events:** scheduling and session details remain open; it does not by itself establish recruiter interview scheduling. [Notion specification](https://app.notion.com/p/439520a4e11381b188f7d477f84af532)
- **RMP-10 — Export/deletion/retention:** HR candidate export needs explicit Community Admin enablement, eligible candidates, approved purpose and permissions. Do not add unrestricted bulk export.
- **Design System Laws:** meaningful network metaphors are preferred over meaningless nodes or generic circuitry; accessibility, performance, truthful status and progressive disclosure remain baseline quality expectations. [Active Laws](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/Design%20System%20Laws.md)
- **Users, Screens & Page Flows:** defines the approved HR JD workflow, recruiter candidate discovery filters and public JD contact redaction. [GitHub source](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md)
- **Product Guide:** defines product identity, evidence distinctions, candidate visibility and the current business/access boundaries. [GitHub source](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/product.md)

## Disposition summary

The strongest concepts support the complete product journey: clear learning and profile experiences for Members; useful tools for experienced engineers and contributors; scoped mentoring and moderation workspaces; credible recruiter discovery and vacancy workflows; and a coherent Community Operations Centre. Candidate search/profile/evidence is important, but it is one part of the ecosystem—not the product's entire identity. Shared visual language should connect these experiences while each workspace remains purpose-built for its user and permissions.

Packet/anatomy, packet route, nodes and pulse can become memorable supporting design language. Streaks, throughput rewards, protocol-flavoured achievement statuses and fake packet-capture interfaces risk turning a useful identity into a gimmick or implying capabilities the product has not approved.

**Claude should be free to refine, combine, rename, replace or discard these proposals when a better solution serves the full audience ecosystem, comprehension, trust, technical accuracy, accessibility, performance and the approved product boundaries.**
