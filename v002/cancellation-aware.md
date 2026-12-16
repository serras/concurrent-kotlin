# Cancellation-aware coroutines

<!-- TOC -->
* [Cancellation-aware coroutines](#cancellation-aware-coroutines)
    * [`suspend` with cancellation](#suspend-with-cancellation)
    * [Finalizers](#finalizers)
<!-- TOC -->

During an internal investigation about the developer experience around coroutines, one of the main findings was how difficult is to deal with cancellation correctly.
Even the documentation is divided, whereas the coroutines guide suggests [rethrowing it](https://kotlinlang.org/docs/coroutines-cancellation.html#cancel-coroutines), and the [coroutines video](https://www.youtube.com/watch?v=2kkvXR-J45E&t=7829s) talks about using `e.ensureActive()`. This proposal deals with the problem by hiding it altogether -- in the same way that developers no longer need to worry about the Singleton pattern because `object` hides it.

In a [previous iteration](../v001/spec.md) it was tried to use temporal logic to model the cancellation protocol. However, this approach remains (1) very complex for any tool to handle, and more importantly (2) too complex for developers to understand what the problems are and how to fix them.

## `suspend` with cancellation

The core idea is simple: introduce a new form of `suspend` that makes `try`/`catch` blocks behave as expected. In particular, for every `catch` block that may potentially receive a `CancellationException`, the compiler automatically inserts a `ensureActive()` call.

```kotlin
suspend[cancel] fun foo() {
  try {
    ...
  } catch (e: MyThingException) {
    ...
  } catch (e: IllegalStateException) {
    ...
  }
}

// transforms to
suspend fun foo() {
  try {
    ...
  } catch (e: MyThingException) {
    ...
  } catch (e: IllegalStateException) {
    if (e is CancellationException) e.ensureActive()
    ...
  }
}
```

Furthermore, we introduce a new kind of block to handle cancellations explicitly (and optionally, forbid having `catch` blocks that may receive only `CancellationException` or any of its subclasses). This catch would rethrow the `CancellationException` automatically, unless you use `break` to stop the propagation.

```kotlin
suspend[cancel] fun bar() {
  try {
    ...
  } cancel (e) {
    // observability
    metrics.publish(BarWasSuspended(e))
    // undo partial work
    removePartialDownload()
  }
}
```

> [!NOTE]
> It seems that in these cases we actually need to wrap the whole block in `NonCancellable` in the generated code, or otherwise any `suspend` function would rethrow the `CancellationException` automatically. Doing so removes one more footgun from the coroutines protocol.

## Finalizers

In practice, most usages of `NonCancellable` are related to cleaning up or unlocking resources, and appear in `finally` blocks. Instead of making the developers aware of the intricacies, we could provide a more high-level API (similar to [Arrow's Resource](https://arrow-kt.io/learn/coroutines/resource-safety/)), on top of a lower-level API baked into coroutines.

The core of this API would be the following function that attaches a finalizer to the current coroutine scope. The runtime itself will ensure that every finalizer is executed, in reverse order of attachment.

```kotlin
fun CoroutineScope.onRelease(release: suspend (ExitCase) -> Unit)

interface ExitCase {
  data object Completed : ExitCase
  data class Cancelled internal constructor(val reason: CancellationException) : ExitCase
  data class Failure internal constructor(val reason: Throwable) : ExitCase
}
```

This approach also provides more flexibility that `finally` (and even `cancel`), since it's much easier to attach finalizers at different points in time.

_Ensuring closing a resource_. This is the original usage pattern for Arrow's Resource. Note that if acquiring the resource fails, the finalizer is never attached, so no release is attempted.

```kotlin
suspend fun <A : AutoCloseable> CoroutineScope.autoCloseable(
  closingDispatcher: CoroutineDispatcher = IODispatcher,
  acquire: suspend () -> A,
): A = withContext(NonCancellable) {
  val s = acquire()
  onRelease { withContext(closingDispatcher) { s.close() } }
  s
}

suspend fun loadConfig() {
  val file = autoCloseable { File("config.json").reader() }
}
```

_Observability when cancelling_. The code above in which we observe the cancellation could also be rewritten using `onRelease`.

```kotlin
suspend fun CoroutineScope.onCancel(
  block: suspend () -> Unit
) = onRelease { if (it is ExitCase.Cancelled) block() }

suspend fun bar() {
  onCancel { metrics.publish(BarWasSuspended(e)) }
}
```
