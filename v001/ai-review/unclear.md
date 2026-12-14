# Unclear and contradictory points

This document lists places where `../user-view.md` and `v001/spec.md` are ambiguous, incomplete, or disagree with each other. It does not judge the idea itself; that is in `critique.md`.

Items marked **(contradiction)** are places where two statements cannot both be true. The rest are gaps or ambiguities.

## 1. Temporal logic vocabulary

1. **Definition of *eventually* (contradiction with LTL).** `../user-view.md` defines *eventually P* as "P is true from a certain point in the path, that is, P is true in all steps until the end". In LTL, *eventually P* only says P holds at some later step; the definition given is "eventually always". The spec then checks it as "P should hold in the state right before the corresponding scope ends", which is a third reading. The three coincide only for properties that are also stable.
2. **Definition of *always*.** The sentence "*always P* means that formula *P* for all remaining steps" is missing its verb. It is also unclear whether "remaining" includes the current step. The spec's rule "extend `always(P)` to `P and always(P)`" can be read either as a consequence of the definition or as an addition to it.
3. **What a "step" is (contradiction).** "Steps" are equated with CFG nodes, but in a contract "next step" means "after the callable has executed", which spans many nodes. The spec's own example `P implies next(P)` is used in the node-by-node sense. It is not stated which reading applies where, or whether `next` in a contract and `next` in the propagation rules are the same connective.
4. **Scope of class-level formulas.** `this.closed implies always(this.closed)` is explained as "for every potential step, if P is true in the current step…". As written, the formula only talks about the current state; the "for every step" reading requires an implicit outer `always`. The spec only mentions an implicit `always` in a sentence whose subject ("They") is ambiguous: it may refer to smart-cast information, to all `Flow` information, or to the formulas.
5. **`next` on abnormal exit.** Nothing says whether `next(P)` holds when the callable throws or is cancelled, for example `close()` failing, or `use` when `block` throws.
6. **Nesting.** The grammar allows arbitrary nesting, such as `next(eventually(P))` or `eventually(P) implies Q`, but rules are given only for a few shapes. It is unclear whether the other shapes are rejected or have a meaning.

## 2. Contract language

1. **Grammar does not cover the examples (contradiction).** The "very restricted language" in `../spec.md` lacks constructs that both documents use:
   - negation (`requires(!this.closed)`, `next(!this.isLocked)`),
   - `requires(...)`,
   - `guardedBy(...)`,
   - paths longer than `variable.property` (`lock.isLocked` inside `Counter` is `this.lock.isLocked`).
2. **`dropped` argument (contradiction).** The grammar says `dropped(property)`, the example uses `dropped(this)`, the spec text says `dropped(v)` for a value `v`, and the summary speaks of "a property marked as drops".
3. **Two meanings of `requires`.** In `unlock`, `requires(this.isLocked)` is a precondition for the caller. In `AutoCloseable`, `requires(eventually(this.closed))` is an obligation discharged at scope exit. The spec describes requirements only as things "that should hold at the moment the callable is called or the class is constructed", which does not fit the second use.
4. **Axioms versus obligations.** Bare formulas are "taken as axioms", and `requires` is "something to be proved by the system". It is not said whether a function's `next(...)` is verified against its body or trusted. No example has a body, and there is no operation that sets a tracked property, so it is unclear how an implementation of `close()` would establish `closed`.
5. **`holdsIn` is never defined.** For `this.isLocked holdsIn block`, the documents do not say:
   - whether the property holds at entry to the block or throughout it,
   - what happens if the block calls `unlock()`,
   - what is known about `isLocked` before and after `withLock`,
   - whether it extends into non-in-place lambdas nested in the block.
6. **`guardedBy` spelling and argument (contradiction).** Three forms appear: `guardedBy(lock.isLocked)`, `guarded(lock.isLocked)`, and `guardedBy(Unsafe)`, where the last takes an object and not a property.
7. **`guardedBy` semantics (contradiction).** `../user-view.md` says it "is equivalent to requiring the property to be true". The spec gives it two further effects: it permits multiple borrows, and it preserves formulas across nodes.
8. **Where contracts may appear.** Contracts appear on functions, classes, member properties ("let's assume for a moment…") and local variables (`var x = 0 contract { … }`). Only functions and classes are mentioned in the spec.
9. **Inheritance.** It is not stated whether implementors and overrides inherit the class contract of `AutoCloseable`, or whether they may strengthen or weaken it.

