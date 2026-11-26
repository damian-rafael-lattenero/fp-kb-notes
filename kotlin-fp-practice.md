# Applied Kotlin: the owner's FP idioms

Haskell is the denotational reference; Kotlin is the practical terrain. The mapping:
`sealed class` = ADT/type union; `value class` = newtype; `Either/Validated` = Either;
kap = the abstractions; Arrow present (kap-arrow, arrow-core 2.3) but kap first.

## ADTs with sealed classes

```kotlin
sealed interface PaymentState {
    data class Pending(val attempt: Int) : PaymentState
    data class Authorized(val auth: AuthToken) : PaymentState
    data class Failed(val reason: FailureReason) : PaymentState
    // data object/settled según corresponda
}
```

`when` over a sealed type is EXHAUSTIVE: the compiler is the first reviewer. Adding
a new case = all sites break compilation = guided refactoring.

## Newtypes with value class

```kotlin
@JvmInline @KapTypeSafe value class Email(val raw: String)
@JvmInline @KapTypeSafe value class NonEmptyList<A>(...)  // o el tipo kap equivalente
```

`String` for email, `Int` for age, `List<T>` for "at least one" — these are
representable invalid states. The newtype makes them unrepresentable and self-documenting.

## Errors

- Domain: `Either<E, A>` (kap/Arrow), `Validated` with `withV` to accumulate, `Option`
  for absence. See [[kap-abstractions]] and the three disciplines of
  `docs/design/error-semantics.md` (Accumulate / Short-circuit / Convert).
- `throw` only at edges for unrecoverables; `CancellationException` is never swallowed.
- Kotlin stdlib `Result` acceptable at edges with externals; in the domain prefer Either.

## Suspend and composition

- `suspend fun` is Kotlin's IO monad: suspend functions = descriptions; runBlocking
  only in main/virtual tests.
- `traverse`/`sequence` before for+accumulator; `fold` before `var`.
- In pure stdlib (without kap/Arrow): `runCatching` not as domain flow control;
  model with your own sealed Result.

## Project structure (what bot and agent-brain do)

- pure core with no IO dependencies; integration modules kept apart (kap-ktor, SPIs).
- adapters at the edge: HTTP (ktor), DB (jdbc), clock injected as an interface.
- The module name reveals the edge: `kap-ktor` is the HTTP edge, `kap-stream`
  the producer/consumer edge.
