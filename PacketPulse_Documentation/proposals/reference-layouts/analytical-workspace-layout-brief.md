# PacketPulse 2.0 — Analytical Workspace Layout Brief (reference-informed)

**Owner:** Product Owner / Design System stewardship
**Status:** Proposal for review. Not approved, not implemented, not validated.
**Prepared:** 2026-12-01
**Companion to:** the Settings Layout Brief. The two share one app shell and one token set, so read them together.
**Authority:** Design System Laws (binding), Laws Audit Register, canonical specs in `docs/`. This brief is not evidence that any token, component or screen exists in the application repository, which has not been inspected.

---

## 1. Purpose and boundaries

Two reference screens were supplied. Both are dark, data-dense admin screens: a "Subscriptions" overview (metrics, a feature chart panel, a data table) and a "Users" overview (a bento grid of tiles, then a data table). They are **visual inspiration for layout and structure only**.

**Taken from the references**
- The shell: grouped side navigation, a slim top bar with breadcrumb and search, a pinned footer card in the navigation.
- The page rhythm: title with a one-line data summary, a tab strip, a row of metric tiles, one or two feature panels, then a table card.
- The table card anatomy: view tabs, a toolbar (search, filter, sort, view toggle), a header row, comfortable row height, avatar-led first column, status and plan cells.
- The bento composition: one large tile, one medium tile and two small stacked tiles on a shared grid.
- Proportions, rhythm, alignment, hierarchy and visual balance.

**Not taken**
- Any text, metric, data, product concept or feature set (revenue, churn, plans, regions, customers).
- Any colour value, the dark-only presentation, the photographic backdrop, or exact pixel measurements.
- The decorative data graphics (dotted globe, bubble clusters) and the pastel highlight tile as styled.
- Real people's photos and third-party company logos.

**Design language rule.** No new design language. Every visual decision resolves to our semantic tokens, our components and our audited palette. Palette and identity are reopened under the Laws audit, so this brief names *roles*, never hex values.

---

## 2. Design brief (per the Design System guide's artifact brief)

1. **User and context.** A recruiter, community moderator, admin or organisation owner reviewing many records and deciding what needs attention. Working at a desk most of the time, but must be able to triage on mobile.
2. **Primary task.** Understand the state of a set of records at a glance, find the ones that need action, and act on one or many with confidence.
3. **Psychological need.** Orientation (which area, which view), trust (is this number real and current), speed (few steps from signal to action) and low cognitive load (a lot of data, calmly arranged).
4. **Functional meaning of each prominent element.**
   - The side navigation shows the product areas and the current one.
   - The breadcrumb and title show where the user is in the hierarchy.
   - The one-line summary under the title gives the headline state without scrolling.
   - Tabs split the page into sibling views of the same subject.
   - Metric tiles answer "what changed" in one glance.
   - The feature panel explains one distribution or trend in depth.
   - The table is where the work happens: find, compare, select, act.
5. **Hierarchy.** Title, then metric values, then table content, then labels and helper text. Exactly one primary action per page, placed top right. Everything else is secondary or tertiary.
6. **Interaction and state behaviour.** See section 9.
7. **Motion.** Minimal: tab and view changes, row selection, filter popovers, count updates. Reduced-motion users get instant changes.
8. **Validation plan.** Section 12.

---

## 3. Analysis of the references

### 3.1 Application shell
- **Two-column frame.** A fixed-width navigation column at roughly a quarter of the visible width in the crops, and a main region that scrolls independently.
- **Navigation header.** Product mark on the left, collapse control on the right.
- **Grouped navigation.** Small muted uppercase group labels (core, workflows, workspace, finance, people) separate families of destinations. Items are icon plus text. The active item has a raised filled background, not a bold colour.
- **Count badges.** Some items carry a small count pill (inbox-like queues, large totals). Counts are secondary information.
- **Pinned footer.** A compact card at the bottom of navigation (a plan and seat usage card in one reference, a storage meter in the other). Settings is also pinned at the bottom in one reference.
- **Top bar.** A breadcrumb pill on the left and a search field on the right. Search is a visible field, not only an icon.

