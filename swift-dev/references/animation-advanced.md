# SwiftUI Advanced Animations

## Transactions

`withAnimation` is shorthand for `withTransaction`. Implicit animations override explicit (later in view tree wins).

## Phase Animations (iOS 17+)

Cycle through discrete phases. Prefer enum phases for clarity.

```swift
.phaseAnimator(BouncePhase.allCases, trigger: trigger) { content, phase in
    content.scaleEffect(phase.scale)
}
```

## Keyframe Animations (iOS 17+)

Precise timing with parallel tracks.

```swift
.keyframeAnimator(initialValue: AnimValues(), trigger: trigger) { content, value in
    content.scaleEffect(value.scale).offset(y: value.offset)
} keyframes: { _ in
    KeyframeTrack(\.scale) {
        SpringKeyframe(1.2, duration: 0.15)
        SpringKeyframe(1.0, duration: 0.15)
    }
    KeyframeTrack(\.offset) {
        LinearKeyframe(-20, duration: 0.15)
        LinearKeyframe(0, duration: 0.25)
    }
}
```

## Completion Handlers (iOS 17+)

```swift
withAnimation(.spring) { isExpanded.toggle() } completion: { showNextStep = true }
```

## @Animatable Macro (iOS 26+)

Auto-synthesizes `animatableData`. Use `@AnimatableIgnored` for non-animatable properties.

```swift
@Animatable
struct Wedge: Shape {
    var startAngle: Angle
    var endAngle: Angle
    @AnimatableIgnored var drawClockwise: Bool
    func path(in rect: CGRect) -> Path { /* ... */ }
}
```
