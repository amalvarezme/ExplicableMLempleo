# `G-EXP-POC` Readiness Packet — FG-TPL (`r09` / `v10`)

**Prepared:** 2026-12-21  
**Paper type:** Applied AI (`paper_type: applied-ai`, `contribution_type: Use-Inspired 96/100` on `r09`).  
**Gate status:** **OPEN — requires explicit operator approval** (no real-data training, no sealed `shift` panel opened, no remote launch, no git commit).

## 1. Authoritative Managed Lineage (Verified & Independent)

- **Proposal:** [`research-concept-faithfulness-gated-temporal-prototype-learning-r09.md`](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r09.md)
  - SHA-256: `d7e7774ad273e3dfe143bdd7fa7ea49e6b6ca310c36bec872c7617d7e1796813`
  - Contiguous `\tag{1..42}`; **`0` hits** of `psanh|hamiltonian|\boe2\b`; `COMMITTED` / `PASS` / `PASS`.
  - Graph: [`r09.graph.html`](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r09.graph.html) (`64 systems, 587 planets, 121 links`).
- **Experiments protocol:** [`experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v10.md`](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v10.md)
  - SHA-256: `30ac48a23593cfc1e2a2f5424ed50bc235c3c51c31a1a960292ece577d09fb28`
  - Bound to `r09` SHA-256; `COMMITTED` / `PASS` / `PASS`; `0` lost atoms; `0` source conflicts.
  - Key updates through `v10`: `B7+B5` (`v07`), `identity` + `MaskedTransformer` primary configs (`v07–v08`), `event_aligned` vs `stride4_all` (`v09`), continuous margin-drop `B7_margin+B5_M` + Option A `B7_margin_null` (`v09`), and held-out Euclidean `silhouette` primary `H1a` statistic with `B = 999` null library + `discrete = 8` panels sizing (`v10`).
- **Citations & Board:** `.papersmith/citations.json` **`ok: true` (`69/69`, `owed: []`)**; `smith atlas coverage`: `complete: true` (`49` cited, `0` undrawn); `smith ui --refresh-only`: `Phase 5 · 4 of 11 phases passed; 0 of 6 gates passed` (**`5.6` cleared**).

## 2. Datasets (`5.6` Complete)

| Slug | Role | License | QC | Prepared | Scope / Constraint |
|---|---|---|---|---|---|
| `fg-tpl-toy` | `toy` | synthetic (`seed = 1701`) | — | n/a | `224` rows (`28 × 8`), fast smoke checks |
| `oe1-ilostat-quarterly` | `full` | `CC-BY-4.0` (`allowed`) | `warn` (aux missingness; `une15` `0` missing) | `v1` (`splits.json`, `sha256: 2068f33f...`) | `2,712 × 22`, `28` economies, `2000Q1–2026Q3`; exact SHA match with `hamiltonianEconomia` |
| `oe1-eurostat-breaks` | `full` | `overridden` | `warn` | `false` | Local academic retrospective break inspection only (`MKD/MNE/SRB`); **no upload, redistribution, or training** |

## 3. Verified Synthetic Proof-of-Concept Evidence (`implementations/fg-tpl`)

- **Core tests:** `pytest -q` → **`121 passed, 1 skipped`** (plus `test_comparators.py`: `3 passed`, `test_e1_power_check.py`: `2 passed`).
- **Algebraic contracts:** `r07` Eqs. `(18, 19, 29–32, 36, 38, 39)` and `r09` Eqs. `(40–42)` verified to `1e-12` (`test_r07_contracts.py`, `test_r09_contracts.py`).
- **`B_i^cond` vs. full-refit `B_i` (`e3-r200-local`, `40/40` shards, `R = 200`):** confirmed `B_i^cond` overestimates `B_i` by `+0.224` to `+0.257` on `MaskedTransformer` (`ρ = 0.408–0.521`), validating full-refit `B_i` requirement.
- **Zero-flip certainty paradox (`e1-e3-event-aligned` → `e3-margin-drop-v1`):**
  - Hard-flip `F_i` collapses to `0` on `68.4%` (`identity`) and `28.4%` (`transformer`), giving `ρ(F_i, M_i) = −0.650 / −0.497`.
  - Continuous `ΔM_i` eliminates the degeneracy (`ρ(ΔM_i, M_i) = −0.072 / −0.217`) and fixes `H1c` risk inversion (`c = 0.3`: `0.268 → 0.082` `identity`; `0.196 → 0.104` `transformer` with `B5`).
- **`B7_margin_null` Pareto ablation (`e3-margin-null-pareto-v1`, `calib`-only thresholds):**
  - `MaskedTransformer`: **`B7_margin_dev+B5_M`** strictly dominates `B7_flip+B5` (`cov: 5.0% > 4.6%`, `risk: 0.000 < 0.167`, `max FA: 4.2% < 5.9%`).
  - `identity`: **`null_placebo_disc_a0.10+B5_M`** achieves `max FA = 4.9%` (`N0=4.9%`, `N1=2.7%`, `N2=2.9%`) with `8.5%` coverage at `0.025` risk (vs `0.0%` for `B7_flip+B5`).
  - Hard-locking `alpha_gate = 0.05` on `N2`/`pooled_null` collapses coverage to `0.0%–1.1%`.
- **Phase `5.7` comparator smoke checks (`phase57-comparators`, `13/13` ok, [`REPLICATION.md`](../implementations/fg-tpl/REPLICATION.md)):**
  - `E2`: `k-Shape`, `UMAP+KMeans`, `Local-Biplot(PCA)`.
  - `E5`: `Seasonal-Naive`, `Local-SARIMA`, `F0-Direct-Ridge`, `Coupled-Ridge(Eq.38)`, `ElasticNet`, `GP-RBF-Aniso`, `Shallow-MLP`, `Compact-N-HiTS`, `Compact-TFT`, `Compact-iTransformer`.
- **`E1` `B = 999` size & power verification (`e1-power-b999`, `3,797` units, `48.9 s`):**
  - `identity` + `silhouette` achieves **`IUT power = 0.889` (`lb95 = 0.846 ≥ 0.80`)** across `N0` (`1.000`), `N1` (`0.950`), `N2` (`0.889`); independent `N0` calibration verified at `0.044` (`n = 500`).
  - `G_K` fails power against `N2` (`0.080` `identity`, `0.220` `transformer`), motivating `v10`'s promotion of `silhouette`.
  - `MaskedTransformer` + `silhouette` reaches `0.595` IUT power (`0.825` vs `N0`).

## 4. Known Open Items Before Full Runs (`5.9` → `5.14`)

1. **Operator approval of `G-EXP-POC` (`5.9`)** — confirm whether to proceed from synthetic PoC to full experimental runs.
2. **Board item `5.7` (`PENDING`):** `implementations/fg-tpl/REPLICATION.md` is verified; formal PaperSmith `5.7` sign-off occurs once the real-panel comparator run is registered.
3. **Minor pre-run pins:** set `compatibility_layout=True` on `UMAP`; run `Compact-N-HiTS` under full `80`-epoch early stopping (not `20`-epoch smoke).
4. **Still sealed / untouched:** synthetic `shift` family, real-panel confirmatory `E0–E6` runs, Kaggle credentials (`kaggle-inbox/` empty), and git commits.
