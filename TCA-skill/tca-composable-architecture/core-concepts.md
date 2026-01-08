# TCA Core Concepts

Foundation patterns for building features with The Composable Architecture.

## Define observable state for a feature

`@ObservableState struct State`

State must be a value type marked with `@ObservableState` for granular view observation. Views only re-render when accessed properties change.

```swift
@Reducer
struct CounterFeature {
    @ObservableState
    struct State: Equatable {
        var count = 0
        var numberFact: String?
        var isLoading = false
    }
}
```

State should conform to `Equatable` for TestStore assertions and `Sendable` for async effects.

## Define actions for all possible events

`enum Action`

Actions enumerate every event: user interactions, effect responses, lifecycle events, and child feature actions.

```swift
enum Action {
    // User interactions - named after the UI event
    case incrementButtonTapped
    case textFieldChanged(String)

    // Effect responses - past tense or describes result
    case numberFactResponse(Result<String, Error>)

    // Lifecycle
    case onAppear

    // Child features
    case counter(CounterFeature.Action)

    // Bindings
    case binding(BindingAction<State>)
}
```

**Naming conventions**: Button taps use `[noun]ButtonTapped`, text changes use `[noun]Changed(Value)`, effect responses use `[noun]Response(Result)`.

## Create a reducer with the @Reducer macro

`@Reducer struct Feature`

The `@Reducer` macro generates `@CasePathable` conformance on Action enums for type-safe case key paths.

```swift
@Reducer
struct NumberFactFeature {
    @ObservableState
    struct State: Equatable {
        var count = 0
        var fact: String?
        var isLoading = false
    }

    enum Action {
        case incrementButtonTapped
        case factButtonTapped
        case factResponse(String)
    }

    @Dependency(\.numberFactClient) var numberFactClient

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .incrementButtonTapped:
                state.count += 1
                return .none

            case .factButtonTapped:
                state.isLoading = true
                return .run { [count = state.count] send in
                    let fact = try await numberFactClient.fetch(count)
                    await send(.factResponse(fact))
                }

            case let .factResponse(fact):
                state.isLoading = false
                state.fact = fact
                return .none
            }
        }
    }
}
```

`ReducerOf<Self>` is a typealias for `Reducer<Self.State, Self.Action>`.

## Create a store at the app entry point

`Store(initialState:reducer:)`

The Store processes actions through reducers and manages state.

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            CounterView(
                store: Store(initialState: CounterFeature.State()) {
                    CounterFeature()
                }
            )
        }
    }
}
```

`StoreOf<R>` is shorthand for `Store<R.State, R.Action>`.

## Access state and send actions in views

`store.state` and `store.send(.action)`

Views access state directly on the store and send actions via `store.send()`.

```swift
struct CounterView: View {
    let store: StoreOf<CounterFeature>

    var body: some View {
        VStack {
            Text("\(store.count)")
            Button("Increment") { store.send(.incrementButtonTapped) }
        }
    }
}
```

Only accessed properties trigger re-renders. Changes to `store.name` won't re-render a view that only reads `store.count`.

## Support iOS 16 and earlier with WithPerceptionTracking

`WithPerceptionTracking { }`

For deployment targets before iOS 17, wrap view bodies in `WithPerceptionTracking`.

```swift
struct CounterView: View {
    let store: StoreOf<CounterFeature>

    var body: some View {
        WithPerceptionTracking {
            VStack {
                Text("\(store.count)")
                Button("Increment") { store.send(.incrementButtonTapped) }
            }
        }
    }
}
```

`WithPerceptionTracking` is deprecated when targeting iOS 17+ and can be removed.

## Create two-way bindings for forms

`@Bindable var store` with `BindableAction`

Use `@Bindable` and `BindableAction` for SwiftUI form controls.

```swift
@Reducer
struct SettingsFeature {
    @ObservableState
    struct State: Equatable {
        var username = ""
        var notificationsEnabled = true
    }

    enum Action: BindableAction {
        case binding(BindingAction<State>)
    }

    var body: some ReducerOf<Self> {
        BindingReducer()
        Reduce { state, action in
            return .none
        }
    }
}

struct SettingsView: View {
    @Bindable var store: StoreOf<SettingsFeature>

    var body: some View {
        Form {
            TextField("Username", text: $store.username)
            Toggle("Notifications", isOn: $store.notificationsEnabled)
        }
    }
}
```

## Avoid deprecated ViewStore patterns

`ViewStore` and `WithViewStore` are deprecated

`ViewStore` and `WithViewStore` are fully deprecated as of TCA 1.7. Use direct store access instead.

```swift
// Deprecated
WithViewStore(store, observe: { $0 }) { viewStore in
    Text("\(viewStore.count)")
}

// Modern
Text("\(store.count)")
```
