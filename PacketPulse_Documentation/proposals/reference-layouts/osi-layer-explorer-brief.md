# PacketPulse 2.0 — OSI Layer Explorer (Technical Notes) Brief

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Learning: Technical Notes Section Brief, the Component and Screen Evaluation Register, and the earlier layout briefs.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is not evidence that any token, component or screen exists in the application repository, which has not been inspected.

---

## 1. The request and the short answer

**Request.** Use the attached visual pattern on the **OSI model topic** in the Technical Notes section, to show and explain the layers.

**Short answer.** Build a reusable **Layer Explorer**: an illustrated stack of layers on one side, a list of those layers on the other, and a detail card that explains whichever layer is selected. Choosing a layer in the list lights up the matching plate in the stack and swaps the explanation. The list is the real, accessible control. The stack is a clear visual that confirms the selection.

For OSI this means **seven plates and seven rows, no more**. The reference shows nine faint plates around one highlighted plate, which is decoration. In a teaching context every plate must stand for a real layer, so we do not add filler.

The pattern is worth building as one component, because it recurs across the notes (section 11).

---

## 2. Boundaries and honesty notes

- **Inspiration only.** The reference is used for composition and interaction, not copied. We do not reproduce its artwork (the plate geometry, glow, plug glyph), its text ("Triggered by events", "Webhooks" and the rest) or its colours. We draw our own plates, use our own icon set and resolve every colour to our semantic roles.
- **The application repository has not been inspected.** Whether a Learning area, illustration tooling or similar component exists is unknown. The audit decides.
- **The docs repo could not be attached in this session**, so role names are the working vocabulary from earlier briefs.
- **Palette and identity are reopened.** This brief names roles, never hex values. The reference's saturated blue is not adopted as a colour.
- **The OSI content below is editorial seed content.** It must go through our technical review process before publication (see the Technical Notes brief, section 13).
- **No code is included.**

---

## 3. Analysis of the reference

### 3.1 Composition
- **Two halves on one dark canvas.** An illustration on the left (about half the width) and a compact list card on the right.
- **Stack of rounded diamond plates**, seen isometrically: four faint plates above, one highlighted plate in the middle, four faint plates below. The plates share one footprint and are evenly spaced vertically.
- **The highlighted plate.** Filled, saturated, with a brighter edge on its lower rim, a small glyph on its top face and a soft glow cast onto the plates beneath. Everything else is outline only and very low contrast.
- **List card.** A large rounded card with five rows. Each row has a bold label on the left and a muted keyword on the right. The selected row sits on a raised, filled, rounded background and its label takes the accent colour. The card has generous padding and no dividers.

### 3.2 What the pairing communicates
- **One thing is selected at a time**, and the same selection appears twice, once as text and once as a picture. This is a strong, simple mental model for "a stack with a current layer".
- **Spatial position carries meaning.** Where the selected plate sits in the stack shows where the item sits in the whole.
- **Calm hierarchy.** Only one plate and one row are emphasised. Everything else recedes.

### 3.3 Interaction (inferred)
The reference is a still. The likely behaviour is that choosing a row moves the highlight to that plate, with a short lift or fade. We define the behaviour explicitly in section 7.

### 3.4 Visual character
- Calm, low-contrast dark surfaces, thin outlines, soft radius, one accent used sparingly.
- Illustration and list share one visual language, so they read as one component.

---

## 4. Where the reference conflicts with our Laws (do not copy these)

| Reference trait | Why it is a problem for us | Our approach |
|---|---|---|
| Nine plates for five list items | In a teaching tool, plates imply layers. Extra plates would suggest layers that do not exist. | Exactly as many plates as items. Seven for OSI. |
| Selection shown mainly by an accent colour | Never rely on colour alone | Selected row also gets a fill, heavier weight and a marker. The selected plate also has a thicker edge and a glyph. Selection is exposed to assistive technology. |
| Faint outline plates and muted keyword text on dark | Low contrast risks text failing 4.5:1 and meaningful graphics failing 3:1 | Measure every text and graphic pair in both themes. The selected plate and all row text must meet the thresholds. Unselected plates are decorative only. |
| Dark theme only | Laws require light and dark parity from day one | Draw the plates with theme-aware roles. In light mode, outlines and surface steps do the separating and the glow is dropped or softened. |
| Glow and lift effects | Decorative motion and effects | Optional, short, from motion tokens, removed for reduced-motion users. No information is carried by the glow. |
| No visible labels on plates | Learners must connect picture to name quickly | Show the layer number on each plate, and keep the names in the list. |
| Keywords as a decorative second column | Easy to read as filler | Use the second column for something useful and short (the data unit, or a short purpose phrase). |
| Exact artwork, glyph and wording | Copying a specific visual is not "inspired by" | Our own geometry, our own icons, our own words. |
| Pixel-level specifics | We treat inspiration as non-template | Proportions only. Final sizes come from our tokens. |

