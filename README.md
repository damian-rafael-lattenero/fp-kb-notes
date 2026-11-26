# FP-KB — the owner's functional design memory (the brain's corpus)

Goal: that any LLM (GLM/ZCode) programs **by default** with the owner's principles:
Haskell at maximum purity as the denotational reference, Kotlin as FP applied in
practice, types that make the invalid invalid, errors as values, declarative
concurrency and the complete test pyramid.

## How to use this KB (directive)

1. Before writing, designing or refactoring non-trivial code in the owner's repos
   (kap, bot, agent-brain, zcode-bot-kotlin, ZCode): the brain's `rag_query` with the pattern
   (e.g. "kap Validated error accumulation", "traverse Either kotlin", "e2e black-box real app").
2. The canonical law is the skill `fp-denotational-design` (loaded in every code session).
   This KB adds depth, examples and the why — it does not replace the skill.
3. Anti-dogma is also law: if a simple function is clearer, the simple function wins.

## Files

- [pure-core-effects-edges.md](pure-core-effects-edges.md) — the central law: pure core, effects at the edge, ADTs, errors as values
- [kap-abstractions.md](kap-abstractions.md) — the kap mapping: where Functor/Applicative/Monad/Validated/Ref live
- [algebraic-laws-testing.md](algebraic-laws-testing.md) — algebraic laws → property tests (Kotest)
- [kotlin-fp-practice.md](kotlin-fp-practice.md) — applied Kotlin idioms (sealed, value class, suspend, Flow)
- [typescript-6-7-features.md](typescript-6-7-features.md) — TS 6.0 defaults + TS 7.0 native Go port (8–12x, --checkers/--builders, side-by-side with @typescript/typescript6, 7.1 API beta) + fork adoption recipe
- [concurrency-reactive.md](concurrency-reactive.md) — declarative concurrency: backpressure, cancellation, limits
- [testing-pyramid.md](testing-pyramid.md) — unit/integration/e2e/e2e-black-box + property tests
- [bibliography.md](bibliography.md) — the owner's canon: what to read for what (pure Haskell ↔ applied Kotlin)
