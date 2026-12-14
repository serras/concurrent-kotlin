# Critique

This document critiques the idea in `../user-view.md` and `v001/spec.md`. Places where the documents are merely unclear are in `unclear.md`.

The proposal's main strengths are that it reuses existing concurrency primitives, with no runtime model baked in, and that the `withLock` / `guardedBy` core is small and familiar from Error Prone. The problems below are about everything around that core.

The three most serious ones are:

- **Locks are the only recognised form of safety.** Most Kotlin code gets its safety from confinement, atomics or structured concurrency, and all of it would need the `Unsafe` escape hatch (section 3).
- **"Not in-place" is a poor proxy for "concurrent".** It flags a great deal of sequential code and misses races on object state (section 4).
- **Typestate without alias control.** The closed-resource analysis is either noisy or easy to bypass, depending on how escaping is treated (section 2).

## 1. Temporal logic is a heavy framing for what is checked

1. **The fragment in use is much smaller than LTL.** What the examples need is:
   - preconditions and postconditions (`requires`, `next`),
   - monotone flags (`P implies always(P)`),
   - scope-exit obligations (`requires(eventually(P))`),
   - lexically scoped facts (`holdsIn`).

   This is typestate plus a lockset analysis. Presenting it as temporal logic asks users to learn connectives whose meaning here differs from the textbook one.
2. **The checker cannot decide the logic it exposes.** A forward dataflow pass that keeps a conjunction of formulas per node and intersects at joins cannot evaluate general nested formulas. Either the grammar is restricted to the handful of supported shapes, or users will write formulas that are silently ignored.
3. **Contracts are trusted.** As with today's Kotlin contracts, a wrong `next(...)` or a wrong stability axiom makes everything downstream unsound without any diagnostic. Since the tracked properties are phantom, an implementation has nothing to be checked against.
4. **Phantom properties collide with real ones.** `Mutex.isLocked`, `Job.isActive` and `Channel.isClosedForSend` already exist, with runtime meanings that differ from "the current path knows this". Users will write `if (mutex.isLocked)` and expect the analysis to learn something from it.

## 2. Closed references

1. **Aliasing.** Kotlin has no ownership or uniqueness. The analysis sees only local aliases that the `Flow` knows about. A resource stored in a field, put in a collection, captured by a lambda or passed to a function is outside its view. Restricting the check to "known references" gives both missed bugs and false alarms.
2. **Ownership transfer is the normal case.** In `BufferedReader(FileReader(f)).use { }`, the inner reader is never closed directly. Either passing a value to a function discharges the obligation, in which case the check is trivially bypassed, or it does not, in which case every wrapper and builder is flagged.
3. **Long-lived resources are exempt.** Storing in a class property makes the value "not go out of scope". Resources owned by a class and closed in its own `close()` are the cases where leaks are hardest to spot by eye, and they are not covered.
4. **Putting the obligation on `AutoCloseable` is too broad.** Many implementors need no closing: `ByteArrayInputStream`, `StringWriter`, most `java.util.stream.Stream`s, `ExecutorService` since Java 19. Error Prone made `@MustBeClosed` opt-in per constructor or method for this reason.
5. **`closed implies dropped(this)` rejects common code.**
   - `StringWriter().also { w -> PrintWriter(w).use { … } }.toString()` reads after close.
   - `ByteArrayOutputStream.toByteArray()` after close is legal and common.
   - `Closeable.close()` is specified as idempotent, so a second call is valid.
   - Logging the resource, or removing it from a map after closing it, are accesses.
6. **Conditional and remote closing.** The intersection at joins loses facts in patterns such as `if (ownsStream) stream.close()` and `r?.close()`. These also do not fit:
   - closing in a separate cleanup function,
   - lifecycle pairs such as `onCreate` / `onDestroy`,
   - `invokeOnCompletion { r.close() }`,
   - closing all elements of a collection.
