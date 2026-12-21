# Evidence for FG-TPL r02

[Proposal](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r02.md) · [Citation records](../.papersmith/citations.json) · [Journal ranks](../sota-pool/journal-ranks.json) · [Literature graph](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r02.graph.html)

Smith accepted references for all 36 proposal items on 19 December 2026: 14 concept-tree statements, five model layers and 17 equations. The [pool](../sota-pool/candidates.json) contains 38 references. Of these, 29 supply 92 citation links. The initial local review covered 20 items. Citation coverage is not a test of the five hypotheses.

## Journal screening

Ten public discovery searches identified candidate records. Smith resolved 25 DOIs through OpenAlex without credentials. Seventeen records contained an abstract. The 13 articles retained below cover the specific methodological and economic questions in r02. For each article, Smith checked the publication type, year and ISSN through Crossref, then matched the ISSN to the 2025 SJR table. Nine journals were Q1 and four were Q2. The table reports Crossref years. The pool retains the original OpenAlex dates, which can be earlier.

| Article | Journal, year, quartile | Linked items | Interpretation and limit |
| :--- | :--- | :--- | :--- |
| [Robust explainer recommendation for time series classification](https://doi.org/10.1007/s10618-024-01045-8) | Data Mining and Knowledge Discovery, 2024, Q1 | Problem, DC2, P2, H1b | Use a perturbation test rather than visual agreement alone. AMEE measures supervised accuracy, not economic validity. |
| [Explaining time series classifiers through meaningful perturbation and optimisation](https://doi.org/10.1016/j.ins.2023.119334) | Information Sciences, 2023, Q1 | Eq. 7, DC2, P2, H1b | Require plausible replacements. Changing the distribution can misidentify critical segments. |
| [Cluster-based stability evaluation in time series data sets](https://doi.org/10.1007/s10489-022-04231-7) | Applied Intelligence, 2022, Q2 | Eq. 9, P3, H1a | Check stability separately from explanation quality. No specific bootstrap scheme follows. |
| [Women, Wealth Effects, and Slow Recoveries](https://doi.org/10.1257/mac.20200312) | American Economic Journal: Macroeconomics, 2023, Q1 | Eq. 16, DC3, P4, H1d | Study who contributes to aggregate change. The US sex composition result does not establish age or duration effects. |
| [Time-Series Clustering: A Comprehensive Study of Data Mining, Machine Learning, and Deep Learning Methods](https://doi.org/10.14778/3749646.3749700) | Proceedings of the VLDB Endowment, 2025, Q1 | Eq. 4 | Compare model families fairly. This benchmark does not select a winner for the panel. |
| [What determines unemployment in the long run? Band spectrum regression on ten countries 1913–2016](https://doi.org/10.1016/j.strueco.2022.11.009) | Structural Change and Economic Dynamics, 2023, Q1 | Problem, DC1, H1a, Eq. 1 | Separate time scales and check structural breaks. This does not identify survey breaks in the present panel. |
| [Clustering Large-scale Time Series](https://doi.org/10.1007/s00357-025-09535-0) | Journal of Classification, 2026, Q1 | Eq. 5, P1 | PAM is an observed-medoid precedent. The authors compare distributions of stationary series. |
| [Comonotonic‐Based Time Series Clustering With Constraints: A Review and a Conceptual Framework](https://doi.org/10.1002/env.70047) | Environmetrics, 2025, Q2 | P1 | Distinguish common movement from marginal similarity. Neither copula fitting nor spatial constraints are required here. |
| [Quantile-based fuzzy clustering of multivariate time series in the frequency domain](https://doi.org/10.1016/j.fss.2022.02.015) | Fuzzy Sets and Systems, 2022, Q1 | Eq. 6, H1c | Test ambiguous series in simulation. Fuzzy membership is not a rejection guarantee. |
| [Naturally constrained reject option classification](https://doi.org/10.1007/s00138-024-01620-5) | Machine Vision and Applications, 2024, Q2 | P3, H1c | Calibrate rejection on validation data. Supervised classification does not certify unlabeled matches. |
| [Multivariate Time Series Imputation With Transformers](https://doi.org/10.1109/LSP.2022.3224880) | IEEE Signal Processing Letters, 2022, Q1 | Eq. 3 | Reconstruct masked input. This is not an instruction to fill genuine gaps in surveys. |
| [Duet-Diff: dual-prior and dual-stage diffusion with dependency-aware encoding for time series imputation](https://doi.org/10.1007/s44443-026-01530-8) | Journal of King Saud University - Computer and Information Sciences, 2026, Q1 | Eq. 1, Eq. 3 | Evaluate point and block masks and use historical seasonal information. No claim about the specific centering formula. |
| [Reducing Image Classification Errors in Convolutional Neural Networks Through a Fuzzy–Possibilistic Abstention Mechanism](https://doi.org/10.3390/app162110568) | Applied Sciences, 2026, Q2 | Eq. 14, P3, H1c | Compare abstention with a margin baseline. The published comparison uses images. |

Four records with abstracts were set aside: the M5 retail competition, automated goodwill decisions, confidence in semantic segmentation and sensor-specific imputation. Other retained papers outside economics supply closer comparisons for the chosen margin or masking rules. The eight records without usable abstracts were excluded, including the journal version of Hall and Kudlyak (10.1016/j.jmoneco.2022.06.003) and the constrained DTW paper (10.1016/j.patcog.2023.109804). Do not substitute an abstract from another edition.

The 13 additions were screened at abstract level only. The six earlier full-text checks below are separate. For a direct audit of individual claims, the citation records distinguish text copied from the pool from the reason each source applies.

## What the six local papers establish

Page numbers count from the first PDF page, including covers. Each link opens the local edition that was checked.

| Research question | Evidence in the original paper | Limit for r02 |
| :--- | :--- | :--- |
| How does the Colombian benchmark enter E2 and E5? | [Pérez-Rosero et al., pp. 4 and 14](../guidance/reference-papers/perez-rosero-2025-mdpi/perez-rosero-2025-mdpi.pdf#page=4) describe local biplots and time-ordered forecast evaluation. | The episode adaptation is a comparator, not a replication of their forecast. Their results do not set the 0.05 percentage-point margin in (17). |
| Why test a continuous reference in E1 and E6? | [Hall and Kudlyak, p. 2](../guidance/reference-papers/hall-kudlyak-2022-frbsf/hall-kudlyak-2022-frbsf.pdf#page=2) report approximately proportional recovery and discuss other countries. | A continuous reference tests the need for discrete types. The FRBSF edition (10.24148/wp2021-20) is distinct from the NBER pool entry (10.3386/w28111) and the journal article. Do not transfer quotations between them. |
| What does a flip in E3 mean? | [GALACTIC, pp. 3 and 5](../guidance/reference-papers/galactic-2603.05318v2/galactic-2603.05318v2.pdf#page=5) relates perturbation cost to moving an instance across a cluster boundary. | Finding a flip does not show that a segment outperforms matched controls on fresh draws. |
| Why require more than stability? | [Yeh et al., p. 2](../guidance/reference-papers/yeh-1901.09392v4/yeh-1901.09392v4.pdf#page=2) describe how a constant explanation can minimize sensitivity. | Their sensitivity measure is not the bootstrap agreement in (9). The example motivates testing explanation quality separately. |
| What remains unproven about H1b? | [Schlegel et al., pp. 2 and 12](../guidance/reference-papers/deep-clustering-2507.20840v2/deep-clustering-2507.20840v2.pdf#page=12) identify the evaluation of explanation faithfulness as a research direction. | A research agenda is not a priority claim. Test the gate against the same representation without the requirement at matched coverage. |
| Why examine participation in E4? | [Boďa et al., pp. 3 and 19](../guidance/reference-papers/okun-38-oecd-2026/okun-38-oecd-2026.pdf#page=19) discuss labor-force flows and informal-sector differences. | These findings motivate disaggregation. They do not establish differences in every demographic layer or validate the weights in (16). |

## Questions for the scientific review

- **H1b and H1c:** Do the independent perturbations and coverage-matched comparisons isolate the value of the gate? Supervised classification results cannot establish an error guarantee in unsupervised clustering.
- **H1a and H1d:** Can the study distinguish transferable shapes from a continuous recovery process, and does each matched pair have comparable demographic and duration coverage?
- **H1e:** Specify publication lags, unavailable continuations and the rationale for the 0.05 percentage-point margin. A forecast comparison paper does not establish that margin.
- **Equations (1) and (3):** Seasonal information and masking have precedents. The exact past-only estimator, treatment of nearly flat windows and numerical floor are study decisions. Test explicitly that preprocessing cannot recover the hidden value through centering.
