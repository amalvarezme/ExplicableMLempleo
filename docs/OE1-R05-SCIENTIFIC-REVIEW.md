# Scientific review of FG-TPL r05

**Recommendation: 3/6 (Borderline reject) · Confidence: 4/5 · Contribution: Use-Inspired**

[Registered proposal](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md) · [Evidence and feasibility](OE1-R05-EVIDENCE.md) · [Previous assessment](OE1-R04-SCIENTIFIC-REVIEW.md) · [Proposal graph](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.graph.html)

20 December 2026. Advisory review of the exact proposal, not an editorial prediction or an assessment of an empirical paper. No experiment or human gate is approved by this report.

| Criterion | r04 | r05 |
|:--|--:|--:|
| Quality | 3/4 | 3/4 |
| Significance | 3/4 | 3/4 |
| Originality | 2/4 | 3/4 |
| Overall | 3/6 | 3/6 |
| Confidence | 4/5 | 4/5 |

**Read first.** A single held-out country at each decision date implies zero applications for any fractional quota strictly below one. Verify synchronized eligible cohorts before training a policy. The pilot in the local implementation is an r04 order experiment, not evidence for r05 alignment.

## Proposal review

### 1. Summary

FG-TPL originally decides whether to report a short unemployment episode analogue from an observed medoid, margin, stability and independent perturbation checks. r05 asks a separate question: conditional on a reportable analogy and mature donor continuations, can the agreement between assignment sensitivity and a separately trained forecaster’s lead-specific response show when to apply a fixed four-quarter correction? It proposes a same-history block audit, a reference-pair contrast, and an alignment score that emphasizes leads the correction changes most. Its primary test adds only that feature to a matched utility selector, compares contemporaneous decision quotas and evaluates realized path loss. The original assignment hypotheses and one-quarter forecast endpoint are retained; Colombian joint-rate transfer is a separate reconciled comparison.

### 2. Contribution Type

**Use-Inspired.** Exact proposal-mode classification, with the revision beside it:

```json
{
  "contribution_type": {
    "type": "Use-Inspired",
    "why": "H1g and Eqs. (27)–(35) test whether episode- and lead-specific alignment helps decide when to apply the same four-quarter correction to a frozen unemployment forecast. The proposed contribution is the selective decision and its falsification in this application, not a new forecasting backbone, a geometric guarantee, or an observed result.",
    "affinity": {
      "General": {"score": 76, "why": "The alignment feature and fixed-proposal comparison could transfer to other forecasting decisions, but the proposal is designed around short unemployment histories and one companion forecaster."},
      "Theory": {"score": 28, "why": "The geometric, permutation and loss identities are useful checks, not a theorem that identifies decision gain, explanation truth or transfer."},
      "Use-Inspired": {"score": 97, "why": "H1g compares ways to use historical analogues in a defined forecasting application with actual survey, availability, issue-time and territorial constraints."},
      "Concept & Feasibility": {"score": 70, "why": "The alignment feature is an untested concept and needs a pilot, but the proposed shifted comparison, strong controls and release audit go beyond proof of concept."},
      "Negative Results": {"score": 15, "why": "The proposal specifies ways to falsify H1g but supplies no H1g result; the earlier H1f order pilot does not decide this different hypothesis."}
    }
  },
  "contribution_type_revision": "r05"
}
```

### 3. Strengths and Weaknesses

**Notation and evidence boundary.** P refers to lines of r05. Pool indexes below are zero-based with exact identifiers. T refers to `docs/OE1-TRAJECTORY-PLAN.md`. H1g is proposed, not measured. The earlier synthetic H1f pilot tested a different assignment-order gate; neither that pilot nor a companion PSANH–LSTNet comparison supports or falsifies H1g.

