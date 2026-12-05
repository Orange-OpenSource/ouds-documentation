---
name: ouds-glossary
description: One shared definition of every OUDS term (tokens, themes, components, categories, families, statuses), with the matching API name per platform.
version: 0.4.0
updated: 2026-12-03
status: draft
---

# ouds-glossary.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-glossary.md` |
| Role | One shared definition of every OUDS term. Platform skills link here and only add their own API name. |
| Loaded by | `ouds-router` (intents: code, question, design), every platform `-usage` skill, OUDS Doctor once it consumes the core |
| Replaces | `understanding-ouds-android-vocabulary` (9 terms), `ouds-ios-guide-vocabulary` (16 terms), `ouds-flutter-vocabulary` (15 terms) |
| Links to | `ouds-design.md`, `ouds-token-architecture.md`, `ouds-brands-themes.md`, `ouds-components.yaml` |

## How to use this file

- Use the **term in bold** in every answer, document or code comment, on every platform.
- The platform columns give the matching name in each library. "—" means the concept has no dedicated API on that platform.
- When a platform skill needs a term that is not here, add it here first. Never define it locally.

## 1. Design system and documentation

| **Term** | **Definition** |
|---|---|
| **OUDS** | Orange Unified Design System: the shared design system for Orange and Sosh digital products, with a Figma library and 4 code libraries (Web, Android, iOS, Flutter). |
| **OUDS Hub** | The public OUDS documentation site, `unified-design-system.orange.com` (built with zeroheight). **Note:** internal conversations and older files call it the **DSM**; DSM and OUDS Hub are the same thing. Always write **OUDS Hub**. |
| **Component page** | The OUDS Hub page for a component. Its full content also exists in Markdown, the component's **md documentation**, in the `ouds-documentation` repository (path given per component in `ouds-components.yaml`, field `hub.md`). |
| **Component category** | Top-level grouping of components on the OUDS Hub: Action, Content display, Control, Dialog, Indicator, Layout, Navigation. Given per component in `ouds-components.yaml` (`category`); left out while the component is not on the OUDS Hub. |
| **Component family** | Group of related components: the page of the component in the Figma Components library, given per component in `ouds-components.yaml` (`family`). Two exceptions: the mobile bars are in « iOS bars » or « Android bars », and the assistant components belong to their family on the OUDS Hub (Assistant button: Button; Assistant chat input: Chat input; Assistant icon: Icon). Example: the Button family holds Assistant button, Button, Expand button, Navigation button and Social button. A component alone on its library page has that page as family (Text input). |
| **Component status** | Design status of a component (WIP, EA, DEV, LIVE, DEPRECATED, NA). Values, definitions and each component's status are only in `ouds-components.yaml` (`figma.status`). WIP, EA and DEV are previews: say so when you use them. |
| **Availability** | Whether a component exists in a platform library. Given only in `ouds-components.yaml` (`version` under `web`, `android`, `ios`, `flutter`): a version number (available), `not-available` (planned, not released yet), `not-applicable` (will not exist on that platform), or `draft` / `wip` / `review`. |

## 2. Tokens

| **Term** | **Definition** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|---|
| **Token** | Named variable holding one design value (color, size, space, border, font…). Most tokens are generated from Figma by Tokenator. | Sass / CSS variable, utility class | Kotlin property | Swift property | Dart property |
| **Raw token** (= **core token** in `tokens/jsonl-ai`) | Primitive value with no meaning (e.g. `core-ouds.dimension.200` = 16px). Never used directly in product code. | `_raw.scss` | `:global-raw-tokens` (`Ouds*RawTokens`) | `<Family>RawTokens` | `ouds_global_raw_tokens` |
| **Semantic token** | Token that references a raw token and carries a meaning (e.g. `ouds/color/bg/secondary`). The tier to use in product code. | utility class > `--bs-*` CSS var > `$ouds-*` Sass var | `OudsTheme.*` | `theme.*` | `OudsTheme.of(context).*` |
| **Composite token** | Group of semantic tokens used together, e.g. a typography style or an elevation. | `_composite.scss` | via typography / elevation tokens | via font tokens | via `typographyTokens` |
| **Component token** | Token scoped to one component, used inside that component only. Not for product code; not included in `tokens/jsonl-ai` for now. | `_component.scss` | `OudsTheme.components` (`@OptIn(RestrictedOudsApi::class)`) | `theme.<component>` | `componentsTokens(context)` |
| **Tokenator** | Internal OUDS tool that converts Figma-exported token JSON into platform source files and opens pull requests. Generated files are never edited by hand. | — | ✓ | ✓ | ✓ |
| **Token provider** | Object in a theme that groups related semantic or component tokens (e.g. borders, spaces). | — | token groups in `OudsThemeContract` | `theme.borders`, `theme.spaces`… | semantic / component token interfaces |
| **Color mode** | Light or dark set of color values for the same semantic token. | `data-bs-theme` | system / theme | `MultipleColorSemanticToken` | `ThemeMode` |
| **Figma token path** | The name of a token in Figma, e.g. `ouds/space/fixed/medium`. See `ouds-figma-token-grammar.md`. | | | | |

