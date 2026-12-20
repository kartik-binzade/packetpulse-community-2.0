# PacketPulse 2.0 — Testimonial Wall Layout and Motion Brief (reference-informed)

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Settings and Analytical Workspace briefs. Shares tokens, motion rules and card patterns with them.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is not evidence that any token, component or page exists in the application repository, which has not been inspected.

---

## 1. Purpose and boundaries

One reference screen and a short written description were supplied: a "Testimonial Wall". Short user quotes sit in three masonry columns. The columns drift slowly in alternating directions and loop without a visible seam. Pointing at the wall eases the drift to a stop. A corner button pauses it permanently. This brief uses it as **inspiration for layout and motion behaviour only**.

**Taken from the reference**
- Three-column masonry composition with cards of varied height.
- Card anatomy: quote first, then a small attribution block (initial avatar, name, role and organisation).
- Columns moving in alternating directions at slow, different speeds, looping seamlessly.
- Soft fade at the top and bottom edges so cards enter and leave gently.
- Motion that yields to the viewer: ease to a stop on pointer, and an explicit pause control in a corner.
- Calm surfaces, one soft radius, generous inner padding, no shadow.

**Not taken**
- Every quote, name, role, company and claim in the image. They read as sample copy and describe a design-tooling product, not ours. **None of it may ship, even as placeholder, in anything that could be mistaken for real testimonials.**
- Any colour value, the dark-only presentation, or exact pixel measurements.

**Design language rule.** No new design language. Every visual decision resolves to our semantic tokens, components and audited palette. Palette and identity are reopened under the Laws audit, so this brief names *roles*, never hex values.

---

## 2. Design brief (per the Design System guide's artifact brief)

1. **User and context.** A first-time visitor, prospective member or recruiter deciding whether the community is credible and worth joining. Usually skimming, often on mobile, sometimes sceptical.
2. **Primary task.** Form a quick, honest impression of who is here and what they gain, then take the next step (join, explore, read more).
3. **Psychological need.** Trust and belonging. The visitor wants evidence that real peers benefit, not a performance.
4. **Functional meaning of each prominent element.**
   - The section heading states what the wall is evidence of, in one line.
   - Each card is one person's words about one real experience.
   - Attribution tells the visitor who is speaking and why they are credible.
   - The movement signals "many voices", but must never be required to read them.
   - The pause control returns control to the visitor.
5. **Hierarchy.** Section heading, then quote text, then name, then role and organisation. Motion is ambient, never the focal point. One call to action near the wall at most.
6. **Interaction and state behaviour.** See section 9.
7. **Motion.** Slow, optional and interruptible. Reduced-motion users get a static wall with no loss of content (section 7).
8. **Validation plan.** Section 12. Keep, refine, restrict or remove based on whether it builds trust without harming readability or accessibility.

---

## 3. Analysis of the reference

### 3.1 Composition
- **Three columns of equal width** with a consistent gutter. Cards have natural, varied heights because quote lengths differ. This produces the masonry rhythm without any forced grid rows.
- **Staggered start.** Columns begin at different vertical offsets, so tops and bottoms never line up. This removes the "table" feel.
- **Edge fade.** Cards dissolve at the top and bottom of the viewport region instead of being hard-clipped. The wall reads as a window onto a longer stream.
- **Contained region.** The wall has a fixed visible height. The page itself does not scroll with it.

### 3.2 Card anatomy
- **Quote on top** in the largest, highest-contrast text. Two to four lines, a few short sentences at most.
- **Attribution below**: a circular avatar with a single initial, then name in medium weight, then role and organisation in muted text.
- **Surface.** A slightly raised, softly rounded card with generous padding. No border emphasis, no shadow, no photos, no logos.
- **Uniform treatment.** No card is highlighted over another. Equal weight avoids implying ranking.