**Why this design improves on a hybrid architecture claim.** P392 separates reporting an analogy from using it and retains the H1e one-quarter endpoint. P409–423 distinguishes a shared-embedding probe from the independently fitted forecaster and puts both perturbation maps on common observed blocks. P427–454 makes the reference a placebo rather than declaring true mismatches; treats undefined ranks as unavailable; and states that reversing the correction leaves alignment unchanged. P472–507 defines the same candidate and eligibility in both arms, eventual gain labels for declined as well as accepted proposals, and later calibration. P525–546 separates actual intervention from same-use ranking and includes strong specificity checks. P554–572 disallows translating a scalar result into evidence for joint territorial forecasts. These are substantive, testable limitations rather than claims of achieved benefit.

**Mathematics and decision identification.**

- **The algebra in (29)–(35) is sound within its declared domains.** For a nonzero proposal the weights sum to one; demeaning makes the alignment zero when all corrections have equal magnitude or all lead excesses agree. The bound |T| ≤ 3 and the permutation variance with denominator 3 follow for four entries; P468 correctly does not treat the 24 permutations as exchangeable economic samples. Triangle inequalities yield |G| ≤ s; for a nonzero component, the clipped ratio in (32) is the absolute-loss gain divided by |d|. A leading +2 pp versus −2 pp candidate, given the same future baseline error +2 pp and the same maps, has identical T but opposite gains ±0.5 pp when other leads are unchanged. This is a sign check, not an experiment; signed d in Z is necessary but cannot eliminate uncertainty in future error or structural confounding. Even with d fixed, two possible futures can reverse its gain. The alignment feature is a predictor of gain under shift, not a causal effect or a guarantee of utility.
- **The estimand is identifiable as a conditional policy contrast, not independent signal in the population.** Holding the candidate, baseline and full outcome vector fixed at each origin makes the loser and winner of a policy swap observable once all outcomes are released. Eq. (35) then correctly removes common decisions; equal counts imply equal-size swap sets only on complete eligible issue cohorts. The feature is deterministic in the two maps, matched references and d; useful performance against a simpler class is feature engineering/inductive bias, not new information beyond those inputs. P546 explicitly acknowledges this. Because a nested linear comparison can also reward a hand-built nonlinear transformation, require matched nonlinear predictive-only F6 and a joint-maps model with the same issue-time inputs/calibration and capacity budget. Show F6/F7 performance against the strongest **fixed-proposal** utility comparator; a separate MURECAST-style adaptive retriever policy may change d and answers a different end-to-end question. Native F6/F7 and identical-budget diagnostic answer different questions; an improvement over F6 at forced quota does not show improvement over F0 or safety at the native threshold.
- **F6 should not be restricted to a weaker generic policy by prototype.** In full text, MURECAST learns per-donor utility, uses one scalar weight per donor’s full residual vector, and activates the entire aggregated vector via an empirical lower score (Eqs. 5, 14–18; local text lines 168–274). F6’s ridge plus isotonic gain estimates and zero crossing are *not* the same as an expressive utility estimator with conservative calibration; P507 properly calls it an adaptation. Use a stronger no-alignment ranker trained on realized fixed-proposal gains, using the identical chronological opportunities, candidate diagnostics, effective tuning budgets and correction support. Keep F0 and always-apply/original F5 as contextual anchors. A robust result is a contrast versus this control, not merely matching a baseline dubbed MURECAST. Cross-fitted PRR-like retrieval is an informative benchmark for candidate quality but does not isolate alignment when it changes donors.

**Remaining design blockers and smallest falsification.**

