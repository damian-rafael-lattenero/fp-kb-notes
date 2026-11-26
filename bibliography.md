# The owner's canonical bibliography (what to read for what)

The canon is organized by pillar. Rule of use in RAG: this list is the MAP; the
depth lives in the curated notes and in the books (which are NOT indexed due to
copyright — only their ideas distilled here and in free sources).

## Category theory (the denotational map)
- **Category Theory for Programmers** (Milewski) — *free online*; THE reference for
  functor/applicative/monad with a programmer's eyes. Yoneda, adjunctions, monads.
- **Seven Sketches** (Fong & Spivak) — *free*; applied composition, optics,
  resources/monoidals. For thinking of design as Wiring.
- **String Diagrams for CS** (Piedeleu & Zanasi) — *free*; string diagram notation for
  reasoning about pipelines.
- Awodey / Leinster (Basic Category Theory, *free*) — mathematical rigor.
- Mac Lane (Categories for the Working Mathematician) — the ultimate source.
- Riehl (Category Theory in Context) — context and examples.

## Haskell (reference purity)
- **Haskell Programming from First Principles** (Allen & Moronuki) — fundamentals of
  types/laziness/syntax; the deep "why".
- **Haskell Programming** (Hutton) — formal and compact; denotational semantics.
- **Parallel and Concurrent Programming in Haskell** (Marlow) — *free*; the denotational
  basis of the concurrency doctrine (STM, structured).
- **Purely Functional Data Structures** (Okasaki) — persistent structures; why
  immutability does not cost what is feared.
- LYAH / Real World Haskell — *free*; introduction and classic practice.
- Soar with Haskell (Wu) — modern; monads in real design.

## Types
- **Types and Programming Languages** (Pierce) — serious type theory; ADTs and
  systems with foundations.
- **Thinking with Types** (Maguire) — type-level programming in Haskell.
- **Type-Driven Development with Idris** (Brady) — *free*; types that drive the
  design (the spirit of "unrepresentable invalid" taken to the limit).
- Harper (PFPL) — semantics of typed languages.

## Applied FP / Kotlin
- **Domain Modeling Made Functional** (Wlaschin) — THE book of the owner's style:
  domain as ADT + functional; read for domain design.
- **Grokking Simplicity** (Normand) — separating calculation from action; to explain
  why pure core/effects at the edge.
- **Functional Programming in Kotlin** (Vermeulen, Bjarnason, Chiusano) — the direct
  Haskell→Kotlin bridge; typeclass arithmetic on the JVM.
- **FP in Scala** (Chiusano & Bjarnason) — the original of the line (fp-kb notes
  inherit many examples).
- **Kotlin Coroutines: Deep Dive** (Elizarov, conceptual) — structured concurrency.
- **Effective Kotlin** (Moskała) — JVM idioms; pragmatic complement.

## Reactive and architecture
- **Reactive Design Patterns** (Kuhn et al.) — backpressure, isolation, resilient
  pipelines: the basis of the kap-stream/resilience doctrine.
- **Functional Reactive Programming** (Blackheath & Jones) — classic FRP; behavior
  that folds events (the fold of RenderState).
- **Functional Design and Architecture** (Granin) — what a functional architecture
  looks like in production.
- **Domain-Driven Design** (Evans) + **Clean Architecture** (Martin) — edges and
  language; use with the anti-dogma filter.

## Tests
- Kap itself: LAWS.md + `docs/design/error-semantics.md` — the executable canon.
- Property-Based Testing with PropEr/FsCheck/Hedgehog (free) — for the checkAll/Arb
  pattern.

## Quick reference map
| I need to... | Go to |
|---|---|
| decide whether an abstraction is worth it | Milewski (laws) + anti-dogma skill |
| model a domain | Wlaschin + questionnaire-1 |
| choose Either/Validated | kap error-semantics + questionnaire-1 |
| design retry/backpressure | kap-resilience/kap-stream + questionnaire-2 |
| decide on tests | testing-pyramid + questionnaire-3 |
| seal the mechanical law | detekt rules + questionnaire-4 |
