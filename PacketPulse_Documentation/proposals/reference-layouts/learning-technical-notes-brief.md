# PacketPulse 2.0 — Learning: Technical Notes Section Brief

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Settings, Analytical Workspace, Testimonial Wall, Admin Finances briefs and the Component and Screen Evaluation Register. It reuses their patterns and rules.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is a proposal. It is not evidence that any content model, route, component or screen exists in the application repository, which has not been inspected.

---

## 1. The request and the short answer

**Request.** A major section inside Learning for **technical notes, from beginner to advanced**, covering networking either by technology stack or by protocol, "whichever is better".

**Recommendation.** Neither one alone. Use a **hybrid with a clear primary axis**:

1. **Primary structure: tracks by technology domain**, ordered along the network stack where that is natural (foundations, switching and wireless, routing, transport and application protocols, security, data centre and cloud, automation and observability), plus one cross-cutting track for troubleshooting and design.
2. **Atomic unit: the topic**, which is usually a protocol or technology (for example OSPF, BGP, DNS, TLS, VXLAN). Each topic owns a set of notes.
3. **Level is a facet, not a tree.** Every note carries a level (beginner, intermediate, advanced, and optionally expert). A topic such as BGP has notes at several levels, so the same topic is not repeated under each level.
4. **A protocol card for every protocol topic.** A short, consistent reference page (purpose, layer, ports and transport, standards, key states and timers, security considerations, common failure modes). This gives the "protocol-wise" lookup without making the whole section a flat A to Z list.
5. **Multiple ways in.** Browse by track, by level, by protocol (A to Z index) and by learning path, all over the same notes.

Why: section 3 compares the options.

---

## 2. Boundaries and honesty notes

- **The application repository has not been inspected.** Whether a Learning area, a content model or a CMS exists is unknown. The audit decides.
- **The docs repo could not be attached in this session**, so role names below are the working vocabulary from earlier briefs. Reconcile them with `product.md`.
- **Technical notes are educational content.** Reading a note is not evidence of skill. Our invariants keep self-declared skills, assessment evidence, verified skills and certifications as separate concepts, and this section must not blur them.
- **Palette and identity are reopened.** Everything refers to semantic roles, never hex values.
- **No code or example commands are included here.** Content examples are described by type only.

---

## 3. Choosing the organising principle

| Criterion | Level-first (Beginner / Intermediate / Advanced as the top level) | Protocol-first (A to Z or by protocol family) | Stack or domain-first (tracks, ordered by layer) | **Hybrid (recommended)** |
|---|---|---|---|---|
| Matches how learners think | Weak. Learners ask "teach me routing", not "show me intermediate". | Medium. Good for people who already know the name. Hard for newcomers who do not. | Strong. Matches how courses, jobs and the OSI and TCP/IP models are framed. | Strong. Domain first, protocol for lookup, level for pacing. |
| Prerequisites and progression | Implicit and fuzzy. | Hidden in a flat list. | Visible when ordered by layer. | Explicit prerequisites between notes, shown as a path. |
| Duplication | High. A topic is repeated per level. | Low. | Low. | Low. Level is a property of a note. |
| Cross-cutting topics (security, cloud, automation, observability) | Fine. | Awkward. A protocol sits in several families. | Awkward if layers are the only axis, because these topics do not sit on one layer. | Handled by domain tracks and a troubleshooting track. |
| Scales as content grows | Poorly. | Flat lists become unusable. | Well. | Well. |
| Search and reference lookup | Poor. | Excellent. | Good. | Excellent, through the protocol index and cards. |
| Maintenance | Reorganising levels is painful. | Easy. | Easy. | Easy. Each topic has one owner and a review date. |
| Fit with Learn, Practice, Prove, Verify | Weak. | Weak. | Good. Each track can link to labs and assessments. | Good. Notes link to practice and assessment where they exist. |

**Conclusion.** Use the domain tracks as the front door, protocol topics as the building blocks, levels as a filter and a path, and protocol cards as the reference layer. This is also the least costly structure to extend later (new tracks, new protocols, vendor-specific variants).

---

## 4. Design brief (per the Design System guide's artifact brief)

