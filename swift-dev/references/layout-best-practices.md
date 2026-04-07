# SwiftUI Layout Best Practices

## Relative Layout Over Constants

Use dynamic layout instead of hard-coded values. Hard-coded values don't adapt to screen sizes, orientations, or dynamic content.

## Context-Agnostic Views

Views should work in any context — full screens, modals, sheets, popovers. Never use `UIScreen.main.bounds`.

## Own Your Container

Custom views should own static containers (HStack, VStack) but not lazy/repeatable ones (LazyVStack, List).

## Layout Performance

- Avoid deep view hierarchies (layout thrash)
- Minimize nested `GeometryReader` — use `containerRelativeFrame()` (iOS 17+) instead
- Gate frequent geometry updates by thresholds

## Full-Width Views

Use `.frame(maxWidth: .infinity, alignment:)` instead of `HStack { Text(...); Spacer() }`.

## Action Handlers

Separate layout from logic — reference methods, don't inline logic in closures.

```swift
Button("Publish", action: publishService.handlePublish)  // Good
```

## Business Logic in Services

Keep business logic in services/models, not views. This makes logic testable without view instantiation.
