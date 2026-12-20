# PacketPulse 2.0 — Phase 1 Working Specification

**Version:** Working Draft 0.2 — source-reconciled  
**Prepared:** 19 December 2026  
**Scope:** Public homepage and Member registration, verification, profile submission, approval and supporting authentication states  
**Status:** Maintained working screen specification; visual/copy choices remain refinable and are not a replacement for canonical product requirements.
**Repository path:** `PacketPulse_Documentation/docs/creative-direction/phase-1-working-specification.md`  
**Companion creative direction:** [PacketPulse 2.0 — Creative UX, Visual Identity & Content Direction](creative-ux-visual-identity-content-direction.md)  
**Implementation status:** No application implementation is claimed by this document.

---

## 0. Authority, status and design intent

This specification converts the current product direction into screen-level UX, content, visual and acceptance recommendations. It preserves existing approved product rules and uses the canonical specifications for detailed field and security contracts.

### Status vocabulary

- **CONFIRMED:** Existing owner-approved requirement recorded in a canonical source.
- **RECOMMENDED:** UX, visual, navigation or copy proposal in this document; not automatically a product-policy approval.
- **OPEN:** A material decision or conflict still requires owner clarification, legal review or developer assessment.
- **PENDING DEVELOPER REVIEW:** A documented product requirement whose technical design, feasibility or validation remains outstanding.

### Core product identity to preserve

- Product identity: PacketPulse 2.0.
- Current recorded tagline: **Connect, Learn & Grow Together.**
- Core journey: **Learn → Practice → Prove → Verify → Connect → Get hired → Grow.**
- Full-scale production release is the confirmed release direction; this UX document is not evidence of implementation.
- Public `/join` creates a Member account only. Other roles follow separate approval and grant processes.
- PacketPulse serves a connected audience ecosystem: public visitors and Pending Members; Fresher/learner Members; Experienced Professional Members; Mentor / Instructor; Volunteers (assigned moderation duties); HR / Recruiters / Employers; Admins; and Community Admin / SuperAdmin. These are not all public registration options.
- Public messaging should explain the Member value journey, the contribution/mentoring value and the employer value proposition without making the homepage a role directory. Freshers and Experienced Professionals remain the two Member profile categories in RMP-09; they are not separate RBAC roles.
- Shared, public, account and hiring labels should be plain and understandable to their intended users. Recruiters must not need networking knowledge to use hiring screens. Learning, lab and engineering workflows should use accurate technical terminology where it helps complete the task; technical cues are not required to replace technical language with vague wording.
- Public homepage messaging may explain recruiter value, but it must not link to the isolated HR application route or expose candidate information. Candidate discovery and recruiter profile screens are separate protected workflows, not part of this Phase 1 screen set.
- Mentor / Instructor, Volunteer, Admin and Community Admin experiences must be designed as role-aware authenticated workspaces with approved assignments/grants. Do not imply public self-registration or automatic permission activation for these roles.

### Creative intent

**Recommended creative direction:** technical editorialism with a network-cartography visual language.

Desired qualities: precise, confident, intelligent, connected, human and quietly distinctive. Do not default to generic AI/fintech aesthetics, meaningless HUD elements, random glowing networks, decorative glass panels, constant neon or fake terminal output.

### Audience coverage for the public homepage and the wider product

| Audience | Core need | Phase 1 presentation / boundary |
|---|---|---|
| Public visitors and Pending Members | Understand the platform and explore what is explicitly public. | Public homepage, public-safe content and JD pages; public access is not protected Member access. |
| Freshers and learners | Find a starting point and build foundations. | Clear early-career Member path; public `/join` creates Member only. |
| Experienced Professionals | Deepen practical capability, demonstrate evidence and grow professionally. | Distinct Member path; never treat experience as a different RBAC role. |
| Contributors and Mentors / Instructors | Share useful knowledge and guide assigned learners. | Explain contribution and guidance as part of the ecosystem; no public self-activation of Mentor / Instructor. |
| HR / Recruiters / Employers | Manage technical vacancies and discover eligible candidates using permissioned professional evidence. | Explain value in plain language; never link to the isolated HR application route or reveal candidate information. |
| Volunteers (assigned moderation duties) | Keep assigned community spaces useful and safe. | Not a public signup path; appointment, onboarding and scoped permissions are controlled. |
| Admins and Community Admin | Operate and govern the platform through assigned or global authority. | Authenticated operations workspaces; never presented as public registration options. |

This Phase 1 specification focuses on the public homepage and Member onboarding; it does not attempt to fully specify every authenticated role workspace. The public homepage should not give every role an equal-sized callout. It should explain the ecosystem naturally, then present role-specific detail at the relevant authenticated entry point. Account identity is shared; approved roles and explicit grants determine the available workspace and actions.

### Creative latitude for Claude — owner instruction recorded in this working draft

Claude is encouraged to improve the visual and written presentation rather than treat draft content as fixed. Within the confirmed product, security, privacy and delivery constraints, Claude may:

1. Refine or replace draft page headings, section titles, supporting copy, CTA wording, hero headlines and hero compositions.
2. Suggest stronger taglines, narrative concepts, illustration styles, diagrams, layouts, motion and visual storytelling.
3. Add a design-level element or useful interaction when it materially improves comprehension, orientation, trust, conversion or task completion.
4. Explain the rationale for material creative choices, alternatives considered and any usability/performance trade-offs.
5. Validate the proposal against real content, responsive layouts, accessibility, performance and the rendered experience.

The current official tagline remains the recorded baseline. Claude may explore alternatives and recommend replacing it, but a change to the canonical brand tagline should be presented to the Product Owner for selection before it is treated as the new official identity. This does not limit Claude's freedom to refine page-specific headlines, supporting taglines or hero copy.

Creative latitude does **not** authorise Claude to invent capabilities, testimonials, users, statistics, partner relationships, assessment/verification outcomes or public access. It does not authorise changes to product scope, core workflows, authentication, permissions, privacy/consent, security policy, retention, finance/provider decisions or other owner-reserved matters.

The existing Phase 3 developer briefing and complete documentation handoff gate remains in force. A recommendation, mockup or document is not implementation or production evidence.

---

## 1. Source hierarchy and current constraints

### Canonical sources reviewed

- Product Guide — `PacketPulse_Documentation/docs/product.md` and Notion Product Guide.
- Users, Screens & Page Flows — `PacketPulse_Documentation/docs/user-flows.md` and corresponding Notion page.
- Design System Specification — `PacketPulse_Documentation/docs/design-system.md`.
- Active adapted Design System Laws — `PacketPulse_Documentation/governance/Design System Laws.md`.
- RMP-09 — `PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md` and its Notion page.
- Role × Module × Permission Matrix.
- Delivery Plan & Claude Handoff — current Notion page last updated 18 December 2026.
- [Creative UX, Visual Identity & Content Direction](creative-ux-visual-identity-content-direction.md) — companion working direction for brand, audience communication, visuals and content.
- [Illustration & Artifact Ideas Review](illustration-artifact-ideas-review.md) — supporting review and prioritisation of visual and interaction concepts across the audience ecosystem.
- Supporting [UI/UX Best Practices — Psychology, Behavioral Concepts, Visual Composition & Layout Patterns](../../governance/uiuxbestpractices-psychology-behavior-visual-layout.md) reference, covering psychology, behavioral concepts, visual composition, layout patterns and the Laws of UX/UI; apply as contextual heuristics, not binding product policy.

### Confirmed constraints that affect these screens