### 3.3 Motion behaviour (from the description)
- **Alternating directions.** Neighbouring columns move opposite ways (up, down, up). The wall feels alive without a single dominant direction.
- **Seamless loop.** Each column is a repeated sequence, so the end connects back to the start with no jump. Cards must therefore appear at least twice in each moving track.
- **Slow drift.** Slow enough to read a card as it passes. Columns can have slightly different durations so the pattern never repeats visibly in unison.
- **Ease to stop on pointer.** The drift decelerates smoothly when the pointer is over the wall and accelerates back when it leaves. It does not snap.
- **Corner pause.** A button in a corner stops the drift for good until pressed again.

### 3.4 Visual character
- Calm, low-contrast surfaces on a dark canvas, soft radius, no decoration.
- Type is the content. Nothing competes with the quotes.
- Colour is almost absent. Avatars use a neutral tone with a neutral initial.

---

## 4. Where the reference conflicts with our Laws (do not copy these)

| Reference trait | Why it is a problem for us | Our approach |
|---|---|---|
| Quotes and attributions that look invented | We never present testimonials in invented voices as genuine. Our invariants forbid unsupported claims. | Every card is a real, consented quote from a real person. No placeholder quotes in production or in anything shareable. |
| Continuous automatic motion with a pause control that is only found on pointer or in a corner | WCAG 2.2.2 requires a mechanism to pause, stop or hide moving content that starts automatically and lasts over five seconds, available to keyboard and touch users too | A visible, labelled, keyboard-operable pause control, plus pause on keyboard focus within the wall. |
| Hover as the only way to stop the drift | Touch has no hover. Keyboard has no pointer. | Hover easing is an enhancement. Focus, touch and the button provide the same control. |
| Moving content under a focused element | A focus target that moves away is a failure and loses the user's place | Any focus inside the wall stops all motion until focus leaves. |
| Duplicated cards for the seamless loop | Screen readers and keyboard users would meet every quote twice | Duplicates are hidden from assistive technology and removed from tab order. The reading order is one clean list. |
| Dark theme only | Laws require light and dark parity from day one | Design both together. In light mode, borders do more of the separating. |
| Muted attribution text on a dark card | WCAG 2.2 AA needs 4.5:1 for text | Measure every text and surface pair in both themes. Fix at the token level. |
| Role and employer shown for each person | Names and employers are personal data. Profiles are private by default. | Show only what the person consented to for this use. Withdrawal removes it. |
| Implied authority of an organisation or role | A role label can read as verified | Label self-declared roles as self-declared in the data model. Do not display "verified" unless real evidence exists. |
| Pixel-level specifics | We treat inspiration as non-template | Proportions only. Final sizes come from our tokens. |

---

## 5. Mapping to our design system

### 5.1 Where it sits
This is an **Editorial** pattern. It belongs to public or semi-public pages such as the landing page and community pages. It is not part of the authenticated Settings or Analytical areas. Whether it exists at all, and where, is an owner decision.

### 5.2 Layout regions
1. **Section container.** A page section with heading, optional one-line description and optional call to action.
2. **Wall region.** A bounded, fixed-height window with an edge fade.
3. **Columns.** Three at large widths, two at medium, one at narrow. Each column is one track of cards.
4. **Cards.** The quote card pattern in section 6.
5. **Control corner.** A pause and play control, anchored to a corner of the wall region and always visible.

### 5.3 Surface hierarchy (semantic roles, not colours)
| Layer | Semantic role to use |
|---|---|
| Section background | The canvas role |
| Wall region | The canvas role (no extra box needed) |
| Quote card | Raised surface role with the default border role |
| Avatar chip | Sunken or secondary surface role with its paired "on" text role |
| Edge fade | Built from the canvas role so it matches in both themes |
| Pause control | Existing icon button styles, with a visible focus role |

Rules:
- Every surface has its paired "on" text role, tested before use.
- Dark mode elevation uses lighter surface steps. Light mode uses borders.
- Module accent colours do not recolour this section.
- No card is emphasised over another. If one is featured, it is a separate decision recorded in the audit.

