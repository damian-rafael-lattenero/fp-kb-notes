# Event-bound waits — the reactive rule of thumb

**Owner law, 28/11: a wait is bound to an EVENT, never to a guessed duration.** Every wait carries three things: the completion event, an error branch, and a deadline. "Sleep 300 seconds, then run this" is forbidden; "subscribe to the task, do X when it finishes, do Y when it errors" is the only shape. Time is never the synchronization mechanism — completion is. This is one rule of thumb across ALL three fleet languages, not a nushell quirk.

## The vocabulary (one concept, four languages)

| The reactive piece | Nushell | Kotlin | Haskell |
|---|---|---|---|
| subscribe to a task | `job spawn` | `launch {}` / `async {}` | `async` |
| onFinish | `job recv` (blocks until the value ARRIVES — zero polling) | `await()` / Flow `collect` | `await` / `readTMVar` |
| onError | `job recv --timeout` raises → `try/catch`; error VALUES (`types.nu` `err`) for expected failures | `recover` / kap `onError` / Flow `catch` | `try` / `Either` |
| watch for changes | `watch` (file/dir event stream) | Flow on a callback | `stm` retry / `async` |
| "is it ready?" as a predicate | `wait-until deadline probe` (the deadline is MANDATORY) | kap `Schedule` / `withMaxDuration` | `race` + timeout |
| process completion | `cmd \| complete` (exit_code/stdout/stderr as values) | `Process.waitFor()` + typed streams | `readProcess` |
| many tasks, all results | `async.nu` `traverse-jobs --timeout` | kap `.with` / `traverseSettled` | `concurrently` |

## The three anti-patterns

1. **Sleep-as-synchronization** — `sleep 300; run-task`: a duration guessing at completion. The hook's shape: a `sleep` followed by more statements in the same command.
2. **The polling loop** — `while { not ready } { sleep 1s; check }`: a blind sleep inside a cycle. `wait-until` IS this loop, written once, with a deadline and an explicit interval (the `nushell-typing.nu` hook warns on the while+sleep shape; kap-detekt's `ManualWaitLoop` rule is the Kotlin-side mechanic).
3. **Sleep-then-hope at scale** — the sleep that "usually works": it fails exactly when the task is slower than the guess, and the failure is silent (the task runs anyway, unobserved).

## The one exception (measured, narrow)

A **≤ 2 s mechanical race gap** between two steps that cannot be event-ordered — the launchd `bootout → bootstrap` gap is the only measured case. It is a fixed delay between MECHANICAL steps (not waiting for any task's completion), it is short, and it sits between two statements the system genuinely needs spaced. Anything longer, or anything waiting for WORK, is the anti-pattern.

## How to apply

- **Nushell:** `job spawn` + `job send` / `job recv --timeout` (the timeout raises on expiry → try/catch = the error branch); `watch` for change events; `cmd | complete` for process exit; `wait-until` for readiness predicates. Jobs are threads — they die with the process; durable watchers go to launchd (WatchPaths) or a Ghostty tab.
- **Kotlin:** coroutines with structured concurrency (the scope owns its children — cancellation propagates), Flow for streams (subscribe/collect, `catch`, `onCompletion`), kap for the typed shapes (`recover`, `Schedule`, KapStream's named backpressure). `Thread.sleep` as synchronization is the bug the detekt rule names.
- **Haskell:** `async` (`concurrently`, `race` — the deadline via `race` with a timer), STM (`takeTMVar` is the onFinish event), `Either`/`ExceptT` for the error branch. `threadDelay` as synchronization is the same anti-pattern.
- **The deadline is not optional:** every mechanism above pairs the wait with a budget (`--timeout`, `withMaxDuration`, `race`), because "wait for the event" without a budget is a hang wearing a subscription's clothes.

## Sources

- Owner's words, 28/11: "subscribe to thisTask(), onFinish do something, on error do other thing" — the rule stated against `sleep 300 seconds, execute then this (that may take 90 seconds)`.
- `~/Projects/nushell-fp/mods/async.nu` (the jobs applicative, per-call tags), `mods/wait.nu` (the bounded predicate), `mods/types.nu` (the error branch as values).
- `nushell-kb/notes/reactive-jobs.md` (the jobs recipe), `fp-kb/notes/defer-law-nu.md` (the laziness islands), `fp-kb/notes/concurrency-reactive.md` (backpressure as a named value).
- kap LAWS.md (Process laws, KapStream laws, Schedule the semiring); kap-detekt-rules `ManualWaitLoop` (the Kotlin mechanic).
- Hooks: `nushell-law.nu` (blind sleep ≥ 10 s DENIED; sleep-as-synchronization WARNED), `nushell-typing.nu` (while+sleep warned).
