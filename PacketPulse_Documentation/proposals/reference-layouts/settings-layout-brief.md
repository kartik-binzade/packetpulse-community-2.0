# PacketPulse 2.0 — Settings Layout Brief (reference-informed)

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is a design proposal. It is not evidence that any token, component or screen exists in the application repository, which has not been inspected.

---

## 1. Purpose and boundaries

Seven reference screens were supplied: Preferences, Notifications, Privacy, Billing, General, Profile and Security. They are used as **visual inspiration for layout and structure only**.

**Taken from the references**
- Overall composition: secondary navigation plus a calm, centred content column.
- Grouping logic: heading, description, then a bordered group of rows.
- Row anatomy: label and helper text on the left, control on the right.
- Proportions, rhythm, alignment and the visual hierarchy of a settings area.

**Not taken**
- Any text, label, data, product concept or feature set (models, credits, agents, SSO plans and so on).
- Any colour value, the dark-only presentation, or the exact pixel measurements.
- The reference's typography sizes. Some conflict with our Laws (section 4).

**Design language rule.** Nothing here introduces a new design language. Every visual decision resolves to our semantic tokens, our components and our audited palette. Palette and identity are reopened under the Laws audit, so this brief names *roles* (surface, border, text, action, status), never hex values.

---

## 2. Design brief (per the Design System guide's artifact brief)

1. **User and context.** A member, recruiter or admin who has come to change something deliberately: visibility, notifications, security, billing or account details. They are usually calm and goal-driven, but sometimes anxious (privacy, money, deletion). Often on mobile.
2. **Primary task.** Find the right setting, understand its consequence, change it with confidence, and know it worked.
3. **Psychological need.** Orientation (where am I), control (I can undo this), trust (what does this share and with whom) and low decision effort.
4. **Functional meaning of each prominent element.**
   - The side navigation shows the scope of settings and the current location.
   - The page title and one-line description orient the user.
   - Section headings chunk related decisions.
   - Group cards show which controls belong together.
   - The right-aligned control column makes "what can I change" scannable.
5. **Hierarchy.** Page title, then section title, then row label, then helper text. Controls are secondary to labels. The only high-emphasis items are destructive actions and the one primary action on a page, if there is one.
6. **Interaction and state behaviour.** See section 9, including failure and recovery.
7. **Motion.** Minimal: short state feedback on toggles, expansion and save confirmation. Reduced-motion users get instant state changes and no loss of information.
8. **Validation plan.** Section 12. Keep, refine, restrict or remove based on observed task success and accessibility evidence.

---

## 3. Analysis of the references

### 3.1 Page shell
- **Two regions.** A narrow left navigation column (roughly a fifth of the width at desktop) and a large content panel.
- **Inset panel.** The content area reads as a slightly different surface from the navigation, with a rounded outer corner and its own scroll area. The navigation does not scroll away with the content.
- **Navigation header.** A back affordance and the title "Settings" on one side, and a collapse control on the other. This is a clear exit from the settings context.
- **Search at the top of navigation.** Search sits above the list, with a keyboard-shortcut hint.
- **Grouped navigation.** Small muted group labels ("personal" scope versus "workspace" scope) separate two audiences of settings. Items are icon plus text. The active item has a raised, filled background rather than a bold colour.
- **Account anchor.** The user identity sits at the bottom of navigation, always reachable.

### 3.2 Content column
- **Narrow, centred measure.** The column is much narrower than the panel. The rest of the panel is deliberately empty. This keeps line length comfortable and reduces scanning width.
- **Consistent column across pages.** Profile, Privacy, Notifications, General and Security share one column width. Billing appears to need more room because of side-by-side plan cards. Treat this as two width tiers, a standard form column and a wide column.
- **Page header block.** Large title plus a single muted sentence. Occasionally a trailing link on the right (a docs link on Billing, a "Learn more" link on Profile).

