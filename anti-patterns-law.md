# The anti-patterns law — never do these (owner law, 2026-11-21)

Standing order from the owner, engraved after the brain.nu dispatch
refactor: **never ship nested else-if chains or any other known
anti-pattern**. Each entry: THE ANTI-PATTERN → THE PATTERN (the fix).
The nushell-craft checklist and the owner's own kata laws are the base;
every "measured" entry below bit us in real code.

## Dispatch & flow

1. **if/else-if dispatch chains** → the MODE TABLE: priority-ordered
   (predicate → variant) rows where the FIRST holding predicate wins —
   the precedence lives in the row order, never in nested branches —
   plus a dispatch table (mode → closure) and a uniform payload (every
   mode reads the same fields; the classifier coalesces question/search/
   save into one `text`). Measured: brain.nu's 5-arm chain became
   `mode-table` + `pick-mode` (pure, no if) + `dispatch-table` — all four
   modes verified, zero if in the flow. The intermediate shape (one
   else-if chain moved into a `pick-mode` classifier) is STILL the
   anti-pattern: the owner rejected it — the chain must DIE, not relocate.
   The same table works for pure CLASSIFIER mappings: ram-clean's
   family-of (regex → family) became a predicate table where the login
   exclusion lives in ROW PRECEDENCE (the `^login` row precedes `^logi`)
   because rust regex has no lookahead — measured 21/11, caught by the
   owner's diff-ask AFTER it shipped: the RAG serves the law on query, it
   does not lint while writing; the mechanical layer (a hook that greps
   for else-if chains) is the pending upgrade.
2. **Orphaned `else` / `else if` on a fresh line** — after a one-line
   `if (c) { x }`, an `else` starting the NEXT LINE parses as a command
   (`Command 'else' not found`, same family as orphaned `or`/`and`).
   → Keep `} else if ... {` glued to the closing brace.
3. **Boolean flag soup for modes** → a tagged mode record decided once
   (parse-don't-validate: flags parsed into one variant, not probed all
   over the flow).
4. **Deeply nested conditionals** → guard clauses / early return; the
   happy path stays flat.
5. **The dangling verification chain** — `a; b; c` where an earlier step
   legitimately exits non-zero silently kills the rest (measured: a
   `fleet-errors` exit 1 aborted everything after it in the chain).
   → Isolate possibly-failing steps in `do { } | complete` and branch on
   the exit code; never chain diagnostics after a possible failure.

## Errors & boundaries

6. **Null-probing mid-pipeline** → parse once at the boundary into tagged
   values (`some`/`ok`, `complete` records), branch on the tag downstream.
7. **Exceptions crossing logic** → errors as values at the edges (Kotlin
   Either/Result channels; nu `complete` records), never a thrown error
   inside business flow.
8. **Empty catch / swallowed failures** — a failure must speak or travel;
   silence is a lie.
9. **Unbreakable tokens in rendered tables** → hard-wrap with spaces
   (newlines inside cells trigger a nu width-calc inconsistency — measured
   405-char borders vs 164-char rows).

## State & concurrency

10. **Blind busy-wait / long sleeps** → jobs + mailboxes (`job recv
    --timeout`), `watch` streams, or the probe-inside-a-job pattern with a
    deadline.
11. **Unbounded retries** → bounded attempts with backoff and an honest
    failure at the end.
12. **Orphaned background tasks** → every task has an owner that survives
    it (launchd for fleet services, job tracking for session work).
13. **`mut` captured inside `each`/`where` closures** → parse error; keep
    mutation in the driver loop, closures pure over immutable captures.

## Types & naming

14. **Opaque types** (`List<List<Map<Integer,String>>>`, bare String with
    hidden meaning) → precise ADTs; the test: can a domain reader know
    what each value is from the signature?
15. **Stringly-typed values** → tagged kinds/variants.
16. **Magic numbers/strings** → named consts beside the code they govern.

## Nushell-specific

17. **Bare glob `ls` on zero matches** → parse error kills the script;
    wrap `try { ls pattern } catch { [] }` (hb-*, lora plists — measured).
18. **Piped git output trusted raw** → git emits ANSI even piped on this
    machine and can arrive binary; `ansi strip` + route to file before
    parsing. One near-miss: an ANSI-wrapped "master" escaped a protected
    filter and almost got `branch -d`'d.
19. **Parens in prose inside `$"..."`** → command call. Rewrite without
    them.
20. **`(let ...)`** → parse error; `let` is a statement, never inside
    parens.
21. **Display-swallow** — a final pipeline after other statements loses
    its value → `print (...)` what matters, or make it the last statement.
22. **Blind `sleep` ≥ 10 s** → hook-denied and style error; measured
    retry-gaps or event streams.
23. **Computed duration values into a nested `nu script` argv** → pass
    the flag as a STRING (`--since $"($h)hr"`); the duration type cannot
    stringify into argv (measured).
24. **Duplicating an existing script's logic** → orchestrate the script
    verbatim (`complete`) — day.nu composes deploy-status/fleet-errors;
    when one improves, the brief improves free.
25. **Decorative indicators / filler / fake status** — every ticker,
    progress bar, and claim must be honest; measure, don't assume.

## Verification

26. **Shipping without the live run** — every script's plan/fix/usage
    paths get executed before the parte; the verify-before-execute law
    caught a `master` deletion near-miss in worktree-sweep.
27. **Measuring with `str length` on rendered tables** → nu pads lines to
    the width; count the corner `┐` position (or right-trim) — several
    "giant table" panics were padding ghosts.
