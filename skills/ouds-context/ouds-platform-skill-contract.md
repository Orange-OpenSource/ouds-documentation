---
name: ouds-platform-skill-contract
description: What an OUDS platform skill (Web, Android, iOS, Flutter) contains, what it leaves to the OUDS core files, the standard "OUDS core" block it starts with, and how it is maintained.
version: 0.2.0
updated: 2026-12-03
status: draft
---

# ouds-platform-skill-contract.md

The OUDS skills work as one orchestration: the **OUDS router** (`skills/SKILL.md` in `ouds-documentation`) detects the intent, the platform and the version, and loads the **core files** (`ouds-context/`); each **platform skill** (in its library repository) gives the platform API. This file is the agreement between them. It is written for the people and agents who write or update platform skills; the router does not load it to answer users.

## 1. Two layers, one rule

| **Layer** | **Where** | **Holds** |
|---|---|---|
| OUDS core | `ouds-documentation/skills/ouds-context/` + `tokens/jsonl-ai/` | Everything that is the same on every platform: design rules, terms, token architecture, brands and themes, statuses and versions, links, accessibility and writing principles |
| Platform skill | `skills/` of each library repository (`Orange-Boosted-Bootstrap`, `ouds-android`, `ouds-ios`, `ouds-flutter`) | Everything specific to one library: install, setup, theme injection code, token accessors, component API and examples, platform pitfalls, how the platform applies the core principles |

**Rule:** a fact is written in one place. If it would be true on every platform, it belongs to the core; a platform skill links to it instead of restating it.

## 2. What a platform skill contains

1. **Front matter** following the Agent Skills standard (`name` = folder name, `description` saying when to load it), plus `license` and `metadata.library-version`: the `major.minor` of the library the skill documents, updated at each release (OUDS Web also carries it in the skill name).
2. **Scope line:** one sentence saying which platform and which audience (see § 5).
3. **The OUDS core block** (§ 4), right after the title.
4. **Version check** specific to the platform: how to read the installed library version (commands, files). The rule itself (compare `major.minor`, never fall back silently) is in `ouds-guardrails.md` § 3.
5. **Install and setup:** packages, imports, root theme injection.
6. **Theme code:** the class / package names and how to inject or tune a theme. The list of themes, their purpose and the theme rules are in `ouds-brands-themes.md`.
7. **Token access:** accessors, namespaces, generated file locations, platform helpers (mixins, modifiers). The tiers and rules are in `ouds-token-architecture.md`.
8. **Component API:** signatures, parameters, markup, code examples, platform-only components (e.g. iOS / Android bars).
9. **Platform pitfalls and troubleshooting:** errors and anti-patterns that only exist on this platform (e.g. "OUDS Web is not Tailwind", "Negative button inside `OudsColoredBox`").
10. **How the platform applies the core principles:** accessibility and localisation code patterns, each tagged with the principle it implements (`A3`, `L1`…).

## 3. What a platform skill does not contain

