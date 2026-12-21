# E2 | Reversible reconstruction and three evaluation axes

**Registered locally in [v04](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v04.md) on 20 December 2026.** The only changes from [v03](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v03.md) are the following E2 block immediately before **Selection.** and the revision summary. The [six-arm comparison](OE1-R05-REGULARIZATION.md) remains intact. No new arm, refit, retrospective model selection or change to the [r05 formulation](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md).

The [frozen validation replay](../implementations/fg-tpl/FG-TPL/Benchmarks/three-axis-v04/README.md) is reported separately from the protocol. It uses the 28 existing seed-1701 checkpoints, not the reserved evaluation panels.

## Registered insertion

**Three views of the same reconstruction.** This secondary E2 analysis separates geometric error, sensitivity to the visible scale and the economic magnitude of a missed change. The question is whether the direction of each registered contrast survives a change of units or weighting. Keep W8 primary and W4 a sensitivity. Freeze the v03 arms, inputs, seeds, masks, validation rule, checkpoints and visible-mean control. Use the same hidden predictions for all three views. The v03 normalized MSE remains the primary ablation endpoint. Its original-unit safeguard, 20 paired contrasts, uncertainty procedure and decision rule stay in force. Neither new diagnostic can rescue a failed contrast or select a dropout rate.

**Reversible coordinates.** Let \(u_j\) denote the quarterly rate in percent and \(x_j=u_j-\widehat{s}_j\) its seasonally adjusted value. Estimate the seasonal profile solely from the prior context as in E0. For each mask let \(V\) be the visible positions and \(H\) the hidden positions. Save the following quantities separately from the normalized shape:

$$
\mu_V=|V|^{-1}\sum_{j\in V}x_j,\qquad
a_V=\left(\sum_{j\in V}(x_j-\mu_V)^2\right)^{1/2},\qquad
b_V=\max(a_V,10^{-6}).
$$

For each width and training split, freeze \(\tau_W\) as the larger of \(10^{-6}\) and the linearly interpolated fifth percentile of \(a_V\) over all legal training views. Use \(c_V=\max(b_V,\tau_W)\). The native divisor \(d_V\) is \(b_V\) for R0, R2 and the visible-mean control, and \(c_V\) for R1, R3, R4, R5 and its separate sensitivity. These are the existing input and target rules, not a new normalization of the trained weights. Keep the mask explicit, and use only visible values to compute the forward transform. For each hidden prediction invert with the same arm's divisor:

$$
z_{j,V}=(x_j-\mu_V)/d_V\quad(j\in V),\qquad
\widehat u_j=\widehat s_j+\mu_V+d_V\widehat z_j\quad(j\in H),
\qquad e_j=\widehat u_j-u_j.
$$

The restored residual is in percentage points (pp). Adding the same seasonal component to both sides leaves a level error unchanged, but raw quarter-to-quarter changes require the seasonal components at both dates. Reversibility means that the coordinate change can be inverted, not that a hidden value can be recovered without error. Never use a hidden rate to estimate the level, intensity, floor or seasonal component.

**Scoring.** Average over hidden positions first. For each view report the following scores side by side, never as a composite:

$$
G=|H|^{-1}\sum_{j\in H}(e_j/b_V)^2,\qquad
R=|H|^{-1}\sum_{j\in H}(e_j/c_V)^2,\qquad
A=|H|^{-1}\sum_{j\in H}|e_j|,\qquad
Q=|H|^{-1}\sum_{j\in H}e_j^2.
$$

1. **Geometric, primary:** \(G\) reproduces the common v03 masked error, not the medoid distortion. Keep its full denominator, including low-amplitude views.
2. **Robust, diagnostic:** \(R\) uses the same bounded divisor for every arm, including the control. Report the fraction with \(b_V<\tau_W\) and the loss share of the most influential one percent of windows for both scores. Average over masks before ranking windows by loss, round the count up and use the pooled window total for this concentration diagnostic only. A change in concentration is not a change in prediction.
3. **Economic:** \(A\) is MAE in pp and \(Q\) is MSE in squared pp. Report both, plus the change diagnostic below. Do not compare a training objective in Huber units with an evaluation MSE.

**Interpretation check.** For the same prediction and view, \(R=G(b_V/c_V)^2\leq G\) by construction. Never interpret that inequality as a gain. Instead compare each variant with R0 within each score on identical panels. Report a reversal when the paired mean difference has opposite nonzero signs under two scores. Report ties separately. A sign change is a sensitivity finding, not an additional hypothesis test.

