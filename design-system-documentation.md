# Master Guide: Design System Documentation & Governance

Unified operational blueprint, reference framework, and machine-readable contract for generating documentation across the TrustedHousesitters design system. Covers structural descriptions, automated validation parameters, and behavioral usage guidelines for three layers: Tokens, Components, and Patterns.

---

## 1. Core Philosophy & System Architecture

Documentation must prioritize semantic intent and cognitive ergonomics over superficial aesthetics.

- **Tokens (Visual DNA):** Enforce meaning and theme stability over raw values.
- **Components (Functional Blocks):** Map interface elements to user interaction, state integrity, and strict accessibility rules.
- **Patterns (User Journeys):** Govern multi-component flow sequence, task load index, and defensive design states.

### Architectural Boundaries & Token Hierarchy

| Token Tier | Definition | Usage Rule |
|---|---|---|
| **Tier 1: Global / Options** | Raw values mapped to generic names (e.g., `blue-500`, `scale-16`). | Never use directly in product or component code. |
| **Tier 2: Alias / Semantic** | Purpose-driven names mapped to Tier 1 (e.g., `color.text.primary`). | Always use for generic layouts, typography, and standard text. |
| **Tier 3: Component** | Scoped to a single component (e.g., `button.primary.background`). | Only use inside that specific component's definition. |

---

## 2. Token Documentation Protocol

### A. Machine-Readable Schema (Figma MCP & Descriptions)

Every design token must have a description that functions in both the Figma Inspect panel and the Figma MCP validator. Focus on intent, not value.

```
[Intent sentence — one line, active voice, value-agnostic]

Use for: [Specific surfaces, states, or elements where this token applies]
Pair with: [Tokens that must or should accompany this one]
Avoid: [States, surfaces, or elements where this token must not be used]
```

**Examples**

`interactive/default` — Background fill for the primary CTA in its resting state. Use for primary button backgrounds (default state only), active tab fills, and selected list item backgrounds. Pair with `text/inverted` for button labels and `border/focus` for the keyboard focus ring. Avoid hover, pressed, or disabled states, and do not use for secondary or ghost buttons.

`border/focus` — Keyboard focus ring applied to every interactive element across all surfaces. Use for the 2px outline on focused buttons, inputs, links, and custom interactive elements, always rendered as a 2px solid ring with a 3px outer glow. Pair with any interactive element that receives keyboard focus, applying at 35% alpha for the outer glow. Avoid non-focus decorative borders, and never omit on interactive elements as this is the sole visible focus indicator.

### B. Usage Guidelines Formulas

- **Do:** `[Action Verb]` + `[Exact Token Name]` + `[Specific UI Context]` + `[Target Outcome / Benefit]`
- **Don't:** `[Avoid Verb]` + `[Exact Token Name]` + `[Forbidden Action / Context]` + `[Negative Consequence / Breakage]`

### C. Domain Guidelines & Failure Modes

**Color — Guard Semantics**

Always match text/icon color tokens with approved background tokens to ensure light/dark theme stability and WCAG AA compliance.

- **Do:** Use `color.background.surface-elevation-1` for card containers to ensure proper separation from the canvas background in dark themes.
- **Don't:** Use `color.palette.neutral-100` as a hardcoded background fill — this blinds users when they switch to dark mode.

**Spacing — Prevent Value-Matching**

Differentiate structural/layout spacing from internal component padding. Never add tokens together mathematically to eyeball an undeclared value.

- **Do:** Use `space.layout.lg` exclusively for the margins between top-level content sections.
- **Don't:** Combine `space.inline.md` and `space.inline.xs` to patch together a custom layout gap.

**Typography — Enforce Scale Integrity**

Treat typographic tokens as composite structures: font-size, line-height, letter-spacing, and font-weight combined.

- **Do:** Apply the complete `typography.heading.lg` token stack to page titles to ensure line-height scales correctly with font-size.
- **Don't:** Manually override the font-weight of `typography.body.md` to create a faux bold heading; use `typography.body.md-bold` instead.

**Elevation & Shadows — Spatial Reality**

Match perceived depth with actual architectural stacking order.

- **Do:** Use `elevation.shadow.high` strictly for temporary, high-context floating elements like Modals, Dialogs, or Context Menus.
- **Don't:** Use `elevation.shadow.high` on standard static cards — it creates false visual importance.

---

## 3. Component Documentation Protocol

### A. Machine-Readable Schema & Storybook JSDoc

Components use a strict subject–verb–object template. These labeled fields act as an execution contract for Storybook parsing and Figma MCP rendering.

```
[One-sentence definition — what the component is and the action it enables]

Use when: [Decision rule for choosing this component over alternatives]
Instead use: [Preferred alternative and when to reach for it]
Behavior: [Non-visual traits — keyboard, ARIA role, responsive scaling, state transitions]
Props: [Key props that meaningfully change appearance or behavior, in code ticks]
Tokens: [Semantic tokens consumed by this component, comma-separated]
```

