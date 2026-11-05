# Questionnaire 2/4 — Concurrencia y reactividad (día a día)

Referencias ejecutables: kap-resilience (Schedule), kap-stream (backpressure),
kap-core (isolation, Ref/SyncCell), detekt rule `ManualWaitLoop`.

## Polling y cadencias

**1. ¿Esperar a que un recurso esté listo?**
❌ `while (true) { if (ready()) break; delay(1.seconds) }` — detekt `ManualWaitLoop` lo
marca; el stop/cancel vive escondido en el cuerpo.
✅ `Kap { probe() }.repeatWhile { !it }.retry(Schedule.spaced(500.milliseconds))`
— cadencia como valor, cancelación y jitter como política.
Por qué: "polling loops as control flow" están prohibidos por doctrina.

**2. ¿Reintentar una llamada que puede fallar?**
❌ retry manual con contador + delay + try/catch.
✅ `Kap { call() }.retry(Schedule.spaced(1.seconds) and Schedule.times(5))`
Por qué: el schedule compone (spaced + times + doUntil) y se testea en virtual time.

**3. ¿Pollar hasta que la fuente quede vacía (drain)?**
❌ loop con `var consecutiveEmpty = 0` y umbrales mágicos.
✅ `KapStream.pollUntilQuiet(progress, Schedule.spaced(50.ms) and Schedule.debounce(3) { it.quiet })`
Por qué: la ventana de silencio es política (debounce), no contador; leyes de
work-only emission y quiet-driven termination ya testeadas.

**4. ¿Delay/jitter en un retry?**
❌ `delay(1000 + Random.nextInt(500))` escrito a mano.
✅ schedule con jitter como política de kap-resilience.
Por qué: el retry a mano olvida cancelación y backoff; el schedule no.

## Backpressure y streams

**5. ¿Productor rápido, consumidor lento?**
❌ `Channel(ChannelCapacity.UNLIMITED)` — OOM diferido.
✅ kap-stream con backpressure NOMBRADO: `Suspend` (exact, default), buffer(n),
conflate, dropOldest, keepLast(n) — escrito en el stage que aplica.
Por qué: la política de presión es una decisión del grafo, no un detalle oculto.

**6. ¿Transformar un Flow en lógica de dominio?**
❌ lógica de negocio dentro de `flow { ... }` con try/catch internos.
✅ `KapStream.from(flow)` y stages `Kap` con las mismas error semantics del resto.
Por qué: los stages componen con retry/isolation/backpressure del framework.

**7. ¿Un "hot" stream compartido entre N consumidores?**
❌ broadcast manual con listas de subscribers mutables.
✅ el grafo de kap-stream con stages y backpressure explícito.
Por qué: subscription/unsubscription manual siempre pierde un caso.

**8. ¿Polling periódico "cada N segundos"?**
❌ `while (true) { work(); delay(N) }`
✅ `KapStream.emitted(Kap { work() }).every(Schedule.spaced(N.seconds))`
(o `Schedule.doUntil { cond }` para cortar por dato).
Por qué: la cadencia es Schedule; `times(n)`/`doUntil` cortan sin banderas booleanas.

## Estructura y cancelación

**9. ¿Lanzar tarea en paralelo y esperar todas?**
❌ `list.map { GlobalScope.launch { ... } }` + join a mano.
✅ grafo con `with`/`zip`/`traverse` de kap — scope estructurado, failure de un
branch cancela los hermanos (ley).
Por qué: sin scope estructurado hay tareas huérfanas al fallar.

**10. ¿Un hijo que falla no debe matar a sus hermanos?**
❌ try/catch por branch a mano.
✅ operador CONVERT (`settled`, `recover`) — corre aislado en su propio
`coroutineScope` (ley Isolation).
Por qué: el aislamiento es ley testeada, no convención.

**11. ¿Capturar CancellationException para "limpiar"?**
❌ `catch (e: Exception) { log }` — se traga la cancelación.
✅ re-throw siempre; limpieza con `finally` o handlers de scope.
Por qué: cancelación sagrada (ley de kap, `CancellationPropertyTest`).

