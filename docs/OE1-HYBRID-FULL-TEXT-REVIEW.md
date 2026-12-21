**OE1   /   FULL-TEXT REVIEW     •     20 DECEMBER 2026**

# When should an analogy change a forecast?

**Decision.** Keep cross-task agreement as a candidate diagnostic, not a validated rule for accepting corrections. The Colombian study already compares supervised and unsupervised relevance. A second paper already applies one decision to a complete residual trajectory. The narrower question is whether knowing *which episode* and *which forecast lead* an explanation belongs to improves the decision to use the **same** proposed correction.

This is a targeted review of the five approved sources (171 PDF pages), not a systematic review or a claim of priority. Page numbers below refer to the identified PDFs. The recommendations do not amend r04 or authorize experiments. The previous identity-only synthetic pilot tested neither deep representations nor forecast corrections.

## The Colombian starting point is stronger than the abstract suggests

[Pérez-Rosero et al., Computation (2025)](https://doi.org/10.3390/computation13050116), pp. 13–14, 21–24, Tables 3–4 and Figure 13. The local UMAP biplot characterizes samples and variables. The Gaussian process uses kernel length scales to assess predictive relevance. These analyses do not simply appear side by side. Figure 13 compares the high-relevance sets and names three shared indicators: general participation rate, real income tax and real salary (GPR, RIT and RS).

The plotted labels and accompanying discussion identify GP as supervised and UL-Biplot as unsupervised, despite a wording error at the start of the caption. The diagram is a variable-set comparison, not a local significance test. The descriptive branch uses contemporaneous indicators and time identifiers, whereas supervised regressors use lagged inputs. The results tables report three- and twelve-month windows. One methods sentence also mentions three and six months. Neither statement establishes a joint four-quarter forecast from a single issue.

**Implication.** Do not correlate unaligned input columns. Compare the responses of both tasks to edits of the same historical quarter blocks, on inputs observable at issue. Compare the economic variables separately where equivalent series and publication dates exist. Age, education, employment and participation remain external checks if they were reserved for structural validation; using them for selection would change that test.

## What the two deep branches would explain

- **Episode representation:** compare identity, ESN and masked convolutional reconstruction. A masked Transformer is a challenger. Freeze the representation and training medoids; test which historical edits change assignment versus matched control edits. The closed-form radius for the identity representation is not a certificate for a nonlinear encoder.
- **Forecast response:** keep the OE2 forecaster fixed. Estimate a separate segment response for each of its four outputs before correction. A supervised linear head trained on a frozen OE1 embedding tests predictive content; it cannot by itself establish agreement across independent models.
- **Actual correction:** report each donor's signed contribution at each lead. This explains a change to the baseline, not how the baseline was produced or why unemployment changed.

\newpage

**OE1   /   EVIDENCE THAT CHANGES THE COMPARISON**

# Four results that narrow the claim

## 1. Selective correction of a whole trajectory is prior work

[Jin et al., MURECAST, Symmetry (2026)](https://doi.org/10.3390/sym18091485), pp. 6, 9–12 and 16–17; Eqs. 5, 10, 14–15; Table 3 and Figure 5. A frozen traffic forecaster supplies time-valid, out-of-sample residuals. A learned estimator ranks candidate utility. Equation 15 uses **one set of scalar weights on whole residual vectors**. One calibrated decision activates the entire proposal or preserves the baseline. The abstract alone left that detail open.

| Traffic data | Always apply: MAE | Calibrated: MAE | Difference |
|:--|--:|--:|--:|
| PeMS04 | 17.85 | 17.73 | 0.12 |
| PeMS08 | 13.24 | 13.19 | 0.05 |

These are point differences in traffic units, not unemployment effects. The always-apply comparison changes how many cases are corrected. It does not isolate the best ranking at a fixed activation rate. Compare against a calibrated utility selector **on identical proposals**; call this an adapted control, not a replication of the full traffic system.

## 2. Better retrieval does not guarantee better forecasts

[Choi, Park and Cho, PRR, arXiv:2608.23221v3](https://arxiv.org/pdf/2608.23221v3), pp. 3–9, 20–21; Tables 1–2 and Figure 2. During training, future similarity supplies labels. Inference uses past information. PRR improves the retrieval metric against Pearson in 23 of 24 conditions. At the forecast level, with five frozen backbones, the counts are 79 wins, 15 ties and 26 losses in 120 conditions versus the direct forecast. These are different comparisons and denominators. On ETTh1, retrieval improves at all four horizons, yet forecasting loses in 14 of 20 conditions. A shuffled training future in PRR-Stat is not a wrong-episode explanation control.

## 3. Horizon-specific fidelity is not observed forecast accuracy

[Lee et al., HRX, arXiv:2609.12639v3](https://arxiv.org/pdf/2609.12639v3), pp. 4–5, 10, 32 and 37; Tables 2 and 35, Appendix L. HRX tests the correct lead map against a shared map and another lead's map. It recovered 43.3% of the most affected quarter of forecast steps under input corruption, versus a 25% random reference. The target is the model's response. The authors report no distinguishable forecasting gain from their input-selection or pruning trials. Cite v3 by identifier; its 2027 conference banner is not independent venue confirmation.

## 4. Batch diagnosis and individual selection differ

[Masood et al., Discover Artificial Intelligence (2026)](https://doi.org/10.1007/s44163-026-02012-6), pp. 17–19 and 27; Tables 4 and 7. At 80% retained coverage, risk is 0.0635 for confidence complement, 0.1072 for explanation volatility and 0.0808 for their hybrid. Yet aggregate attribution drift has a mean rank correlation of 0.6808 with batch error. These are tabular classification results. They motivate a strong confidence control, not a conclusion about unemployment.

\newpage

**OE1   /   PROPOSED FALSIFICATION TEST     •     NOT A REGISTERED PROTOCOL**

# Change the decision, not the correction

**Candidate C7.** At an equal fraction of eligible origins receiving a correction, does episode-specific agreement by lead improve realized path error relative to a calibrated utility rule without the agreement feature? Evaluate on unseen periods and economies. An improvement over the uncorrected predictor alone would not answer this question.

## Two controls that answer different questions

At issue $i$, let $U_i$ rank historical segments by their effect on assignment. Let $S_{ih}$ rank the same segments by their effect on the frozen forecast at lead $h$. A possible feature is

$$
\Gamma_{ih}=\rho_S(U_i,S_{ih})-
\frac{1}{|\mathcal M_i|}\sum_{j\in\mathcal M_i}\rho_S(U_i,S_{jh}).
$$

- **Wrong episode, same lead:** choose reference episodes $\mathcal M_i$ using only information available at issue. Match window length, calendar structure, segment positions and availability. Keep generic recency patterns. The reference is a placebo pairing, not a verified economic mismatch.
- **Same episode, wrong lead:** swap the forecast maps across leads while retaining the original lead-specific outcome. Include one shared-map comparator. If the rule averages four scores symmetrically, swapping their order leaves the average unchanged. Such a comparison cannot test lead specificity. Test the matched lead against its own outcome before pooling, or use a prespecified lead-sensitive rule with a separate calibration period.

Compare independent versus shared encoders and fresh versus shared perturbation draws. Treat constant maps, too few comparable blocks and empty reference sets as unavailable. Do not impute zero agreement. Check four- and eight-quarter histories separately. For differing lookback lengths, perturb only aligned observed inputs and report any unmatched history.

## What to predict and what to count

Let $b_{ih}$ be the frozen baseline and $d_{ih}$ the candidate adjustment computed **before** any decision. Compute both on every eligible origin using the same donors, whose full continuations were public at issue. After outcomes mature, measure

$$
g_{ih}=|y_{ih}-b_{ih}|-|y_{ih}-b_{ih}-d_{ih}|,\qquad
G_i=\tfrac14\sum_{h=1}^4g_{ih}.
$$

For two binary activation rules $a_i$ and $a_i^0$, each deciding once per path, the all-origin path MAE improvement over the reference rule is exactly
$\frac1n\sum_i(a_i-a_i^0)G_i$. Only decisions that differ can change the comparison. Positive values favor the candidate. $G_i$ is an evaluation target, never a forecast-time feature. A rule that predicts baseline errors need not predict correction benefits.

Compare geometry, each explanation alone, a shared map, a calibrated utility rule and a flexible model given both maps and the same reference information. Agreement is deterministic given those inputs: any advantage is practical, not new population information. Report native use, nonzero adjustments, fallback, unavailable support, lead errors and late-lead harm alongside matched rates. Keep paths intact in paired country and calendar-block resampling. Do not extend binary-loss bounds to continuous gains or replace r04's one-quarter endpoint.

**Decision boundary.** If the signal survives the placebos but does not improve the fixed-proposal comparison, retain it as a diagnostic only. None of the five studies establishes C7 for cross-country unemployment.
