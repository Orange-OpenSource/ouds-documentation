# OUDS iOS — platform terms

Shared OUDS terms (token, raw / semantic / component token, theme, theme contract, Tokenator, component, theme tuning, colored surface…) and their iOS names are in `ouds-glossary.md` (OUDS core). This page keeps only what exists in OUDS iOS alone.

| Term | Definition |
|---|---|
| **token provider** | Object within a theme that groups semantic and component tokens together (`theme.borders`, `theme.spaces`…) |
| **tuning** | iOS name of theme tuning: lightweight configuration on a theme (e.g. rounded corners) |
| **view modifier** | SwiftUI modifier that changes the style of a component |
| **`OUDSThemeableView`** | Root view that injects a theme; read it anywhere with `@Environment(\.theme)` |
| **umbrella product** | Swift package product bundling themes and components (`OUDSSwiftUI`, `OUDSSwiftUIOrange`, `OUDSSwiftUIOrangeSosh`, `OUDSSwiftUIWireframe`, `OUDSSwiftUIWhiteLabel`) |