---

## 5. Design brief (per the Design System guide's artifact brief)

1. **User and context.** A learner meeting the OSI model for the first time, or a working engineer revisiting it. Often on a phone, sometimes on a desktop with a terminal beside them.
2. **Primary task.** Understand what each of the seven layers is for, how they stack, and how to use the model to reason about a network problem.
3. **Psychological need.** Orientation (where does this layer sit among the others), confidence (I can tell the layers apart) and low cognitive load (one layer at a time, then the whole).
4. **Functional meaning of each prominent element.**
   - The stack shows the whole model and the position of the selected layer.
   - The list is the control and the table of contents for the model.
   - The detail card is where the explanation lives.
   - The data unit or keyword beside each name gives a quick memory hook.
   - "Go deeper" links connect each layer to the topics and notes that cover it.
5. **Hierarchy.** Layer name first, then its one-line purpose, then details. The stack is supporting, never the only carrier of meaning.
6. **Interaction and state behaviour.** See section 7.
7. **Motion.** Short and optional: the highlight moves, and the detail content swaps. Reduced-motion users get instant changes.
8. **Validation plan.** Section 12.

---

## 6. Content for the OSI topic (editorial seed, for technical review)

Row order follows the usual convention: **Layer 7 at the top, Layer 1 at the bottom**, in both the list and the stack. Numbering from the bottom is stated in the visible caption so nobody has to guess.

| Layer | Name | Short descriptor (second column) | Core purpose | Typical data unit | Typical examples (commonly placed here) | Typical devices |
|---|---|---|---|---|---|---|
| 7 | Application | Services for apps | Interfaces the network to application software | Data | HTTP, DNS, SMTP, SSH | Hosts, proxies, load balancers (some functions) |
| 6 | Presentation | Format and encoding | Represents data in an agreed form: encoding, compression, encryption concepts | Data | Character encodings, serialisation formats | Hosts |
| 5 | Session | Dialogue control | Sets up, manages and ends conversations between applications | Data | Session management in application protocols | Hosts |
| 4 | Transport | End-to-end delivery | Moves data between processes, using ports, with or without reliability | Segment or datagram | TCP, UDP | Hosts, firewalls and load balancers (some functions) |
| 3 | Network | Routing between networks | Logical addressing and path selection across networks | Packet | IP, ICMP | Routers, layer 3 switches |
| 2 | Data link | Delivery on a link | Framing, local addressing and error detection on one link | Frame | Ethernet, Wi-Fi, VLAN tagging | Switches, bridges, access points, network cards |
| 1 | Physical | Bits on a medium | Transmits raw bits as electrical, optical or radio signals | Bit | Cables, optics, radio | Cables, repeaters, transceivers |

**Accuracy notes the note must state plainly**
- OSI is a **reference model for teaching and reasoning**. Real protocols do not always map cleanly to one layer.
- Examples in the table are "commonly placed" at that layer. Some protocols sit awkwardly: ARP between layers 2 and 3, MPLS often described as between 2 and 3, TLS discussed near layers 5 and 6 but implemented between the application and transport, tunnelling and overlays that carry one layer inside another.
- Layers 5 and 6 are often folded into the application in practice.
- The **TCP/IP model** is the practical model on the internet, and it has more than one common presentation (four layers or five). The note says which variant it uses.
- Routers and switches are described by their **primary** layer. Many devices perform functions at more than one layer.

Per the Technical Notes brief, every published layer card carries a review record, a "last reviewed" date and cited sources (the relevant standards and official documentation).

---

## 7. Interaction and behaviour

