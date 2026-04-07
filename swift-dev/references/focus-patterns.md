# SwiftUI Focus Patterns Reference

## @FocusState

Always mark `@FocusState` as `private`. Use `Bool` for single field, optional `Hashable` enum for multiple.

```swift
enum Field: Hashable { case name, email, password }
@FocusState private var focusedField: Field?

TextField("Name", text: $name).focused($focusedField, equals: .name)
TextField("Email", text: $email).focused($focusedField, equals: .email)
```

## Making Views Focusable

`TextField`/`SecureField` are implicitly focusable. Custom views need `.focusable()`. Use `.focusable(interactions: .activate)` (iOS 17+) for button-like views.

## Default Focus (iOS 17+)

Prefer `.defaultFocus` over setting `@FocusState` in `onAppear`:

```swift
.defaultFocus($focusedField, .email)
```

## Focused Values for Commands

Use `@Entry` to declare, `.focusedValue` to publish, `@FocusedValue`/`@FocusedBinding` to consume.

## Common Pitfalls

- **Redundant writes revoke focus**: Don't add `.onTapGesture { isFocused = true }` on `.focusable()` + `.focused()` views — it causes double evaluation.
- **Ambiguous bindings**: Never bind the same enum case to multiple views.
- **Missing `.focusable()`**: Custom non-text views won't receive focus without it.
- **`.onAppear` timing**: Use `.defaultFocus` (iOS 17+) for reliable initial focus.
