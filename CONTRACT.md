# Noir theme component

## Purpose and facilities
One noir look in Design Tokens Format Module 2025.10, with shared roles and platform mappings.

Facilities: `theme` (Shared colour, type, spacing and font tokens).

## User inputs
`primaryColour` optionally replaces the action colour; use `hex rrggbb`, `none` or omit it.

- `primaryColour` (string, label; optional; default `none`)

## Artefacts and dependencies
`component.json` maps every `implementation/` source into `components/theme-noir/`:

- `implementation/android/src/main/java/com/clodhub/theme/ThemeColour.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemeColour.kt`
- `implementation/android/src/main/java/com/clodhub/theme/ThemeCompose.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemeCompose.kt`
- `implementation/android/src/main/java/com/clodhub/theme/ThemeInstalled.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemeInstalled.kt`
- `implementation/android/src/main/java/com/clodhub/theme/ThemeLinear.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemeLinear.kt`
- `implementation/android/src/main/java/com/clodhub/theme/ThemePalette.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemePalette.kt`
- `implementation/android/src/main/java/com/clodhub/theme/ThemeTokens.kt` -> `components/theme-noir/android/src/main/java/com/clodhub/theme/ThemeTokens.kt`
- `implementation/apple/Sources/ThemeColour.swift` -> `components/theme-noir/apple/Sources/ThemeColour.swift`
- `implementation/apple/Sources/ThemeInstalled.swift` -> `components/theme-noir/apple/Sources/ThemeInstalled.swift`
- `implementation/apple/Sources/ThemeLinear.swift` -> `components/theme-noir/apple/Sources/ThemeLinear.swift`
- `implementation/apple/Sources/ThemeSwiftUI.swift` -> `components/theme-noir/apple/Sources/ThemeSwiftUI.swift`
- `implementation/apple/Sources/ThemeTokens.swift` -> `components/theme-noir/apple/Sources/ThemeTokens.swift`
- `implementation/fonts/inter/Inter-Variable.ttf` -> `components/theme-noir/fonts/inter/Inter-Variable.ttf`
- `implementation/fonts/inter/OFL.txt` -> `components/theme-noir/fonts/inter/OFL.txt`
- `implementation/fonts/playfairdisplay/OFL.txt` -> `components/theme-noir/fonts/playfairdisplay/OFL.txt`
- `implementation/fonts/playfairdisplay/PlayfairDisplay-Variable.ttf` -> `components/theme-noir/fonts/playfairdisplay/PlayfairDisplay-Variable.ttf`
- `implementation/server/index.ts` -> `components/theme-noir/server/index.ts`
- `implementation/server/package.json` -> `components/theme-noir/server/package.json`
- `implementation/tokens/theme.tokens.json` -> `components/theme-noir/tokens/theme.tokens.json`
- `implementation/tokens/theme.tokens.schema.json` -> `components/theme-noir/tokens/theme.tokens.schema.json`
- `implementation/web/index.ts` -> `components/theme-noir/web/index.ts`
- `implementation/web/package.json` -> `components/theme-noir/web/package.json`
- `implementation/web/runtime.ts` -> `components/theme-noir/web/runtime.ts`
- `implementation/web/settings.ts` -> `components/theme-noir/web/settings.ts`

Dependencies: none.
`tools.lock.json` pins verification tools: node 26.14, python3 3.12, swiftc 6.4, xcrun 72, kotlinc 2.4, java 26.0. Licence: `Apache-2.0` (`LICENCE`, `NOTICE`).

## Provided interfaces
- `interfaces/theme.json` defines `theme` (com.clodhub/theme) version 2.0.0.

## Required interfaces
None.

## Integration
Connect the theme port. Import tokens and rendering helpers from the declared module; hosts receive font records and shell appearance. Animation is a separate component.

## Visual definition and connected examples
`visual/definition.json` maps its ports to the provided and required interfaces. `visual/examples/connected.json` connects the component to an illustrative application consumer. Both image formats and a text description are retained under `visual/output/`.

## Infrastructure
Local values and packaged fonts; no account or service.

## Verification
Package checks cover resolution, mutation isolation, settings, contrast, rendering and font bytes. Independent class checks execute portable, Swift and Kotlin values.

- `node --test tests/web.test.ts` (web, required-local; tools: node 26.14)

## Scenarios and presentation
Replace this provider with another theme-class 2.0.0 provider without changing application code.

## Updates and removal
Files-only updates; no persistent data.