7. **Exceptions and cancellation.** Any call may throw, and any suspension point may throw `CancellationException`. There are two options, and both are poor:
   - If such exits are modelled, almost every resource not wrapped in `use` or `try`/`finally` is reported.
   - If they are not, `open(); work(); close()` passes, and the check gives assurance it has not earned. I believe the compiler's CFG does not have an exceptional edge per call, so this second outcome is the likely one.
8. **Joins hide use-after-close.** If a value is closed in one branch only, `dropped` does not survive the join, so a later use is accepted.

## 3. Mutual exclusion covers only one of Kotlin's usual patterns

The official guidance for shared mutable state in coroutines lists confinement and atomics alongside mutexes. The proposal recognises only locks.

| Pattern | Fit with the proposal |
|---|---|
| `Mutex.withLock { }` | Good. |
| `lock()` / `unlock()` with `try`/`finally` | Needs exceptional paths and non-lexical tracking. |
| `tryLock()` | Needs a conditional postcondition, which the grammar lacks. |
| `synchronized(obj) { }`, `@Synchronized` | The monitor is an arbitrary object with no tracked property. This is the most common JVM form. |
| `ReentrantReadWriteLock` | No distinction between read and write access. |
| `Condition.await()` | Releases the lock mid-block; the rule that preserves facts under the lock becomes wrong. |
| `Semaphore` with more than one permit | Not mutual exclusion, though listed as a primitive. |
| Main-thread or single-thread confinement (`Dispatchers.Main`, `limitedParallelism(1)`) | Not expressible. The dispatcher is a runtime value in the coroutine context. |
| `MutableStateFlow.update { }`, atomics | Safe by construction, but a captured `var` holding plain state is still flagged. |
| Actors and channels | Safety comes from ownership of the receiving coroutine; not expressible. |
| Structured concurrency (`coroutineScope { launch { } }` then use the result) | Safe after the scope ends; needs borrow lifetimes. |

Further points:

1. **Confinement is the default on Android and in UI code.** Two `viewModelScope.launch { state = … }` blocks are safe because both run on the main thread. They would be reported, and the only remedy is `Unsafe`. If the main remedy for the main use case is the escape hatch, the check will be switched off.
2. **Threads and coroutines are conflated.** Holding a thread-owned lock (`ReentrantLock`, `synchronized`) across a suspension point is a real bug, because the coroutine may resume on another thread. The "path" model cannot express it, and would accept `reentrantLock.withLock { delay(1); count++ }`.
3. **`guardedBy` guards the reference, not the object.** With `val items: MutableList<Int>` guarded by a lock, `lock.withLock { items }.add(1)` passes. The check-then-act case is acknowledged in the document, but this one is a plain data race that the analysis accepts.
4. **Lock identity.** `guardedBy(lock.isLocked)` relies on a stable path. These have no stable variable, so they cannot be tracked:
   - locks received as parameters,
   - `other.count`, which needs `other.lock`,
   - striped locks and per-key locks (`map.getOrPut(key) { Mutex() }`).
5. **Annotation burden across functions.** Every helper called under a lock needs `requires(lock.isLocked)`. Function types cannot carry requirements, so `val inc = { count++ }; lock.withLock(inc)` fails at the definition of `inc`. The same holds for callable references and for interface methods implemented under a lock.
6. **`holdsIn` and nested lambdas.** `lock.withLock { items.map { async { count++ } } }` must not consider the lock held inside `async`. The fact has to stop at non-in-place lambdas, which makes the rule harder to explain than "the lock holds in the block".

## 4. Borrowing

1. **Sequential code is flagged.** The spec states that "runs concurrently" is decided by in-place-ness alone. Many non-in-place lambdas are never concurrent:
   - `flow.onEach { count++ }.collect { sum += it }`,
   - `sequence { }` and `lazy { }` bodies,
   - two listeners that share a counter on the UI thread,
   - `launch { x++ }.join()` followed by another `launch { x++ }`,
   - tests that count callback invocations under `runTest`.