1. **User and context.** A member who wants to learn or refresh a networking topic. Ranges from a student with no background to a working engineer checking a detail mid-task. Often on a phone between tasks, sometimes at a desk with a terminal beside them.
2. **Primary task.** Find the right note for where they are, understand it, know what to learn next, and practise it.
3. **Psychological need.** Orientation (where am I in the whole subject), confidence (am I ready for this note), trust (is this accurate and current) and momentum (what is next).
4. **Functional meaning of each prominent element.**
   - Track cards show the shape of the whole subject.
   - The level indicator tells the learner whether a note suits them.
   - Prerequisites and "next" links turn a library into a path.
   - The reviewed stamp tells them whether to trust and when it was checked.
   - The protocol card gives a fast, consistent lookup.
   - The practice link turns reading into doing.
5. **Hierarchy.** Track, then topic, then note. Within a note: title, level and summary, then the body, then practice and next steps. One primary action per page ("Start" or "Next note").
6. **Interaction and state behaviour.** See section 10.
7. **Motion.** Minimal: expansion, tab change, copy confirmation. Reduced-motion users get instant changes.
8. **Validation plan.** Section 13.

---

## 5. Content model (conceptual, no code)

### 5.1 Hierarchy
- **Track.** A domain of study with an overview, a recommended order and an owner.
- **Topic.** A protocol, technology or concept inside a track (for example "OSPF", "DNS", "VXLAN and EVPN"). Each topic has an owner, a prerequisite list and one or more notes.
- **Note.** A single readable unit with a level, a type and a review record.
- **Path.** An ordered sequence of notes, possibly across tracks, for a goal (for example "Network foundations for beginners").
- **Glossary term.** A short, linkable definition used across notes.

### 5.2 Note types
Keep four types so learners know what to expect, and so authors write for the right purpose.

| Type | Purpose | Example |
|---|---|---|
| **Concept** | Explain how and why something works. | How BGP path selection works. |
| **Guide or lab** | Do something step by step in a safe environment. | Build and verify an OSPF neighbour relationship. |
| **Reference** | Fast lookup. Protocol cards and cheat sheets. | Protocol card for DNS. |
| **Troubleshooting playbook** | Diagnose a symptom in order, with what to check and what it means. | An adjacency that never reaches a full state. |

### 5.3 Levels
Define levels by **outcomes the learner can demonstrate**, not by vague difficulty. Each note states its outcomes and prerequisites.

| Level | What it means | Typical note focus |
|---|---|---|
| **Beginner** | No assumed networking background. Builds vocabulary and mental models. | What it is, why it exists, the basic flow, simple examples. |
| **Intermediate** | Can configure, verify and explain normal behaviour. | Typical setups, expected output, common mistakes. |
| **Advanced** | Can design, troubleshoot and tune in realistic networks. | Edge cases, policy, scale, interactions between protocols, failure modes. |
| **Expert (optional)** | Reads standards and packets directly. Understands trade-offs and limits. | Internals, state machines, scaling limits, standards details. |

Whether to keep three levels or four is an owner decision. A level label is an editorial judgement about content. It is **not** a verified skill level for the reader.

### 5.4 An example of one topic across levels (illustration only)
Using BGP as an illustration of how one topic spreads across levels without duplicating its place in the structure:
- **Beginner:** what internet routing is, what an autonomous system is, why a path-vector protocol exists.
- **Intermediate:** how neighbours form, the idea of path attributes, basic configuration and verification.
- **Advanced:** how best-path selection really works, routing policy, scaling with route reflectors, load sharing.
- **Expert:** the neighbour state machine, convergence tuning, protecting against route leaks and hijacks, monitoring.

This is an illustration of structure, not a content outline to publish.

### 5.5 Note anatomy
Every note follows one template so readers know where to look.
1. Title, one-line summary, level, type and track.
2. **Prerequisites** (links) and **learning outcomes**.
3. **Why it matters** in one short paragraph.
4. **How it works**, with a labelled diagram where a picture helps.
5. **Worked example** with expected results.
6. **Common mistakes and misconceptions.**
7. **Troubleshooting and failure modes.**
8. **Try it** (link to a lab or practice, where one exists) and **Check your understanding** (a few questions).
9. **Vendor and platform variants**, with a vendor-neutral explanation first (see section 7).
10. **References** to standards and official documentation.
11. **Review record:** author, technical reviewer, date reviewed, and what versions or standards it applies to.
12. **Related notes, next note, and a "report an issue" route.**

