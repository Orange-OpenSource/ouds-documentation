# OUDS Android — platform terms

Shared OUDS terms (token, raw / semantic / component token, theme, theme contract, Tokenator, component, colored surface…) and their Android names are in `ouds-glossary.md` (OUDS core). This page keeps only what exists in OUDS Android alone.

| Term | Definition |
|------|------------|
| **`OudsTheme`** | Compose entry point that wraps the UI with a theme (`OudsTheme(theme = …) { }`), and static accessors for token values inside it (`OudsTheme.colorScheme`, `.spaces`, `.borders`…) |
| **`OudsThemeContract`** | Kotlin interface every theme implements; groups the semantic token groups (`colorTokens`, `borderTokens`, `fontTokens`, `spaceTokens`, `componentsTokens`…) and drawable resources |
| **`@RestrictedOudsApi`** | Opt-in annotation required to read component tokens (`OudsTheme.components`); component tokens are not for product code |

## Modules

```
Figma design tokens
        │
    Tokenator (generates Kotlin)
        │
        ├── :global-raw-tokens   ← raw values (OudsColorRawTokens, OudsDimensionRawTokens…)
        │
        └── :theme-contract      ← semantic interfaces + component token interfaces
                │
                └── :theme-orange / :theme-orange-compact / :theme-sosh / :theme-wireframe
                        └── concrete token values per theme
                                │
                                └── :core   ← Ouds* composables read tokens via OudsTheme.*
```

Generated token files are never edited by hand (`ouds-token-architecture.md` § 3).
