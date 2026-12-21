Reliable unemployment analogies and four-quarter corrections. Separate geographic transfer, time ordering and prospective decisions.

**Dataset:** OE1 mixed panel of 28 economies, quarterly ILOSTAT with Eurostat break checks and masked auxiliary indicators; development targets through 2022Q4, retrospective targets 2023Q1 to 2025Q4, partial 2026Q1 to 2026Q3 separate, first-release evaluation from 2026Q4 only if archived. Simulated panels reproduce its calendars and missingness but do not supply labels to real data.

**Validation scheme:** paired calendar-block bootstrap test and economy resampling, 10 seeds (1701 to 1710), 10 fit repetitions per stochastic configuration, 4999 bootstrap repetitions, one-sided 95% bounds and Holm adjustment within prespecified families. Use the separate simulation test below for fitted nulls.

**Authority.** This is a proposed design against FG-TPL r05, not a registered protocol, approval to fit or report of results. The controlling source is proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md, SHA-256 d1c445890ac7c81b9372dea70c9c312efb0942857e68a3ffe3821e3d0d734afc. The local data card defines the evidence boundary. Automatically included excerpts of earlier revisions are historical only. Use the r05 definitions, not a combination of earlier versions. The engine loads the input directories in name order, so the controlling proposal is bound explicitly by filename, digest, numbered claims and the crosswalk here. Its full text must be read separately; the automatic excerpts are not the design.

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

**Claim and priority.** Core prerequisite for all tests. In particular H1e and H1g require more than calendar completeness. Bind r05 [claims:1] [claims:2] [claims:3]. Estimated workload: two scans of the panel, one join to auxiliary break flags and one ledger audit per issue; allow two local minutes for smoke checks.

**Variables and procedure.** Vary historical length and release regime. Hold country identifiers, survey source and target units fixed. Verify the two input digests in the data guidance. Use unemployment ages fifteen and above. Standardize quarter keys before taking the union of all quarterly survey breaks. The strict calendar screen excludes flags anywhere in the required history and target interval; allowing a break at the first record is a separate sensitivity. A complete target path is required only for forecast evaluation. Do not condition historical assignment eligibility on future outcomes.

Fit national quarter-of-year effects from two or more full earlier annual cycles in a continuous segment, using only past releases and centering the four seasonal means to sum to zero. If unavailable record the case, do not borrow test observations. Subtract the fixed profile. Retain mean and amplitude, normalize shape only above a development rule fixed at the first percentile of positive training amplitudes, and always flag exact flats. For masked reconstruction choose the visible set before normalization; use the same training-only numerical floor and supply an explicit mask.

**Split ledger.** Hold separate keys for historical transfer, chronological forecasting and live decisions. Do not intersect an H1b audit with the set of four-output corrections. For the first-release track take a snapshot at 12:00 UTC on the last business day of each calendar quarter. For each economy take the latest complete public quarter. Cohort only forecasts sharing both the snapshot and the same last observed quarter. Remove duplicate countries, never fill a cohort with later releases. At a revised-data replay use the analogous nominal date explicitly labelled retrospective.

**Ledger.** For each issue persist economy, group, last public quarter, UTC issue, release ID and time, survey segment, fit/checkpoint hash, preprocessing and tuning cutoffs, calibration cutoff, donor origins and final label release, eligibility, decisions and realized outcomes with timestamps. Require a callable predictor and exact preprocessing for the sensitivity arm. Recreate an archived unmodified prediction to its stored precision before editing it. A CSV alone does not suffice. Freeze the decision log before joining outcomes.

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

**Selection.** Keep the primary encoder fixed. Within the training partition pick K by the largest mean refit ARI on inner held-out histories, breaking ties by lower shape distortion then smaller K. Require each training cluster to contain at least five histories from two economies or mark the fit unsupported. Map queries to observed training medoids. For k-Shape and training-only UMAP with K-means, map each cluster to its nearest observed training representative under its own metric for the common distortion audit. Use projected coordinates for display, not for measuring the primary distortion. Use restricted DTW on raw ordered shapes only, with radius one quarter, as timing sensitivity. Fit the matched Colombian local biplot as interpretation, not as the target label. Use the same eligible test histories when comparing arms. Report Euclidean and correlation on unit shapes as equivalent rankings, not independent evidence.

**Metrics.** Define gain as one minus held-out normalized-shape distortion divided by one-medoid distortion; require a nonzero denominator. Also measure separation as mean silhouette in original shape space, boundary concentration as the share with relative margin below 0.10, and stability as refit ARI on identical queries. Compare these jointly with E1 and E6, not across overlapping windows as if independent.