1. Current primary direction: Indigo Dusk; Forest Atelier accent; Studio Black / Graphite; selective Signal Lime; white/near-white Light Canvas; preserve Payments Indigo as a module-specific identity.
2. Poppins is finalized for brand/display typography; Roboto for product/interface typography.
3. Use the 4px spacing base, mobile-first layouts, responsive reflow at 320 CSS pixels and the WCAG 2.2 AA release gate. Do not require a separate full-page 200% browser-zoom checkpoint; applicable WCAG text-resizing criteria remain in scope.
4. The workflow must preserve clear loading, empty, success, pending, failure, recovery and disabled states where applicable.
5. Public HR application route stays isolated and unlinked from the public website.
6. Public JDs may be read by visitors and Pending Members in a public-safe form; HR contact details are redacted. Only Approved Members can see contacts and apply.
7. `Open to recruiters` is a private consent setting available only to currently Approved Members. Loss of Approved status resets it OFF; restored approval does not automatically restore the opt-in.
8. Self-declared skills, assessment evidence, verified skills, certifications, employment evidence and community contribution remain distinct.
9. RMP-16 practice is a logical practice environment using simulated vendor-style CLI, not a claim of per-device VMs, vendor OS runtime or real packet-emulation infrastructure.
10. Authentication: registered email + password followed by mandatory MFA. Member passkey is preferred; authenticator-app TOTP is an allowed alternative. HR/Admin/Community Admin require phishing-resistant WebAuthn/passkey or compatible FIDO2/WebAuthn hardware key.
11. Product screens must not present approval as verification of every submitted professional claim.

### Material source conflicts / open items

| Status / issue | Current source position | Treatment in this working specification |
|---|---|---|
| **DOCUMENTATION GAP — Resume/CV** | The Product Guide's Stage 2 overview still describes Resume/CV as optional. Current RMP-09 and `user-flows.md` require Resume/CV for Member Stage 2 submission; parsing remains optional. | Follow RMP-09 for the screen contract. Do not treat this as an open product decision; reconcile the older Product Guide summary in the canonical documentation process. |
| **DOCUMENTATION GAP — Internships and Projects** | The Product Guide's profile summary lists these as optional, while current `user-flows.md` and RMP-09 do not define separate structured profile fields. HR may assess relevant details from the required resume. | Do not add separate structured fields to Stage 2 unless a new owner-approved requirement is recorded. |
| **BOUNDARY CLARIFIED — public resources** | Pending Members may access only explicitly public content. RMP-11 says Member-submitted Resource Library items are visible only to signed-in Approved Members after review and publication. | Show only content explicitly published for a public audience. Never expose Member-submitted Resource Library items to public visitors or Pending Members by default. |
| **OPEN — OPEN-20 age eligibility** | The 18+ rule remains a prototype gate; production eligibility requires legal/owner signoff. | Do not invent a production age policy or expose a DOB field as part of this UX proposal. |
| **PENDING DEVELOPER REVIEW — MFA enrollment sequence** | Mandatory role-based MFA is owner-confirmed; exact first-time enrollment and re-enrollment sequencing remains a technical design item. | Preserve mandatory MFA and role strength. The developer must define the sequence without weakening the approved factors or access gates. |
| **PENDING DEVELOPER REVIEW — recovery implementation** | RMP-09 separately approves Member MFA-only-loss recovery (8 December) and combined-loss assisted recovery (7 December). The combined-loss evidence standard, reviewer workflow, anti-fraud controls and technical implementation remain for developer assessment. | Show distinct recovery paths; do not collapse the two Member-specific recovery policies into a generic OTP bypass. HR/Admin recovery is not covered by the Member-specific assisted-recovery rules; Community Admin recovery follows RMP-03. |
| **PENDING DEVELOPER REVIEW — public/protected content delivery** | Public and protected audiences are defined by product rules, but implementation must enforce them across routes, APIs, metadata and caches. | Only approved public-safe content is indexable or returned to public requests. Validate server-side enforcement; visual hiding alone is insufficient. |

---

## 2. Brand motifs and visual grammar

The visual language has five recurring elements. They should work together as a coherent system, not as five unrelated decorations.

### 2.1 Route — the journey

- Meaning: a path through a process, relationship or sequence.
- Visual form: deliberate line, directional route or connected path.
- Use: homepage journey, onboarding progress, information architecture, learning pathway illustrations.
- Avoid: connecting unrelated cards just to decorate a composition.

### 2.2 Topology — the relationships

- Meaning: the structure and relationships between systems, people, knowledge, evidence and opportunity.
- Visual form: network map, layered system diagram, segmented regions and meaningful boundaries.
- Use: hero illustration, technical-domain storytelling, product journey and learning/evidence relationships.
- Avoid: random nodes without labels or an understandable relationship.

### 2.3 Pulse — meaningful activity

- Meaning: a confirmed change, focal point or state transition.
- Visual form: restrained halo, short line accent or one highlighted point.
- Use: focus, selected step, successful state, a highlighted route endpoint.
- Avoid: continuous animation or implying live telemetry when data is static/delayed.

### 2.4 Packet — information in motion

- Meaning: a discrete unit moving through a system or route.
- Visual form: compact rectangular/segmented packet marker, layered data tile or labelled packet token.
- Use: hero path, transitions between journey steps, technical explainers, packet analysis content and subtle supporting patterns.
- Technical accuracy: only use actual packet fields, headers or protocol-specific details when the illustration explains those concepts accurately. Do not put invented source/destination/protocol values into decorative art.
- Avoid: packet icons scattered randomly or animated as if a real packet capture is occurring.

### 2.5 Nodes — meaningful connection points

- Meaning: an endpoint, device, component, stage, evidence record, person or opportunity in a network of relationships.
- Visual form: consistent base node geometry with a small number of type variations; labels or context clarify what each node represents.
- Use: diagrams, category artwork, journey stages and relationships between resources and outcomes.
- Avoid: random decorative node clouds, ambiguous node semantics or different icon meanings for the same type of object.

### 2.6 How the five motifs combine

**Nodes** establish connection points. **Routes** connect them. **Packets** move along the routes. **Topology** describes the overall structure. **Pulse** marks a meaningful state or focal point.

Use this grammar across the product so the motif is recognisable without becoming repetitive. Some pages should use only typography and content; not every screen needs a route illustration.

### 2.7 Motion

- Motion communicates cause/effect or orientation, not decoration.
- One hero animation may reveal a route and move one packet marker towards a destination node, then stop.
- Verification, save, selection and progress feedback may use short transitions after the system confirms the event.
- No perpetual node movement, flashing, parallax or heavy 3D on ordinary pages.
- Static and reduced-motion presentations must communicate the same meaning.
- Never animate a static dataset in a way that suggests real-time network telemetry.

---

## 3. Iconography

### Recommended icon system

Use one consistent outline icon family, preferably Lucide-style line icons. No emoji in primary product navigation and no mixture of filled, duotone and outline sets.

- Standard icon size: 20–24px for navigation and common controls.
- Section/category icon size: 24–32px.
- Stroke: consistent, approximately 1.75–2px.
- Colour inherits the semantic icon/text token.
- Avoid placing icons beside every heading; use them only when they clarify a category, action or state.
- Icon-only controls require accessible names and tooltips; decorative icons are hidden from assistive technology.

| Purpose | Suggested icon | Meaning |
|---|---|---|
| Explore | `compass` | Discovery and orientation |
| Resources | `book-open-text` | Reading and knowledge |
| Opportunities | `briefcase-business` | Career opportunities |
| About | `info` | Product context |
| Sign in | `log-in` | Account access |
| Join | `arrow-up-right` | Enter registration |
| Learn | `book-open` | Learning |
| Practice | `terminal` | Practical work / CLI context |
| Prove | `clipboard-check` | Assessment or task outcome |
| Verify | `file-check` | Evidence-backed record |
| Connect | `users-round` | People and knowledge exchange |
| Get hired | `briefcase` | Career opportunity |
| Grow | `trending-up` | Continued development |
| Search | `search` | Search |
| Filters | `sliders-horizontal` | Refine results |
| Security | `shield-check` | Security context |
| Systems | `server` | Systems and infrastructure |
| Cloud | `cloud` | Cloud/platform infrastructure |
| Automation | `workflow` | Automation and process |
| Support | `headset` | IT support / service |
| Pending | `clock-3` | Awaiting decision |
| Approved | `circle-check` | Approved state |
| Attention | `alert-circle` | Action required |
| Help | `circle-help` | Contextual support |

