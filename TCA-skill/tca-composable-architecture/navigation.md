# Navigation Patterns

Tree-based and stack-based navigation patterns in TCA.

## Present a sheet or fullscreen modal

`@Presents var child: State?` with `.sheet(item:)`

Model presentation state as optionals. `nil` means dismissed, non-`nil` means presented.

```swift
@Reducer
struct ParentFeature {
    @ObservableState
    struct State: Equatable {
        @Presents var addItem: AddItemFeature.State?
    }

    enum Action {
        case addItem(PresentationAction<AddItemFeature.Action>)
        case addButtonTapped
    }

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .addButtonTapped:
                state.addItem = AddItemFeature.State()
                return .none
            case .addItem(.presented(.delegate(.didSave(let item)))):
                state.items.append(item)
                state.addItem = nil
                return .none
            case .addItem:
                return .none
            }
        }
        .ifLet(\.$addItem, action: \.addItem) {
            AddItemFeature()
        }
    }
}
```

View integration uses `$store.scope` with SwiftUI's presentation modifiers:

```swift
struct ParentView: View {
    @Bindable var store: StoreOf<ParentFeature>

    var body: some View {
        List { /* content */ }
        .sheet(item: $store.scope(state: \.addItem, action: \.addItem)) { store in
            AddItemView(store: store)
        }
    }
}
```

## Build a navigation stack

`StackState<Path.State>` with `NavigationStack`

Use `StackState` and `StackAction` for `NavigationStack` integration.

```swift
@Reducer
struct RootFeature {
    @Reducer
    enum Path {
        case detail(DetailFeature)
        case edit(EditFeature)
        case settings(SettingsFeature)
    }

    @ObservableState
    struct State {
        var path = StackState<Path.State>()
        var items: IdentifiedArrayOf<Item> = []
    }

    enum Action {
        case path(StackAction<Path.State, Path.Action>)
        case itemTapped(Item.ID)
    }

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case let .itemTapped(id):
                guard let item = state.items[id: id] else { return .none }
                state.path.append(.detail(DetailFeature.State(item: item)))
                return .none
            case .path:
                return .none
            }
        }
        .forEach(\.path, action: \.path)
    }
}
```

```swift
struct RootView: View {
    @Bindable var store: StoreOf<RootFeature>

    var body: some View {
        NavigationStack(path: $store.scope(state: \.path, action: \.path)) {
            ListView(store: store)
        } destination: { store in
            switch store.case {
            case .detail(let store): DetailView(store: store)
            case .edit(let store): EditView(store: store)
            case .settings(let store): SettingsView(store: store)
            }
        }
    }
}
```

## Show a testable alert

`AlertState<Action.Alert>`

`AlertState` makes alerts fully testable.

```swift
@ObservableState
struct State: Equatable {
    @Presents var alert: AlertState<Action.Alert>?
}

enum Action {
    case alert(PresentationAction<Alert>)
    case deleteButtonTapped

    @CasePathable
    enum Alert {
        case confirmDelete
    }
}

case .deleteButtonTapped:
    state.alert = AlertState {
        TextState("Delete Item?")
    } actions: {
        ButtonState(role: .destructive, action: .confirmDelete) {
            TextState("Delete")
        }
        ButtonState(role: .cancel) {
            TextState("Cancel")
        }
    } message: {
        TextState("This cannot be undone.")
    }
    return .none
```

```swift
// View
.alert($store.scope(state: \.alert, action: \.alert))
```

## Navigate programmatically and dismiss

`state.child = nil` or `\.dismiss`

Dismiss by setting presentation state to `nil`:

```swift
case .closeButtonTapped:
    state.detail = nil
    return .none
```

For child-initiated dismissal, use the `dismiss` dependency:

```swift
@Dependency(\.dismiss) var dismiss

case .doneButtonTapped:
    return .run { _ in
        await dismiss()
    }
```
