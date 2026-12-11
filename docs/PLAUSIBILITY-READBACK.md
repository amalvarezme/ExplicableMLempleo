# Plausibility readback: episode transfer

**Provisional evidence review; not native screening or operator acceptance.**
Date: 2026-12-11. Research design: [episode transfer](EPISODE-TRANSFER-DESIGN.md).

## Idea under review

The published Colombia study uses local biplots to interpret temporal groups, but
does not establish whether those assignments transfer to countries and dates
excluded from training. We test whether a separate explanation check improves
selective assignment of unemployment episodes at matched coverage, in addition
to what a distance margin and assignment stability already provide.

## Claim screen

| Claim | Provisional status | Evidence and implication |
| --- | --- | --- |
| Multi-country trajectory clustering or episodic regularities are new. | Known components; reject a first-use claim. | [Comparative Okun study](https://doi.org/10.1057/s41294-026-00286-4): “time-series clustering is applied to identify groups of economies”; it clusters time-varying Okun coefficients, not the present episode target. A [continuous unemployment recovery benchmark](https://doi.org/10.1016/j.jmoneco.2022.06.003) must also be considered (external reading; no abstract returned to the Smith pool for this DOI). |
| Unsupervised temporal clusters can be explained locally and via counterfactuals. | Known method family. | [GALACTIC](https://arxiv.org/abs/2603.05318) explicitly covers “local and global counterfactual explainability for unsupervised time-series clustering”. [Ozyegen et al.](https://arxiv.org/abs/2208.01152) already use local explanations through a surrogate. Neither biplots nor perturbations alone are the proposed contribution. |
| Stable explanations are necessarily faithful. | Not safe as stated. | [Yeh et al.](https://arxiv.org/abs/1901.09392) find that “the optimal explanation for sensitivity is a vacuous constant explanation”. Require independent known-segment recovery and evaluation perturbations not used to construct the explanation score. |
| Allowing abstention or checking transferability is novel. | Known components. | [Geifman and El-Yaniv](https://arxiv.org/abs/1705.08500) describe improving classification by “trading-off coverage”; their supervised guarantee does not transfer here. [Tibshirani and Walther](https://doi.org/10.1198/106186005X59243) quantify “how many groups can be predicted from the data, and how well”. Include margin-only and stability-based alternatives. |
| Explanation sensitivity improves transfer at fixed coverage for unemployment episodes. | Open and falsifiable, not an established novelty or a result. | The closest abstracts above establish the ingredients rather than the incremental comparison. Test whether the effect survives new countries, calendar blocks, nuisance nulls and a continuous recovery comparator. A null is a valid outcome. |

## Native Smith state and handoff

- 25 distinct identifiers were attempted with the native keyless resolver,
  including the published Colombian paper; 22 returned usable abstracts in five
  provisional families. Three records had no abstract:
  `10.1016/j.jmoneco.2022.06.003`, `10.1007/s10663-025-09662-2`,
  and `10.1016/j.ijar.2019.11.011`.
- The local candidate pool under `sota-pool/` is incomplete by the native
  25-abstract contract. No Atlas, native screen, accepted plausibility record,
  paper-type change, managed proposal or experiment revision was generated.
  Do not turn missing abstracts into quotes or treat the dashboard's status as
  an operator decision.
- A later explicit pass can fill the coverage gap with directly relevant
  evidence. First examine the published Colombian method and the closest
  temporal counterfactual and uncertainty baselines; do not ingest the
  screening shortlist automatically. The design can already be rejected or
  revised if the episode source audit fails or simpler gates behave as well.

No dataset rows, downloaded papers, resolver caches, or generated dashboard
snapshots belong in the public research-docs change.
