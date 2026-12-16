# Concurrent Kotlin

## Interesting resources

- Gemini's summary of [Kotlin's approaches to safe concurrency](https://gemini.google.com/share/d/1yOSPJg8yR-A-WhXARyFLGMKl612GZ9Hx?usp=sharing)

## Current version

This version builds on two ideas.

1. Cancellation-aware coroutines
    - [Idea](v002/cancellation-aware.md)
2. Guarded borrowing
    - [Idea](v002/guarded-borrowing.md)
    - [AI-based critique](v002/ai-review/001.md) (using Fable 5.2)
    - Similar approaches
        - [SafeJava](https://web.eecs.umich.edu/~bchandra/publications/phd.pdf)
        - [Race Free Java](https://cormacflanagan.com/papers/pldi00.pdf)

## Previous versions

- Version 001 (mid-December 2026)
    - [User-centric view](v001/user-view.md)
    - [Specification](v001/spec.md)