### 3.3 Section and group structure
- **Section heading plus description.** A medium-weight heading and a muted line, then the group.
- **Group card.** A bordered, softly raised container with a modest corner radius. Rows inside are separated by hairline dividers, not by individual boxes.
- **Generous gaps between sections** and tight gaps inside a section. This is classic proximity: related things are close, unrelated things are far.
- **One group per decision family.** Related rows are grouped (Data and cookies, Emails, Active sessions), which is chunking.

### 3.4 The row (the core unit)
- **Left.** Label (medium weight) over helper text (muted, one or two lines). The helper text states the *consequence* of the setting, not just its name.
- **Right.** One control, aligned to the same right edge in every row. Controls are always the same height class, so rows stay a stable height.
- **Vertical rhythm.** Consistent padding top and bottom and a similar minimum height across rows, which makes long lists feel orderly.
- **Control vocabulary.** Switch, single select, segmented control (icon and text), button, text input, read-only field with a copy button, and checkbox tile.

### 3.5 Composite patterns beyond the row
| Pattern | Where seen | What it does |
|---|---|---|
| Inline info banner | Profile | States scope of impact ("applies everywhere") above the form |
| Nested promotional tile | Preferences | A lighter surface inside a group card, with its own action |
| Selectable tile grid (three-up) | Preferences | Feature opt-ins as cards with icon, title, description and a checkbox |
| Table-like list with column headers | Notifications | Rows of "notify me about" with one channel select per row |
| Status badges | Security, Privacy, Billing | Verified, Pending, This device, Beta, Current plan |
| Instructional note with inline code | Security | DNS record shown in a mono style |
| Read-only field plus copy button | Security | Values the user copies elsewhere |
| Summary card with split columns and meters | Billing | Plan and upcoming charge, then four usage meters with used/total labels |
| Plan comparison cards | Billing | Side by side, with checklist bullets, a current-plan marker and a billing-period segmented control with a discount badge |
| Textarea with counter and helper below | Profile, General | Free text with a character limit and guidance |
| Device list | Privacy | Icon tile, device name, location and recency meta, and a trailing ghost action |
| Danger zone | General | A separated group at the bottom with a destructive-coloured button and a consequence sentence |

### 3.6 Visual character
- Calm, low-contrast surfaces, thin borders, soft radius, almost no shadow. Separation comes from surface steps and borders.
- Colour is used sparingly and *semantically*: accent for on-states and progress, green for verified, orange for near-limit, red for destructive.
- Icons are small, outline-style and consistent. Many rows and tiles carry a leading icon container.
- Density is moderate. Spacious around sections, compact inside groups.

---

## 4. Where the references conflict with our Laws (do not copy these)

| Reference trait | Why it is a problem for us | Our approach |
|---|---|---|
| Very small helper and meta text | Our scale has body.sm at 14/20 and caption at 12/16. Anything that conveys a *consequence* must remain readable and reflow appropriately across supported screen sizes and applicable WCAG text-resizing settings. | Helper text uses body.sm. Caption only for non-essential meta. |
| Low-contrast muted text and placeholders on dark | WCAG 2.2 AA needs 4.5:1 for text and 3:1 for meaningful UI boundaries | Measure every muted text and surface pair in both themes. Fix at the token level, not per page. |
| Dark theme only | Laws require light and dark parity from day one | Design light and dark together. In light mode, borders do more of the separating. |
| Colour-led status (orange meter, green and red text) | Never rely on colour alone | Pair every status with an icon and text. A near-limit meter gets a text label. |
| Keyboard-shortcut hint as the main search cue | Shortcuts are an enhancement, not the only route | Visible search field. Shortcut is optional and must not clash with global search. |
| Single select listing combined options ("A and B") | Does not scale and is hard to understand | Use a multi-select channel control for notification channels. |
| Unclear save model | Our invariants forbid "saved" claims without backend evidence | Defined in section 9. |
| "Beta" and promotional tiles | Unsupported or promotional claims | Use only when real and approved. No upsell tiles in trust-critical areas (Privacy, Security). |
| Pixel-level specifics | We treat inspiration as non-template | Proportions only. Final sizes come from our tokens. |