Use one semantic icon per concept. A checkmark should not be used interchangeably for “saved”, “approved”, “verified” and “complete”. Add text labels where the state is consequential.

---

## 4. Public navigation and content architecture

### Recommended desktop header

`Explore` · `Resources` · `Opportunities` · `About` · `Sign in` · **`Join`**

- `Explore`: homepage discovery sections and product journey; may act as the homepage anchor rather than a separate page initially.
- `Resources`: public-approved content only, subject to the resource-visibility conflict above.
- `Opportunities`: public-safe published JDs.
- `About`: purpose, product story and governance/trust context suitable for public viewing.
- `Sign in`: existing account access.
- `Join`: primary public Member registration CTA.

These labels are one word each, short and memorable. Do not expose the isolated HR route in public navigation.

### Recommended footer groups

- Explore: Resources, Opportunities, How it works.
- Account: Sign in, Join.
- Product: About, Contact/Support only when an approved support route exists.
- Legal: only published, owner/legal-approved policy pages.

Do not fabricate a support email, legal policy, social account or contact channel.

### Mobile navigation

Use a familiar menu button with visible labels in an accessible sheet/full-screen menu. Keep `Join` prominent where the viewport permits. Do not replace text navigation with unexplained icons. Preserve focus, Escape/close behaviour and return focus to the menu trigger.

---

## 5. PUB-001 — Public homepage

**Proposed route:** `/`  
**Audience:** Unauthenticated visitors and signed-in Pending Members with public-content access.  
**Primary purpose:** Communicate the product's value and give visitors a clear next action.  
**Primary CTA:** Join.  
**Secondary CTA:** Explore resources, only when public resources exist and their visibility is confirmed.  
**Status:** Screen concept and copy RECOMMENDED; underlying product rules CONFIRMED where cited.

### 5.1 Header

**Content:** owner-finalized logo asset; Explore, Resources, Opportunities, About; Sign in; Join.

**Visual:** Light Canvas header, restrained border, clear logo exclusion zone. No decorative node network behind navigation.

**Interaction:** Sticky header only if it does not consume excessive mobile viewport. If sticky, ensure it does not obscure anchor headings or keyboard focus.

### 5.2 Hero

**Primary recommended headline:**

> Understand the network. Shape what comes next.

**Supporting copy:**

> Follow the path from core concepts to practical understanding, stronger evidence and new professional opportunities.

**Primary CTA:** `Join`  
**Secondary CTA:** `Explore resources` (conditional on public resources being approved and available).

**Hero visual brief:**

- Editorial technical illustration, preferably bespoke 2D vector or carefully constructed layered SVG.
- A meaningful topology with a small number of labelled regions such as Edge, Core, Security, Cloud and Operations only where they reflect the actual subject of the diagram.
- One or two packet markers moving on a highlighted route between meaningful nodes.
- One focal endpoint receives the Pulse accent.
- Indigo Dusk base with restrained Forest Atelier accents and a selective Signal Lime focal point.
- No random IPs, fake packet capture, fabricated live status, meaningless HUD text or fake product UI.
- Desktop: copy on one side and illustration on the other. Mobile: copy first, visual below, with labels remaining legible.

**Alternative headlines Claude may test/refine:**

- Trace what connects. Build what comes next.
- Know the path. Understand the system.
- Go beyond the command. Understand the network.
- From the packet path to the next opportunity.

Claude can produce stronger options if these do not suit the final composition. The current official tagline remains separate from the hero headline.

### 5.3 Journey section

**Section heading:** `Knowledge in motion.`  
**Supporting copy:** `Learning becomes more useful when understanding leads to practice, evidence, connection and continued growth.`

**Stages:** Learn → Practice → Prove → Verify → Connect → Get hired → Grow.

**Visual:** A continuous route with seven labelled nodes. Use one icon per stage from the approved icon map. On desktop, use a horizontal path; on mobile, use a vertical or compact card sequence. Each stage must remain readable without the visual connector.

**State/claim guard:** This is the approved product journey, not a claim that every capability is currently implemented. Publish capability-specific claims only when the launched product supports them.


### 5.4 Audience paths

**Section heading:** `Find your starting point.`

**Supporting copy:** `Build your skills, deepen your experience, share what you know or discover relevant talent. One connected journey, with the right experience for each goal.`

Use four concise value paths. They are explanatory audience segments, not role selectors or a public registration menu.

**Path A — Starting out**

> Build your foundation in routing, switching, security and infrastructure. Find a useful starting point and develop your technical direction.

**Audience:** Freshers and learners. This maps to the RMP-09 `Fresher` Member category.

**Path B — Growing in the field**

> Go deeper into architecture, troubleshooting, operations and automation. Organise your experience, demonstrate what you can do and explore your next professional move.

**Audience:** Experienced Professionals and working engineers. This maps to the RMP-09 `Experienced Professional` Member category.

**Path C — Sharing knowledge and guiding others**

> Useful explanations, practical experience and thoughtful guidance help other people move forward. Members can contribute knowledge through the platform's review and publication process; approved Mentors / Instructors support assigned learners.

**Audience:** Community contributors and appointed Mentors / Instructors. Do not show a public `Become a Mentor`, `Register as Instructor` or Volunteer activation CTA. These responsibilities follow separate Member eligibility, Community Admin approval, assignment and permission rules.

**Path D — Hiring with relevant evidence**

> Discover relevant IT talent through structured professional information and reviewable evidence, rather than relying on resume keywords alone.

**Audience:** HR / Recruiters / Employers. This is a public value explanation only. Do not link to the isolated HR application route, provide public candidate search, or imply access without Community Admin-approved HR permissions and scope.

**Presentation notes**

- The four paths should feel like parts of one ecosystem, not four unrelated products.
- The first two paths can lead into the public Member journey and `/join` where appropriate.
- A published Opportunities link is for people exploring vacancies; it is not an HR access route.
- The contributor/mentor path may explain the contribution culture, but role requests and grants occur only through their approved workflows after Member eligibility.
- Volunteer, Admin and Community Admin operational work should not become additional homepage signup cards. Their work is reflected in the quality and trust of the platform and in their authenticated workspaces.
- Registration still offers only the two RMP-09 Member profile categories: Fresher and Experienced Professional. Do not introduce additional RBAC roles or category options.
### 5.5 Technical domains

**Section heading:** `Explore your domain.`

**Supporting copy:** `From the packet path to the platform beneath it, follow the subjects that shape modern infrastructure.`

Use the exact approved initial Resource Library subject taxonomy:

| Category | Icon | Visual subject |
|---|---|---|
| Network Engineering, Operations & Support | `network` | Routed topology, switches and WAN paths |
| Network Security & Security Operations | `shield-check` | Segmentation, policy boundaries and secured paths |
| Systems & Infrastructure | `server` | Compute, storage and service dependencies |
| Cloud & Platform Infrastructure | `cloud` | Cloud regions and private network connectivity |
| DevOps, SRE & IT Automation | `workflow` | Configuration/automation pipeline |
| IT Support & Service Management | `headset` | Incident-to-resolution flow |
| Other Related IT Technical Operations | `settings-2` | Modular infrastructure components |