### 5.4 Spacing (4px base, semantic intent)
Approximate proportions from the scaled screenshot. Express as intents, not pixels.

| Relationship | Intent | Guide from the 4px scale |
|---|---|---|
| Gap between columns | inline, medium | 16 to 24 |
| Gap between cards in a column | stack, medium | 16 to 24 |
| Card inner padding | inset | 20 to 24 |
| Quote to attribution | stack, medium | 16 to 20 |
| Avatar to name block | inline, small | 12 |
| Name to role line | stack, small | 2 to 4 |
| Section heading to wall | layout | 32 to 48 |
| Wall visible height | component token | Chosen so roughly two and a half cards show per column |

### 5.5 Typography
- Quote text: body.lg or body.md, regular weight, line height generous. It is the primary reading content and must remain readable across responsive layouts and applicable WCAG text-resizing settings.
- Name: body.md, medium weight. Role and organisation: body.sm. Not caption for anything a visitor needs to judge credibility.
- Avatar initial: a single character at a fixed token size.
- Section heading uses the section heading step. Record any deviation as a delegated decision.
- Check Indic script line height and text expansion of 30 to 40 percent. Cap quote length so cards stay within a sensible height range.

### 5.6 Shape, elevation, icons
- Two radius tokens cover it: one for cards, one for the avatar (full round) and the control.
- One border thickness. No shadows by default.
- Icons appear only in the pause control. Use the same icon set, with an accessible name.
- Focus ring: the focus role, at least 3:1 and 2px, never clipped by the wall region's overflow.

---

## 6. Component plan

Audit the application repository first. Nothing below is claimed to exist.

| Need | Source | Notes |
|---|---|---|
| **Quote card** (quote, name, role, organisation, avatar) | New pattern composed from Card, Text, Avatar | Slots, not boolean props. A figure with a blockquote and a caption is the right underlying semantics. |
| Avatar with initial | Existing Avatar | Initial fallback. Photo only with explicit consent and only if the owner approves. |
| **Testimonial wall** (columns, loop, fade) | New pattern, layout primitive | Owns the loop and pause behaviour so cards stay dumb. |
| Pause or play control | Existing IconButton | Text label or accessible name, pressed state exposed, 24px minimum and 44px on mobile. |
| Section header | Compose from Heading and Text | One line of description. |
| Static grid fallback | Existing grid primitives | Used for reduced motion and for small content sets. |

Per component docs, record the 1 to 3 UX laws that informed it:
- Quote card: Proximity, Common Region, Cognitive Load.
- Wall: Social proof as a content principle (state the evidence honestly), Selective Attention, Aesthetic-Usability (and its limit).
- Pause control: Fitts's Law, Doherty Threshold.

---

## 7. Motion specification (no code)

Motion is an enhancement, never a dependency. Everything below comes from motion tokens.

### 7.1 Principles
- Content is fully readable and operable with motion off.
- Motion is slow enough to read a card in transit. Target a drift that lets a visitor read a four-line quote, then decide in the audit.
- Nothing flashes. Nothing accelerates sharply. No parallax, scaling or fading of cards beyond the edge fade.

### 7.2 Loop structure
- Each column is one track of cards that is repeated so the end joins the start. The track moves by exactly the length of one copy, then restarts, which hides the join.
- Therefore each column needs enough unique cards to fill the visible height at least once. Below that threshold, use the static grid rather than repeating a handful of cards.
- Alternate direction per column. Give each column a slightly different duration so the three never align.
- Stagger the starting offsets so card tops do not line up.

### 7.3 Controls and priority of stop signals
1. **Reduced motion preference:** the wall starts paused and static, and stays so. The control still exists and may resume motion only on explicit action.
2. **Pause control:** a persistent stop that holds until the viewer resumes. The state is exposed (pressed) and the label changes.
3. **Keyboard focus within the wall:** all columns ease to a stop while focus is inside, and resume only after focus leaves, unless the viewer has paused.
4. **Pointer over the wall:** an ease to a stop and ease back. Enhancement only.
5. **Touch:** touching the wall pauses it until touch ends or the viewer taps the control. Scrolling the page must not be blocked by the wall.
6. **Page or tab hidden, or wall out of view:** motion pauses to save power.
7. **Document lost or restored:** the loop continues from the same place, with no jump.

