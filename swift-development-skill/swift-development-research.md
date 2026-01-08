# Modern Swift Development: A Technical Reference for 2025-2026

Swift 6.2 and iOS 26 represent the most significant evolution of Apple's development platform since the introduction of SwiftUI. The release delivers **approachable concurrency** through default actor isolation, eliminating most boilerplate annotations for single-threaded UI code. iOS 26 introduces the **Foundation Models framework** for on-device AI inference and the **Liquid Glass** design language that unifies Apple's visual identity across all platforms. For developers, the key shift is that strict concurrency checking—once a painful migration—now becomes a productivity feature rather than a burden.

---

## Swift 6.2 transforms concurrency from barrier to benefit

Released September 15, 2025 alongside Xcode 26, Swift 6.2 focuses on three pillars: approachable concurrency, safe systems programming, and streamlined workflows. The release implements **23 Swift Evolution proposals**, fundamentally changing how developers write concurrent code.

### Default actor isolation eliminates annotation overhead

The flagship feature is **SE-0466: Default Actor Isolation**, which allows entire modules to run on `@MainActor` by default. This means UI code no longer requires explicit isolation annotations—everything is main-thread-safe unless explicitly opted out.

```swift
// Package.swift configuration
.target(
    name: "MyFeature",
    swiftSettings: [
        .defaultIsolation(MainActor.self)
    ]
)
```

With default isolation enabled, the following code is now completely safe without any annotations:

```swift
struct ImageCache {
    static var cached: [URL: Image] = [:]  // Protected by MainActor
    
    static func fetch(from url: URL) async throws -> Image {
        if let image = cached[url] { return image }
        let image = try await download(url)
        cached[url] = image
        return image
    }
}
```

The new `@concurrent` attribute explicitly opts code into background execution when needed:

```swift
@concurrent
func processInBackground() async -> ProcessedData {
    // Runs on the cooperative thread pool, not MainActor
    return heavyComputation()
}
```

### InlineArray brings stack-allocated fixed-size collections

**SE-0453** introduces `InlineArray`, a fixed-size array type stored entirely on the stack with no heap allocation. Benchmarks show **20-30% faster access** in tight loops compared to standard arrays.

```swift
// Full syntax
var colors: InlineArray<4, Color> = [.red, .green, .blue, .white]

// Shorthand syntax (preferred)
var sprites: [40 of Sprite]

// Initialization
struct Game {
    var bricks: [40 of Sprite]
    
    init(_ sprite: Sprite) {
        bricks = .init(repeating: sprite)
    }
}
```

InlineArray is not a `RandomAccessCollection`—it lacks `append()` and `remove(at:)` methods by design. The type is ideal for game development, graphics processing, and any domain requiring predictable memory layouts.

### Span provides safe raw memory access

**SE-0447** introduces `Span<T>`, a safe abstraction over contiguous memory that eliminates the unsafety of buffer pointers while maintaining zero-overhead access. Span provides temporal safety (no use-after-free), spatial safety (bounds checking), and definite initialization guarantees—all enforced at compile time.

### Additional language improvements

**Raw identifiers (SE-0451)** dramatically expand valid identifier characters using backticks, particularly useful for test names:

```swift
@Test func `square() returns x × x for positive integers`() {
    #expect(square(4) == 16)
}
```

**Isolated deinitializers (SE-0371)** allow actor-isolated classes to safely clean up on their actor:

```swift
@MainActor class DataController {
    isolated deinit {
        cleanUp()  // Guaranteed to run on MainActor
    }
}
```

**Immediate tasks (SE-0472)** start execution immediately when possible:

```swift
actor Processor {
    func process() {
        Task.immediate {
            // Runs immediately on current executor, already isolated
        }
    }
}
```

**Named tasks (SE-0469)** improve debugging visibility:

```swift
Task(name: "Image Download: \(url.lastPathComponent)") {
    await downloadImage(from: url)
}
```

---

## iOS 26 unifies platform versions and introduces on-device AI

