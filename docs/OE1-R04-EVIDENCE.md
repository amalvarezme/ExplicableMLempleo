# Evidence update for FG-TPL r04

[Approved proposal](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r04.md) · [Literature graph](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r04.graph.html) · [Prior review](OE1-R03-SCIENTIFIC-REVIEW.md) · [Claim-to-source records](../.papersmith/citations.json)

## What changed

The 19 December 2026 pass adds eight abstract-level references to the prior 38. Six are journal articles (five Q1 and one Q2) under the local SJR 2025 table and Smith's Crossref ISSN checks. The two conference contributions inform equations, not the recent-journal requirement for H1f. Smith checks 45 of 45 proposal items, including H1f and equations (20) to (25), via 117 links to 37 distinct sources. This is source coverage, not confirmation of any result.

| Reference | Scope | Use in r04 |
| :--- | :--- | :--- |
| [“I Know That I Don’t know…and I Explain Why” Robust Abstention via Counterfactual Explanations](https://doi.org/10.1109/ACCESS.2026.3705102) | IEEE Access, 2026, Q1 | B10: counterfactual distance in supervised selection. No temporal assignment guarantee. |
| [False selection rate control in mixture models](https://doi.org/10.1111/sjos.70017) | Scandinavian Journal of Statistics, 2025, Q2 | Partial classification under mixture assumptions. Do not transfer false-selection guarantees to dependent country panels. |
| [Evaluation of post-hoc interpretability methods in time-series classification](https://doi.org/10.1038/s42256-023-00620-w) | Nature Machine Intelligence, 2023, Q1 | E1: stress-test feature recovery on synthetic data with known relevant features. |
| [A comprehensive analysis of perturbation methods in explainable AI feature attribution validation for neural time series classifiers](https://doi.org/10.1038/s41598-025-09538-2) | Scientific Reports, 2025, Q1 | E3: vary intervention mechanisms and block size. |
| [Permutation testing for dependence in time series](https://doi.org/10.1111/jtsa.12638) | Journal of Time Series Analysis, 2022, Q1 | Permutation validity depends on assumptions. A randomized order reference is not automatically a calibrated null. |
| [Feature Importance Explanations for Temporal Black-Box Models](https://doi.org/10.1609/aaai.v36i8.20810) | AAAI 2022, method only | TIME studies temporal ordering. Its result does not test the proposed difference of matched contrasts. |
| [Provably Adversarially Robust Nearest Prototype Classifiers](https://doi.org/10.48550/arXiv.2207.07208) | [ICML 2022](https://proceedings.mlr.press/v162/voracek22a.html), method only | B8: nearest-prototype perturbation geometry. The restriction to a segment and centered unit medoids is derived in section 6.1. |
| [Counterfactual explanations with the k-Nearest Neighborhood classifier and uncertain data](https://doi.org/10.1016/j.ejor.2026.06.041) | European Journal of Operational Research, 2026, Q1 | Feasible counterfactual edits under uncertainty. Its k-NN setting differs from fixed medoids. |

The geometric reference is indexed via OpenAlex under the arXiv DOI. Smith could not assign it a journal rank. The journal year for the work on permutation testing follows the issue year, not the first online posting. The local pool already contains [GALACTIC](https://arxiv.org/abs/2603.05318); B9 is an adaptation rather than a replication claim. No full-text ingestion was performed for these eight additions.

## What remains to test

- The equal-projection proposition is a sufficient condition for equal flip probabilities. It does not imply that a nonzero contrast isolates economics or removes all geometry.
- At one point there is no alternative order. For longer blocks, plausibility screening can still leave only one. Count unavailable cases before selection and report both native and common-support coverage.
- B11 must be compared to B7 on the same ordered draws and eligible support. Check whether the result survives B8 where applicable, B9 with comparable search budget and B10 with an explicit failure policy. Keep all labels out of fitting and ranking.
- Report both explanation and decision contrasts on unseen synthetic families. The raw-period embargo, harmonized indicator definitions and release-ledger requirements raised in the r03 review remain separate issues. The illustrative four-quarter vectors in section 6 are not empirical evidence.