### 7.4 Remembered choice
A pause choice may be remembered per viewer as a light convenience. The wall must render correctly when that storage is unavailable.

---

## 8. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Large widths.** Three columns drifting in alternating directions, with the edge fade and a corner control.
- **Medium widths.** Two columns, still alternating.
- **Narrow (mobile).** Prefer a **static single column** of a small set of cards, or one slow column at most. A moving stack under a thumb competes with page scroll. If motion is kept, it is paused on touch and the control is reachable at 44px.
- **Container behaviour.** The wall adapts to its container, not the viewport.
- **Height.** The wall region has a fixed visible height on large widths and a natural height on narrow widths, so no content is hidden behind a scroll inside a scroll.
- **Checks.** Responsive reflow at 320px (motion off, content reflows to one column), long names and roles, Indic scripts, RTL with logical properties where in scope, and no unintended horizontal scroll.

---

## 9. Behaviour, states and truthful content

### 9.1 Content integrity (the most important section)
- **Every quote is real.** It comes from a person who has agreed to this specific use, with the wording approved by them. No composite, edited-for-effect or invented quotes.
- **Record of consent.** Store who consented, when, to what wording, and for which surfaces. Withdrawal removes the quote promptly everywhere.
- **Attribution is minimal and honest.** Name display follows the person's choice (full name, first name and initial, or role only). Roles are self-declared unless evidence exists, and are labelled that way in the data.
- **No implied endorsement.** An organisation name appears only if the person is authorised to name it, and nothing reads as the organisation endorsing us.
- **No outcome claims we cannot substantiate.** A quote that asserts hiring, salary or certification results needs evidence on file or must not appear.
- **Honest labelling.** If a section is a curated sample, say so in one line.
- **Neutral ordering.** Order by a documented rule (for example, recency or random per visit), not by who sounds most flattering.

### 9.2 States the wall must cover
- **Empty or too few real quotes:** do not render the wall. Do not fill with samples. Show nothing, or a neutral invitation that makes no claim.
- **Few quotes:** a static grid, no looping.
- **Loading:** skeleton cards with the final structure, no motion.
- **Failure to load:** the section is omitted without breaking the page.
- **Long content:** quote length cap enforced at submission and trimmed only by the author, not by the interface.
- **Removed quote:** disappears on next load and from caches within the agreed window.
- **Reduced motion, forced colours, print:** static and fully readable.

### 9.3 Content rules
Section heading states what the wall evidences, in plain words. No superlatives we cannot support. Terms come from the product glossary.

---

## 10. Accessibility requirements

- **Moving content (WCAG 2.2.2).** The wall can be paused, stopped or hidden by a visible control that works with keyboard, pointer and touch. Motion is never the only way to see all quotes.
- **Control.** Accessible name states the action and subject ("Pause testimonials"). Pressed or label state is exposed and changes on use. Target at least 24px, 44px on mobile.
- **Keyboard.** The control is in a logical tab order. Focus inside the wall stops motion. Moving content never carries a focus target away.
- **Reading order.** One clean list, in a stable order, independent of the visual drift. Use list semantics, with each quote as a figure with a caption. Duplicates created for the loop are hidden from assistive technology, excluded from tab order and not selectable as text.
- **Heading structure.** One heading for the section. Cards are not headings.
- **Avatar initials** are decorative, since the name is adjacent.
- **Contrast.** Measure quote, name, role and control pairs in light, dark and forced-colours modes. The edge fade must not reduce text contrast below the minimum at any visible position.
- **Responsive reflow.** At 320px and narrow supported widths, the wall is static and one column. No separate full-page browser-zoom checkpoint is required.
- **Motion safety.** No flashing. The drift is slow, linear and reversible. Reduced-motion users see no movement.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing, forced-colours and reduced-motion review. Record environments and known issues. No conformance claim without evidence.

