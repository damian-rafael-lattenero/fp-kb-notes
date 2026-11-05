# Questionnaire 1/4 — Dominio, tipos y errores (día a día)

Formato: escenario → ❌ NO HACER → ✅ HACER → por qué. Referencia ejecutable: kap.

## Tipos y dominio

**1. ¿Cómo modelás un campo que no puede ser cualquier String?**
❌ `val email: String` + `if (!email.contains("@")) throw ...` repartido en 5 lugares.
✅ `@JvmInline @KapTypeSafe value class Email(val raw: String)` con smart constructor
`fun Email.Companion.parse(s: String): Either<BadEmail, Email>`.
Por qué: el estado inválido deja de ser representable; el check vive en UN lugar y
el compilador obliga a usarlo.

**2. ¿Cómo modelás una lista que no puede estar vacía?**
❌ `List<Item>` + checks de `isEmpty()` downstream.
✅ `NonEmptyList<A>` (kap/Arrow) — la operación `head` existe sin devolver null.
Por qué: la estructura del tipo reemplaza asserts y ramales defensivos.

**3. ¿Enum, sealed o data class para estados de un flujo?**
❌ `data class Order(var status: String, var paidAt: LocalDate?)` — estados imposibles
("paid sin fecha") representables.
✅ `sealed interface OrderState { data class Draft; data class Paid(val at: Instant) }`
Por qué: el tipo excluye combinaciones imposibles; el `when` es exhaustivo.

**4. ¿Dónde va la lógica de negocio: en el controlador/servicio o en el tipo?**
❌ Service de 400 líneas con ifs por cada caso.
✅ Funciones puras sobre los ADTs, el servicio solo orquesta bordes.
Por qué: dominio puro = testeable sin framework, refactorizable sin miedo.

**5. ¿Un id de entidad es String/Long pelado?**
❌ `fun transfer(from: Long, to: Long)` — swap accidental de args compila.
✅ `fun transfer(from: AccountId, to: AccountId)` con value classes distintas.
Por qué: type-safety de nicho; el compilador detecta el swap.

**6. ¿Cómo agregás un caso nuevo a un union?**
❌ default/else silencioso en el `when`.
✅ `when` exhaustivo sin else — el compilador marca cada site.
Por qué: agregar un caso = lista exacta de lugares a tocar, gratis.

## Errores

**7. ¿Excepciones como control de flujo?**
❌ `throw IllegalArgumentException` para validación de negocio.
✅ `Either<ValidationError, Valid>` como valor de retorno.
Por qué: el caller NO PUEDE olvidar el error (el tipo lo exige); throw es invisible.

**8. ¿Dónde SÍ va throw?**
✅ Bugs/irrecuperables (`requireNotNull`, invariantes violadas) y en el borde para
adaptar libs que lanzan. ❌ Para decisiones de negocio.
Por qué: throw = bug o frontera; nunca flujo esperado.

**9. ¿Acumular errores de validación o cortar en el primero?**
❌ Mezclar: sometimes-first, sometimes-all, según el mood del método.
✅ Disciplina explícita kap: `withV/zipV/traverseV` (Accumulate) vs `andThenV`/
`validated { bind() }` (Short-circuit). KDoc declara `Error semantics: ACCUMULATE`.
Por qué: los tres mundos (Accumulate/Short-circuit/Convert) son una decisión de API,
no un detalle; kap lo hace normativo.

**10. ¿Cómo convertís una excepción de una lib en error de dominio?**
❌ try/catch + log + seguir como si nada.
✅ `catching { ... }` (Convert) → `Either`; el error conserva el token original.
Por qué: conversión explícita y tipada, sin perder la causa.

**11. ¿Qué hace un retry con un timeout cancelado?**
❌ `timeout(d)` pelado dentro de un `retry` — TimeoutCancellationException es una
CancellationException y TODOS los retries la re-lanzan (ley kap).
✅ `timeoutAsFailure(d)` cuando el timeout debe ser failure reintentable.
Por qué: la cancelación es sagrada; el timeout-retryable es otro ADT.

**12. ¿null como "no hay valor"?**
❌ `val next: Page?` + `!!` o `?:` al azar downstream.
✅ `Option<A>` o dominio que evite el caso (`NonEmptyList`, iterator de página).
Por qué: el null-check debe ser imposible, no recordado.

**13. ¿Cómo manejás un error que podés corregir con un fallback?**
❌ try/catch en línea del caller.
✅ `recover` / `orElse` / `firstSuccessOf` — conversión con ley de aislamiento.
Por qué: el fallback es parte del grafo, testeado y aislado.

