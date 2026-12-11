# Explainable unemployment patterns across countries
**Initial research plan — exploratory.** This is a separate Smith experimental
workspace. It studies clustering, not forecasting; it does not use Hamiltonians,
Pontryagin conditions, or structural economic equations.

## Scientific question and lineage

Countries with different average unemployment may experience similar trajectories
of deterioration, persistence, or recovery. Conversely, apparent similarity
can arise solely from seasonality, shared calendar dates, survey changes,
missingness, or the scale of a country's rate. Can a model find recurrent
patterns in comparable **country–time windows**, and show which observations
within each window support the assignment?

The direct baseline is [Pérez-Rosero et al. (2025), Computation 13(5), 116](https://doi.org/10.3390/computation13050116).
It combined UMAP local biplots and K-means for interpretative clustering
with a separate Gaussian-process regression and kernel-relevance analysis.
The published Colombia dataset has 228 observations and seven variables;
its [public source repository](https://github.com/UN-GCPDS/Unemployment-Rate-Prediction)
is distinct from the thesis and the multinational panel. The doctoral proposal
*Socially Informed Constraint-Regularized Deep Learning for Labor Market
Prediction* by Diego Alejandro Manrique Cabezas incorporates this UMAP+biplot/GP
pipeline as its initial empirical approximation (`Documento PhD(C).tex`,
abstract lines 216–219, experimental setup lines 2860–2871, Academic Products
line 3765; local thesis checkout `economiaDiego`, baseline commit `b3bc4d7`).
This does not imply that the full constrained architecture was validated.

**Candidate contribution, not priority claim:** transfer the interpretive
clustering component to unemployment episodes across countries, explicitly
test whether patterns survive time and country holdouts, and validate each
explanation against measurable changes in cluster membership. UMAP, K-means,
inter-country clustering, and shapelet explanations are all precedented:
see [Unemployment Clusters Across European Regions and Countries](https://eprints.lse.ac.uk/20211/1/Unemployment_Clusters_Across_European_Regions_and_Countries.pdf),
the [time-series clustering benchmark](https://doi.org/10.1016/j.mlwa.2020.100001),
and [constrained-DTW shapelet explanations](https://www.sciencedirect.com/science/article/abs/pii/S0031320323005022).
A literature audit specifically on transferable cross-country episode
explanations remains an early phase; a new application alone is not enough.

## Data gate

- The available monthly candidate panel is byte-identical in the thesis and
  the Hamiltonian workspace; source SHA-256
  `e232f98832fe858f2b0a7244a9dc65f63cb351d02bba95ac461da9437ea6fe91`.
  The source CSV was not copied. See [local availability counts](data-coverage.csv).
  Populated cells and calendar runs are **not** proof of measured source
  frequency, geographic coverage, survey comparability, or observation vintages.
- Colombia, Chile, and Mexico are the initial Latin American core. Peru,
  North Macedonia, and Albania have enough populated rate rows to audit next
  as potential replications. Bosnia and Herzegovina, Montenegro, and Serbia
  remain candidate temporal or external stress checks until coverage and
  frequency are defensible. If a source is quarterly, make a separate
  four-quarter analysis with harmonized peers; do not spread quarterly or
  annual values across months. Countries are not independent enough to treat
  all time windows as independent samples.
- For every admitted series record the provider, original unit and frequency,
  adjustment and break flags, period and vintage where known, and terms of use.
  Exclude rows that cannot be traced; keep suspected imputation out of the
  primary analysis until provenance is clear. Do not use annual variables
  duplicated monthly, derived vacancy/separation proxies, IDs, absolute
  calendar date, or source flags as primary clustering features.
- Begin with unemployment rate shape over a 12-month window (6 and 18 months
  in sensitivity) and predeclared features: net change, peak displacement,
  timing, volatility, and recovery slope where identifiable. Compare shape
  only (past-only country centering/scaling) with a separate level-inclusive
  analysis. Add participation and inflation as a matched monthly extension
  only after checking comparable frequency, origin and release lag; do not
  require industrial production for all countries. Duration distributions are
  a separate optional view; never assume the same clocks across countries.

## Experimental ladder

| Phase | Design and baseline | Validation or stop |
|---|---|---|
| E0 — Source replay | Reproduce the paper's SVD/UMAP local-biplot + K-means descriptive branch on the original Colombia workbook when exact inputs are accessible. Keep GP as an acknowledged forecasting ancestor, not a clusterer. | Record original code/data/versions and reproduce only what is supported. Report a provenance gap instead of calling the multinational panel a replication. |
| E1 — Controlled toyset | Simulate independent country paths with equal shapes but different baselines, shock-and-recovery versus persistent rise, phase shifts, survey break artifacts, structured missingness, and a no-cluster null. | Score adjusted Rand index only where labels truly exist; verify no clusters are asserted solely from country/calendar or missingness and that the explanation recovers the injected discriminating segment. Freeze seeds, labels, and matched test paths. |
| E2 — Classical benchmark | Compare robust features + K-medoids/K-means, PCA/UMAP + the same clustering assignment rule, and constrained DTW + K-medoids. Use UMAP biplots as comparator/visual diagnostic, never two-dimensional appearance alone as validation. | Fit transforms and prototypes on training windows only. Compare stability on the same future and held-out-country windows; scan a small K grid on development only. Require recurrence in multiple countries/periods and benchmark against null surrogates preserving within-country autocorrelation when feasible. |
| E3 — Deep challenger | Small masked 1D convolutional autoencoder, pooled across eligible countries, followed by the same medoid rule; compare on identical rows/features and split. No Transformer initially. | Only promote deep ML if stability improves or assignment ambiguity falls without worse explanation fidelity. If blocks are scarce or improvement is not robust, the classical result is primary. |
| E4 — Faithful XAI | Show real medoid episodes, margin to nearest alternative, and the lags or feature groups driving that margin. Compare local biplots to block perturbation and a sparse surrogate; perturb with plausible contiguous replacements and test random blocks as control. | Report held-out surrogate fidelity, rank stability, assignment flip under plausible perturbation, and an abstention threshold calibrated on development. Never call a cluster cause, policy effect, or official labor-market regime. |

## Temporal and country checks

Record the full pilot set of eligible dates before scoring; favor disjoint
windows for main uncertainty and forbid shared months across fit/test.
Candidate division, subject to audited support: learn on pre-2017 windows,
development 2017–2019, pandemic as a separately frozen stress block,
and later observations as held-out time; hold out one admissible country
in turn, with Colombia a required named evaluation. Fix preprocessing on
training only; for a new country use a separately available historical
calibration period or a predeclared shape-only within-window rule, and label
these as distinct settings. Balance country contribution and resample
time blocks rather than treating overlapping rows as iid. Report stability
(e.g. paired ARI on common assigned cases), coverage of confident
assignments, country/time/missingness diagnostic predictability, and quality
of explanations; use silhouette as secondary evidence. Assess whether the
conclusion survives excluding common shock dates and country-level scale,
not merely whether colored clusters look clean.

**First deliverable:** a provenance and observation mask by country, then a
leakage-safe classical prototype atlas with representative windows before any
expensive model. No models were run while creating this plan.