---

## 5. Mapping to our design system

### 5.1 Layout regions (Settings page template)
Define one **Settings template** in the page-template layer. Its regions:

1. **Settings navigation** (secondary navigation). A persistent column at large widths.
2. **Content panel.** The scrolling region.
3. **Page column** inside the panel, centred, with a standard form width tier and a wide tier for data-heavy pages such as Billing.
4. **Page header block.** Title, one-line description, optional trailing link.
5. **Sections**, each made of a heading, a description and one or more groups.

Where it sits in the system: Settings is a utility and task area, not a pure Editorial or Analytical workspace. Use Editorial calm for the column and spacing, and Analytical density only for lists and tables (sessions, notification types, invoices). Record this as a justified exception, because our docs describe the two families as complementary rather than rigid.

### 5.2 Surface hierarchy (semantic roles, not colours)
| Layer | Semantic role to use |
|---|---|
| Navigation column | The canvas role |
| Content panel | A distinct surface step from the navigation, so the inset effect comes from tokens, not a custom colour |
| Group cards | The raised surface role with the default border role |
| Nested tiles inside a group | The sunken or secondary surface role |
| Active navigation item | The selected-state role with a paired on-colour |
| Danger zone | The danger status roles (foreground, background, border, icon) |

Rules:
- Every surface has its paired "on" text role. No text role is applied to a surface it has not been tested against.
- In dark mode, elevation comes from lighter surface steps. In light mode, from borders. Shadows are optional and rare.
- Module accent colours do not recolour these surfaces. Settings stays a neutral global area.

### 5.2b Colour usage
- Accent (brand or action role) for on-states, selected tiles and progress fill only.
- Success, warning, danger and info use the feedback roles. Brand colour never doubles as status.
- Whichever hues the audit finalises, the structure above works unchanged. That is the point of semantic mapping.
- Gate: the final palette is not approved until the Laws audit validates it. The template should be built against semantic roles so it inherits the result.

### 5.3 Spacing (4px base, semantic intent)
Express relationships through spacing intents rather than raw pixels. Proportions observed (approximate, from scaled screenshots):

| Relationship | Intent | Guide from the 4px scale |
|---|---|---|
| Page top padding | layout | Large, around 48 |
| Title to description | stack, small | 4 to 8 |
| Header block to first section | layout | 32 to 40 |
| Between sections | layout | 32 to 40 |
| Section heading to its description | stack, small | 4 |
| Description to group | stack, medium | 12 to 16 |
| Row inner padding | inset | About 12 to 16 vertical, 16 horizontal |
| Gap between stacked groups in one section | stack, small | 8 to 12 |
| Control to label (when stacked on mobile) | stack | 8 |

Row minimum height should be a **component token** so every row aligns. Density is a token mode (comfortable and compact), not a second component.

### 5.4 Typography
- Fixed, predictable sizes for dense app UI, sized in rem, checked for responsive reflow at 320px and applicable WCAG text-resizing behavior; no separate full-page browser-zoom checkpoint.
- Page title uses the page-title step. Our scale has heading.xl at 32/40, and the reference looks smaller. In a dense app area we may choose heading.lg (24/32). This is a delegated UI decision. Record it.
- Section heading uses heading.sm (16/24, semibold).
- Row label uses body.md. Helper text uses body.sm. Do not go below body.sm for text that explains a consequence.
- Technical strings (DNS record, URLs, tokens) use the code style token. Numbers in meters and bills use tabular numerals.
- Check Indic script line-height and text expansion of 30 to 40 percent. Right-aligned controls must not collide with longer labels.

### 5.5 Shape, elevation, icons
- Two radius tokens cover the template: one for groups and cards, one for controls and badges. The outer panel corner uses the larger token.
- Borders use the default border role at one thickness everywhere.
- One icon set, one grid. Leading icon tiles for tiles, device rows and navigation are decorative (hidden from assistive technology) unless they are the only label.
- Focus ring: the focus role, at least 3:1 and 2px, never clipped by a group card's overflow.

