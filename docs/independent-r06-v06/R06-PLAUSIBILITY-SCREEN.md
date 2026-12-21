# Plausibility Screen — Independent FG-TPL (`r06` / `v06` Draft)

**Date:** 2026-12-20  
**Status:** Provisional screening draft — **awaiting operator acceptance gate** (`.papersmith/plausibility.json` has NOT been overwritten).  
**Pool:** `sota-pool/candidates.json` (**67** resolved entries with verbatim abstracts; 6 new entries added via Asta/arXiv in this pass).  
**Proposal fingerprint:** `docs/independent-r06-v06/r06-proposal.md` (SHA-256: `71d1cd45d70b98fa26e7b7bfbaf7f9269b0457440910d0b6f0adc7654c29080d`).

> **Note on excluded metadata-only entry:** Qu, Timmermann & Zhu (2024), *Comparing forecasting performance with panel data* (`10.1016/j.ijforecast.2023.08.001`, *International Journal of Forecasting* 40(3):918–941), resolved metadata via OpenAlex with `abstract: null`. Per the pool contract, it is **not** added to `candidates.json` and is not quoted below.

> **Note on `atlas.json`:** `sota-pool/atlas.json` still passes `check_atlas.py --pool sota-pool/candidates.json` with 61 drawn systems (553 planets, 79 links). The 6 newly added pool entries (`2201.12886`, `2310.06625`, `2205.13504`, `2211.14730`, `1903.10464`, `2008.00444`) should be drawn by `sota-grapher` once cited in the published `r06` / `v06`.

---

## Independent Idea Statement (for `.papersmith/plausibility.json` upon acceptance)

We investigate whether comparable 4- and 8-quarter unemployment episodes across 28 European, Balkan, and Latin American economies exhibit recurrent, transferable shape patterns once level, seasonality, survey breaks, and shared shock dates are separated from the trajectory. Because clustering assignments and explanations can appear stable while depending on irrelevant quarters or nuisance variation, we propose faithfulness-gated temporal prototype learning (FG-TPL): an observed historical analogy is reported only when perturbing its purportedly decisive segment flips the frozen assignment more often than boundary-compatible matched controls and a budget-matched placebo across disjoint discovery, decision, and audit draws, and the system explicitly abstains with typed refusal reasons otherwise. Secondary extensions audit structural differences across age, education, participation/employment, and duration after matching, evaluate analogy-assisted four-quarter corrections against an independently estimated public-source forecast ladder (pooled direct ridge `F0`, Elastic Net, GP, MLP, N-HiTS, TFT, and iTransformer), and compare episode-level explanation alignment (`F6` vs. `F7`) and directed source-country contributions without borrowing weights, forecasts, or eligibility lists from any unpublished companion study.

---

## Graded Claims (Provisional — Abstract-Level Screening)

### 1. Core `H1b` / `H1c` — Gating selective analogy *reporting* on independent perturbation selectivity (decisive vs. matched control vs. placebo)
- **Grade:** `provisional-novel` (narrow wedge; requires disciplined framing against adjacent 2026 papers).
- **Evidence:**
  - `GALACTIC` (`2603.05318`, 2026) introduces unified local/global counterfactuals for clustering, not selective abstention gated on an independent perturbation-vs.-placebo audit:
    > "This paper introduces GALACTIC, the first unified framework to bridge local and global counterfactual explainability for unsupervised time-series clustering."
  - `Explanation audits` (`10.1007/s44163-026-02012-6`, 2026) studies tabular shortcut reversals and separates pointwise uncertainty from batch-level explanation audits, noting:
    > "confidence-derived scores are effective for pointwise screening, whereas group-aware explanation audits provide complementary evidence about stable but incorrect feature reliance."
  - **Gap that survives:** neither paper evaluates a **per-episode selective reporting gate** for cross-country time-series prototype analogies conditioned on disjoint discovery/gate/audit block perturbations against boundary-compatible matched controls and a budget-matched random selector placebo (`B7` vs. `B4`, `B5`, placebo).

### 2. Core `H1a` — Transferable unemployment shapes vs. continuous recovery and nuisance nulls
- **Grade:** `provisional-tension`
- **Evidence:**
  - Clustering benchmarks and stability criteria are well established; the tension is whether discrete unemployment episode *types* exist beyond continuous proportional recovery or shared shock dates. Our independent protocol therefore explicitly tests `N0` (autocorrelated noise), `N1` (continuous proportional recovery), and `N2` (shared factor/common shock) rather than assuming discrete clusters.

### 3. Secondary `H1e` — Using retrieved historical analogues / residuals to correct a frozen forecaster
- **Grade:** `provisional-known` (mechanism) / `provisional-tension` (when calibrated for macroeconomic panels)
- **Evidence:**
  - `ECHO` (`2610.16433`, 2026):
    > "historical analogues reveal how similar contexts evolved, while past forecast errors reveal a TSFM's characteristic deviations in the target domain."
  - `RATL` (`2609.03937`, 2026):
    > "RATL freezes a base forecaster to construct retrieval keys and turns its historical forecast residuals into a train-only memory specific to that base model."
  - `MURECAST` (`10.3390/sym18091485`, 2026):
    > "Non-beneficial corrections represented 17–26% of accepted proposals versus 41–48% of all valid proposals."
  - `PRR` (`2608.23221`, 2026):
    > "These results show that predictive relevance and forecast utility are empirically distinct objectives."
  - **Implication for `r06`:** residual-retrieval correction **cannot** be claimed as a new algorithm. In `r06` it is properly downgraded to a **secondary, non-circular utility check** (`H1e` / `H1g`) comparing `F5` against internal `F0` and `F6` against `F7` at equal quota.

