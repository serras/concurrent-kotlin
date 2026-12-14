# Specification

<!-- TOC -->
* [Specification](#specification)
  * [Generalities](#generalities)
  * [Out of scope, dropped references and _eventually_](#out-of-scope-dropped-references-and-_eventually_)
  * [Mutual exclusion](#mutual-exclusion)
    * [Borrowing](#borrowing)
    * [Safe for concurrency](#safe-for-concurrency)
    * [Deadlocks](#deadlocks)
<!-- TOC -->

For each class and callable we have a temporal contract, that defines:

* Requirements that should hold at the moment the callable is called or the class is constructed.  
* Formulas that are known to hold – those should be taken as axioms.

At the beginning, temporal formulas should come from this very restricted language. In general, we could extend this to a bigger LTL subset. For example, `stays(P)` could be rewritten as `always(P implies next(P))` or `P implies always(P)`.

```kotlin
trackedProperty ::= variable.property

atomic          ::= trackedProperty | ! trackedProperty
                  | dropped(variable)

requirement     ::= atomic
                  | eventually(atomic)

assumption      ::= next(atomic)
                  | always(holds)
                  | atomic implies holds
                  | atomic holdsIn variable

contract ::= requires(requirement)       # requires
           | stays(atomic)               # stability
           | assumption                  # assumptions / axioms
           | guardedBy(trackedProperty)  # guarded by mutual exclusion
           | captures(variable)          # capture tracking
```

**Tracked properties.** The properties to which temporal formulas may refer are called tracked properties. Furthermore, the tracked property may be a "mutual exclusion" property, which marks the property as being true only in one potential path of the interleaving at the same time.

At this point we propose using annotations to mark this.

```kotlin
interface Mutex {
  @Tracked @MutualExclusion val lockedHere: Boolean
}
```

## Generalities

The analysis should be based on the Control Flow Graph created by the Kotlin compiler (as one or more additional checkers).

* Additional information should be kept on each node, as a list of temporal formulas which are implicitly in conjunction.
  * There should be a list of formulas that _hold_ and formulas that are still _ required_ to prove.
* Variables should refer to `DataFlowVariable`, reusing the names that the Kotlin compiler has used.  
* In particular, all information in the `Flow` – including smart casting and alias information – should be taken into consideration.
  * They should be considered as having an implicit `always` operator around them.  
* In order to give better error messages, the analysis should track the origin of a particular formula (as a list of nodes) – we call this the trace. 

For non-union nodes (like function calls), the new information for a node should be derived from the previous node:
* Take the formulas in the previous state, and check that all requirements of the class or callable are satisfied.  
* Add all the formulas that are known to hold after the constructor or callable ends.  
  * Those should be added with that node as the trace.  
* Take the formulas as the current state, and derive things that hold in the next state by applying the rules of temporal logic.  
  * For example, if the contract states that `P implies next(P)`, and `P` holds in the previous node, then `P` should also be present in the next node.  
  * For example, if `always(P)` holds in the previous node, then `always(P)` should also be present in the next node. Furthermore, `P` should also be added.
  * Things that are only known to happen in the previous state should not move to the next node (since it represents the next state).  
  * The trace should stay, since the origin of the node is somewhere else. When the new formula comes from applying the implication rule, take the trace from the antecedent.
* For any formulas that are still required to prove.
  * In general, if `P` is in the list of formulas that hold, this counts as proving the required one.
  * If `P` holds in some state, then `eventually(P)` also holds, so the latter can be removed.

For union nodes (like the result of a `when` or `if`), the new information should approximate the disjunction of the known information.
* Keep formulas that appear in all nodes flowing to it.
* If an atomic formula representing a property `P` or its negation appears in at least one branch, and we know that *stays(P)* holds, then keep that one.
* The trace for each formula should be the union of the traces from each of the joined nodes.

At each point, you also need to keep track of whether the same piece of code may be run less than once, once, or any amount of times. For this take into consideration backedges (like the ones created by loops) and the *callsInPlace* invocation kind information.

The *holdsIn* contracts should be handled in the same way as currently is done by the compiler. In particular, the first argument `P` should be added as *always(P)* to the list of formulas that hold.

## Out of scope, dropped references and _eventually_

The analysis should track when a value may no longer be reference in a particular scope:

* Because the scope where it was created ends.  
* Because the variable where it was stored gets a new value.  
* There's always a possibility for a value to be saved once you pass it into a function. However, this check should only consider known references.

Returning a value from a function, or storing it in an outer scope (including the enclosing class or the top-level scopes) makes it not go out of scope for the purpose of this analysis.

**Required _eventually_.** If a variable goes out of scope, this is the last moment in which a formula of the form *eventually P* can be checked. If this is not the case, the analysis should give an error.

**Dropping.** Whenever we have a property of the form *dropped(v)*, any access to value *v* should be rejected. The error message should contain the trace to pinpoint the place in which the dropping originates from.

## Mutual exclusion

Whenever we try to access (or change) a variable guarded by `P`, the atomic formula representing `P` should be true. In that sense, it works as an additional requirement to the function.

Furthermore, all formulas referring to variables guarded by the same `P`, and which are not referenced by the current node, are taken as is to the next step. This encodes the idea that anything under the same mutual exclusion tracked property may only change in the current execution sequence.

Note that in private functions it makes sense to own a lock as a *prerequisite* of the function, so that we can ensure that they are only called in such an environment.

### Capture

This part builds upon the [proposal for restricting capture of var](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0463-var-capture-in-escaping-lambdas.md). In particular, we rework most of those rules as borrowing rules. The core idea is that any variable used in a not in-place lambda must be capture by the lambda, and a value should not be captured by more than one lambda at the same time.

* The analysis should take into consideration the amount of times that the not in-place lambda may be run at a particular point. For example, `launch` inside a `for` loop should count as potentially several concurrent executions.
* Capture is based solely on the in-place requirement of the function, not on whether there's some actual concurrency there. For example, `flow.onEach { count++ }` needs to capture `count`.

As an example, the following two examples should be flagged.

```kotlin
// example 1
var x: Int = 0
launch { x++ /* captures 'x' */ }
launch { x++ /* error: 'x' is already captured */ }

// example 2
var x: Int = 0
for (i in 1 .. 10) {
  launch { x++ /* error: 'x' would be captured more than once */ }
}
```

However, if a variable is guarded by a mutual exclusion tracked property, we allow capture by more than one lambda at the same time.

```kotlin
val mutex = Mutex()
var x: Int = 0 contract { guardedBy(mutex.lockedHere) }

// example 3a
for (i in 1 .. 10) {
  launch { /* captures 'x' guarded by mutex.lockedHere */
    x++    /* error: access to 'x' requires mutex.lockedHere */
  }
}

// example 3b
for (i in 1 .. 10) {
  launch {  /* captures 'x' guarded by mutex.lockedHere */
    mutex.withLock { x++ /* ok */ }
  }
}
```

**Lambda capture tracking**.
Whenever there's a call to a function with a `captures` contract, the analysis should keep track of the relation between the result of the function, and the lambda (or lambdas) passed as arguments. Then, whenever the resulting value is dropped, the analysis should free all capture variables.

**Mutual exclusion properties.**
Even though it's possible to capture the mutex itself, the formulas asserting that the lock is taken in the current point of execution should be dropped. For example,

```kotlin
mutex.withLock { // here 'mutex.lockedHere' is true
  launch {       // here 'mutex.lockedHere' is unknown (dropped from the know formulas)
    x++          // error: access to 'x' requires mutex.lockedHere
  }
}
```

### Safe for concurrency

If a class/interface is marked as such, then it's allowed to capture a non-mutable reference to it multiple times (without restriction). Those should include:

* Concurrency primitives, such as mutexes, semaphores, and atomics,  
* Primitives, like numbers and strings,  
* Value classes, and data classes without any mutable backing field.

```kotlin
@ConcurrencySafe
interface Mutex { ... }
```

It should be possible to mark any class/interface with this annotation, but the compiler doesn't make any additional check to ensure it.  We could give a warning for any *var* with a backing field which is not guarded by any mutual exclusion tracked property.

### Deadlocks

If the analysis detects that two mutual exclusion tracked properties are true at the same time, it should warn the user about a potential deadlock.
