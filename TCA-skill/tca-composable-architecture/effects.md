# Side Effects

Patterns for handling async work, cancellation, and concurrency in TCA.

## Perform async work and send actions

`Effect.run { send in }`

`Effect.run` is the primary API for async effects, receiving a `Send<Action>` to emit actions.

```swift
case .loadUser:
    return .run { send in
        let user = try await userClient.fetchCurrentUser()
        await send(.userLoaded(user))
    }
```

`Send` is `@MainActor` and respects task cancellation. If cancelled, `send` becomes a no-op.

## Handle errors in effects

`try/catch` or `catch:` parameter

Two patterns for error handling in effects:

```swift
// Pattern 1: try/catch block
case .loadUser:
    return .run { send in
        do {
            let user = try await userClient.fetchCurrentUser()
            await send(.userLoaded(user))
        } catch {
            await send(.loadFailed(error.localizedDescription))
        }
    }

// Pattern 2: catch parameter
case .loadUser:
    return .run { send in
        let user = try await userClient.fetchCurrentUser()
        await send(.userLoaded(user))
    } catch: { error, send in
        await send(.loadFailed(error.localizedDescription))
    }
```

## Return no effect

`return .none`

Use `.none` when an action doesn't produce side effects.

```swift
case .incrementButtonTapped:
    state.count += 1
    return .none
```

## Send a synchronous action

`return .send(.action)`

Use `.send` sparingly for immediate synchronous actions.

```swift
return .send(.someAction)
```

## Run effects in parallel

`.merge(effect1, effect2)`

Use `.merge` to execute multiple effects concurrently.

```swift
return .merge(
    .run { send in /* effect 1 */ },
    .run { send in /* effect 2 */ }
)
```

## Run effects sequentially

`.concatenate(effect1, effect2)`

Use `.concatenate` to execute effects in order.

```swift
return .concatenate(
    .run { send in await send(.step1) },
    .run { send in await send(.step2) }
)
```

## Make an effect cancellable

`.cancellable(id:cancelInFlight:)`

Mark effects with an ID for later cancellation.

```swift
enum CancelID { case search, timer }

case .searchQueryChanged(let query):
    return .run { send in
        try await Task.sleep(for: .milliseconds(300))
        let results = try await searchClient.search(query)
        await send(.searchResults(results))
    }
    .cancellable(id: CancelID.search, cancelInFlight: true)
```

**`cancelInFlight: true`** cancels any existing effect with the same ID before starting, perfect for debouncing.

Use enum cases for cancel IDs, not empty types (Swift compiler may prune empty types in release builds).

## Cancel a running effect

`.cancel(id:)`

Cancel effects by their ID.

```swift
case .cancelSearch:
    return .cancel(id: CancelID.search)
```

## Create long-running timer effects

`clock.timer(interval:)`

Timers run until cancelled.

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
```

## Subscribe to async streams

`for await event in stream`

AsyncStreams integrate directly into effects.

```swift
case .startListening:
    return .run { send in
        for await event in eventsClient.events() {
            await send(.eventReceived(event))
        }
    }
    .cancellable(id: CancelID.events)
```

Effects bound to navigation state via `ifLet` or `forEach` are automatically cancelled when that state becomes `nil`.

## Run parallel async operations

`async let`

Use `async let` for parallel fetches within a single effect.

```swift
return .run { send in
    async let users = userClient.fetchUsers()
    async let posts = postClient.fetchPosts()

    let (fetchedUsers, fetchedPosts) = try await (users, posts)
    await send(.dataLoaded(users: fetchedUsers, posts: fetchedPosts))
}
```

## Check for task cancellation

`Task.isCancelled`

Check cancellation for long-running work.

```swift
return .run { send in
    for item in largeCollection {
        guard !Task.isCancelled else { return }
        let processed = await process(item)
        await send(.itemProcessed(processed))
    }
}
```