Use the exact names in accessible text and metadata where relevant. Short card labels may be used only if the complete category name remains available. This taxonomy classifies Resource Library subject matter; it does not redefine recruitment job families.

### 5.6 Public knowledge preview

**Section heading:** `Field notes.`

**Supporting copy:** `Useful explanations. Clear diagrams. Practical perspectives on the systems behind connectivity.`

Possible content type labels: Technical notes, Study guides, Troubleshooting, Tutorials, Case studies, Reference material.

**Illustrative example (not a claim that the resource exists):**

- Title: `OSPF Neighbour Adjacency: States and Troubleshooting`
- Metadata: `Routing & Switching · Intermediate`
- Description: `Understand adjacency formation, examine state transitions and identify common causes of neighbour failures.`
- CTA: `Read guide`

Only show real reviewed resources explicitly approved for public visibility. If no public-safe resource is available, omit this preview or replace it with a permitted public article/blog section. Do not expose an Approved-Member-only Resource Library item to visitors or Pending Members.

### 5.7 Opportunities preview

**Section heading:** `Make your next move.`

**Supporting copy:** `Explore roles with clearer information about responsibilities, technical requirements and experience.`

JD cards may show designation, experience range where supplied, primary skills, location, work mode, employment type and deadline where known.

CTA: `View opportunities`

Published JDs are public-readable at their canonical PacketPulse URL in a public-safe representation. HR/recruiter email and phone/WhatsApp details must be redacted server-side. Only Approved Members may view those contacts and apply.

### 5.8 Trust and evidence

**Section heading:** `Evidence matters.`

**Supporting copy:**

> A profile statement, a course record, an assessment outcome and an awarded certification are not the same thing. Each deserves the right context.

Use a clear visual classification:

- Self-declared
- Assessment evidence
- Verified skill
- Professional certification
- Employment evidence
- Community contribution

Visual approach: six document/data nodes connected to an evidence record, not one large artificial score. No fabricated verification badge or recruiter-readiness indicator. RMP-17 assessment/verification criteria remain subject to their specification.

### 5.9 Closing CTA

**Heading:** `Your next step starts here.`

**Supporting copy:** `Start with your details. Build your profile. Decide where you want to go next.`

Primary CTA: `Join`  
Secondary link: `Explore resources` only if permitted public resources exist.

### 5.10 Footer

Tagline: `Connect, Learn & Grow Together.`

Use the finalized owner logo. Footer routes only to real pages and approved public policies. Do not add a non-existent HR portal or protected-module links.

### 5.11 Homepage screen states

- Default content state.
- Loading state for dynamic resource/JD previews.
- Empty resource preview: either hide the module or show `Nothing published here yet.` with a valid alternative; do not show fabricated cards.
- Empty opportunity preview: `No opportunities published right now.` with `Explore resources` only where relevant.
- Network/API failure: `We couldn't load this section. Please try again.` Preserve the rest of the page where possible.
- Public/protected visibility: never leak private content through page source, API, search metadata, open graph data, JSON-LD or caches.

### 5.12 Homepage acceptance criteria

1. Visitors can identify the product purpose and main action without being told repeatedly that it is a technical community.
2. The homepage communicates the wider ecosystem: learners/Freshers, Experienced Professionals, knowledge contributors and Mentors / Instructors, and the employer value proposition.
3. Public messaging does not imply self-registration or automatic permission activation for Mentor / Instructor, Volunteer, Admin or Community Admin roles.
4. Employer-facing messaging does not expose candidate data or link to the isolated HR application route.
5. One CTA is visually dominant; secondary routes do not compete.
3. Hero diagram is meaningful, technically coherent and static-friendly.
4. Navigation labels are one or two words maximum and clear without icons.
5. All seven approved technical subject categories are represented accurately where shown.
6. Only public-approved resources appear to visitors/Pending Members.
7. Public JD contacts are redacted server-side; application access remains Approved-Member-only.
8. No fake product screenshots, stats, testimonials, partners or hiring outcomes.
9. Responsive reflow at 320px, keyboard, focus, contrast, screen-reader expectations and applicable WCAG text-resizing behavior are validated.
10. The official tagline is not replaced without owner selection.

---

## 6. AUTH-001 — Initial Member account registration (Stage 1)

**Proposed route:** `/join`  
**Audience:** Public visitor creating a Member account.  
**Purpose:** Collect initial identity/contact details and account credentials.  
**Status:** Field rules CONFIRMED in RMP-09; layout and copy RECOMMENDED.

### 6.1 Screen heading and introduction

**Heading:** `Start with your details.`

**Supporting copy:**

> Create your Member account. We'll verify your email and phone before moving to your professional profile.

Do not add a role selector. Public registration creates a Member account only.

### 6.2 Form sections and exact labels

**Personal details**

- First Name (`first_name`) — required.
- Last Name (`last_name`) — required.

**Contact and professional reference**

- Email Address (`email`) — required.
- Primary Contact Number (`primary_phone`) — required; WhatsApp preferred.
- LinkedIn Profile URL (`linkedin_url`) — required for both Member categories.

**Account credentials**

- Password (`password`) — required.
- Confirm Password (`confirm_password`) — required and transient.

The visible labels above follow RMP-09. Do not rename or create aliases for the stable identifiers.

### 6.3 Helper copy

- Email: `Use an email address you can access. Personal and work email addresses are accepted.`
- Primary Contact Number: `Use a number where you can receive a verification code. WhatsApp is preferred.`
- LinkedIn: `Add the LinkedIn profile reviewers can use as a professional reference.`
- Password: `Use 8–16 characters, including an uppercase letter, a lowercase letter, a number and a symbol.`
- Confirm Password: `Enter the same password again.`

**Security note:** Password rules are owner-approved and include an acknowledged NIST/OWASP deviation. The design must communicate the approved 8–16 range and four character classes. Do not silently change the policy.

### 6.4 Primary action and navigation

- Primary CTA: `Continue`.
- Secondary route: `Already have an account? Sign in`.
- Preserve safe non-secret values if validation fails. Do not store/log password values.
- A user changing email or phone must receive a new challenge for that destination; prior verification for the changed destination is invalidated.

### 6.5 Validation and states

- Required: `This field is required.`
- Invalid email: `Enter a valid email address.`
- Invalid phone: `Enter a valid phone number, including country code.`
- Password policy: `Use 8–16 characters and include at least one uppercase letter, one lowercase letter, one number and one symbol.`
- Password mismatch: `The passwords don't match.`
- Common/compromised password: `Choose a different password. This password is too common or appears in a known compromised-password list.`
- Duplicate/enumeration-sensitive identity conditions: use safe, non-enumerating responses; do not reveal account existence.
- Network/server failure: preserve safe fields, explain retry and do not show false success.

### 6.6 Visual specification

- Use a constrained content width, not a full-width form.
- Desktop may use a split composition: form plus static illustration of one packet path through a small topology.
- Mobile should be form-first; move decorative art below the form or remove it.
- Avoid an eight-step progress bar. This is the first of two approved stages, not a multi-step marketing funnel.
- Keep input labels visible; placeholders are examples, not replacements for labels.

### 6.7 Acceptance criteria

- Exact RMP-09 fields, labels, identifiers, required flags and rules.
- No additional initial roles.
- Separate email/phone OTP challenges are required before the registration can proceed to review.
- Email syntax, receiving-domain and disposable-domain checks apply to this route.
- Error messages are specific and accessible, with generic/non-enumerating treatment for authentication conditions.
- Password and OTP values never leak to logs or analytics.

---

## 7. AUTH-002 — Contact verification

**Proposed route:** `/join/verify` or an equivalent state under `/join`  
**Purpose:** Verify the submitted email and phone independently.  
**Status:** Requirements CONFIRMED; exact presentation sequence RECOMMENDED.

