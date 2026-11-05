# Pirámide de tests del owner (unit → e2e black-box)

El estándar: 4 capas + property tests + tiempo virtual. Lo que hace kap y agent-brain
es la referencia ejecutable.

## 1. Unit (núcleo puro)

- El núcleo puro se testea sin mocks: es matemática (dado input → output).
- Si un unit test necesita mockear IO, el diseño está mal: mové el efecto al borde.
- Assertions deterministas; sin tiempo real.

## 2. Property tests (leyes e invariantes)

- Kotest `checkAll` + generadores; cada ley una propiedad ([[algebraic-laws-testing]]).
- Nombres canónicos: `*LawsTest.kt`, `*PropertyTest.kt`.
- kap-kotest trae los helpers; usarlos antes de reinventar generadores.

## 3. Integration (bordes con deps reales de mentira realista)

- SPIs/adapters contra Testcontainers (pg real, redpanda real) o fakes tipados.
- La concurrencia se testea determinista: **latches y condiciones, NUNCA sleeps**
  (patrón de `SyncCellTest.kt`: threads reales + latches; patrón kap-stream: virtual time).

## 4. E2E y E2E black-box (la app real)

- E2E: la app real arrancada, protocolo real, ambiente lo más parecido a producción
  (agent-brain: `make e2e-real` — el protocolo MCP real contra el binario instalado).
- Black-box: SOLO la interfaz pública (HTTP/bus/CLI), nada de internals; assertions
  sobre efectos observables (rows en pg, mensajes en Kafka, respuestas HTTP).
- Los suites de calidad son gates en CI con umbral (agent-brain: `eval` recall gate 0.9;
  no es "sugerencia", es el gate).

## Reglas transversales

- Tiempo virtual para todo lo asíncrono (`advanceTime`/clocks inyectados); sleeps baneados.
- Cada bug de producción muere como test primero (regresión) y recién después el fix.
- El gate de calidad es CI, no el pre-push hook local (ver AGENTS.md Git).
- Tests de leyes NO se borran ni se debilitan para "arreglar" el build: si la ley
  falla, el código está roto.
