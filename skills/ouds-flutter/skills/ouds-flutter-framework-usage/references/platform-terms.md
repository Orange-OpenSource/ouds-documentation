# OUDS Flutter — platform terms

Shared OUDS terms (token, raw / semantic / component token, theme, theme contract, Tokenator, component, theme tuning, local mode override, module, demo app…) and their Flutter names are in `ouds-glossary.md` (OUDS core). This page keeps only what exists in OUDS Flutter alone.

| Term | Definition |
|------|------------|
| **`OudsThemeConfigModel`** | Flutter API for theme tuning: component-specific configuration (e.g. rounded button or text input) |
| **`OudsThemeTweak`** | Flutter API for a local mode override: forces or inverts light / dark for a subtree |
| **`OudsIcon`** | Shared icon configuration class (`package:ouds_core/components/common/ouds_icon.dart`) unifying asset path, `tinted` state, `backgroundColor` and `semanticsLabel` across components (button, link, chips, text inputs, control items), instead of a raw `String` icon path |
| **direct package import** | Convention of importing components by their package path, such as `package:ouds_core/components/button/ouds_button.dart`, instead of a root barrel file |
| **Design System Toolbox** | The Flutter demo app (`app/` package) showcasing themes, tokens and components |
