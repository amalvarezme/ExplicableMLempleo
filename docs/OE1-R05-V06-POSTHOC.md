# OE1 | When should an unemployment analogy be reported?

**Proposed v06, not registered.** [Reading copy](OE1-R05-V06-POSTHOC.pdf) · [Proposal r05](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md) · [Active v05](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v05.md). Append the first block inside E3 and the second inside E5g. The worked checks and references are outside the insertions.

**Decision in brief.** First explain the assignment to an observed historical prototype. Then ask whether that explanation warrants reporting the analogy. Only after both steps compare the unsupervised reading with a separately trained forecast. The forecast cannot certify the analogy. No new loss, encoder optimization, access permission or result is introduced.

## E3 insertion

### Post-hoc audit of a frozen analogy

**Scope and provenance.** H1b and H1c remain co-primary. E2 reconstruction, including the D-series, is auxiliary evidence about representations. Do not rank checkpoints by the observed shock errors. Use W8 and the registered masked convolutional reference first, with the direct normalized shape as a geometric control. Retain the other E2 comparisons and W4 sensitivity. Treat shared R0 and D0 states as paired references, not independent fits. For each eligible fold record training countries, dates, preprocessing, checkpoint, medoid identities, distance, tie rule, generator and threshold versions. A checkpoint exposed to the outer test fold is ineligible for that fold. Synthetic checkpoints support a development demonstration, not a real-data verdict.

**What is frozen.** Let \(x_i\) be the seasonally adjusted history at issue \(i\), \(z\) its complete-window shape from r05 (2), \(f\) the fixed representation and \(p_k\) an observed training episode. Define

$$
D_{ik}=d\!\left(f(z(x_i)),f(z(p_k))\right),\qquad
g_i=\arg\min_k D_{ik},\qquad
M_i=\frac{D_{i(2)}-D_{i(1)}}{D_{i(2)}+\varepsilon}.
$$

The ordered distances refer to the two nearest distinct candidates. A tie has zero margin. Normalize once, using the original input convention of the encoder. Keep the level, intensity and raw rate path for the report. Exclude unsupported or near-flat histories before assignment. Separate a gap or survey break from a genuine extreme. A common shock date does not establish a shared economic mechanism.

**Two different operations.** If only encoder weights exist, the original cluster decision is not recoverable. Estimate \(K\) and the bank on admissible training histories only, using the existing nested selection and support rules. This defines a new assignment layer, which must then be frozen. If a verified bank already exists, reproduce its original assignments before editing. Neither operation updates the encoder to make explanations look better. Use a stripped-down synthetic replay only to test interfaces; do not call it a replication of an earlier clustering result.

### From a candidate explanation to a refusal

**Model response.** For an admissible interior block \(S\), edit the underlying observations, rebuild the same derived inputs and recompute the visible history's full shape after the edit. Query the original assignment, not a surrogate or a fitted display. For stream \(r\), let \(n_{iSr}\) count valid draws for each block and write

$$
I_{ir}(S)=\frac{1}{n_{iSr}}\sum_{a=1}^{n_{iSr}}
\mathbf 1\{g(\widetilde x_{iSa}^{\,r})\ne g_i\}.
$$

Before observing response scores, freeze admissibility and the control matching rule. Use earlier training donors matched on calendar season and block length. Check boundary changes, raw displacement and normalized displacement under the E3 caliper. Analyze conditional Gaussian process replacements separately; the replacement generator is not the supervised forecaster. Choose the most influential admissible block \(S_i^*\) on discovery draws. Fix its nonoverlapping controls \(\mathcal C_i\) without looking at subsequent flips. Apply exactly the same budget and eligibility rules to a random selector. Use fresh draws for each contrast:

$$
F_{ir}=I_{ir}(S_i^*)-
\frac{1}{|\mathcal C_i|}\sum_{C\in\mathcal C_i}I_{ir}(C),
\qquad r\in\{\mathrm{gate},\mathrm{audit}\}.
$$

**Reporting decision.** Let \(B_i\) be the training-aligned stability in r05 (9). For an eligible episode with available evidence, B7 reports the assigned medoid only when