### 5.6 Motion
- Allowed: switch state transition, select and popover open, inline status change, save-confirmation fade.
- Duration and easing from motion tokens. Everything interruptible.
- Reduced motion replaces movement with instant change or a simple fade. No information is carried by animation alone.

---

## 6. Component plan

Audit the application repository first. Nothing below is claimed to exist. The Laws' 3+ occurrence signal applies, and the Settings area clearly repeats the same row across seven pages, so extracting a pattern is justified. Confirm in the audit.

| Need | Source | Notes |
|---|---|---|
| Settings navigation (grouped list with active state, collapse, account footer) | Existing SideNav if present, else a candidate from the component library | Real list of links with a current-page marker. Group labels are headings. |
| Page header | Compose from Heading and Text primitives | Slot for a trailing link |
| Settings group (card with divided rows) | Compose from Card and List | Pattern, not a new universal component |
| **Settings row** (label, description, control slot, optional status) | New pattern composed from primitives | Slots, not boolean visibility props |
| Switch | Library candidate (Flowbite or headless) | Wrapped to our semantic tokens |
| Select, Combobox | Headless behaviour layer | Do not hand-roll |
| Multi-select channel control | Headless layer | Replaces "A and B" single option |
| Segmented control | Radio-group semantics | Icon plus text. Appearance and billing period. |
| Checkbox tile | Compose from Card plus Checkbox | Entire tile is one labelled control |
| Badge (Verified, Pending, This device, Current plan, Beta) | Existing Badge | Icon plus text, never colour alone |
| Inline Alert (scope notice) | Existing Alert | Persistent, not a toast |
| Text field, Textarea with counter | Field wrapper | Visible label, associated helper and error |
| Read-only field with copy button | Field plus IconButton | Live-region confirmation on copy |
| Progress meter with text | ProgressBar | Used/total text label and progressbar semantics |
| Data list (sessions, invoices) | List or Table | Real table semantics for tabular data |
| Dialog (confirmations) | Headless layer | Focus managed. Names the object being acted on. |
| Sticky save bar | New pattern if the audit shows repeated need | See section 9 |
| Plan or option comparison cards | Compose from Card | Only if a pricing decision exists |

