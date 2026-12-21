# Reliable unemployment analogies and four-quarter corrections

**Review draft | v06 experimental design | 20 December 2026.** Not registered. No training, evaluation or release is authorized.

## Separate geographic transfer, time ordering and prospective decisions

Reliable unemployment analogies and four-quarter corrections. Separate geographic transfer, time ordering and prospective decisions.

**Dataset:** planned independent panel of 28 economies, quarterly ILOSTAT aggregates with source and survey-break checks and a separate supplementary-indicator track; development targets through 2022Q4, retrospective targets 2023Q1 to 2025Q4, partial 2026Q1 to 2026Q3 separate, first-release evaluation only at genuinely future issues after registration with dated inputs and outcomes. Simulated panels reproduce its calendars and missingness but do not supply labels to real data.

**Validation scheme:** paired calendar-block bootstrap test and economy resampling, 10 seeds (1701 to 1710), 10 fit repetitions per stochastic configuration, 4999 bootstrap repetitions, one-sided 95% bounds and Holm adjustment within prespecified families. Use the separate simulation test below for fitted nulls.

**Authority.** Standalone study bound to published `research-concept-faithfulness-gated-temporal-prototype-learning-r06.md` (SHA-256: `76002d80257d0d86958bf183c34763364e525a036da3acc305119be54fa57ee1`). Require the registered proposal filename and digest before execution. All models, forecasts, donor errors, attributions, country links, eligibility decisions and denominators must be generated within this study from primary public sources. Share only concepts and public measurement conventions across projects. No externally fitted weights, forecasts, residuals, forecast errors, rankings, cluster labels, attribution files, preselected cases or comparative findings enter the study. Earlier synthetic diagnostics are development evidence only.

## Which claim can each comparison answer?

- H1a: test whether discrete shapes survive nuisance and continuous alternatives [tests:E1] [tests:E2] [tests:E6]. Distortion alone is insufficient.
- H1b and H1c are co-primary. Test explanation selectivity before any rejection, then mismatch risk at equal coverage under known synthetic truth [tests:E1] [tests:E3] [tests:E6]. Do not substitute attractive clusters for either test.
- H1d: measure divergence in secondary labor indicators after freezing the headline matches [tests:E4] [tests:E6].
- H1e: compare one-quarter error first, then the complete path, with and without historical analogues [tests:E0] [tests:E5].
- H1f: examine ordering separately from its usefulness for rejection [tests:E1] [tests:E3] [tests:E6].
- H1g: compare two activation decisions for the same correction on the same dates [tests:E0] [tests:E5g] [tests:E6]. The outcome is observed unemployment, not a model's reaction to an edit.

**Reading order.** Establish support before fitting. Evaluate representations before inspecting secondary indicators. Freeze the analogy rule before scoring the correction. A failed forecast archive check stops prospective inference, not the independent simulation or historical assignment study. No forecast improvement can rescue a failed primary explanation test.

**Decision target.** For a common origin and lead let $y$ be the observed unemployment rate, $b$ the frozen baseline and $d$ the proposed adjustment. Use the same $d$ even when the policies disagree. With $n$ all evaluable origins, including fallbacks,

$$
G_i=\frac{1}{4}\sum_{h=1}^{4}
\left(|y_{ih}-b_{ih}|-|y_{ih}-b_{ih}-d_{ih}|\right),
\qquad
\Delta_{76}=\frac{1}{n}\sum_i(a_{7i}-a_{6i})G_i .
$$

Here $a_{ri}$ is the binary decision of rule $r$ for the whole path. Positive $\Delta_{76}$ favors F7. A declined proposal or an unseen class does not become a zero-error observation. The difference vanishes on identical decisions, not because the shared forecast was necessarily good.

## Shared partitions and leakage controls

**Geography.** Fit 28 leave-one-economy-out folds and four leave-one-group-out folds: Europe, Balkans, Pacific Alliance, other Latin America. Keep every held-out economy out of model selection, normalization fits, donor and control libraries, bootstrap label alignment and calibration. Inside training, rotate validation economies within groups. For a new economy, use only its own strictly earlier observations in a fixed seasonal preprocessing rule, never to fit shared parameters. Label this a history-available transfer task. A model requiring a trained country identifier does not qualify as a cold-start predictor. Do not test a simultaneous policy by applying a fractional quota to one country.

**Calendar.** Construct the split before generating windows. Exclude from fitting any history, outcome, statistic, donor, calibration example or fitted perturbation model that overlaps the reserved raw quarters. For the shock challenge remove 2020Q2 through 2021Q4 everywhere for the four-quarter test. For eight quarters remove 2020Q2 through 2022Q1 in a separate analysis called shock and recovery. For shock scoring use histories wholly inside the block. A shared pandemic is a single event. Report this stress test descriptively; do not treat the number of countries as independent shock replications. For forward prediction, no fitting on dates after the issue, even outside the shock block.

**Historical fitting sequence.** For rolling development predictions use expanding training through each previous release. Use mature out-of-sample paths through 2013 for the initial donor library, 2014 to 2018 for utility fitting and 2019 to 2022 for calibration. Keep each utility example’s entire history and four targets inside its period and require outcome publication before moving to the next stage. For eight quarters of history these last two periods permit at most nine and five quarterly starts respectively before release checks. With fewer usable issues report infeasibility. Exclude overlapping raw windows from the fitted side of every test boundary. Past models may consume earlier data, never a later fit. These are proposed upper calendar limits, not a guarantee of available cases. A shock-held-out analysis must remove those dates from every role and cannot borrow the calibration fit. No viable chronological partition means no fitted policy claim.

**Prospective.** Before the first target release, lock a timestamped country roster and a common decision time for each quarter; include only histories and versions public by that time. Save an immutable forecast and decision record. A nominal quarter or reconstructed forecast does not certify a first release. Score a separate retrospective replay, a partial-release inventory and an authentic prospective archive. Never concatenate the three to reach a minimum sample.

**Repetition and cost.** The new fit seeds are not independent countries. Average paired effects over seeds inside each sampling unit. Keep separate keyed streams for data generation, discovery, gating, alignment, audit and inference; record algorithm, master seed, fold and draw ID. Use master seeds 2711 for simulations, 3711 for interventions and 4711 for resampling. Do not recycle the earlier order pilot as a test. No adaptive hyperparameter campaign is proposed. Cost estimates below are planned workloads or caps, not measured wall times. Gate execution on a measured timing and memory probe. Cap the combined smoke at 18 local CPU minutes, one seed and one split, with no hypothesis verdict. Longer work requires separate placement and consent, including any remote run. No proof of concept may exceed five hours.

## Inference and reporting rules

**Target.** Use the masked one-dimensional convolutional encoder with training medoids, eight-quarter history and two-quarter interior blocks as the primary configuration. This choice tests the deep representation rather than selecting whichever test arm looks best. Historical replacements are primary; alternative mechanisms, other encoders and window lengths are sensitivities. The four-quarter shock test has its own fixed population. History length W and forecast length H must be indexed separately. A single year of target data does not define a single forecast issue.

**Resampling.** Use intact paired episodes and whole test paths. For real data use contiguous calendar blocks common to all economies, plus a separate economy-cluster bootstrap stratified by group. Use primary blocks of eight quarters for history-based tests, twelve for overlapping eight-quarter inputs plus four future labels. Check adjacent block lengths of four and sixteen quarters without choosing the most favorable. Recompute selection and matching inside each sample but keep held-out predictions and training choices frozen; the inference is conditional on the fitted pipelines. Assign duplicate economies distinct replicate IDs without permitting self-donation. Quote both bounds; use the less favorable for decisions. On synthetic data resample independent generator panels, not episodes sharing a process.

**Decision rules.** Estimate paired effects in original units. Use null-centered bootstrap tail probabilities with a plus-one correction and percentile one-sided bounds. For a positive contrast require the lower bound above zero and Holm-adjusted p below 0.05; reverse the inequalities for upper-bound tests. Use the larger p from the two real-data resampling schemes. For H1b use the pooled out-of-fold country contrasts over audit-eligible development histories. H1c uses the reserved labelled generator. The primary family is the two H1b contrasts and the three H1c comparisons; reserve all five slots, including untestable ones. Other families are separate: H1a, H1d, H1e, H1f and H1g. Secondary analyses cannot change the primary verdict.

**Support.** Proposed floor for a real confirmatory calendar comparison: eight nonoverlapping primary block equivalents, ten represented economies, and at least 95% of bootstrap draws with defined statistics. Recheck interval size and power with synthetic panels reproducing missingness. For synthetic resampling use whole independent panels instead of the calendar floor. These are conservative design choices, not guarantees. Below the floor report descriptive estimates and label the relevant test inconclusive. Do not discard unfavorable supported cases. A historical test can never certify a prospective claim.

**Verdict key for each matrix below.** Supported means all mandatory contrasts pass on adequate support. Partially supported means only a proper subset passes, with no overall claim. Not supported means adequate, powered evidence fails all mandatory directions or contradicts the central one. Inconclusive means insufficient support, precision or identifiable comparisons; report any estimable components separately. A failed superiority test is not equivalence.

**Visual record.** Before summary scores, show the earliest eligible case per group, a refusal where available and the first policy disagreement under a deterministic issue-country ordering. Save input data, masks, transformations, fitted states and example identifiers. Show the ground truth only where it exists. Record training and validation curves by epoch or iteration, total and separate loss terms, and mean plus or minus one standard deviation over seeds. For closed-form fits store objective, residuals and conditioning rather than inventing epochs.

## Experiment [exp:E0] | Which histories and issues are observable?

**Claim and priority.** Core prerequisite for all tests. In particular H1e and H1g require more than calendar completeness. Bind r06 [claims:1] [claims:2] [claims:3]. Estimated workload: two scans of the panel, one join to auxiliary break flags and one ledger audit per issue; allow two local minutes for smoke checks.

**Variables and procedure.** Vary historical length and release regime. Hold country identifiers, survey source and target units fixed. Build a new source ledger per the data specification below. Require provider provenance, file hashes and an independently reconstructed roster before forming windows. Use unemployment ages fifteen and above. Standardize quarter keys before taking the union of all quarterly survey breaks. The strict calendar screen excludes flags anywhere in the required history and target interval; allowing a break at the first record is a separate sensitivity. A complete target path is required only for forecast evaluation. Do not condition historical assignment eligibility on future outcomes.

Fit national quarter-of-year effects from two or more full earlier annual cycles in a continuous segment, using only past releases and centering the four seasonal means to sum to zero. If unavailable record the case, do not borrow test observations. Subtract the fixed profile. Retain mean and amplitude, normalize shape only above a development rule fixed at the first percentile of positive training amplitudes, and always flag exact flats. For masked reconstruction choose the visible set before normalization; use the same training-only numerical floor and supply an explicit mask.

**Split ledger.** Hold separate keys for historical transfer, chronological forecasting and live decisions. Do not intersect an H1b audit with the set of four-output corrections. For the first-release track take a snapshot at 12:00 UTC on the last business day of each calendar quarter. For each economy take the latest complete public quarter. Cohort only forecasts sharing both the snapshot and the same last observed quarter. Remove duplicate countries, never fill a cohort with later releases. At a revised-data replay use the analogous nominal date explicitly labelled retrospective.