$$
A_i=\mathbf 1\{M_i\ge\tau_M\}\,
\mathbf 1\{B_i\ge\tau_B\}\,
\mathbf 1\{F_{i,\mathrm{gate}}\ge\tau_F\}=1 .
$$

Fit thresholds on development data as specified by E3 and then lock them. Missing evidence forces refusal with an explicit reason, not a numerical zero. Archive the runner-up, score margins, calendar support, selected and control blocks, attempts, valid draws and every reason for refusal. No audit outcome can change a decision. A fixed-encoder resampling of the bank measures conditional stability only; label it separately. It cannot replace the registered full-refit stability analysis. If the necessary refits are unavailable, report that limitation rather than asserting full B7 validity.

**Falsification.** On real held-out episodes test H1b before rejection, including declined episodes on the common auditable support. Require positive adjusted lower bounds both for the audit contrast and its difference from the placebo contrast. A large flip rate under every edit does not meet this requirement. For H1c only the reserved discrete synthetic panels supply the truth:

$$
R_b(c)=\frac{\sum_i w_{ib}(c)\,\mathbf 1\{y_i\ne y_{p_{g_i}}\}}
{\sum_i w_{ib}(c)} .
$$

Here \(y\) is a generating class, not a cluster index. The weights implement E3's raw coverage quotas and fractional ties, not the native gate. Zero denominator means unavailable. Use the seven registered coverage points and the paired, equally weighted mean of \(R_b(c)-R_{B7}(c)\) for each of B4, B5 and the matched placebo. Keep the original five-test family, resampling and support conditions. No real-world mismatch label is inferred. Neither test can be replaced by agreement with a forecast.

| Assignment card | Training medoid | Runner-up | Margin | Stability type | Selected and control blocks | Gate contrast | Audit contrast | Decision and reasons |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Reported example | | | | | | | | |
| Declined example | | | | | | | | |
| Unsupported example | | | | | | | | |

## E5g insertion

### Two post-hoc comparisons, two different units

**Design boundary.** This is a diagnostic extension of E5g, conditional on its existing access, eligibility and chronology requirements. Keep E3 independent. First show episode-level time maps; then show labour-group profiles on a separately disclosed complete-case subset. The first comparison asks which dates influence each model. The second asks which economic characteristics distinguish the assigned groups and contribute to the forecast. They do not estimate the same quantity. Do not combine them into one index, add a feature to F7 or use them to choose the representation.

**Time comparison.** Use the same W8 origin, common two-quarter block positions and unemployment-rate edits in the two frozen pipelines. With an observed flank on both sides there are at most five positions. For each lead \(h=1,\ldots,4\), let \(b_h(X_i)\) be the frozen PSANH forecast in rate units, recovered from its predicted change and the observed origin level. Use the r05 (27) alignment streams, independent of discovery, gate and audit and independent across branches conditional on the same replacement law:

$$
U_i(S)=I_{i,\mathrm{align}}(S),\qquad
P_{ih}(S)=\frac{1}{n_{iSh}}\sum_{a=1}^{n_{iSh}}
\left|b_h(\widetilde X_{iSa})-b_h(X_i)\right|.
$$

Here the sum covers the valid forecast draws only. \(U_i\) measures assignment flips before abstention; \(P_{ih}\) is in pp before any correction. Hold unrelated inputs fixed and recompute derived inputs. Compare ranks, not their raw magnitudes. Preserve the existing shared-draw sensitivity and use the same common position mask for all leads and references.

**Specificity.** Use midrank Spearman correlation across aligned block positions. With the five distinct matched earlier episodes \(\mathcal M_i\) selected under E5g, compute

$$
C_{ih}=\rho_S(U_i,P_{ih}),\qquad
\Gamma_{ih}=C_{ih}-\frac{1}{5}\sum_{j\in\mathcal M_i}\rho_S(U_i,P_{jh}).
$$

Report all four raw and excess agreements. A high raw correlation may reflect generic recency. If fewer than three positions survive, a required map is constant, a reference is missing or the forecaster cannot be called on edited inputs, mark the contrast unavailable. Do not substitute archived point forecasts, grouped Shapley values, a classifier of medoid labels or a linear probe of the same embedding. W4 cannot support this alignment under the registered interior rule. E3 and its valid single-position contrasts can still be reported.

