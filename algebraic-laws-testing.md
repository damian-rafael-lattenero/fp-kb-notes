# Leyes algebraicas → property tests

Una abstracción sin ley es decoración. En kap, TODA abstracción pública tiene leyes
property-testeadas con Kotest (inputs aleatorios) — ese es el estándar del owner.

## El patrón

1. Definí la abstracción junto con sus leyes (Functor/Applicative/Monad/Monoid/isolation…).
2. Cada ley = un property test con generadores aleatorios (`Kotest`: `checkAll`, Arb).
3. Los tests de leyes viven en módulos separados (`IsolationLawsTest.kt`,
   `ValidatedLawsTest.kt`, `CancellationPropertyTest.kt`, `KapStreamLawsTest.kt`,
   `FailurePathLawsTest.kt`) — se identifican por nombre y sobreviven refactors.
4. Una ley no se "testea con asserts puntuales": se testea con generadores sobre
   valores arbitrarios del dominio.

## Leyes que conviene conocer de memoria

- Functor: identidad, composición de maps.
- Applicative: identidad, homomorfismo, interchange, composición.
- Monad: left identity, right identity, asociatividad (monad chaining).
- Monoid: asociatividad + elemento neutro (para fold/accumulate).
- Validated: acumulación asociativa y preservación de orden (NEL append).
- Cancelación: `CancellationException` NUNCA se captura/convierte/acumula — sagrada.
- Streams: estrategia de backpressure, orden y cancelación (KapStreamLawsTest).

## Cuándo exigir property tests

- Abstracción nueva con ley → property test obligatorio (checklist de la skill).
- Invariantes de dominio que son difíciles de ejemplificar (rangos, orden, límites).
- Concurrencia: leyes con tiempo virtual (ver [[testing-pyramid]]), nunca sleeps.

## Anti-dogma

Si la "abstracción" no tiene ley verificable y no compone, probablemente sea una
función disfrazada — escribila como función simple.
