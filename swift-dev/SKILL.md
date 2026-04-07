## Project Overview

<!-- Brief description of your app -->

iOS app built with SwiftUI, targeting iOS 17+. Swift 5.9+.

## Architecture

- **Pattern**: MVVM with @Observable ViewModels
- **Navigation**: Centralized NavigationState with NavigationStack
- **Networking**: async/await with actors for caching
- **Data**: SwiftData / CoreData (specify which)

## Code Style

### Swift Conventions

- Use `async let` for parallel independent operations
- Prefer `TaskGroup` for dynamic concurrency
- Use actors for shared mutable state, not locks
- Mark UI code with `@MainActor`
- Always `[weak self]` in escaping closures
- Use `nonisolated` for sync properties on actors

### SwiftUI Patterns

- Use `@Observable` (not ObservableObject) for ViewModels
- Keep `@State` local to views that need it
- Use `.task { }` for async work (auto-cancels)
- Prefer `LazyVStack`/`LazyHStack` in ScrollViews
- Use stable IDs in `ForEach` (never array indices)
- Extract subviews to limit re-render scope

### Naming

- Views: `StockDetailView`, `PriceChartView`
- ViewModels: `StockDetailViewModel`
- Services: `StockService`, `NetworkClient`
- Use descriptive names, avoid abbreviations except common ones (id, url, api)

## Project Structure

```
App/
├── Features/
│   ├── Stocks/
│   │   ├── StockListView.swift
│   │   ├── StockDetailView.swift
│   │   └── StockViewModel.swift
│   └── Portfolio/
├── Core/
│   ├── Network/
│   ├── Models/
│   └── Services/
├── UI/
│   ├── Components/
│   └── Theme/
└── App.swift
```

## Critical Rules (Always Follow)

### Memory

- `weak` for delegates and closure captures referencing `self`
- Invalidate timers and remove observers in `deinit`
- Capture values not objects when possible: `[itemId = self.itemId]`

### Concurrency

- Never block main thread with sync work
- Use structured concurrency (`async let`, `TaskGroup`)
- Check `Task.checkCancellation()` in long loops
- Ensure `@Sendable` for closures crossing actor boundaries

### SwiftUI Performance

- Don't compute/filter/sort in `body` — use computed properties
- Implement `Equatable` on expensive views, use `.equatable()`
- Use `@Environment` for cross-cutting concerns, not prop drilling
- Model view states as enums: `.idle`, `.loading`, `.loaded(T)`, `.error(Error)`

### UI/UX

- Support Dynamic Type (use semantic fonts, `@ScaledMetric`)
- Provide accessibility labels for all interactive elements
- Respect `reduceMotion` preference
- Use semantic colors (`.primary`, `.secondary`, `.background`)
- Test in both light and dark mode

## Common Patterns

### View State

```swift
enum ViewState {
    case idle, loading, loaded(T), error(Error)
}
```

### Network Request Dedup

```swift
actor NetworkClient {
    private var inFlight: [URL: Task] = [:]

    func fetch(_ url: URL) async throws -> Data {
        if let existing = inFlight[url] { return try await existing.value }
        let task = Task { try await URLSession.shared.data(from: url).0 }
        inFlight[url] = task
        defer { inFlight[url] = nil }
        return try await task.value
    }
}
```

### Spacing System

```swift
enum Spacing {
    static let xs: CGFloat = 8
    static let sm: CGFloat = 12
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
}
```

## Build & Run

```bash
# Build
xcodebuild -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 15'

# Test
xcodebuild test -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 15'

# SwiftLint (if configured)
swiftlint lint --strict
```

## Dependencies

<!-- List key dependencies -->

- None / Swift Package Manager packages listed in Package.swift

## Notes

<!-- Project-specific context -->

- API base URL: configured via environment
- Min deployment: iOS 17.0
- Localization: English only / multi-language


## SwiftUI Review Process

Consult `references/api.md` first for every task to avoid deprecated APIs. Then check relevant topics:

| Topic | Reference |
|-------|-----------|
| Deprecated API lookup | `references/api.md` |
| State management & data flow | `references/data.md` |
| View composition & structure | `references/views.md` |
| Navigation & sheets | `references/navigation.md` |
| Performance optimization | `references/performance.md` |
| Lists and ForEach | `references/list-patterns.md` |
| Layout best practices | `references/layout-best-practices.md` |
| ScrollView patterns | `references/scroll-patterns.md` |
| Focus management | `references/focus-patterns.md` |
| Animation basics | `references/animation-basics.md` |
| Animation transitions | `references/animation-transitions.md` |
| Animation advanced (phase/keyframe) | `references/animation-advanced.md` |
| Accessibility | `references/accessibility.md` |
| Design & HIG | `references/design.md` |
| Image optimization | `references/image-optimization.md` |
| Liquid Glass (iOS 26+) | `references/liquid-glass.md` |
| Swift language & concurrency | `references/swift.md` |
| Code hygiene | `references/hygiene.md` |

If doing a partial review, load only the relevant reference files.

### Correctness Checklist

These are hard rules — violations are always bugs:

- `@State` properties are `private`
- `@Binding` only where a child modifies parent state
- Passed values never declared as `@State` or `@StateObject` (they ignore updates)
- iOS 17+: `@State` with `@Observable`; `@Bindable` for injected observables needing bindings
- `ForEach` uses stable identity (never `.indices` for dynamic content)
- Constant number of views per `ForEach` element
- `.animation(_:value:)` always includes the `value` parameter
- `@FocusState` properties are `private`
- iOS 26+ APIs gated with `#available` and fallback provided

### Core Instructions

- Prefer native SwiftUI APIs over UIKit/AppKit bridging unless bridging is necessary.
- Do not introduce third-party frameworks without asking first.
- Break different types up into different Swift files.
- Use `#available` gating with sensible fallbacks for version-specific APIs.
- Focus on correctness and performance; do not enforce specific architectures.

### Review Output Format

Organize findings by file. For each issue:

1. State the file and relevant line(s).
2. Name the rule being violated.
3. Show a brief before/after code fix.

Skip files with no issues. End with a prioritized summary of the most impactful changes.