2. **Borrows never end.** Without lifetimes, the first capture freezes a variable for the rest of its scope. The common "launch children, wait for the scope, read the result" pattern needs the borrow to end with `coroutineScope { }`.
3. **The real races are on objects, not on local `var`s.** `val list = mutableListOf<Int>(); repeat(10) { launch { list.add(it) } }` is the bug users hit in practice. There are two possible rules:
   - Only `@ConcurrencySafe` types may be captured by several lambdas. Then every unannotated class in every library, including all Java classes, is rejected: `launch { repo.a() }; launch { repo.b() }` fails.
   - Unannotated `val`s may be shared. Then the example above is missed.

   The first choice requires annotating the ecosystem, and Swift's `Sendable` migration shows how costly that is.
4. **No conditional safety.** `List<T>` or `Pair<A, B>` is safe only if its arguments are. An annotation on the class cannot say that.
5. **Member state is out of reach.** In `class VM { var n = 0; fun f() { scope.launch { n++ }; scope.launch { n++ } } }` the lambdas capture `this`, not `n`. The check that would catch it is opt-in.
6. **Platforms.** Kotlin/JS is single-threaded. In common code the errors may be justified; in JS-only code they are noise.

## 5. Deadlock warning

1. **It reports all nested locking.** Nested locks with a consistent order are legitimate (the account-transfer example). A warning that fires on every such site will be suppressed wholesale.
2. **It misses real deadlocks.**
   - Re-acquiring a non-reentrant `Mutex` through a helper call.
   - Order inversion split across two functions.
   - `runBlocking` under a lock.

   All of these need interprocedural information that the analysis does not have.
3. **It is wrong for reentrant locks**, where holding the same lock twice is fine.
4. **It fires on any `withLock` in a program that uses `Unsafe`**, since `Unsafe.isLocked` is always true.

## 6. The unsafe lock

1. **One global witness.** All variables guarded by `Unsafe` count as guarded by the same property, so the fact-preservation rule applies across unrelated state.
2. **No reason is recorded.** "I know what I'm doing" covers main-thread confinement, test code and genuine hacks alike. Named confinement witnesses (a `MainThread` object, a per-actor token) would document intent and could later be checked.
3. **It breaks the meaning of `@MutualExclusion`,** which other rules rely on.

## 7. Engineering and adoption

1. **Fact loss between nodes.** The propagation rule drops every non-stable fact at every node. Either most checks fail on ordinary straight-line code, or an unstated framing rule is needed. That rule is the hard part of the design: it must know which values other coroutines can reach, which is the aliasing problem again.
2. **Stability.** Only stable values have a `DataFlowVariable`. A `var` holding a lock, properties with custom getters, delegated properties and properties from other modules cannot be tracked, and users will not understand why.
3. **Building on contracts.** Kotlin contracts are still experimental for user code, as far as I know. A richer contract language on top inherits their open questions on syntax, metadata, binary compatibility and verification. An annotation-based prototype would have to put formulas in strings.
4. **Prior art is not reused.** `@GuardedBy` exists in Error Prone, JSR-305 and AndroidX, and is already present in Java libraries. Recognising it would give coverage without new syntax, and the proposal does not say how the two relate.
5. **Compile-time cost.** A set of formulas with traces at every node, with a fixpoint for loops, is more expensive than current smart-cast flow. No bound is discussed.
6. **Migration.** The borrowing examples are marked as errors. A large amount of existing correct code would stop compiling. The proposal needs a staged plan: opt-in, then warning, then error.
7. **Error messages.** A diagnostic like "`mutex.isLocked` is not known to hold; trace: …" requires users to reason about the analysis and not about their program. The trace helps, but only if the framing rule is simple enough to predict.

## 8. Suggestions

1. Reduce the language to pre/postconditions, stable flags, scope-exit obligations and `holdsIn`, and name it typestate.
2. Make must-close opt-in per factory, not a property of `AutoCloseable`.
3. Treat confinement as a first-class witness next to locks, so that main-thread and single-thread dispatch do not need `Unsafe`.
4. Give borrows an end, at least at `join()` and at the end of structured scopes.
5. Decide the rule for unannotated types before anything else; it determines whether the borrowing check is usable.
6. Limit the deadlock warning to the same non-reentrant lock taken twice, and to inconsistent orders when both are visible.