Apple rebooted its versioning scheme in 2025, jumping from iOS 18 to iOS 26 to unify all platforms under a single version number. iOS 26 requires **iPhone 11 or later** (A13 Bionic chip), dropping support for iPhone XR, XS, and XS Max.

### Foundation Models framework enables zero-cost AI inference

The most significant SDK addition is the **Foundation Models framework**, providing direct access to Apple's ~3 billion parameter on-device language model. Key characteristics include **zero API costs**, complete offline functionality, and approximately **50ms latency** compared to 2-5 seconds for cloud-based alternatives.

```swift
import FoundationModels

let session = LanguageModelSession()
let response = try await session.respond(to: "Summarize this article in three bullet points")
print(response.content)
```

The `@Generable` macro enables type-safe structured output:

```swift
@Generable
struct MovieRecommendation {
    var title: String
    var genre: String
    var yearReleased: Int
    var rating: Double
}

let recommendation: MovieRecommendation = try await session.respond(
    to: "Recommend a classic science fiction film"
)
```

Foundation Models supports tool calling for agentic workflows:

```swift
struct WeatherTool: Tool {
    static let description = "Fetches current weather for a location"
    
    struct Arguments: Codable {
        let city: String
    }
    
    func call(arguments: Arguments) async throws -> String {
        let weather = await WeatherService.fetch(city: arguments.city)
        return "Current temperature in \(arguments.city): \(weather.temperature)°F"
    }
}
```

### Liquid Glass redesigns the entire UI paradigm

Liquid Glass represents the largest visual redesign since iOS 7. The design language features translucent, rounded elements with optical properties that reflect and refract their surroundings. Standard SwiftUI and UIKit components automatically adopt the new appearance when compiled with the iOS 26 SDK.

```swift
Button("Save Location") { saveLocation() }
    .buttonStyle(.borderedProminent)
    .tint(.pink)
// Automatically renders with glassy, translucent appearance
```

Control glass background visibility explicitly:

```swift
NavigationStack {
    ContentView()
        .toolbarGlassBackgroundEffectVisibility(.visible)
}
```

### UIKit gains native Observable support

UIKit now automatically tracks `@Observable` objects without manual invalidation:

```swift
@Observable class ViewModel {
    var title: String = ""
    var isLoading: Bool = false
}

class DetailViewController: UIViewController {
    var viewModel: ViewModel!
    
    override func updateProperties() {  // NEW lifecycle method
        super.updateProperties()
        titleLabel.text = viewModel.title
        spinner.alpha = viewModel.isLoading ? 1 : 0
        // No setNeedsLayout() required—UIKit tracks changes automatically
    }
}
```

The new `flushUpdates` animation option eliminates manual layout calls:

```swift
UIView.animate(withDuration: 0.3, options: [.flushUpdates]) {
    viewModel.isExpanded = true
    // UIKit automatically applies pending updates
}
```

**Critical requirement**: Apps built with the iOS 26 SDK must use the UIScene lifecycle. Apps still using `UIApplicationDelegate` without scenes will fail to launch.

### New frameworks and API additions

**HealthKit Medications API** exposes user medication data with appropriate permissions:

```swift
let query = HKUserAnnotatedMedicationQuery(predicate: nil, sortDescriptors: nil) { 
    query, medications, error in
    for medication in medications ?? [] {
        print(medication.medicationName)
    }
}
healthStore.execute(query)
```

**PaperKit** provides drawing and markup capabilities previously exclusive to Notes and Journal apps. **GeoToolbox** introduces `PlaceDescriptor` for rich location data, with geocoding moving from Core Location to MapKit.

SwiftUI gains **rich text editing** in `TextEditor`, **3D charts** in Swift Charts, and `@IncrementalState` for efficient list updates that only redraw changed items.

---

## Strict concurrency guarantees data race safety at compile time

