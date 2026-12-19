# iOS SwiftUI Typography, Motion, Haptics & Engineering Reference

Deep technical guide for `ios-craft-app` (distilled from Savi, DocLive, Reachers, and Uhura).

---

## 1. iOS Typography Scale, Serif Accents & Dynamic Type

Never hardcode non-scaling tiny fonts for body text. Support **Dynamic Type** while preserving sharp editorial proportions:

| Role | SwiftUI Font Recipe | Tracking / Features | Weight |
| :--- | :--- | :--- | :--- |
| **Hero Balance / KPI** | `.font(.system(size: 34, weight: .semibold, design: .rounded)).monospacedDigit()` | `-0.8pt` | `.semibold` |
| **Editorial Greeting** *(Archetype B)* | `Text("Hi, ") + Text("Jimmy").font(.system(.largeTitle, design: .serif)).italic()` | Mixed Sans + `New York` italic | `.medium` / `.regular` |
| **Screen Title** | `.font(.system(.title2, design: .default).weight(.semibold))` | `-0.4pt` | `.semibold` |
| **Card Title** | `.font(.system(.headline))` | `-0.2pt` | `.semibold` |
| **Body & Chat** | `.font(.system(.subheadline))` (15pt base) | `lineSpacing(3)` | `.regular` |
| **Metadata / Pills** | `.font(.system(.caption, weight: .medium)).monospacedDigit()` | `+0.1pt` | `.medium` |

### Chinese / Bilingual iOS Tip
On iOS, `SF Pro` automatically pairs with `PingFang SC`, and `.design(.serif)` pairs with `Songti SC` (`STSong`). For Chinese serif accent phrases, bump weight slightly to `.medium` and avoid artificial `.italic()` slant on CJK glyphs (apply `.italic()` only to Latin spans).

---

## 2. Tactile Button Style, Haptics & Conversational Motion

### Tactile Press-Scale Button Style
Every primary pill button and interactive card should respond with immediate physical compression (`0.97` scale) + native light haptic feedback:

```swift
struct TactileButtonStyle: ButtonStyle {
    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? 0.97 : 1.0)
            .opacity(configuration.isPressed ? 0.92 : 1.0)
            .animation(AppTheme.Motion.cardPress, value: configuration.isPressed)
    }
}
```

### Haptic Vocabulary (`iOS 17+ .sensoryFeedback`)
- Tab switch / chip pick / severity grid tap (`01–10`) → `.sensoryFeedback(.selection, trigger: value)`
- Save / add entry / send message → `.sensoryFeedback(.impact(flexibility: .soft, intensity: 0.7), trigger: count)`
- Goal reached / milestone celebration sheet → `.sensoryFeedback(.success, trigger: completed)`
- Validation error / shake → `.sensoryFeedback(.error, trigger: errorCount)`

### Conversational Onboarding Pattern (DocLive)
Replace 8-field forms with a progressive chat thread:
1. Center a softly breathing AI Orb (`scaleEffect` `0.96 ↔ 1.04` over `3.2s` `.easeInOut`, disabled when `accessibilityReduceMotion` is true).
2. Ask one question at a time in a crisp left-aligned bubble.
3. Offer **1-tap pill chips** directly above the keyboard/input bar (`Male`, `Female`, `Other`, `Prefer not to say`) plus a voice waveform button, so users complete onboarding in 15 seconds with one thumb.

---

## 3. OLED Deep-Dark Contrast & Surface Discipline (Archetype C)

When building dark-first iOS apps (social, messaging, audio/video):
- **Avoid pure `#000000` cards on `#000000` backgrounds**: Use `#0B0B0D` canvas → `#161619` primary card → `#222226` secondary pill/input, separated by `0.5pt` `Color.white.opacity(0.08)` hairlines.
- **High-contrast text on vibrant pills**: Never put white text on lime (`#9EE400`), mint (`#D2F3E5`), or amber (`#F5A623`) buttons — always pair vibrant light accents with deep charcoal `#111215` text.
- **Inline AI metadata without clutter**: Attach translated text or AI summaries as a slim, high-contrast footer strip directly inside the chat bubble (`Translated · FR to ENG`) rather than spawning extra bubbles.

---

## 4. Production SwiftUI Architecture (`iOS 17+ @Observable`)

### Recommended Modular Project Structure
```text
Sources/
├── DesignSystem/
│   ├── AppTheme.swift           # Dynamic Color pairs, Radii, Springs, Typography
│   ├── Components/
│   │   ├── FloatingTabBar.swift # Capsule dock with matchedGeometryEffect
│   │   ├── TickProgressMeter.swift
│   │   ├── AiInsightCard.swift  # Tinted-border compact AI action card
│   │   └── TactileButtonStyle.swift
├── Features/
│   ├── Onboarding/              # Conversational flow + choice chips
│   ├── Home/                    # Hero balance/summary card + primary feed
│   ├── Detail/                  # Progress meters, history timeline, charts
│   └── Sheets/                  # Quick-entry & celebration Bottom Sheets
└── State/
    └── AppStore.swift           # @Observable root state + persistence/sync
```

### Engineering Guardrails
1. **Safe Area Mastery**: Attach floating tab bars and bottom action docks via `.safeAreaInset(edge: .bottom)` so `ScrollView` content automatically gets proper bottom scroll inset and never hides behind the floating dock.
2. **Continuous Corners Everywhere**: Always use `RoundedRectangle(cornerRadius: r, style: .continuous)` (Apple's native squircle curvature) instead of circular corners.
3. **Color Hex Helper**:
```swift
extension Color {
    init(light: UInt32, dark: UInt32) {
        self.init(uiColor: UIColor { traits in
            let hex = traits.userInterfaceStyle == .dark ? dark : light
            return UIColor(
                red: CGFloat((hex >> 16) & 0xFF) / 255,
                green: CGFloat((hex >> 8) & 0xFF) / 255,
                blue: CGFloat(hex & 0xFF) / 255,
                alpha: 1
            )
        })
    }
}
```
4. **Reduced Motion & Dynamic Type QA**: Preview every main screen in `#Preview` across `.colorScheme(.light)`, `.colorScheme(.dark)`, and `.dynamicTypeSize(.accessibility2)` before shipping.
