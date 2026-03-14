# Empty State — No-Data Display Patterns

**Category:** states
**Status:** Active
**Requires:** None
**Conflicts with:** None

## Decision
Use centered compositions with an optional illustration or icon, a clear heading, a descriptive message, and a primary call-to-action button when no data exists for a given view. Empty states should guide the user toward the next logical action.

## Rationale
- A blank area with no explanation leaves users confused about whether content failed to load, hasn't been created yet, or was filtered out — empty states resolve this ambiguity.
- Including a CTA button in the empty state reduces friction by providing a direct path to populate the view, rather than forcing users to discover the action elsewhere in the UI.
- Centering the empty state content draws the eye to the most important area and makes the intentionality of the design clear.
- Separate heading and description text allows for scannability (heading) and context (description) without overloading either element.

## Constraints (non-negotiable for AI)
- MUST include a clear heading that explains what is empty (e.g., "No projects yet", "No results found", "No notifications").
- MUST include a description providing guidance or context (e.g., "Create your first project to get started", "Try adjusting your search or filters").
- MUST include a primary CTA button when the user can take action to populate the view (e.g., "Create Project", "Import Data").
- MUST center the empty state content both horizontally and vertically within the available space.
- MUST use muted/neutral colors for the icon or illustration to avoid visual competition with the CTA button.
- NEVER show a completely blank area — always render the empty state component when there is no data.
- NEVER use the empty state pattern for error conditions — use the error state pattern instead.
- NEVER use overly playful or distracting illustrations that undermine the professional tone of the application.

## Examples

### Standard Empty State (with icon, heading, description, and CTA)

```html
<div class="flex flex-col items-center justify-center py-16 px-4 text-center">
  <!-- Icon / Illustration -->
  <div class="flex items-center justify-center h-16 w-16 rounded-full bg-neutral-100 mb-4">
    <svg
      class="h-8 w-8 text-neutral-400"
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
      stroke-width="1.5"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M2.25 12.75V12A2.25 2.25 0 014.5 9.75h15A2.25 2.25 0 0121.75 12v.75m-8.69-6.44l-2.12-2.12a1.5 1.5 0 00-1.061-.44H4.5A2.25 2.25 0 002.25 6v12a2.25 2.25 0 002.25 2.25h15A2.25 2.25 0 0021.75 18V9a2.25 2.25 0 00-2.25-2.25h-5.379a1.5 1.5 0 01-1.06-.44z"
      />
    </svg>
  </div>

  <!-- Heading -->
  <h3 class="text-lg font-semibold text-neutral-900">No projects yet</h3>

  <!-- Description -->
  <p class="mt-1 text-sm text-neutral-500 max-w-sm">
    Create your first project to start organizing your work. Projects help you group related tasks and track progress.
  </p>

  <!-- CTA Button -->
  <button
    type="button"
    class="mt-6 inline-flex items-center gap-2 rounded-md bg-primary px-4 py-2 text-sm font-medium text-white hover:bg-primary/90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
  >
    <svg class="h-4 w-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
    </svg>
    Create Project
  </button>
</div>
```

### Empty Search Results (no CTA — user adjusts filters)

```html
<div class="flex flex-col items-center justify-center py-16 px-4 text-center">
  <!-- Search icon -->
  <div class="flex items-center justify-center h-16 w-16 rounded-full bg-neutral-100 mb-4">
    <svg
      class="h-8 w-8 text-neutral-400"
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
      stroke-width="1.5"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z"
      />
    </svg>
  </div>

  <h3 class="text-lg font-semibold text-neutral-900">No results found</h3>
  <p class="mt-1 text-sm text-neutral-500 max-w-sm">
    We couldn't find anything matching your search. Try adjusting your search terms or clearing your filters.
  </p>

  <!-- Secondary action: clear filters -->
  <button
    type="button"
    class="mt-4 text-sm font-medium text-primary hover:text-primary/80 hover:underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary rounded"
  >
    Clear all filters
  </button>
</div>
```

### Minimal Empty State (inline, for smaller containers like sidebars or panels)

```html
<div class="flex flex-col items-center py-8 px-4 text-center">
  <p class="text-sm text-neutral-500">No notifications</p>
  <p class="mt-1 text-xs text-neutral-400">You're all caught up.</p>
</div>
```
