# OE1 Research Design: Faithfulness-Gated Selective Episode Analogues on the 28-Economy Panel

**Trajectory extension:** the [H1e and E5 plan](OE1-TRAJECTORY-PLAN.md) specifies four-quarter corrections, origin-safe evaluation and the separate one-quarter decision. The earlier ladder below retains its original numbering.

**Status:** pre-acceptance research design aligned to Objective 1 of the thesis (`2026-12-tesis-desempleo`, restructure R3). It shares the exact quarterly data layer of `hamiltonianEconomia` (OE2). Nothing here has been ingested into `guidance/`, accepted in `.papersmith/plausibility.json`, or run as a new experiment.

**Supersedes / extends:** [EPISODE-TRANSFER-DESIGN.md](EPISODE-TRANSFER-DESIGN.md) and [COMPARATIVE-UNEMPLOYMENT-DESIGN.md](COMPARATIVE-UNEMPLOYMENT-DESIGN.md) (which were scoped to a nine-country monthly panel before the thesis unified OE1 and OE2 on the 28-economy quarterly panel). Those files remain intact as lineage.

## Core Idea (two+ sentence statement for Smith plausibility)

We investigate whether comparable 4- and 8-quarter unemployment episodes across 28 European, Balkan, and Latin American economies (sharing the exact ILOSTAT/Eurostat quarterly panel, break masks, and development/held-out splits of the companion OE2 forecasting study) exhibit recurrent, transferable shape patterns once level, seasonality, survey breaks, and shared global shock dates are removed. Because clustering explanations can appear stable without being faithful and can exploit nuisance correlations, we introduce a **faithfulness-gated selective episode-analogue framework**: an episode is assigned to a prototype (or pair of analogues) only when perturbing its purportedly decisive quarters changes the assignment more than matched, boundary-compatible control blocks at equal coverage, and the system explicitly abstains with a typed refusal reason otherwise. Alongside the headline rate, we audit whether episodes with matching headline shapes actually decouple across demographic, education, participation, and long-term duration layers, and evaluate prospective analogue-assisted forecasting as an external, non-circular utility check.

## Shared Data Layer with OE2 (`hamiltonianEconomia`)

Read-only reference; raw data are not copied into this repository.

| Dataset | Path (sibling repo) | Key facts (measured 2026-12-19) | Role in OE1 |
| --- | --- | --- | --- |
| Primary quarterly panel (`mixed-panel`) | `../hamiltonianEconomia/datasets/mixed-panel/panel.csv` | 2,712 economy-quarters, 28 economies, 4 groups (Europe 19, Pacific Alliance 4, Balkans 3, Other LatAm 2), 2000Q1–2026Q3, 34 ILOSTAT break flags. SHA-256: `2068f33fb771239df052eda6776a2013aa29a6095ce3b965713bde74c74f5f50` | Primary episode source and evaluation strata |
| Contrast & break crosscheck (`colombia-contrast-panel`) | `../hamiltonianEconomia/datasets/colombia-contrast-panel/panel.csv.gz` | Long-format COL/CHL/URY/DOM (M/Q) and SRB/MNE/MKD (Q); informality, LU3, Eurostat LTU and extra break flags | Break union (`ILOSTAT ∪ Eurostat`), informality & LTU context |
| Flow tables (`international-labour-flows`) | `../hamiltonianEconomia/datasets/international-labour-flows/` | Eurostat `lfsi_long_q` E/U/I flows (Europe, SRB, MKD; MNE partial) | External associative context on analogue cards (no flows in LatAm) |

### Exact Window & Split Audit (`mixed-panel/panel.csv`)

Measured directly from `panel.csv` (Albania and Bosnia and Herzegovina are outside this quarterly panel):

| Split / window type | Count | Notes |
| --- | --- | --- |
| Total rows `<= 2022Q4` (development) | 2,302 | Matches OE2 development boundary |
| Total rows `2023Q1–2025Q4` (held-out) | 336 | Complete (28 × 12). Already scored by OE2; flag as seen for OE1 tuning |
| Total rows `2026Q1–2026Q3` (recent) | 74 | 27 economies in Q1, 26 in Q2, 21 in Q3. `2026Q4+` are future releases |
| Disjoint `W=4` dev windows | 557 | **554 break-free** |
| Disjoint `W=4` break-free dev excluding `2020Q2–2021Q4` | 502 | Clean non-pandemic pool for shock-shift checks |
| Disjoint `W=4` full panel (`<= 2026Q3`) | 645 | **641 break-free** |
| Overlapping `W=4` dev / full | 2,150 / 2,560 | Non-independent; embargo shared quarters across splits |
| Disjoint `W=8` dev / full | 266 / 319 | Sensitivity check for multi-year persistence/recovery |