### 7.1 Selection model
- **One layer is selected at all times.** The default selection is the top row (Layer 7), so the detail card is never empty. The default is a delegated decision to record.
- **The list is the primary control.** Choosing a row selects that layer. The stack highlights the matching plate. The detail card shows that layer.
- **The stack is a pointer shortcut.** Clicking or tapping a plate selects the same layer. Hovering a row or plate may preview the highlight, as an enhancement only. Hover alone never changes the detail card.
- **Previous and next** controls in the detail card move through the list order. Their labels name the target ("Next layer: Layer 6, Presentation").
- **Deep links.** The selected layer is reflected in the address, so a link opens the explorer with that layer selected. Changing selection does not flood browser history (replace rather than push), and the back button leaves the page.
- **An unknown or invalid layer** in a link falls back to the default.

### 7.2 Detail card content
For the selected layer:
1. Name, number and one-line purpose.
2. **What it does** in two or three plain sentences.
3. **Data unit** and what is added at this layer (for example, a header).
4. **Examples** and **typical devices**, with the "commonly placed" caveat where relevant.
5. **How it fails** (one or two common symptoms) and **where to look first**.
6. **Go deeper** links to topics and notes at higher levels (for example, from Layer 3 to addressing, routing and ICMP notes).
7. **Where it maps in TCP/IP**, shown as text.

### 7.3 Optional views (phased)
- **Encapsulation view (intermediate).** The same stack, with a strip showing data gaining a header at each layer on the way down, and losing them on the way up. Stepped with Previous and Next buttons, never automatic. A text equivalent is an ordered list.
- **TCP/IP comparison (intermediate).** Brackets or grouping beside the list showing how seven layers map into four or five, labelled with the variant used.
- **Troubleshooting walk (advanced).** Bottom-up, top-down and divide-and-conquer approaches, with a symptom-to-layer exercise.

Each phase is separable, and the base explorer ships first.

### 7.4 Motion
- Allowed: highlight transition on the plate, short lift on the selected plate, content swap in the detail card.
- Durations and easing come from motion tokens. Everything is interruptible.
- **No autoplay cycling through layers.** If a guided tour is ever added, it needs a visible pause control and manual stepping.
- Reduced motion: no lift or glow transition. The highlight and content change instantly.

### 7.5 Progressive enhancement
The content is first a plain ordered list of seven layers with headings, readable with no script, no illustration, in print and in a search result. The explorer enhances it. If the illustration fails to load, the list and detail card still work.

---

## 8. Mapping to our design system

### 8.1 Where it sits
An **Editorial** pattern inside the note body of the beginner OSI note and the OSI topic page. It is a figure plus control, not a page template.

### 8.2 Regions
| Region | Role |
|---|---|
| **Stack figure** | The illustrated stack of plates, with the layer number on each plate and a caption. |
| **Layer list card** | A raised card with seven rows: layer number and name on the left, a short descriptor on the right. |
| **Detail card** | The explanation for the selected layer, below or beside the pair. |
| **Controls** | Previous, next and, in later phases, view toggles. |
| **Caption and notes** | "Layer 1 is at the bottom." The "model, not reality" caveat. Review stamp. |

### 8.3 Surface and colour roles (semantic, not colours)
| Element | Semantic role to use |
|---|---|
| Section background | The canvas role |
| Unselected plates | Neutral outline using the default border role, on the raised surface role. Decorative. |
| Selected plate | The selected-state role with a paired on-colour for its number and glyph. Heavier edge. |
| Glow under the selected plate | A soft tint of the selected-state role, dark mode only if it passes contrast. Decorative. |
| List card | Raised surface role with the default border role |
| Selected row | Selected-state role with a paired on-colour, plus a marker and heavier weight |
| Row descriptor text | Muted text role, tested at 4.5:1 on the card surface |
| Detail card | Raised surface role |

Rules:
- Every surface has its paired "on" text role, tested before use.
- Accent colour marks the selection and nothing else. It is not reused for status or for decoration elsewhere in the figure.
- In dark mode, depth comes from lighter surface steps. In light mode, from borders and surface steps. Shadows and glow are optional and rare.
- Module accent colours do not recolour the figure.

