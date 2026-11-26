# Questionnaire 3/4 — Testing and CI (day to day)

Executable reference: kap (Kotest laws, virtual time), agent-brain (eval gate,
e2e-real against the real binary, contract tests file↔Kafka).

## Unit and property

**1. A unit test that needs to mock the DB?**
❌ mocking the repo in a test of the "service".
✅ testing the pure core directly; the integration of edges goes to the integration layer.
Why: if the core needs mocks, the effect is not at the edge.

**2. A new abstraction?**
❌ a commit with neither a law nor a property test.
✅ an explicit law + `*LawsTest.kt` with checkAll/Arb (kap pattern).
Why: without a law there is no substitutability; with a law, refactoring is safe.

**3. Testing that "the first error cuts short"?**
❌ asserting only the result.
✅ side-effect flags: verify that the skipped side did NOT execute (kap pattern
FailurePathLawsTest).
Why: short-circuit is a promise about effects, not only about values.

**4. Test data generators?**
❌ one-off hardcoded data.
✅ generators (Arb) for property tests + a minimal concrete case for regressions.
Why: random finds what the example does not; the minimal case documents.

**5. A production bug?**
❌ direct fix and deploy.
✅ regression test first (red) → fix → green → commit.
Why: the test is the memory of the bug; the fix without a test comes back.

## Integration

**6. A real DB in integration tests?**
❌ SQLite/H2 "approximation" of the dialect.
✅ Testcontainers with the real DB (pg with pgvector, agent-brain compose pattern).
Why: the real dialect bites at runtime, not in H2.

**7. Kafka/Redpanda in tests?**
❌ simulating the topic with lists.
✅ real Redpanda + contract test: the same fixtures through file-transport and through Kafka
must produce the same DB (agent-brain golden pattern).
Why: the transport↔handler contract is what gets tested.

**8. Testing that the app works against ITS real client?**
❌ testing only against the server you wrote.
✅ e2e with the real protocol against the installed binary (agent-brain: e2e against
the installed MCP plugin, not against a stub).
Why: the stub shares your same assumption errors.

## E2E / black-box

**9. What does an e2e black-box touch?**
❌ importing internal classes of the module to "fix" the test.
✅ only the public interface: HTTP/CLI/bus; assertions on observable effects
(rows in pg, messages in the topic, status codes).
Why: a black-box that touches internals stops being a black-box.

**10. The e2e environment?**
❌ "similar" with mocked services.
✅ as real as possible: real containers, identical seeds, synthetic production
data (the owner's ambiguous "similar to reality").
Why: bugs live in the real combination, not in each piece.

**11. How not to make the e2e slow and unstable?**
❌ booting the world per test.
✅ an environment shared per suite, deterministic seeds, a reset per test only
of the state that mutates.
Why: e2e is the expensive layer; isolation is bought in the state, not in the infrastructure.

## Virtual time and determinism

**12. Testing code that waits/retries?**
❌ sleep in the test "to give it time".
✅ virtual time (kap-stream: ALL the tests in virtual time) or an injected Schedule
with a controlled clock.
Why: deterministic, and the flaky ones became impossible.

**13. Race conditions in tests?**
❌ leaving the test green by luck and moving on.
✅ reproduce with deterministic stress (N threads × M ops, latches) and fix the
design (Ref/SyncCell), not the test.
Why: kap SyncCellTest: the law is proven under real contention.

## CI and gates

**14. Does the pre-push hook run the whole suite?**
❌ yes — it eats the agents and the flow (measured 30/10/2026).
✅ push with `--no-verify`; the quality gate is remote CI.
Why: the owner's rule in AGENTS.md; the local hook does not scale.

**15. When do you commit?**
❌ piling up hours without a commit.
✅ every verifiable logical unit (fix, feature, suite) = immediate commit+push.
Why: a stall must not be able to wipe out hours of work (AGENTS.md rule).

**16. A quality gate for retrieval/eval?**
❌ "eyeballing" the RAG/eval results.
✅ a numeric gate in CI with a threshold (agent-brain: recall@5 ≥ 0.9) + run artifacts.
Why: the gate is the operational definition of "it works".

**17. A law test that fails?**
❌ deleting it / skipping it "temporarily".
✅ either the code violated the law (fix the code) or the law was badly written (fix the law,
with justification in the commit).
Why: the laws are the contract; weakening them is lying to yourself.

**18. Coverage as the goal?**
❌ chasing a coverage %.
✅ pure core at 100% naturally; laws + pyramid as the goal; the % is a symptom,
not a target.
Why: the pure core is tested almost for free; the coverage of the edges comes from
integration/e2e.

**19. Tests that depend on order?**
❌ test B presupposes what test A did.
✅ every test sets up and cleans its own state; random order viable.
Why: order-dependence is global state in disguise.

**20. A flaky test "red every now and then"?**
❌ retrying it in CI until it passes.
✅ make it deterministic (virtual time, latches, seeds) and fix the real cause.
Why: retry = normalizing the non-determinism you are going to have in prod.
