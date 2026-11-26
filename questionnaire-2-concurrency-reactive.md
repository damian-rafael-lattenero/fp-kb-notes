# Questionnaire 2/4 — Concurrency and reactivity (day to day)

Executable references: kap-resilience (Schedule), kap-stream (backpressure),
kap-core (isolation, Ref/SyncCell), detekt rule `ManualWaitLoop`.

## Polling and cadences

**1. Waiting for a resource to be ready?**
❌ `while (true) { if (ready()) break; delay(1.seconds) }` — detekt `ManualWaitLoop` flags
it; the stop/cancel lives hidden inside the body.
✅ `Kap { probe() }.repeatWhile { !it }.retry(Schedule.spaced(500.milliseconds))`
— cadence as a value, cancellation and jitter as policy.
Why: "polling loops as control flow" are forbidden by doctrine.

**2. Retrying a call that can fail?**
❌ manual retry with a counter + delay + try/catch.
✅ `Kap { call() }.retry(Schedule.spaced(1.seconds) and Schedule.times(5))`
Why: the schedule composes (spaced + times + doUntil) and is tested in virtual time.

**3. Polling until the source is empty (drain)?**
❌ loop with `var consecutiveEmpty = 0` and magic thresholds.
✅ `KapStream.pollUntilQuiet(progress, Schedule.spaced(50.ms) and Schedule.debounce(3) { it.quiet })`
Why: the silence window is policy (debounce), not a counter; the laws of
work-only emission and quiet-driven termination are already tested.

**4. Delay/jitter in a retry?**
❌ `delay(1000 + Random.nextInt(500))` written by hand.
✅ schedule with jitter as a kap-resilience policy.
Why: the hand-made retry forgets cancellation and backoff; the schedule does not.

## Backpressure and streams

**5. Fast producer, slow consumer?**
❌ `Channel(ChannelCapacity.UNLIMITED)` — deferred OOM.
✅ kap-stream with NAMED backpressure: `Suspend` (exact, default), buffer(n),
conflate, dropOldest, keepLast(n) — written in the stage where it applies.
Why: the pressure policy is a decision of the graph, not a hidden detail.

**6. Turning a Flow into domain logic?**
❌ business logic inside `flow { ... }` with internal try/catch.
✅ `KapStream.from(flow)` and `Kap` stages with the same error semantics as the rest.
Why: the stages compose with the framework's retry/isolation/backpressure.

**7. A "hot" stream shared among N consumers?**
❌ manual broadcast with mutable lists of subscribers.
✅ the kap-stream graph with explicit stages and backpressure.
Why: manual subscription/unsubscription always loses a case.

**8. Periodic polling "every N seconds"?**
❌ `while (true) { work(); delay(N) }`
✅ `KapStream.emitted(Kap { work() }).every(Schedule.spaced(N.seconds))`
(or `Schedule.doUntil { cond }` to cut on data).
Why: the cadence is Schedule; `times(n)`/`doUntil` cut without boolean flags.

## Structure and cancellation

**9. Launching tasks in parallel and waiting for all of them?**
❌ `list.map { GlobalScope.launch { ... } }` + manual join.
✅ a graph with kap's `with`/`zip`/`traverse` — structured scope, the failure of one
branch cancels the siblings (law).
Why: without a structured scope there are orphan tasks when something fails.

**10. A child that fails must not kill its siblings?**
❌ manual try/catch per branch.
✅ the CONVERT operator (`settled`, `recover`) — it runs isolated in its own
`coroutineScope` (Isolation law).
Why: isolation is a tested law, not a convention.

**11. Catching CancellationException to "clean up"?**
❌ `catch (e: Exception) { log }` — it swallows the cancellation.
✅ always re-throw; clean up with `finally` or scope handlers.
Why: sacred cancellation (kap law, `CancellationPropertyTest`).

**12. Timeout of a phase?**
❌ bare `withTimeout` + generic catch.
✅ `timeout(d)` for phases that MUST cancel; `timeoutAsFailure(d)` when the
timeout is a retryable failure.
Why: two distinct ADTs for two distinct intentions.

**13. Synchronizing threads with sleeps?**
❌ `Thread.sleep(200)` waiting for "the other thread to arrive".
✅ latches/conditions (`SyncCellTest` pattern) or suspend code with `Channel`/`Ref`.
Why: sleep = a race disguised as a green test.

**14. Shared state between coroutines?**
❌ `mutableMapOf` + hand-written `synchronized`.
✅ `Ref` (suspending) or `SyncCell` (lock-free, without suspending, atomicity laws).
Why: shared mutation exists only with tested laws.

**15. A library callback that cannot suspend?**
❌ putting suspend logic inside it with runBlocking.
✅ `SyncCell`/atomics + a Channel to dispatch to the suspend world.
Why: the non-suspend edge does not block; the bridge is explicit.

**16. Internal work queues?**
❌ `ArrayDeque` + its own thread.
✅ kap-stream/Channel with backpressure + structured scope.
Why: the runtime already solves cancellation and pressure; do not reimplement it (kap
"wraps the runtime, never reimplements it").

**17. Infinite retries?**
❌ `retry` with no cap "because it always eventually succeeds".
✅ schedule with `times(n)` or `withMaxDuration(...)` — an explicit budget.
Why: retries without a limit = a resource bomb with an optimistic name.

**18. A home-made circuit breaker?**
❌ a manual failure counter + a boolean flag.
✅ kap-resilience's `withCircuitBreaker(...)` (with isolation and metrics).
Why: the breaker has states and laws; a home-made one forgets half-open.

**19. Running in parallel and taking the first one to answer?**
❌ two `async` + cancelling the loser by hand.
✅ `firstSuccessOf` (CONVERT + isolation).
Why: the race is an operator with a law, not two loose futures.

**20. A stream that must process EVERYTHING without losing anything?**
❌ buffer/conflate "just in case".
✅ `Suspend` backpressure (exact, default) — nothing falls off, the sink brakes the source.
Why: exact by default = loss requires an explicit decision, not an accident.

**21. Testing concurrency?**
❌ tests with sleeps and "I hope it passes".
✅ virtual time (kap-stream: 39 tests, all virtual time) or real latches.
Why: a sleep-test = flaky green; virtual time = deterministic and fast.

**22. Sending work to another thread pool?**
❌ manual `thread { ... }`.
✅ dispatcher/executor injected as an edge; the graph decides.
Why: dispatch is configuration, not logic.

**23. A periodic system job (the example of the stack)?**
❌ an infinite loop in a thread.
✅ an external LaunchAgent/scheduler that triggers it; the process does one unit and exits
(or KapStream.emitted().every(schedule) inside a resident process).
Why: the cadence belongs to the scheduler; the process is a function.

**24. Concurrency metrics?**
❌ counters in static variables.
✅ the tracer/SPI (KapTracer) and Prometheus (agent-brain pattern: /metrics scraped).
Why: observability is also a typed edge.

**25. "async await" as a public API?**
❌ exposing duplicated `fun doIt(): CompletableFuture` and `suspend fun doItS()`.
✅ a single suspend entry point; the non-suspend world is adapted at the edge.
Why: two APIs = two truths that diverge.
