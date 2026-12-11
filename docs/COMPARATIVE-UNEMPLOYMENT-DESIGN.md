# Common shapes, different recoveries
## Explainable comparison and forecasting of unemployment episodes

**Prospective research design.** No experiment has been run, no policy effect
has been identified, and no managed Smith proposal or protocol is accepted.
This advances the [episode-transfer design](EPISODE-TRANSFER-DESIGN.md).

## Question and contribution

When do different countries experience comparable unemployment episodes, which
parts of the trajectories make them comparable, and what do the similarities
or differences tell us about global shocks, policy context and macroeconomic
explanations? Can a forecast that borrows from comparable *past* episodes remain
competitive with simple national forecasts?

The unit is a **country–period episode**, not a country. Compare the same
world event across countries *and* similar patterns at different dates.
Seek recurrent groups where the evidence supports them; otherwise return
defensible pairs, or explicitly report no analogue. Compare **shape** separately
from level, amplitude and calendar timing: similar shapes need not imply
similar labor markets or equally severe shocks.

The [Colombian base paper](https://doi.org/10.3390/computation13050116) supplies a
local-biplot/UMAP comparator and a separate Gaussian-process forecasting
reference. The [thesis adaptation](https://github.com/manrriman/Tesis-PHD/blob/b3bc4d7/country-notebook-summary.md#L22)
justifies cheap controls: persistence beat the fixed GP in 36/36 reported
comparisons (dependent retrospective cells, not evidence of transfer). Neither
paper establishes comparable episodes across countries. The contribution to test
is a **reusable, auditable comparison** whose explanations are faithful, whose
economic contrasts have observable diagnostics, and whose forecasting usefulness
is evaluated independently. Neither [temporal counterfactuals](https://arxiv.org/abs/2603.05318)
nor cross-country trajectory clustering are first-use claims.

## Problem tree

- **Root:** countries with similar unemployment headlines may exhibit very
  different deterioration and recovery; different countries or dates may also
  exhibit genuinely similar episodes.
  - **Measurement:** incompatible survey definitions, seasonal adjustment,
    rolling-quarter estimates, missing releases and methodological breaks can
    manufacture similarity.
  - **Identification:** a common shock, a national seasonal pattern, and a
    durable response can yield the same cluster. A policy starts amid the same
    economic changes it tries to address, so timing is not evidence of impact.
  - **Explanation:** an embedding can show a visually convincing group without
    revealing whether onset, peak, persistence, recovery or a reporting gap
    drove a particular assignment.
  - **Prediction:** a full episode is visible only retrospectively. Using its
    eventual peak, a future covariate or an unavailable data revision in a
    forecast would overstate usefulness.
- **Consequence:** misleading analogies, overconfident policy comparisons, and
  forecasts that do not survive new countries, dates or releases.

## Pillars and hypotheses

| Pillar | Testable hypothesis | Evidence against it |
| --- | --- | --- |
| **P1. Comparable episodes and faithful explanations.** Transparent prototypes, explicit refusals, country/time transfer. | **H1:** After controlling for scale, seasonality and shared dates, the same shape patterns or individual analogues can be recovered in held-out countries and calendar blocks more reliably than with a continuous recovery reference or a nuisance-only null. The months identified as decisive alter assignments more than matched control perturbations at equal coverage. | Patterns disappear when all copies of a global shock are held out; nearest analogues match country/date more than shape; random or non-decisive blocks explain the assignment as well. Report pairwise cases or no transferable pattern, not forced clusters. |
| **P2. Economic and policy contrasts.** Interpret frozen assignments with external evidence. | **H2:** Within comparable episodes, larger contemporaneous or lagged output contractions tend to align with larger increases in unemployment (an Okun-type relationship, with country-specific sensitivity). Some apparent slow-recovery types should collapse into a continuous decay benchmark once size and onset are aligned. | No consistent relationship with comparable output data or the continuous recovery benchmark explains the shape differences. Report non-conforming episodes; neither result proves a structural mechanism or policy effect. |
| **P3. Acceptable prediction when only the past is visible.** Use a comparable episode only when it is known at the forecast origin. | **H3:** A transparent analogue-assisted three-month forecast is no materially worse than the strongest development-selected benchmark on untouched releases. There is a separate, stronger claim of added predictive value only if it also beats the same model without analogue information. | It falls outside the prespecified error tolerance, cannot be scored on reliable releases, or improves only cases chosen after looking at outcomes. In those settings use the benchmark and keep the finding descriptive. |

## Contrast design

1. **Shared shock, different positions.** Start with March 2020 as a common
   calendar anchor, based on the [WHO statement](https://www.who.int/news-room/speeches/item/who-director-general-s-opening-remarks-at-the-media-briefing-on-covid-19---11-march-2020).
   It is not each country's onset date or a uniform treatment. Compare onset
   lag, peak rise and time to recovery; keep an entire pandemic block out of
   development for cross-date transfer. Include a non-pandemic held-out block
   fixed before fitting, and analogous episodes from other dates.
2. **Policy comparison, not policy attribution.** Once the episode assignments
   are frozen, add a sourced policy chronology. Start with Chile's contract
   suspension/reduced-hours program and Colombia's formal-employment support
   program (PAEF), documented in the [OECD policy inventory](https://www.oecd.org/content/dam/oecd/en/publications/reports/2021/07/oecd-employment-outlook-2021_e81ed73a/5a700c4b-en.pdf#page=142).
   Record separately announcement, implementation and uptake, plus eligibility
   and coverage when available; mark unknowns, not zeroes. Compare windows
   aligned both on the world event and on local onset. Where the question is
   about subsequent divergence, match only on pre-policy histories and do
   not let the later unemployment path select the comparison. Report
   concurrent policies, participation, informality and survey changes if measured.
   A matched shape or difference is not a counterfactual; do not rank policies
   by causal effectiveness without a separately identified design.
3. **Competing economic accounts.** At native quarterly frequency, compare
   changes in unemployment with real output growth using an Okun-style
   benchmark with country-specific slopes, retaining residual discrepancies
   rather than forcing a single slope. Compare episode paths with a continuous
   mean-reverting recovery reference, allowing recovery speed to vary.
   [Ball, Leigh and Loungani](https://www.nber.org/papers/w18668) and
   [Hall and Kudlyak](https://doi.org/10.1016/j.jmoneco.2022.06.003) motivate
   these benchmarks, not assumptions that must hold in every country.
   A persistent deviation is an empirical pattern, not proof of hysteresis.
   Do not fit a vacancy/matching mechanism without separately observed flows.

## Proof of concept — designed, not run

| Step | Minimum experiment | Advance or stop |
| --- | --- | --- |
| **E0: Admit data.** | Start with Colombia, Chile and Mexico, on national total unemployment. Build a source/release manifest (period, publication date, vintage, coverage, age definition, adjustment, frequency, break, observation mask). Add other countries only after the same audit. Interpolation or uncertain monthly values are not training labels. Rolling-quarter figures are not independent monthly rates; if needed, use non-overlapping native quarters in a separate comparison. | Need auditable observations and supported country/time blocks. If only two countries qualify, describe that pair; if fewer qualify, stop cross-country inference. Without release dates a revised-data study is retrospective, not real-time. |
| **E1: Synthetic sanity check.** | Use simulated countries with independently varied shape, scale, baseline and seasonality: sharp-rise/fast-recovery, persistent rise, delayed rise, a common-date shock and a no-types continuous recovery null. Add survey-break and missing-block nuisances. Separate synthetic train, development and test by country/path generator and shared calendar shocks. Compare known type recovery, known decisive-month recovery and false matches at fixed coverage. | No empirical clustering claim if the method cannot reject the nuisance-only and no-types nulls. |
| **E2: Frozen empirical comparison.** | Use 12 observed months as the initial shape window. Compare robust shape features and K-medoids with a matched UMAP/biplot adaptation, a continuous recovery baseline and a model-free nearest-episode rule. Fit scaling and prototypes on training only, choose gates and models on development only, and use disjoint country–calendar blocks with an embargo for shared input months and target horizons. Compare one same-shock and one cross-date analogue card, and require candidate groups to recur in more than one country and non-overlapping calendar block. | Report explanations and matched control perturbations for accepted matches, plus exclusion reasons and coverage. If there is no supported grouping, publish well-supported pairs or explicit abstentions. |
| **E3: Forecast usefulness.** | At each monthly origin t, use only releases known by t to find neighbours with observed continuations already available by t. Predict the observed headline rate at t+3. Compare persistence, seasonal naïve and ridge (GP only as a bounded lineage check), plus the same ridge features with and without a historical-analogue continuation. Use rolling origins, labels matured by each training cutoff, and separate held-out-country and held-out-time results. | Provisional adequacy rule: upper one-sided 95% paired block interval for the equal-country mean MAE difference vs the strongest preselected benchmark must be below +0.10 percentage points; freeze that decision margin with the investigators before opening test results. Report country-level MAE, coverage of the analogue gate, and all-origin performance with benchmark fallback. If the blocks cannot support an interval or the margin fails, do not claim adequacy. |

In E2, freeze distances and threshold choices without the policy labels. Each
analogue card should display the two observed trajectories, level and change
in percentage points, matched periods, the strongest alternative, the months
that support the decision, and the conditions under which the assignment flips.
Show an abstention example as a first-class output. In E3, keep the forecast
analogue search separate from retrospective complete-episode matching.
[Forecast evaluation guidance](https://doi.org/10.1007/s10618-022-00894-5)
motivates the dated data and partition guards. No larger neural model is
needed for the first proof of concept.

**PoC deliverables:** source and exclusion manifest; frozen split/threshold
record; synthetic sanity report; two comparison cards plus a refusal card;
three-month paired forecast table with simple references. No raw data or
unverified model results are part of this design commit. The
[earlier Smith readback](PLAUSIBILITY-READBACK.md) is prior screening for a
narrower idea, not acceptance of this reframing.
