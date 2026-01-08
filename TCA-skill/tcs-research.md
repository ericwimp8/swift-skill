# The Composable Architecture: Complete technical reference

The Composable Architecture (TCA) is Point-Free's framework for building iOS/macOS applications with unidirectional data flow, testability, and composability as core principles. **TCA 1.0+** introduced the `@Reducer` macro and streamlined APIs, while **TCA 1.7+** added `@ObservableState` for automatic view observation, deprecating `ViewStore` entirely. This guide covers modern patterns for version 1.7+ with notes on API evolution.

---

## Core concepts and architecture

TCA structures features around five interconnected concepts that enforce unidirectional data flow: **State** holds data, **Actions** represent events, **Reducers** process actions to update state, **Effects** handle async work, and **Stores** drive the runtime.

### State with @ObservableState

State must be a value type (struct) marked with `@ObservableState`, which enables granular view observation—views only re-render when accessed properties change:

```swift
import ComposableArchitecture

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

The `@ObservableState` macro generates observation machinery that works with value types—unlike Swift's native `@Observable` which requires reference types. State should conform to `Equatable` for `TestStore` assertions and `Sendable` for async effects.

### Actions represent all possible events

Actions enumerate every event that can occur—user interactions, effect responses, lifecycle events, and child feature actions:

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

**Naming conventions**: Button taps use `[noun]ButtonTapped`, text changes use `[noun]Changed(Value)`, and effect responses use `[noun]Response(Result)`.

### The @Reducer macro

The `@Reducer` macro replaced `ReducerProtocol` in TCA 1.0, automatically generating `@CasePathable` conformance on Action enums for type-safe case key paths:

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

The `body` property uses `@ReducerBuilder` to compose multiple reducers. `ReducerOf<Self>` is a typealias for `Reducer<Self.State, Self.Action>`.

### Store drives the runtime

The `Store` processes actions through reducers and manages state. Create stores at the app entry point and pass them to views:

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

`StoreOf<R>` is shorthand for `Store<R.State, R.Action>`. Views access state directly on the store and send actions via `store.send(.action)`.

### Unidirectional data flow

Data flows in one direction: **View → Action → Reducer → State → View**. Views send actions to the store, the store runs reducers with current state and the action, reducers return new state plus effects, effects execute and may send new actions, and views observe state changes to re-render. This predictable flow makes behavior traceable and testable.

---

## Feature composition and modularity

TCA excels at composing large features from smaller, independently testable features using `Scope`, `ifLet`, and `forEach` operators.

### Parent-child composition with Scope

`Scope` transforms a child reducer to operate on a parent's domain, replacing the older `pullback` terminology:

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

Views scope stores down to child domains using `store.scope(state:action:)`:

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

### Optional state with ifLet

Use `ifLet` when child state is optional—common for navigation and modals:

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

The `@Presents` wrapper and `\.$detail` syntax (note the `$`) enable automatic effect cancellation when the state becomes `nil`.

### Collections with forEach

Use `forEach` for lists where each row has independent behavior:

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

`IdentifiedArrayOf<T>` from `swift-identified-collections` provides O(1) lookup by ID, crucial for list performance.

---

## Dependency management

TCA's dependency system replaces explicit environment passing with property wrapper injection, enabling seamless testing.

### @Dependency property wrapper

Access dependencies anywhere in reducers using `@Dependency`:

```swift
@Reducer
struct Feature {
    @Dependency(\.apiClient) var apiClient
    @Dependency(\.uuid) var uuid
    @Dependency(\.date.now) var now
    @Dependency(\.continuousClock) var clock
    
    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .fetchData:
                return .run { send in
                    let data = try await apiClient.fetchData()
                    await send(.dataLoaded(data))
                }
            case .createItem:
                let item = Item(id: uuid(), createdAt: now)
                state.items.append(item)
                return .none
            }
        }
    }
}
```

### Defining custom dependencies with DependencyKey

Create dependencies in four steps—define the interface, implement `DependencyKey`, extend `DependencyValues`, then use via `@Dependency`:

```swift
// 1. Define interface as a struct with closure properties
struct NumberFactClient {
    var fetch: @Sendable (Int) async throws -> String
}

