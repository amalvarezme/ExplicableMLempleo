# When unemployment episodes do not transfer

**Status:** pre-acceptance research design. No paper-type agreement, managed proposal,
approved protocol, or new experiment. This sharpens the
[initial plan](INITIAL-PLAN.md); it does not replace the published Colombian result.

## What we can reuse

| Evidence | Use now | Do not infer |
| --- | --- | --- |
| [Pérez-Rosero et al. (2025)](https://doi.org/10.3390/computation13050116): local biplots, UMAP and K-means, with a separate GP forecasting branch, for Colombia | Use its representation as the closest methodological comparator; reuse the idea of localized explanations | The Colombian study did not validate assignment to an unseen country or an unseen shock |
| [Thesis country adaptation](https://github.com/manrriman/Tesis-PHD/blob/b3bc4d7/country-notebook-summary.md#L22): separate observed-target persistence, ridge and fixed GP exploratory fits | Persistence had strictly lower MAE than GP in 36/36 and ridge in 33/36 comparable country × horizon × window cells. Reuse these simple controls and country-wise traceability | The cells are dependent; this is not a significance test, vintage-safe forecasting result, or evidence of clusters |
| [Separate thesis notebook](https://github.com/manrriman/Tesis-PHD/blob/b3bc4d7/Verificacion_Objetivos_1_2_3_Tesis.ipynb): nine-country effective-rate forecast | Reuse only its list of candidate countries and a record of what to avoid | Do not use the interpolated target, full-country imputation, or two-sided trend as real-time features or labels |
| [Local coverage inventory](data-coverage.csv) | Audit Colombia, Chile and Mexico first; admit a replication country only after checking its source | A filled monthly cell is not proof of a comparable monthly observation |

Reproduce the published biplot branch only when its exact inputs are available.
Otherwise name the matched UMAP + clustering implementation an adaptation.
Forecasting is optional external validation, not the training objective or the
source of assignments. This project does not use Hamiltonians.

## Problem tree

- **Root problem:** an episode assigned confidently to a cluster can be a bad
  analogy for a labor analyst comparing an unfamiliar country or period.
  - **Measurement:** source changes, annual interpolation and irregular missingness
    can imitate labor dynamics.
  - **False generalization:** country-level scale, a common shock date and serial
    dependence can make a visually clean cluster easy to rediscover without
    learning a transferable shape.
  - **False assurance:** distance to a prototype can be small even if a local
    explanation relies on the wrong three months or on a reporting artifact.
- **Consequence:** an apparent match can conceal how persistence or recovery differs.
  Abstaining with a specific reason can be more useful than forcing an analogy.

## Provisional contribution and pillars

**Hypothesis:** among comparable 12-month unemployment-rate episodes, adding an
explanation-sensitivity check to a distance-margin gate reduces wrong analogies
at the same assignment coverage in new countries and periods. A useful result
requires both an honest account of what was omitted and a benchmark against
a continuous recovery family. No claim of novel clustering, shapelets, or
cross-country unemployment trajectories in general.

1. **Measurement and transport.** Freeze country, frequency, provider, definition,
   adjustment, breaks, provenance and observation masks before scoring. Start
   with the national rate alone. Use disjoint year-length windows for primary
   inference; embargo shared months across splits. Keep a complete calendar
   shock block out of all development when assessing shock generalization.
   Report future same-country and unseen-country evaluations separately, plus
   their intersection where supported. Do not mark nine countries eligible
   until sources are audited; retain separately native quarterly data if useful.
2. **Prototypes versus continuous dynamics.** Compare predeclared shape features
   and transparent medoids with UMAP plus the same assignment rules.
   Compare both with a pooled continuous amplitude/decay reference and with
   single-regime autocorrelated surrogates that preserve missingness/seasonality.
   A simple recession-recovery pattern alone is already established in prior work.
   If discrete types add no robust value, report a continuous spectrum instead.
3. **Explanations that affect the decision.** For each episode show the medoid,
   nearest alternative, distance margin, and the contributions from contiguous
   parts of the window that distinguish the two. Compare always-assign,
   margin-only, margin-plus-assignment-stability, and margin-plus-explanation
   (no new encoder required).
   Freeze gates on development. Report coverage, reasons for refusal, and
   fidelity on separately drawn evaluation perturbations; test known segments
   and known confounders on synthetic data. A wide margin is not an economic label.

## Minimal, falsifiable proof of concept

| Gate | Cheapest test and matched comparison | Reading |
| --- | --- | --- |
| E0: refuse untraceable data | Derive an observation-only country/calendar manifest and count disjoint eligible windows before spending on models. Keep country and source flags for audit, not clustering. | If too few independent paths or shock blocks remain, restrict the empirical claim to a descriptive comparison. |
| E1: detect false clusters | Generate synthetic paths with known temporary and persistent shocks, and a separate no-types continuous amplitude/decay generator. Cross nuisance factors (country scale, missing blocks, calendar shocks) with latent shape. Split by simulated country/path family, not individual windows. | At a development-frozen coverage grid (e.g. 50%, 70%, 90%, with unreachable levels labeled), matched coverage risk and segment recovery must improve over margin-only without creating apparent types in the null. |
| E2: test transfer and fidelity | Run transparent medoids first; freeze labels by medoid matching on development only. Compare with the base-paper adaptation and continuous recovery controls. On independent real evaluation windows use same-length, boundary-compatible block replacements: shape-preserving changes versus changes aimed at the purported decisive segment; include equally plausible random blocks. | Real-data perturbation is a test of model faithfulness, not ground truth for a regime. Report assignment-change curves at matched coverage, retained and rejected episodes, country-block uncertainty and sensitivity without common shock dates. |
| E3: optional deep challenger | Add one small masked temporal encoder only if E1–E2 uncover a concrete failure of the classical representation. Hold windows, gate and budget fixed. | Promote it only if a prespecified gain survives the same country/time blocks without worse explanation fidelity or materially less coverage. |

On the synthetic test, score accepted assignments against known generating types
with a label mapping fixed on development, and known-segment recovery against the
injected support. On real data there are no authoritative types. Use consistent
assignment under shape-preserving transformations and selective sensitivity to
comparably sized, plausible targeted interventions in the observations as
separate quantities. Use independent perturbation draws for calibrating the gate
and evaluating it; do not validate a check with the exact perturbations it used
to score an assignment.

**Optional application check:** ask whether month-1 to month-3 behavior after the
window differs for the proposed analogues, using a future outcome never used to
form the groups. Compare with last value, ridge and GP trained on identical
information and with continuous recovery features. This is a secondary test of
usefulness, not a new forecasting claim. No evidence yet that any cluster is
causal, corresponds to a policy effect, or is globally portable.

## Nearest prior art

- [The Inexorable Recoveries of Unemployment](https://doi.org/10.1016/j.jmoneco.2022.06.003):
  trajectory similarity and a strong continuous recovery baseline.
- [Time-series clustering of Okun coefficients in 38 countries](https://doi.org/10.1057/s41294-026-00286-4):
  multinational trajectory comparison is established; their unit and outcome
  differ from a frozen unemployment-rate episode assignment.
- [Constrained DTW preserving shapelets for explainable time-series clustering](https://www.sciencedirect.com/science/article/abs/pii/S0031320323005022):
  establishes shapelet explanations and out-of-sample representation. It is a
  comparator for explanation design, not evidence for this gate in this application.

- [GALACTIC](https://arxiv.org/abs/2603.05318): generates local and global
  counterfactual explanations of unsupervised time-series assignments. Neither
  temporal counterfactual explanations nor plausible perturbations are novel
  by themselves. The test here is the added value of *checking* an explanation
  before making an assignment, at matched coverage under country/time shift.

These are challenge references for the design, not a first-use claim. See the
[provisional plausibility readback](PLAUSIBILITY-READBACK.md) for coverage and limits.