### 3.2 Page header
- **Large title.** Followed by one muted summary line made of several facts separated by dots, including a data-freshness hint ("synced 2 min ago").
- **Primary action** sits top right (one reference), aligned to the title baseline region.
- **Tab strip** below the header (one reference): underline style, with the active tab marked by text weight and an underline. A hairline spans the full width beneath.
- **Filter chips as a segmented group** (other reference): "All, Active, Invited" as a compact segmented control next to the search and filter buttons.

### 3.3 Metric strip and bento grid
- **Metric strip (Subscriptions).** Three metrics inside one bordered container, separated by vertical hairlines rather than three separate cards. Each has a label, a large value, a delta badge top right, a comparison line below, and a faint sparkline behind the value.
- **Bento grid (Users).** One large tile (about half the width, double height), one medium tile, and two small tiles stacked in the remaining column. The sizes encode importance. All tiles share one gutter and one radius.
- **Feature panel (Subscriptions).** A wide card with heading and subtitle on the left, a time-range segmented control top right, a hero number with a delta badge, a thin stacked proportion bar with four legend stats beneath, and a graphic on the right side.
- **Hierarchy inside tiles.** Small label, big number, small context line. This is the same three-step pattern in every tile.
- **Highlight tile.** One tile uses a light, saturated surface to pull the eye. Only one per view.

### 3.4 Table card
- **Card wrapper.** The table sits in a bordered card with its own toolbar row above the header row.
- **View tabs inside the card.** "All items" and "By plan" with an add-view control. These act as saved views.
- **Toolbar.** Search field, filter button, sort button. The other reference adds a table/cards view toggle and a text sort indicator.
- **Header row.** Muted labels, an add-column control, and column dividers. Header surface is a slight step from the body.
- **Rows.** Checkbox column, then an identity cell (avatar plus primary text plus secondary text), then categorical cells (plan as a coloured chip or square marker, status as dot plus text), then numeric cells (right-aligned, tabular), then a trend cell (an inline usage bar) and a recency cell.
- **Selection.** A selected row gets a filled background and a checked box.
- **Density.** Rows are comfortable, with a stable height. Secondary text sits under primary text in the identity cell instead of adding a column.

### 3.5 Visual character
- Calm dark surfaces with thin borders and a soft, consistent radius. Almost no shadow.
- Colour is used for categories and status inside data, and kept off chrome.
- Large numerals are the strongest visual element on the page. Everything else stays quiet so the numbers lead.
- Density is high but controlled by alignment: one left edge per column, one right edge for numbers, one gutter everywhere.

---

## 4. Where the references conflict with our Laws (do not copy these)

| Reference trait | Why it is a problem for us | Our approach |
|---|---|---|
| Status as a coloured dot, plan as a coloured square | Never rely on colour alone | Status uses icon plus text. Category uses a text chip. Colour supports, never carries. |
| Tiny secondary text and low-contrast muted labels on dark | WCAG 2.2 AA: 4.5:1 text, 3:1 UI boundaries. Consequence-bearing text must remain readable across responsive layouts and applicable text-resizing settings. | Table secondary text uses body.sm. Caption only for non-essential meta. Contrast measured per surface pair in each theme. |
| Dark theme only | Laws require light and dark parity from day one | Design both together. In light mode, borders and header fills do more separating. |
| Dotted globe and bubble clusters | Decorative, no text equivalent, hard to read precisely, heavy to render | Do not adopt. Use a stacked proportion bar with a text legend, or a plain bar chart, each with a data-table equivalent. |
| Delta badges coloured green or red | Colour-only meaning, and an unexplained delta can mislead | Arrow icon, sign and text, with the comparison basis stated ("vs previous month"). |
| Sparkline behind the value | Decorative texture can reduce contrast and has no text equivalent | Optional, off by default, decorative only, with the value and trend stated in text. |
| "Online now" pill and active-user bubbles | Presence is privacy-sensitive. Profiles are private by default. | Only if the owner approves presence and members have consented. Otherwise not shown. |
| Real photos and third-party logos in rows | Privacy and trademark. Photos may not be visible to the viewer. | Avatar with initials fallback. Photo only where the member's visibility setting allows it for this audience. No third-party logos. |
| Pastel highlight tile | Off-palette surface. Bypasses semantic roles. | Use an emphasis role from the audited palette, one per page, with a tested "on" colour. |
| Unexplained scores, ranks and "top users" | Our invariants forbid unsupported verified claims, and keep reputation separate from verified skills | Any ranking or score must state its basis and be approved. Default to neutral sorting. |
| Pixel-level specifics | We treat inspiration as non-template | Proportions only. Final sizes come from our tokens. |

