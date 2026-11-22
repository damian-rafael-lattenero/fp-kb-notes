# The Denotational Ladder — design-time method as mechanics (owner law, 22/11)

The giant linter's third half. The two existing halves fire at WRITE time
(rag-guard retrieval + anti-pattern-lint syntax); the semantic decisions —
curry vs functor vs applicative vs ADT vs recursion — happen BEFORE, at
the design moment. The Ladder is served THERE by
`agent-brain/hooks/design-guard.nu` (PreToolUse-Write on a file being
BORN + UserPromptSubmit with design intent), and this note is the same
ladder for RAG retrieval — mechanical and retrievable, the two layers
converging.

## The method (Conal Elliott, denotational design — LambdaJam 2015)

"Software design is the posing of tasteful algebra problems; software
implementation is the correct solution of those problems."

1. **Form first** — the API's shape before any implementation.
2. **Choose the denotation** — what each type MEANS, mathematically,
   stripped of implementation bias. Precise + adequate.
3. **Specify by equations** — each operation as a semantic equation.
4. **The homomorphism principle** — the meaning of the whole follows from
   the meanings of the parts (the typeclass-morphism law). A FAILING LAW
   IS A DESIGN SIGNAL: redesign the denotation, never patch the code.
5. **Derive the implementation** from the semantics; performance changes
   must not leak the abstraction.

(The checklist distilled from bolt12/advent-of-haskell-dd's walk of the
method; the talk PDF is conal.net/talks/denotational-design-lambdajam-2015.)

## The Ladder served at the design moment (our stdlib's answers)

0. **FORM FIRST**: name values + operations; hard-to-say form = wrong design.
1. **THE MEANING**: one sentence per type — it becomes the header ADR line.
2. **THE EIGHT QUESTIONS** (each answer is an existing piece — compose,
   new code is the last resort):
   - can it fail → **Result as value** (nushell-fp `attempt`/`ok`/`err`;
     Kotlin CE channel) — never thrown across logic, never null-probed
   - many shapes → **ADT**: tagged record + type alias (`Opt`/`Res`;
     Kotlin sealed)
   - dispatch on data → **priority table**: predicate rows, payload
     closures AS THUNKS — rows pick the branch, only the winner pays
   - independent pieces → **applicative parallelism** (`traverse-jobs`,
     `build-record-jobs`; kap `.with`)
   - combining n things → **monoid** (empty+combine; `fold-map`)
   - expensive/conditional → **defer** (closures are thunks, `lazy.nu`;
     guards before builds; filter EARLY in pipelines)
   - effects → **edges only** (`complete` records at the boundary,
     `emit-to` for the voice) — the core stays pure
   - external data → **parse-don't-validate**: parse ONCE into tagged
     records; `traverse-validated` collects ALL errors
3. **THE HOMOMORPHISM CHECK** on the chosen pieces.
4. Then code — minimal, typed, tested.

## The hook (the mechanics)

- New-file moment: PreToolUse(Write) where the path does NOT exist and
  the extension is a source surface (.nu .kt .ts .tsx .mjs .js .py) →
  the Ladder rides as additionalContext before the first line lands.
- Design-intent moment: UserPromptSubmit matching the pure, selftested
  `design-intent?` classifier (creation of a new artifact / refactor /
  architecture asks — in Spanish AND English; bug fixes and status
  questions do NOT fire).
- Static ladder, zero external calls (~350 tokens), only at design
  moments. Selftest: 8 cases (positive es/en + negative), the
  auth-sentinel pattern.

Related: [[defer-law-nu]], [[anti-patterns-law]],
[[parse-don-t-validate-adts]], [[pure-core-effects-edges]].
