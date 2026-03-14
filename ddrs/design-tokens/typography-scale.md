# Typography Scale — Font Families, Sizes, and Weights

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use a constrained typography scale with levels: display, h1, h2, h3, body, body-sm, caption. Define font-family separately for headings and body. Limit font weights to 3 values maximum (400, 500 or 600, 700).

## Rationale
- A fixed scale prevents "font-size creep" where developers pick arbitrary sizes, leading to visual inconsistency.
- Separating heading and body font families allows pairing a distinctive display font with a highly readable body font.
- Limiting to 3 weights reduces font file downloads and ensures weight distinctions are visually meaningful (regular, medium, bold).
- Rem-based sizing ensures the scale respects user browser font-size preferences for accessibility.

## Constraints (non-negotiable for AI)
- MUST use rem units for all font sizes — never px for text sizing.
- MUST define font-family separately for headings (`font-heading`) and body text (`font-body`).
- MUST define line-height for each typography level to ensure consistent vertical rhythm.
- MUST include at most 3 font weights: 400 (regular), 500 or 600 (medium/semibold), 700 (bold).
- MUST map the typography scale to Tailwind config `extend.fontSize` and `extend.fontFamily`.
- NEVER use more than 2 font families across the entire application.
- NEVER use font sizes outside the defined scale — if a new size is needed, add it to the scale first.
