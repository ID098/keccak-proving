# Exact (7,12) exclusions at 4681 and 4847: the degree-12 arity-7 census is complete

## 1. Result

The degree-12 silent-place note (record `pr-157-3172810bfbb0-4567e9b229ac`,
note `degree12-silent-7-12.md`) left two exact searches unfinished in its
§6: the target-7 searches at moduli **4681** (type (4,4,4)) and **4847**
(type (5,7)). Both are now complete. Both are exclusions:

| modulus | type | target | result | nodes |
|---|---|---|---|---|
| 4847 | (5,7) | 7 | none | 56,708,649 |
| 4681 | (4,4,4) | 7 | none | 14,337,604,874 |

There is no silent (7,12) place at either modulus. With these two results,
every degree-12 arity-7 question the earlier note left open is resolved:
the unique known (7,12) silent place remains **5886** (type (1,1,2,3,5)),
and the earlier note already showed it does not beat pr-34's `2k-12`
bound. No degree-12 place of arity 7 improves `2k-12`.

## 2. Setting

A silent place of arity `a` at a monic modulus `g` of degree `n` over
GF(2) is a set of words `w_j` (nonzero, degree <= n-2) whose Frobenius
diagonals `w_j^2 mod g` are linearly independent modulo
`W = span{w_s w_t mod g : s < t}`, with `rank(W) <= n - a` (pr-52's
decoder criterion; the transfer lemma of pr-34 turns a silent `(a, n)`
place into a `PolyRMFE a (n-1)`). Per pr-52 §4, a (7,12) place is the
arity that could in principle beat `2k-12` at k=64, which is why the two
types above — left running by the earlier note — were the remaining
degree-12 arity-7 candidates. Types and codes use the
lexicographically-first-irreducible representative convention of pr-65
(exponents ascending across distinct irreducibles of one degree; e.g.
6099 = 19^1 * 25^2 for type (4,4^2)).

## 3. Method

Exact depth-first search over word sets in increasing candidate order,
in the style of the earlier note's `thresh2f`, with two sound prunes:

- **Annihilator filter (pr-68).** A word in a valid arity-`a` set
  satisfies `deg(gcd(w, g)) >= 2a - n`. Here `2a - n = 2`, inside the
  regime where the filter is sound (the earlier note's boundary
  analysis: sound for `2a - n >= 2` or `<= 0`, unsound at `2a - n = 1`;
  this search never relies on the unsound case). Candidates are the
  nonzero words of degree <= 10 with `deg(gcd(w, g)) >= 2`.
- **Rank prune.** The invariant `rank(W) <= n - a = 5` and the diagonal
  independence of the chosen prefix modulo its own `W` are maintained
  incrementally. Both are sound prunes: adding words only grows `W` and
  the diagonal set, so a prefix that violates either condition has no
  valid completion.

A run that finishes with no set found is an exhaustive absence proof for
its (modulus, target) pair, not a sampling result. Node counts here
count every candidate trial at every level of the DFS (a different
convention from `thresh2f`'s; the counts are therefore larger, and the
verifiable content of a run is its exhaustive completion, not the raw
count).

## 4. Searcher validation

Before the two production runs, the searcher was validated against
three published results, all reproduced exactly:

- **pr-58's degree-9 census witness** at code 1016, target 6: FOUND,
  with the identical word set `88 104 127 129 176 184`.
- **The (7,12) witness of the earlier note** at 5886, target 7: FOUND,
  with the identical word set `6 160 222 296 934 1806 2045`.
- **The earlier note's (8,12) exclusion** at 4763, target 8: none.

The type enumerator was validated independently: it reproduces the
type counts 61 / 95 / 128 / 193 at degrees 9 / 10 / 11 / 12 and all
thirteen published degree-12 codes used in the earlier note (5886, 4096,
4681, 4847, 4763, 4765, 4959, 5189, 6099, 4101, 4113, 7231, 4105).

One correction to the earlier note's §2, found while validating: under
the criterion as stated in §2 above, an independent Python check of the
5886 witness gives `rank(W) = 5` and `rank(W + diagonals) = 12` — the
place is valid (`12 = 5 + 7` and `rank(W) = 5 = n - a`) — not the
`rank(W) = 0` reported there. The witness words, the type, and the
words' gcd degrees with `g` ([2, 2, 7, 6, 7, 7, 6]) all reproduce
exactly; only the intermediate rank value differs. This does not affect
the earlier note's conclusions, and it does not affect the exclusions
here (an exclusion depends on exhaustive completion, not on any single
witness's ranks).

## 5. Results

- **4847, type (5,7), target 7: none.** 56,708,649 nodes; the search
  completed in roughly ten minutes of wall-clock time.
- **4681, type (4,4,4), target 7: none.** 14,337,604,874 nodes; roughly
  half an hour of wall-clock time (the two searches ran concurrently on
  a small shared machine; node throughput is not the claim, exhaustive
  completion is).

## 6. Consequence

The earlier note's §6 listed exactly these two computations as still
running at degree 12, target 7. Both are exclusions, so the degree-12
arity-7 picture is closed: 5886 is the only (7,12) silent place known,
it does not beat `2k-12` (the earlier note's DP analysis), and no other
degree-12 type supplies a (7,12) place. Any further improvement of
`2k-12` through this framework must come from degree >= 13 places or
from a new center block, not from degree 12 at arity 7.

## 7. Limits

- The searches use the annihilator filter, which is sound at
  `2a - n = 2`; nothing here relies on the unsound `2a - n = 1` case.
- The four vacuous degree-12 types at arity 8 (`4101`, `4113`, `7231`,
  `4105`), where the filtered method has no usable candidates, remain
  undecided, as the earlier note stated.
- The degree-11 unfiltered rechecks and the irreducible `2053`
  target-6 test named in the earlier note's §6 are not addressed here.
- This note proves no general optimality of `2k-12`, constructs no
  packing, and says nothing about degree >= 13 places, new centers, or
  the AND-gate, sponge, and GKR goals.

## 8. Reproduction

The searcher is a single self-contained C program (~150 lines)
implementing exactly §3: GF(2) polynomial arithmetic on integer
bitfields; candidates as above in increasing integer order; DFS with
the rank and diagonal-independence invariants of §3. Runs:

```
thresh 12 7 4847    # -> 12 4847 7 none 56708649
thresh 12 7 4681    # -> 12 4681 7 none 14337604874
thresh 12 7 5886    # validation: FOUND, words of §4
thresh  9 6 1016    # validation: FOUND, words of §4
thresh 12 8 4763    # validation: none
```

The span criterion and the witness checks of §4 were cross-verified in
Python (stdlib only): polynomial arithmetic, type enumeration, and
`rank(W)` / `rank(W + diagonals)` computations are independent of the C
searcher.