### 5.6 Protocol card (the reference layer)
A compact, consistent page for each protocol topic, with these fields:
- Purpose and where it sits in the stack.
- Transport and ports, where applicable.
- Governing standards.
- Message or packet overview, at the concept level.
- Key states, timers and defaults, with their source.
- Security considerations.
- Common failure symptoms and where to look.
- Links to the concept, lab and troubleshooting notes for that protocol.

Every value that can change (defaults, port assignments, versions) carries its source and review date.

---

## 6. Proposed tracks (seed map, for review)

This is a first map to organise the audit and editorial planning. Coverage, order and naming are owner and editorial decisions. Whether vendor-specific tracks exist is open (section 7).

| # | Track | What it covers | Example protocol or technology topics |
|---|---|---|---|
| 1 | **Network foundations** | Models, addressing, core protocols, essential tools | OSI and TCP/IP models, Ethernet, IPv4 and IPv6 addressing, subnetting, ARP, ICMP, DNS, DHCP, NAT, TCP and UDP basics, reading packet captures |
| 2 | **LAN switching and wireless** | Layer 2 design and Wi-Fi | VLANs and trunking, spanning tree, link aggregation, port security, 802.1X, 802.11 and Wi-Fi security |
| 3 | **IP routing and WAN** | Layer 3 forwarding and wide-area design | Static routing, OSPF, IS-IS, BGP, route redistribution and policy, first-hop redundancy, BFD, MPLS and segment routing basics, multicast |
| 4 | **Transport and application protocols** | What runs on top of IP | TCP in depth (windowing, congestion), TLS, QUIC, HTTP versions, DNS in depth, SSH, NTP, SNMP, syslog, flow export |
| 5 | **Network security** | Defensive networking | Access control lists, firewalls, IPsec and VPNs, PKI and certificates, AAA, segmentation, zero trust concepts, DDoS mitigation concepts |
| 6 | **Data centre and cloud networking** | Modern fabrics and cloud | Leaf-spine design, VXLAN and EVPN, cloud virtual networks and connectivity, load balancing, container networking, SD-WAN concepts |
| 7 | **Automation, programmability and observability** | Operating networks at scale | Network APIs and data models, configuration management and infrastructure as code concepts, telemetry, monitoring and logging |
| 8 | **Troubleshooting and design** (cross-cutting) | Method and decision making | Structured troubleshooting, reading evidence, capacity and resilience thinking, design trade-offs, change safety |

Notes:
- Tracks 1 to 4 follow the stack from the bottom up, so a learner can proceed in order.
- Tracks 5 to 8 cut across layers and are entered after the relevant foundations, using prerequisites.
- Service-provider and optical topics may become a later track if the audience needs them.

---

## 7. Vendor-neutral versus vendor-specific

Recommended default: **explain the concept vendor-neutrally first**, then offer **platform variants** (for example Linux, major router and switch vendors, cloud providers) as clearly separated sections or linked notes.

- Vendor-specific content ages faster and invites accuracy disputes. It needs a stated platform and version, and a shorter review cycle.
- Variants must be deep-linkable and visible without relying on a hidden tab, so that search, print and screen readers can reach them.
- Do not imply an affiliation with, or endorsement by, any vendor. Check trademark and licence terms before using vendor names or logos.
- **Certification alignment** (mapping notes to a certification exam) is an owner and legal decision. Never reproduce exam questions or dumps, and avoid claims such as "gets you certified".

---

## 8. Mapping to our design system

### 8.1 Where it sits
This is an **Editorial** area: long-form reading with calm spacing, plus light Analytical density only in indexes and tables. It lives inside the shared application shell under Learning. The track and topic maps reuse the roadmap timeline and checkpoint patterns from the component register.