1. **Auditability and geometric/recency confounding.** Independent edit draws across branches reduce shared Monte Carlo noise, not common sensitivity to position, edit amplitude, normalization, season, jumps or a decision boundary. The same underlying edit law must be conditional on *joint* admissibility of both pipelines; allowing each model to reject a different set can compare different laws despite P423. Define how edited unemployment feeds *all* dependent inputs while respecting vintage, breaks and multivariate identities; which auxiliary inputs remain fixed is itself part of the intervention. Match the reference on more than season and predictor version when generic gradients vary by regime, fit family, window support, local curvature or recent slope; diagnose residual imbalance and uncertainty in ranks. Report placement-wise edit validity and shared versus independent draws. With W=4, at least three contiguous positions requires a block of length at most two even before masks; overlapping positions are not independent observations and three untied ranks make coarse Spearman values. Test valid position/decoy and nonconstant-map counts before outcomes; do not relax the definition to salvage W=4. A lead permutation should preserve issue, maps, correction and true outcomes and avoid being a fixed remapping that a trained learner can undo; report matched wrong-episode and wrong-lead comparisons separately. If `T` still adds value with permuted leads or decoupled episodes, retire the corresponding specificity claim even if the ranking metric improves.
2. **Real-time provenance cannot be inferred from one fit per path.** P236–238, P273, P411, P427 and P507 articulate issue-time guards, but they do not establish an archive. E16's 252 re-evaluated single-fit paths are 28 economies × nine issue quarters, not first-release histories (E16 local reviewer report lines 9–14; T32), distinct from grouping the older target-year exports into 84 same-fit paths. No companion result is about F6/F7. Require E0 to enumerate a timestamped, hashable common issue ledger: realized-release policy and revised inputs, donor residual fit and vintage, four mature outcomes already published by use, representation/prototype/normalizer fit, reference-map bank and calibrator cutoffs. Raw embargo applies to seasonal and nuisance estimators, not just windows intersecting the holdout (P28, P143–145). Keep reference and donor rows from held-out economies or periods out of fitting, and distinguish availability of a held-out economy’s prior history at inference from training on that economy. Purge overlapping windows/labels across learning, calibration and shifted test stages, including four-lead label maturation, or demonstrate every label was published by the next stage’s cutoff. If archived vintages or issue dates cannot support this design, label historical analyses retrospective/pseudo-real-time and withhold real-time confirmation. The archival gate is not a requirement for an explicitly synthetic diagnostic.
3. **Equal simultaneous quotas require actual comparison cohorts.** With one held-out economy per issue, P525’s floor gives zero for any c in (0,1). Pooling sequential origins would use future information and cannot rescue a prospective interpretation. For an unseen-economy claim define a multi-economy held-out cohort with genuinely comparable release timestamps and a permissible synchronous decision policy; if using cross-fitted scores from individually held-out countries, freeze and calibrate them comparably before issue and declare that policy and its different information sets. Otherwise test held-out periods where a true multi-economy cohort exists or label ranking retrospective. Cohorts with one ranked candidate, no swaps, all-tied scores or missing outcomes convey no differential policy evidence. Count the prespecified common-support denominator, coverage over all issuable versus eligible origins, effective issue dates and informative swaps by stratum. P540’s cohortwise attrition protects the algebra but can shift the population if missing outcomes are informative; report that selection, retain frozen activations and stress-test the loss bound rather than reranking. For a bound, |Delta| ≤ sum of s over swapped origins divided by n, so sparse swaps or tiny proposals limit the detectable gain even if per-swap results look large. Declare a precision/coverage threshold and minimum independent issue support before testing. With sparse dates, descriptive outcomes or inconclusive are the honest grades. Specify whether resampling targets a policy for replicated cohorts or the fixed issued decisions; rebuilding a quota in a bootstrap changes the selected cases and requires an explicit cohort estimand.
4. **Use a minimal falsification before scaling the encoder ladder.** First conduct an outcome-free E0 feasibility check reporting eligible same-time issues, usable controls/maps, nonzero vectors, rank resolution, calibration maturity and forecast-available covariate overlap by scale. On the first defensible scale with sufficient support, keep one training-frozen representation, one independently fitted forecast, one candidate generator and identical candidates across F6 and F7; set one c, common calendar/economy splits and a useful-gain/harm criterion before scoring. In a genuinely held-out or explicitly synthetic shifted stratum, compare the matched utility-only selector with F7; include an episode placebo, an informative lead-mismatch control and the flexible predictive-only comparison. One simple synthetic sign-and-geometry negative control can keep maps/geometry fixed while flipping gain by shifting future errors; another can place predictive gain only on prespecified leads. Such a pilot checks identification and detectability, not economic efficacy. Save none of the additional architectures, measures or transport claims as prerequisites for this falsification. If there is no net gain at supported coverage—or improvement also occurs for wrong pairings—keep the appropriate result diagnostic and do not promote the specificity claim. A declared harm tolerance at h1/h4 or for worst-group behavior is needed before calling any native correction safe.
5. **Territorial and economic scope.** The scalar P557–559 identity is exact in percentage points only for consistent populations, definitions and p>0. Eq. (37) correctly compares the effective forecast moves after applying the same locked reconciliation to both candidates without target-period outcomes. Harmonize population universe, period, indicator construction and admissible levels (e.g. 0 ≤ employment ≤ participation ≤ 100), check release timing and use independently observed local targets; reconstructed, anchored or modelled territorial series are not independent ground truth for a model that consumes related inputs. National quarter-level gains cannot be transferred to a city moving-window target or annual department series by unit conversion. H1d still needs outcome-blind calendar balance, indicator equivalence and sensitivity to missingness when comparing fixed triplets (P207–222). H1a still rejects specific fitted nulls, not all continuous processes. H1f’s supported-order conditional claim and finite pilot remain separate.