**Success criterion:** all four favorable effects (more gain, separation and stability, less boundary mass) must exceed each fitted null under the prespecified H1a family. Require the Monte Carlo rule and Holm adjustment for the twelve contrasts. Undefined partitions or insufficient power are inconclusive. Otherwise report which conditions fail and retain continuous or pairwise descriptions instead of declaring economic types.

**Illustration and discussion.** Show the same examples before and after masking, reconstruction residuals, features at the bottleneck and medoid paths. Plot a training-fitted display with held-out points and nuisance colors. Include per-step training and validation curves. The test concerns transportable shape, not a claim that a neural encoder must rank first.

| Representation | Distortion gain | Silhouette | Boundary mass | Refit agreement | Support |
|:--|--:|--:|--:|--:|--:|
| Identity and classical comparators | | | | | |
| Reservoir and reconstruction | | | | | |

## Experiment [exp:E3] | Explanation, refusal and the order ablation

**Claim and priority.** Core H1b and H1c; secondary H1f. Bind [claims:7] [claims:8] [claims:9] [claims:10] [claims:11] [claims:13] [claims:14] [claims:15] [claims:20] [claims:21] [claims:22] [claims:23] [claims:24] [claims:25]. Budget 64 valid draws per block and phase with at most 512 attempts, 200 refits per stability analysis and a four-minute smoke cap using a reduced, declared non-inferential fixture.

**Pairing.** Hold the representation, prototypes and queries constant. Use donor blocks from earlier training histories, matched on calendar season and segment length. Require an observed quarter on either side and nonoverlapping same-window controls. Reject breaks, flats and inadmissible paths. Use training standard deviations to scale boundary changes, raw displacement and normalized displacement. Propose a 0.25 standard-deviation caliper on each paired difference; audit residual imbalance. Exclude unsupported blocks before seeing flips. Repeat separately with conditional Gaussian process draws. Interpolation is descriptive only. Log independent discovery, decision, explanation alignment and audit streams. The placebo draws a random eligible segment with the same control policy and search budget.

**H1b.** On held-out real histories, evaluate every commonly auditable query before selection. Require the mean decisive-minus-control flip rate and its difference from placebo to have positive adjusted lower bounds. Check the coverage-weighted accepted and declined decomposition when both strata exist. Unavailable cases do not count as zero. Report excluded groups. Measure planted segment overlap only on E1.

**H1c.** Use the reserved discrete panels only. Compare B0 always assign, B1 random, B2 distance, B3 margin, B4 margin and stability, B5 resistance to random edits (one minus the random-block flip rate), B6 fidelity alone, B7 all three checks and its random-segment placebo. Use the minimum threshold-normalized component for each composite score. Set each positive component threshold to its development median, with a positive floor of 0.05; keep signed fidelity untransformed. Freeze the scale for distance and use descending negative distance. Evaluate B7 natively by the conjunction of the three thresholds; missing terms force refusal. Preserve all applicable reasons in (10). Resample training economies and calendar blocks for stability; align labels only on training histories. At raw quotas from 30% to 90% by ten points, round half up, rank on the common support and split exact ties fractionally. Require all seven points for the primary grid comparison. Keep native thresholds separate.

**Success criterion:** H1b needs both contrasts. H1c needs a positive lower bound on equal-weight mean risk gain of B7 against each of B4, B5 and the matched placebo. For each control subtract B7 risk from its risk and average the seven differences with equal weights. Use paired redraws with reselection and the common five-test family. Do not count B0 as a matched-quota winner. Report raw and supported counts even if comparison is inconclusive.

**Illustration and discussion.** Show the selected block, admissible control, changed trajectories, original-model assignments, explanation and rejection reasons before plotting risk against coverage. Display all seeds and missing-medoid classes; separate the diagnostic quota from actual use. No separate encoder training is implied.

| Contrast | Auditable | Use | Mismatch risk | Flip contrast | Mean gain | Failure reasons |
|:--|--:|--:|--:|--:|--:|:--|
| Preselection and placebo | | | | | | |
| Matched decision rules | | | | | | |

### E3 order specificity and geometry

**Secondary ablation.** H1f asks two separate questions. Run it in the identity-encoder setting on the eight-quarter scale first. For a two-quarter edit compare an ordered replacement with uniform sampling over its distinct admissible arrangements including the original. Use the same valid multisets and weights in the two laws. Require both orders, both boundaries and a valid disjoint control. Record rejection by cause before ordering. Independent confirmation draws cannot be reused to choose a segment.

