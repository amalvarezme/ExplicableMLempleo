# GCTF: finite falsification checks before a pilot

19 December 2026 · [Smith r04, sections 5.3 and 6](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r04.md) · [Review](OE1-R04-SCIENTIFIC-REVIEW.md) · [Exact finite grid, CSV](OE1-R04-GCTF-GRID.csv)

**Decision.** A positive order contrast need not reduce error. Under the strict same-window control policy below, four quarters cannot support the contrast. Eight quarters permit a test but do not guarantee admissibility. These are mathematical fixtures and arithmetic checks, not model fits, an approved experimental protocol or results from the 28 economies. They test implications of the design, not the empirical truth of H1f.

## 1. Can a segment have a comparable control?

Require two distinct, non-overlapping contiguous blocks of length $L$ in the same window, each with one observed quarter on either side. This is a strict candidate rule for testing support, not a requirement that r04 already settled. With one-based positions, each start lies in $\{2,\ldots,W-L\}$. Of the $n=W-L-1$ possible starts, the unordered pairs with start separation at least $L$ number $m(m+1)/2$ for $m=\max(0,n-L)$. Requiring a gap of one untouched quarter increases the minimum separation by one.

| Window | Block | Interior starts | Disjoint pairs | Pairs with a gap |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 2 | 1 | 0 | 0 |
| 8 | 2 | 5 | 6 | 3 |
| 8 | 3 | 4 | 1 | 0 |
| 8 | 4 | 3 | 0 | 0 |

For eight quarters and two-position blocks the six start pairs are (2,4), (2,5), (2,6), (3,5), (3,6), (4,6). They are possibilities before discovery, not independent observations. A one-position block has no alternative ordering. Do not replace a nominated block after seeing its audit result. Keep W=4 in H1b/H1c. If an edge or external control is later proposed, report its different support and estimand separately.

**A second restriction.** Suppose a raw block $(x_1,x_2)$ is replaced by either $(u,v)$ or $(v,u)$. The difference between their squared edit magnitudes is

$$
[(x_1-u)^2+(x_2-v)^2]-[(x_1-v)^2+(x_2-u)^2]
=2(x_1-x_2)(v-u).
$$

For distinct replacement values, exact magnitude matching therefore requires an original tie. For a fixed replacement multiset, reordering does not change the new mean or norm. Provided both centered norms are positive, the difference of squared normalized displacements equals the expression above divided by the product of the original and new centered norms. A tolerance on both distances cannot erase boundary orientation. Estimate support over proposed tolerances on development data before freezing them. A missing contrast is not zero.

## 2. A geometric counterexample with known answers

Reproduce the r04 review's eight-quarter counterexample and add a neutral replacement. Use the identity encoder, center and normalize the entire window after every replacement, and pick the nearest of two fixed unit prototypes. Here $\mathbf e_j$ is the coordinate basis vector.

$$
x=(5,5,6,6,5,6,6,5),\quad p_a=(\mathbf e_3-\mathbf e_1)/\sqrt{2},\quad
p_b=(\mathbf e_2-\mathbf e_1)/\sqrt{2}.
$$

The winner is $a$ exactly when $x_3>x_2$ outside ties. The original distances are $1$ and $\sqrt{2}$. Fix the nominated block $S=(3,4)$ and control $C=(6,7)$ before auditing. Each originally contains $(6,6)$ with neighbors $(5,5)$. Modify one block at a time. Assume the following orders are admissible for this fixture only; real donor and support constraints are not inferred.

| Replacement | Block | Raw displacement | Shape displacement | Distance to a | Distance to b | Winner |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 4.8/6.2 | S | 1.216553 | 0.785922 | 1.477941 | 1.414214 | b |
| 4.8/6.2 | C | 1.216553 | 0.785922 | 1.038484 | 1.414214 | a |
| 6.2/4.8 | S | 1.216553 | 0.785922 | 0.945589 | 1.414214 | a |
| 6.2/4.8 | C | 1.216553 | 0.785922 | 1.038484 | 1.414214 | a |
| 5.2/6.8 | S | 1.131371 | 0.662014 | 1.357876 | 1.414214 | a |
| 5.2/6.8 | C | 1.131371 | 0.662014 | 1.104143 | 1.414214 | a |
| 6.8/5.2 | S | 1.131371 | 0.662014 | 0.770997 | 1.414214 | a |
| 6.8/5.2 | C | 1.131371 | 0.662014 | 1.104143 | 1.414214 | a |

The first multiset flips the decision for just one ordering of $S$. Neither ordering of the second multiset flips either block. Each multiset has the same weight on both blocks and in both arms. Let $w$ denote the probability of the first multiset and $p$ the conditional probability of its flip-inducing order under the ordered law. The other multiset has equiprobable orders. The randomized reference averages both distinct orders within each multiset, including the original draw. Thus the exact expected contrasts, without Monte Carlo noise, are

$$
F^T=wp,\qquad F^R=w/2,\qquad \Psi=w(p-1/2).
$$

- With $p=1/2$ the reference and ordered laws agree and $\Psi=0$.
- With $w=1$ and $p=3/4$, $\Psi=1/4$ despite matched magnitudes. With $p=1/4$ the sign reverses at fixed geometry.
- For two equally weighted distinct reference orders the absolute ordered-versus-reference contrast of one block is at most $1/2$. The difference across two blocks may reach $1$ in general. The tighter bound applies here because the control never flips.

This limits the interpretation of a positive contrast. It does not refute the equal-joint-projection proposition in r04: the ordered and reference projections differ in the nonzero example.

