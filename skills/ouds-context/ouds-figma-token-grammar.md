---
name: ouds-figma-token-grammar
description: How to read a Figma token path (layers, emoji markers, suffixes, platform segments), shared by every platform figma-to-code skill.
version: 0.2.0
updated: 2026-11-28
status: draft
---

# ouds-figma-token-grammar.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-figma-token-grammar.md` |
| Role | How to read a Figma token path: its parts, its markers, its suffixes. Shared by every platform `-figma-to-code` skill, which only adds its own naming rules. |
| Loaded by | `ouds-router` (intent: figma-to-code), every platform `-figma-to-code` skill |
| Generalises | iOS `ouds-ios-guide-figma-to-swift` §§ 1 & 3 (path anatomy, markers, suffix rules), Flutter figma-to-dart § 1, Web `utilities/figma-tokens.md` (general rule) |
| Links to | `ouds-token-architecture.md`, [`tokens/jsonl-ai/`](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/tokens/jsonl-ai) |

## 1. Path anatomy

```
core-ouds/<type>/<id>                            → raw token, shared by all brands
core-<brand>/<type>/<id>                         → raw token, one brand (orange, sosh, wireframe)
ouds/<category>/<sub-path>                       → semantic token
ouds/1f4a0_<group>/<component>/<sub-path>        → component token
```

- **Separator:** `/` in Figma, `.` in `tokens/jsonl-ai` (`ouds/color/bg/secondary` = `ouds.color.bg.secondary`). Same token.
- **Category** (semantic): border, color, dimension, effect, elevation, font, grid, opacity, size, space.
- **Group** (component): the component's category in lower case, e.g. `action`, `control`, `indicator`, `navigation`. It is not the component family.
- Segments are kebab-case (`text-input`, `column-gap`, `with-heading`).

## 2. Markers in path segments

Figma segments can start with an emoji, written as its Unicode code point in exports.

| **Marker** | **Emoji** | **Meaning** | **What to do** |
|---|---|---|---|
| `1f4a0_` | 💠 | Component token group | Use it to detect a component token; drop the segment from the code name. |
| `1f6a7_` | 🚧 | Work in progress | **Stop.** No code equivalent; say the token is not available yet. |
| `1f4c4_` | 📄 | Annotation | Strip the prefix, keep the name. |
| `1f525_` | 🔥 | Annotation (e.g. `1f525_repository`) | Strip the prefix, keep the name. |

## 3. Suffixes and qualifiers

| **Pattern** | **Example** | **Rule** |
|---|---|---|
| `-light` / `-dark` | `…/border/enabled-light` + `…/enabled-dark` | One token with two color-mode values. Drop the suffix in code; the platform resolves the mode. |
| `/mobile` · `/tablet` · `/desktop` | `ouds/space/scaled/3xsmall/mobile` | Separate values per screen size. Keep the size in the name where the platform keeps separate properties. |
| Platform segment | `ouds/grid/ios/…`, `ouds/font/family/web/…`, `elevation_android` | Only valid on that platform. On another platform there is no equivalent; never map it. |
| Numeric qualifiers | `3xsmall`, `2xlarge` | Keep as written, lower case (`3xsmall`, not `3Xsmall`). |
| Numeric ids (raw) | `core-ouds/dimension/750` | Raw only; never in product code. |

## 4. Decision steps

1. **Marker check:** a `1f6a7_` segment → stop (work in progress).
2. **Platform check:** a platform segment that is not the target platform → stop (no equivalent).
3. **Layer:** `core-…` → raw · `ouds/1f4a0_…` → component · other `ouds/…` → semantic.
4. **Product code** uses the semantic layer. A raw or component token in a design means: use the semantic token or the component that wraps it instead.
5. **Name:** apply the target platform's naming rules from its `-figma-to-code` skill.
6. **Value:** never compute or guess a value. Read it from `tokens/jsonl-ai` (semantic → core → raw chain) for the right theme and color mode.

## 5. Same token on every platform

| **Figma path** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|
| `ouds/space/fixed/medium` | `.p-medium` (utility) · `$ouds-space-fixed-medium` | `OudsTheme.spaces.fixed.medium` | `theme.spaces.fixedMedium` | via `spaceScheme(context)` (see Flutter skill) |
| `ouds/border/radius/small` | `.rounded-small` · `$ouds-border-radius-small` | via `OudsTheme.borders` | `theme.borders.radiusSmall` | via border tokens (see Flutter skill) |
| `ouds/color/bg/secondary` | `.bg-secondary` · `--bs-color-bg-secondary` | via `OudsTheme.colorScheme` | via `theme.colors` (see iOS skill) | via `colorScheme(context)` |
| `ouds/1f4a0_action/button/border/radius/default` | component-internal only | component-internal only | `theme.button.borderRadiusDefault` (component token) | component-internal only |
| `ouds/1f4a0_action/🚧_button-AI/color/bg/default` | none (WIP) | none (WIP) | none (WIP) | none (WIP) |

"via …" means the exact property name is defined by the platform `-figma-to-code` skill; it is not written here so it cannot drift. Android has no Figma-to-code skill yet.

## Sources

- [iOS Figma-to-Swift guide](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-guide-figma-to-swift/SKILL.md)
- [Flutter Figma-to-Dart guide](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-figma-to-dart/SKILL.md)
- [OUDS Web Figma tokens mapping](https://github.com/Orange-OpenSource/ouds-web-skills/blob/main/using-ouds-web-version-1-5/references/utilities/figma-tokens.md)
- [Android semantic tokens reference](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/using-ouds-android/references/tokens.md)

## Changelog

- 0.2.0 — 2026-11-28 — Raw segment named <type>; component group = category (not family); moved to ouds-context.
- 0.1.0 — 2026-11-18 — First draft.