| **Don't write** | **Point to** |
|---|---|
| Definitions of OUDS terms (token, raw / semantic / component token, theme, Tokenator, component…) | `ouds-glossary.md` (it also gives each platform's API name) |
| A separate vocabulary skill | `ouds-glossary.md`; keep only terms that exist on one platform, in the usage skill (`references/platform-terms.md`) |
| The list of themes, what each is for, "one theme per product" | `ouds-brands-themes.md` |
| What raw, semantic, composite and component tokens are | `ouds-token-architecture.md` |
| How to read a Figma token path | `ouds-figma-token-grammar.md` |
| When to use a component, its design options and rules | the component's OUDS Hub documentation, via `ouds-components.yaml` (`hub.md`) |
| The list of components, their category, family, design status, platform availability and versions | `ouds-components.yaml` |
| URLs to the OUDS Hub, Figma or other platforms | `ouds-components.yaml` (per component), `ouds-resources.md` (everything else) |
| Accessibility principles, WCAG targets, contrast ratios | `ouds-a11y.md` |
| Writing, tone, translation rules; the "no hardcoded strings" principle | `or-voice.md`, `ouds-l10n.md` |
| "Never invent", "say when it isn't documented", "use OUDS sources only" | `ouds-guardrails.md` |
| Token values | `tokens/jsonl-ai/` |
| Correspondences with older Orange libraries (One-i, ODS) | `ouds-mapping.yaml` |

A platform skill may keep a **one-line reminder** of a core rule where an agent needs it at that exact step (e.g. "strings come from `stringResource` (L1)"), as long as it names the core file and adds nothing to it.

## 4. The OUDS core block

Every platform skill starts with this block, right after its title. Keep the wording; adapt only the platform name and the rows (list the core files the skill really needs).

```markdown
## OUDS core — read first

This skill covers OUDS <Platform> only. What every platform shares is written once in the OUDS core files and is not repeated here. Read the core file the task needs before answering; if the OUDS router already loaded it, don't load it again.

| **When the task involves** | **Core file** |
|---|---|
| any OUDS answer: exact names, nothing invented, version check, links, language | `ouds-guardrails.md` |
| which component to use, its options and design rules | `ouds-components.yaml` → the component's OUDS Hub documentation (`hub.md`) |
| whether a component exists on <Platform>, its design status and version | `ouds-components.yaml` |
| … | … |

**Where the core files are:** in the `ouds-context/` folder of the OUDS router skill when it is installed (`npx skills add Orange-OpenSource/ouds-documentation`); otherwise at `https://raw.githubusercontent.com/Orange-OpenSource/ouds-documentation/main/skills/ouds-context/<file>` (token values: `https://raw.githubusercontent.com/Orange-OpenSource/ouds-documentation/main/tokens/jsonl-ai/`). If neither can be read, say so once and continue with this skill only; never fill the gap from memory or another design system.

**Precedence:** for OUDS <Platform> APIs, this skill is the reference. For design rules, availability, status, terms, accessibility and writing principles, the core is. If they disagree, say so and follow the core.
```

Available rows (pick the ones the skill needs): guardrails, components, resources, tokens, grammar, themes, a11y, l10n, glossary, mapping — see the platform skills for examples.

## 5. Skill roles and audiences

| **Role** | **Holds** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|---|
| `-usage` | setup, themes code, tokens access, components | `using-ouds-web-version-<major>-<minor>` | `using-ouds-android` | `ouds-ios-framework-usage` + `ouds-ios-components-<group>` | `ouds-flutter-framework-usage` |
| `-figma-to-code` | Figma token path → platform name | in `-usage` › `references/utilities/figma-tokens.md` | to create | `ouds-ios-guide-figma-to-swift` | `ouds-flutter-figma-to-dart` |
| `-theme` | custom / brand theme | in `-usage` › `references/foundation/options.md` | to create | `ouds-ios-guide-create-theme` | in `ouds-flutter-migration-guide` § 2.7 |
| `-migration` | from older libraries or versions | `migrate-to-ouds-web` | to create | `ouds-ios-guide-migration` | `ouds-flutter-migration-guide` |
| `-accessibility` | platform patterns for A1–A12, bug catalogue | in `-usage` › `references/getting-started/accessibility.md` | to create | to create | `ouds-flutter-accessibility` |
| contributor | maintaining the library itself (generation checks, demo app, repo tests) | — | `maintenance/update-skills-prompt.md` | `ouds-ios-guide-tokenator-update` | parts of `ouds-flutter-framework-usage` § 6 and § 8 |

**Audience:** *consumer* skills help teams build products with the library; *contributor* skills help the OUDS team maintain the library. State the audience in the scope line. Don't mix both in one skill: contributor steps (demo registration, running every package's tests, Tokenator review) confuse agents working in a product.

The OUDS router maps each role to these names (`skills/SKILL.md` § 6). When a skill is renamed, added or removed, update that table in the same change.

## 6. Maintenance

1. **Core first.** Before adding content to a platform skill, check whether it is shared by every platform. If it is, propose it to the core (issue or pull request in `ouds-documentation`), not to the platform skill.
2. **Generated sources.** OUDS Web skills are generated at each library release from `Orange-Boosted-Bootstrap/skills/` into `ouds-web-skills`; edit the source, never the published copy. The other platforms publish from their own `skills/` folder.
3. **Principle ids.** Tag platform accessibility and localisation patterns with the core principle they implement (`A1`–`A12` in `ouds-a11y.md`, `L1`–`L5` in `ouds-l10n.md` § 7). When a platform documents a principle that was "—" in the core tables, tell the core maintainers so the cell can be filled.
4. **Names and options.** Component and option names follow the OUDS Hub exactly (`ouds-guardrails.md` § 1). If the library API uses another name, show the API name in code and the OUDS name in text.
5. **Categories.** Group components by the 7 OUDS Hub categories of `ouds-components.yaml` (Action, Content display, Control, Dialog, Indicator, Layout, Navigation); never keep a component list of your own. To do: the Android and iOS skills still group components their own way (actions, controls, dialogs, indicators, layouts, navigations, content display, foundations); align them on the 7 categories.

## Changelog

- 0.2.0 — 2026-12-03 — Core rows point to `ouds-components.yaml` and `ouds-resources.md` (replace the catalogue, `Ouds-versions.yaml` and `Ouds-links.md`); maintenance rule 5: align the platform skills on the 7 OUDS Hub categories.
- 0.1.0 — 2026-11-29 — First version: layers, content rules, the OUDS core block, roles and audiences, maintenance.
