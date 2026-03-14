# Navigation — Sidebar and Top-Bar Patterns

**Category:** components
**Status:** Active
**Requires:** ddrs/layout/sidebar-navigation.md, ddrs/design-tokens/color-palette.md, ddrs/accessibility/focus-visible.md, ddrs/accessibility/aria-live.md
**Conflicts with:** None

## Decision
Use a fixed sidebar for primary navigation with icon + label items. Collapsible to icon-only on tablet. Top bar for breadcrumbs, search, and user menu. Mobile uses a hamburger-triggered drawer overlay.

## Rationale
- Sidebar navigation scales well with many nav items (10+) and supports deep hierarchies via sections or collapsible groups.
- Icon + label items are faster to scan than text-only lists and more accessible than icon-only navigation.
- A collapsible sidebar reclaims horizontal space on medium screens while keeping navigation accessible.
- Mobile drawer overlay preserves the full sidebar experience without permanently consuming screen width.

## Constraints (non-negotiable for AI)
- MUST highlight the active nav item with a distinct background color and primary text color.
- MUST show tooltips on collapsed sidebar items (icon-only mode) to maintain discoverability.
- MUST include a mobile hamburger menu trigger button visible below the `lg` breakpoint.
- MUST use `aria-current="page"` on the active nav item for screen readers.
- NEVER use more than 2 levels of nav nesting — deep hierarchies should use a secondary nav or tabs.
- NEVER hide navigation entirely on mobile — use a drawer pattern.

## Examples

### Sidebar (Expanded)

```html
<nav class="w-64 h-screen bg-white border-r border-neutral-200 flex flex-col"
     aria-label="Main navigation">
  <!-- Logo -->
  <div class="px-4 py-4 border-b border-neutral-200">
    <span class="text-lg font-bold text-primary">AppName</span>
  </div>

  <!-- Nav items -->
  <div class="flex-1 py-2 overflow-y-auto">
    <!-- Active item -->
    <a href="/dashboard" aria-current="page"
       class="flex items-center gap-3 px-4 py-2.5 mx-2 rounded-md
              bg-primary/10 text-primary font-medium text-sm">
      <span class="material-icons text-xl">dashboard</span>
      Dashboard
    </a>
    <!-- Default item -->
    <a href="/projects"
       class="flex items-center gap-3 px-4 py-2.5 mx-2 rounded-md
              text-neutral-700 hover:bg-neutral-100 text-sm transition-colors duration-150">
      <span class="material-icons text-xl">folder</span>
      Projects
    </a>
    <a href="/settings"
       class="flex items-center gap-3 px-4 py-2.5 mx-2 rounded-md
              text-neutral-700 hover:bg-neutral-100 text-sm transition-colors duration-150">
      <span class="material-icons text-xl">settings</span>
      Settings
    </a>
  </div>

  <!-- User section -->
  <div class="px-4 py-3 border-t border-neutral-200">
    <div class="flex items-center gap-3">
      <div class="h-8 w-8 rounded-full bg-primary/20 flex items-center justify-center">
        <span class="text-xs font-medium text-primary">JD</span>
      </div>
      <div class="text-sm">
        <p class="font-medium text-neutral-900">Jane Doe</p>
        <p class="text-neutral-500 text-xs">jane@example.com</p>
      </div>
    </div>
  </div>
</nav>
```

### Collapsed Sidebar (Icon-only)

```html
<nav class="w-16 h-screen bg-white border-r border-neutral-200 flex flex-col items-center"
     aria-label="Main navigation">
  <div class="py-4">
    <span class="text-lg font-bold text-primary">A</span>
  </div>

  <div class="flex-1 py-2 space-y-1">
    <a href="/dashboard" aria-current="page" title="Dashboard"
       class="flex items-center justify-center w-10 h-10 mx-auto rounded-md
              bg-primary/10 text-primary">
      <span class="material-icons text-xl">dashboard</span>
    </a>
    <a href="/projects" title="Projects"
       class="flex items-center justify-center w-10 h-10 mx-auto rounded-md
              text-neutral-500 hover:bg-neutral-100 transition-colors duration-150">
      <span class="material-icons text-xl">folder</span>
    </a>
  </div>
</nav>
```
