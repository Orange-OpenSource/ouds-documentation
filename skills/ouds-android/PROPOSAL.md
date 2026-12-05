# Proposal — OUDS Android skills (temporary)

> Temporary file. This folder proposes the new structure of the OUDS Android skills. Once agreed, its `skills/` content goes to its target location and this folder is deleted.

- **Target:** `Orange-OpenSource/ouds-android` › `skills/` (branch `develop`).
- **Rules followed:** `ouds-documentation/skills/ouds-context/ouds-platform-skill-contract.md`.
- Paths below are written as in the target repository.

## Changed files

| **File** | **Change** |
|---|---|
| `skills/using-ouds-android/SKILL.md` | Adds the audience line, the "OUDS core — read first" block and a short Android version check (§ 0). Themes: purposes and rules point to `ouds-brands-themes.md` (class table kept). Tokens: tiers and rules point to `ouds-token-architecture.md`. Strings and content descriptions tagged L1 / A3. Components reference: design guidance → OUDS Hub, availability → `ouds-components.yaml`. Lists the Android skills that don't exist yet. |
| `skills/maintenance/update-skills-prompt.md` | Adds a "Core boundary" section; vocabulary steps now target `references/platform-terms.md`; shared content goes to a "To propose to the OUDS core" section of the report. |

## New file

| **File** | **Holds** |
|---|---|
| `skills/using-ouds-android/references/platform-terms.md` | Android-only terms (`OudsTheme`, `OudsThemeContract`, `@RestrictedOudsApi`) and the module structure, from the former vocabulary skill. |

## Deleted

| **Folder** | **Why** |
|---|---|
| `skills/understanding-ouds-android-vocabulary/` | Its shared terms are in `ouds-glossary.md` (with the Android names); its Android-only terms moved to `references/platform-terms.md`. Anyone who installed it should remove it. |

## Unchanged

`skills/using-ouds-android/references/*-components.md`, `components-index.md`, `tokens.md`, `component-tokens.md`: they are OUDS Android API.

## Findings for the OUDS Android team

1. Android has no `-figma-to-code`, `-theme`, `-migration` or `-accessibility` skill. Priority suggestion: accessibility (fills the "—" cells of `ouds-a11y.md` § 3, model `ouds-flutter-accessibility`), then figma-to-code (model `ouds-ios-guide-figma-to-swift`, using `ouds-figma-token-grammar.md`).
2. The version check (§ 0) is new: confirm the preferred way to read the resolved version in Android projects.
