# Design System Skills — TrustedHousesitters

A reference repository containing the master documentation guide and governance framework for the TrustedHousesitters design system.

---

## Overview

This repo provides a unified operational blueprint and machine-readable contract for generating consistent documentation across three layers of the design system:

| Layer | Description |
|---|---|
| **Tokens** | Visual DNA — semantic meaning and theme stability over raw values |
| **Components** | Functional blocks — interface elements mapped to interaction, state, and accessibility rules |
| **Patterns** | User journeys — multi-component flow sequences, cognitive load optimisation, and defensive design states |

---

## Contents

- [`design-system-documentation.md`](./design-system-documentation.md) — Full master guide covering:
  - Core philosophy and system architecture
  - Token documentation protocol (machine-readable schema, usage guidelines, domain rules)
  - Component documentation protocol (JSDoc schema, interaction rules, state enforcement)
  - Pattern documentation protocol (flow logic, lifecycle states)
  - Master style and copy standards
  - Figma MCP operational execution
  - Quality assurance checklist
  - Automated content generation prompts for tokens, components, and patterns

---

## Token Hierarchy

| Tier | Name | Rule |
|---|---|---|
| **Tier 1** | Global / Options | Never use directly in product or component code |
| **Tier 2** | Alias / Semantic | Always use for generic layouts, typography, and standard text |
| **Tier 3** | Component | Only use inside that specific component's definition |

---

## Documentation Standards

All documentation in this system follows these principles:

- **Active voice** — front-load operational constraints with active verbs
- **Value-agnostic** — no raw hex codes, pixel measurements, or layout rems in descriptions
- **Decision-driven** — `Use for` / `Use when` blocks provide explicit selection guidelines
- **Accessibility complete** — keyboard controls, tab order, and ARIA roles documented for every component
- **Markdown compliant** — all token names, property names, and component titles wrapped in inline code ticks

---

## Quality Assurance Checklist

Before publishing any documentation, verify:

- [ ] Active voice with front-loaded constraints
- [ ] No raw values (hex codes, pixel measurements, rems)
- [ ] Decision-driven `Use for` / `Use when` blocks
- [ ] Alternative assets mapped in every `Avoid` / `Instead use` clause
- [ ] Accessibility behaviour documented (keyboard, tab order, ARIA)
- [ ] Complete token listing in every component's `Tokens` field
- [ ] All system token and component names wrapped in inline code ticks

---

## Figma MCP Integration

Documentation properties in this system are machine-readable and trigger automated behaviours when parsed by an AI assistant or Figma MCP agent:

- **Token Field Binding** — maps semantic tokens onto element layers during asset generation
- **Props Parsing** — configures component schema, variants, and exposed variables
- **`Use when` / `Instead use` Matrix** — automates correct component triage during layout evaluations
- **Behaviour Specifications** — injects structural testing parameters, screen-reader markup, and interaction tests
