# Problem shapes: the symptom → concept index

The bridge between how a problem is **said** ("a value that is sometimes missing") and how the
Canon **names** it (`Maybe`, B07). Retrieval matches words; this page carries both vocabularies in
one place, so an intent-shaped query lands on the concept note. The Canon (`haskell-kb/notes/concepts/`)
is the source of truth for the laws; the ficha (`agent-brain/docs/book/Bxx.md`) is the long form;
`kap-abstractions.md` says which kap combinator already implements it.

How to use: find the family by its **Sounds like** line, read the one **Discriminator** that
separates it from its neighbor, then follow the concept. One page, no laws restated.

## A value that may be absent

- **Sounds like:** "it is present almost always but sometimes absent", "optional", "nullable",
  "maybe there is no value", "sometimes nothing to return".
- **Concept:** `Maybe` / `Option` (B07, `concepts/maybe-either.md`) — the absence is a value, not a
  crash; `map`/`andThen` skip the missing case.
- **Discriminator:** if the absence needs a *reason* ("not found", "invalid"), it is not Maybe; it
  is Either with an error type (#2).
- **Here:** Kotlin nullable + `?.`/`?:` for the small case; `Option`/`Kap.of` when the absence
  must compose with effects. Never a sentinel (`-1`, `""`).

## A step that may fail with a reason

- **Sounds like:** "this can fail", "return an error instead of throwing", "stop the pipeline at
  the first failure", "the parse can reject the input".
- **Concept:** `Either< E, A>` / `Result` (B07) chained with `andThen` (B13, `concepts/monad.md`);
  the first failure short-circuits.
- **Discriminator:** first error only → Either; every error at once → Validated (#3); no reason at
  all → Maybe (#1).
- **Here:** `Either` in domain code; `Kap` failures at the edges; exceptions only for bugs. See
  `kotlin-error-taxonomy.md`.

## Validate many inputs and report ALL the errors

- **Sounds like:** "show every invalid field", "collect the errors", "the form has several
  problems", "don't stop at the first one".
- **Concept:** `Validated` — applicative by design (B12, `concepts/applicative.md`): `withV`/`zipV`
  accumulate in a `NonEmptyList`. A Monad instance would force short-circuiting, so it is
  applicative-only on purpose (`kap-abstractions.md`).
- **Discriminator:** accumulation → Validated; sequential dependency between steps → Either (#2).
- **Here:** `invalid(e1) withV invalid(e2)`.

## Wrap one behavior with another without touching the core

- **Sounds like:** "add a feature to my bot chained onto another feature", "decorate", "middleware",
  "before/after around an existing call", "keep the core clean".
- **Concept:** higher-order functions (B03) + composition (B05, `concepts/composition.md`); the
  decorator/middleware pattern is function composition with the wrapped function as a parameter.
- **Discriminator:** wrapping a *behavior* → composition (#4); wrapping a *value with context* →
  Reader (#9); wrapping an *effect with policy* (retry, timeout) → resilience (#10).
- **Here:** a function taking the inner behavior as a parameter; in kap, `recover`/`andThen`
  compose effects without editing the wrapped code.

## Chain effectful steps where each needs the previous result

- **Sounds like:** "then", "after that", "it depends on the result of the previous step", "pipeline
  of async steps".
- **Concept:** `Monad` / `andThen` (B13, `concepts/monad.md`); Kleisli composition of `A => F<B>`.
- **Discriminator:** the next step *needs the value* → Monad; the steps are independent → Applicative
  (#6).
- **Here:** `fa.andThen { a -> next(a) }`; `Kap` is the effect (`F`).

## Run N independent computations and combine their results

- **Sounds like:** "three parallel processes", "run them at the same time and combine", "subscribe
  to all their results", "wait for all of them", "zip the results".
- **Concept:** `Applicative` (B12, `concepts/applicative.md`): independent effects, combined after.
  Parallelism is an execution detail; applicative is the *shape* that permits it.
- **Discriminator:** results are consumed **once**, together → Applicative (#6); results arrive
  **over time** and must not be lost → streaming/backpressure (#7); each step needs the previous
  value → Monad (#5).
- **Here:** `.with` / `zipV` in kap; `par-each` in nushell when there is no effect type.

## Many results over time, subscribe, lose nothing

- **Sounds like:** "a stream of events", "subscribe to updates", "don't drop messages", "the
  producer is faster than the consumer", "backpressure".
- **Concept:** streaming and backpressure (B24, `concepts/streaming-backpressure.md`); reactive
  streams make bounded demand part of the contract.
- **Discriminator:** a fixed set of results → Applicative (#6); an open-ended stream → this family.
- **Here:** `KapStream` + the `Backpressure` ADT; a `Semaphore`/`RateLimiter` when the limit is the
  point. `concurrency-reactive.md` has the fleet patterns.

## Keep state across steps without a mutable var

- **Sounds like:** "a counter", "accumulate", "remember what happened before", "fold the events
  into a state", "update it as we go".
- **Concept:** recursion and folds (B09, `concepts/recursion-folds.md`); the state is a parameter,
  not a variable. `State` is the monadic form (B13).
- **Discriminator:** a pure fold over a known list → fold (#8); shared mutable state across
  concurrent work → `Ref`/`SyncCell` (`kap-abstractions.md`).
- **Here:** `fold`/`scan`; suspending `Ref`; `SyncCell` only for non-suspending SPIs.

## Thread read-only configuration through a call chain

- **Sounds like:** "pass the config everywhere", "the function needs the settings", "context",
  "environment".
- **Concept:** `Reader` (the function `R => A`, B13's monad family); dependency as a parameter, not
  a global.
- **Discriminator:** read-only and shared → Reader (#9); evolves during the computation → state (#8).
- **Here:** constructor/function parameters; a context receiver only when the plumbing is the
  problem.

## Retry, timeout, or open a circuit around a fragile call

- **Sounds like:** "it fails sometimes, retry", "timeout", "don't hammer the provider", "stop
  calling it when it is down".
- **Concept:** resilience combinators, not a Canon type class: `retry` with a schedule,
  `withCircuitBreaker`, timeouts, bulkheads — all in kap-resilience with an isolation law
  (`kap-abstractions.md`). Never hand-roll retry with loose coroutines.
- **Discriminator:** policy around an effect → this family; the *shape* of the effect → #5/#6/#7.
- **Here:** `Schedule`, `withCircuitBreaker`; the failure stays a value.

## Parse untrusted input once; make invalid states unrepresentable

- **Sounds like:** "the input can be anything", "validate it", "two fields that must agree", "a
  string tag that can be one of three things".
- **Concept:** sum and product types (B06, `concepts/sum-product-types.md`) + total functions (B21,
  `concepts/total-functions.md`); parse at the boundary into a typed value, then never re-check.
- **Discriminator:** the value is still being *classified* → parse into an ADT (#11); the value may
  simply be missing → Maybe (#1).
- **Here:** sealed interface + `when` exhaustiveness; `parse-don't-validate-adts.md`,
  `no-opaque-types-law.md`.

## Prove the refactor safe with laws and properties

- **Sounds like:** "how do I know this refactor is safe", "the same input must give the same
  output", "test the invariant, not the example".
- **Concept:** laws as properties (B22, `concepts/laws-as-properties.md`); substitutability is the
  guarantee, QuickCheck/Kotest the tool.
- **Discriminator:** an invariant over all inputs → property (#12); one concrete regression → a
  plain unit test.
- **Here:** Kotest property tests; `pbt-metamorphic-recipe.md`.

## Make the core testable and the effects explicit

- **Sounds like:** "the logic is tangled with IO", "it is hard to test", "the clock/network is
  everywhere", "pure core, effects at the edges".
- **Concept:** `IO` and effects at the edge (B20, `concepts/io-effects-edge.md`) + denotational
  design (B25, `denotational-ladder.md`): the value first, the effect last.
- **Discriminator:** the complaint is about *where* the effect lives → this family; about the
  *shape* of the effect → #5–#7.
- **Here:** a pure function returning a description, a thin interpreter at the edge;
  `pure-core-effects-edges.md`.

## Transform a recursive structure

- **Sounds like:** "walk the tree", "rewrite every node", "the data nests", "sum up the leaves".
- **Concept:** recursion and folds (B09), then the general recursion scheme (catamorphism) in
  `theory-kb/notes/category-theory`.
- **Discriminator:** a plain list → fold (#8); a tree/ADT with several cases → this family.
- **Here:** a `when` over the sealed hierarchy, one recursive call per case; a fold when the shape
  is regular.