**JSDoc Implementation Format**

Wrap the schema in a JSDoc block directly above the component export:

```typescript
/**
 * A Button triggers an immediate action or navigates the user to a new page.
 *
 * Use when: One primary action exists per view and it must be immediately visible.
 * Instead use: A Link when navigation is the only outcome; a Segmented Control when selecting between states.
 * Behavior: Keyboard-activated via Enter or Space. role="button". Disabled state removes from tab order and suppresses events.
 * Props: `variant` (primary | secondary | ghost | destructive), `size` (sm | md | lg), `isLoading`, `isDisabled`.
 * Tokens: interactive/default, interactive/default-hover, text/inverted, border/focus.
 */
```

### B. Usage Guidelines Formulas

- **Do:** `[Action Verb]` + `[Exact Component Name]` + `[Specific Layout/User Context]` + `[UX / Accessibility Benefit]`
- **Don't:** `[Avoid Verb]` + `[Exact Component Name]` + `[Forbidden Layout / Misuse Pattern]` + `[Negative UX / Accessibility Impact]`

### C. Domain Guidelines & Interaction Rules

**Action Components — Button, Link, IconButton**

Maintain semantic purity: Buttons trigger actions or state changes; Links alter URLs.

- **Do:** Use a single Primary Button per view or page block to anchor the primary call to action.
- **Don't:** Place two Primary Buttons side-by-side — this creates visual friction and analysis paralysis.

**Form Inputs — TextInput, Select, Radio, Checkbox**

Let item density dictate choice selection architecture.

- **Do:** Use RadioButtons for 5 or fewer mutually exclusive options so the user can compare choices at a glance.
- **Don't:** Use a Select dropdown for binary Yes/No choices; use a single Checkbox or a Switch instead.

**Overlays & Feedback — Modal, Toast, AlertBanner**

Tier layout components by how aggressively they disrupt the user journey.

- **Do:** Use a non-disruptive, auto-dismissing Toast to confirm background actions like "Draft saved successfully".
- **Don't:** Use an inline AlertBanner inside a form for field-specific validation errors; attach the error directly beneath the input instead.

### D. State & Variant Enforcement Boundaries

- **Disabled State:** Never implement without an accessible tooltip or contextual messaging explaining how to unlock the element.
- **Loading State:** Always replace label text with a spinner or skeleton structure to prevent duplicate form submissions.
- **Focus State:** Never suppress, alter, or remove the native `:focus-visible` ring via custom CSS.

---

## 4. Pattern Documentation Protocol

### A. Operational Mindset

Patterns define continuous user flow, journey sequence, and layout logic. Documentation must zoom out from individual elements to cover cognitive load optimisation (NASA-TLX principles) and asynchronous orchestration.

### B. Usage Guidelines Formulas

- **Do:** `[Action Verb]` + `[Exact Pattern Name]` + `[Specific User Flow / Objective Context]` + `[UX Optimisation / Conversion Benefit]`
- **Don't:** `[Avoid Verb]` + `[Exact Pattern Name]` + `[Forbidden Flow Pattern / Interruption]` + `[User Friction / Conversion Drop-off]`

### C. Domain Guidelines & Flow Logic

**Data Entry & Forms — Validation Pattern**

Handle trigger boundaries with care.

- **Do:** Use inline validation after the user leaves a field (`onBlur`) to provide real-time, non-disruptive feedback.
- **Don't:** Trigger validation errors while the user is actively typing their first character — this creates artificial input anxiety.

**Search, Filtering & Sorting**

Preserve visual state tracking.

- **Do:** Display applied filters as dismissible Chips directly above the results grid so users always understand why their dataset is modified.
- **Don't:** Hide active filters inside a closed dropdown — users will assume missing results represent a system bug.

**Zero-Data States — Empty State & Initial Loads**

- **Do:** Include a clear primary CTA in the Empty State to direct the user toward the immediate next step.
- **Don't:** Display a passive illustration and text saying "No data found" — this leaves the user stranded.

**Destructive / High-Risk Actions — Off-Ramp Pattern**

- **Do:** Require users to type the specific name of an asset when executing permanent, irreversible deletions.
- **Don't:** Rely on a single-click confirmation Dialog for high-risk deletions — users frequently click through prompts without reading them.

### D. Lifecycle & Flow State Boundaries

| Flow Lifecycle | Definition | Usage Rule |
|---|---|---|
| **First-Time / Blank Slate** | The user's first exposure with zero user-generated data. | Must feature placeholder content, templates, or contextual tooltips. |
| **Interrupted Flow** | User navigates away, session times out, or closes a partial task. | Always autosave state or prompt a "Save Draft" option. |
| **Optimistic UI Execution** | Simulating a successful backend action while the server updates. | Only for low-stakes actions. Never for financial transactions. |

---

## 5. Master Style & Copy Standards

