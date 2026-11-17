# FP-KB — memoria de diseño funcional del owner (corpus del brain)

Objetivo: que cualquier LLM (GLM/ZCode) programe **por defecto** con los principios
del owner: Haskell en máxima pureza como referencia denotacional, Kotlin como FP
aplicada en la práctica, tipos que hacen inválido lo inválido, errores como valores,
concurrencia declarativa y pirámide de tests completa.

## Cómo usar esta KB (directiva)

1. Antes de escribir, diseñar o refactorizar código no trivial en los repos del owner
   (kap, bot, agent-brain, zcode-bot-kotlin, ZCode): `rag_query` del brain con el patrón
   (ej: "kap Validated error accumulation", "traverse Either kotlin", "e2e black-box real app").
2. La ley canónica es la skill `fp-denotational-design` (se carga en cada sesión de código).
   Esta KB aporta profundidad, ejemplos y el porqué — no reemplaza la skill.
3. Anti-dogma también es ley: si una función simple es más clara, gana la función simple.

## Archivos

- [pure-core-effects-edges.md](pure-core-effects-edges.md) — la ley central: núcleo puro, efectos al borde, ADTs, errores como valores
- [kap-abstractions.md](kap-abstractions.md) — el mapeo kap: dónde viven Functor/Applicative/Monad/Validated/Ref
- [algebraic-laws-testing.md](algebraic-laws-testing.md) — leyes algebraicas → property tests (Kotest)
- [kotlin-fp-practice.md](kotlin-fp-practice.md) — idiomas Kotlin aplicados (sealed, value class, suspend, Flow)
- [typescript-6-7-features.md](typescript-6-7-features.md) — TS 6.0 defaults + TS 7.0 native Go port (8–12x, --checkers/--builders, side-by-side with @typescript/typescript6, 7.1 API beta) + fork adoption recipe
- [concurrency-reactive.md](concurrency-reactive.md) — concurrencia declarativa: backpressure, cancelación, límites
- [testing-pyramid.md](testing-pyramid.md) — unit/integration/e2e/e2e-black-box + property tests
- [bibliography.md](bibliography.md) — el canon del owner: qué leer para qué (Haskell puro ↔ Kotlin aplicado)