**Ledger.** For each issue persist economy, group, last public quarter, UTC issue, release ID and time, survey segment, fit/checkpoint hash, preprocessing and tuning cutoffs, calibration cutoff, donor origins and final label release, eligibility, decisions and realized outcomes with timestamps. Require a callable predictor and exact preprocessing for the sensitivity arm. Recreate a stored, internally generated unmodified prediction to its stored precision before editing it. A CSV alone does not suffice. Freeze the decision log before joining outcomes.

**Success criterion:** zero conflicting keys, forward-dependent statistics, mixed-fit paths or post-issue releases in the admitted set. Inject a late donor, a revised input, an unknown vintage, a constant history and a break as rejection fixtures. Require each to produce its intended exclusion or retrospective-only status. Unsupported inputs must not be silently imputed.

**Performance and verdict.** Primary: count of invalid admissions. Secondary: exclusion shares by reason, window and group. Deterministic assertions replace a significance test for this accounting step. A failed assertion blocks that branch. Unknown provenance is inconclusive for live use, not a failed predictive hypothesis.

**Illustration and discussion.** Show an as-of timeline with the four outcome releases, one invalid donor and a break mask before plotting any errors. No learned loss or projection applies. The comparison is the strict ledger versus a calendar-only screen. This is a provenance audit, not a new forecasting method.

| Population | Raw | Complete | Break-free | Release-safe | Callable | Excluded reasons |
|:--|--:|--:|--:|--:|--:|:--|
| Historical assignments | | | | | | |
| Forecast origins | | | | | | |
| Mature donor paths | | | | | | |

## Experiment [exp:E1] | Synthetic falsification with known truth

**Claim and priority.** Core. H1a, H1b, H1c and H1f require separate positive and negative controls [claims:12]. Cost estimate: 999 whole-panel refits under each fitted null for the nominated primary configuration plus a separate size and power study. A smoke check uses one tiny panel per mechanism for two minutes at most and cannot set a threshold.

**Design.** Simulate raw histories before adjustment. Give each panel the real calendar, group sizes, missingness and survey flags. Independently vary levels, seasonal amplitude, disturbance strength and shock dates. Estimate nuisance distributions inside training only. Compare N0 autocorrelated noise, N1 continuous proportional recovery without classes, and N2 national seasonal paths with a shared shock. Include a discrete alternative with rapid and slow recovery, persistence and relapse, plus a continuum-template mixture. Record true decisive segments before assigning labels. For discrete cases the loss compares the query class with the class of its assigned training medoid, not the index of its cluster.

**Shift isolation.** Treat the previously explored order, geometry and warped heavy-tail cases as development only. Before new runs lock a distinct generator family with a delayed second shock and a common factor whose loading changes sign across a prespecified regime boundary. Preserve the four classes through an independently generated nuisance overlay. Check that the label still denotes the planted shape before adding noise. Never reveal family labels to the selector. Never drop a fit because a class lacks a medoid.

**Inference.** Repeat preprocessing, encoder training, prototype selection and scoring inside each fitted-null replicate. For an observed statistic in its favorable direction, count how often simulated values are at least as extreme, add one to that count and divide by the replicate count plus one. Use independent full panels for the shift evaluation. Reserve 200 independently generated panels per scenario for size and power calibration. For that calibration use an independent null reference library, not the test panel itself. Scale the library before evaluation if Monte Carlo resolution cannot support the declared family.

**Success criterion:** report the binomial interval around the simulated false-positive probability in each null. The upper one-sided 95% bound must not exceed 0.10 at nominal 0.05. Require a lower one-sided 95% power bound of at least 0.80 for the declared separated alternative. Otherwise treat downstream null rejection as uncalibrated or underpowered. This is a design tolerance, not proof of power for real data.

**Illustration and discussion.** Plot unadjusted and normalized examples, planted masks, nearest prototypes, localization overlap and class support by seed. Pair the competing selector with a budget-matched random block. Show loss curves for fitted encoders and confusion matrices only on discrete generators. Compare power, false-positive rates and refusal rates before interpreting transfer. Continuous controls have no mismatch labels.

| Mechanism | Panels | Spurious split rate | Power | Segment overlap | Missing classes | Coverage |
|:--|--:|--:|--:|--:|:--|--:|
| Continuous controls | | | | | | |
| Discrete and mixed alternatives | | | | | | |
| Reserved mechanism | | | | | | |

## Experiment [exp:E2] | Transferable shapes and deep representations

**Claim and priority.** Core H1a [claims:4] [claims:5] [claims:6]. Estimate ten starts for each stochastic encoder and outer fold per scale, with medoid solutions for K from two through six on each representation. Reuse one fit across all downstream ablations within its fold. Three-minute smoke cap for an identity fit and a masked forward-pass check. Full fitting cost depends on E1 and bootstrap replication.

**Protocol.** Use disjoint histories ending on a fixed calendar grid counted back from the training boundary; report sliding and onset-aligned sensitivity separately. Do not infer stability from a single bootstrap. Use 200 training-only stability refits with shared held-out queries. Compare the normalized identity, an echo state reservoir and a masked convolutional autoencoder. Use the same raw histories and split. Proposed reservoir: 32 states, spectral radius 0.8, fixed seeded recurrent weights, last state. Proposed encoder: two width-three convolutions with 16 channels, a four-coordinate bottleneck and a symmetric decoder. Reconstruct one masked point per four-quarter example or two adjacent points per eight-quarter example. Score only hidden values with squared loss in visible-scale coordinates. Fit with Adam, learning rate 0.001, batches of 32, maximum 80 epochs, patience 8 by validation loss. One short masked Transformer is an optional cost-matched challenger, not a prerequisite. Never feed the target class to the embedding.

**Synthetic reconstruction ablation (R0–R5).** This secondary E2 diagnostic asks whether scale stabilization and regularization improve reconstruction on unseen synthetic panels. It does not change the primary encoder, H1a, the geographic split or the E5 calendar. No model is selected on the evaluation panels. Hold the convolutional and Transformer architectures, W8 (two adjacent hidden positions) and W4 (one hidden position), and ten paired fit seeds 1701 through 1710 fixed. Run one independent initialization per cell. This gives 240 planned fits and at most 19,200 epochs, excluding the separately reported dropout sensitivity. Measure cost before launch; do not extrapolate the tiny pilot to a full study.

**Splits and pairing.** Use synthetic development panels only, with generator seed 2711, eight economies and 48 quarters per panel. For each of N0, N1, N2, discrete and hybrid, reserve separate replica IDs relative to 2147483648: 100–119 for fitting, 120–124 for validation and 125–144 for independent evaluation. Keep the shift family sealed. Apply the existing disjoint history grid, prior-only seasonal correction, missingness and break screen. Do not condition on labels, arm performance or mask difficulty. Preserve unsupported panels and report their reasons. Use the same histories, initial weights, training order and masks across variants within each architecture, width and seed. Isolate the dropout stream. Never warm-start from a prior fit.

**Interventions.** R0 keeps the original numerical floor of 0.000001, masked squared error and Adam. R1 changes only the floor. R2 changes only training loss to Huber with delta 1. R3 combines the R1 floor and R2 loss. R4 adds AdamW with decoupled weight decay 0.01 in place of Adam. R5 adds dropout with probability 0.1 on the four-coordinate representation before decoding, disabled for evaluation. A separate R5 sensitivity at 0.2 would require 40 extra fits; never choose the better rate after seeing evaluation data. All arms use learning rate 0.001, batch size 32, at most 80 epochs and patience eight. No adaptive search. R1 and R2 isolate single changes; compare R3 against both, R4 against R3 and R5 against R4 for conditional effects.

**Scale and stopping.** Within each width compute the fifth percentile of the centered visible L2 norm over all admissible training windows and every legal mask, using linear interpolation. Freeze the larger of that value and the original floor before validation. Use the arm's floor consistently for visible inputs and hidden targets. For a normalized output, restore the visible mean plus the prediction times the arm's visible scale. Divide the restored residual by the original R0 visible scale to compute the common normalized MSE. Never compare the native Huber and squared training objectives as if they shared units. Use the common MSE on one fixed validation mask per window (seed plus one) for stopping, with the first minimum among trained epochs retained. Record epoch zero separately, without selecting it, to preserve the R0 comparison.

**Evaluation and uncertainty.** Freeze all checkpoints first. Score all four W4 masks and seven W8 masks; include the visible mean as a no-fit reference. The primary endpoint is common normalized hidden MSE; also report MSE in the original seasonally corrected units, absolute error, the largest one-percent share of loss and the change from initialization. Average hidden positions, then masks within each window, windows within each panel and paired seeds within each panel. Do not treat masks, seeds or overlapping histories as independent replications. Weight the five families equally. Report the paired mean difference (variant minus R0) and a 95% interval from 4,999 paired whole-panel bootstrap draws within family, seed 4711. For the 20 planned variant-versus-R0 comparisons use two-sided paired sign tests on independent panel differences, excluding exact ties and reporting their count, with Holm correction at 0.05. If an arm lacks its paired panels or there is no nonzero difference, mark that contrast inconclusive. Report adjacent contrasts and the alternate dropout rate descriptively.

**Ablation decision.** Require a negative mean difference with its interval entirely below zero, a majority of non-tied panels favoring the variant, a Holm-adjusted p-value below 0.05 and no increase in mean original-unit MSE. Show both directions of failure, including a lower normalized error at higher original-unit cost. Summarize each architecture and width separately. This diagnostic cannot establish transfer, explanation fidelity or forecast improvement. Show learning curves, visible-scale distributions and the most influential windows before aggregates. Preserve every prior artifact and retain raw panel-by-mask scores and seed identities for later audit.

| Arm | Encoder | Width | Supported panels | Common MSE | Original-unit MSE | MAE | Tail share | Paired difference | Interval | Raw p | Holm p | Fit time |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Visible mean | | | | | | | | | | | | |
| R0 | | | | | | | | | | | | |
| R1 | | | | | | | | | | | | |
| R2 | | | | | | | | | | | | |
| R3 | | | | | | | | | | | | |
| R4 | | | | | | | | | | | | |
| R5 | | | | | | | | | | | | |

**Three views of the same reconstruction.** This secondary E2 analysis separates geometric error, sensitivity to the visible scale and the economic magnitude of a missed change. The question is whether the direction of each registered contrast survives a change of units or weighting. Keep W8 primary and W4 a sensitivity. Labels `v03` and `v04` in this E2 block denote the internal R0–R5 and three-view definitions carried verbatim above, not an external protocol. Freeze the R0–R5 (v03) arms, inputs, seeds, masks, validation rule, checkpoints and visible-mean control. Use the same hidden predictions for all three views. The R0–R5 normalized MSE remains the primary ablation endpoint. Its original-unit safeguard, 20 paired contrasts, uncertainty procedure and decision rule stay in force. Neither new diagnostic can rescue a failed contrast or select a dropout rate.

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

**Selection.** Keep the primary encoder fixed. Within the training partition pick K by the largest mean refit ARI on inner held-out histories, breaking ties by lower shape distortion then smaller K. Require each training cluster to contain at least five histories from two economies or mark the fit unsupported. Map queries to observed training medoids. For k-Shape and training-only UMAP with K-means, map each cluster to its nearest observed training representative under its own metric for the common distortion audit. Use projected coordinates for display, not for measuring the primary distortion. Use restricted DTW on raw ordered shapes only, with radius one quarter, as timing sensitivity. Fit the matched Colombian local biplot as interpretation, not as the target label. Use the same eligible test histories when comparing arms. Report Euclidean and correlation on unit shapes as equivalent rankings, not independent evidence.

