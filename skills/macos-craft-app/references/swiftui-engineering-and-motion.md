# macOS SwiftUI + AppKit Engineering & Motion Reference

Deep production architecture distilled from `walidboulanouar/freefall` (`app/Sources/FreefallApp` + `FreefallClient`).

---

## 1. Accessory (`LSUIElement`) App Edit Menu Fix

A menu-bar-only macOS app (`LSUIElement = true`) hides the system menu bar — which silently breaks `Cmd+C`, `Cmd+V`, `Cmd+X`, `Cmd+A`, and `Cmd+Z` inside SwiftUI `TextField` / `SecureField` unless you register a hidden `Edit` `NSMenu` in `AppDelegate`:

```swift
func installMenu() {
    let main = NSMenu()
    let appItem = NSMenuItem()
    let appMenu = NSMenu()
    appMenu.addItem(withTitle: "Quit", action: #selector(NSApplication.terminate(_:)), keyEquivalent: "q")
    appItem.submenu = appMenu
    main.addItem(appItem)

    let editItem = NSMenuItem()
    let edit = NSMenu(title: "Edit")
    edit.addItem(withTitle: "Undo",       action: Selector(("undo:")),      keyEquivalent: "z")
    edit.addItem(withTitle: "Redo",       action: Selector(("redo:")),      keyEquivalent: "Z")
    edit.addItem(.separator())
    edit.addItem(withTitle: "Cut",        action: #selector(NSText.cut(_:)),        keyEquivalent: "x")
    edit.addItem(withTitle: "Copy",       action: #selector(NSText.copy(_:)),       keyEquivalent: "c")
    edit.addItem(withTitle: "Paste",      action: #selector(NSText.paste(_:)),      keyEquivalent: "v")
    edit.addItem(withTitle: "Select All", action: #selector(NSText.selectAll(_:)),  keyEquivalent: "a")
    editItem.submenu = edit
    main.addItem(editItem)
    NSApp.mainMenu = main
}
```

---

## 2. Click-Through Floating HUD / Overlay `NSPanel`

For screen-wide overlays, floating pills, or spotlight-style command launchers that must appear across Spaces and full-screen apps without stealing active app focus:

```swift
final class FloatingOverlayPanel: NSPanel {
    init(screen: NSScreen) {
        super.init(
            contentRect: screen.frame,
            styleMask: [.borderless, .nonactivatingPanel],
            backing: .buffered,
            defer: false
        )
        isOpaque = false
        backgroundColor = .clear
        hasShadow = false
        level = .statusBar // or .floating for command palettes
        isReleasedWhenClosed = false
        hidesOnDeactivate = false
        becomesKeyOnlyIfNeeded = true
        collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]
        sharingType = .none // Exclude overlay from ScreenCaptureKit / screenshots
        setFrame(screen.frame, display: false)
    }

    override var canBecomeKey: Bool { true }   // Allow Esc / confirmation pill keystrokes
    override var canBecomeMain: Bool { false } // Never steal main window status
}
```

### Selective Click-Through Pattern (`OwnWindows`)
- Keep `panel.ignoresMouseEvents = true` by default so the user clicks right through the overlay.
- Report interactive pill rects up via a SwiftUI `PreferenceKey` (`PillFrameKey`), convert to global Quartz screen coordinates, and toggle `ignoresMouseEvents = false` only while the pointer hovers inside those rects (or while a modal confirmation pill is active).

---

## 3. Physics-Calibrated Motion & Distance-Scaled Glide

Use Freefall's 4-tier spring vocabulary (`snappy`, `buddy`, `soft`, `pop`) plus distance-proportional flight timing for floating elements moving across displays:

```swift
// Distance-scaled duration: never too frantic on short hops, never sluggish across 5K displays
public static func flightDuration(_ distance: CGFloat, speedFactor: Double = 1.0) -> Double {
    min(max(Double(distance) / 900.0, 0.55), 1.2) / speedFactor
}

// Arc lift for organic parabolic cursor/buddy glides
public static func arcLift(_ distance: CGFloat) -> CGFloat {
    min(distance * 0.22, 110)
}
```

---

## 4. Headless Visual Regression & Pure-SwiftPM Architecture

### Recommended Repository Layout (Zero Xcode `.xcodeproj` Merge Conflicts)
```text
app/
├── Package.swift                  # Pure SwiftPM manifest (macOS 14+)
├── Resources/
│   ├── AppIcon.icns
│   ├── Info.plist                 # LSUIElement = true for menu-bar apps
│   └── App.entitlements
├── Sources/
│   ├── AppCore/                   # Pure Foundation models & state reducers (100% unit-testable)
│   ├── AppClient/                 # AppKit/CoreAudio/Windowing/Theme.swift/FloatingPanel
│   └── AppMain/                   # SwiftUI views: PopoverView, SettingsView, OnboardingView, main.swift
└── Tests/
    └── AppTests/                  # ContrastTests (WCAG AA), PopoverLayoutTests, StateTests
```

### Automated Screenshot Mode (`--shot` & `ImageRenderer`)
Add a hidden CLI launch flag to `main.swift` so you (and AI agents) can render every screen in both Light and Dark modes with deterministic fixture data — no live backend, mic, or permissions needed:
- `MyApp --shot popover|onboarding|settings --theme light|dark` → opens deterministic fixture window for instant visual QA.
- `MyApp --render-onboarding ./out` → uses SwiftUI `ImageRenderer` to dump PNGs of every onboarding step headlessly in CI.
- **Automated WCAG AA Contrast Test**: Compute relative luminance from every `Theme.Palette` / `OB.Pair` hex value in `XCTest` and assert `contrastRatio >= 4.5` in both Light and Dark appearances.