The preselection quantity is the selected-minus-control flip contrast under ordered replacements minus its counterpart after reordering, before the gate. Measure it separately by mechanism. Check the geometric null with matched joint projections and all rival prototypes. Equal lengths or norms alone do not fix the projection onto a decision boundary. A tie is not automatically a flip.

**Comparisons.** Preserve the original B7 and recompute a distinct B7 matched to the ordered draws used by B11. B8 is the exact restricted radius only in the linear domain of r05. B9 is an internal segment competitor: train a surrogate of frozen training assignments, rank contiguous admissible masks by the drop in the original winner's surrogate score under replacement, then evaluate its top mask against matched controls on the original predictor. Track surrogate fidelity and actual model calls. B10 searches for the shortest admissible edit producing a verified change. A failed search is not infinite robustness. B11 adds the order criterion. Match B7 eligibility to finite order contrast and rank B11 by the smaller of that B7 score and threshold-normalized order excess. Use the same draw budget and a separate threshold equal to the larger of 0.05 and the development median excess. Count unmeasurable cases.

**Success criterion:** on pre-gate support require a positive lower bound for order selectivity. For the decision claim separately require positive gains of B11 against matched B7, B8, B9 and B10 on the five-arm intersection. Derive a common feasible grid from eligibility only, never from loss. Require at least three consecutive supported points, including 30% and 50%, and preserve the grid for every paired redraw. Also publish the separate matched B7 versus B11 grid, which does not require a successful B10 search. Neither population may replace the other. Apply Holm to pre-gate selectivity and the four primary order comparisons. Report two verdicts.

**Failure analysis.** At four quarters the strict two-quarter order comparison is structurally unavailable. Keep the one-quarter original B7 diagnostic there without presenting it as the order comparison. Repeat nonlinear versions descriptively, without importing the radius certificate. Show both edit orders, residual displacement and boundary projections, followed by native accepted versus rejected counts and matched-quota exchanges. Save surrogate convergence and the shared significance table.

| Diagnostic | Eligible | Ordered | Reordered | Excess | Native use | Swaps | Paired gain |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Pre-gate audit | | | | | | | |
| Matched pair | | | | | | | |
| Joint intersection | | | | | | | |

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

**Claim and priority.** H1e [claims:17] [claims:18] [claims:19]. Secondary forecast study with a primary endpoint at one quarter. Budget one prediction vector per issue and one reuse of the same donor library for each rule. Two-minute smoke cap with constructed paths. Reproducing a missing historical fit is outside that cap.

**Fixed candidate.** F0 is the frozen PSANH from OE2, not a Hamiltonian law and not an encoder trained by the present evaluation. Recover four unemployment levels from direct changes relative to the same observed base. At issue time each historical donor must have a genuinely out-of-sample prediction and four published outcomes, with one fit and no intervening break. Never use in-sample residuals, revised targets as first releases or the query itself. Exclude overlapping query and donor paths. The historical error is observed minus forecast. Verify sign using a donor whose observed unemployment exceeds the baseline: its unshrunk correction must increase the forecast.

Propose the five nearest eligible donors from other economies assigned to the same training medoid; require at least two. Use inverse shape distances with a positive numerical floor, normalized once per issue. Use a single donor set and the same weights at all leads. Select each lead's shrinkage from zero, one quarter, one half and one in rolling development by mean absolute error, preferring smaller shrinkage on ties. Lock it before calibration. Report a zero adjustment distinctly. A refusal or missing donor set returns the unchanged vector.

**Comparisons.** F1 uses the mean mature historical error, F2 a seeded random donor set of matched size, F3 distances without gating, F4 adds margin and stability and F5 adds the original B7 faithfulness check. Preserve the chronology, eligibility rules and tuning budget. Compare F4 with F5 on equal effective use as a separate attribution check. A lead-specific donor pool is a sensitivity analysis only.

**Success criterion:** for paired absolute error at lead one require the one-sided 95% upper confidence bound on F5 minus F0 below 0.05 percentage points for non-inferiority, conditional on independent economic justification before testing. Also show 0.01, 0.02 and 0.03 without selecting a margin by outcome. Without justification report bounds only. Test superiority separately against zero and use Holm over the declared H1e family. An all-fallback outcome gives no incremental evidence.

**Trajectory audit.** Retain all common origins first and repeat every comparator on the same F5-adjusted subset second. Show each lead MAE, terminal error, path MAE, path RMSE, consecutive-change error, four-quarter average error, direction, non-flat correlation, timing and censoring. Calibrate each rule's bands on past errors; distinguish per-lead coverage from a simultaneous band using the maximum scaled absolute error over a complete path. Without sufficient calibration paths omit bands and say why.