---

## 5. Mapping to our design system

### 5.1 Where it sits
This is the **Analytical Workspace** family from our docs: operations, recruitment, administration and data review. It uses the same shell as Settings. The Settings brief already records Settings as a utility area; this one is the Analytical family proper. Editorial calm still applies to spacing and type. Density rises inside tables and tiles only.

### 5.2 Layout regions (Analytical template)
1. **Application shell.** Navigation column, top bar, main region. Shared with Settings and, in time, every authenticated area.
2. **Page header.** Breadcrumb in the top bar, title, one-line summary with freshness, optional primary action.
3. **View tabs.** Route-backed tabs for sibling views of the same subject.
4. **Overview band.** A metric strip, a bento grid, or a feature panel. Optional per page. One kind per page is the default.
5. **Table card.** Toolbar plus table, with a bulk-action bar that appears on selection.
6. **Footer region** of the table: pagination or load-more, plus result count.

### 5.3 Surface hierarchy (semantic roles, not colours)
| Layer | Semantic role to use |
|---|---|
| Navigation column | The canvas role |
| Main region | A distinct surface step from the navigation |
| Tiles, panels, table card | Raised surface role with the default border role |
| Table header row | Sunken or secondary surface role |
| Row hover | A subtle interactive-surface role |
| Selected row | The selected-state role with a paired on-colour, never colour alone (checked box plus fill) |
| Highlight tile | An emphasis role from the audited palette, one per page |
| Status chips | Feedback roles (success, warning, danger, info, neutral) with icon and text |

Rules:
- Every surface has its paired "on" text role, tested before use.
- Dark mode elevation uses lighter surface steps. Light mode uses borders.
- Module accent colours do not recolour shell or tiles.
- **Data-visualisation colour is its own role family.** Categorical chart colours come from a dedicated data-viz token set, validated for contrast against the surface and for distinguishability, and kept separate from brand and status colours.

### 5.4 Spacing (4px base, semantic intent)
Approximate proportions from scaled screenshots. Express them as intents, not pixels.

| Relationship | Intent | Guide from the 4px scale |
|---|---|---|
| Main region padding | layout | 24 to 32 |
| Title to summary line | stack, small | 4 to 8 |
| Header block to tab strip or first band | layout | 16 to 24 |
| Between bands (metrics, panel, table) | layout | 16 to 24 |
| Gap between tiles in a grid | inline and stack, medium | 12 to 16 |
| Tile inner padding | inset | 16 to 24 |
| Label to value inside a tile | stack, small | 4 to 8 |
| Table toolbar padding | inset | 8 to 12 |
| Table row height | component token | Comfortable about 44 to 48, compact about 36 to 40 |
| Table cell horizontal padding | inset | 12 to 16 |

Row height, header height, tile gap and sidebar width are **layout and component tokens**. Density is a token mode (comfortable and compact), not a second table component.