**Why pooling is mandatory (shortest break-free `W=4` dev counts):** `DOM` 8, `SRB` 9, `CHL` 12, `MNE` 13, `CHE` 13, `DEU` 17, `TUR` 17, `CYP` 18, `MKD` 19, `COL`/`PER`/`MEX` 21, `URY` 22, most European peers 23. No single economy can support reliable standalone episode discovery.

**Covariate completeness (`mixed-panel/panel.csv`, 2,712 rows):** `une15` 100.0%, `part15` 99.9%, `emp15` 99.9%, `une1524`/`une25` 99.6%, `share_adv`/`share_bas`/`une_adv`/`une_bas` 98.1%, `share_int`/`une_int` 97.3%, `ltu12` 88.1% (Europe 95.4%, Other LatAm 77.5%, Pacific Alliance 67.2%, Balkans 67.1%), `share_ltb` 55.9% (optional only).

**Key methodological guards:**
1. **Break union:** `mixed-panel` flags 34 ILOSTAT breaks, while `colombia-contrast-panel` shows Eurostat flags additional breaks (e.g., MNE 2014/2019/2021, MKD 2014/2021). OE1 splits contiguous segments using the union `ILOSTAT ∪ Eurostat` before cutting windows.
2. **Seasonality vs. window alignment:** Disjoint calendar-aligned `W=4` windows share the same four quarters (Q1–Q4); sliding or onset-aligned windows shift seasonal phase. Estimate national seasonal profiles strictly past-only on development before shape comparison, and test both alignments.
3. **No leakage from OE2:** `2023Q1–2025Q4` targets were already observed in the companion OE2 manuscript. OE1 freezes prototypes, nuisance nulls, and abstention gates on `<= 2022Q4` only, validates primarily via leave-one-economy-out, leave-one-group-out, and held-out shock blocks (`2020Q2–2021Q4`), and keeps `2026Q1+` (especially `2026Q4+`) as the clean prospective check.

## Five Deepened Novelty Pillars for OE1

| Pillar | What is actually new / testable | How it uses `mixed-panel` | Closest prior art & what is NOT claimed |
| --- | --- | --- | --- |
| **P1.1 Nuisance-isolated, break-union episode representation** | Separates episode *shape* from country level, NSA seasonality (10× range: URY 0.24 vs. SRB 3.13 pp), survey breaks, and shared shock dates; tests discrete types directly against a continuous proportional-recovery null and autocorrelation-preserving surrogates. | Break-free `W=4` (554 dev) and `W=8` (266 dev) windows; `une15` normalized past-only; zero imputation across gaps. | k-Shape (`10.1145/2723372.2737793`), UMAP (`1802.03426`), Okun clustering (`10.1057/s41294-026-00286-4`), and continuous recovery (`10.3386/w28111`) are established. Claim only the break-safe nuisance-vs-shape discrimination. |
| **P1.2 Faithfulness-gated selective episode assignment** | Decouples *explanation stability* (gameable by vacuous constants) from *explanation faithfulness* (decisive-quarter vs. matched boundary-compatible control perturbations evaluated on disjoint perturbation draws), and uses faithfulness as a **pre-assignment gate** that trades coverage for lower wrong-analogy risk under economy, group, and shock shift. | Leave-one-economy-out, leave-one-group-out (Europe / Balkans / Pacific Alliance / Other LatAm), and held-out `2020Q2–2021Q4` block. | GALACTIC (`2603.05318`), Spagnol et al. (`2409.12632`), Yeh et al. (`1901.09392`), Geifman & El-Yaniv (`1705.08500`), Tibshirani & Walther (`10.1198/106186005X59243`) establish the parts. Claim only gating unsupervised episode analogies by independent faithfulness at matched coverage under shift. |
| **P1.3 Multi-layer structural decoupling ("same headline, different adjustment")** | Measures whether episodes matched on headline `une15` shape actually converge or diverge in *who* absorbs the shock (youth `une1524` vs. adult `une25`, education `une_bas`/`int`/`adv`, participation vs. employment `part15`/`emp15`, and long-term share `ltu12`). Links directly to OE2's cycle planes and OE3's Colombia contrast (54.5% informality, 18% LTU vs. Balkans 54–78% LTU). | Exploits 97–99.9% completeness of age, education, participation, and employment columns plus 88.1% `ltu12` coverage (never used to leak labels into the headline shape clusterer). | Bod'a et al. (`10.1057/s41294-026-00286-4`) note participation flows and informality soften Okun sensitivity. Claim only the empirical decoupling audit conditioned on frozen headline episode matches. |
| **P1.4 Typed abstention & auditable analogue cards** | Treats refusal as a first-class output with a closed taxonomy: `BREAK_ADJACENT`, `MISSING_WINDOW`, `NUISANCE_DOMINATED`, `LOW_MARGIN`, `UNSTABLE_BOOTSTRAP`, `UNFAITHFUL_EXPLANATION`, `OUT_OF_SUPPORT_GROUP`. Every accepted match emits an analogue card showing matched cross-country and cross-date episodes, decisive quarters, nearest rejected alternative, flip conditions, and external associative context (Okun slope, E/U/I flows where observed, informality/LU3 in contrast panel). | Ties `mixed-panel` + `colombia-contrast-panel` + `international-labour-flows` without forcing flows onto LatAm or claiming policy causality. | Local surrogate explainers (`2208.01152`) and instance-based counterfactual surveys (`2603.27792`) exist. Claim only the auditable, abstention-first card schema for macro-labor comparison. |
| **P1.5 Origin-safe analogue utility (non-circular forecast check)** | Keeps forecasting strictly outside cluster formation. At origin `o`, retrieves only analogues whose full continuations `o'+h` were already published by `o`, feeding a simple feature to persistence/seasonal-naïve/ridge and the OE2 pooled baseline at `h=1..4`, with non-inferiority margin `δ1 = +0.05 pp` at `h=1`. | Uses exact OE2 origin dates and horizons (`h=1..4`); evaluates `2023–2025` flagged as seen and `2026Q1+` / `2026Q4+` prospectively. | Forecast evaluation guards follow Hewamalage et al. (`10.1007/s10618-022-00894-5`). A null (no forecast gain) leaves P1.1–P1.4 intact as a descriptive/diagnostic contribution. |