### 8.4 Typography
- Layer names use body.md in medium weight. Descriptors use body.sm. Nothing explanatory goes below body.sm.
- Layer numbers on plates use a fixed token size and tabular numerals. Do not put readable text inside skewed or rotated shapes. Text stays upright and is placed over or beside the plate.
- Detail card headings use heading.sm. Body uses body.md. Technical terms and protocol names use the code style token where they refer to literal names.
- Check Indic script line height and 30 to 40 percent text expansion. Descriptors must truncate or wrap without colliding with names.

### 8.5 Spacing (4px base, semantic intent)
Express relationships as intents, not pixels. Approximate proportions from the reference:

| Relationship | Intent | Guide from the 4px scale |
|---|---|---|
| Between stack and list at wide widths | layout | 32 to 64 |
| List card inner padding | inset | 20 to 32 |
| Row height | component token | About 48 to 64, comfortable |
| Row horizontal padding | inset | 16 to 24 |
| Plate spacing in the stack | component token | Even, set once for all plates |
| List to detail card | layout | 16 to 24 |
| Detail card inner padding | inset | 20 to 24 |

Row height, plate spacing and the stack-to-list ratio are **component and layout tokens**.

### 8.6 Shape, elevation, icons
- Two radius tokens cover the figure: one for cards and the selected-row fill, and one for plates (the plate corner is a token, not a custom value).
- One border thickness for outlines. The selected plate uses the heavier border token.
- One icon set. Each layer gets a simple glyph from the shared set, shown on the selected plate. Glyphs are decorative because the name is adjacent.
- Focus ring: the focus role, at least 3:1 and 2px, never clipped by card overflow.

---

## 9. Component plan (from the register)

Audit the application repository first. Nothing is claimed to exist.

| Need | Source | Notes |
|---|---|---|
| **Layer Explorer** (stack, list, detail) | New pattern, composed from Card, List, Tabs semantics, Button, Badge | One reusable component driven by content. |
| Layer list (vertical selection list) | Vertical tabs semantics, or a radio-group list | See section 10. |
| Stack figure | Vector illustration built from token-driven shapes | See section 9.1. |
| Detail card | Card | Reserved height to avoid layout shift. |
| Previous and next | Button | Labelled with the target layer. |
| Caption and caveat | Text, Alert (note) | Persistent, in-content. |
| Review stamp | Badge plus text | Only with a real review record. |
| Go deeper links | Link list | To topics and notes. |
| Encapsulation strip (later) | New pattern | Stepper with text equivalent. |

### 9.1 Illustration approach (no code)
- **Vector, built once, token-driven.** Draw the plates as separate shapes whose fill and outline come from semantic roles, so light and dark themes and any palette result are inherited without redrawing.
- **No raster images and no 3D engine.** They add weight, break theme parity and complicate accessibility.
- **Plate count and spacing are data-driven.** The same figure supports other models with a different number of layers.
- **Layer numbers and glyphs sit above the artwork** as upright text and icons, not inside distorted shapes.
- **Decorative by default.** The figure is hidden from assistive technology, and the caption states what it shows. The list and detail card carry all the information.
- **Provenance.** Drawn in-house or by a designer, not traced from the reference. Record the source and licence of the artwork.

UX laws to record (1 to 3): Common Region and Proximity (list card), Serial Position and Chunking (seven layers), Cognitive Load and Progressive Disclosure (one layer at a time), Doherty Threshold (immediate feedback on selection).

---

## 10. Accessibility requirements