---

## 11. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys.

1. **Audit (Phase 1).** In the application repository, look for any existing testimonial, quote, marquee or carousel patterns, motion tokens, reduced-motion handling and consent or content-moderation models. Record adopt, extend or reject with evidence. Confirm the section is even wanted.
2. **Content and consent first.** Before any visual work, confirm there are real quotes with recorded consent. Without them, the section does not ship. This is the gating item.
3. **Foundations (Phase 2).** Confirm the tokens needed: raised and sunken surfaces, text roles, focus, radius, spacing intents, motion duration and easing for slow ambient drift, and a reduced-motion rule. Fill gaps in the canonical token source. No raw values in screens.
4. **Pattern.** Define the quote card and the wall, and document them to the Laws' component standard: purpose, anatomy, states, accessibility, API, owner and status. Build and approve the static grid version first, then layer motion on top.
5. **Motion layer.** Add the loop, alternating directions and stop signals in the order given in section 7.3. Verify that every stop signal works on its own.
6. **Quality and as-built review (Phase 4).** Test functional behaviour, accessibility, responsiveness, performance and security. Compare shipped behaviour to this brief and record deviations. Update canonical docs in the same change.

**Performance notes.** Keep the card count modest, avoid images in cards, animate only movement properties that do not trigger layout, pause when off-screen or the tab is hidden, and reserve the wall's height so nothing shifts as the page loads.

---

## 12. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative visitors, including mobile and at least one assistive-technology user. Suggested tasks: read three quotes, stop the movement, say who one speaker is and whether they find it believable.
- Contrast results for every rendered pair, in all themes, including mid-fade.
- Keyboard, screen-reader and reduced-motion notes.
- 320px and representative narrow-/wide-screen responsive screenshots.
- Performance on a mid-range phone on a throttled network, with the wall in view.

**Measures (baseline first, targets later)**
- Ability to read a quote fully before it leaves view, and to stop motion unaided.
- Share of visitors who pause, and whether they act afterwards.
- Perceived credibility from sessions.
- Accessibility defects per release.

**Retain, refine, restrict or remove** according to whether the wall built trust or just added movement. If the static grid performs the same, drop the motion.

**Acceptance**
- All content real and consented, with consent records and a removal route.
- Complete states (section 9.2), reduced-motion default, and every stop signal working.
- Tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 13. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. Whether a testimonial wall exists at all, and on which pages.
2. Whether real, consented quotes exist yet, and the consent wording and retention rules.
3. Whether names, roles, employers or photos may be shown, and the options a person has.
4. Whether any outcome claim (hiring, salary, certification) is ever allowed, and what evidence it needs.
5. Ordering rule and any featured quote.
6. Whether motion ships at launch or the static grid ships first.

**Delegated UI/UX (document the choice)**
- Column count per breakpoint, card padding, drift speed range, fade length, control corner, and mobile treatment.

**Risks**
- Sample or invented quotes reaching a shared or public page. This is the highest risk and a hard stop.
- Moving content hurting readability, focus, vestibular comfort or battery.
- A decorative effect outranking the evidence it presents.
- The palette is still under audit. Semantic roles reduce rework but cannot finalise colour.

**Unverified**
- The application stack, existing components, motion tokens and tests. None has been inspected.
- Whether real, consented quotes exist.
- Proportions are approximate, taken from a cropped, scaled screenshot.

---

## 14. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`design-system.md`:** the quote card, the wall pattern, motion tokens and the reduced-motion rule (sections 5, 6, 7, 10).
- **`user-flows.md`:** states, consent and removal behaviour, and mobile behaviour (sections 8, 9).
- **Notion Laws Audit Register:** an entry for the testimonial pattern audit, with status and evidence.
- **`product.md`:** only the product decisions resolved from section 13.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
