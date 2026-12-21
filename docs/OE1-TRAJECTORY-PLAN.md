# OE1 | Do faithful analogues improve the path of unemployment?

**Scope.** H1e in [registered r04](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r04.md) and the proposed H1g extension in the [r05 preview](OE1-R05-FORMULATION-PREVIEW.md) ([candidate map](OE1-R05-FORMULATION-PREVIEW.graph.html)). The [Morfeo evidence register](../../economiaDiego/proposals/2026-12-tesis-desempleo/artefactos/tesis/EVIDENCE-ALIGNMENT.md) distinguishes results from proposed tests. This plan is not an experimental approval. F0 is the frozen seasonal PSANH predictor. The separate cycle audit found excess rotation in three of four observed planes but did not establish a port-Hamiltonian interpretation in any plane.

## What the experiment compares

Use four quarterly predictions issued together. The four- or eight-quarter historical window $W$ used to recognize an episode is independent of the forecast length $H=4$. The thesis endpoint remains one quarter. An eight-quarter forecast is exploratory and requires a new direct OE2 baseline, enough complete donor histories and separate calibration.

~~~mermaid
flowchart TD
    A["E0: freeze release ledger at issue o"] --> B["F0: one OE2 fit, four direct forecasts"]
    A --> C["Match the observed episode using past data only"]
    C --> D["Keep donors with four mature out-of-sample errors"]
    D --> G{"Valid donor set and rule accepts?"}
    G -->|Yes| J["Use one donor set and one weight vector for h1 to h4"]
    J --> K["Add the weighted error vector to F0"]
    B --> K
    G -->|No| L["Return all four F0 values unchanged"]
    B --> L
    K --> V["E5: compare F0 to F5 at identical issues"]
    L --> V
    V --> T["Primary: one-quarter MAE and its paired upper bound"]
    V --> U["Secondary: path, changes, terminal loss and fallback"]
~~~

**Figure caption for the next experimental diagram.** One timestamp fixes the observed episode, the baseline fit and the donor archive. The selector cannot access the query continuation. A donor contributes all four errors or none. The accepted and fallback paths enter the same paired comparison. Show the frozen baseline alongside both routes and keep the primary h1 test separate from the path diagnostics.

The decision diamond depicts F5. For the full E5 comparison replace its selector with each alternative below. Do not draw a feedback edge from E5 losses to episode selection. Show the same issue date, observed history, donor periods, F0, F4, F5 and subsequently observed trajectory on each example. Include an abstention example and one case where endpoint and path rankings differ. Do not replace an approved Smith diagram before a new design is agreed.

## E0. Origin and release checks

The [legacy target-year audit](../../hamiltonianEconomia/experiments/trajectory-audit/README.md) flags 504 of 1,344 cells with a training cutoff later than their nominal origin. Simply grouping these cells gives only 84 complete paths under one annual fit. The [E16 reconstruction](../../hamiltonianEconomia/implementations/unemployment-forecast/Unemployment-Forecast-Heldout/Results/e16/reviewer_report.md) instead uses one fit selected by the first target for all four leads. The [OE2 manuscript](../../hamiltonianEconomia/paper/main.tex) reports 252 exploratory paths (28 economies at nine issues), with mean path MAE 0.073 pp lower than pooled LSTNet. Those paths do not constitute 252 independent issue dates or a first-release archive. Neither comparison measures an OE1 correction. Do not use either export as a donor bank without checking actual availability.

1. Store country, issue timestamp, last observed quarter, model version, fit ID, seed set, training and calibration cutoffs, input vintage, four forecasts, horizon-specific target period, outcome release time, version and break flags. Exclude features, training labels, preprocessing, calibration or model selection informed by later releases. Reject forecasts assembled from different refits.
2. Retrieve a donor using only its observed history and the frozen representation. The donor's own baseline forecast must have existed out of sample at its issue. All four subsequent observations must have been published by the query issue. A three-quarter continuation cannot contribute to the four-quarter rule, even at h1. Record failure reasons, including unavailable archives.
3. Fit selectors, correction strength and thresholds on development origins through 2022Q4 with strictly earlier information at each origin. Keep 2023 to 2025 retrospective, report 2026Q1 to 2026Q3 separately and reserve 2026Q4 onward for forecasts frozen before release. Without archived vintages label the evaluation retrospective. Never use future information to decide which query receives a correction.

## E5. Vector correction and controls

For query $i$, let $\mathcal N_i$ be its common eligible donors. Let $\mathbf e_j$ contain realized minus forecast rates at the four leads of donor $j$ in percentage points (pp). For nonempty support require $w_{ij}\ge0$ and $\sum_j w_{ij}=1$; the same weights apply at every lead. Set $\boldsymbol\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_4)$ using development only. The correction in the r03 draft, Eq. (18), is

$$
\widehat{\mathbf U}^{F5}_i=\widehat{\mathbf U}^{F0}_i+
\begin{cases}
\boldsymbol\Lambda\sum_{j\in\mathcal N_i}w_{ij}\mathbf e_j,
& A_i=1,\ \mathcal N_i\ne\varnothing,\\
\mathbf 0,&\text{otherwise}.
\end{cases}
$$

A shared donor set does not itself guarantee smoother dynamics. Keep an independently retrieved donor set per lead as a sensitivity analysis, not as a source of substitute values when the common-set rule abstains. Run that contrast both on its natural support and on shared complete support to separate availability from selection.

