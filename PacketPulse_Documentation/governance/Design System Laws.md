# Design System & guide

Nov 29, 2026 - 6:20PM · @Kartik

## How to use this guide

This is a working standard for building and running a design system for any SaaS or educational product. Treat each "Rule" as a default you follow unless you write down why you are departing from it. It draws on public systems (Material, Carbon, Polaris, Atlassian, Primer, Spectrum, GOV.UK), the W3C Design Tokens spec, and practitioners such as Nathan Curtis, Brad Frost, Dan Mall and Jina Anne.

**Audience:** product designers, front-end engineers, PMs, content designers and anyone who contributes to or consumes the system.

### The 12 core rules (TL;DR)

1. **Run it as a product, not a project.** It has users (your teams), a roadmap, releases, support and success metrics.
2. **Start from real product needs.** Audit what you have, then extract patterns already used 3+ times. Do not invent components in a vacuum.
3. **Tokens are the single source of truth.** Every colour, space, type, radius, shadow and motion value comes from a token. No hard-coded values in product code.
4. **Use three token tiers:** primitive → semantic → component. Components consume semantic tokens, never primitives.
5. **Accessibility is a release gate, not a later phase.** WCAG 2.2 AA is the floor for every component.
6. **Design and code share one API.** Same component names, same prop/variant names, same states in Figma and in code.
7. **Prefer composition over configuration.** Small parts that combine beat one component with 40 props.
8. **Documentation is part of the component.** A component without usage guidance, examples, and accessibility notes is not "done".
9. **Version with semver and deprecate gently.** Breaking changes are announced, migrated with codemods where possible, and removed only after a notice period.
10. **Make contribution easy and governance explicit.** Everyone knows how to propose, build and get a change merged.
11. **Measure adoption and outcomes.** Track coverage, detached instances, hard-coded values, and time-to-ship, not just component count.
12. **Make it machine-readable.** Structured tokens, typed component APIs and written guidance now serve AI coding agents as well as humans.

**How to read it:** sections 1–2 set the mindset; 3–9 are the build standards; 10 is how you run it; 11 covers SaaS and EdTech specifics; 12–13 are pitfalls and what is changing; 14 is a phased plan with checklists.

## 1. What a design system is (and isn't)

A design system is the shared set of decisions, assets and practices that lets many teams ship consistent, accessible UI quickly. A Figma library alone is not one, and neither is a component package. It is the whole stack below, kept in sync, plus the people and process that maintain it.

### The layers

| Layer | What it holds | Owner of truth |
| --- | --- | --- |
| Principles | 3–5 product-specific values that settle design arguments | Design leadership + DS team |
| Design tokens | Colour, type, space, radius, elevation, motion, breakpoints as named decisions | Token source repo (DTCG JSON) |
| Foundations | Rules for applying tokens: colour roles, type scale, grid, iconography | Docs site |
| Components | Coded, accessible UI building blocks with matching Figma components | Code repo (Figma mirrors it) |
| Patterns | Recipes for recurring problems: forms, empty states, onboarding, data tables, quiz flows | Docs site + example code |
| Content guidelines | Voice, tone, terminology, microcopy rules | Content design |
| Tooling & process | Lint rules, codemods, Storybook, release notes, contribution flow | DS team |

### Product, not project

The system has customers: your product teams. That means a roadmap, a backlog, release notes, a support channel, office hours and success metrics. Nathan Curtis, after a decade of team-model work, concludes that successful systems always have a central team and also seek participation from a wider community ([The Fallacy of Federated Design Systems](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542)). A "federated" model where nobody is freed from other work tends to stall.

### Why this matters: what the industry data says

The zeroheight Design Systems Report 2026 (147 practitioners) shows belief is not the problem; adoption and staffing are:

