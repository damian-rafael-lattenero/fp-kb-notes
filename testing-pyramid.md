# The owner's test pyramid (unit → e2e black-box)

The standard: 4 layers + property tests + virtual time. What kap and agent-brain do
is the executable reference.

## 1. Unit (pure core)

- The pure core is tested without mocks: it is mathematics (given input → output).
- If a unit test needs to mock IO, the design is wrong: move the effect to the edge.
- Deterministic assertions; no real time.

## 2. Property tests (laws and invariants)

- Kotest `checkAll` + generators; each law one property ([[algebraic-laws-testing]]).
- Canonical names: `*LawsTest.kt`, `*PropertyTest.kt`.
- kap-kotest brings the helpers; use them before reinventing generators.

## 3. Integration (edges with real deps in a realistic fake)

- SPIs/adapters against Testcontainers (real pg, real redpanda) or typed fakes.
- Concurrency is tested deterministically: **latches and conditions, NEVER sleeps**
  (`SyncCellTest.kt` pattern: real threads + latches; kap-stream pattern: virtual time).

## 4. E2E and E2E black-box (the real app)

- E2E: the real app started, real protocol, an environment as close to production as
  possible (agent-brain: `make e2e-real` — the real MCP protocol against the installed binary).
- Black-box: ONLY the public interface (HTTP/bus/CLI), no internals; assertions on
  observable effects (rows in pg, messages in Kafka, HTTP responses).
- Quality suites are gates in CI with a threshold (agent-brain: `eval` recall gate 0.9;
  it is not a "suggestion", it is the gate).

## Cross-cutting rules

- Virtual time for everything asynchronous (`advanceTime`/injected clocks); sleeps banned.
- Every production bug dies as a test first (regression), and only then the fix.
- The quality gate is CI, not the local pre-push hook (see AGENTS.md Git).
- Law tests are NOT deleted or weakened to "fix" the build: if the law fails, the code is broken.