### 8.2 Page types and regions
| Page | Regions |
|---|---|
| **Technical Notes hub** | Page header with search, "start here" path, track cards, level filter, recently updated notes. |
| **Track page** | Overview, recommended order, topic map grouped by level, progress indicator (self-declared), contributors. |
| **Topic page** | Summary, prerequisites, notes grouped by level and type, protocol card, related topics. |
| **Note page** | Breadcrumb, header block (title, summary, level, type, reviewed stamp), body with a reading column, an "on this page" outline, practice and check-your-understanding, previous and next, related, feedback. |
| **Protocol index (A to Z)** | Search and filter, list of protocol cards with layer and level. |
| **Path page** | Ordered steps with state, outcomes and a start or continue action. |

### 8.3 Surface and colour roles (semantic, not colours)
- Reading surface uses the canvas role with the primary text role, tested at body size for long reading.
- Callouts (tip, caution, warning, note) use the feedback roles with an icon and text, never colour alone.
- Level and status badges use existing Badge with text and icon.
- Code and command blocks use a sunken surface role and the code type style, with a visible focus ring and a copy button.
- Module accents do not recolour the reading surface.

### 8.4 Typography and layout
- Use a comfortable reading measure (roughly 60 to 75 characters per line) for note bodies. This is a delegated UI decision to record.
- Body text uses body.md or body.lg for long-form. Do not use caption for anything a learner needs to understand.
- Headings follow a strict hierarchy: one h1, h2 per section, h3 for subsections, so the outline and screen reader navigation work.
- Code, packet fields, addresses and ports use the code style token, with line wrapping or controlled horizontal scroll inside the block only.
- Tables (for example protocol fields, timers) use real table semantics and stack to records on narrow widths where text-heavy.
- Check Indic script line height, text expansion of 30 to 40 percent and long unbroken technical strings such as IPv6 addresses.

### 8.5 Spacing
Express rhythm as intents from the 4px scale: larger layout gaps between sections, medium stack gaps between paragraphs and blocks, and small gaps inside callouts. Row and card density follows the shared density modes.

### 8.6 Motion
Allowed: accordion expansion, tab change, copy confirmation, skeleton to content. Reduced-motion users get instant changes. No auto-advancing carousels or looping animation in reading areas.

---

## 9. Component plan (from the register)

Audit the application repository first. Nothing is claimed to exist.

| Need | Source | Notes |
|---|---|---|
| Hub page header and search | Page header, Search input | Search is first-class (section 11). |
| Track and topic cards | Card | Show level range, number of notes and last reviewed, only if real. |
| Level, type and status badges | Badge | Icon plus text. |
| Breadcrumb | Breadcrumb | Track, topic, note. |
| Filter bar | Filter bar, chips | Level, type, track, platform. URL-backed. |
| Path and topic map | Roadmap timeline, Checkpoints | Expected versus completed distinguished. Completion by the learner is self-declared. |
| Note reading layout | New page template | Reading column and outline. |
| "On this page" outline | Compose | Real links, current section marked. A bottom sheet on mobile. |
| Callouts | Alert pattern | Persistent, in-content. |
| Code block with copy | New pattern from Field and IconButton | Accessible name includes what is copied, live-region confirmation. |
| Diagram figure | Figure with caption | Text alternative that states the information, not just "diagram". |
| Platform variants | Tabs or linked sections | Deep-linkable. Content reachable without tabs for search and print. |
| FAQ and misconceptions | Accordion | Not for essential content. |
| Check your understanding | Quiz pattern | Self-check only. See section 12 on evidence. |
| Reviewed stamp | Badge plus text | Shown only when a real review record exists. |
| Feedback and report an issue | Dialog or inline form | Routes to editors with note context attached. |
| Empty, loading, error states | Existing state patterns | Section 10. |
| Document card (for downloadable references) | Document card | Only if downloads are offered. |

UX laws to record (1 to 3 per component): note layout (Cognitive Load, Chunking, Serial Position), topic map (Goal-Gradient, Zeigarnik Effect), level filters (Hick's Law), search (Jakob's Law, Doherty Threshold).

---

## 10. Behaviour, states and truthful feedback

