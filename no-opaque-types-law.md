# No opaque types — types must read as the domain

Owner law (2026-11-17): when modeling, never be opaque. A type like
`List<List<Map<Integer, String>>>` says nothing to the reader; neither does a
bare `String`, `Int` or `Map` once it carries meaning. If a value is an id, a
currency, an identifier, a name, or a collection with shape — say so in the
type. The reader must know WHAT each value is from the signature alone.

The tools, in order of preference:

1. **Aliases for scalar meaning.** `typealias ClientId = Int`,
   `typealias ClientName = String`, `typealias Cents = Long`. The alias carries
   the unit and the role; the underlying primitive carries the storage.
2. **Product types for structure.** A pair of parallel lists, a map with a
   known key set, or a list nested inside a list is a record in disguise:
   `data class ClientsForIds(val clients: List<ClientId>, val name: ClientName)`
   instead of `Pair<List<Int>, String>`; `data class Cars(val clientsForIds: ClientsForIds)`
   instead of `List<List<Map<Int, String>>>`.
3. **Sum types for choice.** A field that is "one of three shapes" is a sealed
   interface with named arms, never a string tag or an `Any`.
4. **Lists and maps of UNKNOWN content are a smell.** `List<Anything>` in a
   public signature means the model has not been designed yet; name the element.
   The exception: genuinely generic infrastructure (a traverse, a fusion) where
   the element type is the parameter.

The test: hand the signature to someone who knows the problem, not the code —
if they must open the body to know what the values are, the type is opaque and
the model is incomplete. This is the domain-modeling half of the
parse-don't-validate law: parse at the boundary into precise types, and the
inside never has to ask "what is this string". In nushell the same law reads:
typed `def` signatures and named record fields, never an anonymous list whose
positions you must remember.
