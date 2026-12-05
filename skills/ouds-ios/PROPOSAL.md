# Proposal — OUDS iOS skills (temporary)

> Temporary file. This folder proposes the new structure of the OUDS iOS skills. Once agreed, its content goes to its target location and this folder is deleted.

- **Target:** `Orange-OpenSource/ouds-ios` › repository root (`skills.sh.json`) and `skills/` (branch `develop`).
- **Rules followed:** `ouds-documentation/skills/ouds-context/ouds-platform-skill-contract.md`.
- Paths below are written as in the target repository.

## Changed files

| **File** | **Change** |
|---|---|
| `skills/ouds-ios-framework-usage/SKILL.md` | Adds the audience line, the "OUDS core — read first" block and a short iOS version check (§ 0). Themes: purposes point to `ouds-brands-themes.md`. Tokens: tiers point to `ouds-token-architecture.md`. RTL tagged L2. Component skills: design guidance → OUDS Hub, availability → `ouds-components.yaml`. New § 15 lists the other iOS skills (replaces the "When to load which skill" table of the vocabulary skill). |
| `skills/ouds-ios-components-*/SKILL.md` (8 skills) | One "OUDS core" note under the title: design guidance, availability and accessibility principles come from the core; where to read them is in `ouds-ios-framework-usage`. |
| `skills/ouds-ios-guide-figma-to-swift/SKILL.md` | OUDS core block (guardrails, grammar, tokens, glossary); path anatomy points to `ouds-figma-token-grammar.md`. |
| `skills/ouds-ios-guide-create-theme/SKILL.md` | OUDS core block (guardrails, themes, tokens, glossary). |
| `skills/ouds-ios-guide-migration/SKILL.md` | OUDS core block (guardrails, versions, catalogue, mapping); `ouds-mapping.yaml` for products coming from ODS iOS. |
| `skills/ouds-ios-guide-tokenator-update/SKILL.md` | Marked as a contributor skill; token rules point to `ouds-token-architecture.md`. |
| `skills.sh.json` | Removes `ouds-ios-guide-vocabulary`; adds the missing `ouds-ios-components-foundations`; adds a "contributors" grouping with `ouds-ios-guide-tokenator-update`. |

## New file

| **File** | **Holds** |
|---|---|
| `skills/ouds-ios-framework-usage/references/platform-terms.md` | iOS-only terms (token provider, tuning, view modifier, `OUDSThemeableView`, umbrella products). |

## Deleted

| **Folder** | **Why** |
|---|---|
| `skills/ouds-ios-guide-vocabulary/` | Shared terms are in `ouds-glossary.md` (with the iOS names); iOS-only terms moved to `references/platform-terms.md`; its skill table moved to `ouds-ios-framework-usage` § 15. |

## Unchanged

The body of every component skill, and the body of the guides.

## Findings for the OUDS iOS team

1. `ouds-ios-components-foundations` existed but was not listed in `skills.sh.json`, so `npx skills add` didn't offer it (fixed in this proposal).
2. No iOS accessibility skill: the component skills show accessibility labels, but there is no rules / bug catalogue skill (model: `ouds-flutter-accessibility`).
3. The version check (§ 0) is new: confirm the preferred way to read the resolved version.