Swift 6's strict concurrency model provides **complete compile-time data race prevention**—a fundamental shift from runtime detection to build-time verification. Data races (concurrent access to shared mutable state without synchronization) are now compiler errors rather than runtime mysteries.

### Enabling strict concurrency checking

Configure strict checking in Package.swift:

```swift
// For Swift 6 tools
.target(
    name: "MyTarget",
    swiftSettings: [
        .swiftLanguageMode(.v6)
    ]
)

// For gradual adoption in Swift 5 mode
.target(
    name: "MyTarget", 
    swiftSettings: [
        .enableUpcomingFeature("StrictConcurrency")
    ]
)
```

Three checking levels exist: **minimal** (Swift 5.5 behavior), **targeted** (async/await code only), and **complete** (full Swift 6 semantics).

### Sendable marks types safe for concurrent access

The `Sendable` protocol is a compile-time marker indicating a type can safely cross isolation boundaries. Types conforming to Sendable include all value types with Sendable members, actors, immutable reference types, and `@MainActor`-isolated classes.

```swift
// Automatic conformance for value types
struct Configuration: Sendable {
    let apiKey: String      // Sendable
    let timeout: Double     // Sendable
    let retryCount: Int     // Sendable
}

// Manual conformance for classes requires immutability
final class ImmutableSettings: Sendable {
    let theme: String
    let fontSize: Int
    // Only `let` properties allowed
}
```

Use `@unchecked Sendable` when you provide your own synchronization:

```swift
class ThreadSafeCache: @unchecked Sendable {
    private let lock = NSLock()
    private var storage: [String: Data] = [:]
    
    func get(_ key: String) -> Data? {
        lock.withLock { storage[key] }
    }
}
```

The `sending` keyword (SE-0430) enables non-Sendable types to cross boundaries when the compiler can prove exclusive access:

```swift
func process(data: sending NonSendableData) async {
    // Compiler verifies `data` won't be accessed elsewhere
    await handler.receive(data)
}
```

### Actor isolation protects mutable state

Actors provide mutual exclusion, ensuring only one task accesses their mutable state at a time:

```swift
actor BankAccount {
    let accountNumber: String    // Accessible without await (immutable)
    private(set) var balance: Double
    
    func deposit(_ amount: Double) {
        balance += amount  // Synchronous within actor
    }
    
    func transfer(to other: BankAccount, amount: Double) async -> Bool {
        guard amount <= balance else { return false }
        balance -= amount
        await other.deposit(amount)  // Cross-actor call requires await
        return true
    }
}

// External access
let account = BankAccount(accountNumber: "12345", balance: 1000)
print(account.accountNumber)        // No await needed
await account.deposit(500)          // Await required
```

Use `nonisolated` for members that don't access actor state:

```swift
actor DataStore: CustomStringConvertible {
    var items: [Item] = []
    
    nonisolated var description: String {
        "DataStore instance"  // Cannot access `items`
    }
}
```

Use `isolated` parameters to adopt another actor's isolation:

```swift
func audit(account: isolated BankAccount) {
    // Synchronous access to account.balance
    print("Current balance: \(account.balance)")
}
```

### Actor reentrancy requires defensive programming

Actors are **reentrant at suspension points**—other tasks can execute while an async method awaits. This means state may change during any `await`:

```swift
actor ImageCache {
    var cache: [URL: Image] = [:]
    var inFlight: [URL: Task<Image, Error>] = [:]
    
    func image(for url: URL) async throws -> Image {
        // Check cache (synchronous)
        if let cached = cache[url] { return cached }
        
        // Check if download already in progress (synchronous)
        if let task = inFlight[url] {
            return try await task.value
        }
        
        // Create task and store BEFORE awaiting
        let task = Task { try await download(url) }
        inFlight[url] = task
        
        // Now safe to await—concurrent calls will find the task
        let image = try await task.value
        cache[url] = image
        inFlight[url] = nil
        return image
    }
}
```

### @MainActor ensures main-thread execution

`@MainActor` isolates code to the main thread, essential for UI updates:

