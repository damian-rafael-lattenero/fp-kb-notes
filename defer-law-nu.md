# The defer law — laziness in a strict shell (owner law, 2026-11-21)

**FIFTH MECHANISM — table payloads are EAGER [verified 0.117.0, 22/11]**:
a dispatch table's payload fields evaluate at TABLE-CONSTRUCTION time, not
at selection time. `{keep: (ok (do $f.value $x.value)), when: {...}}` ran
the catch-all's apply on a null value and crashed (`can't convert nothing
to Closure`) even though that row was never selected — the nushell-fp gate
caught it (test_types) during the types.nu self-audit. Fix: payloads as
THUNKS — `{keep: {|| ok (do $f.value $x.value)}}`, force only the winner
(`| get keep | do $in`). The rule: **rows pick the branch, only the winner
pays.** Lived in nushell-fp `result-ap`.

Nushell is EAGER: `let x = expensive` evaluates NOW; there are no thunks,
no lazy lists, no call-by-need at binding time. The owner asked whether a
string built by concatenation was lazy — measured answer: NO, every `+` ran
at bind time. But the shell has FOUR deference mechanisms, and the law is
to use them where work is expensive, conditional, or potentially unused:

## The four deference mechanisms (all measured live 0.117)

1. **First-class closures = thunks.** `{|| expensive }` is a VALUE — nothing
   runs until `do` forces it. The lazy-record pattern is the house idiom:
   the healthcheck's legs are `{f: closure}` records evaluated via
   `do $c.f` only when their verdict is needed.
2. **Short-circuit `and`/`or`.** The right side is SKIPPED when the left
   decides — measured: `false and (boom)` never ran the side effect. Put
   the cheap/deciding test on the left, the expensive probe on the right.
3. **Streaming pipelines.** `seq 1 5000000 | first 3` took 789µs — the
   million never materialized. The pipeline is lazy end to end: put
   `first`/`take`/`where` EARLY, the expensive transforms late.
4. **Conditional guards before the build** — `if` before the `let`, not
   after: never precompute what a guard might discard.

## THE LAW

- **Defer expensive or conditional work in closures**; force with `do` only
  at the point of use. The lazy-record (`{f: closure}`) is the shape.
- **Order pipelines cheap-first**: filter/take early, transform late; the
  stream carries rows, never the whole collection.
- **Short-circuit deliberately**: cheap and deciding on the left; side
  effects never on a skipped right side.
- **Never precompute what a guard discards** — the eager binding is a
  tax paid even when unused.
- **Anti-law: premature laziness.** A value that is ALWAYS used (a fixture,
  a label) builds eagerly and correctly — wrapping it in a closure is
  ceremony without payoff. Laziness pays on cost or uncertainty, not on
  principle.

## Where this sits in the law corpus

Companion of pure-core-effects-edges (the effects stay at the boundary,
the deferred work IS the boundary's tool), minimal-code-law (the eager
binding of an always-used value is minimal), and the reactive-jobs law
(the background-job machinery is deference ACROSS time with ownership;
closures are deference IN time without ownership).