Flowbite (our engineering doc's candidate source) may supply sidebar, toggle, badge, progress and alert starting points. It is not our design authority. Audit accessibility, licence, version and CSP, then adapt to semantic tokens.

Per component docs, record the 1 to 3 UX laws that informed it:
- Settings row: Proximity, Common Region, Cognitive Load.
- Navigation: Jakob's Law, Selective Attention.
- Notification list: Hick's Law, Chunking.
- Destructive confirmation: Peak-End, Cognitive Bias (neutral defaults).
- Toggles and selects: Fitts's Law (target size), Doherty Threshold (immediate feedback).

---

## 7. Page-by-page blueprints

The references' content is ignored. Below is the *structure* of each page and how it could carry PacketPulse-specific needs. Which settings exist at all is an owner decision.

### 7.1 Profile
- **Structure.** Scope notice (optional), one group for identity fields, a second group for time preferences, then a free-text block with a counter.
- **PacketPulse adaptation.**
  - Avatar upload row with file type, size limit and content-signature validation.
  - Name and a self-declared headline or role. Label it clearly as self-declared, never as verified.
  - Email row with a Change action that starts a re-verification flow (changing it invalidates the old challenge).
  - Date of birth is private and never recruiter-visible. Show an age-eligibility confirmation if needed, not a DOB display.
  - Time zone and week start, which also drive quiet hours.
  - An "About" text block with a counter and a reminder not to share credentials, secrets or confidential data.
- **Distinctive need.** An audience indicator beside each field showing who can see it. This is the Laws' "explain what is shared, with whom and why" made visible.
- **Do not.** No profile completeness percentage and no "recruiter-ready" language. Skills and evidence are managed in their own areas and linked from here.

### 7.2 Preferences
- **Structure.** Groups of select and segmented rows, then a tile grid of opt-ins, then a free-text block.
- **PacketPulse adaptation.** Appearance (system, light, dark), density mode, language, learning interests (recommended 1 to 5) and goals (1 to 3). Preferences are explicitly not permissions and not verified skills. Optional personalisation toggles as tiles, kept to three or four.
- **Notes.** A "Beta" label only if the feature is real and approved. The tile grid collapses 3 to 2 to 1 columns.

### 7.3 Notifications
- **Structure.** A digest group (toggle plus send-time select), then a table-like list: left column "what", right column "where".
- **PacketPulse adaptation.**
  - Separate **essential** notices (security, transactional) from **optional** (community digest, marketing). Essential rows are shown but locked, with a plain explanation. They are not hidden.
  - Channel control is multi-select. WhatsApp needs its own opt-in, shown at the point of choice.
  - Quiet hours (default 21:00 to 08:00 IST), a daily cap on non-critical messages, and honest copy about when critical items may bypass quiet hours. These defaults are configurable policy values from the product guide, not final.
  - Previews never disclose resumes, compensation or private notes. State this in a helper line.
- **Structure for scale.** Use real table or list semantics with a visible column header for "Notify on".

### 7.4 Privacy
- **Structure.** Groups of toggle rows with helper text and inline links, a subscribe row, and a device list.
- **PacketPulse adaptation.**
  - Profile visibility. Private by default. A live audience preview. Recruiter visibility and employer exclusion, where supported.
  - Consent controls for non-essential analytics and cookies, with withdrawal that never blocks unrelated core functions.
  - Data export and deletion requests.
  - A candidate-facing view of who accessed their documents, if the owner approves exposing the access log.
- **Layout change.** The reference puts sessions under Privacy. For us, sessions fit Security better because they relate to account access. Flag as an open decision.
- **Do not.** No pre-ticked consent and no copy that implies protection we cannot substantiate.

### 7.5 Billing
- **Structure.** A split summary card with usage meters, then comparison cards and a period toggle. Needs the **wide** width tier.
- **PacketPulse adaptation.**
  - Only where commerce is approved: purchases, receipts, refund and dispute route, payment status.
  - Always show the full payable amount including taxes before commitment.
  - Success states appear only after confirmed payment events, never from a redirect.
  - Masked payment details. Collection is provider-hosted.
  - The candidate-paid placement fee must not appear. It is disabled pending legal review.
  - Usage meters apply only where a real limit exists (for example, assessment attempts). Each meter carries text such as "2 of 3 used" and a status label near the limit.
  - Plan comparison cards apply only if a pricing model is approved. Do not invent prices or plans.
- **Provider open.** Provider selection is an open product decision (PD-10). Keep the layout provider-neutral.

### 7.6 General (Organisation settings)
- **Structure.** Identity group (logo, name, URL), a free-text block, and a separated danger zone.
- **PacketPulse adaptation.**
  - This is an **organisation-level** page for recruiter and employer roles. Individual members do not see it. Visibility is enforced server-side, not just hidden in the UI.
  - Company profile fields with the same row pattern.
  - The reference's consequence line ("changing it breaks saved links") is a good pattern. Every row with a side effect states it.
  - **Danger zone.** Destructive actions use the danger status roles plus an icon and text. The confirmation dialog names the object ("Delete 'Acme'?"), explains consequences (including retention and legal holds), and requires a deliberate confirmation. Reason, history and a recovery or appeal route apply wherever our invariants require them.
  - Account deletion for individuals belongs in Privacy or Account, using the same danger pattern.

### 7.7 Security
- **Structure.** A list with status badges and a guidance note, toggles for sign-in policy, a select for session length, and copyable read-only fields.
- **PacketPulse adaptation.**
  - Member: sign-in methods, two-step verification, passkey or provider sign-in only if configured, recovery options, active sessions with a per-device sign-out.
  - Organisation: employer domain and company verification. Statuses (pending, verified, failed, expired) must reflect real evidence and a review record. A green badge alone is not enough. The product guide treats work-email and domain checks as a starting signal, not proof.
  - The copyable-field pattern suits verification instructions. Announce "copied" politely.
  - Single sign-on and identity provider fields appear only if that capability is approved.

### 7.8 Navigation contents
The reference's "Members" and "Models" entries are not assumed. A proposed grouping:
- **Account:** Profile, Preferences, Notifications, Privacy, Security.
- **Organisation (role-gated):** General, Members, Billing.

Items appear by permission, and authorisation is enforced on the server.

---

## 8. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Large widths.** Persistent navigation plus the centred content column. A collapse control is available and its state remembered.
- **Medium widths.** Navigation collapses to a compact form or a drawer. The content column is full-width with comfortable gutters.
- **Narrow (mobile).**
  - Settings opens as an **index screen**: the grouped list of destinations.
  - Each destination is a route-backed **full-screen child** with a back control. This matches our nested navigation model: URL, history, scroll position and parent context are preserved.
  - Do not stack modals.
- **Rows.** Use container queries. When the row container is narrow, label and helper sit above the control, and the control goes full width. Touch target 44px on mobile, never below 24px.
- **Tile grids.** Three to two to one columns. Meters four to two to one. Comparison cards stack.
- **Tables.** Notification and session lists convert to stacked records rather than horizontal scroll where content is text.
- **Sticky bars.** A sticky save bar must never cover a focused control (focus not obscured).
- **Checks.** Responsive reflow at 320px, long labels, content expansion, and script/layout variants only where in current product scope.

---

## 9. Behaviour, states and truthful feedback

### 9.1 Save model (proposed, for owner review because it affects privacy behaviour)
- **Immediate-apply controls (switches, selects, segmented).** Apply on change, then show a per-row status: pending, confirmed or failed. On failure, revert the control and explain the problem with a retry. Never show "saved" before the backend confirms.
- **Text inputs and textareas.** Explicit Save and Cancel, grouped at the section or page level. Warn on unsaved changes. Keep input after errors.
- **Consent and privacy toggles.** These change what is shared. Confirmation copy states the effect, and the change is recorded for audit. Which settings exist is an owner decision.

### 9.2 States every settings screen must cover
Loading (skeleton rows with the final structure), empty (for example, no other sessions), validation error, server or network error with retry, offline, session expiry, permission denied (show the control disabled with an explanation, do not silently hide it), unavailable feature, rate limited, conflict (changed elsewhere), unsaved changes and interruption recovery, destructive confirmation with undo where feasible.

### 9.3 Content rules
Labels name the setting. Helper text states the consequence. Errors say what happened, why and how to fix it, without blame. Use verbs on buttons. Terms come from the product glossary.

---

## 10. Accessibility requirements

- **Landmarks and headings.** Navigation and main landmarks, a skip link, one h1 per page and h2 per section. Group labels in navigation are real headings or labelled groups.
- **Navigation.** A list of links with a current-page marker. Collapse control has an accessible name and exposed expanded state.
- **Rows.** Each control is programmatically tied to its label and helper text. The whole row may be clickable only where that is safe, and nested actions must still work.
- **Switch.** Switch role, name from the label, description from helper text, and state conveyed in text as well as position or colour.
- **Selects and multi-select.** Use proven headless behaviour. Keyboard operation, announced selection.
- **Segmented control.** Radio-group semantics, arrow-key navigation, icon plus text.
- **Checkbox tile.** One real checkbox, one accessible name, large target.
- **Meters.** Progressbar semantics with a text equivalent and a text status near the limit.
- **Badges and status.** Text and icon. Not colour alone.
- **Copy button.** Accessible name that includes what is copied, with a polite live-region confirmation.
- **Counters.** Associated with the textarea. Do not announce on every keystroke, only at thresholds.
- **Dialogs.** Focus moves in, returns to the trigger, and Escape closes.
- **Focus.** Visible focus ring in every theme, not clipped by group overflow, not hidden under sticky bars.
- **Contrast.** Measure every text and boundary pair in light, dark and forced-colours modes.
- **Motion.** Reduced-motion alternatives for every transition.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing and forced-colours review. Record environments and known issues. Do not claim conformance without evidence.

---

## 11. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys.

1. **Audit (Phase 1).** In the application repository, inventory the existing shell, navigation, settings or account screens, form components, tokens and styles. For each need in section 6, record adopt, extend or reject with evidence. Note any conflicting existing layout.
2. **Foundations (Phase 2).** Confirm the token source and semantic roles needed here: surface steps, border, text and on-colours, selected state, focus, status roles, spacing intents, radius, and a small set of layout tokens (navigation width, content width tiers, row minimum height, panel corner radius). Fill gaps in the canonical token source. Do not add raw values in screens.
3. **Pattern and template.** Define the Settings template and the Settings row and group patterns. Write their documentation to the Laws' component standard: purpose, anatomy, states, accessibility, API, owner and status.
4. **Pilot with one page.** Suggested pilot: **Notifications** or **Privacy**. They exercise toggles, selects, lists, status and consent, which are our trust-critical patterns. This is a suggestion. The pilot choice is for the owner.
5. **Roll out remaining pages** on the same template, adapting content per section 7.
6. **Quality and as-built review (Phase 4).** Test functional behaviour, accessibility, responsiveness, performance and security. Compare shipped behaviour to this brief and record deviations. Update canonical docs in the same change.

Settings is a good candidate for the design-system pilot flow, because it uses most primitives (field, switch, select, badge, alert, progress, dialog, list). That is a recommendation, not a decision.

---

## 12. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative users, including mobile and at least one assistive-technology user. Suggested tasks: change profile visibility, set quiet hours, find and end another session, understand what a toggle does before pressing it.
- Contrast results for every rendered pair, in all themes.
- Keyboard and screen-reader pass notes.
- Responsive screenshots at 320px and representative wider screen sizes.
- Performance on a mid-range phone on a throttled network.

**Measures (baseline first, targets later)**
- Task success and time to find a setting.
- Revert and error rate on immediate-apply controls.
- Raw-value violations and detached instances in the template.
- Accessibility defects found per release.

**Retain, refine, restrict or remove** each element according to whether it helped the user understand or act. For example, if search adds no value for a short list, drop it.

**Acceptance for a page**
- Complete states (section 9.2), truthful feedback and server-side authorisation.
- Tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 13. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. Which settings exist (visibility, consent, access-log visibility, data export and deletion), since these change privacy and permissions.
2. Whether sessions live under Privacy or Security.
3. Billing scope and whether any plan or pricing model exists. Payment provider remains open.
4. Whether an organisation area (General, Members, Billing) exists at launch and for which roles.
5. Whether SSO or provider sign-in is configured.
6. Whether the candidate access log is exposed to members.

**Delegated UI/UX (document the choice)**
- Page title size within the scale, width tiers, row density, save-model mechanics, and tile or select choices.

**Risks**
- The palette is still under audit. Building against semantic roles reduces rework but cannot finalise colour.
- Muted text and boundary contrast is the most likely accessibility failure. Fix at the token level.
- The reference's polish can hide unclear consequences. Our row pattern requires helper text that states the effect.
- A settings area can become a catch-all. Keep each page to one decision family and watch Hick's Law.

**Unverified**
- The application stack, existing components, routes and tests. None of it has been inspected.
- Whether any of the proposed components or tokens already exist.

---

## 14. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`design-system.md`:** the Settings template, row and group patterns, surface mapping and token needs (sections 5, 6, 10).
- **`user-flows.md`:** page-by-page behaviour, states, save model and permissions (sections 7, 8, 9).
- **Notion Laws Audit Register:** an entry for the Settings pattern audit, with status and evidence.
- **`product.md`:** only the product decisions resolved from section 13.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