```swift
@MainActor
class ViewModel: ObservableObject {
    @Published var items: [Item] = []
    @Published var isLoading = false
    
    func loadItems() async {
        isLoading = true
        let fetched = await dataService.fetchItems()  // May run elsewhere
        items = fetched      // Guaranteed main thread
        isLoading = false
    }
}
```

Bridge to `@MainActor` from non-isolated contexts:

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

### Migration strategy for existing codebases

The recommended approach for migrating to strict concurrency:

1. **Enable complete warnings in Swift 5 mode**—warnings appear but don't block compilation
2. **Fix issues module by module**, starting with foundation layers
3. **Switch to Swift 6 language mode** once warnings are resolved

Common fixes for typical warnings:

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
            await self.process()  // Now valid—same isolation
        }
    }
}

// Warning: Non-sendable type in async context  
// Solution: Make type Sendable or use sending parameter
struct Processor {
    func handle(data: sending NonSendableData) async { }
}
```

---

## async/await provides structured, linear asynchronous code

Swift's structured concurrency model replaces callback-based patterns with linear, readable code that handles errors naturally and propagates cancellation automatically.

### Fundamentals of async/await

The `async` keyword marks suspendable functions; `await` marks suspension points:

```swift
func fetchUserProfile(id: String) async throws -> UserProfile {
    let url = URL(string: "https://api.example.com/users/\(id)")!
    let (data, response) = try await URLSession.shared.data(from: url)
    
    guard let http = response as? HTTPURLResponse, http.statusCode == 200 else {
        throw NetworkError.invalidResponse
    }
    
    return try JSONDecoder().decode(UserProfile.self, from: data)
}
```

Every `await` is a potential suspension point where the thread is released. **State may change during suspension**—always validate assumptions after awaiting.

### Concurrent execution with async let

`async let` creates child tasks that execute concurrently:

```swift
func loadDashboard() async throws -> Dashboard {
    // All three start immediately and run concurrently
    async let profile = fetchProfile()
    async let notifications = fetchNotifications()
    async let recommendations = fetchRecommendations()
    
    // Await all together
    return try await Dashboard(
        profile: profile,
        notifications: notifications,
        recommendations: recommendations
    )
}
```

Child tasks inherit the parent's priority and cancellation state. If any child throws, siblings are automatically cancelled.

### Task APIs for unstructured concurrency

When structured concurrency doesn't fit, `Task` provides escape hatches:

```swift
// Create a task from synchronous context
let task = Task {
    try await fetchData()
}

// Access result later
let data = try await task.value

// Cancellation is cooperative
task.cancel()  // Marks cancelled—doesn't force stop

// Inside task: check and respond to cancellation
func processItems(_ items: [Item]) async throws {
    for item in items {
        try Task.checkCancellation()  // Throws if cancelled
        await process(item)
    }
}
```

`Task.detached` creates independent tasks that don't inherit context:

```swift
Task.detached(priority: .background) {
    // No inherited actor context, priority, or cancellation
    await performBackgroundIndexing()
}
```

### TaskGroup enables dynamic parallelism

For processing dynamic collections concurrently, `TaskGroup` provides fine-grained control:

```swift
func downloadImages(urls: [URL]) async throws -> [UIImage] {
    try await withThrowingTaskGroup(of: UIImage.self) { group in
        for url in urls {
            group.addTask {
                let (data, _) = try await URLSession.shared.data(from: url)
                guard let image = UIImage(data: data) else {
                    throw ImageError.decodingFailed
                }
                return image
            }
        }
        
        var images: [UIImage] = []
        for try await image in group {
            images.append(image)
        }
        return images
    }
}
```

Throttle concurrency to avoid resource exhaustion:

```swift
func fetchWithThrottling(urls: [URL], maxConcurrent: Int = 4) async throws -> [Data] {
    try await withThrowingTaskGroup(of: Data.self) { group in
        var index = 0
        var results: [Data] = []
        
        // Start initial batch
        while index < min(maxConcurrent, urls.count) {
            let url = urls[index]
            group.addTask { try await self.fetch(url) }
            index += 1
        }
        
        // As each completes, start another
        for try await result in group {
            results.append(result)
            if index < urls.count {
                let url = urls[index]
                group.addTask { try await self.fetch(url) }
                index += 1
            }
        }
        return results
    }
}
```

### AsyncSequence and AsyncStream for value streams

`AsyncSequence` represents values delivered over time:

```swift
// Built-in async sequences
for try await line in URL(fileURLWithPath: "log.txt").lines {
    if line.contains("ERROR") { handleError(line) }
}

