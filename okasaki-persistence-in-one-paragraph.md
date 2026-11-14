# Okasaki in one paragraph — why immutability here is free

Source: Chris Okasaki, "Purely Functional Data Structures" (1996 thesis /
1998 book) — distilled 2026-11-14. The single idea that matters for daily
nushell/Kotlin work:

A persistent data structure never destroys old versions when updated —
`upsert` on a record returns a NEW record and the old one remains valid,
because updates share structure (the new record points at the untouched
fields) instead of copying. That is why in nushell
`$cfg | set-in [db port] 999` is safe to hand around while `$cfg` stays
intact, and why the Kotlin bot can snapshot state records without deep
copies. Okasaki's deeper contribution: with laziness (and in our world,
with the runtime's built-in structural sharing), even AMORTIZED structures
(hyper-ephemeral ones like bankers' queues) stay efficient under
persistence — the practical takeaway being: immutability's cost is a myth
for everyday data shapes (records, lists, small maps); you pay real costs
only with huge hot mutable buffers — which belong behind a process
boundary (Elixir GenServer / a job thread), not inside your data flow.
