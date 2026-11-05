# Kotlin aplicado: idiomas FP del owner

Haskell es la referencia denotacional; Kotlin es el terreno práctico. El mapping:
`sealed class` = ADT/type union; `value class` = newtype; `Either/Validated` = Either;
kap = las abstracciones; Arrow presente (kap-arrow, arrow-core 2.3) pero kap primero.

## ADTs con sealed classes

```kotlin
sealed interface PaymentState {
    data class Pending(val attempt: Int) : PaymentState
    data class Authorized(val auth: AuthToken) : PaymentState
    data class Failed(val reason: FailureReason) : PaymentState
    // data object/settled según corresponda
}
```

`when` sobre un sealed es EXHAUSTIVO: el compilador es el primer reviewer. Agregar
un caso nuevo = todos los sites rompen compilación = refactor guiado.

## Newtypes con value class

```kotlin
@JvmInline @KapTypeSafe value class Email(val raw: String)
@JvmInline @KapTypeSafe value class NonEmptyList<A>(...)  // o el tipo kap equivalente
```

`String` para email, `Int` para edad, `List<T>` para "al menos uno" — son estados
inválidos representables. El newtype los hace irrepresentables y documentales.

## Errores

- Dominio: `Either<E, A>` (kap/Arrow), `Validated` con `withV` para acumular, `Option`
  para ausencia. Ver [[kap-abstractions]] y las tres disciplinas de
  `docs/design/error-semantics.md` (Accumulate / Short-circuit / Convert).
- `throw` solo en bordes para irrecuperables; `CancellationException` jamás se traga.
- Kotlin stdlib `Result` aceptable en bordes con externals; en dominio preferir Either.

## Suspend y composición

- `suspend fun` es la IO monad de Kotlin: funciones suspend = descripciones; runBlocking
  solo en main/tests virtuales.
- `traverse`/`sequence` antes de for+acumulador; `fold` antes de `var`.
- En stdlib puro (sin kap/Arrow): `runCatching` no como control de flujo de dominio;
  modelar con sealed Result propio.

## Estructura de proyecto (lo que hacen bot y agent-brain)

- core puro sin dependencias de IO; módulos de integración aparte (kap-ktor, SPIs).
- adapters al borde: HTTP (ktor), DB (jdbc), reloj inyectado como interfaz.
- El nombre del módulo revela el borde: `kap-ktor` es el borde HTTP, `kap-stream`
  el borde de productores/consumidores.
