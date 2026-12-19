---
name: macos-craft-app
description: >-
  Build native macOS 14+ menu-bar utilities, floating companion HUDs, and SwiftUI/AppKit desktop
  apps with bespoke craft (distilled from Freefall's open-source Swift codebase). Covers dynamic
  light/dark WCAG-AA Theme tokens, FloatingSurface frosted glass with Reduce Transparency support,
  calibrated spring physics, self-sizing popovers, click-through NSPanel overlays, LSUIElement Edit
  menu shortcuts, and headless screenshot regression flags. Auto-use whenever designing or building
  macOS apps, menu-bar tools, SwiftUI desktop UIs, or AppKit floating panels. For iOS/iPhone apps,
  use ios-craft-app instead.
---

# Native macOS Craft App (SwiftUI + AppKit)

Build native macOS 14+ desktop utilities, menu-bar apps, and floating AI companions that feel authentically Apple-crafted — using **strictly centralized SwiftUI `Theme` tokens**, **hardware-faithful AppKit windowing**, **WCAG AA light/dark contrast**, and **zero-bloat Swift Package ergonomics**.

## Core Craft Principles

1. **One Source of Truth (`Theme.swift`)**: Never scatter raw `.gray`, `.blue`, or magic corner radii across views. Centralize `Theme.Palette` (light/dark hex pairs), `Theme.Typography`, `Theme.Radius`, `Theme.Space`, `Theme.Motion`, and `Theme.Accessibility` in a single file.
2. **Real Light/Dark + WCAG AA Contrast**: Define every surface and ink as a paired `(light: UInt32, dark: UInt32)` hex tuple resolved dynamically via `NSColor(name: nil)` checking `.darkAqua`, `.vibrantDark`, and `.accessibilityHighContrastDarkAqua` — making every color pair unit-testable for `>= 4.5:1` WCAG AA contrast.
3. **Accessibility-Honoring Frosted Glass (`FloatingSurface`)**: Floating panels and pills use `.ultraThinMaterial` + a tinted overlay (`materialTint`) + `0.5pt` hairline border + dual-layer shadow (`radius: 9, y: 6` + `radius: 1, y: 1`), and **automatically fall back to solid `Theme.Palette.surface` + `1pt` high-contrast border** when `accessibilityDisplayShouldReduceTransparency` or `IncreaseContrast` is enabled.
4. **Quiet Utility Shell + Tactile Controls**: Keep popovers compact (`360pt` width, `14pt` padding), use sunken-track segmented controls (`.surfaceSunken` track with white elevated `.surface` active segment) and monospaced keycap badges (`Keycap`), and let the popover grow naturally to fit content until screen height runs out.
5. **AppKit Hygiene for Accessory (`LSUIElement`) Apps**: Manually install a hidden `Edit` `NSMenu` so `Cmd+C/V/X/A/Z` work inside text fields even when the app has no visible top menu bar.

---

## 1. Centralized `Theme.swift` Token Architecture

```swift
import AppKit
import SwiftUI

public enum Theme {
    static func dynamic(_ light: UInt32, _ dark: UInt32, la: CGFloat = 1, da: CGFloat = 1) -> Color {
        Color(nsColor: NSColor(name: nil) { app in
            let isDark = app.bestMatch(from: [.darkAqua, .vibrantDark, .accessibilityHighContrastDarkAqua]) != nil
            return isDark ? NSColor(hex: dark, alpha: da) : NSColor(hex: light, alpha: la)
        })
    }

    public enum Palette {
        // Brand & Semantic Accents (adapt hue to your app)
        public static let accent      = dynamic(0xFF6233, 0xFF7246)
        public static let accentSoft  = dynamic(0xFF6233, 0xFF7246, la: 0.12, da: 0.16)
        public static let ok          = dynamic(0x1FA971, 0x38C98B)
        public static let warn        = dynamic(0xF2A600, 0xFFBB2E)
        public static let danger      = dynamic(0xE3365A, 0xFF5577)

        // Tinted Neutral Ink & Surfaces (never raw .black / .gray)
        public static let ink            = dynamic(0x15171C, 0xF3F4F7)
        public static let ink2           = dynamic(0x5A606C, 0xA4A9B5)
        public static let ink3           = dynamic(0x8C919C, 0x6D7380)
        public static let hairline       = dynamic(0x15171C, 0xFFFFFF, la: 0.10, da: 0.09)
        public static let hairlineStrong = dynamic(0x15171C, 0xFFFFFF, la: 0.16, da: 0.16)
        public static let surface        = dynamic(0xFFFFFF, 0x1D1F26)
        public static let surfaceSunken  = dynamic(0xF2F3F5, 0x15171C)
        public static let materialTint   = dynamic(0xFFFFFF, 0x1E2028, la: 0.72, da: 0.78)
    }

    public enum Typography {
        public static let display    = Font.system(size: 26, weight: .semibold)
        public static let title      = Font.system(size: 15, weight: .semibold)
        public static let headline   = Font.system(size: 13, weight: .semibold)
        public static let body       = Font.system(size: 13)
        public static let label      = Font.system(size: 12, weight: .semibold)
        public static let callout    = Font.system(size: 12)
        public static let caption    = Font.system(size: 11, weight: .medium)
        public static let mono       = Font.system(size: 11, design: .monospaced)
        public static let monoStrong = Font.system(size: 11, weight: .semibold, design: .monospaced)
    }

    public enum Radius {
        public static let popover: CGFloat = 14, window: CGFloat = 12, card: CGFloat = 10
        public static let field: CGFloat = 8, button: CGFloat = 7, segment: CGFloat = 7, keycap: CGFloat = 5
    }

    public enum Motion {
        public static var reduce: Bool { NSWorkspace.shared.accessibilityDisplayShouldReduceMotion }
        static func spring(_ r: Double, _ d: Double) -> Animation {
            reduce ? .easeOut(duration: 0.2) : .spring(response: r, dampingFraction: d)
        }
        public static var snappy: Animation { spring(0.28, 0.82) }
        public static var buddy: Animation  { spring(0.42, 0.72) }
        public static var soft: Animation   { spring(0.55, 0.90) }
        public static var pop: Animation    { spring(0.32, 0.60) }
    }

    public enum Accessibility {
        public static var increaseContrast: Bool   { NSWorkspace.shared.accessibilityDisplayShouldIncreaseContrast }
        public static var reduceTransparency: Bool { NSWorkspace.shared.accessibilityDisplayShouldReduceTransparency }
    }
}
```

---

## 2. Signature Native macOS Components

### A. `FloatingSurface` Glass Modifier (Accessibility-Aware)
```swift
public struct FloatingSurface<S: Shape>: ViewModifier {
    let shape: S
    let material: Material
    public func body(content: Content) -> some View {
        let solid = Theme.Accessibility.reduceTransparency || Theme.Accessibility.increaseContrast
        content
            .background {
                if solid { shape.fill(Theme.Palette.surface) }
                else { shape.fill(material).overlay(shape.fill(Theme.Palette.materialTint)) }
            }
            .overlay(
                shape.stroke(
                    Theme.Accessibility.increaseContrast ? Theme.Palette.ink.opacity(0.35) : Theme.Palette.hairline,
                    lineWidth: Theme.Accessibility.increaseContrast ? 1 : 0.5
                )
            )
            .shadow(color: .black.opacity(0.16), radius: 9, y: 6)
            .shadow(color: .black.opacity(0.10), radius: 1, y: 1)
    }
}
```

### B. Self-Sizing Popover with Pinned Controls & Conditional Scroll
Grow naturally to fit small content without wasted space; once content exceeds `maximumHeight`, scroll **only** the activity body while header controls and footer remain pinned:
```swift
ScrollView {
    activityContent
        .onGeometryChange(for: CGFloat.self, of: { $0.size.height }) { activityHeight = $0 }
}
.frame(idealHeight: activityHeight, maxHeight: activityHeight)
.scrollBounceBehavior(.basedOnSize)
```

### C. Sunken-Track Segmented Control & `Keycap` Badge
- Wrap segments in `RoundedRectangle(cornerRadius: 9).fill(Theme.Palette.surfaceSunken).padding(2)`.
- Active segment gets `RoundedRectangle(cornerRadius: Theme.Radius.segment).fill(Theme.Palette.surface).shadow(color: .black.opacity(0.08), radius: 1.5, y: 1)` animated with `Theme.Motion.snappy`.
- Render keyboard shortcuts in `Keycap`: `height: 20`, `cornerRadius: 5`, `Theme.Typography.mono`, `0.5pt` hairline border (lighting up to `1.5pt` brand stroke when pressed).

---

## 3. Deep Windowing, Motion & Engineering Reference
> Read [references/swiftui-engineering-and-motion.md](./references/swiftui-engineering-and-motion.md) for click-through `NSPanel` overlay setup (`collectionBehavior`, `sharingType = .none`, local hit-test regions), `LSUIElement` `installMenu()` Edit shortcuts, pure Swift Package build layout, WCAG AA automated contrast testing, and `--shot` / `ImageRenderer` visual regression rendering.

## 4. Verification Checklist
- [ ] All colors live in `Theme.Palette` with tested Light + Dark hex pairs (`>= 4.5:1` WCAG AA contrast for text).
- [ ] `FloatingSurface` degrades cleanly under macOS Reduce Transparency and Increase Contrast.
- [ ] `Theme.Motion` springs honor `accessibilityDisplayShouldReduceMotion`.
- [ ] Accessory (`LSUIElement`) app installs an `Edit` menu so `Cmd+C/V/X/A/Z` work inside every `TextField`.
- [ ] Floating HUD/overlay panels set `hidesOnDeactivate = false`, `canBecomeMain = false`, and `sharingType = .none` (when capturing screen).
- [ ] Popovers size dynamically to content without empty whitespace and scroll smoothly when constrained.