// 2. Conform to DependencyKey
extension NumberFactClient: DependencyKey {
    static let liveValue = NumberFactClient(
        fetch: { number in
            let (data, _) = try await URLSession.shared.data(
                from: URL(string: "http://numbersapi.com/\(number)")!
            )
            return String(decoding: data, as: UTF8.self)
        }
    )
    
    static let testValue = NumberFactClient(
        fetch: unimplemented("NumberFactClient.fetch")
    )
    
    static let previewValue = NumberFactClient(
        fetch: { "\($0) is a great number!" }
    )
}

// 3. Extend DependencyValues
extension DependencyValues {
    var numberFactClient: NumberFactClient {
        get { self[NumberFactClient.self] }
        set { self[NumberFactClient.self] = newValue }
    }
}

// 4. Use in reducer
@Dependency(\.numberFactClient) var numberFactClient
```

**Live** runs in production, **test** fails with `unimplemented` unless overridden (catching untested code paths), and **preview** provides mock data for SwiftUI previews.

### Built-in dependencies

TCA provides controllable versions of common dependencies:

| Dependency | Key path | Purpose |
|-----------|----------|---------|
| `\.uuid` | UUID generation | Returns incrementing UUIDs in tests |
| `\.date` / `\.date.now` | Current date/time | Fixed timestamps in tests |
| `\.continuousClock` | Async timing | `ImmediateClock` skips delays in tests |
| `\.mainQueue` | Combine scheduler | Test schedulers |
| `\.dismiss` | Programmatic dismissal | Navigation testing |

### Test dependency overrides

Override dependencies in tests using `withDependencies`:

```swift
@Test
func testFetch() async {
    let store = TestStore(initialState: Feature.State()) {
        Feature()
    } withDependencies: {
        $0.apiClient.fetchData = { .mock }
        $0.uuid = .incrementing
        $0.date.now = Date(timeIntervalSince1970: 0)
        $0.continuousClock = ImmediateClock()
    }
    
    await store.send(.fetchData) { $0.isLoading = true }
    await store.receive(\.dataLoaded) { $0.data = .mock }
}
```

---

## Side effects

Effects represent async work that can emit actions back into the system—network requests, timers, notifications, and any interaction with the outside world.

### Effect.run for async work

`Effect.run` is the primary API for async effects, receiving a `Send<Action>` to emit actions:

```swift
case .loadUser:
    return .run { send in
        let user = try await userClient.fetchCurrentUser()
        await send(.userLoaded(user))
    }

// With error handling
case .loadUser:
    return .run { send in
        do {
            let user = try await userClient.fetchCurrentUser()
            await send(.userLoaded(user))
        } catch {
            await send(.loadFailed(error.localizedDescription))
        }
    }

// Alternative: catch parameter
case .loadUser:
    return .run { send in
        let user = try await userClient.fetchCurrentUser()
        await send(.userLoaded(user))
    } catch: { error, send in
        await send(.loadFailed(error.localizedDescription))
    }
```

`Send` is `@MainActor` and respects task cancellation—if cancelled, `send` becomes a no-op.

### Common effect patterns

```swift
// No effect
return .none

// Synchronous action (use sparingly)
return .send(.someAction)

// Merge effects (parallel execution)
return .merge(
    .run { send in /* effect 1 */ },
    .run { send in /* effect 2 */ }
)

// Concatenate effects (sequential execution)
return .concatenate(
    .run { send in await send(.step1) },
    .run { send in await send(.step2) }
)
```

### Cancellation with IDs

Mark effects as cancellable and cancel them by ID:

```swift
enum CancelID { case search, timer }

case .searchQueryChanged(let query):
    return .run { send in
        try await Task.sleep(for: .milliseconds(300))
        let results = try await searchClient.search(query)
        await send(.searchResults(results))
    }
    .cancellable(id: CancelID.search, cancelInFlight: true)

case .cancelSearch:
    return .cancel(id: CancelID.search)
