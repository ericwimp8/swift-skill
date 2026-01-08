---
name: swift-development
description: Modern Swift 6.2 and iOS 26 development patterns. Use when writing Swift code with concurrency, actors, async/await, or targeting iOS 26 features like Foundation Models and Liquid Glass.
---

# Swift Development

## File Index

Each file covers a concern. Format: What it is / When to use it.

- `swift-6.2-features.md` — Swift 6.2 language additions / When using default isolation, InlineArray, Span, or new task APIs
  - Enable default MainActor isolation for a module — when setting up UI modules without annotation overhead
  - Opt code into background execution — when using @concurrent for non-main-thread work
  - Use fixed-size stack-allocated arrays — when needing InlineArray for performance-critical code
  - Write descriptive test names with raw identifiers — when writing Swift Testing tests with readable names
  - Start task execution immediately — when using Task.immediate to avoid scheduler hop
  - Name tasks for debugging — when adding task names for debuggability

- `ios-26-features.md` — iOS 26 SDK features / When using Foundation Models, Liquid Glass, or new UIKit APIs
  - Use on-device AI for text generation — when integrating LanguageModelSession
  - Generate structured output from AI — when using @Generable for type-safe AI responses
  - Create AI tools for agentic workflows — when implementing Tool protocol for function calling
  - Apply Liquid Glass styling — when styling components for iOS 26
  - Use Observable in UIKit without manual invalidation — when using updateProperties() lifecycle
  - UIScene lifecycle is required — when checking iOS 26 app lifecycle requirements

- `strict-concurrency.md` — Data race prevention / When fixing concurrency warnings or designing thread-safe code
  - Enable strict concurrency checking — when configuring Swift 6 mode in Package.swift
  - Mark types safe for concurrent access — when making types Sendable
  - Provide your own synchronization — when using @unchecked Sendable with manual locking
  - Protect mutable state with actors — when designing actors for shared state
  - Handle actor reentrancy — when state may change during await in actors
  - Ensure main thread execution — when using @MainActor for UI code
  - Fix common concurrency warnings — when resolving specific compiler errors

- `async-await-patterns.md` — Async programming patterns / When writing async functions, task groups, or bridging callbacks
  - Run fixed operations concurrently — when using async let for parallel work
  - Process dynamic collections concurrently — when using TaskGroup for variable parallelism
  - Throttle concurrent operations — when limiting active tasks to avoid resource exhaustion
  - Create custom async sequences — when bridging callbacks with AsyncStream
  - Convert completion handlers to async — when using withCheckedThrowingContinuation
  - Choose the right concurrency primitive — when deciding between async let, TaskGroup, actors

## Usage

This index contains curated patterns that supersede general approaches. When writing code for any problem listed above, read the matching file first—do not rely on general knowledge.

**Before writing:** Scan this index. If your task matches an entry, read that file.
**While writing:** If you're about to write non-trivial logic, pause and check if a pattern exists here.
**After writing:** Verify your code matches the patterns in the relevant files, not just your training.