### 10.1 Truthfulness rules specific to this section
- **A "Technically reviewed" stamp requires a real review record** (who, when, against what version or standard). No stamp without one.
- **Dates mean something.** "Last reviewed" is the date of an actual review, not the last edit.
- **Level labels are editorial.** They describe content, not the reader.
- **Progress is self-declared.** "Mark as read" and path progress are learner-declared. They are not evidence of skill and are never shown to recruiters as verified.
- **No outcome promises.** No "job-ready", "certified" or "master BGP in 7 days" language.
- **Examples are labelled.** Illustrative addresses, outputs and topologies are marked as examples. Use reserved documentation address ranges so examples never point at real networks.
- **Sources are visible.** Standards and official documentation are cited. Claims that cannot be sourced are marked as practitioner guidance.

### 10.2 States the section must cover
Loading (skeleton with final structure), empty (no notes yet in a track, with a neutral message and no filler), filtered-empty, search with no results (suggest broader terms or related topics), not found, access denied or sign-in needed (if gated), offline, error with retry, stale content (flagged "needs review"), deprecated content (clearly marked with a pointer to the replacement), long content, very long tables, interrupted reading (restore position), and unavailable practice labs.

### 10.3 Content rules
Plain, precise language. Define terms on first use and link to the glossary. Use the product glossary for platform terms. Errors say what happened, why and what to do. Verbs on buttons.

### 10.4 Safety boundaries for security content
- Keep security notes **defensive and conceptual**. Explain how attacks work at the level needed to defend against them.
- Do not publish working exploit code, malware, or step-by-step instructions for attacking systems.
- Hands-on security labs run only in isolated environments the platform controls, with a clear scope. Whether and how offensive-skills content exists is an owner and legal decision.

---

## 11. Search, navigation and discovery

- **Search is first-class.** It understands acronyms and expansions (for example the short and long names of a protocol), standards numbers, port numbers, and common error symptoms.
- **Filters.** Level, type, track, platform and "recently updated". Applied filters are visible as removable chips and are URL-backed.
- **Protocol index.** A to Z with layer and level filters, listing protocol cards.
- **Paths.** Curated sequences for common goals. Prerequisites suggest a path if a learner lands on an advanced note without the background.
- **Related and next.** Every note offers previous, next and related. Prerequisites that the learner has not marked as read are suggested, not enforced.
- **Bookmarks and personal notes** may be offered, private by default.
- **Public or signed-in access** is an owner decision (section 14). If any content is public, it is indexable, and private learner data never appears in public views.

---

## 12. Relationship to Learn, Practice, Prove, Verify

Notes are the **Learn** step. They should link to practice and assessment where those exist, and must not imply that reading is proof.

| Step | How notes connect |
|---|---|
| Learn | The note itself. |
| Practice | "Try it" links to labs and exercises. A lab outcome is recorded only if the lab produces a real result. |
| Prove | Assessments tied to a topic. Assessment evidence is stored as evidence and is separate from the note. |
| Verify | Verified skills come from verification processes, not from reading, quizzes in notes or path progress. |

Skill tags on notes may map to the skills taxonomy to help navigation, but a tag is a content label. It does not grant a skill.

Learning activity is private by default. Recruiters and organisations see only what a member's visibility settings allow, and never see reading history unless the member chooses to share it.

---

## 13. Quality, governance and maintenance

Technical accuracy is the trust foundation of this section. A confident wrong note is worse than no note.

### 13.1 Authoring and review workflow (proposed)
1. **Author** drafts from the note template and cites sources.
2. **Technical reviewer** (a different person, with relevant expertise) checks accuracy and runs the lab steps where applicable.
3. **Editor** checks structure, clarity, accessibility and consistency.
4. **Publish** with a review record attached.
5. **Re-review** on a schedule set by how fast the topic changes (protocol fundamentals less often, vendor and cloud features more often) and whenever an issue is reported.

### 13.2 Status labels (each backed by a real record)
Draft, In review, Published, Needs update, Deprecated.

### 13.3 Corrections
- Every note has a visible "report an issue" route.
- Corrections are logged, with the date and what changed. Material corrections are noted at the top of the note.
- Deprecated notes remain reachable with a pointer to the replacement, so links do not break.

### 13.4 Sources and rights
- Original writing, with standards and official documentation as references.
- Do not copy vendor courseware, books, exam material or other people's articles. Check licence terms for any reused diagram or text.
- If AI tools assist drafting, the same human technical review applies, and the policy on disclosure is an owner decision.
- If community members can contribute, define attribution, licence terms, moderation, and a plagiarism and quality check.

