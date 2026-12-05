# Proposal — OUDS Web skills (temporary)

> Temporary file. This folder proposes the new structure of the OUDS Web skills. Once agreed, its `skills/` content goes to its target location and this folder is deleted.

- **Target:** `Orange-OpenSource/Orange-Boosted-Bootstrap` › `skills/` (source). The skills are generated from there into `Orange-OpenSource/ouds-web-skills` at each release (`using-ouds-web-version-major-minor` → `using-ouds-web-version-<major>-<minor>`).
- **Rules followed:** `ouds-documentation/skills/ouds-context/ouds-platform-skill-contract.md`.
- Paths below are written as in the target repository.

## Changed files

| **File** | **Change** |
|---|---|
| `skills/using-ouds-web-version-major-minor/SKILL.md` | Adds the audience line and the "OUDS core — read first" block. Version check: names the shared rule. Quick start: theme purposes and the "one theme" rule point to `ouds-brands-themes.md` (package table kept). Components: design guidance points to the OUDS Hub via the catalogue. "Not yet documented": availability points to `ouds-components.yaml`. Reference descriptions updated. |
| `…/references/foundation/tokens.md` | Tier definitions point to `ouds-token-architecture.md`; keeps OUDS Web files, CSS variables, `get-font-size()` and the access table. |
| `…/references/foundation/themes.md` | Theme purposes and rules point to `ouds-brands-themes.md`; keeps packages and logos. |
| `…/references/getting-started/accessibility.md` | Principles point to `ouds-a11y.md`; each OUDS Web technique tagged with its principle (A2, A3, A4, A8, A9, A10). |
| `…/references/getting-started/component-versioning.md` | Status and versions point to `ouds-components.yaml`; the OUDS Hub statuses URL is removed (links come from `ouds-components.yaml` and `ouds-resources.md`). |
| `skills/migrate-to-ouds-web/SKILL.md` | Adds the OUDS core block (guardrails, catalogue, versions, glossary) and states that Boosted / OB1 are only migration sources. |

## Unchanged

All other `references/` files (components, layout, utilities, getting started, foundation): they are OUDS Web API.

## Findings for the OUDS Web team

1. `references/foundation/colors.md` lists **raw** colors as "available", while raw tokens are not for product code (`ouds-token-architecture.md` § 5, and this skill's own `tokens.md`). To check: keep as information, or point to semantic color utilities.
2. The published `migrate-to-ouds-web` in `ouds-web-skills` is older than the source (lockfile detection, `update-guide.md` path). Republish.
3. `ouds-web-skills/README.md` shows `using-ouds-web-1.5/` in "Repository structure"; the real name is `using-ouds-web-version-1-5`.
4. Reconcile the "Not yet documented" list with `ouds-components.yaml` (`web.version`) at each release, so an agent never sees "released" in one place and "not documented" in the other without explanation.
5. Skills to consider: a Figma-to-code skill could stay inside `-usage` (`figma-tokens.md`) as today; an OUDS Web accessibility skill modelled on `ouds-flutter-accessibility` would fill the "—" cells of `ouds-a11y.md` § 3.
