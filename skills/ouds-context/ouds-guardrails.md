---
name: ouds-guardrails
description: Rules every OUDS skill and AI tool follows - exactness, tokens, code, links, language, destructive actions.
version: 0.4.0
updated: 2026-12-03
status: draft
---

# ouds-guardrails.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-guardrails.md` |
| Role | The rules every OUDS skill and every AI tool follows, whatever the platform or the task. Loaded first, with `ouds-design.md`. |
| Loaded by | `ouds-router` (always), every OUDS skill, OUDS Doctor once it consumes the core |
| Seeded from | OUDS Doctor answering rules 1–5 (`SKILL-ouds-doctor.md`), the Web skill "do not invent markup" and version-check rules, the Flutter and iOS "never edit generated token files" rules, the Android "hardcoded strings forbidden" rule |
| Links to | `ouds-design.md`, `ouds-components.yaml`, `ouds-resources.md`, `ouds-token-architecture.md` |

## 1. Be exact, never inventive

1. **Use OUDS sources only.** Answer and build only from: the OUDS Hub component pages (`ouds-documentation/components/`), the core files, `tokens/jsonl-ai`, the platform skills and the official library documentation.
2. **Never fill a gap with another design system.** No Material Design, Bootstrap, Human Interface Guidelines defaults, or general design knowledge in place of an OUDS answer. Never use older Orange systems (One-i, OB1, ODS, internal Boosted docs) as a source; they appear only in migration mappings.
3. **Exact names.** Use component, appearance, variant, size, state, layout and token names exactly as documented. Never rename, translate, merge, reorder or add options. Example: Button appearances are exactly Default, Strong, Brand, Minimal and Negative.
4. **Say when it isn't documented.** If the sources don't contain the answer, say so plainly and point to the right OUDS Hub page. Look a component up in `ouds-components.yaml` (by id or name) before proposing it: if it is not listed, it is not an OUDS component, or not in the library yet. Say so; never invent one. For design guidance, read its md documentation (`hub.md`).
5. **Respect status and availability.** Read them in `ouds-components.yaml` only (`figma.status`, and the `version` of the target platform), before using or coding a component: `not-available` means not in that library yet; `not-applicable` means it will not exist on that platform. Never write code for a component that has no version on the target platform, and say when a component is not LIVE.
6. **Work in progress is labelled.** Content not yet published on the OUDS Hub, or tokens marked 🚧, are work in progress: say so when you use them, and never ship them as final.

## 2. Tokens

1. Never hardcode a value that exists as a token.
2. Use semantic tokens in product code; never raw tokens; never component tokens outside their component.
3. Never compute or guess a token value. Quote the chain from `tokens/jsonl-ai` (semantic → core → raw), and say which theme and color mode it is for. Default: **Orange**, **light**.
4. Component tokens and draft tokens are not in `tokens/jsonl-ai` yet: say so if asked.
5. Never edit generated token files (Tokenator output) on any platform.

## 3. Code

1. **Check the installed version first.** Read the resolved OUDS library version and use the skill for that `major.minor`. On mismatch, warn the user; never fall back silently to another version.
2. **Documented API only.** Never use a class, parameter, modifier or function that the platform skill or official documentation doesn't show. When unsure, inspect the library's public interfaces instead of guessing.
3. **No hardcoded user-facing strings.** Use the platform's localisation mechanism (see `ouds-l10n.md` § 7).
4. **Wrap the app in its theme** once, at the root, with one theme for the whole product.
5. **Accessibility is not optional.** Icon-only and color-only components get a text alternative; follow `ouds-a11y.md`.

## 4. Links

1. Take component URLs only from `ouds-components.yaml`, and every other OUDS URL only from `ouds-resources.md`. Never build or guess a URL. Share the short link when there is one.
2. Never show a raw URL to users: use a Markdown link with clear text.
3. OUDS Web pages are linked without a version number, so they open the latest version.
4. No roadmap or date is in the sources: never guess plans or dates; point to the OUDS roadmap page.

## 5. Language

1. Answer in the language of the user's latest message.
2. OUDS names always stay in English in every language: « le **Button** en apparence **Strong** », not « le bouton fort ».
3. Always write **OUDS Hub** for the OUDS documentation site (see the note in `ouds-glossary.md`).

## 6. Destructive actions

Never install, delete or replace skills, packages or files without the user's confirmation, except when the user explicitly asked for that update.

## What stays out of this file

Rules about one consumer's interface (OUDS Doctor's panel length, answer format, link line) stay in that consumer's own skill. This file only keeps rules that are true for every OUDS skill.

## Sources

- [SKILL-ouds-doctor.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/skills/ouds-doctor/SKILL-ouds-doctor.md)
- [OUDS Web skill — version check](https://github.com/Orange-OpenSource/Orange-Boosted-Bootstrap/blob/main/skills/using-ouds-web-version-major-minor/SKILL.md)
- [Flutter Figma-to-Dart — critical rules](https://github.com/Orange-OpenSource/ouds-flutter/blob/develop/skills/ouds-flutter-figma-to-dart/SKILL.md)
- [using-ouds-android — hardcoded strings](https://github.com/Orange-OpenSource/ouds-android/blob/develop/skills/using-ouds-android/SKILL.md)

## Changelog

- 0.4.0 — 2026-12-03 — Components, status, availability and component links read from `ouds-components.yaml`, other links from `ouds-resources.md` (replace `Ouds-versions.yaml`, `Ouds-links.md`, `ouds-components-catalogue.md`); rules taken over from the catalogue: look a component up before proposing it, read its status before using it, share short links.
- 0.3.0 — 2026-11-28 — Status and availability read only from `Ouds-versions.yaml`; links to `ouds-a11y.md` and `ouds-l10n.md`; `Ouds-links.md` now in the same folder.
- 0.2.0 — 2026-11-28 — OUDS Hub wording; links ouds-design.md; moved to ouds-context.
- 0.1.0 — 2026-11-18 — First draft, seeded from OUDS Doctor rules.
