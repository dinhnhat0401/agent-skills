# SwiftUI State Management Reference

## Property Wrapper Selection Guide

| Wrapper | Use When | Notes |
|---------|----------|-------|
| `@State` | Internal view state that triggers updates | Must be `private` |
| `@Binding` | Child view needs to modify parent's state | Don't use for read-only |
| `@Bindable` | iOS 17+: injected `@Observable` object needing bindings | For injected observables |
| `let` | Read-only value passed from parent | Simplest option |

**Legacy (Pre-iOS 17):**
| `@StateObject` | View owns an `ObservableObject` instance | Use `@State` with `@Observable` instead |
| `@ObservedObject` | View receives an `ObservableObject` from outside | Never create inline |

## @Observable (iOS 17+ - Preferred)

```swift
@Observable
@MainActor
final class DataModel {
    var name = "Some Name"
    var count = 0
}

struct MyView: View {
    @State private var model = DataModel()  // Use @State, not @StateObject
    var body: some View {
        TextField("Name", text: $model.name)
    }
}
```

**Critical**: When a view *owns* an `@Observable` object, always use `@State` — not `let`. Without `@State`, SwiftUI may recreate the instance on parent redraws.

### Property Wrappers Inside @Observable

`@Observable` conflicts with other property wrappers. Always add `@ObservationIgnored`:

```swift
@Observable @MainActor
final class SettingsModel {
    @ObservationIgnored @AppStorage("username") var username = ""
    var isLoading = false  // Regular properties work fine
}
```

## @Bindable (iOS 17+)

Use when receiving `@Observable` from outside and needing bindings:

```swift
struct EditUserView: View {
    @Bindable var user: UserModel  // Received, needs bindings
    var body: some View { TextField("Name", text: $user.name) }
}
```

## Don't Pass Values as @State

**Never declare passed values as `@State`** — they only accept an initial value and ignore subsequent updates.

```swift
// WRONG - ignores parent updates
struct ChildView: View { @State var item: Item }

// CORRECT
struct ChildView: View { let item: Item }
```

## Decision Flowchart

```
Is this value owned by this view?
├─ YES → @State private var (use @Observable class, or value type)
└─ NO (passed from parent):
    ├─ Needs to MODIFY it? → @Binding var
    ├─ Needs BINDINGS to properties? → @Bindable var (@Observable)
    ├─ Reacts to changes? → var + .onChange()
    └─ Read-only display → let
```

## Environment

### @Observable with @Environment (iOS 17+ - Preferred)

```swift
@Observable @MainActor
final class AppState { var isLoggedIn = false }

// Inject: .environment(AppState())
// Access: @Environment(AppState.self) private var appState
```

### Custom Values with @Entry

```swift
extension EnvironmentValues {
    @Entry var accentTheme: Theme = .default
}
```

## Avoid Nested ObservableObject

`ObservableObject` can't track nested object changes. `@Observable` fully supports nesting.

## Key Principles

1. **Always prefer `@Observable` over `ObservableObject`** for new code
2. Mark `@Observable` classes with `@MainActor`
3. **Always mark `@State` as `private`**
4. **Never declare passed values as `@State` or `@StateObject`**
5. **Always add `@ObservationIgnored` to property wrappers** inside `@Observable` classes