### 7.1 Heading and explanatory copy

**Heading:** `Confirm your contact details.`

**Supporting copy:**

> We'll verify your email and phone separately. These checks confirm that you can access the contact channels you provided; they do not verify your identity or professional history.

### 7.2 Verification units

Show two distinct verification blocks:

**Email verification**

- Title: `Confirm your email.`
- Instruction: `Enter the six-digit code sent to [masked email].`
- Field label: Email Verification Code (`email_otp`).
- CTA: `Verify email`.
- Resend CTA only when permitted: `Resend code`.

**Phone verification**

- Title: `Confirm your number.`
- Instruction: `Enter the six-digit code sent to [masked phone].`
- Field label: Phone Verification Code (`phone_otp`).
- CTA: `Verify number`.
- Resend CTA only when permitted: `Resend code`.

Both must pass before registration proceeds. The UI may present them together or in sequence; developer implementation should preserve separate challenge state, limits and destination bindings. The precise visual sequence is a recommendation, not an alteration to the security rule.

### 7.3 Exact controls

- Code: six numeric digits; preserve leading zeroes.
- Validity: 10 minutes.
- Single use; resend invalidates the previous active code.
- Maximum five incorrect entries for a code; resend does not reset cumulative failure counter.
- 60-second resend cooldown.
- Send limits: 3 per 15 minutes, 5 per hour, 10 per 24 hours (per account, destination and purpose).
- Ten failed OTP entries in rolling 30 minutes pauses verification for 15 minutes.
- Layered rate controls apply across account, destination, IP/device and provider/global layers.
- Never log or persist OTP values in profile data.

### 7.4 Messages and states

- Verified: `Email verified.` / `Phone number verified.`
- Incorrect code: `That code could not be verified. Check it and try again.`
- Expired: `This code has expired. Request a new code.`
- Per-code attempt limit: `Too many incorrect attempts. Request a new code.`
- Temporary pause: `Verification is temporarily paused. Try again later.`
- Cooldown: `You can request another code after the resend cooldown.`
- Resend: show the actual countdown; do not imply a code was sent until the delivery service confirms the request.
- Failed delivery: `We couldn't send the code. Check the destination and try again when available.` Avoid revealing whether an account exists.

### 7.5 Visual specification

Use two consistent verification panels or a single panel with two clearly separated challenge sections. The labels must identify the channel. Avoid one ambiguous generic OTP input. Allow paste/autofill; make the complete code entry usable with keyboard and assistive technology.

### 7.6 Acceptance criteria

Both independently verified states are required to proceed. All approved limits and server-side controls are enforced. UI counters must reflect actual challenge state. Changing a destination invalidates the existing challenge for that destination.

---

## 8. AUTH-003 — Professional profile completion (Stage 2)

**Proposed route:** `/onboarding/profile`  
**Purpose:** Collect required professional-profile details for Member review.  
**Status:** Field requirements CONFIRMED in RMP-09; section layout and copy RECOMMENDED.

### 8.1 Page heading

**Heading:** `Build your profile.`

**Supporting copy:**

> Help us understand your professional background, technical interests and current direction. Your profile will be reviewed before protected Member access is enabled.

Progress marker: `Stage 2 of 2 · Professional profile`.

Do not display an arbitrary profile-strength score or claim verification.

### 8.2 Recommended section layout

The recommended sections are a grouping of RMP-09 fields, not new data fields:

1. Professional background.
2. Education and qualifications.
3. Technical skills and interests.
4. Location.
5. Optional training and certifications.
6. Resume/CV.

A section-based form with save-and-return is recommended. Avoid a single long page with every optional repeatable detail expanded by default.

### 8.3 Professional classification

Exact field: Professional Category (`professional_category`). Exact options:

- Fresher (`fresher`).
- Experienced Professional (`experienced_professional`).

Recommended card helper copy:

**Fresher**

> I have not yet gained qualifying professional work experience.

**Experienced Professional**

> I have qualifying professional work experience.

Exact field: Total Professional Experience (Years) (`professional_experience_years`).

Helper copy:

> Enter qualifying professional work experience. Do not include internships, academic projects, personal labs, courses, institute training or certification study.

Rules:

- Fresher enters 0.
- Experienced Professional counts qualifying professional engagements with defined work responsibilities/deliverables.
- Do not count overlapping periods twice.
- Internships, college projects, labs, self-learning, courses, institute training, certification study and volunteer technical contributions do not count.
- Category is one-way in ordinary profile editing: Fresher may progress to Experienced Professional after gaining qualifying experience; Experienced Professional cannot self-downgrade to Fresher.

### 8.4 Education and qualifications

Exact field: Education and Qualifications (`education_qualifications`) — required, repeatable structured entries.

Recommended helper:

> Add your formal education and academic qualifications, including the institution. Professional certifications are recorded separately.

Do not conflate academic qualifications with institute training or official vendor/professional certifications.

### 8.5 Technical skills

Exact field: Technical Skills (`technical_skills`) — required, multi-value tags/text.

Recommended helper:

> Add the technologies, platforms and technical areas you have studied or worked with. These details are self-declared until supported by separate evidence.

Allow free-text/tag entry as supported by the approved field contract. Suggested examples may appear contextually, but do not imply skill verification or force a fixed list.

### 8.6 Areas of interest

Exact field: Areas of Interest (`areas_of_interest`) — required; at least one entry.

Helper:

> Choose at least one subject you want to explore or develop further.

Use the approved technical taxonomy as suggestion context where relevant, while preserving the actual field type and allowed extensibility.

### 8.7 Current location

Exact field: Current Location (`current_location`) — required structured city, state/region and country.

Helper:

> Enter your city, state or region, and country. A residential street address is not required.

Do not request a precise home/street address for this baseline.

### 8.8 Conditional work-history fields

Only for Experienced Professional:

- Current / Most Recent Designation (`current_or_most_recent_designation`) — required.
- Current / Most Recent Organization (`current_or_most_recent_organization`) — required.

Helper:

> If you are between roles, enter your most recent professional designation and organisation.

Do not show these fields as required for Freshers. Do not ask Freshers to invent an employer or designation.

### 8.9 Optional Work Preferences

Exact field: Work Preferences (`work_preferences`) — optional.

Keep this section collapsed/secondary by default unless the user chooses to add preferences. Do not block submission if it is empty.

### 8.10 Optional Courses & Institute Training

Exact field: Courses & Institute Training (`institute_training_records`) — optional, repeatable.

Section intro:

> Add institute-delivered courses or training programmes. These records are separate from official professional certifications.

When the user adds a record, show the RMP-09 required details: provider, course/training name, subject/technology area, start date, completion/expected date, status (Completed/In Progress), whether a completion certificate/credential was awarded, and credential name when awarded. Preserve optional provider website, delivery mode, document, credential ID, verification URL and notes as specified by RMP-09.

CTA: `Add training`.

### 8.11 Optional Official Professional Certifications

Exact field: Official Professional Certifications (`professional_certifications`) — optional, repeatable.

Section intro:

> Add credentials that have already been awarded by a recognised technology vendor or professional certification body. Exam preparation belongs under training until a credential is awarded.

Required details for each entry: issuing body, official certification name and issue date. Preserve optional expiry, credential ID, verification URL, certificate file and notes as specified by RMP-09.

CTA: `Add certification`.

Uploaded/member-entered credentials remain self-declared until independently verified.

### 8.12 Mandatory Resume/CV

Exact field: Resume / CV (`resume_file`) — required.

Section intro:

> Upload your current resume or CV to submit your profile. It helps reviewers understand your professional background; it does not independently verify every claim.

CTA: `Upload resume`.

