# Async/Await Patterns

Structured concurrency for linear, readable asynchronous code.

## Write basic async functions

`async` and `await`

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

Every `await` is a potential suspension point. State may change during suspension.

## Run fixed operations concurrently

`async let`

Creates child tasks that execute in parallel.

```swift
func loadDashboard() async throws -> Dashboard {
    async let profile = fetchProfile()
    async let notifications = fetchNotifications()
    async let recommendations = fetchRecommendations()

    return try await Dashboard(
        profile: profile,
        notifications: notifications,
        recommendations: recommendations
    )
}
```

Child tasks inherit priority and cancellation. If one throws, siblings are cancelled.

## Create tasks from synchronous context

`Task { }`

```swift
let task = Task {
    try await fetchData()
}

let data = try await task.value

// Cancellation is cooperative
task.cancel()
```

## Check for task cancellation

`Task.checkCancellation()` and `Task.isCancelled`

```swift
func processItems(_ items: [Item]) async throws {
    for item in items {
        try Task.checkCancellation()  // Throws if cancelled
        await process(item)
    }
}
```

## Create independent background tasks

`Task.detached`

No inherited actor context, priority, or cancellation.

```swift
Task.detached(priority: .background) {
    await performBackgroundIndexing()
}
```

## Process dynamic collections concurrently

`withThrowingTaskGroup`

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

## Throttle concurrent operations

Limit active tasks to avoid resource exhaustion.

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

## Iterate over async values

`AsyncSequence`

```swift
for try await line in URL(fileURLWithPath: "log.txt").lines {
    if line.contains("ERROR") { handleError(line) }
}

for await notification in NotificationCenter.default.notifications(named: .userDidLogin) {
    updateUI(for: notification)
}
```

## Create custom async sequences

`AsyncStream`

Ideal for bridging callback-based APIs.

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

for await location in locationUpdates() {
    updateMap(with: location)
}
```

## Convert completion handlers to async

`withCheckedThrowingContinuation`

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

Resume exactly once. Never resuming causes hangs; resuming twice crashes.

## Handle cancellation in continuations

`withTaskCancellationHandler`

```swift
func fetchWithCancellation() async throws -> Data {
    try await withTaskCancellationHandler {
        try await withCheckedThrowingContinuation { continuation in
            let task = legacyAPI.fetch { result in
                continuation.resume(with: result)
            }
        }
    } onCancel: {
        legacyAPI.cancelCurrentRequest()
    }
}
```

## Choose the right concurrency primitive

| Need | Use |
|------|-----|
| Single async operation | `async`/`await` |
| Fixed concurrent operations | `async let` |
| Dynamic parallel tasks | `TaskGroup` |
| Bridge callbacks | `withCheckedContinuation` |
| Value stream over time | `AsyncStream` |
| Protect shared mutable state | `actor` |
| Ensure main thread | `@MainActor` |
