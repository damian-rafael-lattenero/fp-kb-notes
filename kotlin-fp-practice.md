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
    // data object/settled as appropriate
}
```

`when` over a sealed type is EXHAUSTIVE: the compiler is the first reviewer. Adding
a new case = all sites break compilation = guided refactoring.

## Newtypes with value class

```kotlin
// A newtype: one property, one validated door.
@JvmInline
value class Email private constructor(val raw: String) {
    init { require(raw.contains("@")) { "invalid email" } }
    companion object {
        fun parse(text: String): Either<BadEmail, Email> =
            if (text.contains("@")) Either.Right(Email(text))
            else Either.Left(BadEmail(text))
    }
}

// @KapTypeSafe is the BUILDER tool (slot names prevent same-type swaps),
// not the validation door; it decorates constructors/functions whose
// parameters are already domain types.
@KapTypeSafe
fun buildUser(email: Email, backup: Email): User = User(email, backup)
```

`String` for email, `Int` for age, `List<T>` for "at least one" — these are
representable invalid states. The newtype makes them unrepresentable and
self-documenting. For a non-empty list prefer Arrow's `NonEmptyList` (kap-arrow
uses it natively); a hand-rolled value class enforces it with
`init { require(items.isNotEmpty()) }`.

Runtime caveat: the private constructor is a Kotlin-source guarantee. On the
JVM the public synthetic `box-impl` bypasses `init`, so Java/reflection can
build an invalid value; Kotlin construction and kotlinx.serialization do run
the check. Boxing happens at nullable-primitive, generic, interface and array
positions. Full receipts: `kotlin-kb/notes/value-classes.md`.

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
