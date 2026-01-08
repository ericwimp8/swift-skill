---
name: tca-composable-architecture
description: The Composable Architecture (TCA) patterns for Swift/iOS development. Use when building TCA features with @Reducer, @ObservableState, Effects, navigation, dependencies, or testing with TestStore. Covers TCA 1.7+ modern patterns including direct store observation (no ViewStore).
---

# The Composable Architecture

## File Index

Each file covers a concern. Format: What it is / When to use it.

- `core-concepts.md` — State, actions, reducers, stores / When setting up a new TCA feature or view
  - Define observable state for a feature — when creating State struct with @ObservableState
  - Define actions for all possible events — when enumerating feature events
  - Create a reducer with the @Reducer macro — when implementing reducer logic
  - Create a store at the app entry point — when initializing the app with a root store
  - Access state and send actions in views — when building SwiftUI views
  - Support iOS 16 and earlier with WithPerceptionTracking — when targeting pre-iOS 17
  - Create two-way bindings for forms — when using TextField, Toggle, etc.
  - Avoid deprecated ViewStore patterns — when migrating from pre-1.7 code

- `composition.md` — Parent-child feature composition / When embedding child features
  - Embed a child feature in a parent — when composing features with Scope
  - Scope a store for child views — when passing stores to child views
  - Handle optional child state — when using ifLet for modals/navigation
  - Handle collections of child features — when using forEach for lists
  - Render a list of child stores — when building list views

- `dependencies.md` — Dependency injection and testing / When adding external dependencies
  - Access dependencies in reducers — when using @Dependency property wrapper
  - Define a custom dependency client — when creating new dependency interfaces
  - Use built-in controllable dependencies — when needing uuid, date, clock
  - Override dependencies in tests — when configuring TestStore

- `effects.md` — Async work and side effects / When handling network, timers, cancellation
  - Perform async work and send actions — when using Effect.run
  - Handle errors in effects — when catching and reporting errors
  - Return no effect — when action needs no side effects
  - Send a synchronous action — when using .send()
  - Run effects in parallel — when using .merge()
  - Run effects sequentially — when using .concatenate()
  - Make an effect cancellable — when adding cancellation IDs
  - Cancel a running effect — when stopping in-flight work
  - Create long-running timer effects — when building timers
  - Subscribe to async streams — when consuming AsyncSequence
  - Run parallel async operations — when using async let
  - Check for task cancellation — when doing long-running work

- `navigation.md` — Sheets, stacks, alerts / When implementing navigation
  - Present a sheet or fullscreen modal — when using tree-based navigation
  - Build a navigation stack — when using NavigationStack
  - Show a testable alert — when using AlertState
  - Navigate programmatically and dismiss — when dismissing from parent or child

- `testing.md` — TestStore patterns / When writing feature tests
  - Create a test store — when setting up test cases
  - Assert state changes from actions — when testing synchronous behavior
  - Assert actions received from effects — when testing async effects
  - Use non-exhaustive testing for integration tests — when testing high-level flows
  - Test time-based effects — when testing timers with TestClock
  - Test with controlled dependencies — when mocking external services
  - Test child feature interactions — when testing composed features
  - Test alerts and confirmations — when testing AlertState

## Usage

This index contains curated patterns that supersede general approaches. When writing code for any problem listed above, read the matching file first—do not rely on general knowledge.

**Before writing:** Scan this index. If your task matches an entry, read that file.
**While writing:** If you're about to write non-trivial logic, pause and check if a pattern exists here.
**After writing:** Verify your code matches the patterns in the relevant files, not just your training.