## 3. Can B11 choose a different subset than B7?

At fixed thresholds Eq. (24) gives a subset. Equal counts imply identical selected episodes and equal risk on the common support. This is an identity, not a performance test. To explore an alternative diagnostic, use a separate maximin ranking, with positive illustrative threshold scales fixed here rather than estimated. Use identical candidate episodes and loss labels for both rankings. A higher score is preferred.

$$
s_7=\min(M/0.10,B/0.50,F^T/0.40),\qquad
s_{11}=\min(s_7,\Psi/0.15).
$$

These scores are one candidate diagnostic, not a change to the deployment policy. The threshold-one masks reproduce the original conjunctions. Condition on $B=1$ for every fixture, not a measured bootstrap result. The common margin from (6) is approximately 0.292893 with a numerical floor of $10^{-8}$. Neither margin nor stability changes across scenarios. No thresholds were learned. Rankings are defined for positive scales only.

### Exact two-case decision test

| Context | w | p | Ordered contrast | Randomized contrast | Order excess | B7 score | B11 score |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 1.00 | 0.60 | 0.60 | 0.50 | 0.10 | 1.500 | 0.667 |
| B | 0.50 | 0.90 | 0.45 | 0.25 | 0.20 | 1.125 | 1.125 |

These two hypothetical contexts share the displayed geometry but differ in available donor laws. At native thresholds B7 accepts both and B11 only B. At a diagnostic quota of one, B7 selects A and B11 selects B. Both order contrasts are positive. Let the binary losses denote mismatch with the assigned medoid's generating class. Exhausting the four possible assignments of truth gives:

| Error A | Error B | Risk B7 minus risk B11 at 50% coverage |
| ---: | ---: | ---: |
| 0 | 0 | 0 |
| 0 | 1 | -1 |
| 1 | 0 | +1 |
| 1 | 1 | 0 |

The four rows are counterfactual truth assignments, not four sampled outcomes. Scores alone cannot tell which is true. An independent generator must fix correctness before scoring. If $p>1/2$ is instead constant across contexts, then $\Psi=(1-1/(2p))F^T$; with the same margin and stability these rankings cannot strictly reverse each other. A new feature may simply re-express the old score.

## 4. Finite calculation over intervention laws

Use masses $k/20$ and $l/20$ for the two orders of the first multiset and $(20-k-l)/20$ for the neutral multiset. Enumerate all integer pairs $k,l\ge0$, $k+l\le20$. There are 231 laws; 110 yield positive contrast, 11 zero and 110 negative. This symmetry is a property of the grid, not evidence for a prevalence of positive cases.

For the harder question of whether positive contrasts can affect decisions, keep all 81 laws with $k>l>0$ and $k+l<20$. They give positive mass to both first-multiset orders and the neutral multiset. They share one fixed geometry. The [CSV](OE1-R04-GCTF-GRID.csv) records every case. To reproduce the rankings without floating-point tie errors use $24s_7=\min(48,3k)$ and $24s_{11}=\min(24s_7,4(k-l))$. Native selection requires a scaled score of at least 24. This gives 60 versus 41 accepted laws; these native masks do not have equal coverage.

Among 3,240 unordered pairs, 2,565 agree strictly, 308 reverse strictly, 184 tie only under B7, 152 tie only under B11 and 31 tie under both. Rank changes make a risk difference possible, not necessarily favorable.

### How much could the two decisions differ?

For each coverage target, let $q$ be the nearest integer to 81 times that fraction. Within a cutoff tie, use the expected inclusion under uniform tie-breaking: divide the remaining quota by the number of tied items. Let $a_i,b_i$ denote those inclusion probabilities under B7 and B11. Each sums to $q$ across items. For any common binary loss vector, the absolute difference in expected risk is bounded by

$$
\left|\frac{1}{q}\sum_i(a_i-b_i)\ell_i\right|
\leq\frac{1}{2q}\sum_i|a_i-b_i|.
$$

The positive and negative masses of $a_i-b_i$ are equal, so the bound is attained by assigning losses to only one sign. The table reports a ceiling on a hypothetical effect, not observed error reduction or a confidence interval.

| Target coverage | Quota | Actual coverage | Maximum absolute expected risk gap |
| ---: | ---: | ---: | ---: |
| 30% | 24 | 29.63% | 0.154762 |
| 40% | 32 | 39.51% | 0.140625 |
| 50% | 41 | 50.62% | 0.165312 |
| 60% | 49 | 60.49% | 0.163265 |
| 70% | 57 | 70.37% | 0.144110 |
| 80% | 65 | 80.25% | 0.110256 |
| 90% | 73 | 90.12% | 0.066210 |

## 5. Decision for the implementation pilot

Keep B7 as the reference. Do not promote B11 from these calculations. First count valid nominations, disjoint controls, admissible orders and paired support before looking at flips. Report support by window and group. Repeat on raw and normalized displacement tolerances frozen in development. If W=4 has no support under the selected rule, mark its H1f comparison unavailable.

Next use independent synthetic episodes with known class and decisive segment, plus null families in which order is unrelated to correctness. Reserve an entire generator family and nuisance dependence pattern for transfer. Separate discovery, gate and audit draws. Keep B7 and B11 budgets, candidate support and tie handling equal; compare B8, B9 and B10 where defined. Report the two native masks separately from a quota-matched diagnostic. A failure to beat the controls at useful supported coverage is a valid negative result.

No generator-family trial, significance test, confidence bound on real effects or claim about actual unemployment data follows from the grid. No model has been fitted and no managed revision has been changed.
