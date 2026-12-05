---
name: ouds-brands-themes
description: OUDS brands and themes (Orange, Orange Compact, Sosh, Wireframe, White label) purpose, availability per platform and theme rules.
version: 0.2.0
updated: 2026-11-28
status: draft
---

# ouds-brands-themes.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-brands-themes.md` |
| Role | Which brands and themes OUDS has, what each one is for, and where each exists. Platform skills keep only the setup code. |
| Loaded by | `ouds-router` (intents: design, theme, code), every platform `-usage` and `-theme` skill |
| Replaces | Web `foundation/themes.md` (concept part), Android § 2 "Available themes", iOS vocabulary (brand terms) + framework-usage § 3, Flutter framework-usage § 3 |
| Links to | `ouds-design.md` (brand intent, principles, visual rules), `or-voice.md` (tone of voice), `ouds-token-architecture.md`, `ouds-glossary.md` |

> **Brand intent lives elsewhere.** This file lists *what* exists. *Why* a brand looks the way it does is in `ouds-design.md`; how it speaks is in `or-voice.md`.

## 1. Brands

| **Brand** | **Character** |
|---|---|
| **Orange** | Default Orange brand: vibrant color scheme, modern typography (Helvetica Neue). |
| **Sosh** | Brighter color scheme, playful typography, its own logo; more marketing / social-media feel. |

## 2. Themes

| **Theme** | **Brand** | **Use it for** |
|---|---|---|
| **Orange** | Orange | Default choice for most Orange products. |
| **Orange Compact** | Orange | Information-dense interfaces (business tools, operational apps, internal services). Same colors, typography and logo as Orange, with tighter spaces and dimensions. |
| **Sosh** | Sosh | Sosh products. |
| **Wireframe** | none | Prototypes and mockups not tied to a dedicated brand. Development and prototyping only, never in production for a brand. |
| **White label** | none | White-label or grey-label branded apps, based on Wireframe with a few elements to customise and default OS font. |

## 3. Availability per platform

| **Theme** | **Web** | **Android** | **iOS** | **Flutter** | **`tokens/jsonl-ai`** |
|---|---|---|---|---|---|
| Orange | `@ouds/web-orange` | `OrangeTheme` | `OrangeTheme` | `OrangeTheme` | `orange/` |
| Orange Compact | `@ouds/web-orange-compact` | `OrangeCompactTheme` | `OrangeCompact` | `OrangeCompactTheme` | `orange-compact/` |
| Sosh | `@ouds/web-sosh` | `SoshTheme` | `SoshTheme` | `SoshTheme` | `sosh/` |
| Wireframe | not shipped | `WireframeTheme` | `WireframeTheme` | `WireframeTheme` | `wireframe/` |
| White label | not shipped | not shipped | `WhiteLabel` | not shipped | — |

## 4. Rules

- **One theme per product.** Pick one theme and use it on every screen; never mix themes in the same product. (Stated by OUDS Web; applies to every platform.)
- **Same API, different values.** Code written for one theme works with another by swapping the theme. Never branch component code by theme.
- **Light and dark** are color modes of a theme, not separate themes.
- **Rounded corners are a product-wide choice.** The rounded-corner option exists for Orange and Orange Compact, not for Sosh and Wireframe; within one product, either every component uses rounded corners or none does (source: `ouds-design.md` › Shapes).
- **Orange fonts:** the Orange themes use Helvetica Neue. Each platform explains how to bundle or load it (e.g. Android bundled or downloadable fonts, Flutter `OrangeFontService`, iOS font registration).
- **Logos** ship with each theme: Orange and Orange Compact share one logo; Sosh has its own.
- **Custom brand themes** are built on top of an existing theme or the theme contract. See the platform `-theme` skill (today only iOS has a full guide).

## 5. Open points for the OUDS team

- Should Web ship a Wireframe theme, since the token data already exists in `tokens/jsonl-ai/wireframe`?
- Is White label meant to exist beyond iOS?
- Confirm the "one theme per product" rule for native apps.

## Sources

- [OUDS Web themes](https://github.com/Orange-OpenSource/ouds-web-skills/blob/main/using-ouds-web-version-1-5/references/foundation/themes.md)
- [using-ouds-android § 2](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/using-ouds-android/SKILL.md)
- [iOS vocabulary](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-guide-vocabulary/SKILL.md) · [iOS framework usage](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-framework-usage/SKILL.md)
- [Flutter framework usage](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-framework-usage/SKILL.md)

## Changelog

- 0.2.0 — 2026-11-28 — Links ouds-design.md for brand intent; adds the product-wide rounded-corner rule; moved to ouds-context.
- 0.1.0 — 2026-11-18 — First draft.
