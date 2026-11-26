# Kotlin 2.4.x feature map for the owner's repos (2026-11-17)

All four Kotlin repos (kap, agent-brain, bot/zcode-bot-kotlin, whatsdigest-kt) are
ALREADY on `kotlin = "2.4.21"`. This note is therefore a **use-it** map, not an
upgrade plan: the features below are available today and should be reached for by
default. Sources: kotlinlang.org `whatsnew24` (2.4.0, Jul 14 2026) and
`whatsnew2420` (2.4.20, Sep 7 2026).

## Stable in 2.4.0 — use without opt-in

- **Context parameters** (`context(name: Type)`) — the headline feature and the
  FP-relevant one. It is the capability-injection / Reader pattern without the
  monad ceremony: functions declare what capability they need, call sites supply
  it implicitly, the pure shape of the function is unchanged.
  - Use for cross-cutting capabilities: `context(meter: Meter)`, `context(clock:
    Clock)`, `context(rng: Random)` — instead of threading them as parameters
    through every layer. Fits kap's design (Meter SPI) and the bot's effectful
    edges: the pure core stays pure, the context carries the effectful capability
    (see pure-core-effects-edges.md).
  - Still experimental inside the feature: **explicit context arguments** at the
    call site (`sendNotification(emailSender = x)`, opt-in
    `-Xexplicit-context-arguments` — also the fix for overload ambiguity when two
    overloads differ only by context parameter) and **callable references** to
    context-parameter functions.
- **Explicit backing fields** — a property can expose a different public type than
  its private field (`private field`, public accessor) without a full custom
  accessor dance.
- `@all` meta-target for properties and the new defaulting rules for use-site
  annotation targets.

## Experimental but worth adopting (one-line opt-ins)

- **Collection literals** (`-Xcollection-literals`): `val shapes: List<String> =
  ["a", "b"]`; custom containers join in via `operator fun of(vararg ...)`, so
  nested literals can build matrices/ADTs directly. Use where the expected type is
  already declared.
- **Improved compile-time constants** (`-Xintrinsic-const-evaluation`): const
  evaluation of `.lowercase()/.uppercase()/.trim()` on const strings, unsigned
  ops, `enum.name`, marked with `IntrinsicConstEvaluation`.
- **`@IntroducedAt("1.2")`** on newly added optional parameters generates the
  hidden version-based overloads automatically — the right tool for keeping kap's
  published API binary-compatible (replaces hand-kept deprecated overloads; do
  not combine with `@JvmOverloads`).
- **`returnsResultOf()` contract** (`-Xallow-returns-result-of`) teaches the
  unused-return-value checker which higher-order results are ignorable.
- **Map fallbacks** (`ExperimentalStdlibApi`): for `Map<K, V?>` the new
  `getOrElseIfNull/getOrPutIfNull` (treat stored null like missing) vs
  `getOrElseIfMissing/getOrPutIfMissing` (treat stored null as a value) make the
  null-vs-missing choice explicit in the name. `getOrPutIfMissing` also makes
  negative caching correct: a stored null is returned without re-invoking the
  default (exactly the cache semantics the brain's breaker/replay wants).

## 2.4.20 additions (Experimental unless noted)

- **`allDistinct()` / `allDistinctBy()` / `allEqual()` / `allEqualBy()`** on
  collections, sequences and arrays (`ExperimentalStdlibApi`) — replaces the
  hand-rolled `set.size == list.size` idiom for uniqueness and "all same" checks.
- **Lazy assertion messages** in `kotlin.test` (`ExperimentalKotlinTestApi`):
  `assertTrue(x > 0) { "got $x" }`, `assertEquals(expected, actual) { ... }` — the
  message lambda runs only on failure. Prefer these overloads in new tests; they
  also feed the power-assert plugin.
- **`StackTraceRecoverable`** (`ExperimentalStdlibCoroutineSupportApi`): custom
  exceptions with non-standard constructors override
  `copyForStackTraceRecovery()` so kotlinx.coroutines stack-trace recovery keeps
  the domain fields (error code, partition, offset...) instead of falling back.
  Relevant for the bot's typed error hierarchy.
- **`when` over JVM 21 compiles to `invokedynamic` — stable and on by default**
  in 2.4.20 (no action needed).
- JVM: Java 26 bytecode supported (2.4.0); annotations written into Kotlin
  metadata by default.

## Stable stdlib API to reach for

- `kotlin.uuid.Uuid` is STABLE cross-platform (parsing null on invalid, `<`/`>`
  comparable). Only V4/V7 *generation* remains experimental.
- `isSorted() / isSortedDescending() / isSortedWith() / isSortedBy() /
  isSortedByDescending()` — short-circuiting order checks without sorting.
- `UInt.toBigInteger() / ULong.toBigInteger()` on the JVM.

## Build-tools compatibility

- K2.4.0 supports Gradle 7.6.3–9.5.0; 2.4.20 adds Gradle 9.7.0. KSP in the repos
  is `2.3.12` and pairs fine with 2.4.21. Do not bump Kotlin past what KSP/AGP
  support without checking both.

## What NOT to do

- Do not rewrite valid code to "add context parameters" everywhere — they are for
  real cross-cutting capabilities, not for regular data flow (anti-dogma law).
- Do not enable `-Xallow-returns-result-of` blindly: it produces pre-release
  binaries older compilers cannot read — gate it per module that publishes.