**Abrupt changes, descriptive only.** Before validation, freeze a separate threshold for each width: the linearly interpolated 95th percentile of absolute raw quarter-to-quarter changes within eligible training windows. Count each transition once per family, panel, economy and ending quarter, before masking. Do not bridge gaps, survey breaks or window boundaries. Keep nonzero changes at or above the threshold and separate rises from falls. This is an operational definition, not a recession label. The observed change is used only after prediction to form reporting strata; it must never govern admission, assignment or fitting.

For an adjacent pair inside one window, use only masks hiding at least one endpoint. Copy the observed value at a visible endpoint and use its restored prediction at a hidden endpoint. When both are hidden use both predictions from the same view. Compare the reconstructed signed change with the observed signed change. Average absolute change error in pp and direction agreement over applicable masks of the same transition before aggregating transitions. A zero prediction does not match a nonzero direction. Report transition and panel support by direction; a missing stratum is unsupported, not zero loss. No crisis or policy interpretation follows from a synthetic jump.

**Reporting and limits.** First show a visible-scale distribution and an example of the largest absolute change, breaking ties by family, panel, economy and date. Then show the table by width and encoder, with matched R0 differences, including any sign reversal. Use the existing mask, window, seed, panel and family aggregation for the level scores; for changes use transitions instead of windows. Preserve missing support and match denominators within each comparison. Record signed predictions, masks, dates, visible statistics, seasonal profiles and training thresholds. Aggregate squared and absolute errors alone cannot recover the direction of a change. The additional scores are descriptive, with no extra significance claims. Development diagnostics informed this design and cannot serve as independent evidence. Compute the extension as one pass over stored predictions and masks or a frozen forward replay, with no new optimization. Keep prior artifacts immutable and write any future diagnostics separately.

| Arm | Width | Encoder | Paired panels | Geometric MSE | Robust MSE | MAE (pp) | MSE (pp²) | Floor share | Geometric tail share | Robust tail share | Contrast reversal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Visible mean | | | | | | | | | | | |
| R0 | | | | | | | | | | | |
| R1 | | | | | | | | | | | |
| R2 | | | | | | | | | | | |
| R3 | | | | | | | | | | | |
| R4 | | | | | | | | | | | |
| R5 | | | | | | | | | | | |
| R5b sensitivity | | | | | | | | | | | |

| Direction | Arm | Width | Encoder | Threshold (pp) | Paired panels | Transitions | Change MAE (pp) | Direction agreement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rise | | | | | | | | |
| Fall | | | | | | | | |

## Evidence and limits

The [RevIN reference implementation](https://github.com/ts-kim/RevIN) [verified: 2026-12-20] motivates restoring instance coordinates. [De Paepe et al.](https://zenodo.org/records/3248699) [verified: 2026-12-20] discuss nearly flat subsequences in normalized distance comparisons. [Timer's imputation protocol](https://github.com/thuml/Large-Time-Series-Model/blob/main/scripts/imputation/README.md) [verified: 2026-12-20] illustrates scoring hidden segments. These are precedents, not evidence of an optimal fifth or 95th percentile for unemployment. Neither threshold may be retuned on the reserved evaluation panels.

## Development preflight (outside the registered insertion)

The following checks are not part of the prospective protocol. They use only the training and validation replicas of the [v03 design](../implementations/fg-tpl/FG-TPL/Design/regularization.json), without training or scoring the reserved evaluation panels. The existing [single-seed pilot](../implementations/fg-tpl/FG-TPL/Benchmarks/regularization-v03/seed-1701/README.md) remains unchanged.

| Width | Training transitions | Training scale floor | Training change threshold (pp) | Validation rises / falls | Validation views below floor |
| --- | ---: | ---: | ---: | ---: | ---: |
| W4 | 8,898 | 0.06487841 | 0.69273753 | 49 / 48 | 142 / 2,916 |
| W8 | 7,455 | 0.20033713 | 0.68525242 | 46 / 44 | 91 / 1,785 |

Recompute thresholds from full-precision inputs rather than the rounded values above. Rebuilding the seasonally adjusted inputs reproduced the original tensor and panel-span hashes. Replacing hidden values by a sentinel left the visible transform unchanged. A float64 round trip on known targets recovered rates and adjacent changes to within 1e-12 pp across both widths. That test checks arithmetic, not model accuracy. Rising and falling events were present in 15 and 18 of 25 W4 validation panels, respectively, and in 15 and 17 of 25 W8 panels. Retain the support counts rather than filling absent events with zeros.
