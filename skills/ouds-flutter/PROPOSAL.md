# Proposal — OUDS Flutter skills (temporary)

> Temporary file. This folder proposes the new structure of the OUDS Flutter skills. Once agreed, its `skills/` content goes to its target location and this folder is deleted.

- **Target:** `Orange-OpenSource/ouds-flutter` › `skills/` (branch `develop`).
- **Rules followed:** `ouds-documentation/skills/ouds-context/ouds-platform-skill-contract.md`.
- Paths below are written as in the target repository.

## Changed files

| **File** | **Change** |
|---|---|
| `skills/ouds-flutter-framework-usage/SKILL.md` | Adds the audience line, the "OUDS core — read first" block and a short Flutter version check (§ 0). Themes: purposes point to `ouds-brands-themes.md`; theme config / tweak named with the glossary terms. Tokens: tiers point to `ouds-token-architecture.md`. Localizations tagged L1; accessibility points to `ouds-a11y.md`. Contributor steps marked *(OUDS Flutter repository)*. Components: design guidance → OUDS Hub, availability → `ouds-components.yaml`. New § 9 lists the other Flutter skills (replaces the vocabulary skill's table). |
| `skills/ouds-flutter-accessibility/SKILL.md` | OUDS core block; each core rule mapped to the principle it implements (A1, A3–A7, A11, L1). |
| `skills/ouds-flutter-figma-to-dart/SKILL.md` | OUDS core block; path anatomy points to `ouds-figma-token-grammar.md`. |
| `skills/ouds-flutter-migration-guide/SKILL.md` | OUDS core block (with `ouds-mapping.yaml`); Material is only a migration source. |

## New file

| **File** | **Holds** |
|---|---|
| `skills/ouds-flutter-framework-usage/references/platform-terms.md` | Flutter-only terms (`OudsThemeConfigModel`, `OudsThemeTweak`, `OudsIcon`, direct package import, Design System Toolbox). |

## Deleted

| **Folder** | **Why** |
|---|---|
| `skills/ouds-flutter-vocabulary/` | Shared terms are in `ouds-glossary.md` (with the Flutter names); Flutter-only terms moved to `references/platform-terms.md`; its skill table moved to `ouds-flutter-framework-usage` § 9. |

## Unchanged

The component sections of `ouds-flutter-framework-usage`, and the body of the accessibility, figma-to-dart and migration skills.

## Findings for the OUDS Flutter team

1. The skills mix two audiences: product teams and the OUDS team working in the repository (demo registration, running every package's tests, `flutter gen-l10n`). This proposal only marks those steps; consider moving them to a contributor skill.
2. Theming lives in `ouds-flutter-migration-guide` § 2.7: a product team creating a custom theme won't look for it in a migration guide. Consider a `-theme` skill.
3. `ouds-flutter-accessibility` is the most complete accessibility skill of the four platforms: it is the model proposed for the others.
4. The version check (§ 0) is new: confirm it.
