# Tables — Data Table Patterns

**Category:** components
**Status:** Active
**Requires:** ddrs/design-tokens/spacing-scale.md, ddrs/design-tokens/color-palette.md, ddrs/design-tokens/opacity.md
**Conflicts with:** None

## Decision
Use styled HTML tables with sticky header, hover rows, and optional sort indicators. Support compact and comfortable density modes. Wrap tables in a horizontal scroll container for mobile.

## Rationale
- Tables are the most efficient way to display structured, comparable data — lists and cards waste space for tabular content.
- Sticky headers keep column labels visible when scrolling, critical for data-heavy screens.
- Alternating row backgrounds improve readability by helping the eye track across wide rows.
- Horizontal scroll on mobile preserves data integrity instead of hiding columns or stacking rows.

## Constraints (non-negotiable for AI)
- MUST alternate row backgrounds for readability using `even:bg-neutral-50`.
- MUST include sort indicator icons (▲/▼ or material icons) for sortable columns.
- MUST use `hover:bg-black/[0.04]` for row hover states on clickable tables.
- MUST support horizontal scroll on mobile by wrapping the table in `overflow-x-auto`.
- MUST use sticky header with `sticky top-0 bg-white z-10` on `<thead>`.
- NEVER use tables for layout — only for tabular data with rows and columns.
- NEVER hide table columns on mobile — use horizontal scroll instead.

## Examples

### Data Table with Sort and Hover

```html
<div class="overflow-x-auto rounded-md border border-neutral-200">
  <table class="w-full text-sm text-left">
    <thead class="sticky top-0 bg-white z-10 border-b border-neutral-200">
      <tr>
        <th class="px-4 py-3 font-medium text-neutral-500 cursor-pointer hover:text-neutral-900">
          Name
          <span class="material-icons text-xs ml-1 align-middle">arrow_upward</span>
        </th>
        <th class="px-4 py-3 font-medium text-neutral-500">Status</th>
        <th class="px-4 py-3 font-medium text-neutral-500">Updated</th>
        <th class="px-4 py-3 font-medium text-neutral-500 text-right">Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr class="border-b border-neutral-100 even:bg-neutral-50 hover:bg-black/[0.04] cursor-pointer">
        <td class="px-4 py-3 font-medium text-neutral-900">Project Alpha</td>
        <td class="px-4 py-3"><span class="px-2 py-0.5 text-xs rounded-full bg-success/10 text-success">Active</span></td>
        <td class="px-4 py-3 text-neutral-500">2 hours ago</td>
        <td class="px-4 py-3 text-right">
          <button class="text-neutral-400 hover:text-neutral-700">
            <span class="material-icons text-base">more_vert</span>
          </button>
        </td>
      </tr>
      <tr class="border-b border-neutral-100 even:bg-neutral-50 hover:bg-black/[0.04] cursor-pointer">
        <td class="px-4 py-3 font-medium text-neutral-900">Project Beta</td>
        <td class="px-4 py-3"><span class="px-2 py-0.5 text-xs rounded-full bg-warning/10 text-warning">Draft</span></td>
        <td class="px-4 py-3 text-neutral-500">1 day ago</td>
        <td class="px-4 py-3 text-right">
          <button class="text-neutral-400 hover:text-neutral-700">
            <span class="material-icons text-base">more_vert</span>
          </button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```
