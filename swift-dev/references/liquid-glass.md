# SwiftUI Liquid Glass Reference (iOS 26+)

**Only adopt Liquid Glass when explicitly requested.** Always provide fallbacks with `#available(iOS 26, *)`.

## Core API

```swift
.glassEffect(.regular, in: .rect(cornerRadius: 16))
.glassEffect(.prominent)
.glassEffect(.regular.tint(.blue).interactive())
```

## GlassEffectContainer

Glass cannot sample other glass. Wrap grouped elements:

```swift
GlassEffectContainer(spacing: 16) {
    HStack(spacing: 16) {
        Button("One") { }.glassEffect()
        Button("Two") { }.glassEffect()
    }
}
```

## Glass Button Styles

```swift
Button("Action") { }.buttonStyle(.glass)
Button("Primary") { }.buttonStyle(.glassProminent)
```

## Morphing Transitions

Use `glassEffectID` with `@Namespace` for smooth transitions between glass elements.

## Modifier Order

Apply `glassEffect` **after** layout and visual modifiers (font, color, padding, then glass).

## Fallback

```swift
if #available(iOS 26, *) {
    content.glassEffect()
} else {
    content.background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: 16))
}
```

## Best Practices

- Use `GlassEffectContainer` for grouped glass elements
- Use `.interactive()` only on tappable elements
- Match container spacing with layout spacing
- Remove custom `presentationBackground(_:)` on sheets for default glass material
- Don't apply glass to every element — use sparingly