### 5.5 Typography
- Fixed, predictable sizes in rem, checked for responsive reflow at 320px and applicable WCAG text-resizing behavior; no separate full-page browser-zoom checkpoint.
- Page title: page-title step. Our scale has heading.xl (32/40); the reference looks closer to heading.lg (24/32) in a dense app. Delegated decision, record it.
- Tile and panel headings: heading.sm.
- **Metric values** are the largest text on the page. If our scale has no metric or display step, record it as a token gap in the audit rather than inventing a size in a screen. Use tabular numerals.
- Table body: body.md for primary cell text, body.sm for secondary lines. Column headers: body.sm, medium weight.
- Numbers right-aligned. Dates and relative times consistent in format. Check Indic script line height and 30 to 40 percent text expansion.

### 5.6 Shape, elevation, icons
- Two radius tokens (cards and tiles, controls and chips), plus the larger one for the inset main region if used.
- One border thickness everywhere. Hairline dividers inside tables.
- One icon set. Navigation and tile icons are decorative unless they are the only label.
- Focus ring: the focus role, at least 3:1 and 2px, not clipped by card overflow or hidden under sticky headers and bars.

### 5.7 Motion
- Allowed: tab switch, popover and menu open, selection bar appearing, count change, skeleton to content.
- Durations and easing from motion tokens. Everything interruptible. Reduced motion means instant change or a simple fade. No chart animation that carries information.

---

## 6. Component plan

Audit the application repository first. Nothing below is claimed to exist. Per the Laws' 3+ occurrence rule, the table card, metric tile and shell repeat across many areas, so extraction is justified if the audit confirms real use.

| Need | Source | Notes |
|---|---|---|
| Application shell (sidebar, top bar, main) | Existing shell if present | Shared with Settings. One component, not two. |
| Sidebar group, item, count badge, footer card | Existing SideNav, else library candidate | Real link list with current-page marker. Count badge has a text alternative ("12 waiting"). |
| Breadcrumb | Existing or compose | Real navigation landmark, current page marked. |
| Global search | Existing search | Visible field. Shortcut hint optional and must not clash. |
| Page header (title, summary, action) | Compose from Heading, Text, Button | Summary line carries freshness. Slots, not boolean props. |
| Route-backed tabs | Library candidate or headless | Tab semantics and arrow keys, URL-backed. On narrow widths, overflow into a menu. |
| Segmented control (range, view toggle) | Radio-group semantics | Text labels. Shared with Settings. |
| **Metric tile** | New pattern from Card, Text, Badge | Label, value, delta with icon and text, comparison basis, optional timestamp. |
| Metric strip | Layout pattern | Tiles in one card with dividers. Stacks on narrow widths. |
| **Bento grid** | Layout primitive on the grid | Spans chosen per tile, reorders predictably on narrow widths. |
| Stacked proportion bar with legend | Compose, or chart library | Every segment has a text label and value. |
| Charts | Chart library decision from the audit | Do not hand-roll. Must meet the data-viz rules in section 5.3 and offer a table equivalent. |
| **Data table** | Table primitive plus pattern | Real table semantics, sortable headers, sticky header, selection, column visibility, density. |
| Table toolbar | Compose | Search, filter, sort, view toggle, saved views. |
| Filter popover and filter chips | Headless layer | Applied filters visible as removable chips. |
| Saved views | Tabs inside the table card | Route or query backed. Only if the audit shows repeated need. |
| Bulk-action bar | New pattern if the audit confirms | Shows count selected and actions. Must not cover focused content. |
| Avatar, avatar stack | Existing Avatar | Initials fallback. Photo only where visibility allows. |
| Status chip, category chip | Existing Badge | Icon plus text. |
| Inline meter | ProgressBar | Text value alongside. Decorative bars are marked as such. |
| Pagination or load-more | Existing or compose | Result count always shown. |
| Row action menu | Headless menu | Named per row ("Actions for Name"). |
| Empty, error, loading states | Existing state patterns | Section 9. |

Flowbite may supply table, tabs, avatar, badge and progress starting points. It is not the design authority. Audit accessibility, licence, version and CSP, then adapt to semantic tokens.

