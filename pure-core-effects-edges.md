# Pure core, effects at the edge (the central law)

The program is a **value that is computed**, not a sequence of steps that mutate state.
The type declares *what exists*; the logic declares *how it composes*. Every invalid
state the type rejects is a test, a log and a bug that never come to exist.

## Procedure for new code

1. **Types first.** Model the domain as an ADT (sealed class / discriminated union)
   BEFORE writing logic. Which states truly exist? Make the invalid ones
   unrepresentable: `Email` instead of `String` + check; `NonEmptyList` instead of a
   possibly empty list; `PositiveInt` with `@KapTypeSafe`/value class instead of `Int` with an if.
2. **Pure core, effects at the edges.** The computation touches no network, clock,
   randomness or persistence. Effects live in typed edges (interfaces/SPI, handlers at
   the edge). If a function mixes computation and effect: separate it (testable pure
   core + minimal edge).
3. **Errors as values.** Domain: `Result`/`Either`/`Option`/`Validated`. `throw`
   ONLY for bugs and unrecoverable errors, at the edge. Never exceptions as flow control.
   Fine-grained error design: `kap/docs/design/error-semantics.md`.
4. **Composition over imperative.** Prefer `map` / `andThen` / `.with` / `fold` /
   `traverse`. An accumulator `var` or `while` in domain code requires justification
   (*measured* performance) and isolation.
5. **Immutability by default.** `val`, immutable data classes, persistent
   collections. Shared mutation only via kap's `Ref`/`SyncCell` (see
   [[kap-abstractions]]), never loose mutable objects.

## Example (Kotlin) — the before/after pattern

Before (imperative: mutation + exception as flow control):

```kotlin
var total = 0
for (e in events) {
    if (e.amount < 0) throw IllegalArgumentException("bad amount")
    total += e.amount
}
```

After (denotational: every error is a value, the computation is an expression):

```kotlin
fun total(events: List<Event>): Either<BadAmount, Int> =
    events.traverse { validate(it.amount) }        // Either<BadAmount, PositiveInt>
        .map { amounts -> amounts.fold(0, Int::plus) }
// `traverse` = the one from kap/Arrow; in pure stdlib, a fold over Either
```

## Checklist before committing

- Is the core of the change pure? Can you point to the exact file/line where the effects live?
- Are there `var` / mutable collections / `while` in domain code? Does each one have a justification?
- Are the domain errors values?
- Does the new abstraction have a law or invariant? If yes → property test ([[algebraic-laws-testing]]).
- Is it the simplest solution that preserves correctness, clarity and testability?

## Anti-dogma

- The existing code that already decided rules: the law applies to new code and to pieces
  that are already being touched. Do not rewrite valid code "to make it more functional".
- Do not introduce functional/reactive frameworks without a real need.
- A simple and clear function beats an elegant but cryptic abstraction.
