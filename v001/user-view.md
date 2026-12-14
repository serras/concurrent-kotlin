# User-centric view

We focus on several concurrency problems, giving solutions based on a combination of:

* Tracking "phantom" Boolean properties,  
* Contracts extended with temporal logic connectives,  
* Mutual exclusion, also taken into account for exclusive capture,  
* Ad-hoc checks for common properties.

> [!NOTE]
> This document uses invented syntax for tracked properties and contracts.
> This would be different in the first prototype (most surely, using annotations).

<!-- TOC -->
* [User-centric view](#user-centric-view)
    * [Temporal logic in Kotlin](#temporal-logic-in-kotlin)
    * [Closed references](#closed-references)
    * [Mutual exclusion](#mutual-exclusion)
    * [Mutually excluded capture](#mutually-excluded-capture)
    * [Lambda capture tracking](#lambda-capture-tracking)
    * [Summary of checks](#summary-of-checks)
<!-- TOC -->

## Temporal logic in Kotlin

Temporal Logic (in particular, [LTL](https://en.wikipedia.org/wiki/Linear_temporal_logic)) extends the usual propositional logic with a notion of steps in a path. By default, a formula should be read as talking about the “current state”.

* *next P* means that formula *P* is true in the next step,  
* *eventually P* means that formula *P* is true from a certain point in the path, that is, *P* is true in all steps until the end,  
* *always P* means that formula *P* holds for this and all remaining steps.

By combining formulae, we can express other temporal properties. For example, we could express “once P becomes true, it stays true for the rest of the execution” as *P implies always(P)* – for every potential step, if P is true in the current step, P is true in all the next step.

The core idea of this proposal is to equate “steps” in a temporal logic sense with “nodes” in the Control Flow Graph. In a contract, the “current step” marks the beginning of the callable, and the “next step” refers to the state after the execution of the callable.

```kotlin
fun Mutex.unlock() {
  contract {
    requires(this.lockedHere)  // should be locked to call this function
    next(!this.lockedHere)     // after execution, it is no longer locked
  }
}
```

## Closed references

Here's a potential definition of AutoCloseable based on temporal logic. Some notes:

* The *stays(...)* indicates that once the resource is closed, it stays closed for the rest of the execution.
* The *always(...)* indicates something that is true in all the execution paths.
* The *dropped(this)* indicates that the reference should no longer be accessed.
* The *requires(...)* marks something to be proved by the system. Using the definition above, this means that the a file must be closed before going out of scope.

```kotlin
interface AutoCloseable {
  @Tracked val closed: Boolean

  contract {
    stays(this.closed)
    always(this.closed implies dropped(this))
  }

  fun close() {
    contract { next(this.closed) }
  }
}

fun <R: AutoCloseable, A> R.use(block: (R) -> A): A {
  contract {
    requires(!this.closed)
    next(this.closed)
  }
}

interface File : AutoCloseable {
  contract {
    requires(eventually(this.closed))
  }
}
```

Note that in this case the stability formula is very important to understand what happens when we hand over a resource to another callable. By default, we cannot make any assumptions about the next step – anything could have changed – but if we know it has been closed before, the new callable cannot have "gone back".

> [!WARNING]
> Some `AutoCloseable` implementors, such as [`ByteArrayInputStream`](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayInputStream.html) are actually fine to be used after closing.
> This means we may need to move some of the contracts to classes themselves, but the point stands.

## Mutual exclusion

The previous example doesn't show anything about concurrency, only introduces a few temporal logic primitives. To account for concurrency, we should also consider potential *interleavings* of execution; for example, a member property may change between two nodes in the CFG. In order to prove anything about the code, we introduce two new concepts:

* *Mutual exclusion* properties may only be true in one of the paths in a potential interleaving, reducing the potential unexpected changes.  
* Knowledge of capturing / potential access to a value. If a value is not accessible by a particular path of execution, it cannot make any changes. This is quite close to ownership and capturing restrictions.

Let's see how we would model a Mutex,

```kotlin
interface Mutex {
  @Tracked @MutualExclusion val lockedHere: Boolean
  
  fun tryLock(): Boolean {
    contract { 
      returns(true)  implies next(this.lockedHere)
      returns(false) implies next(!this.lockedHere)
    }
  }
    
  fun lock() {
    contract { next(this.lockedHere) }
  }

  fun unlock() {
    contract { 
      requires(this.lockedHere)
      next(!lock.lockedHere)
    }
  }
    
  fun <A> withLock(block: () -> A) {
    contract {
      this.lockedHere holdsIn block
    }
  }
}
```

Now we can use this lock in a contract for a property (let's assume for a moment we have contracts for properties that apply for both getter and setter). The *guardedBy* contract introduces the requirement of the property to be true – but it must always refer to a *mutual exclusion* property.

```kotlin
class Counter {
  val lock: Lock
  var count: Int {
    contract { guardedBy(lock.lockedHere) }
  }
}
```

Now we can ensure that an increment function takes the lock,

```kotlin
class Counter {
  // ...
  fun incrementWrong() {
    count = count + 1  // error: 'lock.isLocked' is not true
  }

  fun incrementOk() = lock.withLock {
    // here 'lock.isLocked' is true
    count = count + 1  // all requirements are satisfied
  }

  // this does not alleviate "check, then act" problems
  fun incrementAlsoOk() {
    val now = lock.withLock { count }
    lock.withLock { count = now + 1 }
  }
}
```

Note: following ErrorProne we can do a very simple [ThreadSafe](https://errorprone.info/api/latest/com/google/errorprone/annotations/ThreadSafe.html) check that ensures that every property with a backing field is guarded by some *mutual\_exclusion* property.

## Mutually excluded capture

Let's consider the poster child of concurrency problem,

```kotlin
var x = 0
for (i in 0 .. 1000) {
  launch { x = x + 1 }
}
```

We propose that this should be rejected by a simple capturing/borrowing mechanism: the "first lambda" is capturing the *x* exclusively (since it's not a calls-in-place), so the "next lambdas" can no longer do that.

```kotlin
var x = 0
for (i in 0 .. 1000) {
  launch { x = x + 1 /* 'x' cannot be exclusively captured */ }
}
```

Mutual exclusion gives us the solution to this problem: if we promise to guard every access to x by a lock, then capturing should be allowed – since we know access only happens when the lock is locked, and this ensures mutual exclusion.

```kotlin
val lock = Mutex()
var x = 0 contract { guardedBy(lock.lockedHere) }
for (i in 0 .. 1000) {
  launch { // 'x' is captured with its requirement
    lock.withLock { x = x + 1 }
  }
}
```

There's one tiny detail for this solution to work: we need to know that a reference to a mutex (semaphore, atomic reference) is safe to capture or “concurrency safe”. We could use some simple annotation mechanism for this.

**Relation to other languages.**

* Mutual exclusion properties could be seen as “witnesses” for lifetimes.  
* In Swift we have actors for which atomicity of operations is ensured by the runtime. This proposal allows you to use any existing concurrency primitive, instead of baking a particular one.

**Synchronization.** In the JVM every object holds a monitor. We can model such feature by adding a tracked property to `Any`,

```kotlin
class Any {
  @Tracked @MutualExclusion val synchronizedHere: Boolean
}
```

**Unsafe lock.** There should be a special “unsafe lock” that actually makes no check, but allows you to mark that you know what you're doing.

```kotlin
@ConcurrencySafe
class Unsafe {
  @Tracked @MutualExclusion val lockedHere: Boolean
  contract { always(this.lockedHere) }
}

// now use it to drop any messages
var x = 0 contract { guardedBy(Unsafe().lockedHere) }
for (i in 1 .. 10) {
  launch { // we can capture 'x' exclusively since we have a lock
    x++    // but the .isLocked is always true
  }
}
```

## Lambda capture tracking

In some cases we can guarantee that the captured variables are safe to use again. For example, after calling `join()` or `await()` inside a coroutine scope. We model this directly as a contract for capturing the entire environment of a lambda.

```kotlin
fun CoroutineScope.launch(block: () -> Unit): Job {
  contract { captures(block) }
}
```

Then we introduce a rule that says that whenever a value is dropped, the analysis drops all the captures from the lambda which was referenced in the call to `launch`.

```kotlin
fun Job.join(): Unit {
  contract { next(dropped(this)) }
}
```

And finally, we can tie where things are dropped to the `CoroutineScope` itself. Unfortunately, for this we would need to introduce additional ways to refer to receivers, arguments, and results of functions.

```kotlin
fun <A> coroutineScope(block: CoroutineScope.() -> A): A {
  contract { next(dropped(receiverOf(block)))}
}

fun CoroutineScope.launch(block: () -> Unit): Job {
  contract { 
    resultCaptures(block)
    always(dropped(this@launch) implies dropped(result()))
  }
}
```

This means the following code is now OK,

```kotlin
var x: Int = 0
val job1 = launch { x++ /* captures 'x' */ }  // job1 captures this lambda
job1.join()  // job1 is dropped => 'x' is no longer captured
val job2 = launch { x++ /* 'x' can be captured again */ }
```

## Summary of checks

* Every formula with an *eventually* must be true before the variable goes out of scope.  
* You should not use a reference `r` if *drop(r)* is true.  
* If at some point there are two mutual exclusion properties being true, we signal a potential deadlock.