- **Semantics.** The layer list is a single-selection control whose selection controls a labelled detail region. Vertical tabs semantics suit this: a list of tabs, a panel for the selected tab. Arrow keys move between layers, Home and End jump to the ends, and the selected layer is exposed. If the pattern is implemented as a list of links to deep-link targets instead, the current layer is marked as current.
- **Keyboard.** The list is one tab stop with arrow-key movement. Previous and next buttons are reachable in a logical order. Plates in the illustration are **not** separate tab stops, so they never duplicate the list.
- **Focus.** Visible focus ring in every theme. Selection does not steal focus and never moves it unexpectedly.
- **Illustration.** Hidden from assistive technology as decorative, with a text caption such as "Seven layers, numbered from the physical layer at the bottom to the application layer at the top." Selection is announced through the list, not the picture.
- **Colour.** Selection is shown by fill, weight, marker and exposed state, not by accent colour alone. Layers are never distinguished by colour only.
- **Contrast.** Measure the selected-row text, descriptor text, plate numbers, the selected plate outline and the detail text in light, dark and forced-colours modes. Unselected decorative outlines are exempt only if all information is available elsewhere.
- **Forced colours.** Plates and rows keep a visible border and a distinct selected treatment using system colours.
- **Responsive reflow.** At 320px and narrow supported widths, the layout stacks and text reflows. No text inside the scaled artwork. No separate full-page browser-zoom checkpoint is required.
- **Motion.** Reduced-motion alternative for the highlight and swap. No autoplay.
- **Screen reader.** The detail region has a name tied to the selected layer. Content updates on selection are polite and concise. Heading order stays correct.
- **Print.** All seven layers print as a readable list or table.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing and forced-colours review. Record environments and known issues. No conformance claim without evidence.

---

## 11. Reuse across the Technical Notes section

The same component can carry any ordered, layered idea. This reuse is what justifies building it as a pattern rather than a one-off, subject to the audit's three-or-more rule.

| Candidate use | Items | Note |
|---|---|---|
| OSI model | Seven layers | The first use. |
| TCP/IP model | Four or five layers | Show the variant used. |
| Encapsulation and tunnelling | Header stack for a given case, for example an overlay | Items are headers, not layers of a model. Label that. |
| Defence in depth | Security control layers | Educational, defensive. |
| Cloud service models | Responsibility layers | Only if the content is vendor-neutral and accurate. |
| Data centre fabric tiers | Leaf, spine, edge | Items are roles, not strictly stacked layers. Check that a stack is an honest picture. |

Each use gets its own content record, so editors can add models without a developer.

---

## 12. Behaviour, states and truthful content

### 12.1 Truthfulness rules
- The model is presented as a **teaching framework**, with the caveats in section 6.
- Examples are "commonly placed". No claim that a protocol belongs to exactly one layer unless that is the standard's own position.
- The review stamp appears only with a real review record. "Last reviewed" is the date of a review, not an edit.
- The explorer content is sourced and dated. Corrections are logged, and a visible "report an issue" route exists.
- Illustrative addresses and examples use reserved documentation ranges.

### 12.2 States
Loading (skeleton with the list and a placeholder figure), figure failed to load (list and detail still work), content failed to load (retry), empty (not expected, because content is authored), invalid deep link (default layer), very long descriptors or translations, narrow widths, print, reduced motion, forced colours and offline reading of a cached note.

### 12.3 Content rules
Plain, precise language. Define each term on first use. Names are consistent across the section and the glossary. Verbs on buttons.

---

## 13. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Narrow (mobile).** One column. The list comes first, with full-width rows at 44px or more, and the detail opens directly beneath the selected row or immediately after the list. The stack is shown small above the list, or hidden, because it is decorative and the list carries the meaning. Which of the two is a delegated decision to test.
- **Medium widths.** Stack and list side by side if space allows. Otherwise stacked, with the figure scaled down. The detail card spans the width below.
- **Wide widths.** Stack on one side, list card on the other, and the detail card below spanning both, with reserved height so the page does not jump on selection.
- **Container behaviour.** The component adapts to its container, not the viewport, so it works inside a narrow reading column.
- **Touch.** Tapping a row selects it. Tapping a plate also selects it. Neither depends on hover.
- **Checks.** Responsive reflow at 320px, long names and content, forced colours and print. Additional script or RTL checks apply only if they enter the supported product-language scope.

---

## 14. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys.

