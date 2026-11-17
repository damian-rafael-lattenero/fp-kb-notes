# Minimal indispensable code (the reuse-first law)

Owner law since 2026-11-12: **any prompt that involves code — new feature, fix, whatever —
the FIRST option is always REFACTOR and REUSE of what already exists.** Code created must be
the minimum indispensable to work. Every new line must be justified and tested. Otherwise the
software goes out of control.

## The decision ladder (run it BEFORE writing anything)

1. **Delete.** Is the need already met by code that just looks different? The best change is
   no code; the second best is deletion of dead/duplicated paths.
2. **Reuse as-is.** Search the repo first (grep the concept, not the likely name; ask the
   brain `rag_query`; read the neighbors). If an operator/helper/component already expresses
   it, call it — do not write a sibling.
3. **Refactor to receive it.** If the existing code is *almost* right, reshape it
   (extract function, generalize a param, move a type) so the new need becomes a call.
   Reshaping existing lines beats adding parallel ones.
4. **Minimal new code, last.** Only when the ladder proves nothing exists: write the least
   code that works, each line carrying its justification (a comment is NOT the justification —
   the necessity is), and its test.

## Why each new line must justify itself

- Complexity is incremental and invisible: Ousterhout (*A Philosophy of Software Design*, 2018)
  — every line is a liability that someone must read, understand, and maintain forever.
- Software grows by itself if you let it: Lehman's laws of software evolution (continuing
  growth, declining quality unless actively prevented).
- Unjustified lines are tomorrow's technical debt (Cunningham, 1992) — debt compounds silently.
- A line without a test is a line whose behavior nobody promised. Untested new code is
  indistinguishable from a bug that compiles.

## Canonical support (the pattern is old and settled)

- **Rule of Three** (Fowler, *Refactoring*, 1999): duplicate twice = tolerate; three times =
  extract. Do NOT build an abstraction before the third case — premature abstraction is
  new-code debt in disguise. Inverse reading, equally binding: when the third case EXISTS,
  refactor-and-extract is mandatory, not optional.
- **YAGNI** (Beck, XP; Fowler's bliki): build only what is needed NOW. Fowler's own caveat:
  YAGNI is only viable when code stays easy to change — so refactoring is not a violation of
  YAGNI, it is its precondition.
- **DRY** (Hunt & Thomas, *The Pragmatic Programmer*, 1999): one authority per piece of
  knowledge. A second implementation of an existing idea violates DRY even if the shapes differ.
- **KISS / Occam's razor**: among working designs, the one with the least new surface wins.
- **Wirth, "A Plea for Lean Software"** (IEEE Computer, 1995): fat software collapses under
  its own weight; lean is an engineering virtue, not asceticism.
- **Kanat-Alexander, *Understanding Software* (2017)**: "the purpose of software is to serve
  humans; simplicity is measured by how little the reader must hold in mind" — the cheapest
  code to maintain is the code that was never written.
- **Feathers, *Working Effectively with Legacy Code* (2004)**: new behavior lands best in code
  brought under tests — refactor-first is how reuse becomes safe enough to prefer.
- **Boy Scout Rule**: leave the campsite cleaner — every touch is a reuse/refactor opportunity.

## Self-check before proposing or committing a change

- [ ] Did I search for an existing implementation of the CONCEPT (not the name)?
- [ ] Does the diff show deletion or reuse before it shows addition?
- [ ] Is every added line load-bearing? (Delete one → something breaks. If not, it goes.)
- [ ] Does every added behavior have a test that fails without it?
- [ ] Could a 3-line reuse + refactor have replaced a 30-line new module here?

Related: [[pure-core-effects-edges]] (pure cores make reuse safe), [[testing-pyramid]]
(what "tested" means per layer), [[kap-abstractions]] (reuse the standard library before
hand-rolling).

Sources verified 2026-11-12: martinfowler.com/bliki/Yagni.html,
en.wikipedia.org/wiki/Rule_of_three_(computer_programming),
understandlegacycode.com/blog/refactoring-rule-of-three/.
