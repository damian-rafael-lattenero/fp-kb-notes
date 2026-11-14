# Property-based testing + metamorphic relations — the recipe

Sources: fast-check "Why Property-Based Testing?", Alan Hsu "Intermediate
Property-based Testing" (metamorphic), Kotest/kap property laws — distilled
2026-11-14 for nushell-fp's prop.nu module.

## The recipe (in order)

1. **State the INVARIANT, not the example.** A property is a predicate true
   for ALL inputs of a generator: "for all lists xs: sort(xs) == sort(sort(xs))".
   Examples pin behavior; properties pin LAWS.
2. **Generators define the input space.** ints (bounded), lists of ints
   (random length 0..n), strings. Bias toward edge cases: empty, singleton,
   negative, max-int. The generator IS the spec of "what inputs exist".
3. **Deterministic seeds.** Run with a seed; on failure print the seed so the
   exact case replays (fast-check's law; our prop.nu does the same).
4. **Shrinking.** On failure, minimize the counterexample (halve the list,
   try zero, drop elements) until the smallest failing case remains. A bug
   in `filter-m powerset` reported as "fails on [3, 7, -2, 5]" is noise;
   "fails on [0, 0]" is a diagnosis.
5. **Metamorphic relations when the output is hard to pin.** Instead of
   asserting the exact output, assert a RELATION between transformed inputs
   and transformed outputs: `reverse(reverse(xs)) == xs`;
   `flatten(unflatten(flatten(x))) == flatten(x)` (idempotence via round-trip);
   "adding an element to the input increases the output size by exactly 1".

## Law families worth testing (our libraries)

- Algebraic: associativity, identity, commutativity where claimed
  (monoid-sum: combine arbitrary a b c — the kap LAWS.md list).
- Round-trips: uncurryN(curryN(f)) applied == f applied;
  unflatten-keys(flatten-keys(r)) == r (records-only).
- Order restoration: traverse-jobs returns structure order regardless of
  completion order (assert with staggered sleeps).
- Duality: scanl/unfold, span/partition recombination
  (span p xs == (filter p xs, filter (not p) xs) only when p is decidable
  twice — actually span splits at FIRST failure; property: concatenating
  taken+rest == xs).

## In nushell (prop.nu)

`for-all [gen, prop, --runs 100 --seed N]`: gen is a closure receiving a
rand seed; prop receives a sample returns bool; failing runs shrink lists by
halving. Random via `random integer`/`random dice`? Determinism: seed the
generator by deriving per-run seeds from one root (splitmix-style by index).
