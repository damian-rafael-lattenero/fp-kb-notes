# Event-bound waits — the reactive rule of thumb

**Owner law, 28/11: a wait is bound to an EVENT, never to a guessed duration.** Every wait carries three things: the completion event, an error branch, and a deadline. "Sleep 300 seconds, then run this" is forbidden; "subscribe to the task, do X when it finishes, do Y when it errors" is the only shape. Time is never the synchronization mechanism — completion is. This is one rule of thumb across ALL three fleet languages, not a nushell quirk.

## The vocabulary (one concept, four languages)

| The reactive piece | Nushell | Kotlin | Haskell |
|---|---|---|---|
| subscribe to a task | `job spawn` | `launch {}` / `async {}` | `async` |
| onFinish | `job recv` (blocks until the value ARRIVES — zero polling) | `await()` / Flow `collect` | `await` / `readTMVar` |
| onError | `job recv --timeout` raises → `try/catch`; error VALUES (`types.nu` `err`) for expected failures | `recover` / kap `onError` / Flow `catch` | `try` / `Either` |
| watch for changes | `watch` (file/dir event stream) | Flow on a callback | `stm` retry / `async` |
| "is it ready?" as a predicate | `retry-probe` (deadline + backoff, pull-only services) | kap `Schedule` / `withMaxDuration` | `race` + timeout |
| process completion | `cmd \| complete` (exit_code/stdout/stderr as values) | `Process.waitFor()` + typed streams | `readProcess` |
| many tasks, all results | `async.nu` `traverse-jobs --timeout` | kap `.with` / `traverseSettled` | `concurrently` |

## Which event? The recipe table (measured 7/12)

| The thing you are waiting for | The mechanism | Where it lives |
|---|---|---|
| a child process finishing | `job spawn` + `job recv`, or `cmd` + `complete` | nushell jobs |
| a FILE or SOCKET appearing (a channel, a token, a plist) | `wait-for-path path timeout_ms` — `watch` on the dir wakes the caller, the deadline is the failure branch | `~/Scripts/lib/deploy.nu` |
| a file becoming FRESH (heartbeat, log, state) | `wait-fresh path since deadline`; armed = `wait-armed` | `~/Scripts/lib/deploy.nu` |
| a LINE appearing in an append-only log | watch the log's dir, scan on each event, bounded deadline | the script's own wait |
| an HTTP service that only polls (no push) | `retry-probe` with the deadline and backoff | `~/Scripts/lib/retry.nu` |
| a foreign or launchd app exiting | a bounded, short poll IS the exception: a process exit is an absence event with no file to watch (build-install-waiter, 2 s) | documented exception |
| a human closing the app | a WatchPaths LaunchAgent on the app's lock file (vacuum-db) | launchd |

Receipt (7/12): `deploy-fork-and-retire.nu` waited for `daemon-local.sock` + `.token` with a 2 s `while`/`sleep` loop. The files ARE events; the wait became two `wait-for-path` calls under one 90 s budget, and the fork deploy still rehearses rc 0.

## The three anti-patterns

1. **Sleep-as-synchronization** — `sleep 300; run-task`: a duration guessing at completion. The hook's shape: a `sleep` followed by more statements in the same command.
2. **The polling loop** — `while { not ready } { sleep 1s; check }`: a blind sleep inside a cycle. The typing hook warns on the while+sleep shape; kap-detekt's `ManualWaitLoop` rule is the Kotlin-side mechanic. The library replacement is the wait primitive for the actual event (the table above), never a hand-rolled cycle.
3. **Sleep-then-hope at scale** — the sleep that "usually works": it fails exactly when the task is slower than the guess, and the failure is silent (the task runs anyway, unobserved).

## The one exception (measured, narrow)

A **≤ 2 s mechanical race gap** between two steps that cannot be event-ordered — the launchd `bootout → bootstrap` gap is one measured case. The second is the **foreign process exit**: the event exists, but neither a file nor a handle exposes it, so a bounded short poll (build-install-waiter, 2 s) is the lawful observer; the deadline stays the failure branch. Both are narrow: no waiting for WORK, no guessed completion. Anything longer, or anything waiting for WORK, is the anti-pattern.

## How to apply

- **Nushell:** `job spawn` + `job send` / `job recv --timeout` (the timeout raises on expiry → try/catch = the error branch); `watch` for change events; `cmd | complete` for a child's exit; `wait-for-path` / `wait-fresh` for file events; `retry-probe` for a pull-only readiness check. Jobs are threads — they die with the process; durable watchers go to launchd (WatchPaths) or a Ghostty tab.
- **Kotlin:** coroutines with structured concurrency (the scope owns its children — cancellation propagates), Flow for streams (subscribe/collect, `catch`, `onCompletion`), kap for the typed shapes (`recover`, `Schedule`, KapStream's named backpressure). `Thread.sleep` as synchronization is the bug the detekt rule names.
- **Haskell:** `async` (`concurrently`, `race` — the deadline via `race` with a timer), STM (`takeTMVar` is the onFinish event), `Either`/`ExceptT` for the error branch. `threadDelay` as synchronization is the same anti-pattern.
- **The deadline is not optional:** every mechanism above pairs the wait with a budget (`--timeout`, `withMaxDuration`, `race`), because "wait for the event" without a budget is a hang wearing a subscription's clothes.

## Sources

- Owner's words, 28/11: "subscribe to thisTask(), onFinish do something, on error do other thing" — the rule stated against `sleep 300 seconds, execute then this (that may take 90 seconds)`.
- `~/Projects/nushell-fp/mods/async.nu` (the jobs applicative, per-call tags), `mods/types.nu` (the error branch as values); `~/Scripts/lib/deploy.nu` (`wait-for-path`, `wait-fresh`, `wait-armed`) and `~/Scripts/lib/retry.nu` (`retry-probe`). `wait-until` and `mods/wait.nu` were erased in the 5/12 migration, not replaced by a same-named loop.
- `nushell-kb/notes/reactive-jobs.md` (the jobs recipe), `fp-kb/notes/defer-law-nu.md` (the laziness islands), `fp-kb/notes/concurrency-reactive.md` (backpressure as a named value).
- kap LAWS.md (Process laws, KapStream laws, Schedule the semiring); kap-detekt-rules `ManualWaitLoop` (the Kotlin mechanic).
- Hooks (owner law 2026-12-08): `nushell-law.nu` and `nu-law.nu` DENY `sleep`, `while`, `until`, `loop` and file-existence polls in every mapped language (nu, kt, py, ts/js, go, rs, hs); every effectful step logs with `log-step`; a wait attempt caps at 60 s. `kotlin-law.nu` denies `Thread.sleep` and `while` in Kotlin, main and test.
