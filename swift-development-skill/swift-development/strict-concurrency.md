# Strict Concurrency

Swift 6's strict concurrency provides complete compile-time data race prevention.

## Enable strict concurrency checking

`.swiftLanguageMode(.v6)` or `.enableUpcomingFeature("StrictConcurrency")`

```swift
// Swift 6 mode (full enforcement)
.target(
    name: "MyTarget",
    swiftSettings: [
        .swiftLanguageMode(.v6)
    ]
)

// Gradual adoption in Swift 5 mode
.target(
    name: "MyTarget",
    swiftSettings: [
        .enableUpcomingFeature("StrictConcurrency")
    ]
)
```

Three levels: **minimal** (Swift 5.5), **targeted** (async/await only), **complete** (Swift 6).

## Mark types safe for concurrent access

`Sendable`

Compile-time marker for types that can cross isolation boundaries.

```swift
// Automatic conformance for value types with Sendable members
struct Configuration: Sendable {
    let apiKey: String
    let timeout: Double
    let retryCount: Int
}

// Manual conformance requires immutability
final class ImmutableSettings: Sendable {
    let theme: String
    let fontSize: Int
    // Only `let` properties allowed
}
```

## Provide your own synchronization

`@unchecked Sendable`

Use when you manage thread safety manually.

```swift
class ThreadSafeCache: @unchecked Sendable {
    private let lock = NSLock()
    private var storage: [String: Data] = [:]

    func get(_ key: String) -> Data? {
        lock.withLock { storage[key] }
    }
}
```

## Send non-Sendable types across boundaries

`sending` parameter

Enables non-Sendable types to cross boundaries when compiler proves exclusive access.

```swift
func process(data: sending NonSendableData) async {
    await handler.receive(data)
}
```

## Protect mutable state with actors

`actor`

Provides mutual exclusion—only one task accesses mutable state at a time.

```swift
actor BankAccount {
    let accountNumber: String    // Accessible without await
    private(set) var balance: Double

    func deposit(_ amount: Double) {
        balance += amount  // Synchronous within actor
    }

    func transfer(to other: BankAccount, amount: Double) async -> Bool {
        guard amount <= balance else { return false }
        balance -= amount
        await other.deposit(amount)  // Cross-actor requires await
        return true
    }
}

// External access
let account = BankAccount(accountNumber: "12345", balance: 1000)
print(account.accountNumber)    // No await needed
await account.deposit(500)      // Await required
```

## Mark members that don't access actor state

`nonisolated`

Allows synchronous access from outside the actor.

```swift
actor DataStore: CustomStringConvertible {
    var items: [Item] = []

    nonisolated var description: String {
        "DataStore instance"  // Cannot access `items`
    }
}
```

## Adopt another actor's isolation

`isolated` parameter

Synchronous access to isolated state when passed as parameter.

```swift
func audit(account: isolated BankAccount) {
    print("Current balance: \(account.balance)")
}
```

## Handle actor reentrancy

Actors are reentrant at suspension points. State may change during any `await`.

```swift
actor ImageCache {
    var cache: [URL: Image] = [:]
    var inFlight: [URL: Task<Image, Error>] = [:]

    func image(for url: URL) async throws -> Image {
        if let cached = cache[url] { return cached }

        if let task = inFlight[url] {
            return try await task.value
        }

        // Store task BEFORE awaiting
        let task = Task { try await download(url) }
        inFlight[url] = task

        let image = try await task.value
        cache[url] = image
        inFlight[url] = nil
        return image
    }
}
```

## Ensure main thread execution

`@MainActor`

Isolates code to the main thread for UI updates.

```swift
@MainActor
class ViewModel: ObservableObject {
    @Published var items: [Item] = []
    @Published var isLoading = false

    func loadItems() async {
        isLoading = true
        let fetched = await dataService.fetchItems()
        items = fetched      // Guaranteed main thread
        isLoading = false
    }
}
```

## Bridge to MainActor from non-isolated contexts

`MainActor.run` and `MainActor.assumeIsolated`

```swift
// Schedule work on MainActor
await MainActor.run {
    updateUI()
}

// Assert current context IS MainActor (crashes if not)
MainActor.assumeIsolated {
    // Synchronous access to MainActor-isolated state
}
```

## Fix common concurrency warnings

```swift
// Warning: Static property 'shared' is not concurrency-safe
// Solution: Add actor or global actor isolation
@MainActor
final class AppSettings {
    static let shared = AppSettings()
}

// Warning: Capture of 'self' with non-sendable type
// Solution: Isolate the containing class
@MainActor class ViewModel {
    func load() {
        Task {
            await self.process()  // Now valid
        }
    }
}

// Warning: Non-sendable type in async context
// Solution: Make type Sendable or use sending parameter
struct Processor {
    func handle(data: sending NonSendableData) async { }
}
```

## Migration strategy

1. Enable complete warnings in Swift 5 mode
2. Fix issues module by module, starting with foundation layers
3. Switch to Swift 6 language mode once warnings are resolved
