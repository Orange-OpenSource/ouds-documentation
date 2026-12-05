---
name: ouds-a11y
description: Accessibility principles shared by every platform (target level, principles A1–A12, where each platform applies them). Localisation principles are in ouds-l10n.md.
version: 0.3.1
updated: 2026-12-03
status: draft
---

# ouds-a11y.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-a11y.md` |
| Role | Accessibility principles shared by every platform. Platform `-accessibility` skills add only the code that applies them. Localisation principles are in `ouds-l10n.md`. |
| Loaded by | `ouds-router` (intent: accessibility, and with every code task), every platform `-accessibility` and `-usage` skill |
| Generalises | Flutter `ouds-flutter-accessibility` § 1 (core rules), Web `getting-started/accessibility.md`, iOS component skills (VoiceOver, Dynamic Type, RTL), Android content descriptions |
| Links to | `ouds-design.md` (brand contrasts, icon colors), `ouds-l10n.md` (localisation rules, including in code), `ouds-guardrails.md`, `ouds-components.yaml` (each component's md documentation), [Orange accessibility guidelines](https://a11y-guidelines.orange.com/) |

## 1. Target

- **WCAG 2.2, level AA** at minimum on every platform. OUDS Web is designed for WCAG 2.2 A / AA / AAA and Section 508.
- For each component, the **accessibility part of its md documentation** (path in `ouds-components.yaml`, field `hub.md`), when present, is the reference. OUDS components ship with built-in semantics: don't duplicate them.
- The [Orange accessibility guidelines](https://a11y-guidelines.orange.com/) are the reference for anything OUDS doesn't cover.

## 2. Principles

| **#** | **Principle** | **What it means in practice** |
|---|---|---|
| A1 | **Perceivable without color** | Never convey meaning by color alone. Color-only components (badges, status dots) get a text alternative. |
| A2 | **Contrast** | Text at least 4.5:1, non-text elements and large text at least 3:1. OUDS color tokens are designed for this; custom combinations must be checked. Accessible orange `#F15E00` on white is 3.31:1: large text and interface elements only, never body text. |
| A3 | **Text alternatives** | Icon-only buttons and informative images have an accessible label. Decorative icons, illustrations and dividers are hidden from assistive technologies. |
| A4 | **One control, one announcement** | A label and its control (checkbox + text, list item) are announced as one element. Don't add a second semantic layer on top of an OUDS component. |
| A5 | **States are announced** | Selected, checked, expanded, disabled, error and loading states are exposed to assistive technologies, not only shown visually. |
| A6 | **Text scales** | Never lock text size. Support the system text size (Dynamic Type, font scale, browser zoom) using OUDS typography tokens. |
| A7 | **Both orientations** | Never lock portrait orientation. |
| A8 | **Target size** | Interactive targets are at least 44 × 44 (WCAG 2.5.8; OUDS Web `target-size()` mixin; native minimum touch target tokens). |
| A9 | **Visible focus, logical order** | Keyboard and switch focus is always visible and follows the reading order. |
| A10 | **Motion** | Respect the system "reduce motion" setting. |
| A11 | **High contrast** | Support the system high-contrast setting where the platform offers one. |
| A12 | **Live updates** | Content that changes without user action (progress, toasts, loading) is announced politely, without flooding screen readers. |

## 3. Where each platform applies them

| **Principle** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|
| A3 text alternative | `aria-label`, `.visually-hidden`; `aria-hidden="true"` on decorative icons | `contentDescription` | `accessibilityLabel` parameters | `Semantics(label:)`, `semanticsLabel`; `ExcludeSemantics` |
| A4 grouping | semantic HTML (`<label>`, `<button>`, `<a>`) | — | — | `MergeSemantics` |
| A6 text scale | OUDS typography | — | Dynamic Type (OUDS sizes scale with it) | never override `MediaQuery.textScalerOf` |
| A8 target size | `target-size()` mixin | minimum touch target token | — | — |
| A9 focus | `:focus-visible` styles, `focus-visible()` mixin | — | — | focus order patterns (Flutter skill § 7.2) |
| A10 motion | `prefers-reduced-motion` respected | — | — | — |
| A11 high contrast | — | — | — | `ouds_accessibility_plugin` |

"—" = not documented in the platform skill yet. The dedicated skills to create (`ouds-android-accessibility`, `ouds-ios-accessibility`) should fill these cells, using `ouds-flutter-accessibility` as the model (rules, patterns, bug catalogue, enhancement patterns).

## Sources

- [ouds-flutter-accessibility](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-accessibility/SKILL.md)
- [OUDS Web accessibility](https://github.com/Orange-OpenSource/ouds-web-skills/blob/main/using-ouds-web-version-1-5/references/getting-started/accessibility.md)
- [iOS indicators skill](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-components-indicators/SKILL.md) · [iOS framework usage](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-framework-usage/SKILL.md)
- [using-ouds-android](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/using-ouds-android/SKILL.md)
- [Orange accessibility guidelines](https://a11y-guidelines.orange.com/)

## Changelog

- 0.3.1 — 2026-12-03 — Component md documentation found in `ouds-components.yaml` (replaces `ouds-components-catalogue.md`).
- 0.3.0 — 2026-11-28 — Renamed `ouds-a11y.md` (was `ouds-a11y-l10n-principles.md`); localisation principles moved to `ouds-l10n.md` § 7.
- 0.2.0 — 2026-11-28 — Points to md documentation; links ouds-design.md (brand contrasts) and ouds-l10n.md (language rules); Accessible orange contrast note; moved to ouds-context.
- 0.1.0 — 2026-11-18 — First draft.