**14. ¿Logs de errores y manejo de errores son lo mismo?**
❌ log-and-continue en 10 lugares.
✅ El error es un valor que sube; el log vive UNA vez en el borde donde se decide.
Por qué: log+swallow = error silencioso; el valor obliga a decidir.

**15. ¿Excepciones de cancelación en catch-all?**
❌ `catch (e: Exception) { ... }` — atrapa CancellationException y rompe la
concurrencia estructurada (ley kap: cancelación sagrada).
✅ catch específico / re-throw de CancellationException siempre.
Por qué: cancelar es cooperativo; tragarse la cancelación colgará scopes enteros.

## Composición

**16. ¿for + var acumulador?**
❌ `var acc = 0; for (e in list) acc += f(e)`
✅ `list.map { f(it) }.fold(mempty, combine)` o monoid del dominio.
Por qué: fold es la denotación correcta; el monoid hace la suma declarativa.

**17. ¿validar N items y procesarlos?**
❌ loop con ifs + lista mutable de errores.
✅ `items.traverse { validate(it) }` → `Either<E, List<V>>` (o traverseV para acumular).
Por qué: traverse = map + sequence; la forma corta no pierde el error.

**18. ¿cadenas de pasos que pueden fallar?**
❌ `val a = step1(); if (a == null) return; val b = step2(a); ...`
✅ `step1().andThen { step2(it) }.andThen { step3(it) }` (bind).
Por qué: el pipeline es una expresión; el error propaga por la ley.

**19. ¿dos validaciones independientes que deben fallar juntas?**
❌ validar A, si ok validar B (pierde el error de A si B falla).
✅ `valid(f) withV valid(g)` — applicative acumula ambos.
Por qué: applicative ≠ monad por una razón; kap lo codificó en Validated.

**20. ¿mutar una colección mientras la recorro?**
❌ `for (x in l) if (p(x)) l.remove(x)` — ConcurrentModification.
✅ `l.filterNot(::p)` — nueva colección.
Por qué: transformación declarativa, sin estado interno compartido.

**21. ¿cachear estado entre llamadas?**
❌ `private var cache = mutableMapOf<...>()` sin sincronización.
✅ `Ref.sync`/`SyncCell` (leyes de atomicidad) o inmutabilidad + copy-on-write.
Por qué: la única mutación permitida es la que tiene leyes probadas.

**22. ¿una función que calcula Y también escribe en DB?**
❌ `fun price(cart): Int` que además guarda log.
✅ `fun price(cart): Int` pura + el caller (borde) persiste.
Por qué: testabilidad y transparencia referencial; el efecto es visible en el tipo
del caller.

**23. ¿parámetro booleano que cambia el comportamiento?**
❌ `process(x, true)` — true ¿qué?
✅ ADT `sealed interface Mode { object Dry; object Apply }`.
Por qué: el call site se lee solo; agregar modos no rompe callers.

**24. ¿retornar null para "terminé temprano"?**
❌ `return null` mezclado con returns de valor.
✅ `Option<A>`/`Either<EarlyExit, A>` explícito.
Por qué: la ausencia es parte del contrato, no un valor mágico.

**25. ¿configuración global mutable?**
❌ `object Config { var apiUrl = ... }` mutada por tests.
✅ Config inmutable inyectada por constructor; el borde la carga.
Por qué: tests paralelos sin interferencia; el estado global es un mutex invisible.

**26. ¿DTOs de API como tipos de dominio?**
❌ pasar `ApiUserDto` hasta el core.
✅ mapping en el borde: DTO → ADT de dominio → (borde) DTO de salida.
Por qué: el dominio no sabe que existe JSON; cambiar el wire no toca el core.

**27. ¿comentario que explica un check raro?**
❌ `// esto es para que no explote si viene vacío`
✅ tipo que hace imposible el caso vacío; el comentario desaparece.
Por qué: la mejor documentación es un tipo que no permite el bug.

**28. ¿cast dinámico / reflection para resolver un tipo?**
❌ `if (x is A) (x as A)...`
✅ `when` con branches tipados por el sealed.
Por qué: reflection es el fin de la estática; el when es verificable.

**29. ¿encadenar maps con lambdas largas?**
❌ `.map { ... 30 líneas ... }`
✅ extraer a función nombrada pura con firma precisa; la cadena queda legible.
Por qué: la composición se lee como pipeline; la lambda anónima larga lo tapa.

**30. ¿un type parameter sin constraints que después cast-eás?**
❌ `<T> fun f(x: T): Specific`
✅ firma honesta: tipos concretos o hierarquía sealed.
Por qué: genérico mentiroso = cast diferido = ClassCastException en runtime.
