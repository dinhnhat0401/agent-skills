# SwiftUI Animation Basics

## Implicit Animations

Use `.animation(_:value:)` — never the deprecated `.animation(_:)` without value.

```swift
Rectangle()
    .frame(width: isExpanded ? 200 : 100, height: 50)
    .animation(.spring, value: isExpanded)
```

## Explicit Animations

Use `withAnimation` for event-driven state changes.

```swift
Button("Toggle") {
    withAnimation(.spring) { isExpanded.toggle() }
}
```

## Animation Placement

Place animation modifiers **after** the properties they should animate.

## Selective Animation

```swift
// iOS 17+ scoped animation
Rectangle()
    .foregroundStyle(isExpanded ? .blue : .red)  // Not animated
    .animation(.spring) {
        $0.frame(width: isExpanded ? 200 : 100, height: 50)  // Animated
    }
```

## Performance

- **Prefer transforms** (`scaleEffect`, `offset`, `rotationEffect`) over layout changes (`frame`, `padding`) — GPU accelerated.
- **Scope animations narrowly** to affected subviews.
- **Gate threshold-based updates** — don't animate every scroll pixel.

## Disabling Animations

```swift
.transaction { $0.animation = nil }
```

## Timing Curves

| Curve | Use Case |
|-------|----------|
| `.spring` | Interactive elements, most UI |
| `.easeInOut` | Appearance changes |
| `.bouncy` | Playful feedback (iOS 17+) |
| `.linear` | Progress indicators only |
