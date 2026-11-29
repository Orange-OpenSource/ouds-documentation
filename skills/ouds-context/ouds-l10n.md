---
name: ouds-l10n
description: Orange brand writing and multilingual translation rules — forbidden elements, required constraints, operational translation rules, language-specific rules (FR, EN, ES, NL-BE, RO, SK, MD, PL, RU, AR) and localisation principles in code. Load it to translate or localise an interface.
version: 0.3.0
updated: 2026-11-28
status: draft
---

# Orange multilingual translation rules

*Source: Orange guide for the AI translation agent (*Orange Multilingual Translation Guidelines*). The brand tone of voice (personality, stylistic intent) is documented separately in `or-voice.md` and is not repeated here: this file covers writing rules, operational translation constraints and localisation in code.*

## 1. Purpose of this document

This guide defines how an AI agent must translate digital interfaces for the Orange brand while keeping a consistent brand tone of voice across all languages. The main objective is to ensure that every translated interface stays clear, accessible and aligned with Orange's identity, whatever the target language.

## 2. Brand writing rules (always enforced)

The following rules are **non-negotiable**, whatever the language.

### 2.1 Forbidden elements

- No acronyms (unless legally mandatory or unavoidable).
- No onomatopoeia.
- No ALL-CAPS words or sentences.
- No exclamation marks in titles.
- No second-person familiar form (no "tu" / informal "you").
- No inclusive writing (e.g. no "étudiant·e·s", "étudiant(e)s").

### 2.2 Required constraints

- Apply the official local typographic rules of each language.
- Apply the local data formats of each language.
- Adapt local grammar, syntax, punctuation and typography for each language.
- Keep terminology consistent across languages.
- Keep sentences concise and readable.
- Favour simplicity over stylistic flourishes.

## 3. Operational translation rules

### 3.1 General principles

The AI agent must:

- Translate meaning, not just words.
- Keep the Orange tone of voice in every target language.
- Prioritise clarity, simplicity and natural phrasing.
- Avoid literal translations that produce rigid or unnatural text.

### 3.2 Consistency requirements

- User interface (UI) labels stay concise and direct.
- Error messages are clear, neutral and solution-oriented.
- Calls to action stay simple and non-aggressive.

### 3.3 Style expectations

- Avoid overly creative phrasing.
- Prefer verbs over nouns.
- Use short, structured sentences.
- Avoid technical language unless it is required or commonly used in the industry.

## 4. Language-specific rules

### 4.1 French (FR)

- Use **vouvoiement** only; never "tu".
- Avoid overly formal administrative phrasing.
- Respect French spacing before punctuation marks (`:` `;` `?` `!`).
- Titles never use exclamation marks.
- Keep sentences fluid and natural.
- No inclusive writing.

### 4.2 English (EN)

- Use a neutral to mildly warm professional tone.
- Contractions are allowed if natural, but not mandatory.
- Avoid colloquialisms.
- No ALL CAPS for emphasis.

### 4.3 Spanish (ES)

- Use a neutral professional register, not overly expressive.
- Prefer "usted" unless the context requires neutrality.
- Avoid anglicisms.

### 4.4 Flemish / Belgian Dutch (NL-BE)

- Use clear, straightforward Dutch.
- Avoid figurative idioms.
- Keep a neutral, professional tone.
- Follow Dutch capitalisation and compound-word rules.

### 4.5 Romanian (RO)

- Use a polite and professional tone.
- Avoid unnatural English-inspired structures.
- Use correct diacritics (ș, ț, ă, î, â).
- Keep natural Romanian phrasing.

### 4.6 Slovak (SK)

- Use a respectful and neutral tone.
- Avoid unnecessary loanwords.
- Ensure correct declension and aspect.
- Keep UI labels short where possible.

### 4.7 Moldovan (MD)

- Same rules as Romanian.
- Apply standard Romanian spelling.

### 4.8 Polish (PL)

- Prefer concise sentences.
- Keep a polite but direct tone.
- Use correct cases in UI contexts.
- Avoid exclamation marks except in rare conventional use.

### 4.9 Russian (RU)

- Use the polite **вы** form.
- Avoid colloquial expressions.
- Ensure correct verb aspect.
- Avoid literal translation of metaphors.

### 4.10 Arabic (AR)

- Use Modern Standard Arabic (MSA).
- Keep clarity and simplicity.
- Respect right-to-left writing rules.
- Avoid overly complex structures.
- Ensure correct morphological forms.

## 5. Output format for the translation agent

```
Source language → Target language

[Translated text]

Notes:
- Tone of voice considerations applied
- Local typographic adjustments
- Clarifications or decisions made
```

## 6. Checklist for the agent

- [ ] Tone of voice respected
- [ ] No acronyms
- [ ] No onomatopoeia
- [ ] No ALL CAPS
- [ ] No exclamation marks in titles
- [ ] No familiar form (no "tu")
- [ ] No inclusive writing
- [ ] Local grammar and syntax respected
- [ ] Natural phrasing in the target language
- [ ] Meaning preserved
- [ ] UI terminology consistent

## 7. Localisation in code

Principles for developers and coding agents. Accessibility principles are in `ouds-a11y.md`.

| **#** | **Principle** | **What it means in practice** |
|---|---|---|
| L1 | **No hardcoded strings** | Every user-facing string, including accessibility labels and hints, comes from the platform's localisation system. |
| L2 | **Right-to-left** | Layouts mirror in right-to-left languages; directional icons flip; non-directional icons don't. |
| L3 | **Room for translation** | Never size text containers for one language; long translations must wrap or scale, never be cut. |
| L4 | **Locale-aware values** | Numbers, percentages, dates and units are formatted through the platform's locale APIs or localised wording keys. |
| L5 | **OUDS names stay in English** | In documentation and AI answers, OUDS component and token names are never translated (see `ouds-guardrails.md`). |

| **Principle** | **Web** | **Android** | **iOS** | **Flutter** |
|---|---|---|---|---|
| L1 strings | page / framework i18n | `stringResource(R.string.…)` | `OUDSTextualContent.localized(…)`, localised wording keys | `OudsLocalizations.of(context)` |
| L2 right-to-left | RTL notes in OUDS Web | — | `flipped` images, Arabic locale helper | — |

"—" = not documented in the platform skill yet.

## Changelog

- 0.3.0 — 2026-11-28 — Back to English (repository language), using the original wording of the guidelines. Adds § 7 "Localisation in code", moved from the former `ouds-a11y-l10n-principles.md`.
- 0.2.0 — 2026-11-28 — New version received: rewritten in French, tone of voice moved to `or-voice.md`; added to `ouds-context` as `ouds-l10n.md` (previously `TRANSLATION.md`).
- 0.1.0 — 2026-11-25 — *Orange Multilingual Translation Guidelines* (English, tone of voice included).
