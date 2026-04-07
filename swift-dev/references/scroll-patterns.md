# SwiftUI ScrollView Patterns Reference

## ScrollViewReader for Programmatic Scrolling

Use `ScrollViewReader` with stable IDs for scroll-to-top/bottom and anchor-based jumps. Always use explicit animations with `scrollTo()`.

```swift
ScrollViewReader { proxy in
    ScrollView {
        LazyVStack {
            ForEach(messages) { message in
                MessageRow(message: message).id(message.id)
            }
            Color.clear.frame(height: 1).id("bottom")
        }
    }
    .onChange(of: messages.count) { _, _ in
        withAnimation { proxy.scrollTo("bottom", anchor: .bottom) }
    }
}
```

## Scroll Position Tracking

Gate frequent scroll position updates by thresholds — don't store raw position as `@State`:

```swift
.onPreferenceChange(ScrollOffsetPreferenceKey.self) { value in
    if value < -100 { startAnimation = true }
    else { startAnimation = false }
}
```

## Scroll Transitions and Effects (iOS 17+)

Use `.visualEffect` for scroll-based visual changes (parallax, opacity):

```swift
ItemCard(item: item)
    .visualEffect { content, geometry in
        let frame = geometry.frame(in: .scrollView)
        return content.opacity(1 + min(0, frame.minY) / 200)
    }
```

## Scroll Target Behavior (iOS 17+)

- `.scrollTargetBehavior(.paging)` for paging
- `.scrollTargetBehavior(.viewAligned)` for snap-to-item
- Always pair with `.scrollTargetLayout()` on the inner stack
