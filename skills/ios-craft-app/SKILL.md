---
name: ios-craft-app
description: >-
  Build calm, editorial-grade native iOS / SwiftUI mobile apps with zero generic UIKit/SwiftUI
  template aesthetics (distilled from AYDesign's iOS portfolio: Savi, DocLive, Reachers, Uhura).
  Covers 3 distinct mobile visual systems (Calm Dual-Mode Utility, Soft Atmospheric AI Companion,
  and OLED Deep-Dark Immersive), floating pill tab bars, thumb-zone ergonomics, conversational
  onboarding, segmented tick-bar progress meters, and native SwiftUI haptics & sheets. Auto-use
  whenever designing or building iOS/iPhone SwiftUI apps, mobile prototypes, or Apple mobile UIs.
  For macOS desktop/menu-bar apps, use macos-craft-app instead.
---

# Native iOS Craft App (SwiftUI)

Design and build high-craft iOS applications that strip visual anxiety out of mobile screens — built around **one primary action per screen**, **thumb-zone ergonomics**, **floating capsule tab bars**, **signature editorial typography accents**, and **native Apple physics, sheets, and haptics**.

## Choose 1 of 3 Proven iOS Visual Archetypes

Pick the archetype that fits the app's emotional job (never mix all three randomly):

| Archetype | Reference | Palette & Mood | Signature Patterns | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **A. Calm Dual-Mode Utility** | *Savi* | True mirrored Light (`#F7F7F8` / `#FFF`) + Dark (`#0E0E10` / `#1A1A1D`), bold pill header card (`#0E0E10` light / `#2563EB` dark), high-energy lime CTA (`#9EE400`) | 40-tick vertical bar completion meter, subtle tinted-border AI Insight micro-cards, floating white/dark pill TabBar, 3D mascot celebration Bottom Sheet | Finance, savings, habit/goal trackers, productivity |
| **B. Soft Atmospheric AI Companion** | *DocLive* | Airy frosted blue-mint atmospheric wash (`#EEF5FB` → `#EAF7EF`), pure white elevated cards, crisp cobalt CTA (`#1565C0`) | **Mixed Sans + Italic Serif display headers** (*"Good to see you again"*, *"Hi, Jimmy"*), luminous AI Orb, **conversational onboarding** with bottom choice chips & voice wave, floating dark-capsule TabBar | Health, wellness, journaling, AI personal assistants |
| **C. OLED Deep-Dark Immersive** | *Reachers / Uhura* | Deep OLED charcoal (`#0B0B0D`), elevated dark surfaces (`#17171A` / `#222226`), **one** signature luminous accent (mint `#D2F3E5` or warm amber `#F5A623`) | Edge-to-edge rounded media cards, translucent floating bottom dock, inline micro-translation bars (`Translated · FR to ENG`) attached under chat bubbles | Social, messaging, audio/video calling, media players |

---

## Core iOS Craft Rules

1. **One Primary Action Per Screen & Thumb-Zone Ergonomics**: Place context/message up top (`safeAreaInset` header) and keep primary actions, quick chips, and navigation firmly within lower-third thumb reach.
2. **Floating Capsule TabBar Over Default Heavy Bars**: Float a detached pill bar (`height: 60pt`, `cornerRadius: 30pt`, `padding(.horizontal, 20)`) above the home indicator with a bold solid capsule highlight on the active tab (showing icon + label only on the active tab, or clean icons on inactive tabs).
3. **Editorial Typography Contrast (Never Flat Default SF Pro Everywhere)**:
   - Use `.font(.system(..., design: .default))` with tight negative tracking (`-0.5` to `-1.2`) and `.monospacedDigit()` on **all balances, timers, dates, and counters**.
   - In warm/companion apps (*Archetype B*), pair `SF Pro` with italic `New York` (`.font(.system(.largeTitle, design: .serif)).italic()`) on 1–2 emotional accent words (*"Hi, *Jimmy*"*, *"Good to *see you again*"*).
4. **Data Visuals With Tactile Personality**:
   - Replace generic `ProgressView` bars with **segmented vertical tick meters** (30–40 thin `2pt × 18pt` rounded vertical capsules filled proportionally with brand color).
   - Keep AI suggestions quiet and actionable: a compact rounded card with a `1pt` soft gradient/accent border, 1–2 lines of concrete guidance, and a single pill button (*"Adjust Plan"*).
5. **Native Bottom Sheets & Celebrations**:
   - Use `.sheet` with `.presentationDetents([.medium, .large])`, `.presentationCornerRadius(28)`, and `.presentationDragIndicator(.visible)` for quick entries (logging an amount, picking severity `01–10`, quick filters) so users never lose home context.
   - Make milestone completions memorable: centered 3D/tactile illustration + concise celebratory title + compact pill stat chips (*"5 days before deadline"*, *"6 Active Weeks"*) + dual bottom pill buttons.

---

## 1. iOS SwiftUI Design Token Foundation (`AppTheme.swift`)

```swift
import SwiftUI

public enum AppTheme {
    // Example: Archetype A (Calm Dual-Mode Utility) — adapt hex pairs for B or C
    public enum Colors {
        public static let canvas        = Color(light: 0xF6F6F8, dark: 0x0C0C0E)
        public static let surface       = Color(light: 0xFFFFFF, dark: 0x18181B)
        public static let surfaceMuted  = Color(light: 0xF0F1F4, dark: 0x222226)
        public static let ink           = Color(light: 0x111215, dark: 0xF5F6F8)
        public static let inkSecondary  = Color(light: 0x646873, dark: 0x9CA1AE)
        public static let hairline      = Color(light: 0x111215, dark: 0xFFFFFF).opacity(0.08)

        public static let accentPrimary = Color(light: 0x9EE400, dark: 0x9EE400) // Lime CTA (dark ink on top!)
        public static let accentBlue    = Color(light: 0x2563EB, dark: 0x3B82F6)
        public static let ok            = Color(light: 0x16A34A, dark: 0x22C55E)
        public static let danger        = Color(light: 0xDC2626, dark: 0xEF4444)
    }

    public enum Radius {
        public static let sheet: CGFloat = 28, card: CGFloat = 20, inner: CGFloat = 14, pill: CGFloat = 999
    }

    public enum Motion {
        public static let tabSnap   = Animation.spring(response: 0.32, dampingFraction: 0.78)
        public static let cardPress = Animation.spring(response: 0.22, dampingFraction: 0.72)
        public static let sheetPop  = Animation.spring(response: 0.42, dampingFraction: 0.84)
    }
}
```

---

## 2. Signature SwiftUI Building Blocks

### A. Floating Capsule TabBar (`matchedGeometryEffect`)
```swift
struct FloatingTabBar<Tab: Hashable & CaseIterable>: View where Tab.AllCases: RandomAccessCollection {
    @Binding var selection: Tab
    let icon: (Tab) -> String
    let label: (Tab) -> String
    @Namespace private var ns

    var body: some View {
        HStack(spacing: 6) {
            ForEach(Tab.allCases, id: \.self) { tab in
                let active = tab == selection
                Button {
                    withAnimation(AppTheme.Motion.tabSnap) { selection = tab }
                } label: {
                    HStack(spacing: 6) {
                        Image(systemName: icon(tab)).font(.system(size: 16, weight: .semibold))
                        if active { Text(label(tab)).font(.system(size: 13, weight: .semibold)) }
                    }
                    .foregroundStyle(active ? .white : AppTheme.Colors.inkSecondary)
                    .padding(.horizontal, active ? 16 : 12)
                    .frame(height: 44)
                    .background {
                        if active {
                            Capsule().fill(AppTheme.Colors.accentBlue)
                                .matchedGeometryEffect(id: "activeTab", in: ns)
                        }
                    }
                }
                .buttonStyle(.plain)
                .sensoryFeedback(.selection, trigger: selection)
            }
        }
        .padding(6)
        .background(Capsule().fill(.ultraThinMaterial).shadow(color: .black.opacity(0.12), radius: 16, y: 8))
        .overlay(Capsule().stroke(AppTheme.Colors.hairline, lineWidth: 0.5))
    }
}
```

### B. 40-Tick Segmented Completion Meter (Savi Pattern)
```swift
struct TickProgressMeter: View {
    let progress: Double // 0.0 ... 1.0
    var ticks: Int = 36
    var activeColor: Color = AppTheme.Colors.accentBlue

    var body: some View {
        let filled = Int((progress.clamped(to: 0...1) * Double(ticks)).rounded())
        HStack(spacing: 3) {
            ForEach(0..<ticks, id: \.self) { i in
                Capsule()
                    .fill(i < filled ? activeColor : AppTheme.Colors.ink.opacity(0.14))
                    .frame(maxWidth: .infinity)
                    .frame(height: 18)
            }
        }
        .accessibilityValue("\(Int(progress * 100)) percent")
    }
}
```

---

## 3. Deep Typography, Haptics, Sheets & Engineering Reference
> Read [references/swiftui-engineering-and-motion.md](./references/swiftui-engineering-and-motion.md) for the complete EN/ZH iOS typography & Dynamic Type ladder, conversational onboarding state machine, native haptics & press-scale button styles, SwiftUI architecture (MV / `@Observable`), OLED Dark Mode contrast rules, and accessibility verification.

## 4. Verification Checklist
- [ ] Every screen has one clear visual hierarchy and keeps primary actions inside the bottom thumb zone.
- [ ] All balances, percentages, timers, and dates use `.monospacedDigit()`.
- [ ] Both Light and Dark modes (or deliberate OLED Dark) maintain crisp contrast and zero harsh pure-white borders.
- [ ] Interactive transitions pair calibrated springs (`tabSnap` / `cardPress`) with native `.sensoryFeedback(...)` and respect `accessibilityReduceMotion`.
- [ ] Quick-add forms use native `.sheet` with `.presentationDetents` + `.presentationCornerRadius(28)` rather than disruptive full-screen push chains.
