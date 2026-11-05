# El mapeo kap: las abstracciones ya existen

kap es el framework funcional del owner (Kotlin, 5.x). Regla dura: **no reinventes** —
si kap ya tiene la abstracción, usala; si una función simple es más clara, no la
introduzcas. Las leyes algebraicas están property-testeadas con Kotest: refactorizar
con estos combinadores es seguro (la ley garantiza substitutabilidad).

## Mapping Haskell → kap

| Concepto Haskell | En kap |
|---|---|
| Functor / `fmap` | `map` |
| Applicative / `ap` | `.with` |
| Monad / `bind` | `andThen` |
| Currying + validación de tipos | `@KapTypeSafe` |
| Backpressure (Reactive Streams) | ADT `Backpressure` |
| FRP behavior (estado que pliega eventos) | fold de `RenderState` (núcleo de render U5) |
| `newtype` / domain types | value class + `@KapTypeSafe` |
| `IORef` / `MVar` (sin suspender) | `Ref.sync` / `SyncCell` |
| ST/concurrency state | `Ref` (suspending) |

## Leyes de Kap (Functor, Applicative, Monad — todas property-testeadas)

- Functor: identidad (`fa.map { it } == fa`), composición (`fa.map(g).map(f) == fa.map { f(g(it)) }`)
- Applicative: identidad, homomorfismo, interchange, composición asociativa
- Monad: left identity, right identity, asociatividad de `andThen`

## Validated: Applicative, NO Monad (decisión de diseño citable)

`Validated` (combinadores `withV`/`zipV`) acumula errores: `invalid(e1) withV invalid(e2)`
acumula ambos en `NonEmptyList`. Ser Monad forzaría short-circuit y destruiría la
acumulación → applicative-only **a propósito**. Para validaciones de formularios/inputs
donde querés TODOS los errores: `Validated`. Para pipelines secuenciales donde el primer
error corta: `Either` + `andThen`.

## Ley de aislamiento (CONVERT/RETRY)

Operadores convert/retry (`settled`, `traverseSettled`, `recover`, `recoverWith`,
`orElse`, `firstSuccessOf`, `catching`, `retry`, `withCircuitBreaker`) corren su operando
dentro de su propio `coroutineScope` (kap-core `Isolation.kt`; escape hatch público:
`Kap<A>.isolated()`). Garantía: el primer fallo de un hijo paralelo se observa como
fallo ordinario; el coroutine del operador NO se cancela; los hermanos externos no se
afectan. Referencia: `IsolationLawsTest.kt` + `IsolationResilienceTest.kt`.

## SyncCell / Ref.sync: mutación acotada y con leyes

Para SPIs que no pueden suspender (tracer, listeners, shutdown hooks): `SyncCell`
(register atómico lock-free). Leyes: atomicidad (no se pierde escrituras), RMW
correcto bajo contención, **sin suspensión ni locks**, misma semántica que `Ref`
(`get`/`set`/`update`/`getAndUpdate`/`modify`). Cualquier otra mutación compartida
→ sospechar; el default es `Ref` suspending o inmutabilidad.

## Resiliencia incluida

retry con schedules, circuit breaker (`withCircuitBreaker`), timeouts, bulkheads —
ya existen en kap-resilience con su ley de aislamiento. Nunca armar retry/timeout
a mano con coroutines sueltas.
