# Dependency Management

Patterns for injecting and testing dependencies in TCA features.

## Access dependencies in reducers

`@Dependency(\.keyPath) var dep`

Use the `@Dependency` property wrapper to access dependencies anywhere in reducers.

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

## Define a custom dependency client

`struct Client` with `DependencyKey`

Create dependencies in four steps: define interface, implement `DependencyKey`, extend `DependencyValues`, use via `@Dependency`.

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

**Live** runs in production, **test** fails with `unimplemented` unless overridden (catching untested code paths), **preview** provides mock data for SwiftUI previews.

## Use built-in controllable dependencies

`\.uuid`, `\.date`, `\.continuousClock`

TCA provides controllable versions of common dependencies:

| Dependency | Key path | Purpose |
|-----------|----------|---------|
| `\.uuid` | UUID generation | Returns incrementing UUIDs in tests |
| `\.date` / `\.date.now` | Current date/time | Fixed timestamps in tests |
| `\.continuousClock` | Async timing | `ImmediateClock` skips delays in tests |
| `\.mainQueue` | Combine scheduler | Test schedulers |
| `\.dismiss` | Programmatic dismissal | Navigation testing |

## Override dependencies in tests

`withDependencies { $0.dep = value }`

Override dependencies in tests using `withDependencies`.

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
