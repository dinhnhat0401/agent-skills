# SwiftUI Transitions

## Property Animations vs Transitions

- **Property animations**: Interpolate values on views that persist.
- **Transitions**: Animate views being inserted or removed.

## Critical: Transitions Require Animation Context

Animation must be **outside** the conditional — inside won't work on removal.

```swift
// GOOD
VStack {
    if showDetail {
        DetailView().transition(.slide)
    }
}
.animation(.spring, value: showDetail)

// BAD - animation removed with the view
if showDetail {
    DetailView()
        .transition(.slide)
        .animation(.spring, value: showDetail)  // Won't work on removal!
}
```

## Built-in Transitions

`.opacity`, `.scale`, `.slide`, `.move(edge:)`, `.offset(x:y:)`

## Asymmetric Transitions

```swift
.transition(.asymmetric(
    insertion: .scale.combined(with: .opacity),
    removal: .move(edge: .bottom).combined(with: .opacity)
))
```

## Custom Transitions (iOS 17+)

```swift
struct BlurTransition: Transition {
    var radius: CGFloat
    func body(content: Content, phase: TransitionPhase) -> some View {
        content
            .blur(radius: phase.isIdentity ? 0 : radius)
            .opacity(phase.isIdentity ? 1 : 0)
    }
}
```

## The Animatable Protocol

Implement `animatableData` for custom property interpolation. Use `AnimatablePair` for multiple properties. iOS 26+: prefer `@Animatable` macro.
