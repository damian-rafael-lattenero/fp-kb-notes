# Questionnaire 4/4 — Arquitectura, proceso y leyes mecánicas

## Arquitectura

**1. ¿Dónde viven los efectos en un módulo nuevo?**
❌ repartidos "donde haga falta".
✅ un borde declarado (SPI/interfaz/adapter) + núcleo puro; señalar el archivo
exacto de los efectos es parte del review (checklist skill).
Por qué: si no podés señalarlos, los efectos se reprodujeron como hongos.

**2. ¿Framework funcional/reactivo "porque sí"?**
❌ incorporar Arrow/Reactor/kap a un script de 50 líneas.
✅ función simple primero; framework cuando hay composición real que lo justifica.
Por qué: anti-dogma de la ley; la abstracción cuesta más que la función hasta
que la composición la paga.

**3. ¿Reescribir código viejo "para que sea funcional"?**
❌ refactor cosmético de código que no estás tocando.
✅ la ley aplica a código nuevo y a piezas que ya se modifican.
Por qué: el churn sin valor rompe blame/historia y arriesga bugs.

**4. ¿Un módulo que importa de todo?**
❌ core que depende de ktor/jdbc/kafka.
✅ core sin deps de IO; adapters en módulos aparte (patrón kap: kap-core sin
ktor; kap-ktor aparte).
Por qué: el core compilable y testeable sin mundo.

**5. ¿API nueva con operación de error?**
❌ operador sin disciplina de error declarada.
✅ elegir del decision table (Accumulate/Short-circuit/Convert) + KDoc
`Error semantics: X` (normativo en kap).
Por qué: el mixing accidental de disciplinas es el bug de API clásico.

**6. ¿Naming de operadores validados vs excepciones?**
❌ nombres que no distinguen mundos.
✅ convención normativa kap: sufijo `V` = mundo Validated; sin `V` = mundo
excepciones; `then` = barrera secuencial estructural.
Por qué: el nombre ES la documentación de la semántica de error.

**7. ¿Instrumentación y observabilidad?**
❌ prints/logs sueltos por el core.
✅ SPI de tracing (KapTracer.onEvent) + Prometheus en el borde (patrón agent-brain).
Por qué: la observabilidad es un efecto más: vive en el borde.

## Leyes mecánicas (el peldaño más bajo de la escalera)

**8. ¿Regla repetida 3+ veces en review?**
❌ confiar en la memoria del reviewer.
✅ escalar: memory (hecho) → skill (procedimiento) → detekt/hook (ley mecánica).
Por qué: kap lo hace (detekt `ManualWaitLoop`); el linter no se cansa.

**9. ¿Busy-wait en el código?**
❌ while(true)+delay/sleep.
✅ Schedule como valor (kap-resilience) o `watch`/eventos (nu/kap-stream); el
detekt rule marca el loop.
Por qué: la cadencia es política testeable, no código.

**10. ¿Estilo/format en review?**
❌ comentarios de formatting en PRs.
✅ formatter + detekt en CI; el humano revisa diseño, no comas.
Por qué: ley mecánica = herramienta; review humano = semántica.

## Proceso y agentes

**11. ¿Subagente trabajando en el repo principal?**
❌ checkout directo en master del working tree.
✅ worktree dedicado `agent/<slug>`; solo el padre mergea (regla AGENTS.md).
Por qué: el aislamiento evita acoplamiento y clones no deseados.

**12. ¿Commit de un subagente?**
❌ commit local sin push.
✅ commit+push `--no-verify` por unidad lógica; el stall no borra horas.
Por qué: regla dura del owner (medido: 4.5h perdidas una vez).

**13. ¿Un aprendizaje de método repetido?**
❌ vivir solo en la conversación.
✅ auto-memory (hecho) → skill (procedimiento) → detekt/hook (ley mecánica);
proponer la promoción al 2º strike.
Por qué: la escalera del owner; nada importante vive solo en chat.

**14. ¿Documento de diseño antes de una API grande?**
❌ PR de 3000 líneas que "es más fácil de revisar junto".
✅ spec normativa primero (kap: SPEC-5.0-concurrency.md, error-semantics.md con
"future directions = design intent, NO behavior").
Por qué: el spec dice qué es normativo y qué es intento; el PR implementa.

**15. ¿Documentación que puede mentir?**
❌ docs que prometen lo que el código no hace.
✅ docs marcadas normative/no-implemented; cada operador documentado con su
disciplina de error; LAWS.md sincronizado con los tests.
Por qué: kap mantiene LAWS.md como contrato ejecutable — doc y test son el mismo
hecho visto de dos lados.