**Illustration and discussion.** Show the prior window, the actual continuation, F0, F4, F5, donor periods, adjustments and a refusal on toy data and the panel. State whether level gains hide late harm. No new forecast training or embedding plot applies.

| Policy | All-origin MAE | Terminal MAE | Path MAE | Change error | Use | Nonzero | Fallback |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Frozen baseline | | | | | | | |
| Corrected policies | | | | | | | |

## Experiment [exp:E5g] | Does agreement change the right decisions?

**Claim and priority.** H1g is a secondary ablation conditional on E0. Use [claims:26] [claims:27] [claims:28] [claims:29] [claims:30] [claims:31] [claims:32] [claims:33] [claims:34] [claims:35]. The comparator is a choice rule, not a new national predictor. Allow three minutes for a smoke test of feature calculation and policy arithmetic with synthetic inputs. Full cost per eligible case is up to five two-quarter positions times 64 valid edits per branch plus reference maps and controls. Cache an identical history-version pair once. Account separately for discarded draws.

**Blind construction.** Preserve eligibility from B7 and compute the same nonzero four-lead adjustment for both arms before any policy acts. B11 is not a prerequisite. Keep at least three aligned historical positions per map. Use one common admissibility mask across arms, references and leads, aligned to the last observed quarter. Require nonconstant midrank vectors and an available response to the original input before ranking. The four-quarter interior window cannot provide three positions for the proposed one- or two-quarter edits; treat this arm as a support diagnostic, not primary H1g.

For each eight-quarter query estimate a map of assignment flips and four maps of absolute forecast changes before correction. Edit the same underlying rate positions and recompute derived inputs, not future values. Use independent valid draws from the same conditional law across tasks, separate from discovery, gate and audit. Retain the original survey and recency masks. Repeat with shared draws to test mechanical agreement. Do not use an unavailable nonlinear geometric certificate.

**Reference contrast.** Select five distinct earlier training episodes matched on window size, quarter of year, positions, edit mechanism and forecaster version, then nearest in historical amplitude, without intersecting the query history or using its future. Use all five for all leads. Recompute their sensitivity maps for the frozen version if necessary. If there are fewer than five, mark the contrast unavailable. A decoy is another observation, not known evidence of an incorrect economic match.

For each lead subtract mean matched-decoy rank agreement from same-episode rank agreement. Multiply these four excess agreements by the centered shares of the absolute adjustments and sum. This is T in r05. A uniform nonzero adjustment magnitude yields zero alignment. A zero total adjustment is a fallback. Reverse the signs in a constructed example: alignment must stay fixed even though path utility can reverse. Enumerate all 24 label orders to check the permutation moments algebraically, not as an exchangeability test.

Let $\Gamma_{ih}$ be this excess agreement. With positive total absolute adjustment and complete common support,

$$
T_i=\sum_{h=1}^{4}
\left(\frac{|d_{ih}|}{\sum_{\ell=1}^{4}|d_{i\ell}|}-\frac14\right)\Gamma_{ih}.
$$

**Diagnostic head.** Fit a linear four-output probe to each frozen representation with an unpenalized intercept and ridge penalty selected by development loss. Compare with a level-only reference and the same level and intensity inputs added to each arm. No feedback from the probe to prototype selection. The independent PSANH is the lead-response model for the main comparison, not the probe.

**Illustration first.** Display the same synthetic and real histories, all five maps on common positions, the decoys, the proposed signed path, both decisions, actual outcomes and past-only bands when defined. Archive refusals, the first swap and a no-op. Save probe losses, calibration curves and actual projected adjustments.

### E5g decisions, falsification and endpoint

**Training.** Once all outcomes mature, define gain per lead as baseline absolute error less corrected absolute error. The gain per origin is the mean of its four gains. Train on every eligible development proposal, even proposals the final policy declines. The maximum absolute path gain is the mean absolute proposed adjustment. Check the signed piecewise identity in r05 before fitting. Outcomes never enter a live score.

Use the paired utility regressions in Eq. (33): scale each linear predictor by the mean absolute adjustment. F6 includes the baseline vector, signed adjustments, scale, historical level and intensity, margin, stability, gate faithfulness and weighted donor dispersion. F7 adds only T. Train with the same squared-loss budget and ridge grid of 0.001, 0.01, 0.1 and 1. Select by blocked inner validation, with stronger penalty on ties. Fit separate nondecreasing calibrators on later matured data and clip scores to the feasible gain range. Require at least 100 eligible fitting proposals and 50 calibration proposals pooled over at least four distinct calibration issues. With less support keep a descriptive feasibility record.