UX laws to record per component (1 to 3 each): table (Chunking, Cognitive Load, Fitts's Law), metric tile (Serial Position, Von Restorff for the single highlight, Cognitive Load), navigation (Jakob's Law, Selective Attention), filters (Hick's Law, Progressive Disclosure), bulk actions (Peak-End, Doherty Threshold).

---

## 7. Page-by-page blueprints

The references' content is ignored. Which of these screens exist, and for which roles, is an owner decision.

### 7.1 Overview (metric-led)
- **Structure.** Title with summary line, optional tabs, a metric strip, one feature panel, then a table card.
- **PacketPulse adaptation.** Counts that already have evidence behind them, such as items awaiting review, open applications, or assessments completed. Every metric states its basis, period and freshness. No composite "score" without a documented definition.
- **Do not.** No vanity totals. No placeholder or sample numbers shipped as real.

### 7.2 List with bento overview (people or records)
- **Structure.** Title, summary, segmented status filter, search, filter, primary action; an overview band as a bento grid; then the table card with a table and cards view toggle.
- **PacketPulse adaptation.** Candidate or member lists for recruiters and admins; organisation members for owners.
  - Skills shown with **self-declared, assessed and verified kept visibly distinct**, each with its evidence link.
  - What the viewer is allowed to see is decided server-side. Hidden fields are shown as restricted, not silently blank.
  - Identity cell: avatar fallback, display name, one secondary line the viewer is permitted to see.
  - No "recruiter-ready" label or unexplained match score.
- **Cards view.** Reuse as the mobile layout, not a second data model.

### 7.3 Review or moderation queue
- **Structure.** Title with count, segmented filter (pending, flagged, resolved), table card with row selection and a bulk bar.
- **PacketPulse adaptation.** Items for verification or moderation. Decisions are human-accountable: each action records who, when and why, shows the object acted on, and offers a recovery or appeal route where our invariants require one.
- **Do not.** No auto-approve affordance without an owner decision.

### 7.4 Analytics view (distribution or trend)
- **Structure.** Feature panel with range segmented control, hero value with comparison, proportion bar and legend, and a data-table equivalent.
- **PacketPulse adaptation.** Only distributions that are real and non-identifying at the chosen granularity. Small-group suppression is an owner and privacy decision.

### 7.5 Navigation contents
Proposed families, to be mapped to real areas after the repository audit: Core (overview), Work (queues, lists), People (members, candidates, organisations), Settings pinned at the bottom. Items appear by permission and authorisation is enforced on the server. A footer card appears only when there is a real limit or status to show.

---

## 8. Responsive behaviour (mobile-first)

Design the narrow layout first, then enhance.

- **Large widths.** Persistent navigation, top bar, main region. Bento grid at full spans. Table with all columns, collapse control remembered.
- **Medium widths.** Navigation collapses to icons or a drawer. Bento drops from four tiles across to two. Lower-priority table columns hide behind a column menu.
- **Narrow (mobile).**
  - Navigation becomes a drawer with the same grouping.
  - Title, summary and primary action stack. The primary action stays reachable.
  - Tabs scroll or overflow into a menu. Do not squeeze labels.
  - Metric strip becomes a stacked list of tiles. Bento tiles become one column in a fixed priority order.
  - The data table becomes **stacked records** (the cards view from the reference): identity, status and one key figure first, remaining fields on a detail screen. No horizontal scroll for text content.
  - Filters open as a full-height sheet or full-screen child route with a clear apply and reset.
  - Row selection with bulk actions remains available through a visible select mode.
- **Behaviour.** Use container queries for tiles so they adapt to their slot, not the viewport. Touch targets 44px on mobile, never below 24px. A sticky header or bulk bar must never cover a focused control.
- **Checks.** Responsive reflow at 320px, long names and labels, and very large and very small numbers. Additional script or RTL checks apply only if they enter the supported product-language scope.

---

## 9. Behaviour, states and truthful feedback

### 9.1 Data truthfulness
- Every metric and chart shows its **period, comparison basis and freshness** ("as of" time). The reference's "synced 2 min ago" is a good pattern; we require it wherever data can be stale.
- Do not label anything live, real-time, verified or saved without a real evidence record behind it.
- Deltas always show the baseline. No delta when the baseline is missing; say so.
- Success after a bulk action appears only after the backend confirms, with a per-item result for partial failures.

### 9.2 Table behaviour (proposed, delegated UI decisions to record)
- Sorting: one active sort, shown in the header and announced. Default sort stated.
- Filters: applied filters shown as removable chips with a clear-all. Filter state is in the URL so views are shareable and restorable.
- Selection: row checkbox, select-all for the current page, and an explicit, separate option for "all matching results" with the count named. Selection persists across pages and is announced.
- Bulk actions: confirmation names the count and object type. Destructive bulk actions use the danger pattern and offer undo where feasible.
- Row click opens the detail route. Nested controls (checkbox, menu) must still work.

### 9.3 States every analytical screen must cover
Loading (skeleton with the final structure), empty (no data yet, with next step), filtered-empty (clear filters), validation error, server or network error with retry **per tile or table** so one failure does not blank the page, partial data, stale data, offline, session expiry, permission denied (show restricted, explain why), unavailable feature, rate limited, conflict (record changed elsewhere), very long content, very large datasets, interruption recovery, and destructive confirmation.

### 9.4 Content rules
Labels name the thing. Summary lines state facts, not slogans. Errors say what happened, why and how to fix it, without blame. Verbs on buttons. Terms come from the product glossary.

---

## 10. Accessibility requirements

- **Landmarks and headings.** Navigation, banner, search and main landmarks, a skip link, one h1 per page, h2 per band or tile. Navigation group labels are real headings or labelled groups.
- **Navigation and tabs.** Current page marked. Tab semantics with arrow-key navigation. Collapse control has a name and exposed state.
- **Metric tiles.** Value, label, delta and basis form one readable unit. The delta is text plus icon, not colour. Decorative sparklines are hidden from assistive technology.
- **Charts.** A text summary, labelled segments with values, and a data-table equivalent. Colour never the only differentiator. No information in hover-only tooltips; keyboard focus reveals the same content.
- **Data table.** Real table, row and column header semantics, caption or label, sortable headers with the sort state exposed, sticky header that does not obscure focus. Row selection is a real checkbox with a name that includes the row identity. Avoid a grid role unless cells are truly editable.
- **Filters and menus.** Proven headless behaviour. Applied filters are announced.
- **Bulk bar.** Selected count in a polite live region. Focus management on entering and leaving selection mode.
- **Status and badges.** Icon plus text.
- **Avatars.** Decorative when a name is adjacent. Otherwise named.
- **Contrast.** Measure every text, boundary and data-viz pair in light, dark and forced-colours modes.
- **Motion.** Reduced-motion alternative for every transition and chart.
- **Release gate.** Automated checks plus manual keyboard, screen reader (NVDA, VoiceOver, TalkBack), responsive-reflow, applicable text-resizing and forced-colours review, including a table and chart task. Record environments and known issues. No conformance claim without evidence.

---

## 11. Implementation approach (no code), aligned to delivery phases

This follows `delivery.md`: audit first, then foundations, then journeys. It shares Phase 1 and 2 work with the Settings brief.

1. **Audit (Phase 1).** Inventory the existing shell, navigation, any table or list screens, chart usage, filter patterns, avatar handling and tokens. For each need in section 6, record adopt, extend or reject with evidence. Note any conflicting layout.
2. **Foundations (Phase 2).** Confirm the token source and add what is missing, never raw values in screens:
   - layout tokens: sidebar width, top bar height, main padding, tile gap, bento column count
   - table tokens: row height per density, header height, cell padding, selected and hover roles
   - type: metric value step, tabular numerals
   - a **data-visualisation colour set** validated for contrast and distinguishability, separate from brand and status
   - emphasis surface role for the single highlight tile
3. **Shell unification.** One shell for Settings and Analytical areas. Do this before building either template.
4. **Patterns.** Define the Analytical template, metric tile, metric strip, bento grid and table card, and document each to the Laws' standard: purpose, anatomy, states, accessibility, API, owner, status.
5. **Pilot with one screen.** Suggested pilot: a single list-with-table screen that exercises sort, filter, selection, status and permissions (for example the review queue or a member list), because it uses most primitives. This is a suggestion; the pilot choice is for the owner.
6. **Roll out** other screens on the same template, adapting content per section 7.
7. **Quality and as-built review (Phase 4).** Test function, accessibility, responsiveness, performance with realistic row counts, and security (server-side authorisation). Compare shipped behaviour to this brief, record deviations and update canonical docs in the same change.

---

## 12. Validation and acceptance

**Evidence to collect**
- Usability sessions with five or more representative users, including mobile and at least one assistive-technology user. Suggested tasks: find a specific record using filters, select several and apply an action, explain what a metric and its change mean, identify which items need attention first.
- Contrast results for every rendered text, boundary and chart pair in all themes.
- Keyboard and screen-reader notes for table, tabs, filters and charts.
- Responsive screenshots at 320px and representative wider screen sizes.
- Performance with realistic and worst-case row counts on a mid-range phone and a throttled network.

**Measures (baseline first, targets later)**
- Task success and time to find or act on a record.
- Filter reset and error rates, and bulk-action failure rates.
- Raw-value violations and detached instances.
- Accessibility defects found per release.

**Retain, refine, restrict or remove** each element by whether it helped users understand or act. For example, drop the metric strip if nobody uses it, or the cards view if it duplicates the mobile layout.

**Acceptance for a screen**
- Complete states (section 9.3), truthful data labelling and server-side authorisation.
- Tokens and shared components only, with any exception justified.
- WCAG 2.2 AA evidence for the delivered scope.
- Documentation and as-built records updated.

---

## 13. Risks, open questions and owner decisions

**Owner-governed (do not decide silently)**
1. Which analytical screens exist and for which roles.
2. Which metrics are shown, how each is defined, and whether any composite score or ranking exists.
3. Whether member presence ("online now") or activity leaderboards are ever shown.
4. What recruiters and admins may see about a member, and photo visibility by audience.
5. Small-group suppression and anonymisation thresholds for distributions.
6. Whether saved views, column customisation and exports exist at launch.
7. The chart library decision.

**Delegated UI/UX (document the choice)**
- Page title size, tile spans and order, density default, table toolbar contents, mobile cards layout and filter sheet mechanics.

**Risks**
- Dense data screens are the most likely place for contrast, focus and reflow failures. Fix at the token and pattern level.
- Decorative graphics look impressive but add no verifiable information and cost accessibility and performance.
- A dashboard invites vanity metrics. Each tile must earn its place with a task.
- Large tables are the main performance risk. Decide pagination or virtualisation early.
- The palette is still under audit. Semantic roles reduce rework but cannot finalise colour, and the data-viz set depends on the result.

**Unverified**
- The application stack, existing shell, tables, chart usage and tests. None has been inspected.
- Whether any proposed token or component already exists.
- Proportions are approximate, taken from cropped, scaled screenshots.

---

## 14. Where this belongs in the documentation set

Per the one-topic ownership rules, do not keep this as a competing specification. After review:
- **`design-system.md`:** Analytical template, shell, metric tile, bento grid, table card, data-viz colour roles and token needs (sections 5, 6, 10).
- **`user-flows.md`:** screen behaviour, table behaviour, states, permissions and truthful data labelling (sections 7, 8, 9).
- **Notion Laws Audit Register:** an entry for the Analytical pattern audit, with status and evidence.
- **`product.md`:** only the product decisions resolved from section 13.

Git and Notion do not sync automatically, so changes must be reconciled by hand. Until reconciled, this file is a proposal with provenance, not current authority.
