# SwiftUI List Patterns Reference

## ForEach Identity and Stability

**Always provide stable identity for `ForEach`.** Never use `.indices` for dynamic content.

```swift
// Good - stable identity via Identifiable
ForEach(users) { user in UserRow(user: user) }

// Wrong - indices create static content, can crash on removal
ForEach(users.indices, id: \.self) { index in UserRow(user: users[index]) }
```

**Critical**: Ensure **constant number of views per element** in `ForEach`. Avoid inline filtering and `AnyView` in list rows.

**Identifiable ID must be truly unique** — non-unique IDs cause duplicate rendering or missing views.

## List with Custom Styling

```swift
List(items) { item in
    ItemRow(item: item)
        .listRowInsets(EdgeInsets(top: 8, leading: 16, bottom: 8, trailing: 16))
        .listRowSeparator(.hidden)
}
.listStyle(.plain)
.scrollContentBackground(.hidden)
.background(Color.customBackground)
```

## Empty States with ContentUnavailableView (iOS 17+)

```swift
.overlay {
    if searchResults.isEmpty, !searchText.isEmpty {
        ContentUnavailableView.search(text: searchText)
    }
}
```

## Table (iOS 16+)

Multi-column data container with sortable, selectable columns. On compact size classes, only the first column shows — customize it with combined info.

```swift
Table(people, sortOrder: $sortOrder) {
    TableColumn("Given Name", value: \.givenName)
    TableColumn("Family Name", value: \.familyName)
}
.onChange(of: sortOrder) { _, newOrder in people.sort(using: newOrder) }
```
