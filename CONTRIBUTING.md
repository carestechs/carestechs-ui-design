# Contributing to Shared Design Decision Records

## How to Add a New DDR

### 1. Choose the Right Category

| Category | For | Folder |
|----------|-----|--------|
| design-tokens | Colors, fonts, spacing, shadows, radii, opacity, timing | `ddrs/design-tokens/` |
| components | UI component patterns with HTML examples | `ddrs/components/` |
| layout | Page structure, sidebar, content width, padding | `ddrs/layout/` |
| interactions | Hover, focus, transitions, animations | `ddrs/interactions/` |
| states | Loading, empty, error, disabled UI patterns | `ddrs/states/` |
| accessibility | WCAG compliance, screen reader support | `ddrs/accessibility/` |
| responsive | Breakpoints, mobile-first/desktop-first strategy | `ddrs/responsive/` |

### 2. Use the DDR Format

Create a file with kebab-case naming in the appropriate category folder. See `DDR-FORMAT.md` for the full template:

```markdown
# [Decision Title]

**Category:** [category]
**Status:** Active
**Requires:** [file paths of DDR dependencies, or "None"]
**Conflicts with:** [file paths of mutually exclusive DDRs, or "None"]

## Decision
[1-2 sentences: what was decided]

## Rationale
- [Why — be specific about the problem this solves]
- [Why — alternatives considered or industry best practice cited]

## Constraints (non-negotiable for AI)
- MUST [positive rule — what the AI must always do]
- NEVER [negative rule — what the AI must never do]

## Examples
[Required for components and states categories]
[Inline HTML/Tailwind code blocks showing the pattern]
```

### 3. Quality Checklist

Before submitting:

- [ ] File uses kebab-case naming (e.g., `button-groups.md`)
- [ ] Category field matches the folder name exactly
- [ ] Decision section is 1-2 sentences, clear and actionable
- [ ] Rationale has at least 2 bullets explaining *why*
- [ ] At least 2 Constraints are defined with MUST/NEVER phrasing
- [ ] Constraints use uppercase MUST, NEVER, ALWAYS for clear compilation
- [ ] `Requires` field lists actual DDR file paths (or "None")
- [ ] `Conflicts with` is checked — no two selected DDRs should conflict
- [ ] **components** and **states** DDRs include HTML/Tailwind Examples section
- [ ] HTML examples are self-contained and use Tailwind utility classes only
- [ ] Examples include both the common case and at least one variant/state

## How to Create a New Profile

Profiles are curated sets of DDRs with specific token override values.

### 1. Define the Target

```markdown
# [Profile Name]

**Description:** [One sentence describing the visual identity]
**Target:** [What kind of projects — e.g., "B2B enterprise SaaS"]
```

### 2. List Included DDRs

List every DDR the profile includes. Most profiles include all 30 DDRs, but some may exclude conflicting ones (e.g., include `mobile-first.md` but not `desktop-first.md`).

### 3. Define Token Overrides

Override the default/placeholder values from design-tokens DDRs:

```markdown
## Token Overrides

### Colors
| Token | Value | Tailwind Class |
|-------|-------|---------------|
| primary | #2563EB | blue-600 |
| ...     | ...    | ...       |

### Typography
| Property | Value |
|----------|-------|
| Heading font | Inter |
| ...          | ...   |
```

### 4. Note Behavioral Overrides

If the profile changes how component DDRs behave (e.g., "flat cards only, no elevated variant"):

```markdown
## Behavioral Overrides
- cards: Use flat variant only (border, no shadow)
- buttons: No scale transform on hover
```

## Naming Conventions

- **File names**: `kebab-case.md` (e.g., `color-palette.md`, `skeleton-loading.md`)
- **Category folders**: Match the Category field values exactly
- **Profile names**: Descriptive, kebab-case (e.g., `corporate-clean.md`)

## Review Process

1. Verify `Requires` and `Conflicts with` fields reference valid DDR file paths
2. Check constraint phrasing — positive rules use MUST/ALWAYS, negative rules use NEVER/MUST NOT
3. For components/states DDRs: open HTML examples in a browser and verify they render correctly
4. Run a test compilation using `compile-ddrs.md` to verify the DDR integrates correctly
5. Check that the new DDR doesn't duplicate an existing DDR's scope