## 3. Themes

| **Term** | **Definition** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|---|
| **Theme** | Complete set of token values and assets (fonts, logo, images) for one brand variant. The component API is the same in every theme. | npm package `@ouds/web-<theme>` | `OudsTheme(theme = …)` | `OUDSThemeableView(theme:)` | `OudsTheme(themeContract:)` |
| **Theme contract** | The interface every theme implements. | — | `OudsThemeContract` | `OUDSTheme` | `OudsThemeContract` |
| **Brand** | Orange or Sosh. A brand can have several themes (Orange, Orange Compact). See `ouds-brands-themes.md`. | | | | |
| **Theme tuning** | Small configuration options of a theme, e.g. rounded corners on buttons. | Sass options | theme parameters (e.g. rounded corners) | tuning | `OudsThemeConfigModel` |
| **Local mode override** | Forcing light or dark (or inverting) on part of a screen. | `data-bs-theme` on an element | `OudsColoredBox` | `OUDSColoredSurface` | `OudsThemeTweak` |
| **Colored surface** | A surface painted with a brand or status color, on which components switch to their "on colored" look. | color modes | `OudsColoredBox` | `OUDSColoredSurface` | `onColoredSurface` |

## 4. Components

| **Term** | **Definition** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|---|
| **Component** | Reusable UI element shipped by an OUDS library, driven by tokens, accessible and multi-brand. | HTML + CSS classes | `Ouds*` composable | `OUDS*` SwiftUI view | `Ouds*` widget |
| **Appearance / variant / size / state** | The options of a component, named exactly as on its component page (e.g. Button appearances: Default, Strong, Brand, Minimal, Negative). Never rename, merge or add options. | | | | |
| **Item** | A component wrapped in a list row with label and helper text (checkbox item, switch item, radio item). | | `Ouds*Item` | `OUDS*Item` | `Ouds*Item` |
| **Module** | Ready-made full screen shipped by a library (e.g. About, More), not a component to compose. | — | — | — | `ouds_core/lib/modules/` |
| **View modifier** | SwiftUI modifier that changes the look of a component. | — | — | ✓ | — |
| **Demo app** | App showcasing themes, tokens and components ("Design System Toolbox" on Flutter). | — | ✓ | ✓ | `app/` |

## 5. Terms that differed between platforms (resolved here)

| **Was** | **Platform** | **Use now** |
|---|---|---|
| tuning | iOS | **Theme tuning** |
| theme config | Flutter | **Theme tuning** |
| theme tweak | Flutter | **Local mode override** |
| core token | `tokens/jsonl-ai` | **Raw token** (keep "core token" as the field name in the data) |
| DSM | internal usage, older files | **OUDS Hub** (same thing) |
| family (for the top-level groups) | earlier drafts of the core files, platform skills | **Component category** (family is the group inside a category) |

## Sources

- [Android vocabulary](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/understanding-ouds-android-vocabulary/SKILL.md) · [iOS vocabulary](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-guide-vocabulary/SKILL.md) · [Flutter vocabulary](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-vocabulary/SKILL.md)
- [OUDS Web tokens reference](https://github.com/Orange-OpenSource/ouds-web-skills/blob/main/using-ouds-web-version-1-5/references/foundation/tokens.md)
- [ouds-documentation components](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/components)

## Changelog

- 0.4.0 — 2026-12-03 — Component category, family, status, availability and md documentation now point to `ouds-components.yaml` (replaces `Ouds-versions.yaml`, `Ouds-links.md` and `ouds-components-catalogue.md`); family follows the Figma library page, with the bars and assistant exceptions.
- 0.3.0 — 2026-11-28 — Component status and availability now point only to `Ouds-versions.yaml`.
- 0.2.0 — 2026-11-28 — Status definitions (from Ouds-versions.yaml and ouds-design.md); category vs family terms; OUDS Hub everywhere with one DSM note; moved to ouds-context.
- 0.1.0 — 2026-11-18 — First draft: merges the Android, iOS and Flutter vocabulary skills.
