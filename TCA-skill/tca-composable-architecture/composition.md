# Feature Composition

Patterns for composing large features from smaller, independently testable features.

## Embed a child feature in a parent

`Scope(state:action:)`

Use `Scope` to transform a child reducer to operate on a parent's domain.

```swift
// Child feature
@Reducer
struct AddToCartFeature {
    @ObservableState
    struct State: Equatable {
        var quantity = 0
    }

    enum Action {
        case incrementTapped
        case decrementTapped
    }

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .incrementTapped:
                state.quantity += 1
                return .none
            case .decrementTapped:
                state.quantity = max(0, state.quantity - 1)
                return .none
            }
        }
    }
}

// Parent feature embedding child
@Reducer
struct ProductFeature {
    @ObservableState
    struct State: Equatable {
        var product: Product
        var addToCart = AddToCartFeature.State()
    }

    enum Action {
        case addToCart(AddToCartFeature.Action)
        case buyNowTapped
    }

    var body: some ReducerOf<Self> {
        Scope(state: \.addToCart, action: \.addToCart) {
            AddToCartFeature()
        }
        Reduce { state, action in
            switch action {
            case .addToCart(.incrementTapped):
                // Parent can intercept child actions
                return .none
            case .addToCart:
                return .none
            case .buyNowTapped:
                return .none
            }
        }
    }
}
```

## Scope a store for child views

`store.scope(state:action:)`

Views scope stores down to child domains using `store.scope`.

```swift
struct ProductView: View {
    let store: StoreOf<ProductFeature>

    var body: some View {
        VStack {
            Text(store.product.name)
            AddToCartView(
                store: store.scope(state: \.addToCart, action: \.addToCart)
            )
        }
    }
}
```

## Handle optional child state

`.ifLet(\.$state, action:)`

Use `ifLet` when child state is optional, common for navigation and modals.

```swift
@Reducer
struct ParentFeature {
    @ObservableState
    struct State: Equatable {
        @Presents var detail: DetailFeature.State?
    }

    enum Action {
        case detail(PresentationAction<DetailFeature.Action>)
        case showDetailTapped
    }

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .showDetailTapped:
                state.detail = DetailFeature.State()
                return .none
            case .detail:
                return .none
            }
        }
        .ifLet(\.$detail, action: \.detail) {
            DetailFeature()
        }
    }
}
```

The `@Presents` wrapper and `\.$detail` syntax (note the `$`) enable automatic effect cancellation when state becomes `nil`.

## Handle collections of child features

`.forEach(\.items, action:)`

Use `forEach` for lists where each row has independent behavior.

```swift
@Reducer
struct TodoListFeature {
    @ObservableState
    struct State: Equatable {
        var todos: IdentifiedArrayOf<TodoFeature.State> = []
    }

    enum Action {
        case todos(IdentifiedActionOf<TodoFeature>)
        case addTodoTapped
    }

    @Dependency(\.uuid) var uuid

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .addTodoTapped:
                state.todos.append(TodoFeature.State(id: uuid()))
                return .none
            case let .todos(.element(id, .checkboxTapped)):
                // React to specific child action
                return .none
            case .todos:
                return .none
            }
        }
        .forEach(\.todos, action: \.todos) {
            TodoFeature()
        }
    }
}
```

`IdentifiedArrayOf<T>` from `swift-identified-collections` provides O(1) lookup by ID.

## Render a list of child stores

`ForEach` with `store.scope`

Use standard SwiftUI `ForEach` with `store.scope` for collections.

```swift
struct TodosView: View {
    let store: StoreOf<TodosFeature>

    var body: some View {
        List {
            ForEach(store.scope(state: \.todos, action: \.todos)) { todoStore in
                TodoRowView(store: todoStore)
            }
        }
    }
}
```