```

**`cancelInFlight: true`** cancels any existing effect with the same ID before starting—perfect for debouncing. Use enum cases for cancel IDs, not empty types (Swift compiler may prune empty types in release builds).

### Long-running effects

Timers and streams run until cancelled:

```swift
case .startTimer:
    return .run { send in
        for await _ in clock.timer(interval: .seconds(1)) {
            await send(.timerTicked)
        }
    }
    .cancellable(id: CancelID.timer)

case .stopTimer:
    return .cancel(id: CancelID.timer)

// AsyncStream integration
case .startListening:
    return .run { send in
        for await event in eventsClient.events() {
            await send(.eventReceived(event))
        }
    }
```

Effects bound to navigation state (via `ifLet`, `forEach`) are automatically cancelled when that state becomes `nil`.

---

## Navigation patterns

TCA provides two navigation paradigms: **tree-based** using optionals and **stack-based** using collections.

### Tree-based navigation

Model presentation state as optionals—`nil` means dismissed, non-`nil` means presented:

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
                // Handle child delegate action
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

### Stack-based navigation

Use `StackState` and `StackAction` for `NavigationStack` integration:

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

### Alerts and confirmation dialogs

`AlertState` makes alerts fully testable:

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

---

## Testing strategies

TCA's `TestStore` enables exhaustive testing of state changes, effects, and dependencies.

### TestStore fundamentals

Create a `TestStore` with initial state, reducer, and dependency overrides:

```swift
@Test
func testIncrement() async {
    let store = TestStore(initialState: CounterFeature.State()) {
        CounterFeature()
    }
    
    await store.send(.incrementButtonTapped) {
        $0.count = 1  // Assert expected state
    }
}
```

The trailing closure receives an `inout` copy of state—mutate it to match expected state after the action.

### Testing effects with receive

Assert actions sent from effects using `store.receive`:

```swift
@Test
func testFetch() async {
    let store = TestStore(initialState: Feature.State()) {
        Feature()
    } withDependencies: {
        $0.apiClient.fetchUser = { .mock }
    }
    
    await store.send(.loadUser) {
        $0.isLoading = true
    }
    
    await store.receive(\.userLoaded) {
        $0.isLoading = false
        $0.user = .mock
    }
}
```

Use case key paths (`\.userLoaded`) for pattern matching or full action values when `Action` is `Equatable`.

### Exhaustive vs non-exhaustive testing

By default, tests must assert on **all** state changes and received actions. For integration tests focusing on high-level flows, use non-exhaustive mode:

```swift
@Test
func testLoginFlow() async {
    let store = TestStore(initialState: AppFeature.State()) {
        AppFeature()
    }
    store.exhaustivity = .off  // Non-exhaustive
    
    await store.send(.login(.submitTapped))
    await store.receive(\.login.delegate.didLogin) {
        $0.selectedTab = .home  // Only assert what matters
    }
}

// Alternative: skip remaining actions
await store.skipReceivedActions()
```

### Testing time-based effects

Use `TestClock` for deterministic timing:

```swift
@Test
func testTimer() async {
    let clock = TestClock()
    
    let store = TestStore(initialState: TimerFeature.State()) {
        TimerFeature()
    } withDependencies: {
        $0.continuousClock = clock
    }
    
    await store.send(.startTimer) { $0.isRunning = true }
    
    await clock.advance(by: .seconds(1))
    await store.receive(\.timerTicked) { $0.seconds = 1 }
    
    await clock.advance(by: .seconds(1))
    await store.receive(\.timerTicked) { $0.seconds = 2 }
    
    await store.send(.stopTimer) { $0.isRunning = false }
}
```

---

## SwiftUI integration

TCA 1.7+ dramatically simplified SwiftUI integration by deprecating `ViewStore` in favor of direct store observation.

### Modern store observation

With `@ObservableState`, views directly access state on the store:

```swift
struct CounterView: View {
    let store: StoreOf<CounterFeature>
    
    var body: some View {
        VStack {
            Text("\(store.count)")  // Direct access
            Button("Increment") { store.send(.incrementButtonTapped) }
        }
    }
}
```

Only accessed properties trigger re-renders—if a view only reads `store.count`, changes to `store.name` won't cause re-renders.

### WithPerceptionTracking for iOS 16 and earlier

For deployment targets before iOS 17, wrap view bodies in `WithPerceptionTracking`:

```swift
struct CounterView: View {
    let store: StoreOf<CounterFeature>
    
