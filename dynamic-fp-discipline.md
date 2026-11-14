# How dynamic FP disciplines itself — the Elixir/Ramda dictionary

Sources: José Valim (dashbit) on FP in Erlang/Elixir, Ramda docs, Reddit
"Can a language be functional without typing?" — distilled 2026-11-14.
Nushell is a dynamically-typed FP language; these are the disciplines the
successful dynamic-FP communities converged on.

## The dictionary (their idiom → ours)

| Elixir / Ramda | What it is | nushell-fp equivalent |
|---|---|---|
| `with` (Elixir) | happy-path chaining, early exit on error | `result-bind` chains / `fold-result` |
| `{:ok, x} \| {:error, e}` tuples | every fallible fn returns a tagged tuple | `ok`/`err` tagged records (types.nu) |
| pattern matching heads | dispatch on shape at the boundary | `result-match` / `option-match` (cata) |
| Ramda `lensProp`/`view`/`set`/`over` | composable get/set/update on paths | `get-in` / `set-in` / `update-in` (json.nu) |
| Ramda `pipe`/`compose` | function pipelines | `thread` / `compose` |
| `Enum.map/reduce/filter` pipelines | data-first pipelines | `each`/`reduce`/`where` (builtins) |
| Elixir `Stream` lazy pipelines | deferred evaluation | closures as values + jobs (deferred) |

## The disciplines (what they do WITHOUT static types)

1. **Tagged returns at every fallible boundary** — the tuple IS the type.
   Never return raw null for failure; null is a VALUE, not an absence proof.
2. **Small pure cores, orchestration at the edge** — Elixir apps keep
   business logic in pure modules; GenServers/IO at the boundary. Same as
   our functional-core/imperative-shell law.
3. **Pattern-match to consume, never probe** — you don't `if is_ok(res)`,
   you `case`/match the shape; unreachable branches are a design smell.
   Our equivalent: `result-match` with two closures, not nested ifs.
4. **Pipelines over nesting** — data flows left-to-right; intermediate
   names only when a value is used twice.
5. **Immutability is the default and the assumption** — no defensive
   copies, ever; functions return new values (nushell records/lists are
   persistent — see okasaki-persistence-in-one-paragraph.md).