### 13.5 Where the content lives
Whether notes live as files in the repository (with reviews and history through the normal change process) or in a content system is an audit and owner decision. Files give versioning and review but add friction for non-technical contributors. Either way, the review record and change history must be preserved, and the stamp must reflect it.

### 13.6 Localisation
Decide the launch language and how technical terms are handled in other languages (keep the standard English term alongside a translation). Check Indic scripts and mixed-script strings such as addresses and commands.

---

## 14. Roles (proposed, to reconcile with `product.md`)

| Role | What they can do in this section |
|---|---|
| **Visitor (V)** | Read public notes, if any are public. Search. Cannot save progress. |
| **Member (M)** | Read all notes, bookmark, mark as read (self-declared), follow paths, take self-checks, report issues. |
| **Recruiter or employer user (R)** | Reads notes like any member. Sees a member's learning activity only if that member shares it. |
| **Organisation admin (O)** | Reads. May assign paths to their team if that capability is approved. |
| **Contributor or author** (new role if approved) | Drafts notes and proposes changes. |
| **Technical reviewer** (new role if approved) | Reviews and signs off accuracy. |
| **Editor or moderator (Md)** | Edits, publishes, deprecates, handles issue reports. |
| **Platform admin (A)** | Manages tracks, taxonomy, templates and review policy. |

All permissions are enforced on the server. Hiding a control in the interface is not security.

---

## 15. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Hub and track pages.** One column of cards. Filters in a sheet. Level filter always reachable.
- **Note page.** A single reading column at full width with comfortable gutters. The "on this page" outline becomes a bottom sheet or a collapsible block at the top. Previous and next sit at the end and may also be reachable from the header.
- **Tables.** Stack to labelled records for text-heavy tables. Wide technical tables (such as header fields) may scroll horizontally inside their own focusable, labelled region, and never push the page sideways.
- **Code and long strings.** Wrap where safe, otherwise scroll inside the block. Copy buttons remain reachable at 44px on mobile.
- **Diagrams.** Responsive, with the text alternative and a way to view them larger. Never rely on a diagram alone for essential information.
- **Platform variants.** Deep-linkable and reachable without tab interaction.
- **Reading position** is restored after an interruption.
- **Checks.** Responsive reflow at 320px, long words and addresses, forced-colours mode and print. Additional script or RTL checks apply only if they enter the supported product-language scope.

---

## 16. Accessibility requirements

- **Landmarks and headings.** Navigation, main and complementary landmarks, a skip link, one h1, strict heading order. Navigation and outline are lists of links with the current item marked.
- **Reading.** Contrast measured for body, muted and code text in light, dark and forced colours. Line length and spacing support long reading and applicable WCAG text-resizing settings.
- **Code blocks.** Focusable if they scroll, labelled, with a copy button named for what it copies and a polite live-region confirmation.
- **Diagrams and figures.** A text alternative that conveys the information, a caption, and a long description where needed.
- **Tables.** Real headers, captions, and a stacked layout on narrow screens.
- **Tabs and accordions.** Proper semantics, keyboard operation, content reachable without them.
- **Callouts.** Icon plus text, with a clear role in the reading order.
- **Quizzes and self-checks.** Keyboard operable, feedback announced, no reliance on colour.
- **Search and filters.** Result count announced, applied filters announced.
- **Abbreviations and terms.** Defined on first use. Glossary links are real links, not hover-only tooltips.
- **Motion.** Reduced-motion alternatives for every transition.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing and forced-colours review on a representative note, a topic page and the hub. Record environments and known issues. No conformance claim without evidence.

---

## 17. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys.

