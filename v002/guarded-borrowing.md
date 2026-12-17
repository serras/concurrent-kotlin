# Guarded borrowing

<!-- TOC -->
* [Guarded borrowing](#guarded-borrowing)
    * [Mutexes](#mutexes)
    * [Safe for concurrency](#safe-for-concurrency)
    * [Mutual exclusion properties](#mutual-exclusion-properties)
    * [Capture and drop (and local?)](#capture-and-drop-and-local)
    * [Deadlocks](#deadlocks)
    * [Confinement](#confinement)
<!-- TOC -->

Let's re-imagine the [proposal for restricting capture of var](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0463-var-capture-in-escaping-lambdas.md) as a _borrowing_ mechanism (in the Rust) sense. In particular:

1. Introduces restrictions on borrowing are applied to not in-place lambdas, which works as a proxy for "potential later usage",

    ```kotlin
    var x: Int = 0
    launch { x++ /* borrows 'x' */ }
    launch { x++ /* error: 'x' is already borrowed */ }
    x++          /* error: 'x' is already borrowed */
    ```
   
2. Takes into consideration the (known) amount of times that a lambda is potentially run, by using information from loops and invocation kinds from the `callsInPlace` contract.

    ```kotlin
    var x: Int = 0
    for (i in 1 .. 10) {
      launch { x++ /* error: 'x' would be captured more than once */ }
    }
    ```

This definitely helps to avoid some concurrency problems, but provides **no simple recourse** to convincing the compiler that the usage is actually correct. That is the goal of guarded borrowing.

> To provide enough flexibility in the rules so that common **safe** concurrency patterns _in Kotlin_ are no longer flagged as problematic.

## Mutexes

One particular solution to the original problem is to introduce a lock,

```kotlin
val mutex = Mutex()
var x: Int = 0  // (*)

for (i in 1 .. 10) {
  launch {
    mutex.withLock { x++ }
  }
}
```

Here's where the **guarded** part of borrowing comes into action. The relationship between `x` and `mutex` is captured:

1. From that point on, borrowing is allowed for the property,
2. But any access to the property _requires_ `mutex` to be properly locked.

From the user point of view, all the need to do is change the line marked with `(*)` to:

```kotlin
var x: Int = 0 contract { guardedBy(mutex.locked) } // (*)
```

Note that the second condition is quite important to reject this (incorrect) example:

```kotlin
for (i in 1 .. 10) {
  launch { /* borrows 'x' guarded by mutex.locked */
    x++    /* error: access to 'x' requires mutex.locked */
  }
}
```

> [!NOTE]
> This idea is inspired by [ThreadSafe](https://errorprone.info/api/latest/com/google/errorprone/annotations/ThreadSafe.html) from Error Prone.


Guarding is not only useful for borrowing, it also allows checking the concurrent behavior of member properties. For example, 

```kotlin
class Counter {
  val lock: Mutex = Mutex()
    
  var count: Int = 0
    contract { guardedBy(lock.locked) }
    
  fun incrementWrong() {
    count = count + 1  // error: access to 'count' requires 'lock.locked'
  }

  fun incrementOk() = lock.withLock {
    // here 'lock.isLocked' should be true true
    count = count + 1  // all requirements are satisfied
  }

  // this does not alleviate "check, then act" problems
  fun incrementAlsoOk() {
    val now = lock.withLock { count }
    lock.withLock { count = now + 1 }
  }
}
```

Similarly, the contract language allows us to require that certain methods are only called in a guarded context.

```kotlin
class Counter {
  private fun apply(block: (Int) -> Int) {
    contract { guardedBy(lock.locked) }
    count = block(count)  // all requirements are satisfied
  }
  
  fun incrementUsingApply() = lock.withLock { apply { it + 1 } }
}
```

## Safe for concurrency

Before moving on, we need to acknowledge one elephant in the room. The mutex itself is being borrowed and accessed without any further complication: how is that possible? The fix here is to mark that class as "safe for concurrency". Such a category should include:

* Concurrency primitives, such as mutexes, semaphores, and atomics,
* Primitives, like numbers and strings,
* Value classes, and data classes without any mutable backing field.

```kotlin
@SafeForConcurrency
interface Mutex { ... }
```

> [!NOTE]
> This notion is close related to the [`Send` and `Sync` traits](https://doc.rust-lang.org/nomicon/send-and-sync.html) in Rust.

Extending the set of "safe for concurrency" types would be very important. For example, if we know that all `@Repository`-annotated types in Hibernate are safe for concurrency, then access to them doesn't require any further checks from the compiler.

## Mutual exclusion properties

The next question is how `Mutex` itself is defined. There are three extensions we need in Kotlin to be able to model the behavior:

- **Tracked properties**: Boolean (for now) properties that the compiler tracks at every stage of execution. Those properties are not _stable_, it is possible for them to have contradictory values at different points in time,
- **Pre-conditions**: formulas that must be true to be able to call the function,
- **`after` and `always`**: small bits of [temporal logic](https://en.wikipedia.org/wiki/Linear_temporal_logic) that indicates the state of a tracked property _after_ the call has finished, or _always_ during some execution path.

```kotlin
interface Mutex {
  @Tracked @MutualExclusion val locked: Boolean
  
  fun tryLock(): Boolean {
    contract { 
      returns(true)  implies after(this.locked)
      returns(false) implies after(!this.locked)
    }
  }
    
  fun lock() {
    contract { after(this.locked) }
  }

  fun unlock() {
    contract { 
      requires(this.locked)
      after(!this.locked)
    }
  }
    
  fun <A> withLock(block: () -> A) {
    contract {
      always(this.locked) holdsIn block
    }
  }
}
```

**Mutual exclusion.** The additional annotation tells the compiler that the property may only be true in a single thread at a time, and that it stays true unless explicitly unlocked. Those are important bits for the temporal logic to work with.

**Multiple locks.** One fair question is why we need to track a property instead of guarding by the mutex itself (this is what Error Prone does, for example). The first reason is that some concurrency primitives come with different kinds of locks (like read vs. write), and we want this proposal to account for that possibility. 

The second reason is that in the JVM _every_ object already comes with a monitor, and we need to distinguish between which of the locks have been taken.

```kotlin
class Any {
  // holds inside a 'syncronized(this)' block
  @Tracked @MutualExclusion val synchronized: Boolean
}
```

**Being locked is not borrowed.** One interesting observation is that the property that a lock is taken should not be kept inside not in-place lambdas, since we cannot control when they would be executed.

```kotlin
lock.withLock {
  launch { x++ /* error: access to 'x' requires mutex.locked */ }
}
```

## Capture and drop (and local?)

Unfortunately, this approach to borrowing may turn into hostage. For example, the following piece of code would be rejected, even though there's no potential concurrency issue.

```kotlin
var x = 0
val job1 = launch { x++ }
job1.join()
val job2 = launch { x++ }
job2.join()
```

There are two pieces of information needed for the compiler to reason about this code:

1. The relationship between `job1` and the lambda passed to the `launch` above,
2. That `join` effectively executes the lambda, so it's safe to drop all borrowed variables.

```kotlin
fun CoroutineScope.launch(block: () -> Unit): Job {
  contract { resultCaptures(block) }
}

fun Job.join(): Unit {
  contract { after(dropped(this)) }
}
```

With the contracts above, the compiler keeps the link between `job1` and the first `{ x++ }`. Then, after the call to `join` we know that `job1` is _dropped_, which in turns triggers the release of any borrowed variables -- exactly those in the linked lambda.

**More contracts.** Depending on how far we want to go, we can also add contracts to track the relationship between coroutine scopes and their parents,

```kotlin
fun <A> coroutineScope(block: CoroutineScope.() -> A): A {
  contract { after(dropped(receiverOf(block)))}
}

fun CoroutineScope.launch(block: () -> Unit): Job {
  contract { 
    resultCaptures(block)
    dropped(this@launch) implies droppedResult()
  }
}
```

**Relation to `local`.** The receiver in the lambda for `coroutineScope` has a very clear lifetime: it must be created within the `coroutineScope` function, and should not be used outside of it (since it's dropped). This is very close to the notion of locality,

```kotlin
fun <A> coroutineScope(block: (local CoroutineScope).() -> A): A { ... }
```

The key difference between `local` and `dropped` is that the latter allows us to decouple the usage of a value and its disposal. We see a similar pattern in other contexts:

- `withLock` for a mutex vs. `lock`/`unlock`,
- `use` for a resource vs. constructor/`close`.

## Deadlocks

Knowing which properties are mutually exclusive can serve as a simple check for _deadlocks_. If at some point in the program two or more `@MutualExclusion` properties are known to be true, the compiler should report the potential for deadlock (except for taking the same lock when it's reentrant).

[Previous](https://web.eecs.umich.edu/~bchandra/publications/phd.pdf) [research](https://cormacflanagan.com/papers/pldi00.pdf) has identified that such check may be too simplistic, introducing notions like _lock levels_ to understand how locks should be taken. Such a tree could be represented as locks guarded by locks.

```kotlin
class ReadWriteLock {
  val readLock: Mutex
  val writeLock: Mutex
    contract { guardedBy(readLock) }
}
```

## Confinement

A missing piece in this puzzle is how to deal with _confinement_, another of the common approaches to safe concurrency in Kotlin. In short, confinement means ensuring that only one single task may progress at a time, usually by means of a specialized dispatcher.

- In Android world, using `viewModelScope` usually ends in `Dispatchers.Main`, which guarantees confinement.
- In a more generic setting, `.limitedParallelism(1)` produces the same result.

One potential approach is to make `confined` a tracked property of `Dispatcher`, and use it to guard concurrent state.

```kotlin
class AppScope : ViewModel() {
  val state: ... 
    contract { guardedBy(Dispatchers.Main.confined) }
}
```

We then need to add enough types and contracts so that `viewModelScope.launch` sets this tracked property (in a similar way to `withLock` setting `locked`). This is made a bit more complex from the fact that dispatchers are very hidden inside the `CoroutineScope`.