    var body: some View {
        WithPerceptionTracking {  // Required for iOS < 17
            VStack {
                Text("\(store.count)")
                Button("Increment") { store.send(.incrementButtonTapped) }
            }
        }
    }
}
```

`WithPerceptionTracking` is **deprecated when targeting iOS 17+** and can be removed. The library warns at runtime if forgotten.

### ViewStore is deprecated

`ViewStore` and `WithViewStore` are **fully deprecated** as of TCA 1.7. Migrate to direct store access:

```swift
// ❌ Deprecated
WithViewStore(store, observe: { $0 }) { viewStore in
    Text("\(viewStore.count)")
}

// ✅ Modern
Text("\(store.count)")
```

### Two-way bindings with @Bindable

Use `@Bindable` and `BindableAction` for forms:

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
            // Handle binding side effects if needed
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

### ForEach integration

Use standard SwiftUI `ForEach` with `store.scope`:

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

---

## Swift concurrency patterns

TCA fully embraces Swift's structured concurrency with async/await, task cancellation, and actor isolation.

### Async/await in effects

Standard async/await works naturally inside `Effect.run`:

```swift
// Sequential operations
return .run { send in
    let auth = try await authClient.authenticate()
    guard auth.isValid else { return }
    
    let data = try await dataClient.fetch()
    await send(.dataLoaded(data))
}

// Parallel operations with async let
return .run { send in
    async let users = userClient.fetchUsers()
    async let posts = postClient.fetchPosts()
    
    let (fetchedUsers, fetchedPosts) = try await (users, posts)
    await send(.dataLoaded(users: fetchedUsers, posts: fetchedPosts))
}
```

### Task cancellation

Effects respect cooperative cancellation. Check `Task.isCancelled` for long-running work:

```swift
return .run { send in
    for item in largeCollection {
        guard !Task.isCancelled else { return }
        let processed = await process(item)
        await send(.itemProcessed(processed))
    }
}
```

`Send` automatically becomes a no-op when the task is cancelled, preventing actions from being sent after cancellation.

### Structured concurrency integration

Long-running async sequences integrate directly:

```swift
case .startListening:
    return .run { send in
        for await notification in NotificationCenter.default
            .notifications(named: UIApplication.didBecomeActiveNotification) {
            await send(.appBecameActive)
        }
    }
    .cancellable(id: CancelID.notifications)
```

---

## Version migration reference

| Component | Pre-1.0 | 1.0+ | 1.7+ |
|-----------|---------|------|------|
| Reducer definition | `ReducerProtocol` | `@Reducer` macro | `@Reducer` macro |
| Effect type | `EffectTask<Action>` | `Effect<Action>` | `Effect<Action>` |
| Dependencies | Environment struct | `@Dependency` | `@Dependency` |
| Case paths | `/Action.case` | `\.case` key paths | `\.case` key paths |
| View observation | `WithViewStore` | `WithViewStore` | Direct store access |
| State observation | Manual | Manual | `@ObservableState` |
| iOS 16 support | N/A | N/A | `WithPerceptionTracking` |

**Key deprecations in 1.7+**: `ViewStore`, `WithViewStore`, `ForEachStore`, `IfLetStore`, `SwitchStore`, `CaseLet`, `NavigationStackStore`, and `.sheet(store:)` variants.

---

## Conclusion

TCA 1.7+ represents a mature architecture that combines Swift's modern concurrency with ergonomic SwiftUI integration. The `@Reducer` macro eliminates boilerplate while `@ObservableState` enables granular view updates without manual observation code. Dependencies provide seamless testing through protocol-free injection, and navigation APIs unify tree and stack patterns under consistent abstractions.

For new projects, adopt `@ObservableState` immediately and avoid deprecated `ViewStore` patterns. For existing codebases, migrate incrementally—the deprecation warnings guide each step. The combination of exhaustive `TestStore` testing, controlled dependencies, and explicit effect management makes TCA particularly valuable for teams prioritizing long-term maintainability over initial velocity.