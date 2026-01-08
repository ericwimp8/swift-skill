# Testing Strategies

Patterns for exhaustive testing with TestStore.

## Create a test store

`TestStore(initialState:reducer:withDependencies:)`

Create a `TestStore` with initial state, reducer, and dependency overrides.

```swift
@Test
func testIncrement() async {
    let store = TestStore(initialState: CounterFeature.State()) {
        CounterFeature()
    }

    await store.send(.incrementButtonTapped) {
        $0.count = 1
    }
}
```

The trailing closure receives an `inout` copy of state. Mutate it to match expected state after the action.

## Assert state changes from actions

`await store.send(.action) { $0.prop = value }`

Send actions and assert expected state mutations.

```swift
await store.send(.incrementButtonTapped) {
    $0.count = 1
}

await store.send(.setName("Alice")) {
    $0.name = "Alice"
}
```

## Assert actions received from effects

`await store.receive(\.action) { }`

Assert actions sent from effects using `store.receive`.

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

## Use non-exhaustive testing for integration tests

`store.exhaustivity = .off`

For integration tests focusing on high-level flows, disable exhaustive assertions.

```swift
@Test
func testLoginFlow() async {
    let store = TestStore(initialState: AppFeature.State()) {
        AppFeature()
    }
    store.exhaustivity = .off

    await store.send(.login(.submitTapped))
    await store.receive(\.login.delegate.didLogin) {
        $0.selectedTab = .home
    }
}
```

Skip remaining unasserted actions:

```swift
await store.skipReceivedActions()
```

## Test time-based effects

`TestClock` with `clock.advance(by:)`

Use `TestClock` for deterministic timing.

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

## Test with controlled dependencies

`$0.uuid = .incrementing`

Override dependencies to produce deterministic results.

```swift
let store = TestStore(initialState: Feature.State()) {
    Feature()
} withDependencies: {
    $0.apiClient.fetchData = { .mock }
    $0.uuid = .incrementing
    $0.date.now = Date(timeIntervalSince1970: 0)
    $0.continuousClock = ImmediateClock()
}
```

## Test child feature interactions

`await store.send(.child(.action))`

Send actions to child features and assert parent state changes.

```swift
await store.send(.addItem(.presented(.saveTapped))) {
    $0.items.append(newItem)
    $0.addItem = nil
}
```

## Test alerts and confirmations

`await store.send(.alert(.presented(.confirm)))`

Test alert button actions.

```swift
await store.send(.deleteButtonTapped) {
    $0.alert = AlertState { TextState("Delete?") } /* ... */
}

await store.send(.alert(.presented(.confirmDelete))) {
    $0.alert = nil
    $0.items = []
}
```