Resume parsing is optional. If offered, extracted values remain separate until the Member reviews/corrects them. Never silently overwrite Member-entered values. Actual file formats, maximum size and upload restrictions must come from the developer-approved technical contract; this draft does not invent them.

### 8.13 Save, return and progress

Recommended actions:

- `Save and continue` for a successful section save.
- `Save and exit` for a persisted draft.
- `Back` and `Continue` where the section sequence requires it.

Messages:

- Saving: `Saving your changes…`
- Saved: `Your changes have been saved.` (only after server confirmation)
- Failure: `We couldn't save your changes. Please try again.`
- Unsaved changes: `You have changes that haven't been saved yet.`
- Exit: `Your saved information will be available when you return.` (only if draft persistence is implemented and confirmed)

Use honest section completion states, e.g. `Complete`, `Needs attention`, `Not started`. Do not show “80% profile strength” or another invented score.

### 8.14 Validation and states

- Required fields show field-specific corrective feedback.
- Errors are programmatically associated with their fields and announced appropriately.
- After failed submit, move focus to an error summary or first invalid field as appropriate.
- Do not rely on colour alone.
- Preserve non-secret inputs where safe.
- Clear secrets after security-sensitive failures.
- Repeatable sections need clear add/edit/remove behaviour and validation for each record.
- Uploading, uploaded, failed, unsupported and oversized-file states depend on real server constraints and must not use invented limits.
- Network/offline interruption must not show false saved state.

### 8.15 Acceptance criteria

- Exact RMP-09 field labels, identifiers, required/optional/conditional flags and stored category values.
- Experienced-only fields appear conditionally.
- Current location uses city, region/state and country, never a home street address for this baseline.
- No structured internship/project fields are added.
- Training and official certifications remain separate.
- Resume is required; parsing is optional and Member-reviewed.
- Skills and credentials remain self-declared until supported by separate evidence.
- Draft persistence, if implemented, has actual save confirmation and safe recovery.

---

## 9. AUTH-004 — Profile review and submission

**Proposed route:** `/onboarding/review`  
**Purpose:** Let the Member inspect the final profile before submission.  
**Status:** RECOMMENDED screen, aligned to RMP-09 submission/approval rules.

### 9.1 Heading and copy

**Heading:** `Review your profile.`

**Supporting copy:**

> Check your details before sending your profile for review. You can return to any section and make corrections.

### 9.2 Summary groups

- Personal/contact details.
- LinkedIn reference.
- Professional category and experience.
- Education and qualifications.
- Technical skills and interests.
- Current location.
- Conditional designation and organization.
- Work preferences, if supplied.
- Institute training, if supplied.
- Official certifications, if supplied.
- Resume attachment.

Show edit links per group. Mark optional sections as `Not added` rather than incomplete if they are optional.

### 9.3 Submission warning

> After submission, your account will remain Pending Approval until a reviewer records a decision. Protected Member areas and vacancy application access will remain unavailable in the meantime.

Primary CTA: `Submit for review`  
Secondary action: `Back to profile`

### 9.4 Success response

After the server confirms submission:

**Heading:** `Your profile has been submitted.`

> Your profile is now awaiting review. You can check its status here and continue exploring content marked Public.

Do not claim a reviewer has started or completed a review unless the system records it.

### 9.5 Failure and duplicate submission

- Submission failure: `We couldn't submit your profile. Your information has been kept where saving was confirmed. Please try again.`
- If submission state is unknown because of a timeout, query the actual server state before offering a second submit action.
- Do not create duplicate pending submissions.

---

## 10. MEM-001 — Pending Approval workspace

**Proposed route:** `/status/pending` or account-state landing route.  
**Purpose:** Explain the current account state and available public access.  
**Status:** Access boundary CONFIRMED; presentation RECOMMENDED.

### 10.1 Heading and copy

**State label:** `Pending Approval`  
**Heading:** `Your profile has been submitted.`

> Your profile is awaiting an approval decision. Your status will be shown here when it changes.

### 10.2 Access explanation

**Available now**

- Content explicitly published as Public.
- Own account/profile and status information.

**Not available yet**

- Protected Member areas.
- Practice and assessment features.
- JD contact details and vacancy application.
- Recruiter visibility and candidate-facing functions.

CTA: `Explore public content` only where at least one permitted public destination is available. Secondary CTA: `View profile`.

### 10.3 Visual treatment

Use a restrained clock/status icon and a static progress/context layout. Do not show a moving progress bar unless there is an actual review process with meaningful measurable progress. Do not invent an SLA or estimated approval time.

### 10.4 Empty/failure states

- If no eligible public content exists: `There is no public content available in this section yet.`
- If account status cannot load: `We couldn't confirm your current status. Refresh to check again.`
- Avoid displaying stale “Pending” if the server has recorded approval, rejection or information-required state.

---

## 11. MEM-002 — Information Required / clarification

**Proposed route:** `/status/clarification` or state-specific account route.  
**Purpose:** Let the Member understand reviewer clarification and correct affected information.  
**Status:** Review/clarification principle CONFIRMED; exact copy/layout RECOMMENDED.

### 11.1 Heading and copy

**Heading:** `A little more information is needed.`

> We need clarification on some details before the review can continue. Check the request below, update the relevant information and submit it again.

### 11.2 Review request panel

Show:

- The reviewer's actual request.
- The affected profile section/field.
- Reason for clarification where supplied.
- Requested information or acceptable alternative evidence, if defined.
- Whether the Member can edit the field.
- Actual submission/resubmission status.

CTA: `Update details`  
Secondary: `View profile`

Do not invent an appeal mechanism, deadline, SLA or alternative evidence standard. Those must come from the applicable policy/reviewer process.

### 11.3 States

- Waiting for Member: `Action needed from you.`
- Resubmitted: `Your updated information has been submitted.`
- Resubmission failure: `We couldn't submit your updates. Please try again.`
- No clarification currently open: route to the authoritative account status rather than showing a stale request.

---

## 12. MEM-003 — Approved Member welcome

**Proposed route:** `/welcome` or approved Member workspace entry.  
**Purpose:** Explain approval and provide the first eligible next step.  
**Status:** Approval/access rule CONFIRMED; welcome experience RECOMMENDED.

### 12.1 Heading and copy

**Heading:** `You're approved. Welcome to PacketPulse.`

> Your Member profile has been approved. Your available Member areas are now accessible according to your account permissions.

Primary CTA: `Open workspace`  
Secondary CTA: `View profile`.

### 12.2 Next action

Recommendation: show one next action based on actual enabled module availability, prerequisites and profile interests. Examples may include exploring an approved resource, opening an available learning area or viewing a relevant opportunity. Do not suggest an unavailable module.

### 12.3 Trust boundary

Do not say “All skills verified”, “Recruiter ready” or “Your experience is verified” merely because the Member profile was approved. Do not automatically turn `Open to recruiters` on.

---

## 13. AUTH-005 — Login

**Proposed route:** `/login`  
**Purpose:** Authenticate an existing account.  
**Status:** Email/password and MFA requirements CONFIRMED; presentation RECOMMENDED.

**Heading:** `Welcome back.`  
**Supporting copy:** `Sign in to continue where you left off.`

Fields:

- Email Address (`email`).
- Password (`password`).

Primary CTA: `Sign in`  
Secondary: `Forgot password?`  
New user route: `Join`.

Failure copy: `Email or password is incorrect.`

Successful first-factor authentication must proceed to the required role-based MFA. Successful authentication does not override Pending Approval or role/module restrictions.

Do not reveal whether an email address has an account. Enforce the strongest active-role MFA requirement for multi-role accounts.

---

## 14. AUTH-006 — MFA setup / verification

**Proposed route:** `/login/verify` and an enrollment route/state as determined by developer design.  
**Purpose:** Enforce mandatory ordinary sign-in MFA.  
**Status:** MFA method rules CONFIRMED; exact first-enrollment position and detailed recovery flow PENDING DEVELOPER REVIEW.

