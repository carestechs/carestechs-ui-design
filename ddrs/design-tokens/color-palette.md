# Color Palette — Semantic Color Token System

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use a semantic color token system with primary, secondary, neutral scale (50-900), and semantic colors (success, warning, error, info). Every color used in the UI must be referenced by its token name, never by raw hex value.

## Rationale
- Semantic tokens enable theme-wide changes from a single source — updating `primary` changes every primary-colored element without hunting through code.
- A neutral scale (50-900) provides consistent grays for text, borders, backgrounds, and surfaces without ad-hoc color picking.
- Four semantic colors (success, warning, error, info) cover all status/feedback use cases without needing additional one-off colors.
- Contrast colors (on-primary, on-secondary) ensure text placed on colored backgrounds always meets accessibility requirements.

## Constraints (non-negotiable for AI)
- MUST define all 4 semantic colors: `success`, `warning`, `error`, `info`.
- MUST define `on-primary` and `on-secondary` contrast colors for text/icons placed on primary/secondary backgrounds.
- MUST use hex values for all color definitions in the design system tables.
- MUST map tokens to Tailwind config `extend.colors` so they are usable as utility classes (e.g., `bg-primary`, `text-error`).
- MUST define a neutral scale with at least: `neutral-50`, `neutral-100`, `neutral-200`, `neutral-700`, `neutral-900`.
- NEVER use raw hex values in component markup — always reference tokens via Tailwind classes (e.g., `bg-primary` not `bg-[#2563EB]`).
- NEVER define more than 2 accent/brand colors (primary + secondary) — additional emphasis should use semantic colors.
