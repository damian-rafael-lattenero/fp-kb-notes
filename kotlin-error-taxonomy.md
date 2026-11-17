# Kotlin error taxonomy — the four channels (2026-11-17)

Distilled from the Arrow typed-errors guidance (July 2026), the Kotlin Rich
Errors KEEP (#447 / KT-68296) state, the Kotlin 2.4/2.5-RC release notes, and the
17/11 fleet audit (which measured 7 CancellationException-laundering sites
across 3 repos). This note SUPERSEDES the generic "sealed class + Result +
maybe Arrow" advice: that baseline is fine but misses the two things that bite
in real coroutines code.

## The four channels — decide which one a failure belongs to FIRST

| channel | what belongs there | mechanism |
|---|---|---|
| **Typed value** | Expected, actionable domain failures (invalid input, not found, quota, duplicate) | kap `Either<E, A>` / sealed error type; caller MUST handle |
| **Throw** | Bugs and invariant violations (impossible state, null where never null) | `require` / `check` / `error` / `requireNotNull` — crash HONESTLY |
| **Cancellation** | Cooperative cancellation ONLY | NEVER caught, converted, wrapped, or logged — rethrow always |
| **Border Convert** | Throwing libs/infra at the edge, ONCE | kap `catching` / Arrow `Either.catchOrThrow`: convert the KNOWN case to domain, RETHROW the unknown |

The common bug is a channel confusion: catching an expected failure with
`runCatching` (which also swallows CE and every bug), or converting an
infrastructure fault into a misleading domain value ("flatten every SQLException
into `UnknownError`" hides the outage). Arrow's canonical example is the shape
to copy: convert the known unique-violation, `throw error` for everything else.

## The CancellationException law (audit-measured, not theoretical)

`runCatching`/`recoverCatching`/stdlib `Result` catch `Throwable` — and
`CancellationException` IS a `Throwable`. Over suspend code that means:
cancellation is laundered into a value, the rescue leg runs after the caller
cancelled, structured scopes hang or lose work. The 17/11 audit found exactly
this at 7 sites (EdgeBuilder, ChannelWiring ×2, Poller, MenuMirrorRefresher,
LlmZai, Selftest). The mechanical rules:

- Over suspend code: NO `runCatching`, NO bare `catch (e: Exception)`. The
  ladder is `catch (ce: CancellationException) throw ce` FIRST, then the narrow
  arm, then Convert (kap `catching`/`settled` — isolation law handles siblings).
- Timeout that should be retryable = `timeoutAsFailure(d)` (a different ADT),
  never bare `withTimeout` inside a retry.
- kap's own convert operators already do the CE-arm-first dance — hand-rolled
  try/catch over suspend is the smell.
- kap-detekt-rules (CE-arm rule) is the mechanical gate — wire it everywhere.

## Narrow error types per operation, translated at layer boundaries

A single global `AppError` mega-hierarchy (the popular advice) loses precision
as it scales: every function's caller can receive every error, so the type no
longer documents what can actually fail. The typed-errors guidance says: each
capability owns a SMALL sealed error (2–5 arms), and layers translate with
`mapLeft`/`withError` at the crossing. The exhaustive `when` still applies —
at the TRANSLATION points, where it forces every new arm to be routed.

## Direct style: bind inside a scope instead of nesting Either

Arrow 2.x's primary API is the Raise DSL with Kotlin context parameters
(`context(_: Raise<E>)` + `.bind()`), which keeps multi-step workflows
linear-shaped with a typed boundary. The fleet equivalent (kap-first, no new
dependency):

- Kotlin 2.4 context parameters are STABLE — they are the capability-injection
  tool for non-error capabilities (clock, meter, rng).
- The pattern's essence in kap: a workflow is a chain of `andThen` on one
  `Either` value; the ERROR TYPE stays narrow and translates with `mapLeft`
  between steps. If the chain reads like nested flatMap ceremony, extract the
  steps into named functions returning `Either<StepError, Step>` — the shape
  Raise gives you, expressed with kap combinators.
- Do NOT inspect an Either just to propagate it (no forwarding `when` over
  Left/Right that recreates `.bind()`); the operator table exists for this.

## Operator table (intent → API; kap ≡ Arrow)

| intent | kap | Arrow |
|---|---|---|
| change success only | `map` | `map` |
| change error only (translate) | `mapError`/`mapLeft` | `mapLeft` |
| continue with another fallible step | `andThen` | `flatMap` / contextual `bind()` |
| collapse into one value (boundary) | `fold` | `fold` |
| return a fallback SUCCESS | `getOrElse` | `getOrElse` |
| recovery that may fail again (typed) | `recover`/`orElse` | `recover` |
| validate INDEPENDENT rules, all errors | `withV`/`zipV`/`traverseV` | `zipOrAccumulate`/`mapOrAccumulate` |
| first error cuts (dependent steps) | `andThen` chain | either-block `bind()` |

Accumulation is for INDEPENDENT rules only — do not accumulate operations with
dependencies or side effects to "return more errors" (kap: Validated is
applicative-only BY DESIGN, see kap-abstractions.md).

## Pick the smallest wrapper

| need | representation |
|---|---|
| absence without diagnostics | `A?` (or kap `Option` in generic/nested carriers) |
| disjoint failure/success | `Either<E, A>` |
| success + warnings | `Ior` (rare; only if states are real) |
| failure restricted to thrown values | stdlib `Result` — BORDER ONLY (Throwable-typed error) |

A richer wrapper than the contract makes every consumer handle impossible
states — the no-opaque-types law applied to error channels.

## Rich Errors: the horizon (do not wait for it)

Kotlin's error unions (`A | ParseError | ...` in the signature, KEEP #447 /
KT-68296) are still a proposal: NOT in 2.4.0/2.4.20, NOT in the 2.5.0-RC notes
(2026-11-11). When it lands it removes the per-operation sealed boilerplate for
ad-hoc unions — the taxonomy above (four channels, narrow types, boundary
translation, CE law) stays identical; only the syntax of the typed channel
changes. Track KT-68296; revisit after 2.5.0 GA.

## Sources

- Arrow typed-errors best practices (alexandru/social-publish skill, Jul 2026 —
  mirrors arrow-kt.io/learn/typed-errors)
- Kotlin Rich Errors proposal: KEEP discussion #447, YouTrack KT-68296; HN
  discussion Nov 2026 (cekrem.github.io)
- kotlinlang.org whatsnew24 / whatsnew2420 / whatsnew-eap (2.5.0-RC, 2026-11-11)
- Fleet audit 2026-11-17 (7 CE-laundering sites measured; report in the audit
  workspace)