### Member copy

Passkey:

**Heading:** `Confirm it's you.`

> Use your passkey to complete sign-in.

Authenticator-app TOTP:

> Enter the current code from your authenticator app.

### HR/Admin/Community Admin copy

> Use your registered security key or passkey to complete sign-in.

Privileged accounts require phishing-resistant WebAuthn/passkey with server-side user-verification validation or a compatible FIDO2/WebAuthn hardware security key. TOTP-only, email OTP or SMS OTP is not acceptable as the sole second factor for these privileged accounts.

Do not replace mandatory MFA with passwordless email OTP. Developer must define first-time enrollment timing, factor recovery and multi-role transitions in accordance with RMP-09 and the applicable governance.

---

## 15. AUTH-007 — Account recovery

**Proposed route:** `/recover` with separate purpose-specific states.  
**Purpose:** Provide the approved password-recovery and Member MFA-loss paths without weakening mandatory MFA.  
**Status:** Core recovery rules CONFIRMED in RMP-09; assisted-recovery evidence design and implementation PENDING DEVELOPER REVIEW.

### 15.1 Standard password recovery — non-Community-Admin accounts

**Heading:** `Recover your account.`

> Choose one of your registered, verified contact methods to receive a recovery code.

Options:

- Email OTP.
- Phone OTP.

The user must choose an existing registered, verified email address or primary phone number. Do not send codes to an arbitrary newly entered destination. A password may be replaced only after successful recovery OTP verification. Use generic, non-enumerating responses.

Suggested generic response:

> If the account and selected contact method are eligible, we will send a verification code.

Completing password recovery must not silently remove, replace or bypass a registered MFA factor. Community Admin uses the separate RMP-03 recovery procedure.

### 15.2 Member MFA-only loss — at least one existing verified contact remains accessible

This is a separate owner-confirmed policy (8 December 2026), not the ordinary password reset flow and not the combined-loss assisted route.

- Require registered email address **and** current account password.
- Send a fresh, purpose-specific six-digit OTP to one existing registered, verified email or phone channel; all RMP-09 OTP limits apply.
- Both password authentication and OTP verification are required. OTP alone is never enough.
- After both checks succeed, revoke registered MFA authenticators and existing authenticated sessions.
- Require enrollment and successful verification of a replacement factor before protected access is restored. Apply the strongest MFA requirement for every active role.
- Any restricted handoff is limited to MFA enrollment and must not expose protected modules or records.
- Record the recovery actions securely. Never log passwords, OTP values, private keys or authenticator secrets.

Suggested entry copy:

> Lost access to your authentication factors but can still access a registered email address or phone number? Follow the secure MFA recovery process.

The Member-specific rule does not extend to HR/Admin accounts or alter Community Admin recovery under RMP-03.

### 15.3 Member combined loss — both registered contact channels and all MFA factors lost

This is an owner-confirmed assisted-recovery policy (7 December 2026). It is not an ordinary OTP fallback.

- The Member submits an assisted request using an account identifier and an alternative reachable contact for case communication. That new contact is not proof of identity and must not immediately become a recovery destination.
- Account ownership must be independently assessed against existing account records. A resume, LinkedIn profile or newly controlled contact channel alone is not conclusive evidence.
- Community Admin approval is mandatory before recovery contacts, credentials or MFA enrollment are changed.
- After approval, replacement contact channels are separately verified with the approved OTP process.
- Revoke existing sessions and inaccessible/suspected-compromised factors; require fresh role-appropriate MFA enrollment before protected access returns.
- Audit the reviewer, Community Admin approver, evidence decision, contact changes, factor/session revocation and final result without recording secrets.

Suggested entry copy:

> Lost access to both registered contact methods and all authentication factors? Request assisted account recovery. Independent verification and Community Admin approval are required.

The developer must return the acceptable evidence standard, independent verification method, reviewer workflow, anti-fraud safeguards, evidence handling, audit design and acceptance tests. Do not name a third-party identity-proofing provider or prescribe specific identity documents without approval.

### 15.4 Community Admin recovery boundary

Community Admin accounts are excluded from ordinary non-CA self-service recovery. Use the RMP-03 founder-controlled emergency recovery process. The Member-specific paths above do not change that process.

### 15.5 Acceptance criteria

- Standard recovery uses only an existing registered, verified email or phone destination.
- Password recovery does not bypass mandatory MFA.
- Member MFA-only-loss recovery requires registered email/password plus an OTP to an existing verified channel and fresh role-appropriate MFA enrollment before protected access.
- Member combined-loss recovery remains assisted, independently verified and Community Admin-approved.
- HR/Admin accounts do not inherit the Member-specific assisted-recovery process.
- Community Admin recovery follows RMP-03.
- All challenge limits, enumeration-safe responses, secret-handling and audit rules are enforced server-side.

---

## 16. Cross-screen content and visual standards

### Copy rules

1. Use clear, direct English and natural engineering terminology.
2. Shared, public, account and hiring labels must be plain and understandable to their intended audience. Recruiters must not need networking knowledge to use hiring workflows.
3. Learning, lab and engineering screens should retain accurate technical terms where they help the task; explain specialist terms when needed rather than replacing them with inaccurate metaphors.
4. Avoid repeatedly stating “technical community” or labelling the audience; let the product content signal fit.
5. Prefer concrete verbs: trace, configure, understand, troubleshoot, validate, connect, build, explore and develop.
6. Avoid unsupported superlatives, fake scarcity, false countdowns, shame, coercion and manipulative retention.
7. Do not promise placements, recruiter readiness, match certainty, verification, security or live status without substantiation.
8. Keep field labels exact where RMP-09 specifies stable labels and identifiers.
9. Explain privacy, eligibility and consequences before a consequential action.
10. Make error messages specific, non-blaming and recoverable; authentication responses remain non-enumerating.
11. Do not call a Member skill “verified” unless a defined supporting evidence record and policy allow it.
12. Use title case/heading case consistently after typography and writing-system choices are finalised; Claude may refine editorial style.

### Visual rules

- One Lucide-style outline icon set.
- Poppins for brand/display; Roboto for product/interface.
- Use approved palette families through tested semantic tokens; static hex values in a concept are not production token approval.
- Keep diagrams technically coherent and label real relationships.
- Use actual product screenshots only after real screens exist and are approved for public use.
- Do not create fake testimonials, fake user profiles, fabricated terminal output, made-up metrics or artificial live network states.
- Use whitespace and grouping to clarify information architecture, not to create empty decoration.
- No generic stock-photo montage of people looking at screens as the default brand imagery.

### Accessibility and responsive behaviour

- WCAG 2.2 AA remains the project's minimum release gate.
- Responsive reflow at 320 CSS pixels and applicable WCAG text-resizing behavior; no separate full-page browser-zoom checkpoint.
- Keyboard operation, logical focus order, visible focus, accessible names/roles/states and focus management for overlays.
- Field labels are visible; error messages are programmatically associated and announced.
- Status changes are communicated in text; colour is never the only signal.
- Support reduced motion; static illustrations preserve meaning.
- Validate actual text contrast, meaningful boundaries, focus indicators and states against WCAG requirements.
- Preserve usable layouts on low-powered devices and variable connections.

### UX principles from the uploaded guide to apply as heuristics

