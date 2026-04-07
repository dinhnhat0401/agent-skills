# Latest SwiftUI APIs Reference

> Based on a comparison of Apple's documentation using the Sosumi MCP, we found the latest recommended APIs to use.

## Always Use (iOS 15+)

### Compact Replacements

- **`navigationTitle(_:)`** instead of `navigationBarTitle(_:)`
- **`toolbar { ToolbarItem(...) }`** instead of `navigationBarItems(...)`
- **`toolbarVisibility(.hidden, for: .navigationBar)`** instead of `navigationBarHidden(_:)`
- **`statusBarHidden(_:)`** instead of `statusBar(hidden:)`
- **`ignoresSafeArea(_:edges:)`** instead of `edgesIgnoringSafeArea(_:)`
- **`preferredColorScheme(_:)`** instead of `colorScheme(_:)`
- **`foregroundStyle(_:)`** instead of `foregroundColor(_:)`
- **`clipShape(.rect(cornerRadius:))`** instead of `cornerRadius()`
- **`textInputAutocapitalization(_:)`** instead of `autocapitalization(_:)` (`.never` replaces `.none`)
- **`animation(_:value:)`** instead of `animation(_:)` (adds required `value:` parameter)

### Presentation

- **Always use `.confirmationDialog(_:isPresented:actions:message:)`** instead of `actionSheet(...)`.
- **Always use `.alert(_:isPresented:actions:message:)`** instead of `alert(isPresented:content:)`.

### Text Input

**Always use `onSubmit(of:_:)` and `focused(_:equals:)` instead of `TextField` `onEditingChanged`/`onCommit` callbacks.**

### Accessibility

**Always use dedicated accessibility modifiers** (`.accessibilityLabel()`, `.accessibilityValue()`, etc.) instead of generic `.accessibility(...)` variants.

### Custom Environment / Container Values

**Always use the `@Entry` macro instead of manual `EnvironmentKey` conformance.**

```swift
extension EnvironmentValues {
    @Entry var myCustomValue: String = "Default value"
}
```

### Styling

**Always use `Button` instead of `onTapGesture()` unless you need tap location or count.**

## When Targeting iOS 16+

- **`NavigationStack`/`NavigationSplitView`** instead of `NavigationView`. Value-based `NavigationLink(value:)` with `.navigationDestination(for:)`.
- **`tint(_:)`** instead of `accentColor(_:)`
- **`autocorrectionDisabled(_:)`** instead of `disableAutocorrection(_:)`
- **`PasteButton`** for user-initiated paste UI to avoid paste prompts.

## When Targeting iOS 17+

- **Prefer `@Observable` over `ObservableObject` for new code.** Use `@State` instead of `@StateObject`; `@Bindable` instead of `@ObservedObject`.
- **`onChange(of:) { }` or `onChange(of:) { old, new in }`** instead of deprecated single-parameter `onChange(of:perform:)`.
- **`sensoryFeedback(_:trigger:)`** instead of `UIImpactFeedbackGenerator`/`UISelectionFeedbackGenerator`/`UINotificationFeedbackGenerator`.
- **`MagnifyGesture`** instead of `MagnificationGesture`
- **`RotateGesture`** instead of `RotationGesture`
- **`containerRelativeFrame()`** or **`visualEffect()`** as alternatives to `GeometryReader` for sizing/position effects.
- **`onGeometryChange(for:of:action:)`** to react to geometry changes without `GeometryReader`.
- **`.coordinateSpace(.named("scroll"))`** instead of `.coordinateSpace(name: "scroll")`.

## When Targeting iOS 18+

- **`Tab` API** instead of `tabItem(_:)`.
- **`@Previewable`** for dynamic properties in previews.

## When Targeting iOS 26+

- **`@Animatable` macro** instead of manual `animatableData` declarations.
- **`scrollEdgeEffectStyle(_:for:)`** for scroll edge behavior.
- **`backgroundExtensionEffect()`** for edge-extending blurred backgrounds.
- **`tabBarMinimizeBehavior(_:)`** to control tab bar minimization.
- **`tabViewBottomAccessory`** for persistent controls above tab bar.
- **`Tab(role: .search)`** for dedicated search tab.
- **`ToolbarSpacer`** for toolbar item grouping.
- **`WebView`** for displaying web content (requires `import WebKit`).
- **`controlSize(.extraLarge)`** for prominent action buttons.
- **Liquid Glass APIs** — see `liquid-glass.md`.

## Quick Lookup Table

| Deprecated | Recommended | Since |
|-----------|-------------|-------|
| `navigationBarTitle(_:)` | `navigationTitle(_:)` | iOS 15+ |
| `navigationBarItems(...)` | `toolbar { ToolbarItem(...) }` | iOS 15+ |
| `navigationBarHidden(_:)` | `toolbarVisibility(.hidden, for: .navigationBar)` | iOS 15+ |
| `foregroundColor(_:)` | `foregroundStyle(_:)` | iOS 15+ |
| `cornerRadius(_:)` | `clipShape(.rect(cornerRadius:))` | iOS 15+ |
| `actionSheet(...)` | `confirmationDialog(...)` | iOS 15+ |
| `animation(_:)` (no value) | `animation(_:value:)` | Back-deploys |
| Manual `EnvironmentKey` | `@Entry` macro | Back-deploys (Xcode 16+) |
| `NavigationView` | `NavigationStack` / `NavigationSplitView` | iOS 16+ |
| `accentColor(_:)` | `tint(_:)` | iOS 16+ |
| `onChange(of:perform:)` | `onChange(of:) { }` | iOS 17+ |
| `UIImpactFeedbackGenerator` | `sensoryFeedback(_:trigger:)` | iOS 17+ |
| `ObservableObject` | `@Observable` | iOS 17+ |
| `tabItem(_:)` | `Tab` API | iOS 18+ |
| Manual `animatableData` | `@Animatable` macro | iOS 26+ |

## Using ObservableObject

If using `ObservableObject` is absolutely required (e.g. Combine debouncer), always add `import Combine`. This was previously provided through SwiftUI but is no longer the case.
