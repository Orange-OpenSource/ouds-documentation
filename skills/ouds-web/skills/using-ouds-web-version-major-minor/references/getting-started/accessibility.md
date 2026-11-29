# Accessibility

The accessibility target and principles (A1–A12) shared by every platform are in `ouds-a11y.md` (OUDS core). OUDS Web is designed for WCAG 2.2 (A/AA/AAA) and Section 508. This page gives the OUDS Web techniques, tagged with the principle they implement.

## Visually hidden content (A3)

Use `.visually-hidden` for screen-reader-only content:

```html
<span class="visually-hidden">Danger: </span>
```

Use `.visually-hidden-focusable` for skip links (visible on focus):

```html
<a class="visually-hidden-focusable" href="#content">Skip to main content</a>
```

**Do not combine** `.visually-hidden` and `.visually-hidden-focusable`.

## Color contrast (A2)

OUDS Web color utilities and tokens are designed for the contrast targets in `ouds-a11y.md`. Check any custom color combination.

## Reduced motion (A10)

OUDS Web respects the `prefers-reduced-motion` media query: most CSS transitions are disabled and animations slowed.

## Focus visibility (A9)

All `:focus-visible` elements get an outer outline and inner box shadow. Colors switch in dark mode. Use the `focus-visible()` mixin for custom components.

## Minimum target size (A8)

The `target-size()` mixin adds a centered pseudo-element with a minimum 44px size (WCAG 2.5.8).

## Maximum line length

An 80-character max line length is applied by default on all elements for readability (WCAG C20 technique).

## Semantic HTML and ARIA (A3, A4)

- Use proper semantic elements (`<button>` for actions, `<a>` for navigation)
- Add `aria-label` to `<nav>` elements
- Use `aria-hidden="true"` on decorative icons
- Provide text alternatives for non-text content