## 3. Tracked properties

1. **Phantom or real?** The introduction speaks of "phantom" Boolean properties, but `closed` and `isLocked` are declared as ordinary abstract members. `object Unsafe` declares `val isLocked: Boolean` with no initialiser, which only makes sense if it is phantom. It is unclear whether these properties exist at runtime and whether code may read them.
2. **Relation to the existing `Mutex.isLocked`.** kotlinx.coroutines already has `Mutex.isLocked`, meaning "locked by anyone". The tracked property means "locked by the current path". The documents do not say whether it is the same property.
3. **Annotations (contradiction).** The spec uses `@Tracked @MutualExclusion`, `../user-view.md` uses only `@MutualExclusion`, and `closed` has no annotation at all. It is unclear whether `@Tracked` is required, implied, or inferred from use in a contract.
4. **"Path" in the definition of mutual exclusion.** A mutual exclusion property is true "only in one of the paths in a potential interleaving". "Path" is not defined: it could be a thread, a coroutine, or a lambda.
5. **Unstable receivers.** Variables are `DataFlowVariable`s. Nothing is said about expressions with no stable variable, such as a `var` holding the lock, a property with a custom getter, or `locks[i]`.

## 4. Propagation of knowledge between nodes

1. **What survives a step (contradiction).** The spec says "things that are only known to happen in the previous state should not move to the next node". Read literally, `!r.closed` is lost after any unrelated statement, so `val r = open(); println(); r.use { }` fails the `requires(!this.closed)` of `use`. `../user-view.md` suggests that knowledge is lost only "when we hand over a resource to another callable", and mentions "knowledge of capturing / potential access to a value" as a way to keep facts. The spec has no rule for that second mechanism.
2. **"Since this is a variable".** In "by default, since this is a variable, we no longer have any information about the next step", it is unclear what "this" is: the resource, the reference to it, or the `closed` property.
3. **The preservation rule for guarded variables.** "All formulas referring to variables guarded by the same property, and which are not referenced by the current node, are taken as is to the next step."
   - Formulas refer to tracked properties, while guarded variables are things like `count: Int`. It is unclear which formulas can mention a guarded variable; possibly smart-cast information is meant.
   - "Which are not referenced" could apply to the formulas or to the variables.
   - The rule is not conditioned on the guarding property being true at that node.
4. **Join nodes.** "Keep formulas that appear in all nodes flowing to it" does not say whether equality is syntactic. For `dropped(v)` this rule means a value closed in one branch only is not dropped after the join; it is unclear whether that is intended, since the `eventually` check is a must-property and the `dropped` check looks like a may-property.
5. **Loops.** Back edges are mentioned only for counting executions. The spec does not say how formulas are computed around a loop.
6. **Execution counts.** The spec lists "less than once, once, or any amount of times". These do not map onto the existing kinds (`AT_MOST_ONCE`, `EXACTLY_ONCE`, `AT_LEAST_ONCE`, `UNKNOWN`), and "less than once" is unclear.

## 5. Scope, dropping and *eventually*

1. **Variable or value.** The spec tracks "when a value may no longer be referenced", then checks formulas "referencing that variable". With aliases (`val a = r`) these differ. The same mix appears in borrowing ("any variable used…" against "a value should not be borrowed…").
2. **Passing to a function (contradiction).** The spec says a value might be saved by a callee but "this check should only consider known references", so `register(r)` without closing would be an error. `../user-view.md` says we lose information when handing a resource to another callable.
3. **Escaping values.** Returning a value or storing it in an outer scope "makes it not go out of scope". It is not said who then discharges the obligation, for example for a resource held in a class property. Capture by a lambda and insertion into a collection are not mentioned.
4. **Abnormal scope exit.** Nothing is said about scopes left by an exception, a non-local return, or cancellation.
5. **What counts as an "access" to a dropped value.** With `this.closed implies dropped(this)`, it is unclear whether these are accesses: reading `closed`, calling `close()` again, calling `toString()`, comparing references, passing the value as an argument.
6. **Summary wording.** "Every formula with an *eventually* must be true before the variable goes out of scope": it is the inner formula that must be true, and "the variable" is not identified.

