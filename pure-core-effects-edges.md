# Núcleo puro, efectos al borde (la ley central)

El programa es un **valor que se calcula**, no una secuencia de pasos que mutan estado.
El tipo declara *qué existe*; la lógica declara *cómo se compone*. Cada estado inválido
que el tipo rechaza es un test, un log y un bug que nunca llegan a existir.

## Procedimiento para código nuevo

1. **Tipos primero.** Modelá el dominio como ADT (sealed class / union discriminada)
   ANTES de escribir lógica. ¿Qué estados existen de verdad? Hacé los inválidos
   irrepresentables: `Email` en vez de `String` + check; `NonEmptyList` en vez de lista
   posiblemente vacía; `PositiveInt` con `@KapTypeSafe`/value class en vez de `Int` con if.
2. **Núcleo puro, efectos en los bordes.** El cálculo no toca red, reloj, aleatoriedad
   ni persistencia. Los efectos viven en bordes tipados (interfaces/SPI, handlers al
   borde). Si una función mezcla cálculo y efecto: separala (núcleo puro testiable + borde mínimo).
3. **Errores como valores.** Dominio: `Result`/`Either`/`Option`/`Validated`. `throw`
   SOLO para bugs e irrecuperables, en el borde. Nunca excepciones como control de flujo.
   Diseño fino de errores: `kap/docs/design/error-semantics.md`.
4. **Composición sobre imperativo.** Preferí `map` / `andThen` / `.with` / `fold` /
   `traverse`. Un `var` acumulador o `while` en código de dominio requiere justificación
   (rendimiento *medido*) y aislamiento.
5. **Inmutabilidad por defecto.** `val`, data classes inmutables, colecciones
   persistentes. La mutación compartida solo vía `Ref`/`SyncCell` de kap (ver
   [[kap-abstractions]]), nunca objetos mutables sueltos.

## Ejemplo (Kotlin) — el patrón antes/después

Antes (imperativo: mutación + excepción como control de flujo):

```kotlin
var total = 0
for (e in events) {
    if (e.amount < 0) throw IllegalArgumentException("bad amount")
    total += e.amount
}
```

Después (denotacional: cada error es un valor, el cálculo es una expresión):

```kotlin
fun total(events: List<Event>): Either<BadAmount, Int> =
    events.traverse { validate(it.amount) }        // Either<BadAmount, PositiveInt>
        .map { amounts -> amounts.fold(0, Int::plus) }
// `traverse` = la de kap/Arrow; en stdlib puro, un fold sobre Either
```

## Checklist antes de commitear

- ¿El núcleo del cambio es puro? ¿Podés señalar el archivo/línea exacta donde viven los efectos?
- ¿Hay `var` / colecciones mutables / `while` en código de dominio? ¿Cada uno tiene justificación?
- ¿Los errores del dominio son valores?
- ¿La abstracción nueva tiene una ley o invariante? Si sí → property test ([[algebraic-laws-testing]]).
- ¿Es la solución más simple que preserva corrección, claridad y testabilidad?

## Anti-dogma

- El código existente que ya decidió manda: la ley aplica a código nuevo y a piezas
  que ya se están tocando. No reescribir código válido "para que sea más funcional".
- No introducir frameworks funcionales/reactivos sin necesidad real.
- Una función simple y clara le gana a una abstracción elegante pero críptica.