**Utility remains separate.** Retain the existing lead-sensitive statistic \(T_i\) and the unchanged F6 versus F7 comparison at matched use. A uniform absolute adjustment profile gives \(T_i=0\) even if every raw correlation is high. If there is no eligible proposed adjustment, retain the baseline under the original fallback rule. The diagnostic does not authorize interventions in a forecast. Neither a correlation nor a shared attribution proves a causal labour-market mechanism.

| Issue and support | Selected block | Assignment response | Forecast response (pp) | Same-episode rank agreement | Matched reference | Excess agreement | Unavailable reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lead one | | | | | | | |
| Lead two | | | | | | | |
| Lead three | | | | | | | |
| Lead four | | | | | | | |

### Labour-group comparison inspired by the Colombian study

**Common support.** This is an adaptation of the two-list comparison, not a replication of the Colombian variable ranking. Use four predeclared groups shared with the PSANH attribution game: unemployment rates at ages 15–24 and 25 or older; unemployment rates by education; participation with employment; and the share unemployed for twelve months or more among unemployed people. This last group is complementary; its absence must not shrink the original E3, E4 or E5g samples. Do not substitute education shares for education-specific rates. Map units, age boundaries, denominators, reference dates and source releases before comparing. Require a complete common roster for all four groups and leads, and record every exclusion. Never replace missing indicator values with zero importance.

**Unsupervised profile.** Work within one frozen assignment and forecast version at a time. Form the descriptive cohort from B7-eligible, accepted W8 histories on the common E5g calendar, before F6 or F7 activation. Report the original cohort size, B7 coverage and complete-case support. This is conditional on acceptance, not a population estimate. For each group \(j\) let \(v_{ia}\) be the training-standardized value at indicator and lag coordinate \(a\in J_j\) on that roster. Give each economy equal total weight and its origins equal weight within economy. With weights \(w_i\) summing to one, cluster weight \(W_k\), cluster mean \(\bar v_{ka}\) and cohort mean \(\bar v_a\), define

$$
L^U_j=\frac{1}{|J_j|}\sum_{a\in J_j}
\frac{\sum_k W_k(\bar v_{ka}-\bar v_a)^2}
{\sum_i w_i(v_{ia}-\bar v_a)^2},\qquad
W_k=\sum_{i:g_i=k}w_i .
$$

Use weighted means throughout. Report cluster support and composition. Require at least two represented clusters with at least two distinct economies in each represented cluster, positive training scales and positive cohort variance for every declared coordinate. Otherwise mark the comparison unavailable. This between-cluster share is descriptive: the indicators did not enter the headline assignment. It is neither a model-input attribution nor proof that a demographic variable caused the assignment. A training-fitted local biplot may illustrate the profile but cannot validate it.

**Supervised profile.** For the same cohort use the signed PSANH group Shapley values \(\phi_{ijh}\) from the original nine-group masking game. Keep the other groups in that game. Verify that the full attribution sum recovers the forecast relative to its all-missing reference at each lead. Reject mismatched versions or unverified rows. Compare four groups only after attribution, using

$$
L^P_{jh}=\sum_i w_i |\phi_{ijh}|.
$$

Report signed contributions separately. Use four lead-specific rankings; do not average the horizons into a single ordering. Ranks can be compared across the two profiles, but the numerical scores have different units. For a separate within-economy sensitivity, require at least two origins per economy. Subtract each economy's coordinate mean before computing the unsupervised share and each economy's signed lead-specific contribution mean before taking absolute values. Recompute both uncentered profiles on that same subset. Do not use this sensitivity to choose the reported ranking.

**Overlap.** With four groups the upper quartile has mass one. Split it equally across groups tied at the maximum of each nonconstant profile. Let \(t^U_j\) and \(t^P_{jh}\) be those masses. Report the two ranked lists, midrank Spearman agreement and

$$
O_h=\sum_{j=1}^4\min(t^U_j,t^P_{jh}),\qquad
O^0_h=\frac{1}{24}\sum_{\pi\in\mathfrak S_4}\sum_{j=1}^4
\min(t^U_j,t^P_{\pi(j)h}).
$$