## 6. Borrowing

1. **When a borrow ends.** A value "should not be borrowed by more than one lambda at the same time", but no end of a borrow is defined. It is unclear whether `x` is usable again after `job.join()` or after the enclosing `coroutineScope { }` returns.
2. **Use by the enclosing code.** It is not said whether the code that declared `x` may read or write it after a lambda has borrowed it.
3. **What is borrowed.** "Any variable used in a not in-place lambda must be borrowed." It is unclear whether that includes `val`s, read-only uses of `var`s, and `this` when a lambda touches a member property.
4. **"Known to be run exactly once" (contradiction with existing contracts).** `launch` is said to contain "a not in-place lambda known to be run exactly once". Today that information only comes from `callsInPlace`, which by definition is in-place. The source of the knowledge is not given.
5. **Which lambda is "first".** `../user-view.md` explains the loop example with "the first lambda" and "the next lambdas", but there is one lambda in the source. The spec's wording ("would be borrowed more than once") is clearer; the two should agree.
6. **Relation to KEEP-0463.** "We rework most of those rules as borrowing rules" does not say which rules are kept, changed, or removed.

## 7. Safe for concurrency

1. **Opt-in or inferred.** Classes are "marked as such", but the list includes primitives, strings, value classes and data classes without mutable backing fields, which users cannot or would not annotate. It is unclear whether these are inferred.
2. **Depth.** "Data classes without any mutable backing field" does not say whether the check is shallow; `data class Box(val items: MutableList<Int>)` has no mutable backing field.
3. **"Non-mutable reference".** It is not stated whether this means a `val`, or any reference that the lambda does not reassign.
4. **Checked or not (contradiction).** The spec says the compiler "doesn't make any additional check" and in the next sentence proposes a warning for unguarded `var`s. That sentence is also cut off: "that should ensure that all operations are actually".
5. **`val` or `var`, and which annotation (contradiction).** `../user-view.md` attaches the check to a *ThreadSafe* annotation and applies it to "every property with a backing field". The spec attaches it to `@ConcurrencySafe` and applies it to "any *var* with a backing field".
6. **`Mutex` annotation.** `Mutex` is `@ConcurrencySafe` in the spec and unannotated in `../user-view.md`, where the need for it is mentioned only as "one tiny detail".

## 8. Deadlocks and the unsafe lock

1. **`Unsafe` against the deadlock rule (contradiction).** `Unsafe.isLocked` is a mutual exclusion property that is always true. By the deadlock rule, any `withLock` anywhere then has two such properties true at once and is reported.
2. **`Unsafe` against the definition of mutual exclusion (contradiction).** The property is "true only in one path at the same time" by definition, and true in every path by its contract.
3. **Same lock twice.** The rule speaks of "two mutual exclusion properties". It is not said whether taking the same lock twice counts.
4. **Severity.** `../user-view.md` says "we signal", the spec says "warn". In general the documents do not say which diagnostics are errors and which are warnings; examples use "error" for borrowing and guarding.

## 9. Smaller inconsistencies

1. **`Lock` and `Mutex`.** The first example is `Lock.unlock()`, `Counter` has `val lock: Lock`, and `withLock` is defined on `Mutex`. `Lock` is never declared and has no `isLocked`.
2. **`withLock` signature.** `fun Mutex.withLock(block: () -> A)` uses an undeclared type parameter `A` and has no return type, yet `incrementAlsoOk` uses its result.
3. **`incrementAlsoOk`** is missing its parameter list.
4. **"Ad-hoc checks for common properties"** are announced in the introduction but never identified. They are presumably the ThreadSafe check and the deadlock warning.
5. **The summary of checks** omits the `guardedBy` check and the borrowing check, which are the two main checks of the second half.
6. **"Witnesses for lifetimes"** in the comparison with other languages is not explained.
7. **Typos that affect reading:** "In other to prove", "alleaviate", "may no longer be reference", "for if that launch happens", "true in all the next step".