**Protocol choices versus scientific blockers.** Exact block lengths, matching calipers, tolerable width of gain estimates, calibration grid, preferred forecaster scale, primary c, score ties, reference-bank size and block-bootstrap details can be set in the protocol using only available development data. The data/issue-time cohort definition, joint admissibility law, detection/swap feasibility and interpretation of incremental gain must be fixed before scoring. H1e’s one-quarter endpoint remains unchanged; specify H1g's test family versus H1e and declare which specificity contrasts must survive before a stronger attributed claim.

**Pertinence.** P8 asks “which episode comparisons to report”; P392 distinguishes that scientific question from acting on an accepted analogy. A stable cluster hypothesis and a correction with positive expected value are genuinely different outputs. Applied ML readers can use either robust incremental improvement or a clear null result if it shows when a polished explanation should not drive a decision. No causal labor-market effect or local economic truth follows.

**Novelty against the closest evidence.**

| r05 claim | Source evidence and real distinction |
| --- | --- |
| **H1a / historical pattern learning** (P16, 60, 145–159) | k-Shape uses “a normalized version of the cross-correlation measure” (Pool[6], `10.1145/2723372.2737793`); Boďa et al. already identify “groups of economies with synchronous business cycle characteristics” on Okun trajectories (Pool[1], `10.1057/s41294-026-00286-4`); TS2Vec learns “a robust contextual representation for each timestamp” (Pool[54], `2106.10466`). The application test of short episodes against continuous/shock nulls is distinct; representation learning and a downstream linear probe are not new. |
| **H1b/H1c / conditional explanation and selection** (P17–18, Eqs. 8, 14–15) | GALACTIC targets “the most discriminative segments of the time series” for cluster transitions (Pool[8], `2603.05318`, local ingested §3). Selective coverage already trades accuracy for coverage (Pool[20], `1705.08500`, “trading-off coverage”); the candidate insight is whether pre-gate perturbation selectivity adds value on known query-to-medoid labels, not unsupervised explanations or gating in general. |
| **H1d / comparative labor layers** (P19, Eq. 16) | Boďa et al. already study “labour market flows into and outside the labour force” (Pool[1], same abstract; total quotes below 20 words); Fukui et al. document “female employment” in recovery differences (Pool[28], `10.1257/mac.20200312`). Matched rate-layer evidence is a conditional empirical question specific to the panel. |
| **H1e / whole-path residual corrections** (P20, Eqs. 17–19) | MURECAST already uses “One node-level decision” to control the full vector (Pool[46], `10.3390/sym18091485`; local ingested lines 239–264 and Eq. 15). RATL “retrieves residual trajectories from similar historical contexts” (`2609.03937`); ECHO “dynamically combines the two corrections according to their observed forecasting performance” (`2610.16433`). A common donor vector and selective frozen forecast are precedented. H1e tests this application, not a novel architecture; no source supplies its proposed tolerance. |
| **H1f / order-sensitive assignment audit** (P21, Eqs. 20–25) | TIME addresses “temporal ordering as well as localized windows of influence” (`10.1609/aaai.v36i8.20810`), Voráček–Hein compute “the minimal adversarial perturbation” for prototype geometry (`10.48550/arXiv.2207.07208`), and abstention using “the distance between an instance and its counterfactuals” is precedented (`10.1109/ACCESS.2026.3705102`). The fixed-support order contrast remains a bounded model question, not removal of geometry, and supplies no H1g evidence. |
| **H1g / cross-task alignment for the same correction** (P22, Eqs. 27–35) | The Colombia predecessor’s Figure 13 already reports that the high-relevance sets “exhibit a common set of variables: GPR, RIT, and RS” (Pool[0], `10.3390/computation13050116`, local ingested line 763), so even the comparison of supervised and unsupervised relevance is prior. HRX gives each forecast step “its own importance map” (Pool[48], `2609.12639`; v3 matched-vs-wrong-lead and shared-map tests). PRR finds “predictive relevance and forecast utility are empirically distinct objectives” (Pool[53], `2608.23221`, local abstract and downstream tests). Masood et al. report “the strongest pointwise error ranking” for a confidence score, despite a stronger batch attribution diagnostic in their setting (Pool[58], `10.1007/s44163-026-02012-6`, local Tables 4 and 7). XDeepSpecT “simultaneously partitions features and time instances into co-clusters” (Pool[47], `10.1007/s10489-026-07278-y`) without this independently fitted cross-task gate. Novel-as-far-as-the-pool-reaches is the controlled, episode- and lead-specific **incremental use of agreement** for the same candidate correction, not agreement itself, its visualization, horizon explanation or utility calibration. MURECAST is the strongest end-to-end precedent and utility control, not a source of unemployment results. |
| **Territorial reconciliation** (P550–572, Eqs. 36–37) | NLCR “adjusts forecasts that fail to meet non-linear constraints” (`2510.21249`). The Colombian territorial reconstruction distinguishes records “observed, anchored, reconstructed or modelled” (`2508.12514`). Reconciliation and the accounting identity are controls/transfer conditions, not research novelty or support for the external transfer. |

