# Questionnaire 1/4 — Domain, types and errors (day to day)

Format: scenario → ❌ DON'T DO → ✅ DO → why. Executable reference: kap.

## Types and domain

**1. How do you model a field that cannot be just any String?**
❌ `val email: String` + `if (!email.contains("@")) throw ...` scattered across 5 places.
✅ `@JvmInline @KapTypeSafe value class Email(val raw: String)` with a smart constructor
`fun Email.Companion.parse(s: String): Either<BadEmail, Email>`.
Why: the invalid state stops being representable; the check lives in ONE place and
the compiler forces you to use it.

**2. How do you model a list that cannot be empty?**
❌ `List<Item>` + `isEmpty()` checks downstream.
✅ `NonEmptyList<A>` (kap/Arrow) — the `head` operation exists without returning null.
Why: the structure of the type replaces asserts and defensive branches.

**3. Enum, sealed or data class for the states of a flow?**
❌ `data class Order(var status: String, var paidAt: LocalDate?)` — impossible states
("paid without a date") representable.
✅ `sealed interface OrderState { data class Draft; data class Paid(val at: Instant) }`
Why: the type excludes impossible combinations; the `when` is exhaustive.

**4. Where does business logic go: in the controller/service or in the type?**
❌ A 400-line Service with ifs for every case.
✅ Pure functions over the ADTs, the service only orchestrates edges.
Why: pure domain = testable without a framework, refactorable without fear.

**5. Is an entity id a bare String/Long?**
❌ `fun transfer(from: Long, to: Long)` — an accidental swap of args compiles.
✅ `fun transfer(from: AccountId, to: AccountId)` with distinct value classes.
Why: niche type-safety; the compiler detects the swap.

**6. How do you add a new case to a union?**
❌ silent default/else in the `when`.
✅ exhaustive `when` without else — the compiler flags every site.
Why: adding a case = the exact list of places to touch, for free.

## Errors

**7. Exceptions as flow control?**
❌ `throw IllegalArgumentException` for business validation.
✅ `Either<ValidationError, Valid>` as the return value.
Why: the caller CANNOT forget the error (the type demands it); throw is invisible.

**8. Where DOES throw go?**
✅ Bugs/unrecoverables (`requireNotNull`, violated invariants) and at the edge to
adapt libs that throw. ❌ For business decisions.
Why: throw = bug or boundary; never an expected flow.

**9. Accumulate validation errors or cut at the first one?**
❌ Mixing them: sometimes-first, sometimes-all, depending on the mood of the method.
✅ Explicit kap discipline: `withV/zipV/traverseV` (Accumulate) vs `andThenV`/
`validated { bind() }` (Short-circuit). The KDoc declares `Error semantics: ACCUMULATE`.
Why: the three worlds (Accumulate/Short-circuit/Convert) are an API decision,
not a detail; kap makes it normative.

**10. How do you convert an exception from a lib into a domain error?**
❌ try/catch + log + carry on as if nothing happened.
✅ `catching { ... }` (Convert) → `Either`; the error keeps the original token.
Why: explicit, typed conversion, without losing the cause.

**11. What does a retry do with a cancelled timeout?**
❌ A bare `timeout(d)` inside a `retry` — TimeoutCancellationException is a
CancellationException and ALL retries re-throw it (kap law).
✅ `timeoutAsFailure(d)` when the timeout must be a retryable failure.
Why: cancellation is sacred; the retryable timeout is another ADT.

**12. null as "there is no value"?**
❌ `val next: Page?` + `!!` or `?:` at random downstream.
✅ `Option<A>` or a domain that avoids the case (`NonEmptyList`, page iterator).
Why: the null-check must be impossible, not remembered.

**13. How do you handle an error you can fix with a fallback?**
❌ try/catch inline in the caller.
✅ `recover` / `orElse` / `firstSuccessOf` — conversion with the isolation law.
Why: the fallback is part of the graph, tested and isolated.

