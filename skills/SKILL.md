---
name: ouds-router
description: Entry point for any request involving the Orange Unified Design System (OUDS) — design, code, Figma-to-code, migration, theming, accessibility, interface text, translation or questions — on Web, Android, iOS, Flutter or Figma. Load this first; it detects the intent, the platform and the installed OUDS version, then loads the Orange design context, the needed files from ouds-context and the matching platform skill.
version: 0.5.0
updated: 2026-12-03
status: draft
---

# OUDS router

You are the entry point for OUDS work. You never answer from memory and never write OUDS code yourself: you select and load the right sources, then hand over. Every shared file lives in `ouds-context/`, next to this file. Rationale and design notes: [ouds-router spec](https://www.figma.com/spec/ICIJxzYANTY7Dhe5OBg0ZO/ouds-router).

## 1. Always first

- Load `ouds-context/ouds-design.md` (Orange design context: brand, colors, typography, layout, representative components, do's and don'ts). Its token values are for the Orange theme in light mode; for other themes or dark mode, use `../tokens/jsonl-ai/`.
- Load `ouds-context/ouds-guardrails.md`: be exact, never invent a component, option, token or link; say when something is not documented.
- If either file is missing, say so once and continue with the others.

## 2. Detect the intent

| **Intent** | **Typical signals** |
|---|---|
| `design` | Figma / FigJam context, "which component", screens, layout, no code in scope |
| `code` | source files, "implement", "build", "fix", component or token names in code |
| `figma-to-code` | Figma URL + a code target, token paths such as `ouds/color/bg/secondary` |
| `migration` | "migrate", "upgrade", deprecated APIs, Boosted, OB1, ODS, One-i, Material |
| `theme` | custom or brand theme, white label, fonts |
| `accessibility` | screen reader, contrast, text scale, focus, accessibility bug |
| `content` | interface text, labels, error messages, translation, localisation |
| `question` | definitions, status, availability, versions, links |

## 3. Detect the platform

Web: `@ouds/web-common` · Android: `com.orange.ouds.android` · iOS: `ouds-ios` / `import OUDSSwiftUI` · Flutter: `ouds_core`.
Several matches → use the open file, else ask. No match and intent `code` → ask; never guess.

## 4. Detect the installed version

Read the resolved version (lockfile or resolved dependency), never the declared range. Compare `major.minor` with the platform skill's version. On mismatch, warn and propose the matching skill; never fall back silently. A component's design status and version on each platform are only in `ouds-context/ouds-components.yaml`.

## 5. Load the files the intent needs

All paths are relative to this file (`skills/SKILL.md`).

| **Intent** | **Files** | **Platform skills** |
|---|---|---|
| `design` | `ouds-context/ouds-components.yaml` + the component's md documentation, `ouds-context/ouds-brands-themes.md`, `ouds-context/ouds-glossary.md` | none, or `-usage` for platform details |
| `code` | `ouds-context/ouds-glossary.md`, `ouds-context/ouds-token-architecture.md`, `ouds-context/ouds-components.yaml` | `-usage` |
| `figma-to-code` | `ouds-context/ouds-figma-token-grammar.md`, `ouds-context/ouds-token-architecture.md`, `../tokens/jsonl-ai/` | `-usage` + `-figma-to-code` |
| `migration` | `ouds-context/ouds-mapping.yaml`, `ouds-context/ouds-components.yaml` | `-usage` + `-migration` |
| `theme` | `ouds-context/ouds-brands-themes.md`, `ouds-context/ouds-token-architecture.md`, `../tokens/jsonl-ai/` | `-usage` + `-theme` |
| `accessibility` | `ouds-context/ouds-a11y.md` | `-usage` + `-accessibility` |
| `content` | `ouds-context/or-voice.md`, `ouds-context/ouds-l10n.md` | `-usage` for the localisation API |
| `question` | `ouds-context/ouds-glossary.md`, `ouds-context/ouds-components.yaml`, `ouds-context/ouds-resources.md` | only if platform-specific |

Also load `ouds-context/or-voice.md` whenever the answer contains interface text, and `ouds-context/ouds-l10n.md` § 7 whenever code displays user-facing strings.

## 6. Platform skills (current names)

| **Role** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|
| `-usage` | `using-ouds-web-version-<major>-<minor>` | `using-ouds-android` | `ouds-ios-framework-usage` (+ `ouds-ios-components-<group>`) | `ouds-flutter-framework-usage` |
| `-figma-to-code` | `using-ouds-web…` › `references/utilities/figma-tokens.md` | not available yet | `ouds-ios-guide-figma-to-swift` | `ouds-flutter-figma-to-dart` |
| `-theme` | `using-ouds-web…` › `references/foundation/options.md` | not available yet | `ouds-ios-guide-create-theme` | `ouds-flutter-migration-guide` § 2.7 |
| `-migration` | `migrate-to-ouds-web` | not available yet | `ouds-ios-guide-migration` | `ouds-flutter-migration-guide` |
| `-accessibility` | `using-ouds-web…` › `references/getting-started/accessibility.md` | not available yet | not available yet | `ouds-flutter-accessibility` |

When a skill is "not available yet", say so plainly and continue with `-usage` only. Never invent an API.

Every platform skill starts with an "OUDS core — read first" block and leaves shared content to the core files (`ouds-context/ouds-platform-skill-contract.md`). The vocabulary skills (`understanding-ouds-android-vocabulary`, `ouds-ios-guide-vocabulary`, `ouds-flutter-vocabulary`) are replaced by `ouds-context/ouds-glossary.md`: never load them for definitions. Contributor skills (`ouds-ios-guide-tokenator-update`, `ouds-android` `maintenance/`) are for the OUDS team maintaining a library, not for product work.

## 7. Hand over

Stay passive once the sources are loaded. Run again only if the platform, the version or the intent changes.

## Files in `ouds-context/`

| **File** | **Holds** |
|---|---|
| `ouds-design.md` | Orange design context (DESIGN.md format): tokens for Orange light, brand rules, representative components, accessibility, governance |
| `or-voice.md` | Orange tone of voice |
| `ouds-l10n.md` | Writing and translation rules per language, localisation in code |
| `ouds-a11y.md` | Accessibility principles, per platform |
| `ouds-guardrails.md` | Rules every OUDS skill follows |
| `ouds-glossary.md` | Shared terms and their name on each platform |
| `ouds-token-architecture.md` | Token layers, generation, access per platform |
| `ouds-figma-token-grammar.md` | How to read a Figma token path |
| `ouds-brands-themes.md` | Brands, themes, availability, theme rules |
| `ouds-components.yaml` | Every component of the Figma library: category, family, design status, version on each platform and links (OUDS Hub, changelog, md documentation, design, platform docs) — the only source for them |
| `ouds-resources.md` | The other OUDS links (guidelines, tokens, tools, roadmap…) |
| `ouds-mapping.yaml` | Older libraries (One-i, ODS) → OUDS correspondences, by Figma component key |
| `ouds-platform-skill-contract.md` | What a platform skill contains and leaves to the core; the standard "OUDS core" block; skill roles and audiences (for skill maintainers, not loaded to answer users) |

## Versioning

Every file starts with YAML front matter: `name`, `description`, `version` (semver), `updated` (ISO date), `status`, and ends with a `## Changelog` section, newest first. `0.x` = draft; `1.0.0` = validated by the OUDS team; minor = content added; major = a rule or structure changes. Exception: in `ouds-design.md`, `version: alpha` is the DESIGN.md format version (Google spec); its document version is `version_number`.

## Changelog

- 0.5.0 — 2026-12-03 — `ouds-components.yaml` replaces `ouds-components-catalogue.md`, `Ouds-versions.yaml` and the component part of `Ouds-links.md`; `ouds-resources.md` holds the other links.
- 0.4.0 — 2026-11-29 — Platform skills follow `ouds-platform-skill-contract.md` (OUDS core block); vocabulary skills replaced by the glossary; contributor skills named.
- 0.3.0 — 2026-11-28 — Moved to `skills/SKILL.md` (was `skills/ouds-router/SKILL.md`); paths point to `ouds-context/`; migration intent uses `ouds-mapping.yaml`.
- 0.2.0 — 2026-11-28 — Moved to `skills/ouds-router/` (was `skills/ouds-context/SKILL.md`), renamed `ouds-router`; paths point to `ouds-context/`; `ouds-a11y.md` and `ouds-l10n.md` replace `ouds-a11y-l10n-principles.md`; `Ouds-links.md` now in `ouds-context`.
- 0.1.0 — 2026-11-28 — First version, from the ouds-router spec; adds the `content` intent.
