# PacketPulse 2.0 — Component and Screen Evaluation Register

**Owner:** Product Owner / Design System stewardship
**Status:** Candidate register for the audit. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Settings, Analytical Workspace, Testimonial Wall and Admin Finances briefs.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This register is not evidence that any component, token or screen exists in the application repository, which has not been inspected.

---

## 1. Purpose and how to use this register

You listed roughly 100 components and screens you would like in the project, and asked that the audit decide **where each is used and which roles may see it**. This register is the working list for that decision.

It does three things:
1. **Cleans the list.** Merges duplicates and flags names that need a one-line definition (section 7).
2. **Gives every item a first hypothesis** in six columns: candidate PacketPulse use, proposed roles, priority tier, key risk flags, and likely source. These are starting points, not decisions.
3. **Defines the evaluation method** so each item ends the audit with an evidence-backed outcome: adopt, extend, build, defer or reject.

Wishing for a component does not make it a requirement. The Laws say a new component is justified by audited, repeated use. So every item below is a **candidate** until the audit shows a real need.

---

## 2. Boundaries and honesty notes

- **The application repository has not been inspected.** "Likely source" means a hypothesis (existing component, library, headless layer, or new pattern). Confirm it in the audit.
- **The docs repo could not be attached in this session**, so the role vocabulary in section 3 is a **working vocabulary** drawn from earlier briefs. Reconcile it with the role model in `product.md` before relying on it.
- **Roles here are proposals.** Hiding a component in the interface is never security. Every read and every action is authorised on the server.
- **Palette and identity are reopened.** Everything refers to semantic roles, never hex values.
- **Nothing here is a verified, live, saved or paid claim.** Components that display such states must be backed by real evidence records.

---

## 3. Working role vocabulary

| Code | Role | Notes |
|---|---|---|
| V | Visitor | Signed out. Public pages only. |
| M | Member | Signed-in learner or community member. Profiles private by default. |
| R | Recruiter or employer user | Sees only what each member's visibility settings allow. |
| O | Organisation owner or admin | Manages an employer organisation. |
| Md | Community moderator | Reviews reports and content. Human-accountable decisions. |
| A | Platform admin | Includes finance and operations. Admin-only areas such as Finances. |

"All" means every role that sees the relevant form or page. A dash means no role is proposed.

---

## 4. Evaluation method

