# The kap mapping: the abstractions already exist

kap is the owner's functional framework (Kotlin, 5.x). Hard rule: **do not reinvent** —
if kap already has the abstraction, use it; if a simple function is clearer, do not
introduce it. The algebraic laws are property-tested with Kotest: refactoring with
these combinators is safe (the law guarantees substitutability).

## Haskell → kap mapping

| Haskell concept | In kap |
|---|---|
| Functor / `fmap` | `map` |
| Applicative / `ap` | `.with` |
| Monad / `bind` | `andThen` |
| Currying + type validation | `@KapTypeSafe` |
| Backpressure (Reactive Streams) | ADT `Backpressure` |
| FRP behavior (state that folds events) | fold of `RenderState` (U5 render core) |
| `newtype` / domain types | value class + `@KapTypeSafe` |
| `IORef` / `MVar` (without suspending) | `Ref.sync` / `SyncCell` |
| ST/concurrency state | `Ref` (suspending) |

## Laws of Kap (Functor, Applicative, Monad — all property-tested)

- Functor: identity (`fa.map { it } == fa`), composition (`fa.map(g).map(f) == fa.map { f(g(it)) }`)
- Applicative: identity, homomorphism, interchange, associative composition
- Monad: left identity, right identity, associativity of `andThen`

## Validated: Applicative, NOT Monad (citable design decision)

`Validated` (combinators `withV`/`zipV`) accumulates errors: `invalid(e1) withV invalid(e2)`
accumulates both in `NonEmptyList`. Being a Monad would force a short-circuit and destroy
the accumulation → applicative-only **on purpose**. For form/input validations where you
want ALL the errors: `Validated`. For sequential pipelines where the first error
short-circuits: `Either` + `andThen`.

## Isolation law (CONVERT/RETRY)

convert/retry operators (`settled`, `traverseSettled`, `recover`, `recoverWith`,
`orElse`, `firstSuccessOf`, `catching`, `retry`, `withCircuitBreaker`) run their operand
inside their own `coroutineScope` (kap-core `Isolation.kt`; public escape hatch:
`Kap<A>.isolated()`). Guarantee: the first failure of a parallel child is observed as an
ordinary failure; the operator's coroutine is NOT cancelled; the external siblings are
not affected. Reference: `IsolationLawsTest.kt` + `IsolationResilienceTest.kt`.

## SyncCell / Ref.sync: bounded mutation with laws

For SPIs that cannot suspend (tracer, listeners, shutdown hooks): `SyncCell`
(lock-free atomic register). Laws: atomicity (no writes are lost), correct RMW under
contention, **without suspension or locks**, same semantics as `Ref`
(`get`/`set`/`update`/`getAndUpdate`/`modify`). Any other shared mutation → suspect it;
the default is a suspending `Ref` or immutability.

## Built-in resilience

retry with schedules, circuit breaker (`withCircuitBreaker`), timeouts, bulkheads —
they already exist in kap-resilience with their isolation law. Never build retry/timeout
by hand with loose coroutines.
