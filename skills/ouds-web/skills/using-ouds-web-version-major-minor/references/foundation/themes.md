# Themes and brands

The OUDS themes, what each is for, and the theme rules (one theme per product, same API in every theme) are in `ouds-brands-themes.md` (OUDS core). This page gives the OUDS Web packages.

| Theme          | npm package                |
| -------------- | -------------------------- |
| Orange         | `@ouds/web-orange`         |
| Orange Compact | `@ouds/web-orange-compact` |
| Sosh           | `@ouds/web-sosh`           |

Install `@ouds/web-common` plus exactly one theme package. Every theme package exposes the same HTML/CSS classes; only the tokens change, so switching theme means switching the package. OUDS Web ships no Wireframe or White label theme.

## Logos

- **Orange / Orange Compact**: share the same logo SVG (single file usable for master and small sizes).
- **Sosh**: dedicated logo SVG.

Logo files ship inside each theme package's assets.
