---
name: ouds-ios-components-layouts
description: Usage and code examples for OUDS iOS Layouts components — OUDSColoredSurface (color-mode tokens container) and OUDSHorizontalDivider / OUDSVerticalDivider. Load the ouds-ios-framework-usage skill first for imports, themes and token namespaces.
license: MIT
---

# OUDS Layouts components

> **OUDS core:** this skill gives the iOS API only. When to use a component and its design options are in its OUDS Hub documentation (`hub.md` in `ouds-components.yaml`); whether it is available on iOS and its status, in `ouds-components.yaml`; accessibility principles in `ouds-a11y.md`. Where to read these core files: the "OUDS core — read first" block of `ouds-ios-framework-usage`.


> Prerequisite: load `ouds-ios-framework-usage` first for imports, themes and token namespaces.

## Colored Surface

```swift
OUDSColoredSurface(color: theme.colorModes.onStatusPositiveEmphasized) {
    // child views
}
```

---

## Divider

```swift
OUDSHorizontalDivider(color: .brandPrimary)
OUDSVerticalDivider(color: .brandPrimary)
```
