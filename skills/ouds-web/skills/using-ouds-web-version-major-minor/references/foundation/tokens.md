# Tokens

What each tier is, and the token rules shared by every platform, are in `ouds-token-architecture.md`. This page gives the OUDS Web files and how to access each tier. Token values: `tokens/jsonl-ai/` (core).

## Raw tokens

- File: `@ouds/web-{brand}/scss/tokens/_raw.scss`
- Not used in product code

## Semantic tokens

- File: `@ouds/web-{brand}/scss/tokens/_semantic.scss`
- Used in product code, preferably through [utility classes](../utilities/figma-tokens.md) rather than Sass/CSS variables
- Color tokens specifically should be used via their CSS variable form (see below), not the raw Sass variable

### Semantic colors via CSS variables

- File: `@ouds/web-{brand}/scss/tokens/_semantic-colors-custom-props.scss`
- These custom properties (`--bs-color-*`) switch value depending on the [color mode](color-modes.md)
- Sass variable equivalents also exist
- See [Colors](colors.md) for the full usable color list

## Composite tokens

- File: `@ouds/web-{brand}/scss/tokens/_composite.scss`
- Shadow / elevation and typography definitions (and brand-specific icons)
- Already exposed via utilities and components

### Font tokens: `get-font-size()` mixin

Font tokens can't be used as plain Sass/CSS variables — they're aggregated into the `get-font-size()` mixin, which takes the font reference name as a parameter. Use it to size text in custom components. Levels: heading (`heading-xlarge/large/medium/small`), body (`body-large/medium/small`), label (`label-xlarge/large/medium/small`).

```scss
.my-custom-component {
  @include get-font-size("label-medium");
}
```

Outputs:

```css
.my-custom-component {
  font-size: var(--bs-font-size-label-medium);
  line-height: var(--bs-font-line-height-label-medium);
  letter-spacing: var(--bs-font-letter-spacing-label-medium); /* ltr only */
}
```

## Component tokens

- File: `@ouds/web-{brand}/scss/tokens/_component.scss`
- Component internals only; not used in product code

## Practical rule

| Tier | Use directly in project code? | Preferred access |
| --- | --- | --- |
| Raw | No | — |
| Semantic | Yes | Utility class > CSS variable > Sass variable |
| Composite | Yes | Utility class / component |
| Component | No | — (component-internal only) |

For mapping a specific Figma token (`ouds/**`) to the concrete utility class or CSS/Sass variable to write, see [Figma tokens mapping](../utilities/figma-tokens.md).