The 24 relabellings give a descriptive reference, not a randomization test. A constant or incomplete profile is unavailable. Display shared, unsupervised-only and supervised-only groups and mark ties. A tie-free upper quartile contains one group; it is not evidence of broad agreement. Show the largest departures as well as overlaps. Use all eligible versions, including unsupported versions in the coverage ledger; never pool incompatible cluster labels. These descriptive summaries add no new confirmatory test or selection rule.

| Forecast version and lead | Common economies | Origins | Unsupervised top | Supervised top | Rank agreement | Overlap | Relabelled reference | Support limits |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Main profile | | | | | | | | |
| Within-economy sensitivity | | | | | | | | |

**Execution boundary.** Reuse the E3 and E5g budgets and cached admissible predictions. Summarizing the four-group profiles requires no new encoder fits or forecasts if complete, verified attribution rows already exist. If generating Shapley values would require new calls, record the gap, cost and permissions before proceeding. Require the original case display and support checks before any aggregate table. Report disagreement without changing the B7 decision or the F6/F7 adjustment. Keep the original primary criteria, temporal dependence, correction families and release requirements.

## Worked checks and references

**Not empirical results.** Suppose discovery selects a block and gate flip rates are 0.65 for that block and 0.15 for its matched control. The contrast is 0.50. A second assignment with rates 0.90 and 0.88 has a contrast of only 0.02. The latter is more sensitive but less selective. Neither pair establishes held-out faithfulness, which requires independent audit and the placebo comparison.

If the episode and every matched reference give the same strictly increasing position ranking at a lead, both correlations equal one and the excess is zero. For the group display, let the unsupervised upper quartile split equally between age and education while the supervised top is age only. Then the overlap is 0.50; the average over all relabellings is 0.25. If every group ties, report no agreement statistic.

**Why the unsupervised score is bounded.** For one coordinate, write \(v_{ia}-\bar v_a=(v_{ia}-\bar v_{ka})+(\bar v_{ka}-\bar v_a)\) within cluster \(k\). The weighted cross term vanishes because the within-cluster deviations sum to zero under the same weights. Total variation therefore equals between-cluster plus within-cluster variation. Each supported ratio is in \([0,1]\), as is the group mean. With four equally weighted economies and clusters \((1,2)\) and \((3,4)\), the coordinate values \((0,2,4,6)\) give a between-cluster share of \(4/5\). Relabelling the clusters cannot change the score.

**What to put on an analogy card.** Identify the query economy, origin, source vintage and training fold. Show the query and its nearest two observed candidates in pp, the decisive interval against its matched control, the margin, stability type, independent audit and exact refusal reasons. If available, show four forecast-response rows and a separate link to the cohort profile. Never copy a cohort-level ranking onto one episode as its individual explanation. If the supervised branch is unavailable, the assignment audit can still stand on its own.

**First feasible check, not yet run.** On development only, verify encoder and input hashes, then compare the frozen W8 convolutional reference with normalized identity on identical queries. Select training-only medoids without calling the deep retraining path. Check historical donor support and matched edits before estimating any flip. Record the unfiltered denominator, exclusions, missing evidence and conditional stability separately. A technical replay does not replace full-model resampling or the registered E1, E3 and E6 tests.

**Source boundaries.** [Pérez-Rosero et al., Figure 13](https://www.mdpi.com/2079-3197/13/5/116) [verified: 2026-12-20] compare the upper-relevance variables of GP and UL-Biplot. The group statistic here is a proposed adaptation, not the original biplot derivative. The [PSANH manuscript](../../hamiltonianEconomia/paper/main.tex) defines the nine-group Shapley game, not the segment intervention. [GALACTIC](https://arxiv.org/abs/2603.05318) [verified: 2026-12-20] is a precedent for local and global time-series cluster counterfactuals. [Perturbation validation in time-series classifiers](https://pmc.ncbi.nlm.nih.gov/articles/PMC12284047/) [verified: 2026-12-20] motivates sensitivity to the editing law but does not establish performance on these economic episodes.