**12. ¿Timeout de una fase?**
❌ `withTimeout` pelado + catch genérico.
✅ `timeout(d)` para fases que DEBEN cancelar; `timeoutAsFailure(d)` cuando el
timeout es un failure reintentable.
Por qué: dos ADTs distintos para dos intenciones distintas.

**13. ¿Sincronizar hilos con sleeps?**
❌ `Thread.sleep(200)` esperando "que llegue el otro hilo".
✅ latches/conditions (patrón `SyncCellTest`) o código suspend con `Channel`/`Ref`.
Por qué: sleep = carrera disfrazada de test verde.

**14. ¿Estado compartido entre coroutines?**
❌ `mutableMapOf` + `synchronized` a mano.
✅ `Ref` (suspending) o `SyncCell` (lock-free, sin suspender, leyes de atomicidad).
Por qué: la mutación compartida solo existe con leyes probadas.

**15. ¿Un callback de librería que no puede suspender?**
❌ meter lógica suspend adentro con runBlocking.
✅ `SyncCell`/atomicos + un Channel para despachar al mundo suspend.
Por qué: el borde no-suspend no bloquea; el puente es explícito.

**16. ¿Colas de trabajo internas?**
❌ `ArrayDeque` + thread propio.
✅ kap-stream/Channel con backpressure + scope estructurado.
Por qué: el runtime ya resuelve cancelación y presión; no reimplementar (kap
"wraps the runtime, never reimplements it").

**17. ¿Reintentos infinitos?**
❌ `retry` sin tope "porque siempre eventualmente sale".
✅ schedule con `times(n)` o `withMaxDuration(...)` — budget explícito.
Por qué: reintentos sin límite = bomba de recursos con nombre optimista.

**18. ¿Circuit breaker casero?**
❌ contador de fallos manual + flag booleano.
✅ `withCircuitBreaker(...)` de kap-resilience (con isolation y métricas).
Por qué: el breaker tiene estados y leyes; casero olvida la mitad-abierto.

**19. ¿Ejecutar en paralelo y tomar el primero que responde?**
❌ dos `async` + cancelar el perdedor a mano.
✅ `firstSuccessOf` (CONVERT + isolation).
Por qué: la carrera es un operador con ley, no dos futures sueltos.

**20. ¿Stream que debe procesar TODO sin perder nada?**
❌ buffer/conflate "por las dudas".
✅ backpressure `Suspend` (exact, default) — nada se cae, el sink frena al source.
Por qué: default exacto = la pérdida requiere decisión explícita, no accidente.

**21. ¿Testear concurrencia?**
❌ tests con sleeps y "espero que pase".
✅ virtual time (kap-stream: 39 tests, todos virtual time) o latches reales.
Por qué: sleep-test = flaky verde; virtual time = determinista y rápido.

**22. ¿Enviar trabajo a otro thread pool?**
❌ `thread { ... }` manual.
✅ dispatcher/executor inyectado como borde; el grafo decide.
Por qué: el dispatch es configuración, no lógica.

**23. ¿Un job periódico del sistema (el ejemplo del stack)?**
❌ loop infinito en un hilo.
✅ LaunchAgent/scheduler externo que dispara; el proceso hace una unidad y sale
(o KapStream.emitted().every(schedule) dentro de un proceso residente).
Por qué: la cadencia pertenece al scheduler; el proceso es una función.

**24. ¿Métricas de la concurrencia?**
❌ counters en variables estáticas.
✅ el tracer/SPI (KapTracer) y Prometheus (patrón agent-brain: /metrics scrapeado).
Por qué: la observabilidad también es un borde tipado.

**25. ¿"async esperar" como API pública?**
❌ exponer `fun doIt(): CompletableFuture` y `suspend fun doItS()` duplicados.
✅ una sola entrada suspend; el mundo no-suspend se adapta en el borde.
Por qué: dos APIs = dos verdades que divergen.
