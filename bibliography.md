# Bibliografía canónica del owner (qué leer para qué)

El canon está organizado por pilar. Regla de uso en RAG: esta lista es el MAPA;
la profundidad vive en las notas curadas y en los libros (que NO están indexados
por copyright — solo sus ideas destiladas aquí y en fuentes libres).

## Teoría de categorías (el mapa denotacional)
- **Category Theory for Programmers** (Milewski) — *libre online*; LA referencia
  para functor/applicative/monad con ojos de programador. Yoneda, adjunciones, monads.
- **Seven Sketches** (Fong & Spivak) — *libre*; composición aplicada, óptica,
  recursos/monoidales. Para pensar diseño como Wiring.
- **String Diagrams for CS** (Piedeleu & Zanasi) — *libre*; notación de string
  diagrams para razonar pipelines.
- Awodey / Leinster (Basic Category Theory, *libre*) — rigor matemático.
- Mac Lane (Categories for the Working Mathematician) — la fuente última.
- Riehl (Category Theory in Context) — contexto y ejemplos.

## Haskell (pureza de referencia)
- **Haskell Programming from First Principles** (Allen & Moronuki) — fundamentos
  de tipos/laziness/sintaxis; el "why" profundo.
- **Haskell Programming** (Hutton) — formal y compacto; semántica denotacional.
- **Parallel and Concurrent Programming in Haskell** (Marlow) — *libre*; la base
  denotacional de la doctrina de concurrencia (STM, estructurada).
- **Purely Functional Data Structures** (Okasaki) — estructuras persistentes;
  por qué inmutabilidad no cuesta lo que se teme.
- LYAH / Real World Haskell — *libres*; introducción y práctica clásica.
- Soar with Haskell (Wu) — moderno; mónadas en diseño real.

## Tipos
- **Types and Programming Languages** (Pierce) — teoría de tipos seria; ADTs y
  sistemas con fundamentos.
- **Thinking with Types** (Maguire) — programación a nivel de tipos en Haskell.
- **Type-Driven Development with Idris** (Brady) — *libre*; tipos que dirigen el
  diseño (el espíritu de "inválido irrepresentable" llevado al límite).
- Harper (PFPL) — semántica de lenguajes tipados.

## FP aplicada / Kotlin
- **Domain Modeling Made Functional** (Wlaschin) — EL libro del estilo del owner:
  dominio como ADT + funcional; leer para diseño de dominio.
- **Grokking Simplicity** (Normand) — separar cálculo de acción; para explicar
  por qué núcleo puro/efectos al borde.
- **Functional Programming in Kotlin** (Vermeulen, Bjarnason, Chiusano) — el
  puente directo Haskell→Kotlin; aritmética de typeclasses en JVM.
- **FP in Scala** (Chiusano & Bjarnason) — el original de la línea (fp-kb notes
  heredan muchos ejemplos).
- **Kotlin Coroutines: Deep Dive** (Elizarov, conceptual) — structured concurrency.
- **Effective Kotlin** (Moskała) — idiomas JVM; complemento pragmático.

## Reactivo y arquitectura
- **Reactive Design Patterns** (Kuhn et al.) — backpressure, isolation, resilient
  pipelines: la base de la doctrina kap-stream/resilience.
- **Functional Reactive Programming** (Blackheath & Jones) — FRP clásico; behavior
  que pliega eventos (el fold de RenderState).
- **Functional Design and Architecture** (Granin) — cómo se ve una arquitectura
  funcional en producción.
- **Domain-Driven Design** (Evans) + **Clean Architecture** (Martin) — bordes y
  lenguaje; usar con filtro anti-dogma.

## Tests
- Kap mismo: LAWS.md + `docs/design/error-semantics.md` — el canon ejecutable.
- Property-Based Testing with PropEr/FsCheck/Hedgehog (libres) — para el patrón
  checkAll/Arb.

## Mapa rápido de consulta
| Necesito... | Ir a |
|---|---|
| decidir si una abstracción vale | Milewski (leyes) + anti-dogma skill |
| modelar un dominio | Wlaschin + questionnaire-1 |
| elegir Either/Validated | kap error-semantics + questionnaire-1 |
| diseñar retry/backpressure | kap-resilience/kap-stream + questionnaire-2 |
| decidir tests | testing-pyramid + questionnaire-3 |
| sellar la ley mecánica | detekt rules + questionnaire-4 |
