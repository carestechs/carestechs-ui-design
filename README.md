# Shared Design Decision Records (DDRs)

A shared library of design decisions, organized by category, with profiles for common project types. DDRs are compiled into project templates using the `carestechs-ia-framework`'s `compile-ddrs.md` prompt — giving each project a consistent visual identity without manual design system setup.

## What This Is

DDRs are the design equivalent of Architecture Decision Records (ADRs). Where ADRs capture *how to build* (tech stack, patterns, conventions), DDRs capture *how things look and behave* (colors, typography, component patterns, loading states, accessibility rules). Each DDR captures:

- **Decision** — what was decided (1-2 sentences)
- **Rationale** — why, and what alternatives were considered
- **Constraints** — hard rules that must never be violated
- **Examples** — HTML/Tailwind code blocks (for components and states)

## Why It Exists

The framework constrains *what* UI screens and components exist (derived from data model + API spec), but leaves *how they look* open. DDRs close this gap — they give AI-generated UIs consistent visual identity by pre-defining:

- **Design tokens** — colors, fonts, spacing, shadows, radii, opacity, transitions
- **Component patterns** — buttons, cards, tables, forms, modals, navigation, badges
- **Layout rules** — sidebar width, content max-width, page padding
- **Interaction patterns** — transitions, hover states, focus rings
- **State patterns** — skeleton loading, spinners, empty states, error states
- **Accessibility rules** — WCAG contrast, focus-visible, aria-live regions
- **Responsive strategy** — breakpoints, mobile-first vs desktop-first

## Directory Structure

```
carestechs-ui-design/
├── README.md
├── DDR-FORMAT.md              # Template for creating new DDRs
├── CONTRIBUTING.md            # Guidelines for adding new DDRs and profiles
├── ddrs/
│   ├── design-tokens/          # 7 DDRs
│   │   ├── color-palette.md
│   │   ├── typography-scale.md
│   │   ├── spacing-scale.md
│   │   ├── shadows.md
│   │   ├── border-radius.md
│   │   ├── opacity.md
│   │   └── transitions.md
│   ├── components/             # 7 DDRs (with HTML examples)
│   │   ├── buttons.md
│   │   ├── cards.md
│   │   ├── tables.md
│   │   ├── forms.md
│   │   ├── modals.md
│   │   ├── navigation.md
│   │   └── badges-chips.md
│   ├── layout/                 # 3 DDRs
│   │   ├── sidebar-navigation.md
│   │   ├── content-width.md
│   │   └── page-padding.md
│   ├── interactions/           # 3 DDRs
│   │   ├── transitions.md
│   │   ├── hover-states.md
│   │   └── focus-ring.md
│   ├── states/                 # 4 DDRs (with HTML examples)
│   │   ├── skeleton-loading.md
│   │   ├── spinner.md
│   │   ├── empty-state.md
│   │   └── error-state.md
│   ├── accessibility/          # 3 DDRs
│   │   ├── wcag-contrast.md
│   │   ├── focus-visible.md
│   │   └── aria-live.md
│   └── responsive/             # 3 DDRs
│       ├── breakpoints.md
│       ├── mobile-first.md
│       └── desktop-first.md
└── profiles/                   # 4 starter profiles
    ├── corporate-clean.md      # Blue + Inter + flat cards — B2B/enterprise
    ├── modern-minimal.md       # Slate/sky + Poppins + elevated cards — content apps
    ├── bold-startup.md         # Orange + dark surfaces + high contrast — consumer apps
    └── arauco-forest.md        # Orange + Lato + warm tones — B2B corporate portals
```

**30 DDRs** across 7 categories, **4 starter profiles**.

## How to Use

### 1. Pick a Profile (or Select Individual DDRs)

Profiles are curated sets of DDRs with specific token values. Start with the profile closest to your project type:

| Profile | Target | Primary Color | Font | Card Style |
|---------|--------|--------------|------|------------|
| **Corporate Clean** | B2B/enterprise, admin dashboards | Blue (#2563EB) | Inter | Flat (border-only) |
| **Modern Minimal** | Content platforms, documentation | Sky (#0EA5E9) | Poppins + Inter | Elevated (shadow) |
| **Bold Startup** | Consumer apps, landing pages | Orange (#EA580C) | Inter (bold weights) | Dark + elevated |
| **ARAUCO Forest** | B2B corporate portals, sustainability | Orange (#EE7623) | Lato | Flat (warm tones) |

Or select individual DDRs from any category to build a custom set.

### 2. Compile DDRs into Template Sections

Use the `compile-ddrs.md` prompt from the `carestechs-ia-framework`:

**AI agents:** Read the DDR files and the profile, then apply the derivation rules to generate pre-filled template sections.

**Chat workflows:** Paste DDR contents and the profile into the XML template in `compile-ddrs.md`.

### 3. Paste into Project Templates

The compilation output fills:
- **ui-specification.md** — Design System (colors, typography, spacing, component library, state patterns, responsive breakpoints)
- **CLAUDE.md** — Design Patterns to Follow / Avoid
- **Component Examples Appendix** — HTML/Tailwind reference for mockup generation

### 4. Fill in Project-Specific Content

After compiling, you still need to fill in:
- Screen inventory and screen specifications
- Project-specific shared components
- Layout sketches and component hierarchies

## Categories

| Category | Count | What It Covers |
|----------|-------|----------------|
| design-tokens | 7 | Colors, typography, spacing, shadows, border-radius, opacity, transitions |
| components | 7 | Buttons, cards, tables, forms, modals, navigation, badges/chips |
| layout | 3 | Sidebar width/collapse, content max-width, page padding |
| interactions | 3 | Transition timing, hover feedback, focus ring patterns |
| states | 4 | Skeleton loading, spinners, empty states, error states |
| accessibility | 3 | WCAG contrast, focus-visible, aria-live regions |
| responsive | 3 | Breakpoints, mobile-first strategy, desktop-first strategy |

## DDR Format

Every DDR follows this standard format (see `DDR-FORMAT.md` for the full template):

```markdown
# [Decision Title]

**Category:** design-tokens | components | layout | interactions | states | accessibility | responsive
**Status:** Active
**Requires:** [DDR dependencies — file paths, or "None"]
**Conflicts with:** [Mutually exclusive DDRs — file paths, or "None"]

## Decision
[What was decided — 1-2 sentences]

## Rationale
- [Why this decision was made]

## Constraints (non-negotiable for AI)
- MUST [positive rule] → compiles to "Patterns to Follow"
- NEVER [negative rule] → compiles to "Anti-Patterns to Avoid"

## Examples
[Inline HTML/Tailwind code blocks — required for components and states categories]
```

## DDR Dependencies

DDRs can declare dependencies and conflicts in their metadata:

- **Requires:** Lists DDR files that must also be selected. A required DDR being missing indicates an incomplete set.
- **Conflicts with:** Lists DDR files that are mutually exclusive. Conflicting DDRs should not both be selected.

Example: `ddrs/components/buttons.md` requires `ddrs/design-tokens/color-palette.md` — buttons need color tokens to define their variants.

## Profile Override Authority

**Profile behavioral overrides take precedence over DDR MUST constraints.** DDRs define sensible defaults; profiles customize them for a specific visual identity. When a profile's "Behavioral Overrides" section specifies a different value for a DDR constraint (e.g., `rounded-lg` instead of `rounded-md` for buttons), the profile value wins. DDR constraints that say "unless a specific DDR explicitly overrides" extend to profiles — profiles are curated bundles of DDR selections with authorized overrides.

## Relationship to Companion Repos

This repo is part of the **carestechs** ecosystem of reusable project scaffolding:

```
carestechs-software-architecture/   → ADRs (how to build)
carestechs-ui-design/               → DDRs (how things look)
carestechs-ia-framework/            → Templates, prompts, guides (how to use them together)
```

The compilation flow:
1. **ADRs** → `compile-adrs.md` → pre-fills ARCHITECTURE.md, CLAUDE.md, data-model.md, api-spec.md
2. **DDRs** → `compile-ddrs.md` → pre-fills ui-specification.md, CLAUDE.md (design patterns)
3. **Project-specific docs** → fill in the remaining TODO sections
