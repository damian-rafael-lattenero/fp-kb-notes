# Questionnaire 4/4 — Architecture, process and mechanical laws

## Architecture

**1. Where do effects live in a new module?**
❌ spread around "wherever needed".
✅ a declared edge (SPI/interface/adapter) + pure core; pointing to the exact
file of the effects is part of the review (skill checklist).
Why: if you cannot point at them, the effects have multiplied like mushrooms.

**2. A functional/reactive framework "just because"?**
❌ pulling Arrow/Reactor/kap into a 50-line script.
✅ a simple function first; a framework when there is real composition that justifies it.
Why: the anti-dogma of the law; the abstraction costs more than the function until
composition pays for it.

**3. Rewriting old code "to make it functional"?**
❌ cosmetic refactor of code you are not touching.
✅ the law applies to new code and to pieces that are already being modified.
Why: churn without value breaks blame/history and risks bugs.

**4. A module that imports everything?**
❌ a core that depends on ktor/jdbc/kafka.
✅ a core with no IO deps; adapters in separate modules (kap pattern: kap-core without
ktor; kap-ktor apart).
Why: a core that compiles and can be tested without the world.

**5. A new API with an error operation?**
❌ an operator with no declared error discipline.
✅ choose from the decision table (Accumulate/Short-circuit/Convert) + KDoc
`Error semantics: X` (normative in kap).
Why: the accidental mixing of disciplines is the classic API bug.

**6. Naming of validated operators vs exceptions?**
❌ names that do not distinguish worlds.
✅ kap's normative convention: the suffix `V` = the Validated world; without `V` = the
exception world; `then` = a structural sequential barrier.
Why: the name IS the documentation of the error semantics.

**7. Instrumentation and observability?**
❌ loose prints/logs around the core.
✅ a tracing SPI (KapTracer.onEvent) + Prometheus at the edge (agent-brain pattern).
Why: observability is one more effect: it lives at the edge.

## Mechanical laws (the lowest rung of the ladder)

**8. A rule repeated 3+ times in review?**
❌ relying on the reviewer's memory.
✅ escalate: memory (fact) → skill (procedure) → detekt/hook (mechanical law).
Why: kap does it (detekt `ManualWaitLoop`); the linter does not get tired.

**9. Busy-wait in the code?**
❌ while(true)+delay/sleep.
✅ Schedule as a value (kap-resilience) or `watch`/events (nu/kap-stream); the
detekt rule flags the loop.
Why: the cadence is testable policy, not code.

**10. Style/format in review?**
❌ formatting comments in PRs.
✅ formatter + detekt in CI; the human reviews design, not commas.
Why: mechanical law = tool; human review = semantics.

## Process and agents

**11. A subagent working in the main repo?**
❌ a direct checkout of master in the working tree.
✅ a dedicated worktree `agent/<slug>`; only the parent merges (AGENTS.md rule).
Why: isolation avoids coupling and unwanted clones.

**12. A subagent's commit?**
❌ a local commit without a push.
✅ commit+push `--no-verify` per logical unit; a stall does not wipe out hours.
Why: the owner's hard rule (measured: 4.5h lost once).

**13. A method lesson that repeats?**
❌ living only in the conversation.
✅ auto-memory (fact) → skill (procedure) → detekt/hook (mechanical law);
propose the promotion at the 2nd strike.
Why: the owner's ladder; nothing important lives only in chat.

**14. A design document before a large API?**
❌ a 3000-line PR that "is easier to review together".
✅ a normative spec first (kap: SPEC-5.0-concurrency.md, error-semantics.md with
"future directions = design intent, NO behavior").
Why: the spec says what is normative and what is intent; the PR implements.

**15. Documentation that can lie?**
❌ docs that promise what the code does not do.
✅ docs marked normative/no-implemented; every operator documented with its
error discipline; LAWS.md synchronized with the tests.
Why: kap keeps LAWS.md as an executable contract — doc and test are the same
fact seen from two sides.
