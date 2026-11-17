# TypeScript 6.0 → 7.x: the native era (2026-11-17)

The compiler switched languages: TS 6.0 (Mar 2026) is the FINAL JavaScript-based
compiler; TS 7.0 (Aug 2026) is the faithful port to Go with shared-memory
multithreading. Same type system, same checking behavior (with
`stableTypeOrdering` on, which 7 forces). Sources: devblogs.microsoft.com
"Announcing TypeScript 7.0" and "Announcing TypeScript 6.0",
typescriptlang.org release notes, TS 7.1 beta (Oct 20 2026).

## TS 7.0 — what it actually gives you

- **8–12x faster full builds** (vscode 125.7s → 10.6s; playwright 12.8s → 1.47s),
  and with `--checkers 8` up to ~16x. Editor "first error" latency drops 10–13x.
  Language server: failed commands −80%, server crashes −60% vs TS 6.
- **Parallelism is tunable and mostly deterministic**:
  - `--checkers N` (default 4): fixed number of type-checker workers that divide
    files identically for identical inputs. Increasing helps big repos on many
    cores; decreasing helps memory-starved CI. If any behavior turns out
    order-sensitive, PIN the same `--checkers` value across dev/CI.
  - `--builders N`: parallel project-reference builds (monorepos).
  - `--singleThreaded`: debugging / constrained environments.
- **New LSP-based language server**; `--watch` rebuilt on a Go port of
  @parcel/watcher (stable, cheap cross-platform watching).
- **No public API in 7.0.** TS 7.1 ships the NEW (different) API — 7.1 Beta
  since Oct 20 2026, RC ~Nov 2026. Until then, tools that import the compiler
  (typescript-eslint, API-based tooling) stay on 6.0.
- **Side-by-side recipe** (official): TS 7 provides `tsc`; TS 6 comes as
  `@typescript/typescript6` providing `tsc6` + the re-exported 6.0 API:
  ```json
  {
    "devDependencies": {
      "@typescript/native": "npm:typescript@^7.0.2",
      "typescript": "npm:@typescript/typescript6@^6.0.2"
    }
  }
  ```
  For peer-dependency consumers like typescript-eslint, alias instead:
  `npm install -D typescript@npm:@typescript/typescript6`. Nightlies: `typescript@next`.
- **Template literal types now preserve Unicode code points**: `${infer H}${infer
  T}` over `"😀abc"` yields `["😀", "abc"]` (was surrogate halves). More intuitive,
  but type-level UTF-16 string utils (Length, etc.) need rework.
- **JSDoc/JS analysis reworked**: no `@enum`, no postfix `!`, `typeof v` required
  where a type is expected, Closure-style function syntax gone.
- **NOT yet for embedded-language stacks**: Vue/Svelte/Astro/Angular (Volar &
  friends) need the API and stay on TS 6 for editor support.

## TS 6.0 — the transition release (know the defaults)

New defaults: `strict: true`, `module: esnext`, `noUncheckedSideEffectImports:
true`, `rootDir: "./"` (inner source dirs explicit), `types: []` (old behavior =
`["*"]`), `stableTypeOrdering: true` and non-disableable. Gains: ES2025 lib,
Temporal API types, better inference for `this`-less functions.
Deprecations that become HARD ERRORS in 7.0 (fix in 6 first): `target: es5`,
`downlevelIteration`, `moduleResolution: node/node10/classic` (use
`nodenext`/`bundler`), `module: amd/umd/systemjs/none`, `baseUrl`, `asserts` in
import attributes (use `with`), `esModuleInterop: false`, `alwaysStrict: false`,
`module` keyword in namespaces.

## Owner-stack status and recipe (2026-11-17)

- ZCode fork (`~/Projects/ZCode`): `typescript ^6.0.2`, Node `>=24`, React/Node
  app — no embedded-language blocker. 
- whatsdigest sidecar: strict TS, small surface.
- Recipe: keep `typescript` at 6.0.x for typescript-eslint and any API consumer;
  add `@typescript/native` and run the CI/editor `tsc` leg on 7 for the
  8–12x type-check. Re-evaluate a full switch (drop the alias) when TS 7.1's new
  API ships and typescript-eslint supports it. Gates stay honest: the type-check
  result of 7 on 6-clean code is spec'd to be identical, so this is a pure
  speed win with no checking-behavior drift.
- Vitest/esbuild/swc do not type-check — the `tsc` leg is the only thing TS 7
  accelerates; that IS the slow part of the fork's gate.