### 4. Secondary `H1g` — Horizon-resolved attribution & episode alignment between assignment and forecasting
- **Grade:** `provisional-tension` (close precedent in `HRX` and `PRR`)
- **Evidence:**
  - `HRX` (`2609.12639`, 2026):
    > "Horizon-Resolved eXplanation (HRX), which adds a horizon axis to the explanation, so that every forecast step receives its own importance map."
  - `PRR` (`2608.23221`, 2026):
    > "Downstream effects are heterogeneous, and calibration primarily reduces harmful retrieval use rather than making improved retrieval universally beneficial."
  - **Implication for `r06`:** `H1g` must clearly credit `HRX` for horizon-resolved attribution and `MURECAST` for calibrated utility activation; `r06`'s testable claim is strictly whether **agreement** (`T_i`) between an *unsupervised* assignment map and a *separate* forecaster's lead-response map adds decision value beyond `F6` at equal coverage.

### 5. Secondary `E5` ladder — Global vs. local forecasting, direct linear controls, N-HiTS, TFT, iTransformer, and dependent-feature Shapley
- **Grade:** `provisional-known` (adopted as controlled public-source benchmarks, zero novelty claimed)
- **Evidence:**
  - `Montero-Manso & Hyndman` (`2008.00444`, 2020):
    > "global linear models can provide competitive accuracy with two orders of magnitude fewer parameters than local methods."
  - `LTSF-Linear` (`2205.13504`, 2022):
    > "LTSF-Linear surprisingly outperforms existing sophisticated Transformer-based LTSF models in all cases, and often by a large margin."
  - `N-HiTS` (`2201.12886`, 2022):
    > "NHITS provides an average accuracy improvement of almost 20% over the latest Transformer architectures while reducing the computation time by an order of magnitude (50 times)."
  - `PatchTST` (`2211.14730`, 2022):
    > "segmentation of time series into subseries-level patches which are served as input tokens to Transformer; (ii) channel-independence where each channel contains a single univariate time series that shares the same embedding and Transformer weights across all the series."
  - `iTransformer` (`2310.06625`, 2023):
    > "the time points of individual series are embedded into variate tokens which are utilized by the attention mechanism to capture multivariate correlations"
  - `Aas et al.` (`1903.10464`, 2019):
    > "We extend the Kernel SHAP method to handle dependent features."
    > "We also propose a method for aggregating individual Shapley values, such that the prediction can be explained by groups of dependent variables."
  - `ProtoTS` (`2509.23159`, 2025):
    > "ProtoTS computes instance-prototype similarity based on a denoised representation that preserves abundant heterogeneous information."
  - `Pérez-Rosero et al.` (`10.3390/computation13050116`, 2025):
    > "we used a Local Biplot technique from the widely recognized Uniform Manifold Approximation and Projection (UMAP) method along with local affine transformations as an unsupervised representation of non-stationary and non-linear data patterns"
    > "A Gaussian Processes regressor with kernel-based feature relevance analysis is coupled as a supervised counterpart for both unemployment rate prediction and input feature importance analysis."

---

## Ranked Top 5 References for Ingestion / Full-Text Verification

1. **`2603.05318` — GALACTIC (2026):** closest clustering-counterfactual baseline (`B9` inspiration); must verify exact objective, budget, and whether any abstention or independent audit is evaluated.
2. **`10.3390/sym18091485` — MURECAST (2026):** closest calibrated residual-correction utility baseline (`F6` inspiration); confirm exact calibration split and non-beneficial risk metric.
3. **`2608.23221` — PRR (2026):** establishes that predictive relevance and forecast utility diverge; directly informs `H1e`/`H1g` scope and trust calibration.
4. **`2609.12639` — HRX (2026):** closest horizon-resolved explanation framework; verify faithfulness evaluation protocol vs. `E5g` block edits.
5. **`2610.16433` — ECHO (2026):** directly combines historical analogues and past forecast errors to correct black-box forecasts; must verify how it differs from `F5`'s gated, non-learned donor rule and `B7` audit. *(Note: `10.3390/computation13050116` is already ingested locally as the Colombian benchmark and `10.1007/s44163-026-02012-6` anchors the explanation-audit motivation.)*

---

## Closing Assessment

The independent `r06` / `v06` framing is **scientifically plausible only if its novelty claim stays tightly anchored on `H1b` and `H1c`**: deciding when to **report or decline a cross-country unemployment analogy** via an independent, budget-matched perturbation-selectivity audit (decisive vs. matched control vs. placebo) before any forecast correction is applied. Adjacent 2025–2026 works (`ECHO`, `RATL`, `MURECAST`, `PRR`, `HRX`, `ProtoTS`, `GALACTIC`) already cover residual retrieval, prototype forecasting, clustering counterfactuals, and horizon-resolved attribution in isolation; claiming novelty over those components would fail review. The decoupled `E5` ladder (`F0` ridge, Elastic Net, GP, MLP, N-HiTS, TFT, iTransformer) plus `Aas et al.`-style conditional group attribution and Eqs. `(38)`–`(39)` strengthen `r06` as a rigorous, self-contained evaluation without relying on unpublished `PSANH` outputs — provided the co-primary concept study (`E0`–`E3`) remains cleanly separated from secondary extensions (`E4`, `E5`, `E5g`, `H1f`).

---

## Acceptance Gate (Human Stop)

Before writing `.papersmith/plausibility.json` or publishing `r06` into PaperSmith's managed `proposals/` lineage, please confirm:
1. Do you accept this graded reading and the ranked **Top 5** list?
2. Should we proceed to publish **`r06`** (with `r06.sky.json`, `r06.graph.html`, `idea_sync.py`, updated `model_spec.json`, `citations.json`, and `sota-grapher` drawing the 6 new pool entries) and/or build the **synthetic `E3` concept-experiment runner** in `implementations/fg-tpl`?
