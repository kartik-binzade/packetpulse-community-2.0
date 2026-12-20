# PacketPulse 2.0 — Admin Finances Layout Brief (reference-informed)

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Settings, Analytical Workspace and Testimonial Wall briefs. Shares the application shell, table and tile patterns, tokens and motion rules with them.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is not evidence that any token, component or screen exists in the application repository, which has not been inspected.

---

## 1. Purpose and boundaries

One reference screen was supplied: a **Transactions** screen (the same image was attached twice). It is a master-detail finance view: filter chips, a summary strip, a date-grouped transaction list, a breakdown by account, and a receipt detail panel with a status timeline, line items, totals and actions. It is used as **visual inspiration for layout and structure only**.

You also listed the screens and components needed for an **admin-only Finances area**:

- **Screens:** Invoices (status filters, selected invoice's lines and history, review and mark-paid actions), Transactions ledger (every transaction in one list, filter by type, user or status, open one to see its receipt), Profit and loss (net sales, margin, costs, profit with trends, month-by-month chart of revenue against costs).
- **Components:** Balance card, Transaction list, Budget bars, Invoice editor, Payment card, Recurring bills/income/expenses, Invoice list.

**Important scope note.** Only the Transactions screen was shown as an image. The Invoices, Profit and loss, Invoice editor and Recurring screens are **proposed here from your written descriptions**, by applying the same patterns. They are not read from a reference and should be reviewed as proposals.

**Taken from the reference**
- Master-detail composition: a wide list on the left, a narrower detail panel on the right.
- Filter rows of chips with counts, a "clear filters" control and an export action that states how many rows it exports.
- A three-figure summary strip with a scope label ("this view").
- Date-grouped list with a clear group heading, then rows with identity, memo, masked account, amount and status.
- A detail panel anatomy: counterparty, large amount, date and state sentence, a status timeline, key-value facts, line items, totals ladder, and two actions at the foot.
- A breakdown card with proportional bars per account.
- Proportions, rhythm, alignment, hierarchy and visual balance.

**Not taken**
- Any text, merchant, amount, date, product concept or data.
- Brand logos of merchants and card networks (Uber, Apple, Target, Delta, Visa and so on).
- Any colour value, the dark-only presentation, the saturated blue selection fill, or exact pixel measurements.
- The currency, sales-tax model and "money out" framing, which are not ours.

**Design language rule.** No new design language. Every visual decision resolves to our semantic tokens, components and audited palette. Palette and identity are reopened under the Laws audit, so this brief names *roles*, never hex values.

---

## 2. Design brief (per the Design System guide's artifact brief)

1. **User and context.** An authorised administrator (finance or operations) reconciling money, checking a payment, reviewing an invoice, or reading the financial health of the platform. Careful and deliberate, usually at a desk, occasionally checking something quickly on mobile.
2. **Primary task.** Find a transaction or invoice, understand exactly what happened and why, and act on it correctly, with a record of who did what.
3. **Psychological need.** Certainty (are these numbers right and current), control (what can I do and can I undo it), accountability (this will be audited) and low error risk.
4. **Functional meaning of each prominent element.**
   - Status chips with counts show the shape of the ledger and let the admin narrow it in one step.
   - The summary strip states totals for exactly the current view, so the admin never confuses scope.
   - Date group headings let the admin scan by time.
   - The list row is the unit of scanning: who, what, how, how much, what state.
   - The detail panel is the unit of understanding: evidence, line items, totals and history.
   - Foot actions are the unit of acting.
5. **Hierarchy.** Page title, then summary figures, then the selected record's amount, then row amounts, then labels. Exactly one primary action per record state. Destructive or irreversible actions are visually separate and confirmed.
6. **Interaction and state behaviour.** See section 9, including failure and recovery.
7. **Motion.** Minimal: selection change, panel update, filter application, export progress. Reduced-motion users get instant changes.
8. **Validation plan.** Section 12. Keep, refine, restrict or remove based on observed task success, error rates and accessibility evidence.

---

## 3. Analysis of the reference

### 3.1 Page composition
- **Header block.** Title and one muted summary line (scope, date range, accounts). Top right: a quiet "clear filters" link and one export button whose label includes the count ("Export 5").
- **Filter band.** Three groups of rounded chips in one row: status (all, pending, posted, declined), direction (in, out) and account or method. Every chip carries a count. The active chip is outlined and tinted.
- **Two columns.** About two-thirds for the list stack, about one-third for the detail panel. Both are rounded cards on the same canvas, separated by a modest gutter.
- **Left stack.** Summary strip card, then the transaction list card, then a breakdown card. Heights differ; the list card scrolls internally.
- **Right panel.** One tall card that follows the selected row.

### 3.2 Summary strip
- Three figures side by side: in, out, net. Each is label, large value, then a scope line ("all pending", "this view").
- The strip is one card with generous padding and no dividers. Values are the strongest type on the page apart from the detail amount.

### 3.3 Transaction list
- **Group headings** with a relative day plus an absolute date.
- **Row anatomy.** Left: rounded icon tile, then counterparty in medium weight over a muted memo line that includes the masked account. Right: signed amount aligned to one right edge, with a status badge beneath it.
- **Row rhythm.** Consistent height, generous vertical padding, no dividers between rows. Separation is by space.
- **Selected row.** A filled, rounded highlight spanning the row. The detail panel shows that row.
- **Internal scroll** with arrow buttons at the ends of a custom scrollbar.

### 3.3b Status
- A small badge with a clock icon and the word "Pending", coloured as a warning. The icon and text carry the meaning. This is already close to our rule.

### 3.4 Detail panel (receipt)
- **Header.** Icon tile plus counterparty name.
- **Amount block.** Label, very large amount (with the minor units visually lighter), then one sentence with date, time and state.
- **Timeline.** Three steps on a line with filled, current and empty markers; labels below; completed steps show a date, upcoming steps show "Expected" dates.
- **Key-value rows.** Receipt number and payment method, label left and value right.
- **Line items.** Name with quantity on the left, amount on the right.
- **Totals ladder.** Subtotal, shipping, tax, then a bold total. The total equals the headline amount.
- **Actions.** Two equal-width secondary buttons at the foot.

### 3.5 Breakdown card
- A heading and a total on the right, then a two-by-two grid of rows: icon, label with count, amount, and a thin proportional bar beneath.
- The bars show **share of the total**, not progress against a limit.

### 3.6 Visual character
- Calm dark surfaces, soft large radius, thin borders, almost no shadow.
- Colour is used for status and for the selection fill. Merchant logos are the most colourful elements on the page.
- Numerals lead: large, clean, aligned. Labels stay quiet.
- Density is moderate. Space, not lines, separates rows.

---

## 4. Where the reference conflicts with our Laws (do not copy these)

| Reference trait | Why it is a problem for us | Our approach |
|---|---|---|
| Merchant and card-network logos | Trademarks, licensing and brand-guideline obligations. Not ours to use freely. | Neutral icon tile with a generic glyph or initials. Card brand as text plus a generic card icon unless the owner licenses marks. |
| Brand-colour selection fill (saturated blue) | Off-palette surface that bypasses semantic roles | Selected-state role with a paired on-colour, plus a non-colour cue (marker or `aria-current`). |
| Very small muted text (memo, scope lines, timeline dates) | WCAG 2.2 AA needs 4.5:1. Consequence-bearing text must remain readable across responsive layouts and applicable text-resizing settings. | Memo and scope lines use body.sm. Caption only for non-essential meta. Measure each pair per theme. |
| Dark theme only | Laws require light and dark parity from day one | Design both together. In light mode, borders do more of the separating. |
| Lighter minor units in the large amount | Lower contrast on part of a number can be misread | The lighter part still meets 4.5:1. The amount is announced as one value. |
| Custom scrollbar arrows and a list that scrolls inside a card | Nested scroll traps keyboard and touch users and create small-screen friction | Native scrolling. Prefer page scroll with a sticky summary. If an inner scroll region is kept, it is focusable, labelled and absent on mobile. |
| Counts on chips with no explanation | A count that ignores other active filters misleads | Counts follow a documented rule (reflect the other active filters) and update with them. |
| Timeline marks done and not done by circle fill | Colour and shape alone | Ordered list with state text for each step ("completed", "current", "expected"). |
| "Expected" dates mixed with real ones | An expectation can read as a fact | Expected and actual are labelled differently, and only evidence-backed steps are marked completed. |
| "Pending until it ships" and receipt as proof | We may not claim a payment state without a real record | States come only from verified payment events (section 9.1). |
| Export count in the label with no controls | Data egress of personal and financial data | Admin-only, permissioned, audited and rate-limited, with sanitised output (section 9.4). |
| US dollars, US sales tax, merchant-style amounts | Currency, tax regime and number formatting are not decided | Locale-aware formatting from a single source. Currency and tax are owner decisions (section 13). |
| Pixel-level specifics | We treat inspiration as non-template | Proportions only. Final sizes come from our tokens. |

---

## 5. Mapping to our design system

### 5.1 Where it sits
This is an **Analytical Workspace** area inside the shared application shell, role-gated to administrators. It reuses the Analytical template (page header, filter band, summary strip, table or list card) and adds a **master-detail** region. Finance is a trust-critical area: Editorial calm for spacing, Analytical density for lists. Record the master-detail addition as an extension to the Analytical template in the audit.

### 5.2 Layout regions (Finances template)
1. **Application shell.** Shared navigation, top bar, main region. A "Finances" group appears only for permitted roles.
2. **Page header.** Title, one-line scope summary with data freshness, "clear filters" and the single export or primary action.
3. **Filter band.** Grouped chips: status, type or direction, user or account.
4. **Master region.** Summary strip, then the list or table card, then optional breakdown cards.
5. **Detail region.** A panel for the selected record. At narrow widths it is a full-screen child route.
6. **Footer actions** inside the detail panel, with irreversible actions separated.

### 5.3 Surface hierarchy (semantic roles, not colours)
| Layer | Semantic role to use |
|---|---|
| Navigation column | The canvas role |
| Main region | A distinct surface step from the navigation |
| Summary strip, list card, breakdown card, detail panel | Raised surface role with the default border role |
| Icon tile | Sunken or secondary surface role with its paired "on" role |
| Selected row | The selected-state role with a paired on-colour, plus a non-colour cue |
| Status badges | Feedback roles (warning, success, danger, info, neutral) with icon and text |
| Totals ladder final line | The same surface, distinguished by weight and a divider, not by a new colour |

Rules:
- Every surface has its paired "on" text role, tested before use.
- Dark mode elevation uses lighter surface steps. Light mode uses borders.
- Module accent colours do not recolour finance surfaces.
- Money-in and money-out are **never** told apart by colour alone. A sign and a text label carry the meaning.
- Chart colours come from the dedicated data-visualisation token set defined in the Analytical brief.

### 5.4 Spacing (4px base, semantic intent)
Approximate proportions from a scaled screenshot. Express as intents, not pixels.

| Relationship | Intent | Guide from the 4px scale |
|---|---|---|
| Main region padding | layout | 24 to 32 |
| Title to summary line | stack, small | 4 to 8 |
| Header block to filter band | layout | 16 to 24 |
| Gap between chip groups | inline, large | 16 to 24 |
| Gap between chips | inline, small | 8 |
| Gap between cards, both columns | stack and inline, medium | 12 to 16 |
| Card inner padding | inset | 20 to 24 |
| Group heading to first row | stack, small | 8 to 12 |
| List row height | component token | Comfortable about 64 to 72, compact about 48 to 56 |
| Row inner padding | inset | 12 to 16 |
| Detail panel section gaps | stack, large | 24 to 32 |
| Key-value row gap | stack, small | 8 to 12 |
| Master to detail ratio | layout token | About two to one, collapsing to one column at narrow widths |

Row height, panel width and master-detail ratio are **layout and component tokens**. Density is a token mode (comfortable and compact), not a second component.

### 5.5 Typography
- Fixed, predictable sizes in rem, checked for responsive reflow at 320px and applicable WCAG text-resizing behavior; no separate full-page browser-zoom checkpoint.
- Page title: page-title step. As with the other briefs, a smaller step than heading.xl may suit a dense app area. Delegated decision, record it.
- **Money values** use a tabular numeral style, right-aligned in lists. The detail amount uses the largest metric step. If our scale has no metric or display step, record it as a token gap in the audit rather than inventing a size in a screen.
- Labels: body.sm, medium weight. Memo and meta lines: body.sm. Group headings: heading.sm.
- Negative amounts use a true minus sign and a consistent format. Amounts are formatted by locale, from one source, so the same value always reads the same.
- Check Indic script line height and 30 to 40 percent text expansion. Long counterparty names truncate with the full value available on focus and in the detail panel.

### 5.6 Shape, elevation, icons
- Two radius tokens cover the template: one for cards and panels, one for chips, badges and buttons. Selected-row highlight uses the control radius.
- One border thickness. Hairline dividers inside the detail panel where a ladder needs one.
- One icon set. Icon tiles are decorative when a name is adjacent. Payment-method icons are generic.
- Focus ring: the focus role, at least 3:1 and 2px, never clipped by card overflow or hidden by a sticky header.

### 5.7 Motion
- Allowed: selection change, panel content swap, chip press, export progress, skeleton to content.
- Durations and easing from motion tokens. Everything interruptible. Reduced motion means instant change or a simple fade.
- No count-up animation on money. Numbers appear as their final value.

---

## 6. Component plan

Audit the application repository first. Nothing below is claimed to exist. The Laws' 3+ occurrence signal applies: the list row, amount cell, status badge, summary figure and key-value row repeat across every finance screen, so extraction is justified if the audit confirms real use.

| Need (from your list) | Source | Notes |
|---|---|---|
| **Balance card** | Metric tile from the Analytical brief | Label, amount, scope line, "as of" time and source. States what the balance is (see section 9.1). |
| Summary strip | Metric strip from the Analytical brief | Three figures with scope labels. Stacks on narrow widths. |
| **Transaction list** | New pattern from List, Avatar tile, Badge, Text | Slots, not boolean props. Date group headings are real headings. Rows are links to a detail route. |
| **Invoice list** | Same list or the Data table from the Analytical brief | Table view for dense work, list view for scanning, with a view toggle. |
| Filter chips with counts | Headless toggle group | Grouped and labelled. Counts follow a documented rule. |
| Selected detail panel | New master-detail layout pattern | Route-backed. Full-screen child on narrow widths. |
| **Payment card** (display) | Compose from Card, Text, Icon | Masked digits, brand name as text, expiry where shown. Display only. |
| **Budget bars** | ProgressBar | Two variants kept distinct: share-of-total and spend-versus-limit. Text value always shown. |
| **Recurring bills/income/expenses** | List plus status badges | Schedule, next date, amount, frequency, status. |
| **Invoice editor** | Form pattern with an editable line-items region | The one place with row-level editing. Section 7.4. |
| Status timeline | Ordered list pattern | State text per step. Expected versus actual labelled differently. |
| Key-value rows, totals ladder | Compose from Text and List | Label left, value right. The total reconciles with the line items. |
| Chart (revenue versus costs) | Chart library decision from the audit | Data-visualisation tokens, text equivalent and table equivalent. |
| Export action | Existing Button plus status pattern | Asynchronous states, count in the label. |
| Dialogs (mark paid, void, export) | Headless layer | Names the object and amount. Focus managed. |
| Empty, error, loading states | Existing state patterns | Section 9.3. |

Flowbite may supply table, badge, progress, stepper and tabs starting points. It is not the design authority. Audit accessibility, licence, version and CSP, then adapt to semantic tokens.

UX laws to record per component (1 to 3 each): transaction list (Chunking, Proximity, Cognitive Load), summary strip (Serial Position, Selective Attention), detail panel (Common Region, Progressive Disclosure), status timeline (Goal-Gradient, Zeigarnik Effect), mark-paid and void dialogs (Peak-End, Cognitive Bias), filters (Hick's Law, Doherty Threshold).

---

## 7. Screen-by-screen blueprints

Which of these screens exist, for which roles, and whether any commerce exists at all, are owner decisions. Screens 7.2 to 7.6 are **proposed from your descriptions**, not from an image.

### 7.1 Transactions ledger (from the reference)
- **Structure.** Header with scope summary, filter band (status, type, user or account), summary strip, date-grouped list with a view toggle to a table, optional breakdown card, and a detail panel.
- **Your filters.** Type (for example payment, refund, payout, adjustment), user (or organisation) and status. Each is a labelled chip group or a menu when the list is long.
- **PacketPulse adaptation.**
  - Each row shows the counterparty as the platform knows them, a short memo, the masked payment method and the amount.
  - Status comes from verified payment events only. A redirect back from the provider never marks a payment as complete.
  - The detail panel shows the receipt: identifiers, line items, taxes, total, payment method (masked), and a status history of recorded events.
  - Actions: download receipt, and where permitted, start a refund. Refunds are consequential and follow section 9.2.
- **Do not.** No candidate-paid placement fee anywhere (disabled pending legal review). No unmasked card data. No invented transactions or sample data in shared environments.

### 7.2 Invoices (proposed)
- **Structure.** Header, status filter chips (for example draft, issued, overdue, paid, void, with counts), invoice list on the left, selected invoice detail on the right showing lines and history.
- **Detail panel.** Header with invoice number and recipient, amount and a plain-language state sentence, a status timeline (draft, issued, paid, with dates only where recorded), key-value facts (due date, recipient, reference), line items, totals ladder, and a history list of recorded events.
- **Actions.** **Review** and **Mark as paid**, plus download. Both change money state and are consequential (section 9.2). Mark as paid requires a payment reference, the date it was received and a reason or note, and records who did it.
- **Do not.** No "paid" display without a recorded payment event or a reviewed manual entry. No editing of an issued invoice in place.

### 7.3 Profit and loss (proposed)
- **Structure.** Header with period selector and basis, a metric strip of net sales, margin, costs and profit with trends, then a month-by-month chart of revenue against costs, then a table equivalent.
- **PacketPulse adaptation.**
  - Every figure carries its definition, period, accounting basis (for example cash or accrual) and freshness. Definitions come from the finance owner, not from this brief.
  - Trends show the baseline compared against and an arrow plus text, never colour alone.
  - The chart uses distinguishable series that do not rely on colour alone (direct labels or patterns), a text summary and a data-table equivalent.
  - Costs that are estimates or allocations are labelled as such.
- **Do not.** No margin or profit shown without a documented formula. No projected figures presented as actuals.

### 7.4 Invoice editor (proposed)
- **Structure.** A form for recipient, dates, currency, references and notes; an editable line-items region; a totals summary; actions for save draft, preview and issue. At wide widths, the live preview or totals sit in the detail column.
- **Line items.** Description, quantity, unit amount, tax and line total. Rows can be added, removed and reordered. Line totals and the grand total are computed by the system, never typed by hand.
- **Behaviour.**
  - Drafts can be saved. Autosave, if used, shows a truthful status (saving, saved, failed) and never claims saved before confirmation.
  - Issuing is a deliberate, confirmed step that names the recipient and total. After issue, the invoice is not edited in place. Corrections use a credit note or a void with a reason. Invoice numbers are sequential and never reused.
  - Validation is inline with specific messages. Input is kept after errors.
  - Warn on unsaved changes. Recover after interruption.
- **Do not.** No hidden fees. The full payable amount including taxes is always visible before commitment.

### 7.5 Recurring bills, income and expenses (proposed)
- **Structure.** A list grouped by type (bills, income, expenses), each row with name, frequency, next date, amount and status (active, paused, ended). A timeline or calendar strip may show the next few due dates.
- **Behaviour.** Upcoming items are labelled **expected**, never actual. Pausing or ending a schedule is confirmed and recorded. Changes apply from a stated date, with the effect explained.

### 7.6 Balance and budget bars (components)
- **Balance card.** States exactly what is being measured, from which source, as of when. If it is not reconciled, say so. No balance is shown without a defined source.
- **Budget bars.** Only where a real budget or limit exists. Two variants stay distinct: **share of total** (as in the reference) and **spend versus limit**. Each bar has a text value ("2,000 of 5,000") and a text status near the limit.

### 7.7 Navigation contents
A **Finances** group visible only to authorised administrators, with Transactions, Invoices, Recurring and Profit and loss. Items appear by permission. Authorisation is enforced on the server for every read and every action.

---

## 8. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Large widths.** Master and detail side by side at roughly two to one. Chips on one row, wrapping to a second row if needed.
- **Medium widths.** Master and detail stack, or the detail becomes a slide-over that does not trap focus incorrectly. The summary strip stays three across if it fits, otherwise stacks.
- **Narrow (mobile).**
  - The list is the screen. Selecting a row opens the record as a **route-backed full-screen child** with a back control, matching the nested navigation model in the Settings brief. URL, history and scroll position are preserved. Do not stack modals.
  - Filters collapse into one "Filters (n)" button that opens a full-height sheet with the three groups, an apply button and a reset.
  - The summary strip becomes a stacked list of figures.
  - The export action moves to an overflow menu with its count in the label.
  - The two detail actions stay reachable. A sticky action bar must never cover a focused control.
- **Rows.** Use container queries. Long counterparty names truncate with the full text in the detail view. Touch targets 44px on mobile, never below 24px.
- **Tables.** Where a table view exists, it becomes stacked records on mobile, not horizontal scroll for text.
- **Invoice editor.** One column. Line items become stacked cards, each with labelled fields.
- **Charts.** Simplify at narrow widths and always offer the table equivalent. Do not make a chart the only route to the numbers.
- **Checks.** Responsive reflow at 320px, long names, large and small amounts, negative values and forced-colours mode. Additional script or RTL checks apply only if they enter the supported product-language scope.

---

## 9. Behaviour, states and truthful feedback

### 9.1 Money truthfulness (the most important section)
- **Payment state comes from verified provider events.** A browser redirect, a button press or an optimistic update never marks a payment as complete. If confirmation has not arrived, the interface says "awaiting confirmation" and says what is happening.
- **One source of truth.** Amounts, taxes and totals are computed on the server from stored line items. The interface never recalculates a total that could differ from the ledger.
- **Integrity of values.** Money is stored and transmitted in the smallest currency unit, and formatted for display from a single locale-aware source.
- **Every figure states its scope.** "This view", date range and filters are stated next to totals. Counts and totals always agree with the rows shown.
- **Freshness.** Show an "as of" time wherever data can be stale. Do not label anything live, real-time, reconciled, verified or paid without a real evidence record behind it.
- **Expected is not actual.** Upcoming dates and projected amounts are labelled expected, and styled and worded differently from recorded events.
- **Provider-neutral.** The layout does not assume a payment provider. Provider selection is an open product decision (PD-10).

### 9.2 Consequential actions (human-accountable)
These apply to mark as paid, refund, void, issue, write-off and any manual adjustment.
- The dialog names the object and amount ("Mark invoice INV-… as paid?") and states the consequence in one plain sentence.
- A reason or reference is required where our invariants require one. The action records who, when, what changed and why.
- Corrections are **new records** (a reversal, credit note or adjustment), never an edit or deletion of history.
- Separate permissions for viewing, preparing and approving. Whether high-value actions need a second approver is an owner decision.
- Confirmation uses neutral defaults. The safe option is the default focus. Undo is offered only where it is truly possible.
- Success is shown only after the backend confirms. Partial failures in bulk actions are listed per item.

### 9.3 States every finance screen must cover
Loading (skeleton with the final structure), empty (no transactions yet, with the reason and next step), filtered-empty (offer to clear filters), validation error, server or network error with retry per card so one failure does not blank the page, partial data, stale data, offline, session expiry, permission denied (show restricted and explain why), unavailable feature, rate limited, conflict (record changed elsewhere), very long content, very large datasets, export in progress, export failed, interruption recovery and destructive confirmation.

### 9.4 Export and data egress
- Admin-only, permission-checked on the server, and audited (who exported what, when, with which filters).
- The label states the number of rows that will be exported. The file reflects the filters shown.
- Exports contain only fields the admin is permitted to see. Personal and card data stay masked.
- Cells that could be interpreted as spreadsheet formulas are neutralised on export.
- Large exports run asynchronously with visible states and a notification when ready. Rate limits apply.
- Retention and legal-hold rules apply to anything produced.

### 9.5 Content rules
Labels name the thing. Statuses are plain words with an icon. Errors say what happened, why and how to fix it, without blame. Verbs on buttons. Terms come from the product glossary, including a single agreed set of words for transaction, payment, invoice, refund and adjustment.

---

## 10. Accessibility requirements

- **Landmarks and headings.** Navigation, banner and main landmarks, a skip link, one h1 per page, h2 per card, and real headings for date groups. Navigation group labels are real headings or labelled groups.
- **Filter chips.** Each group is labelled. Chips are toggle buttons with a pressed state or radio-group semantics, depending on single or multiple selection. Counts are part of the accessible name. Applied filters and the result count are announced politely.
- **Transaction list.** List semantics with each row as one link. The accessible name includes counterparty, amount with sign, status and date. The selected row is marked as the current item and not by colour alone. No nested interactive controls inside a row link.
- **Amounts.** Announced as a single value, including sign and currency. A visually lighter minor-unit portion does not break the announcement. Negative and positive are conveyed in text.
- **Status badges.** Icon plus text.
- **Timeline.** An ordered list with explicit state text for each step, with expected dates marked as expected.
- **Key-value rows and totals.** A description-list or table structure so each value is tied to its label. The total is identifiable as the total.
- **Charts and bars.** Text summary, labelled series and values, a data-table equivalent, no information in hover-only tooltips. Bars have progress or meter semantics and a text value.
- **Master-detail.** Selecting a row moves focus to the detail heading on narrow widths, and returns focus to the originating row on back. On wide widths, focus stays on the row, and the detail panel is a labelled region that updates politely.
- **Scrolling.** Native scrolling. Any scroll region is focusable and labelled. Sticky headers and bars never obscure a focused control.
- **Dialogs.** Focus moves in, returns to the trigger, Escape closes, and the dialog names the object acted on.
- **Export.** Progress and completion are announced in a live region.
- **Invoice editor.** Every field has a visible label with helper and error text associated. Line-item rows have row-level names ("Line 2: description"). Add and remove controls name the row. Computed totals are announced when they change, at a sensible threshold.
- **Contrast.** Measure every text, boundary and chart pair in light, dark and forced-colours modes, including the lighter minor-unit text and muted memo lines.
- **Motion.** Reduced-motion alternatives for every transition.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing and forced-colours review, including a full task through list, detail and one action. Record environments and known issues. No conformance claim without evidence.

---

## 11. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys. It shares Phase 1 and 2 work with the Settings and Analytical briefs.

1. **Audit (Phase 1).** Inventory the existing shell, any billing, order or payment code, data models for money, role and permission handling, audit logging, export features, tokens and chart usage. For each need in section 6, record adopt, extend or reject with evidence. Confirm whether any commerce exists to display.
2. **Decisions before design depth.** Resolve the owner decisions in section 13, especially whether any commerce exists, the currency and tax model, and the provider. Do not build screens that imply a payment model that has not been approved.
3. **Foundations (Phase 2).** Confirm the token source and fill gaps, never raw values in screens:
   - layout tokens: master-detail ratio, detail panel width, filter band spacing
   - list tokens: row height per density, group heading spacing, selected and hover roles
   - type: money value step, tabular numerals, negative-amount style
   - data-visualisation set from the Analytical brief, validated for the revenue-versus-costs chart
   - a single locale-aware money formatter and a single date and time-zone policy as shared foundations
4. **Patterns.** Define the Finances template, master-detail pattern, transaction row, summary strip, timeline, key-value and totals ladder, budget bars and the invoice line-items editor, and document each to the Laws' component standard: purpose, anatomy, states, accessibility, API, owner and status.
5. **Pilot with one screen.** Suggested pilot: the **Transactions ledger, read-only**. It exercises the list, chips, summary, detail panel and permissions without any money-moving action, so risk is lowest. This is a suggestion; the pilot choice is for the owner.
6. **Add consequential actions** (mark paid, refund, void, issue) only after the dialog, record-keeping and approval patterns are approved and tested.
7. **Roll out** Invoices, Recurring, Profit and loss and the editor on the same template, adapting content per section 7.
8. **Quality and as-built review (Phase 4).** Test function, accessibility, responsiveness, performance with realistic row counts and security (server-side authorisation, audit logging, export controls). Compare shipped behaviour to this brief, record deviations and update canonical docs in the same change.

---

## 12. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative admins, including mobile and at least one assistive-technology user. Suggested tasks: find a specific payment using filters, explain exactly what state it is in and why, open an invoice and find its history, perform a mark-paid action correctly with its required record, export a filtered set and confirm what it contains.
- Contrast results for every rendered pair, in all themes.
- Keyboard and screen-reader notes for the list, detail panel, dialogs, chart and editor.
- Responsive screenshots at 320px and representative wider screen sizes.
- Performance with realistic and worst-case row counts on a mid-range phone and a throttled network.
- Reconciliation checks: displayed totals against ledger totals for a sample of views.

**Measures (baseline first, targets later)**
- Task success and time to find or act on a record.
- Error and reversal rate on consequential actions.
- Mismatches between displayed and ledger totals (target none).
- Raw-value violations and detached instances in the template.
- Accessibility defects per release.

**Retain, refine, restrict or remove** each element according to whether it helped admins understand or act. For example, drop the breakdown card or the net figure if nobody uses it, or the table view if the list serves every task.

**Acceptance for a screen**
- Complete states (section 9.3), truthful money and status labelling (9.1), and server-side authorisation.
- Consequential actions follow section 9.2, with an audit record.
- Tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 13. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. Whether any commerce, invoicing or payment flow exists at launch, and for which counterparties (for example employers, recruiters, learners).
2. Payment provider (PD-10). The layout stays provider-neutral until decided.
3. Currency, tax regime and number and date formatting, including how tax is itemised.
4. Which finance statements exist (profit and loss, budgets, recurring items) and who defines each metric, including accounting basis.
5. Which roles may view, prepare, approve, refund, void, mark paid and export, and whether high-value actions need a second approver.
6. Whether manual "mark as paid" is allowed at all, and what evidence it requires.
7. Retention, legal-hold and export rules for financial records.
8. Whether card-network marks are licensed for display, or generic icons are used.
9. How refunds, disputes and chargebacks are handled and shown.
10. The candidate-paid placement fee remains **disabled pending legal review** and must not appear.

**Delegated UI/UX (document the choice)**
- Page title size within the scale, master-detail ratio, list density default, chip grouping, view toggle, filter sheet mechanics, mobile record layout and chart type.

**Risks**
- A confident-looking number that is wrong or stale is worse than no number. Scope, source and freshness labels are mandatory.
- Marking a payment as complete from an optimistic or redirect signal.
- Data egress through export, including formula injection and over-broad fields.
- Currency and tax assumptions copied from the reference.
- Brand marks used without permission.
- Nested scroll regions and tiny muted text failing accessibility.
- The palette is still under audit. Semantic roles reduce rework but cannot finalise colour, and the chart palette depends on the result.

**Unverified**
- The application stack, any existing billing or ledger code, data models, permissions model, audit logging and tests. None has been inspected.
- Whether any commerce exists for these screens to display.
- Proportions are approximate, taken from a cropped, scaled screenshot.

---

## 14. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`design-system.md`:** the Finances template, master-detail pattern, transaction row, summary strip, timeline, totals ladder, budget bars, money type and layout tokens (sections 5, 6, 10).
- **`user-flows.md`:** screen behaviour, consequential actions, states, export and permissions (sections 7, 8, 9).
- **Notion Laws Audit Register:** an entry for the Finances pattern audit, with status and evidence.
- **`product.md`:** only the product decisions resolved from section 13.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