The 61-record scope includes four newer full-text precedents plus the Colombian full-text anchor. No exact same-proposal alignment gate was located in that bounded evidence. This is not exhaustive priority or a measured advantage. The evidence gate checks quote coverage, not correctness of a design or suitability of a future claim.

**Coherence and adjusted novelty concordance (proposal mode).**

| Claim surface | Concordance and strict later evidence limit |
| --- | --- |
| **Title and introduction** (P2–10) | Accurate for assigning or declining analogues; narrowly describes the original task and does not announce a forecast advance. If H1g becomes central, the abstract/intro proxy should say “whether to use a fixed forecast correction,” not imply causal, interpretation-driven or end-to-end forecasting gains. |
| **H1a–H1d** (P16–19) | E0–E4/E6 and Eqs. (8), (13)–(16) are targeted as stated. Rejection of N0–N2 does not establish universal discreteness; synthetic known error and real response are distinct; observed indicator differences remain associations. |
| **H1e** (P20) | Eq. (17) and E5 concern non-inferiority at h1, with h2–h4/path metrics secondary. An all-fallback policy or legacy OE2 gains cannot prove added correction utility. |
| **H1f** (P21, P292–386) | Conditional sensitivity, then known synthetic assignment loss. Prior order-only results do not transfer to forecast utility or a different gate. |
| **H1g** (P22, P390–548) | Eq. (35) supports the proposed *decision* contrast conditional on feasible cohorts. If it fails, a positive map audit remains description; if it wins only against weak controls or also wins with wrong leads, do not claim specific alignment value. P289 lists E5g while P139 describes H1b/H1c as primary in the earlier section: clarify that the E5g primary endpoint is within H1g, not a replacement for earlier primary comparisons. |
| **External transfer** (P550–572) | P552’s E16 count matches the separate same-fit historic reconstruction. It is not a release-archive count; report it only as companion context. Transfer requires separately scored reconciled predictions, stable eligibility and outcome definitions. Do not present proposed transfer as already observed. |

