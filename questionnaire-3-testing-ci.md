# Questionnaire 3/4 — Testing y CI (día a día)

Referencia ejecutable: kap (leyes Kotest, virtual time), agent-brain (eval gate,
e2e-real contra binario real, contract tests file↔Kafka).

## Unit y property

**1. ¿Un unit test que necesita mockear la DB?**
❌ mockear el repo en un test del "servicio".
✅ testear el núcleo puro directamente; la integración de bordes va a capa integration.
Por qué: si el core necesita mocks, el efecto no está en el borde.

**2. ¿Una abstracción nueva?**
❌ commit sin ley ni property test.
✅ ley explícita + `*LawsTest.kt` con checkAll/Arb (patrón kap).
Por qué: sin ley no hay substitutabilidad; con ley, refactorizar es seguro.

**3. ¿Testear que "el primer error corta"?**
❌ assert solo del resultado.
✅ side-effect flags: verificar que el lado salteado NO ejecutó (patrón kap
FailurePathLawsTest).
Por qué: short-circuit es una promesa de efectos, no solo de valores.

**4. ¿Generadores de datos de test?**
❌ datos hardcodeados únicos.
✅ generadores (Arb) para property tests + mínimo caso concreto para regresiones.
Por qué: aleatorio encuentra lo que el ejemplo no; el caso mínimo documenta.

**5. ¿Un bug de producción?**
❌ fix directo y deploy.
✅ test de regresión primero (rojo) → fix → verde → commit.
Por qué: el test es la memoria del bug; el fix sin test reaparece.

## Integration

**6. ¿DB real en tests de integración?**
❌ SQLite/H2 "aproximación" del dialecto.
✅ Testcontainers con la DB real (pg con pgvector, patrón agent-brain compose).
Por qué: el dialecto real muerde en runtime, no en H2.

**7. ¿Kafka/Redpanda en tests?**
❌ simular el topic con listas.
✅ Redpanda real + contract test: mismos fixtures por file-transport y por Kafka
deben dar la misma DB (patrón golden de agent-brain).
Por qué: el contrato transporte↔handler es lo que se testea.

**8. ¿Testear que la app funciona contra SU cliente real?**
❌ testear solo contra el servidor que escribiste.
✅ e2e con el protocolo real contra el binario instalado (agent-brain: e2e contra
el plugin MCP instalado, no contra un stub).
Por qué: el stub comparte tus mismos errores de supuesto.

## E2E / black-box

**9. ¿Qué toca un e2e black-box?**
❌ importar clases internas del módulo para "arreglar" el test.
✅ solo interfaz pública: HTTP/CLI/bus; assertions sobre efectos observables
(rows en pg, mensajes en topic, status codes).
Por qué: black-box que toca internals deja de ser black-box.

**10. ¿Ambiente de e2e?**
❌ "parecido" con servicios mockeados.
✅ tan real como sea posible: contenedores reales, seeds idénticos, datos de
producción sintética (el ambiguo "similar a la realidad" del owner).
Por qué: los bugs viven en la combinación real, no en cada pieza.

**11. ¿Cómo no vuelver el e2e lento e instable?**
❌ arrancar el mundo por test.
✅ ambiente compartido por suite, seeds deterministas, reinicio por test solo
del estado que muta.
Por qué: e2e es la capa cara; el aislamiento se compra en el estado, no en la infra.

## Tiempo virtual y determinismo

**12. ¿Testear code que espera/reintenta?**
❌ sleep en el test "para darle tiempo".
✅ virtual time (kap-stream: TODOS los tests en virtual time) o Schedule inyectada
con clock controlado.
Por qué: determinista, y los flaky se volvieron imposibles.

**13. ¿Race conditions en tests?**
❌ dejar el test verde por suerte y seguir.
✅ reproducir con stress determinista (N threads × M ops, latches) y arreglar el
diseño (Ref/SyncCell), no el test.
Por qué: kap SyncCellTest: la ley se prueba bajo contención real.

## CI y gates

**14. ¿El pre-push hook corre la suite completa?**
❌ sí — se come a los agentes y al flujo (medido 30/10/2026).
✅ push con `--no-verify`; el gate de calidad es CI remoto.
Por qué: regla del owner en AGENTS.md; el hook local no escala.

**15. ¿Cuándo se commitea?**
❌ acumular horas sin commit.
✅ cada unidad lógica verificable (fix, feature, suite) = commit+push inmediato.
Por qué: un stall no debe poder borrar horas de trabajo (regla AGENTS.md).

**16. ¿Gate de calidad de retrieval/eval?**
❌ "eyebollear" los resultados del RAG/eval.
✅ gate numérico en CI con umbral (agent-brain: recall@5 ≥ 0.9) + artefactos del run.
Por qué: el gate es la definición operativa de "funciona".

**17. ¿Un test de leyes que falla?**
❌ borrarlo/skip "temporal".
✅ o el código violó la ley (fix código) o la ley estaba mal escrita (fix ley, con
justificación en el commit).
Por qué: las leyes son el contrato; debilitarlas es mentirse.

**18. ¿Cobertura como objetivo?**
❌ perseguir % de cobertura.
✅ núcleo puro al 100% natural; leyes + pirámide como objetivo; el % es síntoma,
no meta.
Por qué: el núcleo puro se testea casi gratis; la cobertura de bordes la dan
integration/e2e.

**19. ¿Tests que dependen del orden?**
❌ test B presupone lo que hizo test A.
✅ cada test monta y limpia su estado; orden aleatorio viable.
Por qué: el orden-dependiente es un estado global disfrazado.

**20. ¿Flaky test "rojo de vez en cuando"?**
❌ reintentarlo en CI hasta que pase.
✅ determinarlo (tiempo virtual, latches, seeds) y arreglar la causa real.
Por qué: retry = normalizar la no-determinación que vas a tener en prod.
