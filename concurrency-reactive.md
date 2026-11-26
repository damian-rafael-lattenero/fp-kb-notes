# Declarative concurrency (the kap doctrine)

Concurrency is NOT written as loops or as threads: it is the composition of values
with explicit policies. kap's detekt rule `ManualWaitLoop` makes it mechanical.

## Laws of the doctrine

1. **The cadence is a value (`Schedule`), not a loop.** `while(true) { poll(); delay(1s) }`
   is FORBIDDEN (detekt `ManualWaitLoop`). Idiomatic:
   `Kap { api.poll() }.repeatWhile { it == null }.retry(Schedule.spaced(1.seconds))`.
   The delay, the jitter, the stop and the cancellation remain as policy.
2. **Backpressure is a named value in every stage** (kap-stream). Strategies:
   Suspend (exact, default — nothing is ever lost), buffer, conflate, drop oldest/newest,
   keep-last-n. The choice is written in the stage where it applies.
3. **Drain with a silence window, not with counters**: `pollUntilQuiet` +
   `Schedule.debounce(n) { it.quiet }` — it ends by policy (n consecutive empty
   polls), not by a counter in the loop; an explicit budget (`Schedule.times`,
   `withMaxDuration`) is a declared early-stop.
4. **Structured, always**: one scope per phase, children cancelled if a branch fails
   (kap law: "failure path of `with` cancels siblings"). Forbidden: `GlobalScope`,
   a loose `CoroutineScope()`, orphan tasks.
5. **Isolation for convert/retry**: conversion operators run in their own
   `coroutineScope` (Isolation law) — a child that fails becomes a value, it does not
   cancel the operator or external siblings.
6. **Sacred cancellation**: `CancellationException` is never caught or converted;
   for a retryable timeout use `timeoutAsFailure(d)`, not a bare `timeout(d)`
   (which throws cancellation and every retry re-throws it).
7. **Shared state**: immutability > `Ref` (suspending) > `SyncCell` (lock-free,
   without suspending, same laws). A loose mutable object in the domain is a future bug.
8. **Forbidden**: `Thread.sleep` in production code and in tests; manual threads;
   `runBlocking` outside main/test; retries without a schedule or a limit.

## Scheduling as composition

`Schedule.spaced(d)`, `Schedule.times(n)`, `Schedule.doUntil { }`,
`Schedule.debounce(n) { p }`, combined with `and` — the policy is data that is
tested in virtual time.

## FRP (behavior that folds events)

Derived state = fold of events (`RenderState` in the U5 render): a single place
where the state folds, immutable events come in, new state comes out. No
mutable state synchronized by hand between listeners.