**Metrics.** Define gain as one minus held-out normalized-shape distortion divided by one-medoid distortion; require a nonzero denominator. Also measure separation as mean silhouette in original shape space, boundary concentration as the share with relative margin below 0.10, and stability as refit ARI on identical queries. Compare these jointly with E1 and E6, not across overlapping windows as if independent.

**Success criterion:** all four favorable effects (more gain, separation and stability, less boundary mass) must exceed each fitted null under the prespecified H1a family. Require the Monte Carlo rule and Holm adjustment for the twelve contrasts. Undefined partitions or insufficient power are inconclusive. Otherwise report which conditions fail and retain continuous or pairwise descriptions instead of declaring economic types.

**Illustration and discussion.** Show the same examples before and after masking, reconstruction residuals, features at the bottleneck and medoid paths. Plot a training-fitted display with held-out points and nuisance colors. Include per-step training and validation curves. The test concerns transportable shape, not a claim that a neural encoder must rank first.

| Representation | Distortion gain | Silhouette | Boundary mass | Refit agreement | Support |
|:--|--:|--:|--:|--:|--:|
| Identity and classical comparators | | | | | |
| Reservoir and reconstruction | | | | | |

### D0–D5 | A secondary synthetic reconstruction study

**Question.** Can an encoder reconstruct quarterly changes more accurately without sacrificing level accuracy? A large error on rises can reflect larger shocks, different event types or which endpoint is hidden. Do not infer a preference against rises from an unpaired comparison. Test both directions symmetrically. This study probes a failure mode of E2. It does not replace H1a, the R0–R5 decisions or the E5 forecast experiment.

**Coordinates.** D0 is the R0 reference (from the three-view block above, labeled v04) for each encoder and width, not a model chosen from validation. Use its visible mean, numerical floor and scale \(b_V\) for every D arm. Let \(H\) be the hidden block, \(V\) its complement, \(u_j\) the raw unemployment rate in percent and \(\widehat s_j\) the seasonal component estimated from the prior context. Copy visible endpoints exactly. Restore each hidden endpoint in the same view before differencing:

$$
\widetilde u_j =
\begin{cases}
u_j & j\in V,\\
\widehat s_j+\mu_V+b_V\widehat z_j & j\in H.
\end{cases}
\qquad
E_H=\{j\in\{2,\ldots,W\}: \{j-1,j\}\cap H\ne\varnothing\}.
$$

Use only adjacent pairs inside the same eligible window. Retain a pair with both endpoints hidden, using both predictions from that mask. Never bridge a break, a gap or two windows. Hidden targets enter the loss, not the input statistics.

**Common units.** For each width and split let \(q_W\) be the v04 training-only 95th percentile of absolute raw changes in percentage points (pp), using linear interpolation and one copy per eligible transition before masking. Freeze it for every arm and seed. If it is zero, nonfinite or unavailable, declare the dynamic comparison unsupported. Use this scale on every transition, not as a filter or a higher weight for tail events:

$$
d_j=\frac{u_j-u_{j-1}}{q_W},\qquad
\widehat d_j=\frac{\widetilde u_j-\widetilde u_{j-1}}{q_W},\qquad
L_{\rm rec}=\frac{1}{|H|}\sum_{j\in H}
\left(\frac{\widetilde u_j-u_j}{b_V}\right)^2 .
$$

**Why not add a second squared residual?** With one hidden position \(h\) in W4, the error on every affected first difference is either \(e_h\) or \(-e_h\), where \(e_h=\widetilde u_h-u_h\). Averaging its square gives \(e_h^2\) again, before scaling. Changing the denominator reweights that residual but adds no new temporal relation. In W8, the interior of the hidden pair instead contributes \((e_{h+1}-e_h)^2\). To keep the question comparable, separate the size of a first difference from its sign at both widths.

### Dynamic loss and ablations

**Magnitude.** Smooth the absolute value near zero with \(\eta=0.01\) in dimensionless units. Use a Huber penalty on the difference of magnitudes. It limits the slope for large discrepancies but intentionally cannot distinguish a rise from an equal fall:

$$
g(a)=\sqrt{a^2+\eta^2}-\eta,\qquad
\rho(t)=
\begin{cases}
t^2/2 & |t|\leq 1,\\
|t|-1/2 & |t|>1.
\end{cases}
$$

$$
L_{\rm mag}=\frac{1}{|E_H|}\sum_{j\in E_H}
\rho\bigl(g(\widehat d_j)-g(d_j)\bigr).
$$

**Direction.** Set \(\operatorname{sgn}(0)=0\) and \([a]_+=\max(a,0)\). Use a squared hinge with a margin capped at one training-scale unit. A flat target has no direction penalty. The term penalizes a wrong sign or insufficient movement in the right direction. It is not a pure classifier. Once the margin is met, this term alone offers no reward for increasing the prediction further.

$$
m_j=\min(|d_j|,1),\qquad
L_{\rm dir}=\frac{1}{2|E_H|}\sum_{j\in E_H}
\bigl[m_j-\operatorname{sgn}(d_j)\widehat d_j\bigr]_+^2 .
$$

**Joint objective.** Average the following per-window loss over the batch. Fix the coefficients before fitting. Equal coefficients do not imply equal gradient strengths. Log each component, the combined loss and component gradient norms separately. Do not optimize the weights on validation.

$$
L=L_{\rm rec}+\lambda_m L_{\rm mag}+\lambda_d L_{\rm dir}.
$$

| Parameter | Magnitude weight | Direction weight | Training intervention | Matched comparator |
| --- | --- | --- | --- | --- |
| D0 | 0 | 0 | Original R0 | Reference |
| D1 | 1 | 0 | Magnitude of first differences | D0 |
| D2 | 0 | 1 | Directional margin | D0 |
| D3 | 1 | 1 | Both terms | D0 |
| D4 | 1 | 1 | D3 plus random sign reflection | D3 |
| D5 | 1 | 1 | D3 plus position balancing | D3 |

