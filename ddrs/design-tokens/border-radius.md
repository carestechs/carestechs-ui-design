# Border Radius — Corner Radius Tokens

**Category:** design-tokens
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use a constrained radius scale: none (0px), sm (4px), md (8px), lg (12px), full (9999px). Assign standard radii to component types — md for cards and buttons, lg for modals, full for avatars and pills.

## Rationale
- Consistent corner radii create visual cohesion — mixing sharp and round corners within the same interface feels disjointed.
- Mapping radius to component type (button → md, modal → lg, avatar → full) eliminates per-component decisions.
- Tailwind's rounded utilities align exactly with these values, requiring no custom configuration.

## Constraints (non-negotiable for AI)
- MUST use Tailwind `rounded` classes: `rounded-none`, `rounded-sm`, `rounded-md`, `rounded-lg`, `rounded-full`.
- MUST use `rounded-md` for cards, buttons, inputs, and standard containers.
- MUST use `rounded-lg` for modals, dialogs, and large panels.
- MUST use `rounded-full` for avatars, status dots, and pill-shaped badges.
- NEVER mix radius values within a single component (e.g., don't round only top corners of a card unless it's a design-specific panel).
- NEVER use arbitrary radius values (e.g., `rounded-[7px]`).
