---
name: ouds-components-catalogue
description: OUDS components by OUDS Hub category and family, with a link to each component's md documentation. Status and versions are in Ouds-versions.yaml; other links in Ouds-links.md.
version: 0.4.1
updated: 2026-11-28
status: draft
---

# ouds-components-catalogue.md

| **Field** | **Value** |
|---|---|
| Target path | `ouds-documentation/skills/ouds-context/ouds-components-catalogue.md` |
| Role | The list of OUDS components with their category, family and Markdown documentation. Answers "is it an OUDS component, where does it belong, and where is it documented?". |
| Loaded by | `ouds-router` (intents: design, code, migration, question), every platform `-usage` skill, OUDS Doctor once it consumes the context files |
| Seeded from | `Ouds-links.md` v2.0.0 (category, family, md documentation link) |
| Links to | `Ouds-versions.yaml` (design status and version on each platform — the only place for them), `Ouds-links.md` (all URLs per component), `ouds-glossary.md`, `ouds-mapping.yaml` (older libraries → OUDS, by Figma key) |

## How to use this file

- **Before proposing a component**, check it is listed here. If it is not, it is not an OUDS component (or not documented yet): say so; never invent one.
- **Before using or coding a component**, read its design status and its version on the target platform in `Ouds-versions.yaml`. This file deliberately holds no status or availability.
- **For design guidance** (definition, anatomy, when to use, do / don't, accessibility), read the component's **md documentation**: the full OUDS Hub content in Markdown, in the `ouds-documentation` repository.
- **For any other link** (OUDS Hub page, changelog, design file, platform documentation), use `Ouds-links.md` with the component `id`. Never build a URL.
- Use component, category and family names exactly as written here.

**Vocabulary** (see `ouds-glossary.md`): a **category** is the top-level grouping of the OUDS Hub (Action, Content display, Control, Dialog, Indicator, Layout, Navigation). A **family** is a group of related components inside a category, as in Figma and on the OUDS Hub (e.g. the Button family: Assistant button, Button, Expand button, Navigation button, Social button).

**68 entries, 7 categories, 16 families.** `Ouds-versions.yaml` lists more records (work-in-progress components and variant records); entries missing here are to be added when they get an id in `Ouds-links.md`.

## Components by category

### Action

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Assistant button | `assistant-button` | Button | [ai_assistant/assistant_button/assistant_button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/ai_assistant/assistant_button/assistant_button.md) |
| Button | `button` | Button | [action/button/button/button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/button/button/button.md) |
| Expand button | `expand-button` | Button | [action/button/expand_button/expand_button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/button/expand_button/expand_button.md) |
| Navigation button | `navigation-button` | Button | [action/button/navigation_button/navigation_button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/button/navigation_button/navigation_button.md) |
| Social button | `social-button` | Button | [action/button/social_button/social_button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/button/social_button/social_button.md) |
| Assistant icon | `assistant-icon` | Icon | [ai_assistant/assistant_icon/assistant_icon.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/ai_assistant/assistant_icon/assistant_icon.md) |
| Interactive icon | `interactive-icon` | Icon | [action/icon/interactive_icon/interactive_icon.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/icon/interactive_icon/interactive_icon.md) |

### Content display

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Accordion Q&A | `accordion-qa` | Accordion | [content_display/accordion/accordion_qa/accordion_qa.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/accordion/accordion_qa/accordion_qa.md) |
| Accordion card item | `accordion-card-item` | Accordion | [content_display/accordion/accordion_card_item/accordion_card_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/accordion/accordion_card_item/accordion_card_item.md) |
| Accordion list item | `accordion-list-item` | Accordion | [content_display/accordion/accordion_list_item/accordion_list_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/accordion/accordion_list_item/accordion_list_item.md) |
| Action card container | `action-card-container` | Card | [content_display/card/action_card_container/action_card_container.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/card/action_card_container/action_card_container.md) |
| Content card container | `content-card-container` | Card | [content_display/card/content_card_container/content_card_container.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/card/content_card_container/content_card_container.md) |
| Static card item | `static-card-item` | List item | [navigation/list_item/static_card_item/static_card_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/list_item/static_card_item/static_card_item.md) |
| Static list item | `static-list-item` | List item | [navigation/list_item/static_list_item/static_list_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/list_item/static_list_item/static_list_item.md) |
| Typography | `typography` | Typography | not available |
| Typography body | `typography-body` | Typography | [foundation/typography/body/body.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/foundation/typography/body/body.md) |
| Typography code | `typography-code` | Typography | [foundation/typography/code/code.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/foundation/typography/code/code.md) |
| Typography display | `typography-display` | Typography | [foundation/typography/display/display.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/foundation/typography/display/display.md) |
| Typography heading | `typography-heading` | Typography | [foundation/typography/heading/heading.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/foundation/typography/heading/heading.md) |
| Typography label | `typography-label` | Typography | [foundation/typography/label/label.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/foundation/typography/label/label.md) |
| Bullet List | `bullet-list` | — | [content_display/bullet_list/bullet_list.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/content_display/bullet_list/bullet_list.md) |

### Control

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Assistant chat input | `assistant-chat-input` | Chat input | [control/assistant_chat_input/assistant_chat_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/assistant_chat_input/assistant_chat_input.md) |
| Chat input | `chat-input` | Chat input | [control/chat_input/chat_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/chat_input/chat_input.md) |
| Expand filter chip | `expand-filter-chip` | Chip | [control/chip/filter_chip_expand/filter_chip_expand.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/chip/filter_chip_expand/filter_chip_expand.md) |
| Filter chip | `filter-chip` | Chip | [control/chip/filter_chip/filter_chip.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/chip/filter_chip/filter_chip.md) |
| Suggestion chip | `suggestion-chip` | Chip | [control/chip/suggestion_chip/suggestion_chip.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/chip/suggestion_chip/suggestion_chip.md) |
| Checkbox | `checkbox` | — | [control/checkbox/checkbox.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/checkbox/checkbox.md) |
| PIN code input | `pin-code-input` | — | [control/pin_code_input/pin_code_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/pin_code_input/pin_code_input.md) |
| Password input | `password-input` | — | [control/password_input/password_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/password_input/password_input.md) |
| Phone number input | `phone-number-input` | — | [control/phone_number_input/phone_number_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/phone_number_input/phone_number_input.md) |
| Quantity input | `quantity-input` | — | [control/quantity_input/quantity_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/quantity_input/quantity_input.md) |
| Radio button | `radio-button` | — | [control/radio_button/radio_button.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/radio_button/radio_button.md) |
| Select input | `select-input` | — | [control/select_input/select_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/select_input/select_input.md) |
| Switch | `switch` | — | [control/switch/switch.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/switch/switch.md) |
| Text area | `text-area` | — | [control/text_area/text_area.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/text_area/text_area.md) |
| Text input | `text-input` | — | [control/text_input/text_input.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/control/text_input/text_input.md) |

### Dialog

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Alert banner | `alert-banner` | Alert | [dialog/Alert/alert_banner/alert_banner.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/Alert/alert_banner/alert_banner.md) |
| Alert message | `alert-message` | Alert | [dialog/Alert/alert_message/alert_message.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/Alert/alert_message/alert_message.md) |
| Inline alert | `inline-alert` | Alert | [dialog/Alert/inline_alert/inline_alert.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/Alert/inline_alert/inline_alert.md) |
| Toast | `toast` | Alert | [dialog/toast/toast.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/toast/toast.md) |
| Fullscreen dialog | `fullscreen-dialog` | Modal | [dialog/modal/fullscreen_dialog/fullscreen_dialog.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/modal/fullscreen_dialog/fullscreen_dialog.md) |
| Modal dialog | `modal-dialog` | Modal | [dialog/modal/modal_dialog/modal_dialog.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/modal/modal_dialog/modal_dialog.md) |
| Bottom sheet | `bottom-sheet` | Sheet | not available |
| Side sheet | `side-sheet` | Sheet | [dialog/sheet/side_sheet/side_sheet.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/dialog/sheet/side_sheet/side_sheet.md) |

### Indicator

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Badge | `badge` | Badge | [indicator/badge/badge/badge.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/badge/badge/badge.md) |
| Badge count | `badge-count` | Badge | [indicator/badge/badge_count/badge_count.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/badge/badge_count/badge_count.md) |
| Badge icon | `badge-icon` | Badge | [indicator/badge/badge_icon/badge_icon.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/badge/badge_icon/badge_icon.md) |
| Status icon | `status-icon` | Icon | [action/icon/status_icon/status_icon.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/action/icon/status_icon/status_icon.md) |
| Circular progress indicator | `circular-progress-indicator` | Progress indicator | [indicator/progress_indicator/circular_progress_indicator/circular_progress_indicator.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/progress_indicator/circular_progress_indicator/circular_progress_indicator.md) |
| Linear progress indicator | `linear-progress-indicator` | Progress indicator | [indicator/progress_indicator/linear_progress_indicator/linear_progress_indicator.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/progress_indicator/linear_progress_indicator/linear_progress_indicator.md) |
| Categorical tag | `categorical-tag` | Tag | [indicator/tag/categorical_tag/categorical_tag.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/tag/categorical_tag/categorical_tag.md) |
| Input tag | `input-tag` | Tag | [indicator/tag/input_tag/input_tag.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/tag/input_tag/input_tag.md) |
| Tag | `tag` | Tag | [indicator/tag/tag/tag.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/tag/tag/tag.md) |
| Skeleton | `skeleton` | — | [indicator/skeleton/skeleton.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/indicator/skeleton/skeleton.md) |

### Layout

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Divider | `divider` | — | [layout/divider/divider.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/layout/divider/divider.md) |

### Navigation

| **Component** | **id** | **Family** | **md documentation** |
|---|---|---|---|
| Expand link | `expand-link` | Link | [navigation/link/expand_link/expand_link.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/link/expand_link/expand_link.md) |
| Link | `link` | Link | [navigation/link/link/link.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/link/link/link.md) |
| Navigation card item | `navigation-card-item` | List item | [navigation/list_item/navigation_card_item/navigation_card_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/list_item/navigation_card_item/navigation_card_item.md) |
| Navigation list item | `navigation-list-item` | List item | [navigation/list_item/navigation_list_item/navigation_list_item.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/list_item/navigation_list_item/navigation_list_item.md) |
| Android App bar | `android-app-bar` | Mobile Android and iOS bars | not available |
| Android Navigation bar | `android-navigation-bar` | Mobile Android and iOS bars | not available |
| Android Status bar | `android-status-bar` | Mobile Android and iOS bars | not available |
| Android Tool bar | `android-tool-bar` | Mobile Android and iOS bars | not available |
| iOS Tab bar | `ios-tab-bar` | Mobile Android and iOS bars | not available |
| iOS Tool bar bottom | `ios-tool-bar-bottom` | Mobile Android and iOS bars | not available |
| iOS Tool bar top | `ios-tool-bar-top` | Mobile Android and iOS bars | not available |
| Breadcrumb | `breadcrumb` | — | [navigation/breadcrumb/breadcrumb.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/components/navigation/breadcrumb/breadcrumb.md) |

### Not categorised yet

| **Component** | **id** |
|---|---|
| Home indicator | `home-indicator` |

## Differences to check

| **Topic** | **What the sources say** |
|---|---|
| Categories vs repository folders | The repository folders don't always match the OUDS Hub categories in `Ouds-links.md`: Assistant button and Assistant icon (Action) live in `components/ai_assistant/`; the Typography components (Content display) in `components/foundation/`; Static card item and Static list item (Content display) in `components/navigation/`; Status icon (Indicator) in `components/action/`. Align folders and categories, or document the exceptions. |
| Home indicator | No category, no family and no md documentation yet. |
| Bottom sheet, Typography | No md documentation yet. |
| Platform skills | The Android and iOS skills group components their own way (actions, controls, dialogs, indicators, layouts, navigations, content display, foundations). Align them on the 7 OUDS Hub categories above. |

## How this file is maintained

1. Category, family and md documentation come from `Ouds-links.md`; status and versions stay in `Ouds-versions.yaml` and are never copied here.
2. Regenerated when `Ouds-links.md` changes; the date and source version are written at the top.
3. Platform skills and OUDS Doctor read this file; they never keep their own component list.

## Sources

- [Ouds-links.md](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/skills/ouds-context/Ouds-links.md) · [Ouds-versions.yaml](https://github.com/Orange-OpenSource/ouds-documentation/blob/main/skills/ouds-context/Ouds-versions.yaml)
- [ouds-documentation/components](https://github.com/Orange-OpenSource/ouds-documentation/tree/main/components)

## Changelog

- 0.4.1 — 2026-11-28 — Links `ouds-mapping.yaml` instead of `Component-mapping.md`.
- 0.4.0 — 2026-11-28 — Status and per-platform availability removed (only in `Ouds-versions.yaml`); `Ouds-links.md` now in the same folder.
- 0.3.0 — 2026-11-28 — Category vs folder mismatches widened; note on `Ouds-versions.yaml`; moved to `ouds-context`.
- 0.2.0 — 2026-11-18 — Rebuilt from `Ouds-links.md` v2.0.0: categories, families, md documentation.
- 0.1.0 — 2026-11-18 — First draft.
