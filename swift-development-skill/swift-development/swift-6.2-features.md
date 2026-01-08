# Swift 6.2 Language Features

Swift 6.2 focuses on approachable concurrency, safe systems programming, and streamlined workflows.

## Enable default MainActor isolation for a module

`.defaultIsolation(MainActor.self)`

Eliminates explicit isolation annotations for UI code. Everything runs on MainActor unless explicitly opted out.

```swift
// Package.swift
.target(
    name: "MyFeature",
    swiftSettings: [
        .defaultIsolation(MainActor.self)
    ]
)
```

With default isolation, static mutable state is protected automatically:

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

## Opt code into background execution

`@concurrent`

Marks functions to run on the cooperative thread pool instead of MainActor.

```swift
@concurrent
func processInBackground() async -> ProcessedData {
    return heavyComputation()
}
```

## Use fixed-size stack-allocated arrays

`InlineArray<Count, Element>` or `[Count of Element]`

Fixed-size array stored on stack with no heap allocation. 20-30% faster access in tight loops.

```swift
// Full syntax
var colors: InlineArray<4, Color> = [.red, .green, .blue, .white]

// Shorthand syntax (preferred)
var sprites: [40 of Sprite]

// Initialization with repeating value
struct Game {
    var bricks: [40 of Sprite]

    init(_ sprite: Sprite) {
        bricks = .init(repeating: sprite)
    }
}
```

InlineArray lacks `append()` and `remove(at:)` by design. Ideal for games, graphics, and fixed memory layouts.

## Access raw memory safely

`Span<T>`

Safe abstraction over contiguous memory with zero overhead. Provides temporal safety (no use-after-free), spatial safety (bounds checking), and definite initialization—all enforced at compile time.

## Write descriptive test names with raw identifiers

`` `identifier with spaces` ``

Backticks allow spaces and special characters in identifiers.

```swift
@Test func `square() returns x × x for positive integers`() {
    #expect(square(4) == 16)
}
```

## Clean up actor-isolated resources in deinit

`isolated deinit`

Allows actor-isolated classes to run cleanup on their actor.

```swift
@MainActor class DataController {
    isolated deinit {
        cleanUp()  // Guaranteed to run on MainActor
    }
}
```

## Start task execution immediately

`Task.immediate`

Runs immediately on current executor when possible, avoiding scheduler hop.

```swift
actor Processor {
    func process() {
        Task.immediate {
            // Runs immediately, already isolated to this actor
        }
    }
}
```

## Name tasks for debugging

`Task(name:)`

Improves debuggability with visible task names.

```swift
Task(name: "Image Download: \(url.lastPathComponent)") {
    await downloadImage(from: url)
}
```