**D4, reflection.** Independently replace each training presentation with probability one half by its reflection about 10 percent. Reflect the full synthetic history and prior context together: \(u'_j=20-u_j\), \(\widehat s'_j=-\widehat s_j\), \(\mu'_V=20-\mu_V\). The scale and mask are unchanged; normalized inputs, normalized targets and signed changes reverse sign. This is an artificial symmetry control, not a new observation or an economic claim. Never clip, duplicate or reflect evaluation inputs for the ordinary score. Use a separate random stream keyed by fit seed, epoch and episode; keep the number of updates fixed. Loss symmetry is not proof of encoder equivariance.

**D5, position balance.** Each episode visits the legal contiguous mask starts in an independently shuffled cycle, without replacement, across epochs. Let \(B\) denote the number of starts and \(c_j\) the number covering position \(j\). Replace only the reconstruction term in D5 by

$$
L_{\rm pos}=\sum_{j\in H}\frac{B}{W c_j}
\left(\frac{\widetilde u_j-u_j}{b_V}\right)^2 .
$$

For W4, \(B=4\) and every count is one; only the finite-sample schedule differs. For W8, \(B=7\) and the counts are \(1,2,2,2,2,2,2,1\). A complete cycle gives every position mean coefficient \(1/W\), not identical raw exposure. Do not renormalize within each mask. Keep all mask starts and the original averaging over affected transitions in the dynamic terms. Record incomplete cycles and realized counts at early stopping. D5 is a joint schedule-and-weight intervention; do not attribute its effect to either component alone.

### Paired evaluation and decision

**Controls and cost.** Reuse E2's synthetic training, validation and reserved evaluation IDs, with the shift family sealed. Pair convolution and Transformer runs within W4 and W8 on seeds 1701–1710. Hold initialization, training order and mask draws fixed across arms except for the declared interventions. Use Adam at 0.001, batches of 32, at most 80 epochs and patience eight. Stop on the unchanged v04 fixed-mask geometric validation MSE, not the new training loss. Record epoch zero separately and restore the earliest best trained epoch. No warm starts. This is an ablation, not a hyperparameter search. Budget 240 fits and at most 19,200 epochs before any valid reuse. Measure the new workload separately before execution. Do not change or reuse the reserved panels for development.

**Endpoint.** Freeze all checkpoints and the analysis plan before opening evaluation data. The D-block endpoint is change MAE in pp over all eligible within-window transitions, not only jumps. Average absolute signed-change residuals over masks that hide at least one endpoint, then over transitions within each panel and over paired seeds. Average panels within family and families equally. Compare on common support, report missing panels and never score an absent transition as zero. Keep v04 geometric MSE, robust MSE, level MAE and level MSE; report direction agreement on nonzero changes and signed attenuation separately for rises and falls. Include the visible-mean control without fitting it.

**Asymmetry diagnostics.** Show the distribution of observed magnitudes and the largest absolute change before the tables, with the v04 tie rule. Stratify by earlier-only, later-only and both-hidden masks, and compare mask types on transitions where each compared type is possible. Both-hidden is structurally absent in W4. Display the v04 abrupt strata, synthetic onset and common-shock flags, and their complements; flags are reporting metadata only. For a nonzero change, define signed attenuation in pp by

$$
A_j=q_W\left(|d_j|-\operatorname{sgn}(d_j)\widehat d_j\right).
$$

Positive values mean insufficient movement in the observed direction, including reversals; negative values mean overshoot. Report direction agreement as well. A predicted zero is a mismatch for a nonzero target. For a true zero include the error in overall MAE but do not assign a direction. After freezing, mirror the same view for a diagnostic paired sign check. Subtract absolute change error on the negative member from that on the positive member, with the same magnitude and mask. Average within original rise and fall groups separately, then give those groups equal weight. Report both groups to expose cancellation. Reflections never increase the sample size. Do not use post-event strata for fitting, selection or a claim of causal effects.

**Decision rule.** For the five matched contrasts in the table at each width and encoder, define effects as candidate minus comparator. Use one family of 20 two-sided paired sign tests across independent synthetic panels, Holm correction at 0.05, exact ties excluded and counted. The sign test addresses the balance of wins, not the mean. Report the equal-family mean difference and a descriptive 95% percentile interval from 4,999 paired whole-panel bootstrap draws within family, seed 4711. Keep every seed and mask of each sampled panel together. These contrasts are separate from the unchanged v04 R-arm family. A result is favorable only if the change MAE interval is entirely negative, the non-tied majority favors the candidate, the adjusted test rejects, and neither geometric nor original-unit level MSE increases on average. Missing paired support, all ties or an interval spanning zero are inconclusive. Report an error trade-off separately from a favorable result. Other contrasts are descriptive. No inference about real unemployment, causal transmission or generalization to a new regime follows from this diagnostic.

| Contrast | Width | Encoder | Panels | Change MAE difference (pp) | Interval | Wins | Ties | Raw p | Holm p | Geometric MSE difference | Level MSE difference | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 vs D0 | | | | | | | | | | | | |
| D2 vs D0 | | | | | | | | | | | | |
| D3 vs D0 | | | | | | | | | | | | |
| D4 vs D3 | | | | | | | | | | | | |
| D5 vs D3 | | | | | | | | | | | | |

| Direction | Arm | Mask type | Magnitude stratum | Onset or shock | Panels | Transitions | Signed attenuation (pp) | Direction agreement | Paired sign gap (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rise | | | | | | | | | |
| Fall | | | | | | | | | |

## Experiment [exp:E3] | Explanation, refusal and the order ablation

**Claim and priority.** Core H1b and H1c; secondary H1f. Bind [claims:7] [claims:8] [claims:9] [claims:10] [claims:11] [claims:13] [claims:14] [claims:15] [claims:20] [claims:21] [claims:22] [claims:23] [claims:24] [claims:25]. Budget 64 valid draws per block and phase with at most 512 attempts, 200 refits per stability analysis and a four-minute smoke cap using a reduced, declared non-inferential fixture.

**Pairing.** Hold the representation, prototypes and queries constant. Use donor blocks from earlier training histories, matched on calendar season and segment length. Require an observed quarter on either side and nonoverlapping same-window controls. Reject breaks, flats and inadmissible paths. Use training standard deviations to scale boundary changes, raw displacement and normalized displacement. Propose a 0.25 standard-deviation caliper on each paired difference; audit residual imbalance. Exclude unsupported blocks before seeing flips. Repeat separately with conditional Gaussian process draws. Interpolation is descriptive only. Log independent discovery, decision, explanation alignment and audit streams. The placebo draws a random eligible segment with the same control policy and search budget.

**H1b.** On held-out real histories, evaluate every commonly auditable query before selection. Require the mean decisive-minus-control flip rate and its difference from placebo to have positive adjusted lower bounds. Check the coverage-weighted accepted and declined decomposition when both strata exist. Unavailable cases do not count as zero. Report excluded groups. Measure planted segment overlap only on E1.

**H1c.** Use the reserved discrete panels only. Compare B0 always assign, B1 random, B2 distance, B3 margin, B4 margin and stability, B5 resistance to random edits (one minus the random-block flip rate), B6 fidelity alone, B7 all three checks and its random-segment placebo. Use the minimum threshold-aligned component for each composite score so every threshold sits at 1. Set each nonnegative component threshold ($\tau_M,\tau_B$) to its development median with a positive floor of 0.05 and score it by ratio ($M_i/\tau_M$, $B_i/\tau_B$); shift the signed fidelity component by $1+(F_{i,\mathrm{gate}}-\tau_F)$ so sign and monotonicity are preserved without dividing by a possibly nonpositive $\tau_F$. Freeze the scale for distance and use descending negative distance. Evaluate B7 natively by the conjunction of the three thresholds; missing terms force refusal. Preserve all applicable reasons in (10). Resample training economies and calendar blocks for stability; align labels only on training histories. At raw quotas from 30% to 90% by ten points, round half up, rank on the common support and split exact ties fractionally. Require all seven points for the primary grid comparison. Keep native thresholds separate.

**Success criterion:** H1b needs both contrasts. H1c needs a positive lower bound on equal-weight mean risk gain of B7 against each of B4, B5 and the matched placebo. For each control subtract B7 risk from its risk and average the seven differences with equal weights. Use paired redraws with reselection and the common five-test family. Do not count B0 as a matched-quota winner. Report raw and supported counts even if comparison is inconclusive.

**Illustration and discussion.** Show the selected block, admissible control, changed trajectories, original-model assignments, explanation and rejection reasons before plotting risk against coverage. Display all seeds and missing-medoid classes; separate the diagnostic quota from actual use. No separate encoder training is implied.

| Contrast | Auditable | Use | Mismatch risk | Flip contrast | Mean gain | Failure reasons |
|:--|--:|--:|--:|--:|--:|:--|
| Preselection and placebo | | | | | | |
| Matched decision rules | | | | | | |

### E3 order specificity and geometry

**Secondary ablation.** H1f asks two separate questions. Run it in the identity-encoder setting on the eight-quarter scale first. For a two-quarter edit compare an ordered replacement with uniform sampling over its distinct admissible arrangements including the original. Use the same valid multisets and weights in the two laws. Require both orders, both boundaries and a valid disjoint control. Record rejection by cause before ordering. Independent confirmation draws cannot be reused to choose a segment.

The preselection quantity is the selected-minus-control flip contrast under ordered replacements minus its counterpart after reordering, before the gate. Measure it separately by mechanism. Check the geometric null with matched joint projections and all rival prototypes. Equal lengths or norms alone do not fix the projection onto a decision boundary. A tie is not automatically a flip.

**Comparisons.** Preserve the original B7 and recompute a distinct B7 matched to the ordered draws used by B11. B8 is the exact restricted radius only in the linear domain of r06. B9 is an internal segment competitor: train a surrogate of frozen training assignments, rank contiguous admissible masks by the drop in the original winner's surrogate score under replacement, then evaluate its top mask against matched controls on the original predictor. Track surrogate fidelity and actual model calls. B10 searches for the shortest admissible edit producing a verified change. A failed search is not infinite robustness. B11 adds the order criterion. Match B7 eligibility to finite order contrast and rank B11 by the smaller of that B7 score and threshold-normalized order excess. Use the same draw budget and a separate threshold equal to the larger of 0.05 and the development median excess. Count unmeasurable cases.

**Success criterion:** on pre-gate support require a positive lower bound for order selectivity. For the decision claim separately require positive gains of B11 against matched B7, B8, B9 and B10 on the five-arm intersection. Derive a common feasible grid from eligibility only, never from loss. Require at least three consecutive supported points, including 30% and 50%, and preserve the grid for every paired redraw. Also publish the separate matched B7 versus B11 grid, which does not require a successful B10 search. Neither population may replace the other. Apply Holm to pre-gate selectivity and the four primary order comparisons. Report two verdicts.

**Failure analysis.** At four quarters the strict two-quarter order comparison is structurally unavailable. Keep the one-quarter original B7 diagnostic there without presenting it as the order comparison. Repeat nonlinear versions descriptively, without importing the radius certificate. Show both edit orders, residual displacement and boundary projections, followed by native accepted versus rejected counts and matched-quota exchanges. Save surrogate convergence and the shared significance table.

| Diagnostic | Eligible | Ordered | Reordered | Excess | Native use | Swaps | Paired gain |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Pre-gate audit | | | | | | | |
| Matched pair | | | | | | | |
| Joint intersection | | | | | | | |

### Post-hoc audit of a frozen analogy

**Scope and provenance.** H1b and H1c remain co-primary. E2 reconstruction, including the D-series, is auxiliary evidence about representations. Do not rank checkpoints by the observed shock errors. Use W8 and the registered masked convolutional reference first, with the direct normalized shape as a geometric control. Retain the other E2 comparisons and W4 sensitivity. Treat shared R0 and D0 states as paired references, not independent fits. For each eligible fold record training countries, dates, preprocessing, checkpoint, medoid identities, distance, tie rule, generator and threshold versions. A checkpoint exposed to the outer test fold is ineligible for that fold. Synthetic checkpoints support a development demonstration, not a real-data verdict.

**What is frozen.** Let \(x_i\) be the seasonally adjusted history at issue \(i\), \(z\) its complete-window shape from r06 (2), \(f\) the fixed representation and \(p_k\) an observed training episode. Define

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

**Reporting decision.** Let \(B_i\) be the training-aligned stability in r06 (9). For an eligible episode with available evidence, B7 reports the assigned medoid only when

$$
A_i=\mathbf 1\{M_i\ge\tau_M\}\,
\mathbf 1\{B_i\ge\tau_B\}\,
\mathbf 1\{F_{i,\mathrm{gate}}\ge\tau_F\}=1 .
$$

Fit thresholds on development data as specified by E3 and then lock them. Missing evidence forces refusal with an explicit reason, not a numerical zero. Archive the runner-up, score margins, calendar support, selected and control blocks, attempts, valid draws and every reason for refusal. No audit outcome can change a decision. A fixed-encoder resampling of the bank measures conditional stability \(B_i^{\mathrm{cond}}\) only (matching r06 §4); label it separately. It cannot replace the registered full-refit stability analysis \(B_i\). If the necessary refits are unavailable, report that limitation rather than asserting full B7 validity.

**Falsification.** On real held-out episodes test H1b before rejection, including declined episodes on the common auditable support. Require positive adjusted lower bounds both for the audit contrast and its difference from the placebo contrast. A large flip rate under every edit does not meet this requirement. For H1c only the reserved discrete synthetic panels supply the truth:

$$
R_b(c)=\frac{\sum_i w_{ib}(c)\,\mathbf 1\{c_i\ne c_{p_{g_i}}\}}
{\sum_i w_{ib}(c)} .
$$

Here \(c_i\) is a generating class (matching r06 Eq. 13 and distinct from coverage \(c\) and future rate \(y_{ih}\)), not a cluster index. The weights implement E3's raw coverage quotas and fractional ties, not the native gate. Zero denominator means unavailable. Use the seven registered coverage points and the paired, equally weighted mean of \(R_b(c)-R_{B7}(c)\) for each of B4, B5 and the matched placebo. Keep the original five-test family, resampling and support conditions. No real-world mismatch label is inferred. Neither test can be replaced by agreement with a forecast.

| Assignment card | Training medoid | Runner-up | Margin | Stability type | Selected and control blocks | Gate contrast | Audit contrast | Decision and reasons |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Reported example | | | | | | | | |
| Declined example | | | | | | | | |
| Unsupported example | | | | | | | | |

## Experiment [exp:E4] | Similar headlines, different adjustments

**Claim and priority.** H1d [claims:16]. Core economic interpretation. Budget at most two donor searches per accepted query per bootstrap pass, reusing the frozen headline distances. Allocate one minute for the smoke join. No additional encoder fitting.

**Population.** Use leave-one-economy-out, not leave-one-group-out. On each accepted episode select a training economy from its group and one from another group. A country cannot donate to itself. Match the original normalized headline-shape distances to the query within 0.10 pooled training standard deviations and match end-of-window calendar quarter. Require nonoverlapping calendar histories with the query for the primary comparison. Use the eligible pair with smallest combined distance, then smallest imbalance, then an outcome-independent hash of the IDs.

Freeze these pairs before exposing secondary values. Do not substitute a new donor after discovering missing indicators. Show the unmatched queries and every stage of loss by group. If none of the remaining economies in a group can provide a compatible donor, that comparison is unavailable.

**Layers.** Use three fixed primary sets: youth and adult unemployment; basic, intermediate and advanced education unemployment; participation and employment. Duration is a fourth complementary layer. Verify common population definitions, education mapping, duration denominator, units, seasonal conventions, breaks and dates. Require all positions for all three episodes within each layer. A training variance of zero makes that coordinate undefined. Do not pool counts across layers. Use training-only standardization.

**Metrics and test.** Compute root mean squared standardized indicator differences over variables and quarters within each pair. The contrast is mean cross-group distance minus same-group distance for the same queries. Report per-layer paired bounds and Holm correction over the three primary layers. Rebuild matches and track donor reuse in every economy and calendar resample. Repeating a popular donor is not new evidence.

**Success criterion:** require a positive adjusted lower bound on each primary contrast at the prespecified scale. A subset of positive contrasts is partial support, not a full-panel difference. With no comparable triplets record the missing scope. Repeat with a tighter distance caliper and a balanced date distribution as sensitivities; neither rescues the primary comparison.

**Illustration and discussion.** Before aggregate estimates show the first complete triplet in each group, the three headline paths, the age and employment layers in original units, and a case excluded for missing data. Include the frozen distances and layer masks. No new regularizer, forecast or latent space is fitted here. Discuss associations and composition, not causal policy effects.

| Layer | Accepted queries | Complete triples | Donor reuse | Same group | Other group | Difference |
|:--|--:|--:|--:|--:|--:|--:|
| Age | | | | | | |
| Education | | | | | | |
| Participation and employment | | | | | | |
| Duration | | | | | | |

## Experiment [exp:E5] | Does the historical correction help?

**Claim and priority.** Secondary H1e [claims:17] [claims:18] [claims:19]. The proposed non-inferiority question concerns lead one. The supervised multihorizon comparison and source attribution [claims:38] [claims:39] are separate, prespecified diagnostics. H1b and H1c remain the primary scientific tests. No result here can validate a cluster explanation by itself. Allow two minutes for E5 smoke checks on a reduced synthetic fixture.

**Calendar rebuilt from public records.** Generate the country-by-origin grid from the independent roster and quarter arithmetic, not an existing forecast archive. For the retrospective exercise, take nominal quarterly origins 2022Q4 through 2024Q4, history from o-7 through o and the four subsequent targets. These nine overlapping origins support description only. For seasonal adjustment of the analogy use o-15 through o-8 as prior context. Keep geography, chronological replay and prospective forecasts separate. Retain all attempted keys; record every exclusion.

**Same issue and paired denominator.** Refit at each eligible origin using only complete training paths released by that cutoff, inside the permissible outer fold. Require the last training outcome to precede the first reserved input including warm-up. A direct model set may contain four scalar fits but all share one cutoff, vintage and training mask. Save all four forecasts before any target is joined. Never splice paths or use revised labels as issue-time inputs. Enforce the same support within each contrast. Report failures separately; no silent winner on an easier subset. Retain refusals as the unchanged forecast. First report all common origins, then a diagnostic on the same F5-adjusted subset across methods.

**Fixed candidate.** F0 is an internal pooled direct ridge fit of four changes from the common last observed unemployment rate on the headline track. Reconstruct each level by adding the observed base. No sharing of another model's residuals. Historical donor errors are observed minus predicted, from strictly earlier rolling forecasts of the same method, using the same feature definitions and tuning rule. Require complete published outcomes through the fourth lead before the recipient issue, disjoint raw donor and query intervals including prior context, and no intervening break. Never use fitted residuals, future releases or self-matches. A positive historical error must move an unshrunk correction upward.

Propose the five nearest eligible donors from other economies assigned to the same training medoid; retain at most one per source economy, require at least two distinct source economies, and break exact ties by earlier date then country code. Use inverse shape distances with a positive numerical floor, normalized once per issue. Use a single donor set and the same weights at all leads. Select each lead's shrinkage from zero, one quarter, one half and one in rolling development by mean absolute error, preferring smaller shrinkage on ties. Lock it before calibration. Report a zero adjustment distinctly. A refusal or missing donor set returns the unchanged vector.

**Comparisons.** F1 uses the mean mature historical error, F2 a seeded random donor set of matched size, F3 distances without gating, F4 adds margin and stability and F5 adds the original B7 faithfulness check. Preserve the chronology, eligibility rules and tuning budget. Compare F4 with F5 on equal effective use as a separate attribution check. A lead-specific donor pool is a sensitivity analysis only.

**Success criterion:** for paired absolute error at lead one require the one-sided 95% upper confidence bound on F5 minus F0 below 0.05 percentage points for non-inferiority, conditional on independent economic justification before testing. Also show 0.01, 0.02 and 0.03 without selecting a margin by outcome. Without justification report bounds only. Test superiority separately against zero and use Holm over the declared H1e family. An all-fallback outcome gives no incremental evidence.

**Trajectory audit.** Retain all common origins first and repeat every comparator on the same F5-adjusted subset second. Show each lead MAE, terminal error, path MAE, path RMSE, consecutive-change error, four-quarter average error, direction, non-flat correlation, timing and censoring. Calibrate each rule's bands on past errors; distinguish per-lead coverage from a simultaneous band using the maximum scaled absolute error over a complete path. Without sufficient calibration paths omit bands and say why.

**Illustration and discussion.** Show the prior window, the actual continuation, F0, F4, F5, donor periods, adjustments and a refusal on toy data and the panel. State whether level gains hide late harm. No new forecast training or embedding plot applies.

| Policy | All-origin MAE | Terminal MAE | Path MAE | Change error | Use | Nonzero | Fallback |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Frozen baseline | | | | | | | |
| Corrected policies | | | | | | | |

### Forecast ladder and information controls

**Execution tiers, locked before scores.** Tier A is essential: seasonal naive, direct pooled ridge, its local and coupled controls, Elastic Net, GP, shallow MLP, N-HiTS and TFT. Use the chosen hyperparameters at each origin, not a single fit trained on the whole calendar. Tier B checks multivariate iTransformer and the four-group explanation on its supported roster. Tier C consists of optional historical controls, the simple ensemble, grouping and country sensitivity analyses. Record skipped tiers, not surrogate results. The selected assignment continues to be judged on H1b and H1c even if the forecasting branch is unsupported.

**Targets and release protection.** Build the label for lead h as the future unemployment rate minus the common last observation. Give each training economy total weight one before normalizing across economies; all complete issue paths for that economy receive identical weight. Standardize on the inner training sample using these weights. For F0 center the response but retain percentage-point units. The regularization in (38) is relative to the weighted mean, not an unscaled sum over countries. Balance stochastic batches by economy using a seeded sampler; do not combine sampling weights and loss weights twice. For local models fit within economy; when a method cannot honor weights report its unweighted version as a sensitivity. For an expanding fit at time t, every response and release must have been observed by t and satisfy the split embargo. Never backfill explanatory variables from later vintages.

**Role of the Colombian benchmark.** Reuse methods, not numerical performance or fitted objects. The monthly study compares time-series and sliding-window validation and supervised versus unsupervised relevance. Its figures and tables use three and twelve months, not a quarterly four-output protocol. Adapt its GP, regularized linear models, MLP and local biplot independently. Any replication of the original monthly analysis would be a separate project, not the international holdout. Do not claim direct comparability of monthly and quarterly scores.

**Track U, headline only.** Use the same last eight consecutive observations and deterministic quarter encoding across supervised learners. Seasonal naive repeats the most recent corresponding quarter. Keep last value and local seasonal ARIMA as context; the latter may use the longer permitted univariate prefix and is not a controlled W8 architecture comparison. Compare direct ridge, Elastic Net, GP with an anisotropic RBF kernel plus observation noise, a shallow MLP, N-HiTS and a compact Temporal Fusion Transformer (TFT). Run a separate history-only version of every model including F0, with calendar terms removed. Compare N-HiTS in this block. Do not label a difference from calendar-enabled F0 as the isolated network effect. Every core neural forecaster must produce all four outputs from one issue. Mark a model needing other inputs as not comparable. Keep convolutional and Transformer episode encoders distinct from the supervised forecasters.

**Track X, labour indicators.** On an independent common complete-case roster add the same trailing age, education and participation/employment series. An extended four-group analysis adds long-term unemployment only where definitions match. Refit U on that restricted roster to measure selection separately from the information gain. Use ridge, GP, MLP, TFT and iTransformer. No future measured unemployment or covariate values, country identifiers in transport, hidden test preprocessing or borrowing a later release. Known future features are calendar only. In iTransformer a token is one variable's W8 history within one economy, not another economy. Do not infer an international edge from an attention weight. Keep all auxiliary series outside the unsupervised assignment and the E4 pair selection.

**Pruning and alternatives.** Consolidate Lasso into the Elastic Net mixing grid and ordinary ARIMA into the nonseasonal restriction. Keep RF and SVR as optional historical checks, not new primary tests; a direct forest may check nonlinear robustness at equal data support. Avoid a long-patch architecture as the default on eight quarters. Require at least two distinct patches in any separately justified patch sensitivity. Treat each scalar direct set as one method, with a common tuning budget across leads. Report weights, effective history, missing rows and wall time separately, not a pooled leaderboard across unequal inputs. Run the fixed grids only; no automated architecture search.

**Isolate the horizon strategy.** On identical complete rows compare a one-step ridge iterated four times with deterministic calendar updates and its own predicted rates, four direct regressions, and the structured direct estimator (38). Check the uncoupled matrix solution against four scalar fits to numerical tolerance. Do not describe their equality as a positive finding. Compare independent single-output MLPs to one shared trunk with four direct outputs, reporting total parameters and compute for the four-network set. Include N-HiTS and TFT with direct heads, not four recursive predictions. As a secondary target encoding, predict adjacent increments and cumulatively restore the path. Change only that encoding within model. Never feed realized intermediate targets. A mean-of-paths ensemble with equal nonnegative weights on ridge, GP and N-HiTS is a fixed sensitivity on their shared rate-only inputs, not a model chosen after test scoring.

**Fitting controls.** For Colombia, present the held-out prediction, the domestic rolling fit and the eligible pooled fit on identical issues as different estimands. Local adaptation is not zero-shot transfer. Define a frozen comparison of horizon strategies within each model, and report instability across origins as well as the mean. If the best horizon-specific candidate changes across training folds, show the switches without reselecting on the test. Use expanding chronological inner splits and a fixed-length training sensitivity of 40 quarters when supported. Purge raw overlap including warm-up and the four outcomes. Compute scaling, seasonal transformations, K, kernels, neighbour sets and all tuning choices from each inner training partition. Apply country-balanced mean four-lead MAE for validation and break ties in favor of smaller models. Use one common outer roster per task and exactly the same horizons. Refit F0 only under its predefined rule. Do not recompute medoids from the evaluation pairs. If fewer than three supported inner origins remain, mark tuning unsupported.

| Parameter | Prespecified candidates or rule |
| --- | --- |
| Ridge and coupling | Ridge penalties 0.001, 0.01, 0.1, 1. For (38) freeze the selected penalty and compare coupling 0, 0.01, 0.1, 1. Select on inner folds only. |
| Elastic Net | Mixing 0.5 or 1; penalty 0.01 or 0.1. |
| GP | One direct Gaussian process per lead; standardized input, per-coordinate length scales, separate noise term. Four starts from length scales 0.5, 1, 2 and 4 with common bounds 0.01 to 100. |
| Seasonal ARIMA | Local, period 4; compare (1,0,0), (0,1,1) with and without one seasonal AR term, no automatic order search. |
| Neural controls | Two widths 16 or 32 by dropout 0 or 0.1. One hidden layer for the MLP. MIMO and separate-MLP controls report the full parameter count. |
| N-HiTS | Three small stacks, one block each, pooling and interpolation factors 4, 2 and 1, linear interpolation. |
| TFT | One recurrent layer, gated variable selection, two attention heads, no unobserved future inputs. |
| iTransformer | Two layers, two heads, one token per variable, no tokens for unrelated economies. |
| Optimization | Four fixed configurations per tunable family and fold, no adaptive search. Neural fits: Adam, 0.001, batch 32, maximum 80 epochs, patience 8, common squared change loss, earliest minimum validation MAE. Use the same 10 stochastic seeds. Deterministic fits are not repeated as evidence. |

**Precision and cost.** For each contrast use a mean over paired complete paths within each economy and equal weight over supported economies; also publish a raw-origin audit. Report MAE and RMSE at each lead, pooled path MAE, terminal MAE, adjacent-change error, signed bias and direction agreement on nonzero changes, with coverage and missingness. Derive paired gains vs seasonal naive and F0. Use family-balanced synthetic diagnostics and country-balanced calendar comparisons; report separate micro summaries. Report empirical 80% and 95% path coverage and width only when calibration support exists. Use the past calibration quantile of the maximum absolute four-lead residual per path for a simultaneous band. Fit each policy's calibration separately. No nominal-coverage claim under arbitrary shifts. Forecast architecture comparisons are descriptive until an adequate unseen calendar exists. Give paired country and synchronized block intervals when supported, no independent-window tests. For each neural architecture allow at most four configurations times ten seeds per inner fold and split, plus final refits. Count four optimizations per separate-head set. Measure one fold and one epoch per contender before placement; no previous encoder timing measures this cost.

| Model and input track | Common origins | MAE h1 | MAE h2 | MAE h3 | MAE h4 | Path MAE | Change error | Bias | Time and memory |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Seasonal naive and local ARIMA | | | | | | | | | |
| Independent direct ridge and coupling | | | | | | | | | |
| Elastic Net and GP | | | | | | | | | |
| Shallow and shared MLP | | | | | | | | | |
| N-HiTS | | | | | | | | | |
| TFT | | | | | | | | | |
| iTransformer | | | | | | | | | |
| Equal-weight sensitivity | | | | | | | | | |

### Which economy adds predictive information?

**Do not collapse three networks into one.** In the first network, count the frequency and mass of accepted cross-country analogies; separately report refusal. In the second, decompose the actual signed F5 adjustment by source country and horizon with (39). Report both exposure and the paired deletion loss, holding the issued weights fixed. Repeat with the source excluded and donors reselected and renormalized under the same minimum support and fallback. These answer different questions. Preserve the same recipient origins even on fallback. Report a missing edge when there is no exposure, not a zero. For the shape layer distinguish a raw selection frequency from an opportunity-normalized fraction: count recipient issues selecting a source, divide by issues at which that source has an eligible candidate before ranking, and show both counts. Never divide by all dates when the source has no observable history. Never infer causal transmission from these graphs.

**Foreign information versus shared fitting.** In a third network, compare the same global ridge trained on domestic inputs only with a version adding two lagged foreign signals: the leave-recipient-out median quarterly change and the lagged mean change of the five nearest supported economies by training-only shape distance. Use distinct economies and published inputs available at the issue, recompute at each origin, and never impute from the target's future. Keep the common factor in the control when testing the neighbour term. For each time-aligned historical row, compare the recipient and each other eligible economy using the Euclidean distance of their complete W8 centered unit-norm histories ending one quarter before the issue. Use data already released, a training-only bank, at least five available economies and a deterministic country-code tie break. Both foreign features use the last published quarterly change ending at that same lag. Never use held-out contributors. Match a random neighbour placebo by geographic composition, season and data coverage. Run a separate country training exclusion at fixed domestic inputs to diagnose pooling, not input value.

**Directed diagnostic.** For a candidate source remove it from the neighbour feature, rebuild the admissible set and refit that model from scratch at the same cutoff and budget. Keep the common factor fixed in both arms: this measures incremental neighbour information conditional on the global signal. Report MAE without minus MAE with that source for each lead. Never report an edge from training attention or simple contemporaneous correlation. Compare with size-matched random removals, leave-group-out, time-block exclusion and filtering of common shocks. Refit only sources selected by training support, never by evaluation errors. Exclude the source from neighbour construction on both training and evaluation rows, not from the recipient labels. A separate leave-source-out pooling test removes its training rows and labels and refits all preprocessing. Never use the removed economy to define the new scaling, clustering, donor search or tuning for that pooling test. Count candidate replacements and force identical supported rows in each pair. Budget up to 27 extra receiver-specific fits per origin per exclusion scheme after screening. No territorial, policy or causal interpretation.

**Support and reporting.** Keep all eligible origins and give availability, sign stability over issue blocks, coverage, residual contribution in pp and gain in pp separately. Label the short retrospective graph descriptive. Report claim-level uncertainty only after the calendar floor in the shared protocol and a preregistered edge family are met; use paired resampling of countries and synchronized time blocks, retain the less favorable result, and use two-sided paired tests with Benjamini–Yekutieli correction at 0.05 across the prespecified directed pairs and leads for each diagnostic, preserving unavailable slots. With fewer than eight nonoverlapping 12-quarter blocks per recipient, show counts and effects only; a country-specific edge does not create an economy sample. Sparse or unstable links remain unresolved. As a robustness check, estimate the first principal component of the training-only, standardized lagged foreign changes without the recipient. Freeze its loadings and sign, and compare it with the median factor on the same complete dates. Report missing factor support instead of substituting a revised future value.

| Receiver | Source | Lead | Eligible origins | Exposures | Donor weight | Signed contribution | Fixed deletion gain | Reselection gain | Neighbour refit gain | Uncertainty |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Each supported directed pair | | | | | | | | | | |

## Experiment [exp:E5g] | Does agreement change the right decisions?

**Claim and priority.** H1g is a secondary ablation conditional on E0. Use [claims:26] [claims:27] [claims:28] [claims:29] [claims:30] [claims:31] [claims:32] [claims:33] [claims:34] [claims:35]. The comparator is a choice rule, not a new national predictor. Allow three minutes for a smoke test of feature calculation and policy arithmetic with synthetic inputs. Full cost per eligible case is up to five two-quarter positions times 64 valid edits per branch plus reference maps and controls. Cache an identical history-version pair once. Account separately for discarded draws.

**Blind construction.** Preserve eligibility from B7 and compute the same nonzero four-lead adjustment for both arms before any policy acts. B11 is not a prerequisite. Keep at least three aligned historical positions per map. Use one common admissibility mask across arms, references and leads, aligned to the last observed quarter. Require nonconstant midrank vectors and an available response to the original input before ranking. The four-quarter interior window cannot provide three positions for the proposed one- or two-quarter edits; treat this arm as a support diagnostic, not primary H1g.

For each eight-quarter query estimate a map of assignment flips and four maps of absolute forecast changes before correction. Edit the same underlying rate positions and recompute derived inputs, not future values. Use independent valid draws from the same conditional law across tasks, separate from discovery, gate and audit. Retain the original survey and recency masks. Repeat with shared draws to test mechanical agreement. Do not use an unavailable nonlinear geometric certificate.

**Reference contrast.** Select five distinct earlier training episodes matched on window size, quarter of year, positions, edit mechanism and forecaster version, then nearest in historical amplitude, without intersecting the query history or using its future. Use all five for all leads. Recompute their sensitivity maps for the frozen version if necessary. If there are fewer than five, mark the contrast unavailable. A decoy is another observation, not known evidence of an incorrect economic match.

For each lead subtract mean matched-decoy rank agreement from same-episode rank agreement. Multiply these four excess agreements by the centered shares of the absolute adjustments and sum. This is T in r06. A uniform nonzero adjustment magnitude yields zero alignment. A zero total adjustment is a fallback. Reverse the signs in a constructed example: alignment must stay fixed even though path utility can reverse. Enumerate all 24 label orders to check the permutation moments algebraically, not as an exchangeability test.

Let $\Gamma_{ih}$ be this excess agreement. With positive total absolute adjustment and complete common support,

$$
T_i=\sum_{h=1}^{4}
\left(\frac{|d_{ih}|}{\sum_{\ell=1}^{4}|d_{i\ell}|}-\frac14\right)\Gamma_{ih}.
$$

**Diagnostic head.** Fit a four-output linear probe to each frozen representation with an unpenalized intercept and ridge penalty selected in development. Compare with a level-only reference and versions with level and historical intensity added. Neither the probe nor its explanations select medoids, representations, donors or thresholds. The principal lead-response model is the independent F0 ridge from E5. Repeat the post-hoc analysis for GP, N-HiTS and TFT on their own out-of-fold fits as a robustness check. Never transplant a prediction, sensitivity, donor error or calibration from one forecaster to another.

**Illustration first.** Display the same synthetic and real histories, all five maps on common positions, the decoys, the proposed signed path, both decisions, actual outcomes and past-only bands when defined. Archive refusals, the first swap and a no-op. Save probe losses, calibration curves and actual projected adjustments.

### E5g decisions, falsification and endpoint

**Training.** Once all outcomes mature, define gain per lead as baseline absolute error less corrected absolute error. The gain per origin is the mean of its four gains. Train on every eligible development proposal, even proposals the final policy declines. The maximum absolute path gain is the mean absolute proposed adjustment. Check the signed piecewise identity in r06 before fitting. Outcomes never enter a live score.

Use the paired utility regressions in Eq. (33): scale each linear predictor by the mean absolute adjustment. F6 includes the baseline vector, signed adjustments, scale, historical level and intensity, margin, stability, gate faithfulness and weighted donor dispersion. F7 adds only T. Train with the same squared-loss budget and ridge grid of 0.001, 0.01, 0.1 and 1. Select by blocked inner validation, with stronger penalty on ties. Fit separate nondecreasing calibrators on later matured data and clip scores to the feasible gain range. Require at least 100 eligible fitting proposals and 50 calibration proposals pooled over at least four distinct calibration issues. With less support keep a descriptive feasibility record. Note that the real W8+H4 calendar yields at most 9 quarterly starts in 2014–2018 and 5 in 2019–2022 (which overlap the 2020Q2–2022Q1 pandemic block), so real-panel E5g will typically fall below these floors and remain descriptive unless synthetic support is used separately.

**One decision per path.** Native activation requires a positive score. The matched diagnostic selects the top half of the eligible roster at each actual decision time, rounding down with the same seeded tie order. This rate is a design recommendation: it maximizes the possible number of exchanges at a fixed cohort size, not the expected gain. A quarter and three quarters are secondary. Do not tune on test outcomes. Log forced nonpositive actions. Never split a path between two decisions.

Keep every common origin and both fallbacks in the primary mean. If any required target is missing, withhold the entire affected issue from the paired endpoint; do not rerank. For the proposed half quota, require at least four eligible economies per informative date and apply the common calendar minimum to those dates. Keep smaller dates in descriptive accounting. Do not select dates by realized gains or swaps. No exchanges means zero realized difference and inconclusive incremental evidence, not equivalence.

**Success criterion:** a positive adjusted lower bound for F6 path MAE minus F7 path MAE on the prespecified population. Verify Eq. (35) by comparing direct paired losses with the sum of signed gains on switched decisions over all origins. Rebuild the quota within replicated cohorts; fixed issued decisions are a separate sensitivity. Report lead-one and terminal harm as well as gains. Prioritize gains that do not increase either paired endpoint; flag any adverse point estimate and withhold a safety claim. Do not claim safety from a positive average.

**Specificity.** For attribution require the aligned rule to pass paired contrasts against matched alternative episodes and independently permuted lead maps, with labels of outcomes and proposed changes fixed. Repeat the full fitting pipeline for each control. Add each map alone, average agreement, raw agreement, shared maps, a squared-error boosted-tree utility comparator (depth two or three, 50 or 100 trees) and a learner given both maps and the same bank. Match budgets. Apply Holm over four paired comparisons: F7 against F6, nonlinear utility, wrong episode and wrong lead. Also report the joint learner and ablations descriptively. Interpret failure against false pairings as no specificity and failure against a strong utility control as no incremental case for deployment. T is a deterministic summary, not new information beyond all its inputs.

| Policy | Eligible | Native use | Quota use | Swaps | Path gain | Late harm | Unavailable |
|:--|--:|--:|--:|--:|--:|--:|:--|
| Utility only | | | | | | | |
| Aligned and controls | | | | | | | |

### Two post-hoc comparisons, two different units

**Design boundary.** This is a diagnostic extension of E5g, conditional on its existing access, eligibility and chronology requirements. Keep E3 independent. First show episode-level time maps; then show labour-group profiles on a separately disclosed complete-case subset. The first comparison asks which dates influence each model. The second asks which economic characteristics distinguish the assigned groups and contribute to the forecast. They do not estimate the same quantity. Do not combine them into one index, add a feature to F7 or use them to choose the representation.

**Time comparison.** On information available by the common issue date, use the same W8 origin, common two-quarter block positions and unemployment-rate edits in the two frozen pipelines. With an observed flank on both sides there are at most five positions. For each lead \(h=1,\ldots,4\), let \(b_h(X_i)\) be the study’s frozen F0 forecast in rate units, recovered from its predicted change and the observed origin level. Use the r06 (27) alignment streams, independent of discovery, gate and audit and independent across branches conditional on the same replacement law:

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

Report all four raw and excess agreements. A high raw correlation may reflect generic recency. In a linear forecaster the response can reduce to fixed coefficients times edit magnitudes. Test against a static coefficient-only map, matched raw displacement and a magnitude-only map before assigning any episode-specific meaning. Include a lead-matched nonlinear sensitivity with frozen GP and TFT on identical input tracks. If alignment does not exceed matched references, report no evidence of specificity. If fewer than three positions survive, a required map is constant, a reference is missing or the forecaster cannot be called on edited inputs, mark the contrast unavailable. Do not substitute archived point forecasts, grouped Shapley values, a classifier of medoid labels or a linear probe of the same embedding. W4 cannot support this alignment under the registered interior rule. E3 and its valid single-position contrasts can still be reported.

**Utility remains separate.** Retain the existing lead-sensitive statistic \(T_i\) and the unchanged F6 versus F7 comparison at matched use. A uniform absolute adjustment profile gives \(T_i=0\) even if every raw correlation is high. If there is no eligible proposed adjustment, retain the baseline under the original fallback rule. The diagnostic does not authorize interventions in a forecast. Neither a correlation nor a shared attribution proves a causal labour-market mechanism.

| Issue and support | Selected block | Assignment response | Forecast response (pp) | Same-episode rank agreement | Matched reference | Excess agreement | Unavailable reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lead one | | | | | | | |
| Lead two | | | | | | | |
| Lead three | | | | | | | |
| Lead four | | | | | | | |

### Labour-group comparison inspired by the Colombian study

**Common support.** This is an adaptation of the two-list comparison, not a replication of the Colombian variable ranking. Use four predeclared groups measured from the same public sources as the multivariate predictors: unemployment rates at ages 15–24 and 25 or older; unemployment rates by education; participation with employment; and the share unemployed for twelve months or more among unemployed people. This last group is complementary; its absence must not shrink the original E3, E4 or E5g samples. Do not substitute education shares for education-specific rates. Map units, age boundaries, denominators, reference dates and source releases before comparing. Require a complete common roster for all four groups and leads, and record every exclusion. Never replace missing indicator values with zero importance.

**Unsupervised profile.** Work within one frozen assignment and forecast version at a time. Form the descriptive cohort from B7-eligible, accepted W8 histories on the common E5g calendar, before F6 or F7 activation. Report the original cohort size, B7 coverage and complete-case support. This is conditional on acceptance, not a population estimate. Start a new version if the assignment, forecasting model, preprocessing or release vintage changes. For each group \(j\) let \(v_{ia}\) be the training-standardized value at indicator and lag coordinate \(a\in J_j\) on that roster. Give each economy equal total weight and its origins equal weight within economy. With weights \(w_i\) summing to one, cluster weight \(W_k\), cluster mean \(\bar v_{ka}\) and cohort mean \(\bar v_a\), define

$$
L^U_j=\frac{1}{|J_j|}\sum_{a\in J_j}
\frac{\sum_k W_k(\bar v_{ka}-\bar v_a)^2}
{\sum_i w_i(v_{ia}-\bar v_a)^2},\qquad
W_k=\sum_{i:g_i=k}w_i .
$$

Use weighted means throughout. Report cluster support and composition. Require at least two represented clusters with at least two distinct economies in each represented cluster, positive training scales and positive cohort variance for every declared coordinate. Otherwise mark the comparison unavailable. This between-cluster share is descriptive: the indicators did not enter the headline assignment. It is neither a model-input attribution nor proof that a demographic variable caused the assignment. A training-fitted local biplot may illustrate the profile but cannot validate it.

**Supervised profile.** This separate diagnostic is not the F0 lead-response test. For each extended X fit, use GP with per-variable length scales first, then the frozen MLP, TFT and iTransformer on the same roster. Show native GP length scales and training-fitted UL-Biplot relevance as complementary views; neither equals a perturbation effect. Do not rank a covariate for a model that never received it. A response is the forecast level in percentage points before any analogue correction. An attention score is not an explanation test.

**Four-group attribution.** Define a separate conditional game within this study. Keep the headline and calendar as context. For every proper subset of the four groups, average the frozen model's forecasts over the 20 nearest complete training histories matching that context and the observed groups in the subset (excluding the query economy in leave-one-economy-out folds to stay consistent with E4 and E5). Use training-standardized distances averaged within group, equal weights across included groups and context, exact quarter of year, earlier nonoverlapping paths and deterministic distance ties. Do not form impossible hybrid employment and participation rates. Require at least 20 candidates, and withhold a view when its 20th-neighbour distance exceeds the training-only 95th percentile of leave-one-out distances under the same rule. This approximates a conditional expectation, not a structural intervention. Use the actual prediction for the full coalition. With $\mathcal G$ the set of four groups, coalition output $v_{ih}(S)$ and four-lead index $h$, compute

$$
\phi_{ijh}=\sum_{S\subseteq\mathcal G\setminus\{j\}}
\frac{|S|!(3-|S|)!}{4!}
\left[v_{ih}(S\cup\{j\})-v_{ih}(S)\right].
$$

Enumerate all 16 coalitions. Verify the sum across groups against the forecast minus the context-only reference at each issue and lead within an absolute tolerance of one millionth of a percentage point. Keep signed contributions for individual interpretation. Compare a permuted group ranking only as a descriptive reference. This identity concerns the chosen game, not true feature causality. If any required coalition lacks support, mark the corresponding profile unavailable. Compute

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

**Execution boundary.** Reuse the E3 and E5g budgets. Store each forecast, group contribution and temporal edit response inside the project, keyed by issue, cutoff, checkpoint and vintage. For the four-group game, cache predictions of complete reference windows; each proper coalition requires a neighbourhood query, not another model fit. Record counts, latency, coverage and failed matches. A constant group, a missing coalition or a failed reconstruction cannot be coded as zero relevance. The four-group profile is independent of the univariate timing comparison: it cannot supply missing temporal information. No diagnostic may change the B7 decision, the F6/F7 proposal or the testing families. Keep all descriptive displays separate from the main hypothesis tests.

## Experiment [exp:E6] | Transport, negative controls and transfer limits

**Claim and priority.** Core stress tests for H1a to H1d and H1f. Separate temporal and geographic sensitivity for H1e and H1g. Check accounting consistency only [claims:36] [claims:37]. Cost estimate: reuse geographic folds, add the two raw-block exclusions and one reserved synthetic family. Allow one minute for deterministic transfer fixtures. Do not launch territorial fitting.

**Protocol.** Hold out countries and groups in separate exercises. Withhold one shared shock block across all economies; do not count the pandemic as independent events. Repeat preprocessing, representation fitting, tuning, matching and calibration inside each allowed fold. Never pool coordinates of independently fitted embeddings. Compare width, support and raw nuisance balance before interpreting performance. For H1d use only folds retaining a same-group donor. A country-only holdout tests geographic transport of assignment, not a policy quota.

Use the synchronized temporal cohort as the primary policy comparison, distinct from geography. If a geographic policy sensitivity is viable, hold out several economies jointly with a predictor that supports unseen IDs and require a common release timestamp. Otherwise state that there is no geographic policy estimate. Monitor genuine prospective releases separately. Keep all previous exploration out of the confirmation set.

**Counters to spurious agreement.** Use the true pairing, a temporally matched different episode, and same-episode lead permutations. Keep edit size, historical position, admissibility and assignment score distributions visible. Check dependence on shared encoders and shared random draws. Replace the lead-specific map by a common map as a further control. Report the supported and unavailable populations per economy and monitoring period.

**Transfer boundary.** On constructed compatible rate triples with positive participation, add a signed unemployment-only correction while holding employment and participation fixed. Verify that the accounting residual changes by that adjustment. Then apply one fixed reconciliation operator to both alternatives. Compare the actual unemployment coordinates after that step; if identical, require fallback. No observed target-period labor rate may enter reconciliation. Do not infer territorial performance from this identity.

**Success criterion:** preserve each parent test's direction, support and multiplicity rules in its declared holdout. For each of the twelve H1a tests, use the larger one-sided Monte Carlo p-value for pooled country transfer and group transfer before Holm correction. Require directional consistency on the separate shock stress test, without interpreting one event as repeated shock evidence. Report individual folds even when pooled tests pass. Name the folds preventing transfer. For the deterministic identity require agreement to absolute tolerance 0.00000001 pp. An unsupported fold is inconclusive; a sign reversal limits the claim to settings where it was tested. Never use a transport check to rescue a failed co-primary endpoint.

**Illustration and discussion.** Show a held-out example per region, the plateau or refusal outside support, and before/after triples for the accounting fixture. Reuse training curves and the complete path panels. Report geographic and calendar sensitivity, failure mechanisms and the limits of transfer before any pooled summary.

| Holdout | Matched support | Effect | Lower bound | Upper bound | Refusals | Interpretation |
|:--|--:|--:|--:|--:|--:|:--|
| Economy and group | | | | | | |
| Shock and recovery | | | | | | |
| Prospective releases | | | | | | |

## Reporting contract and order of execution

**Before fitting.** Sign the split and input manifest, data permissions, feature and control definitions, tie policy, random streams, activity calendar and compute plan. The design does not authorize those actions. Fix a forecast issue identifier that includes the vintage and fit hash, not just a date. H1b uses pre-decision measurements; H1c requires labelled simulation truth. An attractive trajectory example cannot support either claim.

**Order.** E0 first, then E1 and E2 with null and shift replication. E3 uses the frozen model. E4 and E5 branch only after their own data checks. E5g requires a valid E5 adjustment and independently callable forecast. Run E6 exclusions within the parent experiments, not only after favorable outcomes. A failure in one branch does not erase the others.

**Feasibility is a result.** At quarterly issuance the provisional eight-block rule with twelve-quarter blocks needs 96 quarterly dates, or 24 years under a complete calendar. This is deliberately a high bar for confirmatory policy inference, not a plan to wait for that long. Inside the thesis timetable treat real E5 and E5g as descriptive unless a separately justified, simulation-calibrated rule is approved before testing. Use synthetic policy exercises to check the mechanism, not to infer an observed international effect.

**Common exhibits before aggregates.** For every learned representation show masked input, intermediate features, reconstructed values and loss traces. Save training-only projections before and after learning, label agreement only where valid, and a display of the same histories colored by group and calendar shock. On toy and observed paths show the initial history, comparators, adjustments, target and pointwise versus simultaneous bands when calibrated. Report refusals and interval availability. E0 has no estimator; E4 reuses stored distances; accounting fixtures have no learned representation. Never generate a confidence band from independent treatment of overlapping episodes.

**Convergence table for every trained or optimized component.** Save step-level mean and standard deviation across starts, losses by term and total, inner validation score, stopping step, number of forecasts or assignments evaluated and wall time. Closed-form fits report conditioning, residual and penalty components instead of a fictitious learning curve.

| Component | Step | Loss term | Mean | Standard deviation | Total | Validation | Cost |
|:--|--:|:--|--:|--:|--:|--:|--:|
| Representation or surrogate | | | | | | | |
| Probe or utility selector | | | | | | | |

**Significance table for each hypothesis and comparison.** Use identifiers for the tested population, scale, mechanism and decision time. Give the unit of the effect, bounds and dependence structure. Preserve unsupported contrasts explicitly; empty cells are reserved for future measurements.

| Contrast | Test | Statistic | Raw p | Adjusted p | Correction | Effect | Interval | n | Alpha |
|:--|:--|--:|--:|--:|:--|--:|:--|--:|--:|
| Primary family | | | | | | | | | |
| Secondary family | | | | | | | | | |

**Decision matrix.** H1a requires null separation and transfer; H1b requires both audit contrasts; H1c requires all three selective-risk contrasts. H1d requires the three primary indicator layers. H1e tests non-inferiority separately from superiority. H1f has separate explanatory and decision verdicts. H1g requires a gain against calibrated utility; specificity requires the additional controls. Only H1b and H1c jointly support the primary explanation claim. For each report the four-way verdict, the failed condition, what remains identifiable and what data were absent.

**Resource stop.** The smoke budgets sum to 18 minutes and test the pipeline, not statistical power. Run no larger job without a separate timing estimate including simulation refits, hardware and storage. Reduce the dry fixture, not the confirmatory sample, if the smoke cannot fit. Record the full null library, diagnostic grids, input hashes and all downstream traces before summarizing.

## Comparison sources and external validation

**Comparator roles.** The unit is a short multieconomy unemployment history. No verified benchmark fixes every fold or seed choice for this panel. [Benchmarks for time-series clustering](https://openreview.net/pdf/adb242dff2a53d6d5f9aa7815dc3f82f34e7d692.pdf) [verified: 2026-12-20] motivate ten starts. They are not independent samples. The repositories below are implementation references, not evidence of local replication. The venue year identifies the method or named benchmark rather than the latest dependency version. Pin actual commits and review each license before reuse.

| Baseline | Repository | Venue and reason |
|:--|:--|:--|
| k-Shape | [tslearn](https://github.com/tslearn-team/tslearn/blob/main/tslearn/clustering/kshape.py) [verified: 2026-12-20] | SIGMOD 2015. Shape-aware comparator with alignment sensitivity. |
| Clustering benchmark | [TSB](https://github.com/TheDatumOrg/TSB-Clustering) [verified: 2026-12-20] | PVLDB 2025. Agreement metrics and repeated initializations; do not use known class counts in the panel. |
| Colombian biplot | [Original study](https://github.com/UN-GCPDS/Unemployment-Rate-Prediction) [verified: 2026-12-20] | Computation 2025. Fit an independent quarterly adaptation, not the Colombian monthly GP. |
| Masked attention | [PatchTST](https://github.com/yuqinie98/PatchTST) [verified: 2026-12-20] | ICLR 2023. Optional comparator for masked learning, adapted to very short sequences. |
| Counterfactual search | [Glacier](https://github.com/zhendong3wang/learning-time-series-counterfactuals) [verified: 2026-12-20] | Machine Learning 2024. Candidate search comparator; verify flips against the original assignment. |
| Horizon attribution | [HRX](https://github.com/seunghan96/HRX) [verified: 2026-12-20] | arXiv 2026, preprint version. Compare correct, shared and mismatched lead maps. |
| Predictive retrieval | [PRR](https://github.com/dearyonghoon/which-histories-matter) [verified: 2026-12-20] | arXiv 2026, preprint version. Retrieval sensitivity only; not a substitute for the activation control. |
| Colombia forecast methods | [UN-GCPDS](https://github.com/UN-GCPDS/Unemployment-Rate-Prediction) [verified: 2026-12-20] | Computation 2025. Quarterly adaptations of seasonal ARIMA, regularized linear fits, GP and MLP. |
| Direct linear controls | [Linear family](https://github.com/cure-lab/LTSF-Linear) [verified: 2026-12-20] | AAAI 2023. Independent linear forecast controls, not a replication of the long-window decomposition. |
| N-HiTS | [NeuralForecast](https://github.com/Nixtla/neuralforecast/blob/main/neuralforecast/models/nhits.py) [verified: 2026-12-20] | AAAI 2023. Multiscale nonlinear path regression. |
| Temporal Fusion Transformer | [TFT](https://github.com/google-research/google-research/blob/master/tft/README.md) [verified: 2026-12-20] | International Journal of Forecasting 2021. Known and observed covariates have distinct roles. |
| iTransformer | [Inverted Transformer](https://github.com/thuml/iTransformer) [verified: 2026-12-20] | ICLR 2024. Multivariate sensitivity; tokens represent variables within an economy. |

**Internal arms.** B0–B11 and F0–F7 are operational definitions in the independent r06 design. Estimate every model and every activation rule from this study's own training folds. [GALACTIC](https://arxiv.org/html/2603.05318v2) [verified: 2026-12-20] motivates a counterfactual explanation check, not a replacement for the original decision. [MURECAST](https://www.mdpi.com/2073-8994/18/9/1485) [verified: 2026-12-20] motivates a utility comparator. Neither is an asserted replication.

**Evidence limits.** [ILOSTAT](https://ilostat.ilo.org/data/bulk/) [verified: 2026-12-20] and the [Eurostat calendar](https://ec.europa.eu/eurostat/documents/1978984/6048829/LFS_release_announcement.pdf) [verified: 2026-12-20] motivate separate vintage checks. [Panel forecast testing](https://www.sciencedirect.com/science/article/abs/pii/S0169207023000766) [verified: 2026-12-20] motivates accounting for shared shocks. [Selective evaluation](https://proceedings.neurips.cc/paper_files/paper/2024/hash/047c84ec50bd8ea29349b996fc64af4b-Abstract.html) [verified: 2026-12-20] motivates risk and coverage reporting; the primary contrast here uses the r06 common grid, not an area across unsupported coverages.

**Exclusions and threats.** Nuisance structure, missed releases, edit artifacts, selection bias, short histories, small groups and dependent dates may prevent identification. Do not use revised releases for confirmation, assert causal policy effects, concatenate different fits, claim that a diagnostic head is independent, or extrapolate to eight forecast leads. Additional deep architectures and real territorial outcomes require a separate decision. No prior experimental results are carried into this initial design.

**Why these alternatives.** [Pérez-Rosero et al.](https://www.mdpi.com/2079-3197/13/5/116) [verified: 2026-12-20] motivate the hybrid interpretation. [Ben Taieb, chapter 6, multihorizon strategies](https://souhaib-bentaieb.com/papers/2014_phd.pdf) [verified: 2026-12-20] and [global versus local forecasting](https://arxiv.org/abs/2008.00444) [verified: 2026-12-20] motivate separate axes. [International unemployment factors](https://mpra.ub.uni-muenchen.de/97855/) [verified: 2026-12-20] and the [ILO Bayesian panel approach](https://www.ilo.org/publications/forecasting-labour-market-variables-using-bayesian-panel-vector) [verified: 2026-12-20] motivate common-factor and partial-pooling sensitivities. [Dependent features](https://arxiv.org/abs/1903.10464) [verified: 2026-12-20] motivate context-conditioned coalitions. No cited study establishes the proposed network, thresholds or architecture ranking on this panel.

**Horizon explanations.** [Horizon-resolved attribution](https://arxiv.org/abs/2609.12639) [verified: 2026-12-20] is a preprint and a specificity control, not proof of an error gain. [N-HiTS](https://arxiv.org/abs/2201.12886) [verified: 2026-12-20], [TFT](https://research.google/pubs/temporal-fusion-transformers-for-interpretable-multi-horizon-time-series-forecasting/) [verified: 2026-12-20] and [iTransformer](https://github.com/thuml/iTransformer) [verified: 2026-12-20] are architecture precedents. Their published evaluations cannot be transferred to eight-quarter unemployment histories without new evidence.

## Reference Sources

### Independent public-source data specification

Use [ILOSTAT bulk data and dictionaries](https://ilostat.ilo.org/data/bulk/) [verified: 2026-12-20] for public quarterly labour-force aggregates. Rebuild the extraction inside this study. Register one table per indicator and population with age, sex, frequency, unit, survey, seasonal status, country code, version, observation flags and a hash of the original file. Before constructing the panel, verify local-use terms, indicators and all intended countries. The roster and availability cannot be inferred from previously scored windows.

The planned four evaluation strata (not a claim of verified coverage) are: Balkans: MKD, MNE, SRB; Europe: AUT, BEL, CHE, CYP, CZE, DEU, FIN, GRC, HUN, ITA, LTU, NLD, NOR, POL, PRT, ROU, SVN, SWE, TUR; Pacific Alliance: CHL, COL, MEX, PER; other Latin America: DOM, URY. These are study partitions, not an exhaustive geographical classification. Set the quarterly survey definition, both sexes, age 15 and over, rate in percent, unadjusted seasonal convention and comparable survey segments before extraction. Recreate all country folds from these codes; never use an earlier model's roster of successful forecasts. If a country lacks support, report it and do not replace it after observing errors. Treat Colombia as a declared recipient, not a test-driven choice. Resolve duplicate releases and survey boundaries before calculating lags. Apply only approved, independently verified quarterly break metadata with attribution. If required coverage, access or documentation is absent, keep the affected subset provisional or unavailable. Only the independently extracted panel, its own eligibility and a study-specific training ledger are admissible.

Development ends in 2022Q4. Draw the descriptive 2023–2025 calendar directly from public dates. Verify the availability of every live input at its actual issue, including foreign terms. Keep the earliest publicly observable release distinct from any later revisions. A current bulk download cannot establish that a historical first release was available. No external transfer or redistribution follows from this protocol.

### Mathematical authority

Use only the independent r06 definition identified above. Freeze the roster with a data audit before making any country claims. H1b and H1c are the co-primary explanation tests. Secondary forecasts, diagnostic overlays, past exploratory pilots and algebraic examples cannot replace these tests or supply independent confirmations.

## Changes

**What:** Define independent quarterly prediction and cross-economy explanation experiments under r06.

**Why:** Separate model choice, information access, historical resemblance and out-of-sample country contributions without an external forecasting dependency.
