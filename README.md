# Concurrent Kotlin

> Make Kotlin code safer when using concurrent resources,
> integrating with the idioms already used in the ecosystem.

## Interesting resources

- [Kotlin's approaches to safe concurrency](https://gemini.google.com/share/d/1yOSPJg8yR-A-WhXARyFLGMKl612GZ9Hx?usp=sharing) (summary by Gemini)
- [Prevent race conditions in coroutines](https://typealias.com/articles/prevent-race-conditions-in-coroutines/)
- [Information about `ViewModel`s](https://androidengineers.substack.com/p/viewmodelscope-internals-a-deep-dive)

## Current version

This version builds on two ideas.

1. [Cancellation-aware coroutines](v002/cancellation-aware.md)
2. [Guarded borrowing](v002/guarded-borrowing.md)
    - References: [SafeJava](https://web.eecs.umich.edu/~bchandra/publications/phd.pdf), [Race Free Java](https://cormacflanagan.com/papers/pldi00.pdf)

### AI-based critiques

1. [Guarded borrowing](v002/ai-review/001.md) (using Fable 5.2)
2. [Entire idea](v002/ai-review/002.md) (using Fable 5.2)

## Previous versions

- Version 001 (mid-December 2026)
    - [User-centric view](v001/user-view.md)
    - [Specification](v001/spec.md)