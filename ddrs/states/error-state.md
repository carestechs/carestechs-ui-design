# Error State — Error Display Patterns

**Category:** states
**Status:** Active
**Requires:** ddrs/design-tokens/color-palette.md
**Conflicts with:** None

## Decision
Use inline error banners for recoverable errors (network failures, validation issues) that include a retry or dismiss action. Use full-page error states for unrecoverable errors (404, 500, permission denied) that prevent the page from rendering meaningful content.

## Rationale
- Inline banners keep the existing page context visible so users understand where and what failed, and can retry without losing their place.
- Full-page error states are appropriate when there is no meaningful content to show — displaying a partial broken page is worse than a clear error with guidance.
- A retry button is essential for network errors because most transient failures resolve on a second attempt, and users should not have to manually refresh the page.
- Human-readable messages build trust; raw error codes and stack traces feel broken and unprofessional, and can expose implementation details that are a security concern.

## Constraints (non-negotiable for AI)
- MUST use the error color (red) for error banners, with a light tinted background (`bg-red-50` or `bg-error/10`).
- MUST include a descriptive, human-readable error message — not a technical error code or raw API response.
- MUST include a retry button for network-related and timeout errors.
- MUST include a dismiss/close button on inline error banners so users can clear them after reading.
- MUST use `role="alert"` on inline error banners to announce the error to screen readers immediately.
- MUST include an error icon (exclamation triangle or circle) to reinforce the error state visually.
- NEVER show raw stack traces, API response bodies, or internal error codes to users.
- NEVER use error states for validation messages on individual form fields — use inline field-level validation instead.
- NEVER leave the user without a path forward — every error state must include at least one action (retry, go back, go home).

## Examples

### Inline Error Banner (recoverable — network error)

```html
<div
  class="rounded-md bg-red-50 border border-red-200 p-4"
  role="alert"
>
  <div class="flex items-start gap-3">
    <!-- Error icon -->
    <div class="flex-shrink-0">
      <svg
        class="h-5 w-5 text-red-500"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 20 20"
        fill="currentColor"
      >
        <path
          fill-rule="evenodd"
          d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.28 7.22a.75.75 0 00-1.06 1.06L8.94 10l-1.72 1.72a.75.75 0 101.06 1.06L10 11.06l1.72 1.72a.75.75 0 101.06-1.06L11.06 10l1.72-1.72a.75.75 0 00-1.06-1.06L10 8.94 8.28 7.22z"
          clip-rule="evenodd"
        />
      </svg>
    </div>

    <!-- Message and actions -->
    <div class="flex-1">
      <h3 class="text-sm font-medium text-red-800">
        Unable to load your projects
      </h3>
      <p class="mt-1 text-sm text-red-700">
        Something went wrong while fetching your data. Please check your connection and try again.
      </p>
      <div class="mt-3 flex items-center gap-3">
        <button
          type="button"
          class="rounded-md bg-red-100 px-3 py-1.5 text-sm font-medium text-red-800 hover:bg-red-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-red-500 transition-colors duration-150"
        >
          Try again
        </button>
        <button
          type="button"
          class="text-sm font-medium text-red-700 hover:text-red-800 hover:underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-red-500 rounded"
        >
          Dismiss
        </button>
      </div>
    </div>

    <!-- Close button -->
    <button
      type="button"
      class="flex-shrink-0 rounded-md p-1 text-red-400 hover:text-red-600 hover:bg-red-100 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-red-500 transition-colors duration-150"
      aria-label="Dismiss error"
    >
      <svg class="h-4 w-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
        <path d="M6.28 5.22a.75.75 0 00-1.06 1.06L8.94 10l-3.72 3.72a.75.75 0 101.06 1.06L10 11.06l3.72 3.72a.75.75 0 101.06-1.06L11.06 10l3.72-3.72a.75.75 0 00-1.06-1.06L10 8.94 6.28 5.22z" />
      </svg>
    </button>
  </div>
</div>
```

### Full-Page Error State (unrecoverable — 404 Not Found)

```html
<div class="flex min-h-[60vh] flex-col items-center justify-center px-4 text-center">
  <!-- Large error icon -->
  <div class="flex items-center justify-center h-20 w-20 rounded-full bg-red-50 mb-6">
    <svg
      class="h-10 w-10 text-red-400"
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
      stroke-width="1.5"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z"
      />
    </svg>
  </div>

  <!-- Error heading -->
  <h1 class="text-2xl font-bold text-neutral-900">Page not found</h1>

  <!-- Error description -->
  <p class="mt-2 text-sm text-neutral-500 max-w-md">
    The page you're looking for doesn't exist or has been moved. Check the URL for typos, or navigate back to a page you recognize.
  </p>

  <!-- Actions -->
  <div class="mt-8 flex items-center gap-4">
    <a
      href="/"
      class="rounded-md bg-primary px-4 py-2 text-sm font-medium text-white hover:bg-primary/90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
    >
      Go to homepage
    </a>
    <button
      type="button"
      onclick="history.back()"
      class="rounded-md border border-neutral-300 bg-white px-4 py-2 text-sm font-medium text-neutral-700 hover:bg-neutral-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
    >
      Go back
    </button>
  </div>
</div>
```

### Full-Page Error State (unrecoverable — 500 Server Error with retry)

```html
<div class="flex min-h-[60vh] flex-col items-center justify-center px-4 text-center">
  <div class="flex items-center justify-center h-20 w-20 rounded-full bg-red-50 mb-6">
    <svg
      class="h-10 w-10 text-red-400"
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
      stroke-width="1.5"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z"
      />
    </svg>
  </div>

  <h1 class="text-2xl font-bold text-neutral-900">Something went wrong</h1>
  <p class="mt-2 text-sm text-neutral-500 max-w-md">
    We're having trouble loading this page. This is usually temporary — please try again in a moment.
  </p>

  <div class="mt-8 flex items-center gap-4">
    <button
      type="button"
      onclick="location.reload()"
      class="rounded-md bg-primary px-4 py-2 text-sm font-medium text-white hover:bg-primary/90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
    >
      Try again
    </button>
    <a
      href="/"
      class="rounded-md border border-neutral-300 bg-white px-4 py-2 text-sm font-medium text-neutral-700 hover:bg-neutral-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-primary transition-colors duration-150"
    >
      Go to homepage
    </a>
  </div>
</div>
```