1. **Audit (Phase 1).** In the application repository, check for existing figure, illustration, tab, list and card patterns, and how note content and images are handled. Record adopt, extend or build for each need in section 9.
2. **Content model.** Add a **layered model** content type to the Technical Notes content model: an ordered set of items, each with number, name, descriptor, summary, data unit, examples, devices, failure notes, links and review record. Seed it with the OSI content in section 6 after technical review.
3. **Foundations (Phase 2).** Confirm the semantic tokens used here: selected-state role, surface steps, border roles, muted text, focus, plate and row component tokens, and motion tokens. Fill gaps in the canonical token source. No raw values in screens or illustrations.
4. **Pattern.** Define the Layer Explorer to the Laws' component standard: purpose, anatomy, states, accessibility, API, owner and status. Build the **list and detail card first** and make them fully usable with no illustration. Then add the stack figure and the highlight link.
5. **Pilot on one note.** The beginner OSI note, because it exercises the whole pattern with real content. This is a suggestion. The pilot choice is for the owner.
6. **Later phases.** Encapsulation view, TCP/IP comparison and troubleshooting walk, each with its own acceptance criteria, as in section 7.3.
7. **Reuse.** Apply to other models in section 11 only after the audit confirms real demand.
8. **Quality and as-built review (Phase 4).** Test function, accessibility, responsiveness, performance and content accuracy. Compare shipped behaviour to this brief and update canonical docs in the same change.

Performance notes: keep the illustration light, avoid heavy blur or glow effects, reserve space so nothing shifts, and make sure the figure does not block the content from rendering.

---

## 15. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative learners, including beginners, mobile users and at least one assistive-technology user. Suggested tasks: say which layer a router mainly works at, find where TCP sits, explain what changes as data moves down the stack, find the notes that go deeper on one layer.
- A short comprehension check before and after, with attention to the common misconception that every protocol belongs to exactly one layer.
- Contrast results for every text and meaningful graphic pair in all themes.
- Keyboard and screen-reader notes for the list, detail card and controls.
- Responsive screenshots at 320px and representative wider screen sizes, and a print check.

**Measures (baseline first, targets later)**
- Task success and time to answer layer questions.
- Selection errors and backtracking.
- Click-through to deeper notes.
- Reported accuracy issues.
- Accessibility defects per release.

**Retain, refine, restrict or remove.** If the illustration adds no comprehension over the list and detail card, keep the list and drop the artwork. If learners ignore the second column, replace it with something more useful.

**Acceptance**
- Content is reviewed, sourced and dated, with the caveats in section 6.
- The explorer works with keyboard, touch and assistive technology, and without the illustration.
- Complete states (section 12.2), tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 16. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. Whether the OSI model or the TCP/IP model is the primary framing in the foundations track, and which TCP/IP variant is shown.
2. Whether the isometric stack style fits the audited brand direction, or a flatter style is preferred.
3. Whether the illustration is drawn in-house, commissioned or produced another way, and who owns the artwork.
4. Whether devices and example protocols appear in the beginner version, or only in deeper notes.
5. Whether the explorer is built as a reusable pattern from the start, or first as a single note.
6. Whether the encapsulation, comparison and troubleshooting views are in scope.

**Delegated UI/UX (document the choice)**
- Default selected layer, descriptor wording, whether the stack shows on mobile, detail card placement, plate numbering style and highlight motion.

**Risks**
- **False precision.** Presenting a clean one-to-one mapping of real protocols to layers. Mitigate with wording, caveats and review.
- **Decoration overtaking teaching.** Mitigate by building the list and detail first and testing the artwork's value.
- **Selection shown by colour alone** or by hover alone.
- **Layer numbering confusion** (top-down versus bottom-up). Mitigate with the caption.
- **Reference copying.** Mitigate with original artwork and original wording.
- **Theme parity.** A glow that works in dark mode may disappear or look wrong in light mode.
- **The palette is still under audit.** Semantic roles reduce rework but cannot finalise colour.

**Unverified**
- The application stack, any existing figure or tab components, and the content model. None has been inspected.
- Whether the OSI content has been reviewed by a technical reviewer.
- Proportions are approximate, taken from a cropped, scaled screenshot.

---

## 17. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`design-system.md`:** the Layer Explorer pattern, its tokens, the illustration approach and its accessibility rules (sections 8, 9, 10).
- **`user-flows.md`:** the explorer's behaviour, deep links, states and responsive behaviour (sections 7, 12, 13).
- **Technical Notes brief:** add the layered model content type and the OSI note as the pilot (sections 6, 14).
- **Component and Screen Evaluation Register:** add the Layer Explorer as a T1 candidate with the reuse list in section 11.
- **Notion Laws Audit Register:** an entry for the Layer Explorer audit, with status and evidence.
- **`product.md`:** only the product decisions resolved from section 16.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
