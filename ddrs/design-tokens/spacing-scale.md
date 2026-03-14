# Spacing Scale — Base Unit and Spacing System

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use a 4px (0.25rem) base unit spacing scale: 1 (4px), 2 (8px), 3 (12px), 4 (16px), 6 (24px), 8 (32px), 12 (48px), 16 (64px). All spacing in the UI must use values from this scale via Tailwind utility classes.

## Rationale
- A 4px base unit aligns with Tailwind's default spacing scale, eliminating the need for custom configuration.
- Consistent spacing creates visual rhythm — users subconsciously perceive related items as grouped when they share consistent spacing.
- Using Tailwind spacing classes (p-2, gap-4, mt-6) keeps spacing decisions in markup, making them visible and reviewable in code review.
- Arbitrary pixel values ("23px", "17px") create visual inconsistency and are impossible to maintain across a growing codebase.

## Constraints (non-negotiable for AI)
- MUST use Tailwind spacing classes (`p-2`, `gap-4`, `mt-6`, etc.) for all spacing.
- MUST use the defined scale values only: 1, 2, 3, 4, 6, 8, 12, 16 (corresponding to 4px through 64px).
- MUST use consistent padding within component types — all cards use the same internal padding, all sections use the same margin.
- NEVER use arbitrary pixel values (e.g., `p-[13px]`, `mt-[7px]`) for spacing.
- NEVER use different spacing values for the same semantic purpose (e.g., card padding should be the same everywhere).