### 4. Quality

**3/4 — Good.** The policy contrast has a common action vector (P472, P511–540), a valid loss decomposition and actual falsification checks (P546). Confirmatory inference is not yet ready: an as-issued archive, synchronous informative quota cohorts and comparable perturbation support are not established, and estimator capacity needs stronger control. These are concrete feasibility and interpretation limitations, not penalties for missing manuscript pages.

### 5. Clarity

**not-applicable-to-a-proposal.** Scientific ambiguity about cohort, support and inference targets is assessed in Quality instead.

### 6. Significance

**3/4 — Good.** The distinction between “when to act on an accepted analogy” (P392) and assigning the analogy creates a material applied question. Even a credible negative result against a strong utility gate could prevent overinterpreting shared relevance. Real-world breadth is constrained by one forecast system, short histories and unknown issue support.

### 7. Originality

**3/4 — Good, narrowly scoped and provisional.** Cross-task relevance comparison, per-lead attribution, calibrated selective whole-vector correction and reconciliation all precede r05. The interesting addition is the test in P22/P546 of lead-weighted, placebo-adjusted alignment as a decision feature on identical corrections. No credit for priority or performance; lower this rating if a closer existing method or a flexible no-alignment control accounts for the alleged contribution.

### 8. Questions

1. Which audit conditions establish genuinely common admissibility, stable short-window rankings and matched reference balance without treating batch/shared geometry as episode-specific evidence?
2. Under which real decision schedule will held-out economies yield multiple simultaneous eligible cases, nonzero swaps and enough independent issue dates? How will the release/donor ledger certify that comparison?
3. Can F7 improve the prespecified loss and not violate lead-specific harm tolerances against an expressive fixed-proposal F6, and can wrong-episode/wrong-lead controls erase the benefit? These are the clearest tests that could change the verdict.
4. Which separately observed local data and consistent rate definitions allow a reconciled territorial test, with no transfer inferred from modelled targets or the national scalar pilot?

### 9. Limitations

**not-applicable-to-a-proposal.** Scientific and societal scope relevant to this design is addressed above and in field 12.

### 10. Overall

**3/6 — Borderline reject, current proposal design only.** The narrow question and equal-proposal arrangement are worth a bounded pilot. A stronger assessment requires a feasible release-valid, multi-origin comparison and a specificity/utility protocol that can separate genuine lead-aligned value from generic recency, model geometry or a weaker predictive gate. The earlier pilot is not counted for or against H1g. No journal outcome is implied.

### 11. Confidence

**4/5 — Confident but not certain.** Checked the exact proposal, main identities, primary local comparisons and the E16 historical scope; neither ran H1g nor verified existence of its real-time donor/reference archive or performed an exhaustive priority search.

### 12. Ethical concerns

**NO or VERY MINOR ethics concerns only.** The proposed use concerns aggregate labor rates. Distinguish research/reconstructed series from official statistics and report uneven support/abstention by group; an economic analogy, sensitivity map or apparent forecast gain does not justify a causal or policy recommendation.

### 13. Paper Formatting Concerns

**not-applicable-to-a-proposal.** No manuscript formatting/anonymity assessment.

## Outstanding evidence

A review-ready protocol would first lock a common-support issue/release ledger and feasible native/quota comparison, then one fixed-candidate, strong-control falsification of H1g and its specificity. Keep h1 H1e and the H1f pilot distinct, and report prospective or territorial claims only after their separate provenance and support gates pass.
