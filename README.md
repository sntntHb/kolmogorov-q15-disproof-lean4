# Unconditional Disproof of Question 15 (Search-to-Profile Reduction Conjecture) in `arXiv:2203.15109v1`

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4732](https://img.shields.io/badge/unsolved--science-PR%20%234732-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4732)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990788.svg)](https://doi.org/10.5281/zenodo.24990788)
[![Verify Lean 4](https://github.com/sntntHb/kolmogorov-q15-disproof-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/kolmogorov-q15-disproof-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) unconditional disproof of **Question 15** (*Search-to-Profile Reduction Conjecture*, Section 7) of A. Romashchenko, A. Shen, and M. Zimand, *27 Open Problems in Kolmogorov Complexity* (`arXiv:2203.15109v1`, `ARXC-30014`).

## Main Result

The Search-to-Profile Reduction Conjecture is **unconditionally false** already for $(k, m) = (2, 1)$ (and hence for all $k \ge 2, m \ge 1$), not only for probabilistic polynomial-time algorithms with $O(\log n)$ precision, but for **every** total computable (clocked) probabilistic algorithm and even linear precision $\delta n$ ($\delta < 1/5$).

The entire combinatorial argument is formalized over pure `Nat` arithmetic (zero real analysis, zero floating-point approximation):

1. **Information-Theoretic Rigidity (`rigidity_common_info`):** Forces every valid output $y'$ into a polynomial-sized set $Y_q$ of cardinality $\le 2 n^K$.
2. **Global Heavy-Hitter Removal (`heavy_hitter_le`):** Bounds the computable heavy-hitter set $H$ by $\lvert H \rvert \le D \cdot L = 72 n^{2K+1}$, excluding all $y \in H$ from valid outputs.
3. **Exact Discrete $r$-th Moment Concentration (`moment_concentration_sampling`):** Pure-`Nat` $r$-th falling-moment concentration bound for sampling without replacement, lifted via exact slice uniformity on $S_N$ to two-stage rectangle concentration (`exists_good_bijection_pair`) and explicit threshold $n_0 = 16(K+12)^2$ (`asymptotic_parameters_exist`).
4. **Computable Good Bijection Pair & Pigeonhole Escape (`disproof_Q15_search_to_profile`):** The lexicographically first good pair $(\pi_1, \pi_2) \in S_N \times S_N$ is computable from $(M, n)$, yet on every $q$-slice $Y_q \setminus H$ covers at most $\frac{1}{4} m^2$ pairs, missing at least one Kolmogorov-random pair $(x_1, x_2) = (\pi_1(p, q), \pi_2(q, r))$.

*Scope note:* Completely disjoint from Question 5 (open PR `#2627`).

## Files

- [`DisproofQ15.lean`](DisproofQ15.lean) — 1,998-line standalone pure Lean 4 (`Init`-only) formalization (6 main exported theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (all 7 mathematical and static hygiene checks).
- [`REPORT.md`](REPORT.md) — complete technical report.

## Verification

```bash
lean DisproofQ15.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
