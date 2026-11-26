# Algebraic laws → property tests

An abstraction without a law is decoration. In kap, EVERY public abstraction has laws
that are property-tested with Kotest (random inputs) — that is the owner's standard.

## The pattern

1. Define the abstraction together with its laws (Functor/Applicative/Monad/Monoid/isolation…).
2. Every law = a property test with random generators (`Kotest`: `checkAll`, Arb).
3. Law tests live in separate modules (`IsolationLawsTest.kt`,
   `ValidatedLawsTest.kt`, `CancellationPropertyTest.kt`, `KapStreamLawsTest.kt`,
   `FailurePathLawsTest.kt`) — they are identified by name and survive refactors.
4. A law is not "tested with one-off asserts": it is tested with generators over
   arbitrary values of the domain.

## Laws worth knowing by heart

- Functor: identity, composition of maps.
- Applicative: identity, homomorphism, interchange, composition.
- Monad: left identity, right identity, associativity (monad chaining).
- Monoid: associativity + neutral element (for fold/accumulate).
- Validated: associative accumulation and order preservation (NEL append).
- Cancellation: `CancellationException` is NEVER caught/converted/accumulated — sacred.
- Streams: backpressure strategy, order and cancellation (KapStreamLawsTest).

## When to require property tests

- New abstraction with a law → property test mandatory (the skill's checklist).
- Domain invariants that are hard to exemplify (ranges, order, limits).
- Concurrency: laws with virtual time (see [[testing-pyramid]]), never sleeps.

## Anti-dogma

If the "abstraction" has no verifiable law and does not compose, it is probably a
disguised function — write it as a simple function.
