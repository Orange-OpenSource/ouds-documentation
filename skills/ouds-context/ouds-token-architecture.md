---
name: ouds-token-architecture
description: How OUDS tokens are layered (raw, semantic, composite, component), named, generated and accessed on every platform; jsonl-ai as the source of values.
version: 0.1.0
updated: 2026-11-28
status: draft
---

# ouds-token-architecture.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-token-architecture.md` |
| Role | The single description of how OUDS tokens are layered, named, generated and used, on every platform. |
| Loaded by | `ouds-router` (intents: code, figma-to-code, theme), every platform `-usage`, `-figma-to-code` and `-theme` skill |
| Replaces | Android vocabulary § Token hierarchy, iOS create-theme § 8, Flutter figma-to-dart § 2, Web `foundation/tokens.md` (concept part) |
| Links to | `ouds-glossary.md`, `ouds-figma-token-grammar.md`, `ouds-brands-themes.md`, [`tokens/jsonl-ai/`](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/tokens/jsonl-ai) |

## 1. The tiers

| **Tier** | **What it is** | **Figma path starts with** | **In product code?** |
|---|---|---|---|
| **Raw** (core) | Primitive value, no meaning: a dimension, a color, a font family. Shared by all brands (`core-ouds`) or specific to one brand (`core-orange`, `core-sosh`, `core-wireframe`). | `core-ouds/…`, `core-<brand>/…` | **No** |
| **Semantic** | Meaningful alias of a raw token: `ouds/color/bg/secondary`, `ouds/space/fixed/medium`. Values change per theme and per color mode. | `ouds/<category>/…` | **Yes**, the default tier |
| **Composite** | Several semantic tokens used together: typography styles (`type.display.large.mobile`), elevations. | (typography and elevation styles) | **Yes**, through components, utilities or typography APIs |
| **Component** | Token scoped to one component (`ouds/💠_action/button/…`). | `ouds/1f4a0_<group>/<component>/…` | **No** (component internals only) |

**Rule:** product code uses semantic tokens (or composite ones through the documented APIs). Raw and component tokens are for the libraries themselves and for theme creation.

## 2. Semantic categories

border · color (with sub-sets: mode, chart, decorative, repository) · dimension · effect · elevation · font · grid · opacity · size · space

Some categories are split by platform or screen size. The platform or size is part of the token name:

| **Variation** | **Example** | **Meaning** |
|---|---|---|
| Color mode | `…/enabled-light`, `…/enabled-dark` | one semantic token with a light and a dark value |
| Screen size | `ouds/space/scaled/3xsmall/mobile` · `/tablet` · `/desktop` | separate values per breakpoint |
| Platform | `ouds/grid/ios/…`, `ouds/font/family/ios/code`, `ouds/font/family/web/display`, `elevation_android` | only meaningful on that platform; ignore elsewhere |

## 3. From Figma to code

1. Tokens are designed in the OUDS Figma variable libraries.
2. **Tokenator** exports them and generates the platform source files, then opens pull requests in each library repo.
3. Each theme package provides the values. The component API never changes between themes.
4. **Generated token files are never edited by hand**, on any platform. If a token is missing, ask the OUDS team; never invent one.

| **Platform** | **Raw** | **Semantic / contract** | **Values per theme** | **Access in product code** |
|---|---|---|---|---|
| Web | `@ouds/web-<brand>/scss/tokens/_raw.scss` | `_semantic.scss`, `_semantic-colors-custom-props.scss`, `_composite.scss` | one npm package per theme | utility class > CSS variable `--bs-*` > Sass variable `$ouds-*` |
| Android | `:global-raw-tokens` | `:theme-contract` | `:theme-orange`, `:theme-orange-compact`, `:theme-sosh`, `:theme-wireframe` | `OudsTheme.colorScheme`, `.spaces`, `.borders`, `.typography`… |
| iOS | `<Family>RawTokens` | semantic & component providers of `OUDSTheme` | `OrangeTheme`, `OrangeCompact`, `SoshTheme`, `WireframeTheme`, `WhiteLabel` | `@Environment(\.theme)` → `theme.colors`, `theme.spaces`… |
| Flutter | `ouds_global_raw_tokens` | `ouds_theme_contract` | `ouds_theme_orange`, `ouds_theme_orange_compact`, `ouds_theme_sosh`, `ouds_theme_wireframe` | `OudsTheme.of(context).colorScheme(context)`, `.spaceScheme(context)`… |

## 4. AI-ready token data

[`tokens/jsonl-ai/`](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/tokens/jsonl-ai) is the **single source of token values for AI tools**. Use it instead of re-typing values in skills.

- One folder per theme: `orange`, `orange-compact`, `sosh`, `wireframe`; one file per category (`ai_<theme>_<category>.json`).
- Paths use dots instead of slashes: `ouds.color.bg.secondary` = Figma `ouds/color/bg/secondary`.
- Each semantic token gives its chain: semantic token → core token → raw value, per color mode where relevant.
- Typography and elevation come as composite tokens.
- `versions` gives the library versions the values come from: `sys.<theme>` (semantic), `core.ouds` and `core.<brand>` (raw).
- Component tokens and draft tokens are **not included** for now.

When quoting a token value, give the whole chain as the data provides it, and say which theme and color mode it is for (default: Orange, light).

## 5. Rules for every skill

- Never hardcode a value that exists as a token.
- Never use a raw token in product code.
- Never use a component token outside its component.
- Never edit generated token files.
- Tokens marked 🚧 (`1f6a7_`) are work in progress: they have no code equivalent.
- Platform-specific tokens (grid, font family, elevation) are only used on their platform.

## Sources

- [OUDS Web tokens reference](https://github.com/Orange-OpenSource/ouds-web-skills/blob/main/using-ouds-web-version-1-5/references/foundation/tokens.md)
- [Android vocabulary — token hierarchy](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/understanding-ouds-android-vocabulary/SKILL.md)
- [iOS Figma-to-Swift guide](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-guide-figma-to-swift/SKILL.md)
- [Flutter Figma-to-Dart guide](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-figma-to-dart/SKILL.md)
- [tokens/jsonl-ai](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/tokens/jsonl-ai)

## Changelog

- 0.1.0 — 2026-11-18 — First draft.