### 4.1 Questions asked of every item during the audit
1. **Need.** Which user task and which screen need it? Is there a real journey, not just a nice effect?
2. **Existence.** Does something equivalent already exist in the repository? Is it used in three or more places (the Laws' signal for extraction)?
3. **Roles.** Which roles may see it, and which may act through it? Is the permission enforced on the server?
4. **Data.** What data does it display, and is each value backed by an evidence record? What does it disclose, and to whom?
5. **States.** Loading, empty, error, offline, permission denied, long content, conflict, and interruption recovery.
6. **Accessibility.** Keyboard, screen reader, responsive reflow at 320 CSS pixels, applicable WCAG text-resizing behavior, contrast in light, dark and forced colours, reduced motion, and no reliance on colour alone or on hover alone. No separate full-page browser-zoom checkpoint.
7. **Tokens.** Does it resolve to semantic tokens with no raw values? Which tokens are missing?
8. **Source.** Adopt an existing component, wrap a library or headless primitive, or build new. If a library such as Flowbite is a candidate: licence, version, accessibility, CSP and bundle cost.
9. **Responsive behaviour.** How does it behave mobile-first and under container queries?
10. **Risk.** Privacy, security, legal, performance, maintenance.

### 4.2 Outcomes
- **Adopt.** An existing component already fits.
- **Extend.** An existing component needs a variant or slot.
- **Build.** A new pattern, composed from primitives where possible.
- **Defer.** A real need, but later.
- **Reject.** No audited need, or it conflicts with the Laws.

### 4.3 Tiers (first hypothesis)
- **T0 Foundation.** Needed by nearly every journey. Build first, against semantic tokens.
- **T1 Core journey.** Needed by a named journey such as onboarding, profile, learning, verification or community.
- **T2 Admin and operations.** Role-gated screens for admins, moderators and finance.
- **T3 Restrict or reconsider.** Decorative, motion-heavy, privacy-sensitive or high-risk. Needs a clear case and owner approval before any build.

---

## 5. Cross-cutting rules that apply to every item

1. **Evidence before claims.** No verified, secure, live, saved, paid or approved state without a real record behind it.
2. **Colour is never the only signal.** Status uses icon plus text. Charts use labels, patterns or direct values.
3. **No hover-only information.** Hover is an enhancement. Touch and keyboard get the same content.
4. **Motion is optional and interruptible.** Anything that moves on its own for more than five seconds can be paused, stopped or hidden. Reduced-motion users get a static, fully readable version. No information is carried by animation alone.
5. **Privacy by default.** Anything that shows a person (avatar, name, activity, reactions, documents) respects that person's visibility settings for the viewing role.
6. **Human accountability for consequential decisions.** Hiring, verification, money and privileged access show who decided, when and why, and offer a recovery route.
7. **Truthful feedback.** Success appears only after the backend confirms. Failures revert and explain.
8. **Mobile-first and reflow.** 320px responsive reflow and long-content behavior. Additional text/script/RTL cases apply only if they enter the supported product-language scope.
9. **Tokens only.** Missing tokens are added to the canonical source and not invented in screens.
10. **Do not hand-roll hard behaviour.** Menus, popovers, dialogs, selects, date pickers, comboboxes and tabs use a proven headless layer.
11. **The candidate-paid placement fee must not appear anywhere.** It is disabled pending legal review.
12. **Document each component to the Laws' standard.** Purpose, anatomy, states, accessibility, API, owner and status, with the one to three UX laws that informed it.

---

## 6. The register

Column key: **Use** = candidate PacketPulse use. **Roles** = proposed (section 3). **Tier** = section 4.3. **Flags** = what the audit must check. **Source** = likely, to confirm.

### 6.1 Buttons

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Button: primary, secondary, outline, ghost, destructive | The action hierarchy on every screen. One primary action per view. | All | T0 | Loading, disabled-with-explanation, focus ring, target size 24px minimum and 44px on mobile, verbs as labels, destructive pairs with a confirmation. | Existing or library, wrapped to tokens |
| Button, "and more" (proposed additions) | Link button, toggle button, split button, loading and success-after-confirmation states. Add only what the audit shows is used three or more times. | All | T0 | Do not add variants without a repeated need. | Extend |
| Icon button | Compact actions such as close, copy, more, collapse. | All | T0 | Always has an accessible name that includes the object ("Copy Audience URI"). | Existing or library |
| Morph button | A button that changes shape or label between states (for example idle, working, done). | A candidate for M and A actions with visible progress. | T3 | Animation must not be the only feedback. "Done" shown only after confirmation. Reduced-motion version. Likely adds little over a loading state. Prefer rejecting unless a use is proven. | New |
| Hold to confirm (for payments) | Deliberate confirmation for irreversible money actions. | A only, if any money-moving action exists. | T3 | Press-and-hold is hard for many motor, tremor and switch-access users, and fails keyboard use unless an equivalent exists. It is not a substitute for a named, itemised confirmation. Prefer a standard dialog showing the full payable amount including taxes. If kept, offer an accessible alternative and never rely on it alone. Needs owner decision. | New |

### 6.2 Inputs

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Input | Short text fields in forms and settings. | All | T0 | Visible label, associated helper and error, input kept after error, correct autocomplete hints. | Field wrapper |
| Textarea | Longer text such as an about section or a message. | All | T0 | Counter at thresholds only. Reminder not to share secrets or confidential data. | Field wrapper |
| Select | Single choice from a list. | All | T0 | Proven headless behaviour. Do not hand-roll. | Headless layer |
| Checkbox | Options, consent, bulk selection, selectable tiles. | All | T0 | No pre-ticked consent. Large target. One real checkbox per tile. | Existing or library |
| Search input | Global and in-list search. | All signed-in, V for public content | T0 | Visible field. Shortcut hint optional. Results announced. | Existing or headless |
| Password input | Sign-in and password change, if password sign-in exists. | V, M, R, O, Md, A | T1 | Show and hide control with a state. Allow paste and password managers. Strength guidance must be honest. Passkey or provider sign-in only if configured. | Field wrapper |
| Number input | Quantities, limits, thresholds. | All | T1 | Locale-aware formatting. Do not rely on spinner arrows. Tabular numerals. | Field wrapper |
| Phone input | Contact and notification channels, including a separate opt-in for messaging apps. | M, R, O | T1 | Country code, standard number format, verification before use, consent shown at the point of choice. | Headless plus validation |
| OTP input | Email, phone and two-step verification codes. | V, M, R, O, Md, A | T1 | One-time-code autofill, paste support, no auto-advance traps, rate limits and expiry shown, clear resend, accessible error messages. Appears twice in your list. | Field wrapper |
| Chip input | Skills, tags, interests, recipients. | M, R, O | T1 | Self-declared skills labelled as such and kept visibly separate from assessed and verified ones. Limits stated (for example 1 to 5 interests). Keyboard add and remove. | Headless layer |
| File upload | Avatar, documents, evidence, attachments. | M, R, O | T1 | Type, size and content-signature validation, scanning, private storage, no preview that discloses protected content, clear failure and retry. | Existing or new |
| Inline edit | Edit a single value in place (names, titles, notes). | M, R, O, A | T1 | Keyboard entry and exit, explicit save and cancel, truthful save status. Not for consequential or privacy-changing fields. | New pattern |
| Date picker | Dates and ranges: due dates, availability, filters, reports. | All | T1 | Typed entry as a first-class alternative, keyboard grid, time-zone clarity (IST default in policy docs), locale formats. A date of birth is private and never displayed to others. | Headless layer |
| Color picker | Theming, labels or tags, if customisation is ever offered. | A or O at most | T3 | Contrast risk. Users can pick inaccessible pairs. Palette is under audit, so free colour choice may conflict with the Laws. Likely reject or restrict to a curated set. | New or library |
| Card input | Collecting card details. | — | T3 | Collection is provider-hosted. Our interface must not capture card numbers. Use the provider's hosted fields and display only a masked payment card. Provider is an open decision (PD-10). | Provider-hosted |

### 6.3 Navigation

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Breadcrumb | Show location in deep hierarchies. | M, R, O, Md, A | T0 | Real navigation landmark, current page marked. Collapses on narrow widths. | Existing or compose |
| Tabs | Sibling views of one subject. | All | T0 | Route-backed, tab semantics, overflow behaviour on narrow widths. | Headless or library |
| Accordion | Progressive disclosure of grouped content. | All | T1 | Real buttons, expanded state exposed. Not for essential content. | Headless or library |
| Dropdown menu | Row actions, account menu, overflow. | All signed-in | T0 | Headless layer. Named per row ("Actions for Name"). Appears twice in your list. | Headless layer |
| Pagination | Long lists and tables. | All signed-in, V where public lists exist | T0 | Result count always shown. Decide pagination versus load-more versus virtualisation per screen. Appears twice in your list. | Existing or compose |
| Filter bar | Filter and sort lists and tables. | M, R, O, Md, A | T1 | Applied filters as removable chips, counts with a documented rule, URL-backed state, filter sheet on mobile. | Compose from chips and headless |
| Page header | Title, summary, primary action, trailing link. | All | T0 | One h1 per page. Summary states facts and freshness. | Compose |
| Bottom sheet | Mobile filters, menus, confirmations. | All on mobile | T1 | Focus managed, dismissible, no stacked modals, not the only route to content. For deep flows prefer a route-backed full-screen child. | Headless layer |

### 6.4 Overlays and feedback

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Popover | Rich, interactive overlay anchored to a control. | All signed-in | T0 | Focus handling, Escape closes, not clipped. | Headless layer |
| Tooltip | Short, non-essential hints for icons and truncated text. | All | T0 | Never the only place a critical fact appears. Keyboard focus shows it. Not on touch alone. | Headless layer |
| Hover card | Preview a person or object on hover. | M, R (permitted data only) | T3 | No hover on touch or keyboard. A profile preview can disclose private data. Must respect each member's visibility for the viewer. Restrict, or reject in favour of an explicit preview action. | Headless layer |
| Toast | Brief, non-critical confirmation. | All signed-in | T0 | Not the only channel for errors or for consequential outcomes. Live region, adequate duration, dismissible, persists on focus. | Existing or library |
| Toast stack | Several toasts at once. | All signed-in | T1 | Limit and order rules. Collapse duplicates. Never hide a failure that needs action. | Extend Toast |
| Alert banner | Persistent notices: scope, warnings, incidents. | All | T0 | Persistent, not a toast. Icon plus text. Dismissal rules. | Existing Alert |
| Badge | Status and labels (Verified, Pending, Self-declared, Current plan). | All | T0 | Icon plus text. "Verified" only with a real evidence and review record. Appears twice in your list. | Existing Badge |
| Status icon | A compact status marker beside text. | All | T0 | Always paired with text. Colour not alone. | Compose |
| Priority icon | Priority in issue and queue lists. | Md, A, O | T1 | Icon shape plus a text label. Define the scale first. | Compose |
| Date chip | Show a date, due date or relative time. | All | T1 | Absolute date available on focus or in text. Time zone stated. Overdue states use icon plus text. | Compose |
| Progress | Determinate and indeterminate progress. | All | T0 | Progressbar semantics, text value, never claim completion early. | Existing ProgressBar |
| Usage meter | Used and limit values (for example assessment attempts). | M, O, A | T1 | Only where a real limit exists. Text "2 of 3 used" plus a near-limit label. | Compose from Progress |
| Skeleton | Loading placeholders with the final structure. | All | T0 | Matches real layout to avoid shifts. No motion for reduced-motion users. Appears twice in your list. | Existing or compose |
| Empty state | Explain no data and offer a next step. | All | T0 | Distinguish first-use empty from filtered-empty. No sample data as a filler. Appears twice in your list. | Existing or compose |
| Upload queue | Track several uploads with per-file status. | M, R, O | T1 | Per-file states, cancel and retry, announced progress, no claim of success before the server confirms. | New pattern |
| Onboarding checklist | Guide first-use setup tasks. | V to M, O | T1 | No profile completeness percentage or "recruiter-ready" language. Tasks link to real work. Dismissible and resumable. | New pattern |
| Forecast alert | Warn that a limit or budget is projected to be reached. | A, O | T2 | A forecast is not a fact. Label as expected, state the model and basis, and show the actual value alongside. Needs a defined forecast owner. | Compose from Alert |
| Countdown timer | Time-limited assessments, expiring links or codes, events. | M, V for events | T1 | Time limits need accessible extension or warning. Announce at thresholds, not every second. Server time is authoritative. No manufactured urgency. | New pattern |
| Service status | Strip of health segments and a list with response times, in one to three columns. | A, O; V if a public status page is approved | T2 | Only real monitoring data. "Up" requires a measurement and an "as of" time. Colour not alone. Define what counts as a service. | New pattern |

### 6.5 Data display and charts

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Avatar | Identity in lists, headers and menus. | All | T0 | Initials fallback. Photo only where the member's visibility allows it for the viewer. | Existing Avatar |
| Card | Container for grouped content. | All | T0 | One raised surface role and one radius. Not every group needs a card. | Existing Card |
| Document card | Grid card or list row: status badge, title, excerpt, owner, last update, with fade-up and hover lift. | M, R (permitted), O, Md, A | T1 | Excerpts can disclose private content (for example resumes). Show only what the viewer may see. Motion is optional. Lift on hover is decorative and must not carry information. | Compose from Card |
| Activity feed | Chronological events. | M (own and community), O (org), Md, A (audit) | T1 | Privacy of subject and actor, noise control, grouping, "who and when" for audit events. | New pattern |
| Issue list | A list of reports, tasks or defects with status and priority. | Md, A, O | T1 | Needs a definition (section 7). Real list or table semantics. | Compose from List |
| Checkpoints | Milestones inside a path or a verification process. | M, Md, A | T1 | Needs a definition (section 7). Evidence-backed completion only. | New pattern |
| Roadmap timeline | A learning path (Learn, Practice, Prove, Verify) or a product roadmap. | M for learning paths, V if a public roadmap is approved, A | T1 | Expected versus actual dates labelled differently. No promised dates without an owner decision. | New pattern |
| Approval chain | Steps of a verification or review with who, when and why. | M (own status), R and O (their organisation), Md, A | T1 | Statuses reflect real evidence and a review record. Human-accountable decisions with a recovery or appeal route. | New pattern |
| Activity heatmap | Show activity density over time. | M (own), A | T3 | Gamification and pressure, colour-only encoding, privacy, and needs a text and table alternative. Reputation must stay separate from verified skills. Restrict to private self-view or reject. | Chart library |
| Threshold gauge | Value against a threshold. | A, O | T3 | Gauges are imprecise and hard to make accessible. A labelled meter usually serves better. Text value required. | Chart library |
| Radial bar | Share or progress in a ring. | A, O, M | T3 | Same concerns as the gauge. Prefer a bar. Text value required. | Chart library |

### 6.6 Finance (admin only)

See the Admin Finances brief for full detail. Whether any commerce exists is an owner decision, and the payment provider is open (PD-10).

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Balance card | Summary of a defined balance. | A | T2 | State exactly what the balance is, its source and "as of" time. | Metric tile |
| Transaction list | Date-grouped rows with amount and status. | A | T2 | Status from verified provider events only. Signed amounts, tabular numerals. | New pattern |
| Txn ledger and Transactions ledger | Every transaction in one list with a receipt detail. Listed twice. | A | T2 | Consolidate into one item. Export is admin-only, audited and sanitised. | New pattern |
| Budget bars | Spend versus limit, or share of total. | A, O | T2 | Two variants kept distinct. Text values. Only where a real budget exists. | Compose from Progress |
| Invoice editor | Create and edit invoices with line items. | A (O if employers issue or manage invoices) | T2 | System-computed totals, full payable amount visible, issued invoices corrected by credit note or void. | Form pattern |
| Invoice list and Invoices | List with status filters, lines and history, review and mark-paid actions. Listed twice. | A, O (own invoices) | T2 | Mark-paid is consequential. Needs evidence, reason and audit record. | List or table |
| Payment card | Display a masked payment method. | A, O, M (own) | T2 | Display only. Masked digits. Brand as text unless marks are licensed. | Compose |
| Receipt | Amount, status timeline, items, totals, with Track order and Download PDF. | M (own), O, A | T2 | Timeline steps completed only on recorded events. "Track order" applies only if physical fulfilment exists, which is not assumed. Totals reconcile with the ledger. | Compose |
| Recurring bills, income and expenses | Schedules with next date, amount and status. | A | T2 | Upcoming items labelled expected, not actual. | List plus badges |
| Profit and loss | Net sales, margin, costs and profit with trends and a revenue-versus-costs chart. | A | T2 | Every metric has a documented definition, period, basis and freshness. Chart has a table equivalent. | Metric strip plus chart |

### 6.7 Marketing and public pages

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| FAQ list | Questions that expand into answers. | V, M | T1 | Real buttons with expanded state. Arrow-key movement between questions is an enhancement. Answers must be truthful and maintained. | Accordion |
| Announcement pill | A small pill above a hero with a "New" tag, rotating its line. | V | T3 | Auto-rotating text needs a pause, stop or hide control. "New" must be true. Easing width changes are decorative. Likely a static pill is enough. | New |
| Steps card | A setup or "how it works" tour with owner chips, per-step detail and a live preview, Previous and Next. Tour mode auto-advances. | V, M, O | T1 | Auto-advance needs pause and manual control. Owner chips must reflect real responsibilities. A "live preview" must not imply live data. | New pattern |
| CTA banner | Closing call to action with a primary and a secondary button. A travelling light on the border. | V, M | T3 | The travelling light is decorative and needs a reduced-motion static version. One primary action. Palette under audit. | Compose from Card |
| Testimonial wall | Masonry quotes that drift and loop. | V | T3 | Real, consented quotes only. Pause and reduced-motion rules. See the Testimonial Wall brief. | New pattern |

### 6.8 Community

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Reaction bar | Lightweight reactions on posts and replies. | M, Md; V read-only | T1 | Abuse and pile-on risk, counts as signal rather than endorsement, reputation kept separate from verified skills, accessible names and counts, moderation hooks. Define the reaction set. | New pattern |

### 6.9 Admin operations

| Item | Use | Roles | Tier | Flags | Source |
|---|---|---|---|---|---|
| Contact record (admin only) | A contact list, the selected person's editable details, and a timeline of messages, emails and queries. | A, possibly Md or a support role | T2 | Heavy personal data. Needs a lawful basis, consent, retention rules, field-level access, an access log, and clear scope so it does not become a private dossier. Editing needs an audit record. Whether it exists at all is an owner decision. | New pattern |

---

## 7. Clarifications and consolidation needed

**Duplicates in your list (treated as one item each)**
- Badge, Pagination, Dropdown menu, Skeleton, Empty state and OTP input each appear twice.
- Txn Ledger and Transactions ledger are the same item.
- Invoice list and Invoices overlap.
- Toast and Toast stack are related and kept as two.

**Names that need a one-line definition before the audit can judge them**
1. **Checkpoints.** A learning milestone, a verification step, a timeline marker, or something else?
2. **Issue list.** Support tickets, moderation reports, defects, or practice-lab issues?
3. **Morph button.** What states does it morph between, and why is a normal loading state not enough?
4. **Priority icon.** Which scale, and in which lists?
5. **Reaction bar.** Which reactions, on which content, and for which roles?
6. **Contact record.** Contacts of whom (leads, members, employers) and who is permitted to see them?
7. **Service status.** Internal health for admins, or a public status page?
8. **Receipt and Track order.** Is there any physical fulfilment, or only digital purchases?
9. **Document card.** Which documents (resumes, certificates, evidence, learning materials, internal specs)?
10. **Activity heatmap.** For whom and for what decision? Learner self-view, or platform analytics?

---

## 8. Suggested order of work (aligned to delivery phases)

This is a suggestion for the owner, not a decision.

1. **Audit (Phase 1).** For each T0 and T1 item, record adopt, extend, build, defer or reject with evidence from the repository. Record role and data findings in the same pass.
2. **Foundations (Phase 2).** Confirm semantic tokens and fill gaps. Build or wrap the T0 set first: buttons, fields, select, checkbox, badge, status icon, alert, toast, skeleton, empty state, tooltip, popover, dropdown menu, tabs, breadcrumb, pagination, page header, avatar, card, progress.
3. **Pilot.** The Settings template is already proposed as a pilot because it exercises most T0 components. A read-only list screen would exercise table, filter and detail patterns.
4. **T1 by journey.** Group T1 items by journey (onboarding, profile and privacy, learning path and verification, community) and build with the journey, not in isolation.
5. **T2 role-gated areas.** Finances, contact records and service status only after the related owner decisions are made and server-side authorisation is confirmed.
6. **T3.** Revisit each only with a written case, accessibility alternative and owner approval. Default to reject or restrict.
7. **Quality and as-built review (Phase 4).** Compare shipped behaviour to the register and update canonical docs in the same change.

---

## 9. Owner decisions the register depends on

1. The role model and names, and which roles exist at launch (reconcile section 3 with `product.md`).
2. Whether any commerce, invoicing or payment flow exists, and the provider (PD-10).
3. Whether admin finance, contact records and service status are in scope at launch.
4. Whether any public roadmap, status page or testimonial content is published.
5. Whether any gamified or activity-density display (heatmaps, streaks, leaderboards) is allowed, and for whom.
6. What recruiters and organisation admins may see about a member, including photos, documents and activity.
7. The reaction set and moderation model for community features.
8. Whether decorative motion (morph button, travelling border light, rotating pill, drifting wall) ships at all, given pause and reduced-motion requirements.
9. Whether hold-to-confirm is ever used for payments, and what accessible alternative accompanies it.
10. Definitions for the ambiguous items in section 7.

---

## 10. Risks

- **A long wishlist can drive design by component rather than by journey.** Evaluate by user task first.
- **Decorative motion adds cost without evidence of value.** Each effect needs a justified purpose and a static fallback.
- **Privacy leaks through "convenient" components** such as hover cards, document excerpts, activity feeds and contact timelines.
- **Money components that look final before the model is decided** can imply payment behaviour that is not approved.
- **Role assumptions hardcoded into screens** instead of enforced on the server.
- **The palette is still under audit.** Semantic roles reduce rework but cannot finalise colour, and chart and status colours depend on the result.

**Unverified**
- The application stack, existing components, routes, tests and role model. None has been inspected.
- Whether any of these components already exist.

---

## 11. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After the audit:
- **Notion Laws Audit Register:** one entry per item or group, with outcome, evidence, roles and status.
- **`design-system.md`:** the approved component list, tiers and standards.
- **`user-flows.md`:** where each approved component appears, for which roles, and its states.
- **`product.md`:** only the product decisions resolved from section 9.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.

# PacketPulse 2.0 — Component and Screen Evaluation Register: Addendum 1

**Owner:** Product Owner / Design System stewardship
**Status:** Candidate items for the audit. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Extends:** the Component and Screen Evaluation Register. Sections 3 (role vocabulary), 4 (evaluation method) and 5 (cross-cutting rules) of that register apply here unchanged.
**Related briefs:** Analytical Workspace, Admin Finances, Settings, Technical Notes.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This addendum is not evidence that any component, token or screen exists in the application repository, which has not been inspected.

---

## 1. What this adds

Eight new items were listed with no references or descriptions:

1. Help and support page
2. Revenue page
3. Roles and permissions card
4. Members table
5. Canvas card
6. KPI strip (Total audience)
7. Bento
8. Invoices table

Because there are no images, each entry below is a **hypothesis from the name**. Where a name could mean several things, the entry says so, and section 4 lists the one-line definitions I need from you. Several items overlap with earlier briefs, so section 3 recommends how to consolidate them in the register instead of counting them twice.

**Boundaries.** The application repository has not been inspected. The docs repo could not be attached in this session, so the role codes (V, M, R, O, Md, A) are the working vocabulary from the register and need reconciling with `product.md`. Roles are proposals, and every read and action is authorised on the server. Palette and identity are reopened, so everything refers to semantic roles, never hex values.

---

## 2. Register entries

Column key: **Use** = candidate PacketPulse use (hypothesis). **Roles** = proposed. **Tier** = T0 foundation, T1 core journey, T2 admin and operations, T3 restrict or reconsider. **Flags** = what the audit must check. **Source / relates to** = likely source and the earlier brief it overlaps.

| Item | Use | Roles | Tier | Flags | Source / relates to |
|---|---|---|---|---|---|
| **Help and support page** | A help centre: search, topic categories, popular articles, FAQ, contact options, status of the person's own requests, and a link to service status. | V, M, R, O to use it. Md and A to manage content and handle requests. | T1 | Channels and response times stated only if real. No live-chat or SLA claim without one. Contact form privacy: warn that attachments and screenshots can contain personal data, never ask for passwords. Spam protection must be accessible (avoid CAPTCHAs that exclude people). A receipt reference is shown only after the request is actually recorded. Separate route for reporting security vulnerabilities and for reporting content. Product help is different from learning content. | Compose from Page header, Search input, Card, Accordion, Alert, form pattern, Upload queue. Articles reuse the Technical Notes reading template. Back office links to Contact record. |
| **Revenue page** | A finance view of money earned: totals over time, by source, refunds and net. | A | T2 | Exists only if commerce is approved. Every figure has a definition, period, basis and freshness. Net of refunds is stated. Recurring-revenue style metrics only if recurring revenue exists. Chart needs a table equivalent. Export is admin-only and audited. | Metric strip, chart, table. Overlaps Profit and loss, so treat as one Finances area (section 3). |