1. **Audit (Phase 1).** In the application repository, inventory any existing Learning area, content or CMS model, routes, search, markdown or rich-text rendering, code-block handling, progress tracking, and authorisation. Record adopt, extend or build for each need in section 9.
2. **Decisions first.** Resolve the owner decisions in section 18 that shape the content model: access model, authorship model, vendor stance, levels, and security content boundary.
3. **Content model and template.** Define track, topic, note, protocol card and path, plus the note template and review record. Write them to the Laws' documentation standard before building screens.
4. **Foundations (Phase 2).** Confirm semantic tokens, reading typography, code style and callout roles. Fill gaps in the canonical token source.
5. **Thin vertical slice.** Build one track end to end, rather than the whole map. Suggested: **Network foundations**, including a handful of notes across levels, two or three protocol cards, one path, search and the full review workflow. The point is to prove the template, the governance and the reading experience, not to maximise coverage. The slice choice and size are for the owner.
6. **Link to practice and assessment** as those capabilities become available.
7. **Expand track by track**, each with its owner and review schedule.
8. **Quality and as-built review (Phase 4).** Test function, accessibility, responsiveness, performance, search quality and security. Compare shipped behaviour to this brief and update canonical docs in the same change.

---

## 18. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative learners at different levels, including mobile and at least one assistive-technology user. Suggested tasks: find a note on a named protocol, decide whether a note is right for them, follow prerequisites to a starting point, find the next note, report an error.
- Technical review pass rate and reported-issue rate per note.
- Search success rate and zero-result queries.
- Contrast results, keyboard and screen-reader notes, responsive screenshots at 320px and representative wider screen sizes.
- Performance on a mid-range phone on a throttled network for a long note with code and diagrams.

**Measures (baseline first, targets later)**
- Task success and time to find a note.
- Note completion and path continuation, treated as self-declared signals.
- Proportion of notes with a current review record.
- Accessibility defects per release.

**Retain, refine, restrict or remove** each element by whether it helped learners find, understand and act. For example, if few learners use the A to Z index, fold it into search.

**Acceptance for the section**
- Every published note has a complete template and a real review record.
- Search, filters, prerequisites and paths work and are accessible.
- Complete states (section 10.2), truthful labelling, and server-side authorisation.
- Tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 19. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. **Access model.** Public notes (good for reach, and indexable) versus sign-in required, or a mix (for example public beginner notes).
2. **Authorship model.** In-house only, invited experts, open community contributions, or a combination, and the licence for contributed content.
3. **Vendor stance.** Vendor-neutral only, or vendor-specific tracks too, and which vendors and platforms.
4. **Certification alignment.** Whether any mapping to certifications is claimed, and how trademarks are handled.
5. **Levels.** Three or four, and the outcome definitions for each.
6. **Security content boundary.** What defensive and hands-on content is acceptable and in what environment.
7. **AI-assisted drafting.** Whether it is allowed, with what review and disclosure.
8. **Whether any notes or paths are paid.** That would be commerce, which is not approved, and the candidate-paid placement fee remains disabled pending legal review.
9. **Language and localisation plan.**
10. **Which track ships first**, and who owns each track.

**Delegated UI/UX (document the choice)**
- Reading measure and body size, outline placement, card contents, variant presentation, filter mechanics and mobile outline treatment.

**Risks**
- **Accuracy and staleness.** The largest risk to trust. Mitigate with the review workflow, dated stamps and re-review schedules.
- **Scope.** Networking is vast. Ship a vertical slice and expand deliberately.
- **Level inflation and inconsistency** across authors. Mitigate with outcome-based definitions and editorial review.
- **Vendor bias and trademark problems.**
- **Copyright and plagiarism.**
- **Security content misuse.**
- **Confusing reading with proof** of skill, which would break our evidence rules.
- **Diagrams and examples that age badly** or point at real addresses.
- **The palette is still under audit.** Semantic roles reduce rework but cannot finalise colour.

**Unverified**
- The application stack, any existing Learning code, content model, search and routes. None has been inspected.
- Whether any notes or content already exist, and who would write and review them.

---

## 20. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`product.md`:** the product decisions resolved from section 19 (access, authorship, vendor stance, boundaries).
- **`design-system.md`:** the reading template, note and protocol card patterns, callouts, code and diagram components (sections 8, 9, 16).
- **`user-flows.md`:** hub, track, topic, note, path and search flows, states and roles (sections 10, 11, 14, 15).
- **`delivery.md`:** the content governance workflow and the vertical slice plan (sections 13, 17).
- **Notion Laws Audit Register:** an entry for the Technical Notes audit, with status and evidence.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
