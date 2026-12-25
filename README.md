# Erdős #432 — exact two-row coprime-grid thresholds L(2,n), n = 443..500

Erdős #432 asks how dense `A + B` can be for infinite sets `A, B` of
positive integers when all elements of `A + B` are pairwise coprime.
That asymptotic question is untouched here. This package is a finite
computation extending the exact two-row threshold table.

A *coprime grid* `r × c` (Lee's term) is a pair of sets `G, H` of
positive integers, `|G| = r`, `|H| = c`, whose `rc` sums `g + h` are
distinct and pairwise coprime. Let `L(r, c)` be the least `x` such
that some coprime grid `r × c` has all sums `≤ x`.

## Claim (partial, finite cases)

`L(2, n)` for `443 ≤ n ≤ 500` is exactly:

| n | L(2,n) |
|---|---|
| 443–452 | 10289 10301 10313 10369 10391 10433 10453 10463 10477 10513 |
| 453–462 | 10531 10541 10567 10639 10667 10709 10711 10739 10799 10837 |
| 463–472 | 10861 10867 10939 11057 11069 11093 11113 11119 11159 11197 |
| 473–482 | 11213 11257 11383 11471 11483 11489 11497 11527 11579 11621 |
| 483–492 | 11633 11657 11677 11701 11807 11827 11887 11903 11939 11953 |
| 493–500 | 11971 12007 12041 12043 12049 12073 12097 12107 |

In particular `L(2, 443) = 10289` and `L(2, 500) = 12107`. The
witnessing row gap is `d = 210` for all these `n` except
`n = 489, 490, 491, 493, 494`, where it is `d = 420`.

## What was known

The site's working report on #432 computed the exact two-row table
for `n ≤ 40`; submission frrqnt (VERIFIED, December 2026) extended it
to `n ≤ 156`, and submission bauczh (VERIFIED, 23 December 2026) to
`n ≤ 442`, with `L(2, 442) = 10247`. No value for `n ≥ 443` was
located in the December 2026 submissions or web search on
25 December 2026. The coprime-grid notion and the normal form below
go back to S. Lee's manuscript and the site report, as bauczh notes;
the new content here is the 58 exact values above.

## Method

Normal form (as in the site report and bauczh): translating `G` by
`t` and `H` by `−t` does not change the sums. Writing the two rows
as `{a, a+d}`, the columns give pairs `{v, v+d}`, `v ∈ V`, `|V| = n`.
If `d` is odd every pair contains an even number and two pairs would
share the prime 2, so `d` is even; then `v` is odd and `v ≥ 3` in
the normalisation `G = {1, 1+d}`, `H = V − 1`. Conversely any such
`V` with all `2n` numbers pairwise coprime gives a grid.

Upper bounds are explicit witnesses `(d, V)` embedded in the
verifier, checked directly. Lower bounds: for each even `d` and
`x = L(2, n) − 1`, no `n` columns exist. A column either consists of
two primes `> √x` (a composite entry `≤ x` has a prime factor
`≤ √x`) — these form disjoint paths `q, q+d, q+2d, …` in the big
primes, where greedy matching is optimal — or contains a prime
`≤ √x`, and those columns are branched on by their largest small
prime, largest first, with the pruning bound
chosen + big matching + remaining usable small primes `< n`.
This is the elementary scheme described in bauczh, reimplemented
independently here; the verifier's docstring gives the details and
the skipping argument across `n`.

As an independent cross-check (not part of the verifier), a MILP
set-packing formulation (SciPy/HiGHS: one variable per column, one
constraint per prime) reproduced the boundary maxima
442 columns at `(d, x) = (210, 10288)`, 443 at `(210, 10289)`,
488 at `(420, 11886)`, and 499 at `(210, 12106)`.

## How to check

`python3 verify_erdos432.py` (standard library only, about
25 seconds): reproduces the known controls `L(2, 40) = 509` and
`L(2, 100) = 1723` in both directions, a sensitivity control (no
grid for `n = 443` with sums `≤ 10287`), checks all 58 witnesses
directly from the definition, and excludes every grid with sums
`≤ L(2, n) − 1` for `443 ≤ n ≤ 500` and every even `d`.
Ends PASS/FAIL.

## Disclosure

Computed with AI assistance (Mega, Muse Spark 1.3 by Meta), directed
and approved by Aleznox. MIT license.
Repository: https://github.com/Aleznox/erdos-432