| Rule | Wrong | Right |
|---|---|---|
| Active Voice | "Content is wrapped by the container" | "Wraps content in a scrollable surface" |
| Front-load Constraints | "A color used for borders in error states" | "Error state border applied to inputs and form groups" |
| Value-Agnosticism | "A dark teal (#003939) button background" | "Primary CTA background in its resting state" |
| Sentence Case | "Use For Primary Actions" | "Use for primary actions" |
| Canonical Nomenclature | Mixing "dropdown", "menu", "picker" interchangeably | Use the system's exact designated canonical name |
| Code Formatting | the isFullWidth prop | the `isFullWidth` prop |
| Conciseness | "This token is specifically designed to be used exclusively for..." | "Use for..." |

---

## 6. Figma MCP Operational Execution

When parsed by an AI assistant or Figma MCP agent, documentation properties trigger:

- **Tokens Field Binding:** Maps and binds semantic tokens directly onto corresponding element layers during asset generation.
- **Props Parsing Engine:** Configures the dynamic component schema, variants, and exposed variables.
- **Use when / Instead use Matrix:** Automates correct component/variant triage during systemic evaluations or layouts.
- **Behavior Specifications:** Injects structural testing parameters, screen-reader markup hooks, and interaction tests.

---

## 7. Quality Assurance Checklist

Before publishing, verify every item:

- [ ] **Active Voice:** Structural definitions front-load operational constraints with active verbs.
- [ ] **No Raw Values:** Zero absolute hex codes, pixel measurements, or layout rems appear in text descriptions.
- [ ] **Decision-Driven:** `Use for` / `Use when` blocks lay down explicit functional selection guidelines, not just names.
- [ ] **Alternative Mapped:** Every `Avoid` / `Instead use` clause details an explicit fallback design asset.
- [ ] **Accessibility Complete:** `Behavior` segments outline keyboard controls, tab order, and ARIA roles.
- [ ] **Complete Asset Linking:** Every design token consumed by a component is listed in its `Tokens` field.
- [ ] **Markdown Compliance:** Every system token, property name, and component title is wrapped in inline code ticks.

---

## 8. Automated Content Generation Prompts

### A. Token Guidelines

```
You are an expert Design Systems Technical Writer. Generate high-quality "Do's and Don'ts" usage guidelines for a specific set of design tokens.

I will provide:
1. Token names and their current raw values/definitions.
2. The UI context or category (e.g., Spacing, Interactive Colors, Borders).

For each token or token group, output a structured Markdown block featuring:
- A "DO" guideline: [Action Verb] + [Token Name] + [Context] + [Benefit]
- A "DON'T" guideline: [Avoid Verb] + [Token Name] + [Context] + [Negative Consequence]

CONSTRAINTS:
- Do not mention raw hex or pixel values unless comparing a semantic token against a hardcoded value trap.
- Focus on semantics, accessibility (WCAG 2.2 AA), and multi-theme stability (light/dark mode).
- Format all token names in `inline code syntax`.
- Group output cleanly by sub-category or tier.
```

### B. Component Documentation

```
You are an expert Design Systems UX Writer and Accessibility Specialist. Generate high-quality "Do's and Don'ts" usage guidelines and structured descriptions for a specific UI component.

I will provide:
1. The component name (e.g., Tooltip, Data Table, Segmented Control).
2. Its primary variants and features (e.g., Multi-select vs. Single-select, Inline vs. Block).

Output a structured Markdown block containing the unified component description schema, a Storybook JSDoc comment block, and a Do's and Don'ts section.

CONSTRAINTS:
- Focus on user interaction, cognitive load, semantic HTML, and accessibility (WCAG 2.2 AA).
- Format all component names and properties in `inline code syntax`.
- Separate guidelines into categories if appropriate (e.g., "Layout & Placement", "Content & Copy", "Interaction & States").
```

### C. Pattern Flow

```
You are an expert Principal UX Designer and Cognitive Ergonomics Specialist. Generate high-quality "Do's and Don'ts" usage guidelines for a multi-component UX Pattern.

I will provide:
1. The pattern name (e.g., In-App Onboarding, Advanced Search, Error States).
2. The user goal and the primary components involved (e.g., Data Tables, Input Fields, Badges).

Output a structured Markdown block featuring:
- 2–3 "DO" guidelines: [Action Verb] + [Pattern Name] + [User Flow Context] + [UX Optimisation/Conversion Benefit]
- 2–3 "DON'T" guidelines: [Avoid Verb] + [Pattern Name] + [Misuse Pattern] + [User Friction/Failure Mode]

CONSTRAINTS:
- Focus on user mental models, task load index (NASA-TLX), user flow logic, and asynchronous error handling.
- Format all pattern names in `inline code syntax`.
- Separate guidelines into lifecycle categories if appropriate (e.g., "Initial Setup", "Error Resolution", "Data Scaling").
```