- 91% report moderate to high trust in their system, but only 38% say it is widely or fully adopted ([DesignRush summary](https://news.designrush.com/design-system-adoption-sequencing)).
- 61% of teams say they don't have enough people, and lack of resources is the #1 challenge; 16% of systems are maintained by one person ([zeroheight webinar](https://watch.getcontrast.io/register/zeroheight-design-systems-report-2026-we-need-more-people)).
- 56% of DS teams now use AI, but only 15% say it lives up to the hype ([zeroheight](https://webinars.zeroheight.com/register/zeroheight-design-systems-report-2026-ai-and-design-systems-the-promise-and-the-reality)).

The lesson: plan for adoption and staffing from day one, not just for components.

### Maturity model (use it to self-assess quarterly)

| Level | Name | You have | Next move |
| --- | --- | --- | --- |
| 0 | Ad hoc | Screens copied between files; values hard-coded | UI audit; pick a token set |
| 1 | Style guide | Colours/type documented; a Figma library | Tokens in code; 5–10 core components |
| 2 | Component library | Coded components, Storybook, versioned package | Docs per component; a11y testing; contribution flow |
| 3 | System | Tokens → Figma → code in sync; patterns; governance; metrics | Theming/multi-brand; adoption targets per team |
| 4 | Platform | Multi-product, multi-brand; automated releases and codemods; AI-readable context | Continuous measurement of outcomes (speed, quality, a11y) |

## 2. Foundational principles

The best systems publish a short list of principles that settle real arguments ("should this be a modal or a page?"). Generic words like "simple" and "delightful" settle nothing. Below is what the leaders actually teach, then a starter set for your product.

### What the leading systems teach

| System | Signature lesson | What to borrow |
| --- | --- | --- |
| [GOV.UK Design System](https://www.gov.uk/design-principles) | Start with user needs; do less; be consistent, not uniform; every pattern is backed by research | Require evidence for new patterns. Its community rule "start with what exists" ([source](https://design-system.service.gov.uk/community/community-principles)) is a perfect contribution gate |
| [Atlassian Design System](https://atlassian.design/get-started/about-atlassian-design-system) | Solve common foundational problems first so teams can focus on whole-product experiences; tokens make dark mode possible at scale | Run the system as a product with a roadmap; ship ESLint/Stylelint plugins that enforce token usage; publish an `llms.txt` for AI tools ([example](https://atlassian.design/llms.txt)) |
| [Shopify Polaris](https://polaris.shopify.com/foundations) | Experience values + strict content guidelines; Polaris React has been deprecated in favour of Polaris Web Components ([repo notes](https://docsearch.algolia.com/mcp/docs/repo/shopify/polaris)) | Lint rules for coverage (Stylelint Polaris). Expect platform shifts: keep tokens and docs framework-agnostic so a component rewrite doesn't reset everything |
| IBM Carbon | Open source, token-driven theming (4 built-in themes), deep a11y and data-viz guidance | Theme architecture with zones (light shell, dark sidebar); data table and chart guidance for dashboards |
| Google Material 3 | Dynamic colour from a seed colour; tonal palettes; colour roles (primary/on-primary/container) | The "role + on-role" pairing model, which guarantees text contrast on every surface |
| GitHub Primer | Primitives + functional tokens; strong accessibility culture; React and Rails (ViewComponents) from one spec | One spec, multiple implementations; publishing a11y status per component |
| Adobe Spectrum | Formal token taxonomy and tiers, published as data ([Spectrum Design Data](https://opensource.adobe.com/spectrum-design-data/spec/taxonomy/)); React Aria for behaviour | Separate behaviour (headless hooks) from styling |

### Starter principles for a SaaS / EdTech product

Adopt these, then rewrite them in your own words with a product example under each.

1. **Clarity over cleverness.** Users come to get a job done or learn something. Every screen has one obvious primary action.
2. **Accessible by default.** If it is not accessible, it is not done. Learners include people with disabilities, older devices and slow networks.
3. **Consistent, not uniform** (from GOV.UK). The same problem gets the same solution; different contexts may justify variation, with a written reason.
4. **Progressive disclosure.** Show beginners the essentials; reveal power features as users grow. This applies to admin settings and to course content.
5. **Encourage, don't punish.** Errors, wrong answers and empty states guide the user to the next step in a supportive tone.
6. **Evidence over opinion.** New components and patterns need a real use case, ideally in 2+ products or features, plus research or analytics.
7. **Performance is a feature.** Components are light, lazy-loaded where heavy, and tested on low-end Android and 3G-class networks, which matters a lot for Indian and emerging-market users.

**Rule:** keep principles to 5–7, each with a "this means / this doesn't mean" pair, and reference them in design reviews.

### UX laws behind the rules

The 30 laws collected on [Laws of UX](https://lawsofux.com/) explain *why* many rules in this guide exist. Use the table in design reviews: when someone wants to break a system rule, name the law it protects. The site lists the laws alphabetically; the grouping below is ours.

**Perception: how users group what they see (Gestalt)**

| Law | What it says | What the system does about it |
| --- | --- | --- |
| [Proximity](https://lawsofux.com/law-of-proximity/) | Things placed close together look related | Spacing tokens encode relationships: `space.stack.sm` inside a group, `space.layout.*` between groups. Labels sit closer to their own field than to the next one |
| [Common Region](https://lawsofux.com/law-of-common-region/) | Things inside one boundary look like a group | Card, Panel, Fieldset and table-row backgrounds are the approved ways to group; avoid stray borders that create false groups |
| [Similarity](https://lawsofux.com/law-of-similarity/) | Things that look alike are read as the same kind | One visual treatment per meaning: a link never looks like a button; a selected chip never looks like a disabled one |
| [Uniform Connectedness](https://lawsofux.com/law-of-uniform-connectedness/) | Visually connected things look more related | Steppers, timelines and learning-path connectors show sequence; don't draw lines between unrelated items |
| [Prägnanz](https://lawsofux.com/law-of-pr%C3%A4gnanz/) | People read complex shapes in the simplest way | One icon grid and simple geometric icons; avoid detailed illustrations inside controls |
| [Von Restorff](https://lawsofux.com/von-restorff-effect/) | The item that differs is remembered | Only one primary button per view; accent colour reserved for the single most important thing, so it stands out |

**Decision-making and memory**

| Law | What it says | What the system does about it |
| --- | --- | --- |
| [Hick's Law](https://lawsofux.com/hicks-law/) | More and harder choices mean slower decisions | Menus, selects and plan pickers show a recommended option; long lists get search or grouping; progressive disclosure for advanced settings |
| [Choice Overload](https://lawsofux.com/choice-overload/) | Too many options overwhelm people | Pricing tables cap at 3–4 plans; course catalogues use filters and "recommended for you" instead of endless grids |
| [Cognitive Load](https://lawsofux.com/cognitive-load/) | Every interface costs mental effort | Focus mode in the lesson player; one task per screen in complex flows; consistent component behaviour so users learn it once |
| [Chunking](https://lawsofux.com/chunking/) | Information is easier when grouped into meaningful units | Forms split into sections; lessons split into short steps; phone, OTP and ID inputs formatted in groups |
| [Miller's Law](https://lawsofux.com/millers-law/) / [Working Memory](https://lawsofux.com/working-memory/) | People hold only a few items in mind at once | Keep needed information on screen (no "remember this code" between steps); show the question while showing feedback. Use it to reduce memory load, not as a hard "max 7 items" rule |
| [Serial Position](https://lawsofux.com/serial-position-effect/) | First and last items in a list are remembered best | Put the most important nav items first and last; key actions at the start or end of toolbars |
| [Mental Model](https://lawsofux.com/mental-model/) | Users carry a simple picture of how a system works | Use familiar words (course, lesson, assignment, workspace) from the content glossary; don't rename common concepts |
| [Jakob's Law](https://lawsofux.com/jakobs-law/) | Users expect your product to work like the ones they already use | Standard patterns from WAI-ARIA and leading systems; logo top-left links home; settings under the avatar; don't reinvent tabs or date pickers |
| [Selective Attention](https://lawsofux.com/selective-attention/) | People focus on what's tied to their current goal | Important messages appear in context (inline errors, not only toasts); avoid banner blindness by limiting banners to one at a time |
| [Cognitive Bias](https://lawsofux.com/cognitive-bias/) | Systematic thinking errors shape decisions | Neutral defaults in consent and billing flows; no dark patterns (section 11.5) |

**Motor control and speed**

| Law | What it says | What the system does about it |
| --- | --- | --- |
| [Fitts's Law](https://lawsofux.com/fittss-law/) | Time to hit a target depends on its size and distance | Minimum target size (section 4.3); whole row or card clickable where sensible; primary actions placed near the content they act on; sticky mobile action bars |
| [Doherty Threshold](https://lawsofux.com/doherty-threshold/) | Productivity rises when response stays within about 400ms | Optimistic UI for saves and toggles; skeletons and spinners appear for anything slower; per-component performance budgets (section 7.5) |

**Motivation and how experiences are remembered**

| Law | What it says | What the system does about it |
| --- | --- | --- |
| [Goal-Gradient Effect](https://lawsofux.com/goal-gradient-effect/) | People speed up as they near a goal | Progress bars in onboarding checklists, course and lesson progress; show "2 of 5 done" rather than only a percentage |
| [Zeigarnik Effect](https://lawsofux.com/zeigarnik-effect/) | Unfinished tasks stick in memory | "Continue where you left off" cards; incomplete-setup reminders; use gently, never as nagging |
| [Peak-End Rule](https://lawsofux.com/peak-end-rule/) | Experiences are judged by their peak and their end | Design the lesson-complete, quiz-result and onboarding-done moments with care; make error recovery and cancellation endings calm and clear |
| [Flow](https://lawsofux.com/flow/) | Absorbed, focused work feels rewarding | Minimal interruptions in learning and editing modes; notifications held until a natural break |
| [Aesthetic-Usability Effect](https://lawsofux.com/aesthetic-usability-effect/) | Attractive designs are rated easier to use | Visual polish is part of quality, but never a substitute for usability testing: pretty screens can hide real problems |
| [Paradox of the Active User](https://lawsofux.com/paradox-of-the-active-user/) | Users skip manuals and start using the product | Teach in context: empty states, inline hints, tooltips; never rely on a help page or a forced tour |

**Product and system strategy**

| Law | What it says | What the system does about it |
| --- | --- | --- |
| [Tesler's Law](https://lawsofux.com/teslers-law/) | Some complexity can't be removed, only moved | The design system absorbs complexity (a11y, focus, validation) so product teams and users don't carry it |
| [Postel's Law](https://lawsofux.com/postels-law/) | Accept input liberally, output conservatively | Inputs accept spaces, dashes, any letter case and pasted values, and format them for the user; output stays consistent |
| [Occam's Razor](https://lawsofux.com/occams-razor/) | Prefer the explanation with the fewest assumptions | Prefer the simplest component that solves the need; remove props and variants nobody uses |
| [Pareto Principle](https://lawsofux.com/pareto-principle/) | Most effects come from a few causes | Build the \~20% of components that make up most of the UI first (section 5.6); measure usage to prioritise |
| [Parkinson's Law](https://lawsofux.com/parkinsons-law/) | Work expands to fill the time available | Timebox system work into releases; for users, autofill and smart defaults shorten tasks |

**Rule:** each component doc page (section 9.1) lists the 1–3 UX laws that shaped its design, so the reasoning travels with the component.

## 3. Design tokens: the single source of truth

Tokens are named design decisions stored as data and turned into CSS variables, Figma variables, iOS/Android values and more. Since 28 October 2025 there is a stable standard to store them in: the [W3C DTCG Design Tokens Specification 2025.10](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/), with Format, Color and Resolver modules ([technical reports](https://www.designtokens.org/tr/2025.10/)). Use it.

### Rule 3.1: three tiers, one direction

| Tier | Also called | Example name | Example value | Who uses it |
| --- | --- | --- | --- | --- |
| Primitive | Base, global, reference | `color.blue.600` | `#2563EB` | Only other tokens. Never components or product code |
| Semantic | Alias, system, decision | `color.action.primary.background` | `{color.blue.600}` | Components and product code (the default) |
| Component | Specific | `button.primary.background.hover` | `{color.action.primary.background-hover}` | One component; add only when a component must differ from the semantic default |

References always point **down** the tiers: component → semantic → primitive. Primitives are source values and are not consumed directly by components ([Always Twisted](https://www.alwaystwisted.com/articles/design-token-naming-conventions)). Theming (dark mode, a brand, high contrast) is done by re-pointing semantic tokens, so components never change.

**Pitfall:** creating component tokens for everything. Hundreds of tokens like `card.title.color` that just repeat a semantic value add maintenance with no flexibility. Start with primitives + semantics; add component tokens when a real need appears.

### Rule 3.2: name by purpose, using a controlled vocabulary

Follow Nathan Curtis's taxonomy ([Naming Tokens in Design Systems](https://nathanacurtis.substack.com/p/naming-tokens-in-design-systems-9e86c7444676)): build names from ordered levels and a fixed list of allowed words.

`[namespace].[category].[concept].[property].[variant].[state]`

- `ds.color.text.primary` · `ds.color.background.surface.raised` · `ds.color.border.danger` · `ds.space.inset.md` · `ds.font.size.heading.lg` · `ds.motion.duration.fast`
- **Do:** name by role (`text.danger`), not appearance (`text.red`). A "red" token breaks the day the brand changes.
- **Do:** publish the vocabulary list (allowed categories, properties, states such as `hover`, `pressed`, `disabled`, `selected`, `focus`).
- **Don't:** use homonyms (e.g. `primary` meaning both "brand colour" and "main button").
- **Don't:** encode the platform in the name; platforms are an output concern.
- **T-shirt vs numeric scales:** use numeric steps for primitives (`blue.100…900`, `space.4/8/12`) and t-shirt sizes for semantic choices (`space.inset.sm/md/lg`).

### Rule 3.3: store tokens in DTCG JSON

```json
{
  "color": {
    "blue": {
      "600": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.145, 0.388, 0.922] } }
    },
    "action": {
      "primary": {
        "background": {
          "$type": "color",
          "$value": "{color.blue.600}",
          "$description": "Fill for the single most important action on a screen"
        }
      }
    }
  },
  "space": {
    "inset": {
      "md": { "$type": "dimension", "$value": { "value": 16, "unit": "px" } }
    }
  }
}
```

- Reserved keys start with `$` (`$value`, `$type`, `$description`, `$extensions`, `$deprecated`). Aliases use curly braces: `{group.token}`.
- Always write `$description` for semantic tokens. It is your documentation and what AI tools read to choose the right token.
- Use `$extensions` for tool-specific metadata (Figma scopes, platform overrides) rather than inventing new keys.
- Use the Resolver module (or your tool's equivalent) to define themes and modes (light/dark, brand A/B, density) as sets of overrides, instead of duplicating whole files.
- Name files `*.tokens.json`, the convention zeroheight now uses ([zeroheight](https://help.zeroheight.com/hc/en-us/articles/48049028236187)).

### Rule 3.4: build pipeline

1. **Source of truth:** a `tokens/` folder in your design-system repo (Git). Changes go through pull requests and review like code.
2. **Design sync:** Figma Variables, imported/exported via Tokens Studio or a sync plugin. Decide one direction of authority. Most mature teams make the repo authoritative and push to Figma.
3. **Transform:** [Style Dictionary v5](https://styledictionary.com/) (supports DTCG 2025.10, including the object form of dimension values, from v5.5) generates CSS custom properties, SCSS, JS/TS, iOS Swift, Android/Compose and Flutter outputs. Alternatives: Terrazzo (formerly Cobalt UI), Tokens Studio's SD transforms.
4. **Distribute:** publish a versioned `@yourorg/tokens` package; CSS variables are the runtime interface for web.
5. **Enforce:** Stylelint/ESLint rules that block raw hex values, px spacing and font sizes outside the token set (the approach Atlassian and Polaris use).

### Rule 3.5: theming and dark mode

- Theme = a mapping of semantic tokens to primitives. Ship `light` and `dark` from day one even if you launch with one; it forces correct semantic usage.
- Implement on the web with CSS custom properties scoped to `[data-theme="dark"]` or `prefers-color-scheme`. Let users override the OS setting and remember their choice.
- Dark mode is not inverted light mode: raise surface lightness for elevation instead of relying on shadows, desaturate brand colours slightly, and re-check every text/background pair for contrast.
- For multi-brand SaaS (white-label, school or university branding), allow brand overrides only at the semantic layer and only for a limited set (`brand.primary`, logo, font family). Validate contrast automatically when a tenant picks a colour.
- Add a **high-contrast** theme if you serve education or public-sector buyers; it is cheap once tokens are semantic.

## 4. Foundations

Foundations are the rules for applying tokens. Keep every scale small enough to remember; Utopia's authors argue for a system "small enough to be held in short-term memory" ([Smashing](https://smashingmagazine.com/2021/04/designing-developing-fluid-type-space-scales/)).

### 4.1 Colour

- **Generate palettes in OKLCH**, not HSL. OKLCH is perceptually uniform, so equal lightness steps look equal across hues. It is now the default in Tailwind v4, Radix Colors and most modern tooling ([Color palettes guide](https://hexdocs.pm/color/palettes.md)). Tools: Leonardo (Adobe), Huetone, Harmonizer (Evil Martians), oklch.com.
- **Primitive ramps:** 10–12 steps per hue (e.g. 50–950) for neutral, brand, and four status hues (success, warning, danger, info). Keep lightness at the same step consistent across hues so `600` means "passes AA on white" everywhere.
- **Semantic roles:** `text` (primary, secondary, disabled, inverse, link), `background` (canvas, surface, raised, sunken, overlay), `border` (default, strong, focus), `action` (primary, secondary, danger + hover/pressed/disabled), `status` (success/warning/danger/info, each with background, border, text, icon).
- **Pair every surface with its "on" colour** (Material's role + on-role model), so text on any surface is guaranteed readable.
- **Contrast:** WCAG 2.x ratios are the legal and audit standard (4.5:1 body text, 3:1 large text and UI parts). APCA is useful as an internal design aid, especially for dark mode, but document and audit with WCAG ([OpenReplay](https://blog.openreplay.com/useful-color-tools/)).
- **Never use colour alone** to convey meaning (status, correct/incorrect answers, chart series). Add an icon, label or pattern.
- **Data visualisation** gets its own categorical palette (6–8 colours that are colour-blind safe), plus sequential and diverging ramps.

### 4.2 Typography

| Token | Use | Size / line-height (desktop) |
| --- | --- | --- |
| `display` | Marketing heroes, course landing | 48/56 |
| `heading.xl` | Page title | 32/40 |
| `heading.lg` | Section title | 24/32 |
| `heading.md` | Card / panel title | 20/28 |
| `heading.sm` | Sub-section | 16/24 semibold |
| `body.lg` | Lesson reading text, long-form | 18/28 |
| `body.md` | Default UI text | 16/24 (14/20 in dense admin UI) |
| `body.sm` | Secondary text, table cells | 14/20 |
| `caption` | Helper text, timestamps | 12/16 |
| `code` | Code, keyboard shortcuts | 14/20 mono |

- Use a modular ratio (1.2–1.25 for app UI, up to 1.333 for content sites). Utopia's calculator generates fluid `clamp()` steps between a min and max viewport ([utopia.fyi](https://utopia.fyi/blog/clamp/)).
- **Where to go fluid:** marketing pages and lesson/reading content. **Where to stay fixed:** dense app UI (tables, sidebars, forms), where predictability beats fluidity.
- Size text in `rem` so it respects the user's browser font setting and 200% zoom.
- Body line length: 45–75 characters for reading; cap with `max-width: 70ch`.
- Font choice: a highly legible sans with full Latin + Indic support if you serve India (e.g. Inter + Noto Sans Devanagari, or a variable font). Use `font-display: swap`; subset fonts; limit to 2 families and 3–4 weights.
- Ship `tabular-nums` for numbers in tables, dashboards, scores and timers.

### 4.3 Spacing and sizing

- **4px base unit**, with an 8px rhythm for most layout: `0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96`.
- Name semantic spacing by intent: `space.inset.*` (padding), `space.stack.*` (vertical gaps), `space.inline.*` (horizontal gaps), `space.layout.*` (section gaps), following Nathan Curtis's "Space in Design Systems".
- **Density modes** for SaaS: `comfortable` (default) and `compact` (data-heavy screens) as a token mode, not separate components.
- Touch targets: minimum 24×24 CSS px (WCAG 2.2 AA, 2.5.8); aim for 44×44 on mobile and for younger learners.

### 4.4 Layout and grid

- Breakpoints as tokens: `sm 640`, `md 768`, `lg 1024`, `xl 1280`, `2xl 1536` (adjust to your analytics).
- 4-column mobile, 8-column tablet, 12-column desktop; fixed gutters from the spacing scale.
- Prefer **container queries** for components (a card adapts to its slot, not the viewport); use media queries for page shells.
- Provide layout primitives (`Stack`, `Inline`, `Grid`, `Box`, `Container`) so product teams rarely write layout CSS.
- Standard app shells: top bar + collapsible sidebar (SaaS), focus mode with minimal chrome (learning player).

### 4.5 Elevation, radius, borders

- 4–5 elevation levels tied to meaning: `flat`, `raised` (cards), `overlay` (dropdowns, popovers), `modal`, `toast`. Pair each with a z-index token so stacking is never guessed.
- 3–4 radius tokens (`sm 4`, `md 8`, `lg 12`, `full`). Radius is a strong brand lever; keep it consistent.
- In dark mode, show elevation with lighter surfaces, not heavier shadows.

### 4.6 Motion

- Duration tokens: `instant 0`, `fast 100–150ms` (hover, toggles), `moderate 200–250ms` (menus, expand), `slow 300–400ms` (modals, page transitions). Easing tokens: `standard`, `enter` (decelerate), `exit` (accelerate).
- Motion must explain something (where an item came from or went). Avoid decoration.
- Always honour `prefers-reduced-motion`: swap movement for opacity fades or remove it. Never auto-play animation longer than 5 seconds without a pause control (WCAG 2.2.2).
- Celebration animations (EdTech streaks, badges) must be short, skippable and reduced-motion aware.

### 4.7 Iconography and illustration

- One icon set, one grid (24px with 2px padding), one stroke weight; sizes as tokens (`16, 20, 24`).
- Deliver as an SVG sprite or tree-shakable components; icons inherit `currentColor`.
- Decorative icons get `aria-hidden="true"`; icon-only buttons need an accessible name (`aria-label`) and a tooltip.
- Illustration style guide (EdTech especially): inclusive representation, consistent perspective, a limited palette drawn from tokens, and a dark-mode variant.

## 5. Component architecture

Build a small core of composable, accessible components on a proven headless behaviour layer, and keep each component's public API lean. Power should come from composition, not from switches.

### 5.1 Layered architecture

| Layer | Contents | Examples |
| --- | --- | --- |
| Tokens | CSS variables generated from DTCG JSON | `--ds-color-action-primary-background` |
| Behaviour (headless) | Keyboard, focus, ARIA, positioning, state | Base UI, React Aria, Radix, Ark UI |
| Primitives | Layout and text: `Box`, `Stack`, `Inline`, `Grid`, `Text`, `Heading`, `Icon`, `VisuallyHidden` | Your package |
| Components | Styled, accessible building blocks | `Button`, `TextField`, `Select`, `Dialog`, `Tabs`, `Toast`, `Table` |
| Patterns / blocks | Compositions of components for recurring jobs | Empty state, filter bar, settings page, quiz question, lesson card |
| Product features | Owned by product teams, built from the above | Billing page, course player |

### 5.2 Choosing a headless foundation (React, late 2026)

- **Base UI** (from the creators of Radix, Floating UI and Material UI) reached v1.0 in 2026 and became shadcn/ui's default primitive layer in July 2026 ([Untitled UI](https://www.untitledui.com/blog/base-ui-vs-react-aria)). Good default for greenfield work.
- **React Aria Components** (Adobe) has the deepest accessibility and internationalisation support and has been stable since 2023. Choose it when a11y certification, RTL or complex widgets (date pickers, grids) matter, which is common in EdTech procurement.
- **Radix Primitives** is still maintained and widely used, but the momentum has moved to the two above.
- **Ark UI / Zag.js** suits you if you need React + Vue + Solid from one behaviour layer.
- Non-React or multi-framework estates: consider **Web Components** (Lit). Shopify moved Polaris to web components and deprecated Polaris React.

**Rule:** never hand-roll focus traps, menus, comboboxes, date pickers or dialogs. Use the headless layer; your value is in styling, API design and documentation.

### 5.3 Package vs. "open code" (shadcn-style)

| Model | Pros | Cons | Use when |
| --- | --- | --- | --- |
| Versioned npm package | One fix reaches every product; enforceable versions; clear ownership | Override friction; release cadence can bottleneck teams | 2+ products, multiple teams, compliance needs |
| Copy-in source (shadcn/ui registry) | Full control, no runtime dependency, fast customisation | Every repo owns a copy; fixes drift; governance is on you | Single product, small team, early stage |
| Hybrid | Own registry for blocks/patterns + package for core components and tokens | Two distribution paths to maintain | Growing teams; the recommended middle ground |

One team's write-up after replacing their system with shadcn/ui describes how the first customisation was cheap and the hundredth correction was not, because every product owned a different copy ([Plain English](https://python.plainenglish.io/we-replaced-our-design-system-with-shadcn-ui-840f9d473e35)). If you go open-code, run your own registry and treat it as the source of truth.

### 5.4 Component API rules

1. **Lean core API:** keep only behavioural and foundational props at the top level (state, appearance/variant, size). Nathan Curtis's "Configuration Collapse" (2026) argues that as Figma slots arrive, visibility props like `showIcon`/`hideDescription` and layout props should give way to slot composition ([Curtis](https://nathanacurtis.substack.com/p/configuration-collapse)).
2. **Compound components for complex widgets:** `<Dialog.Root> <Dialog.Trigger> <Dialog.Content> <Dialog.Title>`; `<Card> <Card.Media> <Card.Body> <Card.Actions>`.
3. **Consistent prop vocabulary across all components:** `variant`, `size` (`sm | md | lg`), `tone` (`neutral | brand | success | warning | danger`), `disabled`, `loading`, `isInvalid`, `onChange`, `value/defaultValue` (controlled + uncontrolled).
4. **Name by purpose, not looks:** `variant="primary | secondary | tertiary | danger"`, not `blue | outline-grey`.
5. **Pass-through:** forward `ref`, spread native attributes, and support `className` (or a `style` escape hatch) so teams don't need to fork.
6. **Polymorphism with care:** use an `asChild`/`render` prop for "a button that is really a link" rather than an `as` prop that breaks types.
7. **Strict TypeScript types** with JSDoc on every prop. This is documentation for humans and for AI agents.
8. **No business logic** in system components. No API calls, no feature flags, no analytics side effects (expose callbacks instead).
9. **i18n-ready:** no hard-coded strings; accept labels as props; support RTL via logical CSS properties (`margin-inline-start`).

### 5.5 States every component must define

Default · Hover · Focus-visible · Active/pressed · Selected/checked · Disabled · Read-only · Loading · Invalid/error · Empty · Overflow (long text, 1,000 items) · Skeleton · Dark mode · RTL · 200% zoom / 320px width

Zeroheight's guidance on "designing beyond the happy path" is a reminder that most real bugs live in these edge states.

### 5.6 Starter inventory (build in this order)

1. **Primitives:** Box, Stack, Inline, Grid, Text, Heading, Icon, VisuallyHidden, Link
2. **Actions & inputs:** Button, IconButton, TextField, TextArea, Checkbox, Radio, Switch, Select, Combobox, Field (label + help + error wrapper)
3. **Feedback:** Alert/Banner, Toast, Spinner, Skeleton, ProgressBar, Badge, Tooltip
4. **Overlays & navigation:** Dialog, Drawer, Popover, Menu, Tabs, Breadcrumbs, Pagination, SideNav, TopBar
5. **Data:** Table (sorting, selection, empty/loading), Card, List, Avatar, EmptyState, Stat/KPI
6. **Product-specific** (only once needed in 2+ places): DatePicker, FileUpload, RichText, Stepper, Chart wrappers

## 6. Accessibility standards

Target **WCAG 2.2 Level AA** for every component and pattern. It is a superset of WCAG 2.1 AA, which is what most current laws cite, and the newest European standard now incorporates 2.2. Accessibility done once in the design system is inherited by every screen; that is the biggest return on investment a system gives you.

### 6.1 Why it is non-negotiable for SaaS and EdTech

| Market | Requirement | Standard | Status (Nov 2026) |
| --- | --- | --- | --- |
| EU | European Accessibility Act, applies to consumer-facing services incl. SaaS and e-learning | EN 301 549 (WCAG 2.1 AA); v4.1.1 incorporating WCAG 2.2 published 2 Sep 2026 | Enforced since 28 June 2025 ([Level Access](https://www.levelaccess.com/compliance-overview/european-accessibility-act-eaa/)) |
| US public education | ADA Title II rule covers public schools and universities, including vendor-supplied content | WCAG 2.1 AA | Deadlines extended by one year in April 2026, to April 2027 (large entities) and April 2028 (small) ([Acquia](https://www.acquia.com/blog/higher-ed-has-new-compliance-deadline-your-web-governance-ready)) |
| India | RPwD Act 2016; Rule 15 adopts IS 17802 for ICT products and services; draft RPwD (Amendment) Rules 2026 move toward mandatory conformance | IS 17802 (aligned to WCAG 2.1 / EN 301 549); GIGW 3.0 for government | Draft rules in progress ([IndiaLaw LLP](https://www.mondaq.com/india/compliance/1824050/the-new-accessibility-conformance-regime-key-takeaways-from-the-draft-rpwd-amendment-rules-2026)); SEBI already mandates audits for regulated finance ([Deque](https://www.deque.com/blog/sebi-sets-a-new-standard-for-digital-accessibility-in-finance-in-india/)) |
| Procurement everywhere | Universities, schools and enterprises request a VPAT / ACR | WCAG + Section 508 / EN 301 549 | Expect it in every enterprise or institutional deal |

Accessibility overlays are not a fix. The European Commission rejects overlay widgets for EN 301 549 compliance ([accessibility.works](https://www.accessibility.works/blog/saas-eaa-compliance-european-accessibility-act-en-301-549-requirements/)).

### 6.2 Component-level requirements (definition of done)

- **Semantics first:** native elements (`button`, `a`, `input`, `dialog`) before ARIA. Follow the [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) patterns for tabs, menus, comboboxes, dialogs, grids.
- **Keyboard:** every interaction works with keyboard alone; logical tab order; arrow-key navigation inside composite widgets; `Esc` closes overlays; no keyboard traps.
- **Focus:** a visible `:focus-visible` ring with at least 3:1 contrast and 2px thickness; focus is never hidden behind sticky headers (WCAG 2.2, 2.4.11); focus moves into dialogs and returns to the trigger on close.
- **Names, roles, states:** every control has an accessible name; state changes (`aria-expanded`, `aria-selected`, `aria-invalid`) are announced.
- **Forms:** visible labels (placeholders are not labels); errors linked with `aria-describedby`, described in text, and announced; no re-entering of information already given (2.2, 3.3.7); accessible authentication without cognitive puzzles (3.3.8).
- **Target size:** at least 24×24px (2.5.8); alternatives to dragging (2.5.7) for sortable lists, sliders and drag-and-drop quiz types.
- **Contrast:** 4.5:1 text, 3:1 large text, icons, borders of inputs and focus indicators, in every theme.
- **Motion and time:** respect reduced motion; let users pause, stop or extend timers (important for timed quizzes and exams, WCAG 2.2.1).
- **Live regions:** toasts, autosave status, quiz feedback and scores are announced via `aria-live` politely.
- **Media (EdTech):** captions for all video, transcripts for audio, audio description or a text alternative for meaningful visuals, keyboard-operable players.
- **Reflow:** usable at 320px width and 200% / 400% zoom without horizontal scrolling for text content.

### 6.3 Testing pipeline

1. **Design time:** contrast plugins, focus-order and annotation kits (e.g. Indeed's or CVS's Figma a11y annotation kits) in every handoff.
2. **Unit/component:** `jest-axe` or `vitest-axe` in component tests; Storybook a11y addon running axe on every story.
3. **CI:** Playwright + `@axe-core/playwright` on key flows; fail the build on new serious/critical violations.
4. **Manual (each release of a component):** keyboard-only pass; screen readers NVDA + Firefox/Chrome (Windows), VoiceOver + Safari (macOS/iOS), TalkBack (Android); 200% zoom; Windows high-contrast/forced-colours mode.
5. **People:** usability sessions with disabled users at least once a year for core flows.
6. **Publish status:** each component's doc page shows its a11y status, known issues and the screen readers it was tested with (the approach GitHub Primer and GOV.UK use).

Automated tools catch only part of the issues; manual testing is mandatory for an EN 301 549 or VPAT claim.

### 6.4 Inclusive design beyond compliance

- Cognitive accessibility: plain language, consistent navigation, one task per screen for complex flows, clear progress indicators.
- Low-bandwidth and low-end devices: budget JS per component; offline-tolerant states for learners on mobile data.
- Localisation: support Indic scripts (taller line-heights for Devanagari, Tamil etc.), RTL (Arabic/Urdu), and text expansion of 30–40% (German).
- Neurodiversity: zeroheight's "design for a person with ADHD" guidance applies; avoid distracting motion, offer focus modes, chunk content.

## 7. Engineering implementation

Ship the system from one monorepo as a few independently versioned packages, with automated releases, visual regression and accessibility tests in CI, and codemods for every breaking change.

### 7.1 Reference stack (web, 2026)

| Concern | Recommended default | Notes |
| --- | --- | --- |
| Repo | pnpm workspaces + Turborepo (or Nx) | One repo for tokens, components, icons, docs, codemods |
| Language | TypeScript, strict mode | Types are part of the public API |
| Behaviour layer | Base UI or React Aria Components | See 5.2 |
| Styling | CSS custom properties from tokens + CSS Modules, vanilla-extract or Tailwind v4 mapped to tokens | Avoid runtime CSS-in-JS for performance and React Server Components compatibility |
| Build | tsup / Vite library mode; ESM first; `exports` map; side-effect-free for tree-shaking | Keep `react` as a peer dependency |
| Workbench & docs | Storybook 10 (CSF3, autodocs, MDX) | Also powers MCP for AI agents (section 13) |
| Unit/interaction tests | Vitest + Testing Library; Storybook interaction tests | Test behaviour, not implementation details |
| Accessibility tests | axe in Storybook + `vitest-axe`; Playwright + axe for flows | Fail CI on new violations |
| Visual regression | Chromatic, Percy or Playwright screenshots, per story, in light + dark | Catches unintended visual changes before release |
| Versioning | Changesets (semver, changelogs, release PRs) | pnpm's own docs point to Changesets for workspace versioning ([Steve Kinney](https://stevekinney.com/courses/enterprise-ui/versioning-and-release-management)) |
| Lint guardrails | Stylelint + ESLint plugins that ban raw values and deprecated components | Atlassian ships `@atlaskit/eslint-plugin-design-system` as an example |
| Usage analytics | `react-scanner` or a custom AST script; Figma library analytics | Feed adoption dashboards (section 10) |

### 7.2 Package structure

```text
design-system/
├─ packages/
│  ├─ tokens/        # DTCG *.tokens.json → CSS vars, TS, iOS, Android
│  ├─ icons/         # SVG source → React components + sprite
│  ├─ react/         # components (one folder each: Button/Button.tsx, .stories.tsx, .test.tsx, README.md)
│  ├─ patterns/      # optional: blocks/recipes (or a shadcn-style registry)
│  ├─ eslint-plugin/ # guardrails
│  └─ codemods/      # migrations per major version
├─ apps/
│  ├─ docs/          # documentation site
│  └─ storybook/
└─ .changeset/
```

### 7.3 Versioning and releases

- **Semver, strictly.** PATCH = bug fix; MINOR = new component, prop or token; MAJOR = anything that can break a consumer: removed or renamed props/tokens, changed default behaviour, visual changes large enough to break layouts, and dropped browser support.
- **Independent package versions** (tokens, icons, react) so a token minor can ship the same week as a component major ([Art of Styleframe](https://artofstyleframe.com/blog/design-system-versioning-changelogs/)).
- **Release cadence:** continuous patch/minor releases (weekly is common); at most 1–2 majors per year, announced a quarter ahead.
- **Changelogs written for humans:** what changed, why, who is affected, how to migrate, with before/after code.
- Version the Figma library in step with code and publish library updates with the same release notes.

### 7.4 Deprecation and migration

1. **Announce:** mark the token (`$deprecated` in DTCG) or prop/component as deprecated; emit a dev-only console warning with a link to the migration guide; add a lint rule that warns.
2. **Support both:** keep the old API working through at least one minor cycle (typically 3–6 months).
3. **Automate:** publish a codemod (jscodeshift or ast-grep) for mechanical changes; aim to migrate 80–95% mechanically ([HackerNoon playbook](https://sia.hackernoon.com/design-systems-dont-die-they-freeze-heres-the-migration-playbook)).
4. **Enforce gradually:** warn → block new usage in CI → set a budget per repo → remove in the next major.
5. **Help with the long tail:** monday.com shipped Vibe 3 across hundreds of micro-frontends using early warnings, codemods that cut migrations from days to minutes, and an MCP-backed AI assistant for ambiguous cases ([daily.dev summary](https://app.daily.dev/posts/how-to-ship-a-major-version-people-actually-upgrade-to-5zr9layyk)).

### 7.5 Performance budgets

- Per-component bundle budget checked in CI (size-limit); tree-shakable named exports; no barrel-file side effects.
- Lazy-load heavy components (rich-text editor, charts, video player, code editor).
- Server-render friendly: components work with React Server Components where possible; client-only parts marked explicitly.
- Test on a mid-range Android device on a throttled connection. That is your median learner in many markets.

### 7.6 Beyond the web

Tokens are the cross-platform contract. Generate Swift/Compose/Flutter values from the same DTCG source; implement native components in each platform's idiom (SwiftUI, Jetpack Compose) with the same names, variants and states as the web, and a shared spec page per component. Nathan Curtis's "Components as Data" (2025) recommends defining components independently of platforms for exactly this reason.

## 8. Design tooling and design-to-code parity

Figma should mirror the code, not compete with it: same names, same variants, same tokens, linked with Code Connect.

### 8.1 Figma library standards

- **Variables = tokens.** Primitive collection (hidden from publishing) → semantic collection with modes (Light, Dark, High contrast; Comfortable, Compact). Set variable **scopes** so a text-colour variable can't be applied to a fill.
- **Multi-brand:** use **extended collections**, which inherit changes from the parent system while keeping a brand's explicit overrides ([Figma Schema 2025](https://www.figma.com/blog/schema-2025-design-systems-recap/)).
- **Slots instead of detaching:** slots are placeholder containers inside components where designers add approved instances without detaching, and the system can restrict which instances a slot accepts ([Figma help](https://help.figma.com/hc/en-us/articles/35794667554839)). Use them for Card, Modal, List item, Table cell, Page header.
- **Property naming matches code props** exactly (`variant`, `size`, `isDisabled`), with the same allowed values.
- **Component descriptions** on every main component: what it's for, when not to use it, and a link to the docs page.
- **Library structure:** separate files for Foundations (variables, styles, icons), Core components, Patterns/templates, and per-product libraries that extend the core.
- **Publishing:** versioned release notes in Figma that match the code release; a "What's new" page in the file.
- **Review checklist** for any new Figma component: auto layout throughout, variables only (no raw hex), all states built, works with longest real content, dark mode checked, a11y annotations added. EightShapes' "Figma Component Review" checklist is a good model.

### 8.2 Connecting design and code

1. **Code Connect:** map each Figma component to its real code component so Dev Mode shows production snippets instead of auto-generated CSS ([Figma developers](https://developers.figma.com/docs/code-connect)).
2. **Figma MCP server:** gives AI coding tools the selected frame's components, variables and layout. Connections made in Code Connect are also exposed through MCP as design-system context ([Figma help](https://help.figma.com/hc/en-us/articles/35794667554839)). Figma lists drift detection between design and codebase as a key MCP use case ([Figma](https://www.figma.com/resource-library/figma-mcp-use-cases/)).
3. **Token sync:** push tokens from the repo to Figma variables (Tokens Studio, a custom script on the Variables REST API, or your token manager) on every token release.
4. **Parity audits each quarter:** compare Figma component inventory, props and states to Storybook; log gaps as backlog items.

### 8.3 Handoff standard

- Designs use only library components and variables; any one-off is labelled "custom" with a reason.
- Annotate interactions, focus order, headings, landmarks and responsive behaviour (use an a11y annotation kit).
- Link the Figma frame in the ticket; link the ticket in the frame.
- "Ready for dev" means all states, empty/error/loading screens and mobile layouts are present.

## 9. Documentation: system, content, planning and UI/UX design

Stale documentation is the pitfall Brad Frost names first for design system teams ([Storybook blog](https://medium.com/storybookjs/why-most-design-systems-implode-e01e55948cca)), and zeroheight's 2026 report flags documentation as a major pain point. Generate what you can from code (props, examples) and hand-write what only people know (when and why).

### 9.1 Every component page must include

1. **Summary:** one sentence on what it is and the problem it solves.
2. **Live example** + playground (Storybook embed) and Figma link.
3. **When to use / when not to use**, linking alternatives ("Use Toast for transient confirmation; use Alert for persistent page-level messages").
4. **Anatomy:** labelled diagram of parts and subcomponents.
5. **Variants, sizes, states**, each with a real-content example.
6. **Behaviour:** responsive rules, overflow and truncation, interaction details, motion.
7. **Content guidelines:** label length, capitalisation, tone, example microcopy.
8. **Accessibility:** keyboard map, screen-reader behaviour, ARIA used, what the consumer must still provide (e.g. a label), tested-with matrix.
9. **Do / Don't** pairs with images.
10. **API reference:** props table auto-generated from TypeScript, with JSDoc descriptions and defaults.
11. **Status and changelog:** `alpha | beta | stable | deprecated`, version introduced, last updated, owner.
12. **Related:** patterns that use it, similar components.

Atlassian publishes release phases for every component ([Atlassian](https://atlassian.design/get-started)); copy that idea so teams know what is safe to use.

### 9.2 Docs site structure

Get started (designers / developers / content) · Principles · Foundations · Tokens (searchable, with copy buttons) · Components · Patterns · Content · Accessibility · Contributing · Releases & migration guides · Support. Tooling choices: zeroheight, Supernova, a Storybook-based docs site, or a custom Astro/Next.js site. Pick one place and link everything else to it.

### 9.3 Write for humans and machines

- Keep usage rules in plain markdown next to the code (`Button/README.md` or `.mdx`) so they version with the component and can be fed to AI tools.
- Publish an `llms.txt` and per-section markdown, as Atlassian does ([llms.txt](https://atlassian.design/llms.txt)).
- Write rules as explicit, testable statements: "Use at most one primary Button per view" beats "Use primary buttons sparingly".

### 9.4 Content design guidelines (voice and tone)

- **Voice** (constant): clear, warm, confident, never condescending. For EdTech: encouraging and growth-oriented ("Not quite. Try looking at step 2 again" rather than "Wrong").
- **Tone** (varies with context): celebratory on success, calm and specific on errors, neutral in settings.
- **Mechanics:** sentence case for UI text; verbs on buttons ("Save changes", not "OK"); numbers as numerals; consistent terms in a glossary (course vs class; learner vs student; workspace vs organisation).
- **Error messages:** say what happened, why, and how to fix it, in that order; never blame the user.
- **Empty states:** explain what will appear and give the first action.
- **Inclusive language:** gender-neutral, plain English (aim for grade 6–8 readability for learner-facing copy), avoid idioms that don't translate.
- **Localisation:** externalise all strings; allow 30–40% expansion; support pluralisation and Indic/RTL scripts.

### 9.5 Planning and UI/UX design documentation: the document chain

Every feature moves through a short chain of documents, each answering one question and linking to the next. Keep product requirements and implementation detail in separate documents; mixing them into a hybrid PRD-spec blurs ownership and makes both harder to maintain ([Productboard](https://www.productboard.com/blog/product-spec-template/)). The stages follow the Double Diamond (Discover, Define, Develop, Deliver), plus Measure.

| Stage | Document | Question it answers | Owner | Lives in | Updated |
| --- | --- | --- | --- | --- | --- |
| Discover | Research plan + findings | What do users need, and what do we know? | Researcher / designer | Research repository | Per study; findings never edited, only added |
| Define | Product brief | Why this, why now, for whom, what outcome? | PM | Docs tool (Notion/Confluence/Claude Docs) | Until approved, then frozen |
| Define | PRD | What must the product do? Scope, requirements, success metrics | PM | Docs tool | Through delivery; changes logged |
| Define | Design brief | How will design approach it? Constraints, risks, design questions | Product designer | Same page as the PRD, or linked | Before design starts |
| Develop | Flows + wireframes + prototypes | What could it look like? | Designer | Figma (exploration pages) | Freely during exploration |
| Develop | Design decision records | Why did we choose this option? | Designer | Decision log in the docs tool or repo | New record per decision; never rewritten |
| Deliver | Design spec + annotated Figma | Exactly how does it look and behave? | Designer + engineer | Figma "Ready for dev" page + spec page | Until shipped, then becomes as-built |
| Deliver | Engineering spec / ADRs | How will we build it? | Tech lead | Code repo (`docs/`) | Through build |
| Measure | Release note + results review | Did it achieve the outcome? What next? | PM + designer | Docs tool, linked from the brief | 2–6 weeks after launch |

**Rule:** each document links up the chain (to the brief and PRD) and down (to Figma, tickets, PRs). Nobody should need to ask "where is the latest?".

### 9.6 The design brief (step between PRD and Figma)

Lattice's design team adds a design brief after the PRD and before design starts, because jumping straight from PRD to Figma tends to surface costly "gotcha" moments a few iterations in ([Lattice](https://design.lattice.com/articles/the-magic-of-planning-design-work)). Keep it to one or two pages:

```markdown
# Design brief: <feature>
Links: PRD · tickets · research · Figma
Owner: <designer> · Reviewers: PM, tech lead, content, a11y · Status: Draft | In review | Approved

1. Problem and users: who struggles with what today (with evidence)
2. Outcome: what changes for users and the business; success metrics
3. Scope: in / out / later
4. Constraints: technical, legal, accessibility, localisation, deadlines
5. Existing system coverage: components and patterns we will reuse; gaps
6. Key user flows and edge cases: happy path, empty, error, permissions, offline
7. Open design questions and risks
8. Plan: explorations, research/testing, review dates, handoff date
```

### 9.7 Research documentation

- **Research repository:** one searchable place (Dovetail, Notion, Condens or a docs folder) for every study: plan, participants (anonymised), raw notes, findings.
- **Atomic insights:** store each insight separately (observation → insight → evidence links → tags such as persona, journey stage, feature), so later teams can find it without reading whole reports.
- **Living artefacts:** personas or jobs-to-be-done, journey maps and a list of known usability issues, each with an owner and a "last validated" date.
- **Consent and privacy:** store recordings with consent; strip personal data from shared notes. For minors (EdTech), follow parental-consent rules.

### 9.8 Design spec: what a "Ready for dev" design must contain

1. Link to the brief, PRD and tickets; version/date and status.
2. User flow diagram covering happy path and every branch.
3. Screens for all states: default, loading, empty, error, partial data, permission-denied, success.
4. Responsive layouts: mobile, tablet, desktop, and behaviour between breakpoints.
5. Interaction notes: what happens on click/hover/focus, transitions, validation rules, timeouts.
6. Accessibility annotations: heading levels, landmarks, focus order, accessible names, live announcements.
7. Content: final copy (or marked placeholders), string keys, truncation and long-text rules.
8. Design system usage: components and tokens used; any custom element marked and justified (with an RFC link if it should become a system component).
9. Analytics events to track, matching the PRD's success metrics.
10. Open questions with owners and due dates.

### 9.9 Design decision records (DDRs)

Borrow Architecture Decision Records from engineering. Microsoft's engineering playbook keeps a decision log, a markdown table summarising each decision with links to the full records, so decisions stay findable as team members change ([Microsoft](https://microsoft.github.io/code-with-engineering-playbook/design/design-reviews/decision-log/)). Martin Fowler notes the same lightweight decision-record idea works well outside software architecture ([martinfowler.com](https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html)).

- Write a DDR for decisions that are costly to reverse or will be questioned later: navigation model, a new pattern, removing a feature, an accessibility trade-off, a choice that contradicts research.
- Status: Proposed → Accepted → Deprecated or Superseded. An accepted record is never rewritten; a change creates a new record that references the old one ([TechTarget](https://www.techtarget.com/it-infrastructure/tip/8-best-practices-for-creating-architecture-decision-records)).

```markdown
# DDR-014: Use a side panel, not a modal, for lesson notes
Date: 2026-11-29 · Status: Accepted · Deciders: <names> · Supersedes: DDR-009

Context: learners need to read the lesson while writing notes; modals hid the content.
Options: (1) modal (2) side panel (3) separate page
Decision: side panel, collapsible, keyboard shortcut N.
Evidence: usability test round 3 (5/6 participants), analytics on modal abandonment.
Consequences: new Drawer variant needed; mobile uses a bottom sheet.
Links: brief · Figma frame · ticket
```

### 9.10 Figma file organisation

Figma's own guidance is to build structure from the organisation level down to pages, sections and layers inside a file ([Figma best practices](https://www.figma.com/best-practices/team-file-organization/)).

- **Teams and projects:** one team per product area; projects for `Design system`, `Explorations`, `In progress`, `Shipped (as-built)`, `Archive`.
- **File naming:** `[Product] – [Feature] – [Ticket ID]`, e.g. `LMS – Gradebook export – EDU-412`.
- **Cover page** with feature name, status, quarter, owner and links to the PRD and Slack channel. Status badges: Exploring · In review · Ready for dev · In build · Shipped · Archived.
- **Standard pages:** Cover · Brief and links · Research · Flows · Explorations · Ready for dev · Prototype · Decision notes · Archive.
- **Per-screen labels:** each screen named `Flow / Step / State` (e.g. `Export / Choose format / Error`) with its own status badge, so a flow's state is readable at a glance.
- **Keep exploration and final apart:** only approved screens go on "Ready for dev"; old options move to Archive, never mixed in.
- **Branching** for large changes to shipped designs; merge after review, so the main file always matches production.
- **After launch:** update the file to match what actually shipped ("as-built"); this becomes the starting point for the next iteration.

### 9.11 Maintaining documentation

Good UX documentation keeps teams informed and builds trust with stakeholders, but it should stay lean so teams aren't overwhelmed ([NN/g](https://www.nngroup.com/articles/lean-agile-documentation/)).

**Rules**

1. **One source of truth per fact.** Link, don't copy. Requirements live in the PRD; visuals live in Figma; decisions live in the decision log.
2. **Every document has an owner, a status and a "last reviewed" date** at the top.
3. **Docs change with the work:** a ticket or PR that changes behaviour updates the spec in the same piece of work. "Docs updated" is part of the definition of done.
4. **Freeze, don't edit, history:** approved briefs, research findings and accepted DDRs are not rewritten; add a new version or record.
5. **Archive aggressively:** anything stale is moved to Archive with a note pointing to its replacement, rather than deleted or left to confuse.
6. **Write for search and for AI:** clear titles, consistent terms from the glossary, markdown where possible.

**Maintenance cadence**

| Cadence | Activity | Owner |
| --- | --- | --- |
| Every ticket / PR | Spec and Figma updated with the change; links checked | Designer + engineer |
| Every release | Release note written; Figma moved to "Shipped" and updated to as-built | PM + designer |
| Monthly | Decision log review; open questions closed or reassigned | Design lead |
| Quarterly | Documentation audit: stale pages archived, owners confirmed, research repository tagged, personas/journeys re-validated | Design ops / DS team |
| Yearly | Review the document templates themselves | Design leadership |

## 10. Governance, contribution and operating model

Have a funded central team that owns architecture, core components and tooling, and add community contribution gradually. Nathan Curtis now advises "Don't choose federated. Instead, add federated. Gradually." ([Curtis](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542)).

### 10.1 Team models

| Model | How it works | Works when | Fails when |
| --- | --- | --- | --- |
| Solitary | One product team's library is shared with others | Very early; one product | Other teams' needs are ignored |
| Centralized | Dedicated DS team builds and supports the system | Default for most orgs | Team becomes a bottleneck or loses touch with products |
| Federated (alone) | Product designers/devs maintain it part-time | Almost never on its own | Everyone has "real" work; system stalls |
| Hybrid / cyclical | Central core + federated contributors, as Salesforce described ([Jina Anne](https://medium.com/salesforce-ux/the-salesforce-team-model-for-scaling-a-design-system-d89c2a2d404b)) | Growing orgs with several products | Contribution path is unclear or slow |

**Minimum viable team** for a SaaS/EdTech company with 3–6 product squads: 1 product designer (systems), 1–2 front-end engineers, a part-time content designer and accessibility specialist, and a product owner (often the design lead). Zeroheight's 2026 data shows 61% of teams feel understaffed, so make the staffing case early using adoption and time-saved metrics.

### 10.2 Contribution flow

&#91;embedded content: contribution flow · 2 decisions, 1 review loop\]

GOV.UK's community rule "start with what exists" is the first gate. Brad Frost's advice is to assume a component is a one-off until a different team meets the same need ([uxdesign.cc](https://uxdesign.cc/the-underrepresented-struggles-of-design-system-management-aeda5d930f62)), and not to rush system work to meet product deadlines ([Brad Frost](https://bradfrost.com/?p=20042)).

**Contribution types and who approves:**

| Type | Example | Approver | Typical turnaround |
| --- | --- | --- | --- |
| Fix | Bug, typo, a11y defect | Any DS maintainer | Days |
| Enhancement | New prop/variant on an existing component | DS designer + engineer | 1–2 sprints |
| New component or pattern | Proposal with evidence from 2+ teams | DS team review (RFC) | 1 quarter |
| Token / foundation change | New colour role, spacing change | DS lead + brand/design leadership | Planned release |

### 10.3 Rituals and support

- **Support channel** (`#design-system`) with an SLA (e.g. first response within one working day).
- **Weekly office hours** and a **monthly DS review** where product teams demo what they built and raise gaps.
- **RFC template:** problem, users affected, evidence (screens from 2+ products), proposed API, a11y considerations, alternatives considered.
- **Release notes** in Slack/email with every release; quarterly roadmap shared with product leadership.
- **Onboarding:** a 60-minute course for new designers/engineers plus a starter repo/template.
- **Champions:** one designer and one engineer per product squad as the federated link.

### 10.4 Measuring success

Usage and coverage are different: usage is how often system parts appear, coverage is how much of the interface they account for ([REI Cedar](https://www.designsystemscollective.com/measuring-design-system-adoption-building-a-visual-coverage-analyzer-b5d9ae410d42)). Track both, and add outcomes.

| Category | Metric | Source | Target example |
| --- | --- | --- | --- |
| Adoption | % of product repos on the latest major | package.json scan | 90% within 6 months of a major |
| Coverage | % of rendered UI built from DS components | Code scan (Omlet, react-scanner) or visual coverage | 80%+ on new features |
| Token health | Hard-coded colour/space values per KLOC | Stylelint report | Falling every quarter |
| Design usage | Library inserts and detach rate per component | Figma library analytics | Detach rate under 10% |
| Quality | Open a11y violations; visual regressions per release | axe CI, Chromatic | Zero critical a11y issues |
| Speed | Time from design to shipped feature; PR size for UI work | Jira / Git | Trending down |
| Satisfaction | Quarterly NPS/CSAT survey of designers and engineers | Survey | Above +30 |

A detach is a signal, not a verdict: review high-detach components for missing variants or slots.

## 11. SaaS and EdTech patterns

The core system is the same for both kinds of product. What differs is the pattern layer on top: SaaS needs dense data, admin and multi-tenant patterns; education needs learning-specific semantics, feedback and motivation patterns.

### 11.1 Learning from an EdTech leader: Khan Academy Wonder Blocks

- Before Wonder Blocks, Khan Academy had over 50 kinds of buttons and links, several conflicting inaccessible colour systems and more than 50 type styles ([Wix interview with May-Li Khoe](https://www.wix.com/studio/blog/category/development/may-li-khoe-design-interview)). Engineers estimate they now develop around 20% faster with the system ([designsystems.com](https://www.designsystems.com/about-wonder-blocks-khan-academys-design-system-and-the-story-behind-it/)).
- Their 2025 colour rebuild split tokens into three **domains: Core, Learning and Component** ([Khan Academy blog](https://blog.khanacademy.org/how-we-rebuilt-khan-academys-color-system-from-the-ground-up)). **Adopt this idea:** keep a separate `learning.*` token domain for meaning that only exists in education (correct, incorrect, hint, mastery levels, skill progress), so it never collides with generic `status.*` tokens.

### 11.2 SaaS pattern library

| Pattern | Key standards |
| --- | --- |
| App shell | Top bar (workspace switcher, search, help, notifications, profile) + collapsible side nav; remember collapsed state; skip link to main content |
| Onboarding | Checklist with progress, empty states that teach, contextual tours that can be dismissed and resumed; never block the product behind a tour |
| Data tables | Sticky header, sortable columns with `aria-sort`, row selection + bulk actions bar, column visibility, pagination or virtualisation, density toggle, loading skeleton, empty and "no results for filters" states |
| Filters & search | Filter bar with chips showing active filters and a "Clear all"; URL reflects state so views are shareable |
| Forms & settings | Single-column forms; inline validation on blur; error summary at top on submit; sticky save bar for long settings pages; unsaved-changes warning |
| Dashboards | KPI cards with comparison period; charts with accessible data tables; consistent date-range picker; time zones explicit |
| Billing & plans | Plan comparison table, usage meters with thresholds, clear upgrade/downgrade consequences; confirm destructive actions |
| Permissions | Show disabled actions with an explanation tooltip rather than hiding them; role badges; audit log pattern |
| Notifications | Toast (transient), banner (system-wide), inbox (persistent); user-controlled preferences per channel |
| Multi-tenant theming | Tenant logo + one brand colour mapped to semantic tokens with automatic contrast checks; never let tenants break accessibility |
| Destructive actions | Confirmation dialog naming the object ("Delete 'Q3 Report'?"), type-to-confirm for irreversible bulk actions, undo toast where possible |

### 11.3 EdTech pattern library

| Pattern | Key standards |
| --- | --- |
| Course / lesson card | States: locked, available, in progress, completed; progress shown as text and bar; estimated time; a variant model like this lets product teams assemble learning paths without new components ([Figma forum](https://forum.figma.com/showcase-your-work-14/designing-a-distraction-free-learning-flow-for-an-education-app-our-figma-process-lessons-learned-56460)) |
| Learning path / curriculum map | Linear and branching paths; current position obvious; keyboard and screen-reader navigable (list semantics, not just a drawing) |
| Lesson player (focus mode) | Minimal chrome, clear exit, progress through the lesson, next/previous, autosave; video with captions, transcript, speed control and keyboard shortcuts |
| Question types | Multiple choice, multi-select, short answer, numeric, drag-and-drop (with a non-drag alternative), matching, ordering, code. One shared `Question` shell: prompt, media, answer area, hint, check, feedback |
| Answer feedback | Correct/incorrect shown with icon + text + colour (never colour alone), announced via `aria-live`, explanation available, encouraging tone, retry allowed |
| Hints and scaffolding | Progressive hints (nudge → worked step → solution); hint usage visible to teachers where relevant |
| Timed assessments | Visible timer that can be hidden; warnings before expiry announced to screen readers; extended-time accommodations configurable per learner |
| Progress and mastery | Mastery levels with distinct shapes/labels; skill progress bars; streaks and XP if used, tied to real learning milestones, not clicks |
| Celebration | Short, skippable, reduced-motion-safe micro-interactions; celebrate small, frequent wins |
| Teacher / admin views | Class roster tables, assignment builder, gradebook grid (keyboard-navigable grid pattern), student detail drawer, bulk messaging |
| Parent / guardian views | Plain-language summaries, privacy-first defaults |
| Math and science content | MathJax/KaTeX with accessible MathML output; accessible charts and diagrams with text descriptions |

### 11.4 Audience modes

If you serve both young learners and adults or teachers, use a **theme or density mode**, not a separate system: larger type and touch targets, simpler language, friendlier illustration and more celebration for younger learners; compact, data-dense layouts for teachers and admins. Same components, different token modes.

### 11.5 Responsible engagement

Gamification must support learning, not exploit attention: no dark patterns, no punitive streak loss, no manipulative timers, and age-appropriate defaults. In India, the DPDP Act 2023 sets extra obligations for children's data, so design consent and parental flows as system patterns rather than one-off screens.

## 12. Common pitfalls and anti-patterns

Most design systems fail at adoption and upkeep, not at component quality. These are the failures practitioners report most often, with the fix for each.

| Pitfall | What it looks like | Fix |
| --- | --- | --- |
| Building in a vacuum | Beautiful library nobody asked for; no product-market fit ([Rangle](https://rangle.io/blog/design-systems-adoption-pitfalls-and-recommendations)) | Audit real screens; build for a pilot product team first; ship what they need next sprint |
| Starting with complex components | Months on a data grid before tokens exist | Start with tokens and propagate them, then core components; Rangle notes tokens are a light lift with high impact |
| Overengineering | Every possible variant built "just in case" | Brad Frost: assume a component is a one-off until a second team needs it |
| "Don't put crap in the system" | Rushed, product-deadline components promoted into the core | Separate "product" and "system" layers; promote only after review ([Brad Frost](https://bradfrost.com/?p=20042)) |
| Prop explosion | `Card` with 40 props and boolean toggles | Lean API + slots and compound components (section 5.4) |
| Design–code drift | Figma and code names, variants and states differ | Code Connect, shared naming, quarterly parity audits |
| Stale documentation | Docs describe last year's API | Generate API docs from code; docs updated in the same PR as the change |
| Tokens named by appearance | `color-blue-button` breaks with rebranding/dark mode | Semantic, role-based naming (section 3.2) |
| Primitives used directly | Product code full of `blue.600` | Lint rule: only semantic tokens allowed outside the tokens package |
| Federated with no core team | Volunteers "own" it; the system stalls ([Curtis](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542)) | Funded central team; federated contribution added gradually |
| Wrong stack for consumers | React-only kit for teams on Angular/Vue; silent abandonment ([uxdesign.cc](https://uxdesign.cc/how-design-systems-fail-956689df75f3)) | Research consumers' stacks first; framework-agnostic tokens; web components if needed |
| Breaking changes without migration | Teams pin old versions forever | Deprecation policy + codemods + support (section 7.4) |
| Accessibility bolted on later | Audit finds hundreds of issues just before a university deal | a11y in the definition of done and CI from component #1 |
| Copy-in code drift | Every repo has its own patched Button | Own registry or package for the core; track forks |
| Measuring vanity metrics | "We have 80 components" | Measure coverage, adoption, quality and speed (section 10.4) |
| No marketing | Teams don't know the system exists | Launch plan, release notes, demos, champions, onboarding course |
| Shadow AI | Agents generating UI outside the system | Make the system machine-readable and connect it to agents (section 13) |

**Rule:** do a pitfall review every six months against this table and record which ones you see.

## 13. Emerging practices (2025–2026)

The biggest shift is that design systems now serve two audiences, people and AI agents. A system that agents can read and are constrained to use is becoming the main defence against inconsistent, inaccessible AI-generated UI.

### 13.1 The data

Zeroheight's State of AI in Design Systems 2026 (123 practitioners) found 82% of teams use AI in some form and 48% already run an MCP server. Only 17% rate their documentation as "very AI-ready", and 59% report UI being built outside the design system ([zeroheight](https://zeroheight.com/resources/state-of-ai-in-design-systems/)). Their headline advice: documentation first, MCP second, quality over adoption.

### 13.2 Make the system AI-ready

1. **Constrain generation to the system.** Brad Frost describes the "DS+AI" workflow where the AI is deliberately limited to high-quality design-system materials, unlike vibe coding ([Brad Frost](https://bradfrost.com/blog/post/agentic-design-systems-in-2026/)).
2. **Expose component metadata via MCP.** Storybook 10.3+ generates a components manifest (names, descriptions, props, examples) from stories and types, and its MCP server lets agents reuse real components and run component and accessibility tests to fix their own mistakes ([Storybook 10.3](https://storybook.js.org/blog/whats-new/storybook-10-3/)). Figma's MCP server plus Code Connect supplies design context and code mappings.
3. **Write descriptions for machines.** JSDoc on every prop, `$description` on every semantic token, explicit usage rules in markdown, and an `llms.txt` index. Atlassian ships an agent skill and MCP workflows for its system ([Atlassian llms.txt](https://atlassian.design/llms.txt)).
4. **Components and examples as data.** Nathan Curtis's recent work ("Components as Data", "Component Examples as Data") argues for platform-independent component definitions and curated examples that serve both designers and machines.
5. **Guardrails stay on.** Lint rules, a11y tests and visual regression apply to AI-written code exactly as to human code. Treat agent output as a contribution that goes through review.
6. **Use AI on the system itself:** draft docs (the area where teams are most satisfied with AI), audit token usage, find drift between Figma and code, write codemods, and triage support questions.

### 13.3 Other trends to adopt

- **DTCG 2025.10 tokens** as the interchange format across tools; Style Dictionary v5 and token managers now export it by default.
- **OKLCH colour** and P3 wide-gamut support in palettes.
- **Slots and composition** replacing boolean/visibility props in both Figma and code.
- **Headless behaviour layers** (Base UI, React Aria) under custom styling; web components for multi-framework estates.
- **Multi-brand by default** through token modes and Figma extended collections.
- **Container queries** for truly reusable responsive components.
- **Accessibility tightening:** WCAG 2.2 in EN 301 549 v4.1.1; ADA Title II in US education; IS 17802 conformance rules moving forward in India. WCAG 3 is still a draft; watch it, don't build to it yet.

### 13.4 What not to over-invest in yet

Fully AI-generated design (zeroheight measured a net satisfaction of −53 for design generation), auto-generated component libraries, and APCA-only contrast compliance. These are promising, but not yet reliable enough to base standards on.

## 14. Implementation roadmap and checklists

Plan for 12 months with one pilot product team; each phase ends at a gate the pilot must pass before the next one starts.

&#91;embedded content: 12-month roadmap · 4 phases, 3 gates\]

Adjust the timing to your team size; with one designer and one engineer, stretch each phase by about 50%.

### 14.1 Phase checklists

**Phase 0: Discover (weeks 0–4)**

- [ ] Screenshot inventory of every unique button, input, colour, type style and spacing value across products
- [ ] Interview 3–5 product teams: stack, pain points, deadlines
- [ ] Choose a pilot product and name a designer + engineer champion there
- [ ] Draft 5–7 principles and get leadership sign-off
- [ ] Decide tech stack (section 7.1) and package vs. registry model (5.3)
- [ ] Define success metrics and baseline them (10.4)

**Phase 1: Foundations (months 1–3)**

- [ ] Primitive + semantic tokens in DTCG JSON; light and dark themes
- [ ] Style Dictionary build to CSS variables, TS and (if needed) mobile
- [ ] Figma variables synced from the repo; scopes set
- [ ] Type scale, spacing scale, grid, elevation, motion, icon set documented
- [ ] Stylelint/ESLint rules banning raw values
- [ ] Pilot product migrated to tokens

**Phase 2: Core library (months 3–6)**

- [ ] Primitives + the first 15–20 components from section 5.6, each meeting the definition of done below
- [ ] Storybook with autodocs, a11y addon, interaction tests, visual regression in CI
- [ ] Docs site live with Get started, Foundations, Components, Contributing
- [ ] Changesets releases; first stable 1.0
- [ ] Code Connect mappings for every component
- [ ] Pilot ships a real feature built on the system

**Phase 3: Scale (months 6–12)**

- [ ] SaaS and EdTech pattern libraries (section 11)
- [ ] Contribution model, RFC template, office hours, champions
- [ ] Adoption dashboard live; quarterly satisfaction survey
- [ ] Storybook MCP / Figma MCP connected; `llms.txt` published
- [ ] VPAT / ACR drafted from component a11y status
- [ ] Roll out to the remaining product teams in priority order

### 14.2 Component definition of done

- [ ] Real use case from 2+ places (or a core primitive)
- [ ] Figma component: variables only, all states, slots where useful, description, Code Connect
- [ ] Code: typed, lean API, uses semantic tokens only, forwards refs, no business logic
- [ ] All states from section 5.5 work, including dark mode, RTL, 200% zoom and long content
- [ ] WCAG 2.2 AA: keyboard, focus, names/roles/states, contrast, target size; manual screen-reader pass
- [ ] Tests: unit/interaction, axe, visual regression in light + dark
- [ ] Docs page complete (section 9.1); JSDoc on every prop
- [ ] Changeset added; changelog written for humans
- [ ] Reviewed by DS designer, DS engineer and (for new components) an accessibility reviewer

### 14.3 Pull request checklist for product teams using the system

- [ ] No hard-coded colours, spacing, font sizes, radii or shadows
- [ ] Uses system components; any custom component is labelled and has an issue linking to it
- [ ] Empty, loading and error states implemented
- [ ] Keyboard and screen-reader checked on the changed flow
- [ ] Copy follows content guidelines; all strings externalised

## 15. Sources and further reading

**Standards and regulation**

- [W3C DTCG: Design Tokens spec reaches first stable version (Oct 2025)](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) · [Design Tokens Technical Reports 2025.10](https://www.designtokens.org/tr/2025.10/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Level Access: European Accessibility Act overview](https://www.levelaccess.com/compliance-overview/european-accessibility-act-eaa/) · [accessibility.works: SaaS and EN 301 549](https://www.accessibility.works/blog/saas-eaa-compliance-european-accessibility-act-en-301-549-requirements/)
- [Acquia: ADA Title II deadline extended for higher education](https://www.acquia.com/blog/higher-ed-has-new-compliance-deadline-your-web-governance-ready)
- [IndiaLaw LLP: Draft RPwD (Amendment) Rules 2026](https://www.mondaq.com/india/compliance/1824050/the-new-accessibility-conformance-regime-key-takeaways-from-the-draft-rpwd-amendment-rules-2026) · [Deque: SEBI accessibility circular](https://www.deque.com/blog/sebi-sets-a-new-standard-for-digital-accessibility-in-finance-in-india/)

**Practitioners**

- Nathan Curtis: [Naming Tokens in Design Systems](https://nathanacurtis.substack.com/p/naming-tokens-in-design-systems-9e86c7444676) · [The Fallacy of Federated Design Systems](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542) · [Configuration Collapse](https://nathanacurtis.substack.com/p/configuration-collapse) · [Subcomponents](https://nathanacurtis.substack.com/p/subcomponents-753ce9f6600a)
- Brad Frost: [Agentic Design Systems in 2026](https://bradfrost.com/blog/post/agentic-design-systems-in-2026/) · [Don't put crap in the design system](https://bradfrost.com/?p=20042) · [Why most design systems implode](https://medium.com/storybookjs/why-most-design-systems-implode-e01e55948cca)
- Jina Anne: [The Salesforce Team Model for Scaling a Design System](https://medium.com/salesforce-ux/the-salesforce-team-model-for-scaling-a-design-system-d89c2a2d404b)
- [Always Twisted: Design token naming conventions](https://www.alwaystwisted.com/articles/design-token-naming-conventions)
- [Utopia: fluid type and space with clamp()](https://utopia.fyi/blog/clamp/)
- [Canonical: Generating accessible palettes inspired by APCA](https://canonical.com/blog/generating-color-palettes-for-design-systems-inspired-by-apca)

**Industry research**

- [zeroheight: State of AI in Design Systems 2026](https://zeroheight.com/resources/state-of-ai-in-design-systems/) · [DSR 2026 staffing findings](https://watch.getcontrast.io/register/zeroheight-design-systems-report-2026-we-need-more-people) · [DesignRush on DSR 2026 adoption](https://news.designrush.com/design-system-adoption-sequencing)
- [REI Cedar: usage vs. coverage](https://www.designsystemscollective.com/measuring-design-system-adoption-building-a-visual-coverage-analyzer-b5d9ae410d42)
- [Rangle: adoption pitfalls](https://rangle.io/blog/design-systems-adoption-pitfalls-and-recommendations)

**Reference systems**

- [GOV.UK design principles](https://www.gov.uk/design-principles) · [GOV.UK community principles](https://design-system.service.gov.uk/community/community-principles)
- [Atlassian Design System](https://atlassian.design/get-started/about-atlassian-design-system) · [Atlassian llms.txt](https://atlassian.design/llms.txt)
- [Shopify Polaris foundations](https://polaris.shopify.com/foundations)
- [Adobe Spectrum design data taxonomy](https://opensource.adobe.com/spectrum-design-data/spec/taxonomy/)
- Khan Academy Wonder Blocks: [colour system rebuild](https://blog.khanacademy.org/how-we-rebuilt-khan-academys-color-system-from-the-ground-up) · [story behind it](https://www.designsystems.com/about-wonder-blocks-khan-academys-design-system-and-the-story-behind-it/)

**Tooling**

- [Storybook 10.3 MCP for React](https://storybook.js.org/blog/whats-new/storybook-10-3/) · [Storybook manifests](https://storybook.js.org/docs/ai/manifests)
- [Figma Code Connect](https://developers.figma.com/docs/code-connect) · [Figma slots and extended collections](https://help.figma.com/hc/en-us/articles/35794667554839) · [Figma MCP use cases](https://www.figma.com/resource-library/figma-mcp-use-cases/)
- [Style Dictionary](https://styledictionary.com/) · [zeroheight: migrating to Style Dictionary v5 and DTCG](https://help.zeroheight.com/hc/en-us/articles/48049028236187)
- [Untitled UI: Base UI vs React Aria (2026)](https://www.untitledui.com/blog/base-ui-vs-react-aria)
- [monday.com Vibe 3 migration lessons](https://app.daily.dev/posts/how-to-ship-a-major-version-people-actually-upgrade-to-5zr9layyk)