## Testable Hypotheses (aligned with thesis H1)

- **H1a (Transfer beyond nuisances):** Break-free, deseasonalized `W=4` (and `W=8`) unemployment episodes exhibit repeatable shape assignments across held-out economies, groups, and shock blocks above nuisance-preserving surrogates and a continuous proportional-recovery null.
- **H1b (Faithfulness gate reduces bad analogies):** At equal assignment coverage, adding an independent decisive-quarter perturbation check to a distance-margin + stability gate lowers wrong-analogy risk on synthetic shifted paths and raises perturbation selectivity (decisive minus matched control flip rate > 0, one-sided 95% lower bound) on real held-out episodes.
- **H1c (Structural decoupling across layers):** Within accepted headline-shape matches across economy groups (especially Pacific Alliance vs. Balkans/Europe), secondary labor-market layers (`une1524`/`une25`, `une_bas`/`une_adv`, `part15`, `ltu12`) show structured, group-aligned divergence consistent with different adjustment margins (turnover/informality vs. long-duration spells).
- **H1d (Secondary forecasting adequacy):** An origin-safe analogue-assisted forecast achieves paired MAE difference upper one-sided 95% bound below `+0.05 pp` at `h=1` against the OE2 baseline (non-inferiority; superiority reported separately if it clears 0).

**Discard / null-result rule:** If discrete shapes vanish when the pandemic block is held out, fail to beat the continuous recovery reference, or show no perturbation selectivity above random blocks, report a **continuous recovery spectrum** or **pairwise analogues with explicit abstention** rather than forcing clusters.

## Experimental Ladder (designed, not executed)

| Gate | Experiment | Primary comparison / pass criterion |
| --- | --- | --- |
| **E0** | Break-union manifest & observation mask across `mixed-panel` + `colombia-contrast-panel` | Reproducible counts matching audit above; explicit list of dropped break-adjacent windows |
| **E1** | Synthetic sanity test with known shock/recovery shapes, continuous decay null, scale/seasonality/break nuisances, and missing blocks | Reject nuisance-only and no-types nulls; recover known decisive quarters better than random blocks |
| **E2** | Classical prototype atlas (predeclared shape features + K-medoids, k-Shape, matched UMAP+biplot/K-means adaptation of Pérez-Rosero 2025) vs. continuous recovery | Leave-one-economy-out, leave-one-group-out, held-out `2020Q2–2021Q4`; risk-coverage curves for always-assign vs. margin-only vs. margin+stability vs. margin+stability+faithfulness |
| **E3** | Multi-layer decoupling audit & analogue cards | Quantify within-cluster variance across `une1524`/`une25`, education, `part15`/`emp15`, `ltu12`; emit accepted, cross-date, and typed-abstention cards |
| **E4** | Optional small 1D masked convolutional autoencoder challenger + origin-safe forecasting check (`h=1..4`) | Promote deep encoder only if risk-coverage and faithfulness both improve; score analogue-assisted forecast separately |

## Handoff to OE2 and OE3

- **To OE2 (`hamiltonianEconomia`):** Identical 28-economy panel, break rules, and `2022Q4` dev boundary; OE1 regime/abstention flags can stratify OE2's error and conformal coverage tables by episode type.
- **To OE3 (`desempleoTerritorialColombia`):** Exports frozen `W=4` prototypes, faithfulness gate thresholds, and abstention taxonomy to map Colombian metropolitan and quarterly-aggregated city episodes against the 28-economy sky.
