# Parse, don't validate — the ADT boundary law

Source: Alexis King, "Parse, don't validate" (lexi-lambda.github.io, 2019) —
distilled 2026-11-14 and mapped to our ecosystems (nushell-fp types.nu, kap
Validated, the bot's wire records).

## The principle

When data enters a system, do not CHECK it and keep passing around a value
that might still be invalid. Instead, TRANSFORM it once, at the boundary,
into a type (a shape) that makes the invalid states unrepresentable.
After the boundary, the rest of the code cannot be wrong about it — the
compiler (or the shape) carries the proof.

- A validation returns bool and leaves the caller holding the same raw value.
- A parse returns a richer value and every downstream consumer is safer.

## Mapping to nushell (no static types — shapes as proofs)

Nushell has no types to carry proofs, so the tagged record IS the proof:
`{tag: "some", value: x}` / `{tag: "ok"|"err"}` (nushell-fp mods/types.nu).

- Parse at the boundary: `open config.json` → immediately
  `traverse-validated` every field → `ok record` or `err [all errors]`.
- Never `if $value != null` scattered mid-pipeline — a mid-pipeline check is
  a validation smell; move it to the boundary parse.
- Functions that CAN fail return `ok`/`err`; the caller composes with
  `result-bind` / handles with `result-match`. The shape enforces it.
- Accumulate at the boundary (traverse-validated), short-circuit in the
  pipeline (traverse-option/fold-result) — the kap ruling.

## Mapping to kap

Validated IS this principle: `.withV` accumulates parse failures; the graph
after the boundary only sees valid data. Same in the Kotlin bot: wire
records parse once at the edge (BotCommands Context), the core never re-checks.

## How to apply (the checklist)

1. Where does untrusted data enter? (files, HTTP, argv, other processes)
2. That entry point parses into a tagged/wire shape — ALL errors collected.
3. Downstream: no defensive `if null` — if you feel the need, the parse was
   incomplete; move that rule to the boundary.
4. Invalid states should be hard to build: prefer constructors (`some`, `ok`)
   over hand-rolled records.