**14. Are error logs and error handling the same thing?**
❌ log-and-continue in 10 places.
✅ The error is a value that travels up; the log lives ONCE, at the edge where the
decision is made.
Why: log+swallow = silent error; the value forces a decision.

**15. Cancellation exceptions in a catch-all?**
❌ `catch (e: Exception) { ... }` — it catches CancellationException and breaks
structured concurrency (kap law: sacred cancellation).
✅ specific catch / always re-throw CancellationException.
Why: cancelling is cooperative; swallowing the cancellation will hang entire scopes.

## Composition

**16. for + an accumulator var?**
❌ `var acc = 0; for (e in list) acc += f(e)`
✅ `list.map { f(it) }.fold(mempty, combine)` or a domain monoid.
Why: fold is the correct denotation; the monoid makes the sum declarative.

**17. validate N items and process them?**
❌ loop with ifs + a mutable list of errors.
✅ `items.traverse { validate(it) }` → `Either<E, List<V>>` (or traverseV to accumulate).
Why: traverse = map + sequence; the short form does not lose the error.

**18. chains of steps that can fail?**
❌ `val a = step1(); if (a == null) return; val b = step2(a); ...`
✅ `step1().andThen { step2(it) }.andThen { step3(it) }` (bind).
Why: the pipeline is an expression; the error propagates through the law.

**19. two independent validations that must fail together?**
❌ validate A, if ok validate B (loses the error of A if B fails).
✅ `valid(f) withV valid(g)` — applicative accumulates both.
Why: applicative ≠ monad for a reason; kap encoded it in Validated.

**20. mutating a collection while I iterate it?**
❌ `for (x in l) if (p(x)) l.remove(x)` — ConcurrentModification.
✅ `l.filterNot(::p)` — a new collection.
Why: declarative transformation, with no shared internal state.

**21. caching state between calls?**
❌ `private var cache = mutableMapOf<...>()` without synchronization.
✅ `Ref.sync`/`SyncCell` (atomicity laws) or immutability + copy-on-write.
Why: the only allowed mutation is the one that has tested laws.

**22. a function that computes AND also writes to the DB?**
❌ `fun price(cart): Int` that also saves a log.
✅ a pure `fun price(cart): Int` + the caller (edge) persists.
Why: testability and referential transparency; the effect is visible in the caller's
type.

**23. a boolean parameter that changes the behavior?**
❌ `process(x, true)` — true, what?
✅ ADT `sealed interface Mode { object Dry; object Apply }`.
Why: the call site reads itself; adding modes does not break callers.

**24. returning null for "I finished early"?**
❌ `return null` mixed with value returns.
✅ an explicit `Option<A>`/`Either<EarlyExit, A>`.
Why: absence is part of the contract, not a magic value.

**25. mutable global configuration?**
❌ `object Config { var apiUrl = ... }` mutated by tests.
✅ immutable Config injected by constructor; the edge loads it.
Why: parallel tests without interference; global state is an invisible mutex.

**26. API DTOs as domain types?**
❌ passing `ApiUserDto` all the way to the core.
✅ mapping at the edge: DTO → domain ADT → (edge) output DTO.
Why: the domain does not know JSON exists; changing the wire does not touch the core.

**27. a comment that explains a weird check?**
❌ `// this is so it doesn't blow up if it comes empty`
✅ a type that makes the empty case impossible; the comment disappears.
Why: the best documentation is a type that does not allow the bug.

**28. a dynamic cast / reflection to resolve a type?**
❌ `if (x is A) (x as A)...`
✅ `when` with branches typed by the sealed type.
Why: reflection is the end of static typing; the when is verifiable.

**29. chaining maps with long lambdas?**
❌ `.map { ... 30 líneas ... }`
✅ extract into a pure named function with a precise signature; the chain stays readable.
Why: composition reads as a pipeline; the long anonymous lambda hides it.

**30. a type parameter without constraints that you cast afterwards?**
❌ `<T> fun f(x: T): Specific`
✅ an honest signature: concrete types or a sealed hierarchy.
Why: a lying generic = a deferred cast = ClassCastException at runtime.