**One decision per path.** Native activation requires a positive score. The matched diagnostic selects the top half of the eligible roster at each actual decision time, rounding down with the same seeded tie order. This rate is a design recommendation: it maximizes the possible number of exchanges at a fixed cohort size, not the expected gain. A quarter and three quarters are secondary. Do not tune on test outcomes. Log forced nonpositive actions. Never split a path between two decisions.

Keep every common origin and both fallbacks in the primary mean. If any required target is missing, withhold the entire affected issue from the paired endpoint; do not rerank. For the proposed half quota, require at least four eligible economies per informative date and apply the common calendar minimum to those dates. Keep smaller dates in descriptive accounting. Do not select dates by realized gains or swaps. No exchanges means zero realized difference and inconclusive incremental evidence, not equivalence.

**Success criterion:** a positive adjusted lower bound for F6 path MAE minus F7 path MAE on the prespecified population. Verify Eq. (35) by comparing direct paired losses with the sum of signed gains on switched decisions over all origins. Rebuild the quota within replicated cohorts; fixed issued decisions are a separate sensitivity. Report lead-one and terminal harm as well as gains. Prioritize gains that do not increase either paired endpoint; flag any adverse point estimate and withhold a safety claim. Do not claim safety from a positive average.

**Specificity.** For attribution require the aligned rule to pass paired contrasts against matched alternative episodes and independently permuted lead maps, with labels of outcomes and proposed changes fixed. Repeat the full fitting pipeline for each control. Add each map alone, average agreement, raw agreement, shared maps, a squared-error boosted-tree utility comparator (depth two or three, 50 or 100 trees) and a learner given both maps and the same bank. Match budgets. Apply Holm over four paired comparisons: F7 against F6, nonlinear utility, wrong episode and wrong lead. Also report the joint learner and ablations descriptively. Interpret failure against false pairings as no specificity and failure against a strong utility control as no incremental case for deployment. T is a deterministic summary, not new information beyond all its inputs.

| Policy | Eligible | Native use | Quota use | Swaps | Path gain | Late harm | Unavailable |
|:--|--:|--:|--:|--:|--:|--:|:--|
| Utility only | | | | | | | |
| Aligned and controls | | | | | | | |

## Experiment [exp:E6] | Transport, negative controls and transfer limits

**Claim and priority.** Core stress tests for H1a to H1d and H1f. Separate temporal and geographic sensitivity for H1e and H1g. Check the OE3 interface algebra only [claims:36] [claims:37]. Cost estimate: reuse geographic folds, add the two raw-block exclusions and one reserved synthetic family. Allow one minute for deterministic transfer fixtures. Do not launch territorial fitting.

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

**Internal arms.** B0 through B11, F1 through F7 and the fixed-proposal ablations are operational definitions from r05. [PSANH source](https://github.com/amalvarezme/unemployment-forecast) [verified: 2026-12-20] is the companion research dependency, not a claim of publication in a particular venue. Verify checkpoint rights and input versions in E0. [GALACTIC](https://arxiv.org/html/2603.05318v2) [verified: 2026-12-20] motivates B9 and [MURECAST](https://www.mdpi.com/2073-8994/18/9/1485) [verified: 2026-12-20] motivates F6. Code is reported as available on request. The internal comparisons are adaptations, not claims of reproducing either system. Do not substitute article pages for repositories.

**Evidence limits.** [ILOSTAT](https://ilostat.ilo.org/data/bulk/) [verified: 2026-12-20] and the [Eurostat calendar](https://ec.europa.eu/eurostat/documents/1978984/6048829/LFS_release_announcement.pdf) [verified: 2026-12-20] motivate separate vintage checks. [Panel forecast testing](https://www.sciencedirect.com/science/article/abs/pii/S0169207023000766) [verified: 2026-12-20] motivates accounting for shared shocks. [Selective evaluation](https://proceedings.neurips.cc/paper_files/paper/2024/hash/047c84ec50bd8ea29349b996fc64af4b-Abstract.html) [verified: 2026-12-20] motivates risk and coverage reporting; the primary contrast here uses the r05 common grid, not an area across unsupported coverages.

**Exclusions and threats.** Nuisance structure, missed releases, edit artifacts, selection bias, short histories, small groups and dependent dates may prevent identification. Do not use revised releases for confirmation, assert causal policy effects, concatenate different fits, claim that a diagnostic head is independent, or extrapolate to eight forecast leads. Additional deep architectures and real territorial outcomes require a separate decision. No prior experimental results are carried into this initial design.