for await notification in NotificationCenter.default.notifications(named: .userDidLogin) {
    updateUI(for: notification)
}
```

`AsyncStream` creates custom async sequences, ideal for bridging callbacks:

```swift
func locationUpdates() -> AsyncStream<CLLocation> {
    AsyncStream { continuation in
        let delegate = LocationDelegate { location in
            continuation.yield(location)
        }
        locationManager.delegate = delegate
        locationManager.startUpdatingLocation()
        
        continuation.onTermination = { _ in
            locationManager.stopUpdatingLocation()
        }
    }
}

// Usage
for await location in locationUpdates() {
    updateMap(with: location)
}
```

### Continuations bridge callback-based APIs

Convert completion handlers to async/await with continuations:

```swift
func fetchLegacy() async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        legacyAPI.fetch { result in
            switch result {
            case .success(let data):
                continuation.resume(returning: data)
            case .failure(let error):
                continuation.resume(throwing: error)
            }
        }
    }
}
```

**Critical rule**: Resume exactly once. Never resuming causes hangs; resuming twice causes crashes. Use `withTaskCancellationHandler` to handle cancellation:

```swift
func fetchWithCancellation() async throws -> Data {
    try await withTaskCancellationHandler {
        try await withCheckedThrowingContinuation { continuation in
            let task = legacyAPI.fetch { result in
                continuation.resume(with: result)
            }
            // Store reference for cancellation
        }
    } onCancel: {
        legacyAPI.cancelCurrentRequest()
    }
}
```

---

## Best practices for modern Swift concurrency

**Prefer structured concurrency** (`async let`, `TaskGroup`) over unstructured (`Task`, `Task.detached`). Structured concurrency provides automatic cancellation propagation and predictable lifetimes.

**Design actors for reentrancy**. Perform state mutations before suspension points when possible. Store in-flight operations to avoid duplicate work. Re-validate state after every `await`.

**Adopt cooperative cancellation**. Check `Task.isCancelled` or call `Task.checkCancellation()` at natural checkpoints in long-running operations.

**Choose the right primitive** based on the scenario:

| Need | Use |
|------|-----|
| Single async operation | `async`/`await` |
| Fixed concurrent operations | `async let` |
| Dynamic parallel tasks | `TaskGroup` |
| Bridge callbacks | `withCheckedContinuation` |
| Value stream over time | `AsyncStream` |
| Protect shared mutable state | `actor` |
| Ensure main thread | `@MainActor` |

**Leverage Swift 6.2's approachable concurrency** for new projects. Enable `.defaultIsolation(MainActor.self)` for app targets to eliminate annotation overhead while maintaining full data race safety.

---

## Conclusion

Swift 6.2 and iOS 26 mark a maturation point for the platform. Concurrency, once a source of friction, becomes a natural part of Swift development through default actor isolation and the `@concurrent` escape hatch. The Foundation Models framework democratizes on-device AI, while Liquid Glass unifies Apple's visual language. For existing codebases, the migration path to strict concurrency is now well-documented with incremental adoption strategies. For new projects, starting with Swift 6 language mode and default MainActor isolation provides maximum safety with minimal ceremony. The combination of compile-time data race prevention, zero-cost AI inference, and unified platform versioning positions Swift as an increasingly compelling choice for application development across Apple's ecosystem.