- Cognitive Load and Chunking: group meaningful fields and reduce irrelevant decisions.
- Choice Overload / Hick's Law: limit competing primary navigation and actions.
- Jakob's Law / Mental Models: use recognisable web navigation, form, search and account patterns.
- Proximity / Common Region / Similarity: use spacing and repeated styling to communicate relatedness.
- Fitts's Law: give primary touch targets generous interactive areas.
- Selective Attention / Contrast: make one primary action visually dominant.
- Goal-Gradient Effect: show truthful progress through profile sections.
- Paradox of the Active User: put help next to the task, not only in long documentation.
- Postel's Law: accept reasonable input formatting while preserving validation and security rules.
- Peak-End Rule: design submission, error and approval messages with care.
- Continuity / Uniform Connectedness: use route/node diagrams when they represent actual relationships.
- White Space / Typography Hierarchy: support scanning and technical reading.

These are design heuristics, not guarantees. Test actual task success separately from aesthetic preference.

---

## 17. Screen inventory and traceability

The following IDs are proposed working IDs only. They must be reconciled with the canonical screen ID scheme before being committed. This Phase 1 screen set covers the public homepage and the Member signup, verification, onboarding, approval and supporting account flows. Recruiter candidate discovery, candidate profiles and the hiring workspace are separate protected product workflows governed by the current RMP-05, RMP-07, JD and role-permission requirements; the companion Illustration & Artifact Ideas Review contains design proposals only and is not a substitute for those specifications. Mentor / Instructor, Volunteer, Admin and Community Admin workspaces are likewise outside this Phase 1 screen set and remain governed by their canonical workflows and grants. The public homepage must explain the ecosystem and employer value without linking to the isolated HR application or exposing candidate records.

| Proposed ID | Screen | Proposed route | Canonical requirement/source |
|---|---|---|---|
| PUB-001 | Public homepage | `/` | Product Guide, Design System Laws |
| AUTH-001 | Initial Member registration | `/join` | RMP-09 Stage 1 |
| AUTH-002 | Contact verification | `/join/verify` or state | RMP-09 OTP controls |
| AUTH-003 | Professional profile | `/onboarding/profile` | RMP-09 Stage 2 |
| AUTH-004 | Profile review and submission | `/onboarding/review` | RMP-09 submission/approval |
| MEM-001 | Pending Approval | `/status/pending` | Product Guide, RMP-09, role matrix |
| MEM-002 | Information Required | state-specific route | RMP-09 review/clarification |
| MEM-003 | Approved welcome | `/welcome` or workspace entry | Product Guide, role matrix |
| AUTH-005 | Login | `/login` | RMP-09 Login |
| AUTH-006 | MFA enrollment/verification | developer-defined | RMP-09 MFA |
| AUTH-007 | Account recovery | `/recover` | RMP-09 recovery |

---

## 18. Acceptance and validation checklist

### Homepage

- [ ] The product proposition is understandable without repeatedly labelling the audience.
- [ ] Navigation labels are no more than two words, memorable and unambiguous.
- [ ] One primary CTA has visual priority.
- [ ] Hero copy is distinctive, concise and truthful.
- [ ] The five visual motifs work as one coherent grammar.
- [ ] Hero visual communicates meaningful network relationships and does not look like fake telemetry.
- [ ] The seven Resource Library subject categories are represented accurately if used.
- [ ] Only explicitly public-safe resources are previewed.
- [ ] JD public representation redacts HR contacts server-side.
- [ ] No fabricated screenshots, metrics, testimonials, partners or hiring outcomes.
- [ ] Footer and metadata link only to real, approved public destinations.

### Registration and profile

- [ ] Stage 1 and Stage 2 remain distinct, resumable workflow stages.
- [ ] Stage 1 uses exact RMP-09 fields and stable identifiers.
- [ ] Public registration creates Member only.
- [ ] Email and phone challenges are separately verified with exact limits.
- [ ] Stage 2 required/conditional/optional fields match RMP-09.
- [ ] Fresher/Experienced Professional rules are correctly implemented.
- [ ] Resume/CV is mandatory for Member Stage 2 submission; parsing is optional.
- [ ] Training and professional certifications are separate.
- [ ] No unapproved internships/projects structured fields are added.
- [ ] Save/resume shows success only after server confirmation.
- [ ] Review screen provides field-level edit paths.
- [ ] Pending access remains limited until approval.
- [ ] Clarification and resubmission preserve unaffected data.
- [ ] Approval does not imply skill verification or recruiter readiness.

### Authentication

- [ ] Email/password login followed by mandatory MFA.
- [ ] Strongest active-role MFA applies to multi-role accounts.
- [ ] No account enumeration in login/recovery feedback.
- [ ] Recovery uses only approved channels/assisted process.
- [ ] Session timeout and secret-handling requirements are enforced server-side.

### Quality

- [ ] Loading, empty, error, pending, success, disabled, offline and recovery states are specified where applicable.
- [ ] Server-side authorization is enforced for protected content and user actions.
- [ ] Responsive reflow at 320px and applicable WCAG text-resizing checks pass.
- [ ] Keyboard, focus, screen-reader, contrast and reduced-motion checks pass.
- [ ] Performance is tested on lower-powered devices and variable connections.
- [ ] Browser-rendered evidence and automated/manual validation are recorded.

---

## 19. Remaining documentation, design and validation work

1. Reconcile the Product Guide's outdated Resume/CV and Internships/Projects summary wording with the controlling RMP-09 and current User Flows. The Stage 2 UI in this draft follows RMP-09.
2. Confirm the public homepage resource preview uses only content deliberately published to a public audience; Member-submitted RMP-11 Resource Library items remain Approved-Member-only.
3. Resolve OPEN-20 before treating any age gate as a production rule.
4. Have the developer define first-time MFA enrollment and recovery sequencing, including the approved Member MFA-only-loss and combined-loss paths, without weakening role-based MFA or RMP-03 Community Admin recovery.
5. Validate the supplied owner-finalized logo and favicon in actual rendered contexts; do not redraw them.
6. Let Claude explore better homepage headline/composition options and refine the copy while preserving product truth, recruiter comprehension, learner value, readability, mobile behaviour and usability.
7. Reconcile proposed screen IDs/routes with the canonical flow register before committing them.
8. After the Phase 3 developer briefing and complete documentation handoff, use this specification as an implementation input and validate actual code, routes, authorization and rendered states.

**Scope reminder:** this is a screen-level working specification, not an implementation authorisation, canonical RMP replacement or proof of code/rendered behaviour.

---

## 20. Source links

- [Creative UX, Visual Identity & Content Direction — local companion](creative-ux-visual-identity-content-direction.md)
- [Product Guide — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/product.md)
- [Users, Screens & Page Flows — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/user-flows.md)
- [Design System Specification — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/design-system.md)
- [Active Design System Laws — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/Design%20System%20Laws.md)
- [RMP-09 — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/rmp-09-registration-profile-authentication.md)
- [Role × Module × Permission Matrix — GitHub](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/governance/role-module-permission-matrix.md)
- [Product Guide — Notion](https://app.notion.com/p/424520a4e11381298e1bc37f1430bb11)
- [Users, Screens & Page Flows — Notion](https://app.notion.com/p/424520a4e11381828deae2b0206e838c)
- [Design System & UX Guide — Notion](https://app.notion.com/p/424520a4e11381d1a6ffd3757d2fb3a2)
- [Design System Laws Audit — Notion](https://app.notion.com/p/427520a4e11381ee9f3bd9489b4817c7)
- [RMP-09 — Notion](https://app.notion.com/p/42c520a4e11381d6b3b2d11c45ecd381)
- [Delivery Plan & Claude Handoff — Notion](https://app.notion.com/p/424520a4e1138188aaf3e5f4c7ecc570)

**Maintenance:** Maintained in `PacketPulse_Documentation/docs/creative-direction/`. Make agreed future Phase 1 UX, copy and screen-specification refinements in this file, while keeping canonical product, governance, RMP and authentication rules in their controlling sources. This document does not establish that application code, deployment, token pipeline or rendered UI has been implemented or validated.
