# Concurrencia declarativa (la doctrina kap)

La concurrencia NO se escribe como loops ni como hilos: es composición de valores
con políticas explícitas. El detekt rule `ManualWaitLoop` de kap lo hace mecánico.

## Leyes de la doctrina

1. **El cadence es un valor (`Schedule`), no un loop.** `while(true) { poll(); delay(1s) }`
   está PROHIBIDO (detekt `ManualWaitLoop`). Idiomático:
   `Kap { api.poll() }.repeatWhile { it == null }.retry(Schedule.spaced(1.seconds))`.
   El delay, el jitter, el stop y la cancelación quedan como política.
2. **Backpressure es un valor nombrado en cada stage** (kap-stream). Estrategias:
   Suspend (exact, default — nunca se pierde nada), buffer, conflate, drop oldest/newest,
   keep-last-n. La elección se escribe en el stage donde aplica.
3. **Drain con ventana de silencio, no con contadores**: `pollUntilQuiet` +
   `Schedule.debounce(n) { it.quiet }` — termina por política (n polls vacíos
   consecutivos), no por un contador en el loop; un budget explícito
   (`Schedule.times`, `withMaxDuration`) es early-stop declarado.
4. **Estructurada siempre**: scope por fase, hijos cancelados si un branch falla
   (ley de kap: "failure path of `with` cancels siblings"). Prohibido: `GlobalScope`,
   `CoroutineScope()` suelto, tareas huérfanas.
5. **Aislamiento para convert/retry**: operadores de conversión corren en su propio
   `coroutineScope` (ley Isolation) — un hijo que falla se convierte en valor,
   no cancela al operador ni a hermanos externos.
6. **Cancelación sagrada**: `CancellationException` nunca se captura ni convierte;
   para timeout-retryable usar `timeoutAsFailure(d)`, no `timeout(d)` pelado
   (que lanza cancellation y todo retry lo re-lanza).
7. **Estado compartido**: inmutabilidad > `Ref` (suspending) > `SyncCell` (lock-free,
   sin suspender, mismas leyes). Un objeto mutable suelto en dominio es un bug futuro.
8. **Prohibidos**: `Thread.sleep` en código de producción y en tests; hilos manuales;
   `runBlocking` fuera de main/test; reintentos sin schedule ni límite.

## Scheduling como composición

`Schedule.spaced(d)`, `Schedule.times(n)`, `Schedule.doUntil { }`,
`Schedule.debounce(n) { p }`, combinados con `and` — la política es un dato que
se testea en tiempo virtual.

## FRP (behavior que pliega eventos)

Estado derivado = fold de eventos (`RenderState` en el render U5): un solo lugar
donde el estado pliega, eventos inmutables entran, estado nuevo sale. Nada de
estado mutable sincronizado a mano entre listeners.