| Arm | Correction to the same frozen OE2 path | What the comparison isolates |
| :--- | :--- | :--- |
| F0 | None | Baseline safety and net utility |
| F1 | Mean of available historical error vectors | General bias correction |
| F2 | Random eligible donors | Selection beyond chance |
| F3 | Distance-based analogues | Geometric similarity |
| F4 | Distance, margin and stability | Strong control without the faithfulness check |
| F5 | Full FG-TPL rule | Incremental value of explanation-based selection |

Use the same issue ledger, loss definition and tuning budget across arms. Match donor counts and compute budgets for like-for-like retrieval. Compare F4 and F5 at common coverage as well as at frozen operating points. Keep abstentions in the primary denominator. Report fraction gated in, usable donor count, fraction actually changed and fallback reasons. An all-fallback run is identical to F0 and cannot establish added value.

## Scores and decisions

Define $r_{ih}^m=\widehat u^m_{i+h\mid i}-u_{i+h}$, the opposite sign to the donor residual. On the same $n$ complete country-origin paths, Eq. (19) measures levels and changes:

$$
L_{\rm path}^m=\frac{1}{4n}\sum_i\sum_{h=1}^{4}|r^m_{ih}|,\qquad
L_\Delta^m=\frac{1}{3n}\sum_i\sum_{h=2}^{4}|r^m_{ih}-r^m_{i,h-1}|.
$$

- **Primary, all eligible h1 origins.** Keep issues with an observable first target even if later targets have not matured. Compare paired h1 MAE for F5 minus F0. The one-sided 95% upper bound must be below the justified tolerance for non-inferiority and below zero for superiority. The thesis value 0.05 pp is provisional; report 0.01, 0.02, 0.03 and 0.05 pp without selecting a margin after scoring.
- **Secondary, common complete paths.** For each loss report $G_m=L^m-L^{F5}$, positive for improvement. Report F0 and F4 contrasts first. Tabulate h1 to h4 separately to reveal late harm. Evaluate pooled RMSE, error of the four-quarter mean, directional agreement, correlation on non-flat paths, peak timing and censored recovery. Use the definitions in the OE2 plan. Recalibrate any corrected interval on earlier mature residuals; marginal coverage is not simultaneous coverage.
- **Uncertainty.** Keep four leads, paired arms and shared calendar shocks together in economy and contiguous-time-block resampling. Predeclare the two path losses against F0 and F4 as one family if tested, with Holm adjustment at 0.05. Report intervals, losses by issue, overlap, donor reuse and sensitivity to omitted economies. With only three annual issue dates show descriptive comparisons, not a confirmatory time-generalization claim.
- **Attribution.** Report the common F5-adjusted subset for every arm as a secondary diagnostic, never as the sole result. A gain over F0 but not F4 supports residual correction, not a benefit from faithfulness. Better dynamics do not establish non-inferiority at h1.

## Candidate E5g. When to apply a fixed proposal

Keep H1e and F0 to F5 intact. Separate B7 eligibility from the one-per-path decision to intervene. On a common pool with mature donors, vary only that decision. F6 estimates utility from information available at issue; F7 adds alignment of historical assignment sensitivity with the independent predictor's response at each lead. Score the same calibrated proposal before looking at outcomes. Compare at equal activation within contemporaneous cohorts and report native use and fallback separately. A frozen encoder with a supervised head is a diagnostic, not evidence from an independent predictor. The negative B11 synthetic order pilot did not evaluate this hypothesis.

Hold the realized future and the adjustment fixed while pairing the explanation with another matched history or permuting its lead labels. A symmetric average of the four agreement entries cannot detect the latter. If only the controls improve or the gain disappears against the calibrated utility rule, do not promote the alignment statistic to an operational requirement.

## Transfer to OE3

The scalar E5 comparison is not a test of the accounting identity. With employment and participation fixed, changing unemployment by $d$ changes the residual by exactly $d$. For the joint territorial extension, apply one prespecified reconciliation rule to both alternatives before computing their effective difference. If the alternatives coincide after reconciliation, report a fallback. Measure every rate, residual and supported institutional violation before and after that step. Never use realized target-period employment or participation to repair a forecast.

SO3 in the thesis means OE3 here. National replication is monthly. Evaluate metropolitan moving quarters at the three-month lead and report departmental series on their annual scale. Freeze the source model and prototypes; any local adapter must have the same fitting budget across the four combinations of analogue use and institutional constraints.

## Required checks before running

| Fixture | Expected behavior |
| :--- | :--- |
| Late training label or revised input; mixed fit IDs | Flag the issue; exclude from the strict evaluation and count the reason. |
| Only three donor outcomes published, or a survey break | Exclude the entire donor. If no donor remains, F5 equals F0 at all leads. |
| One eligible donor, unit shrinkage, positive missed unemployment rise | Add the positive donor error, never subtract it or cumulate it across leads. |
| Two donors with different continuations | Verify the same IDs and normalized weights across leads, and the componentwise correction. |
| Constant offset, flat path, one missed peak | Level loss detects the offset; step loss ignores it; undefined shape and missing events remain explicit. |
| Zero corrections or no complete test paths | No credit for utility; conditional metrics on empty support remain undefined. |

Archive the issue and exclusion ledgers, donor IDs and weights, pre- and post-correction paths, F0 to F5 score tables, gain intervals and example panels. If E5g is approved, add both rankings, common eligibility, decision swaps and placebo results. Do not refit OE2 during the comparison.
