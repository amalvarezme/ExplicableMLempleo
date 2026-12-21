# Plausibility Report — OE1 on the 28-Economy Quarterly Panel

**Status:** provisional, abstract-based screening awaiting operator acceptance. Nothing here has been ingested, filed into `guidance/`, written to `.papersmith/plausibility.json`, or published.
**Date:** 2026-12-19
**Design under review:** [OE1-MIXED-PANEL-DESIGN.md](OE1-MIXED-PANEL-DESIGN.md)
**Pool & Constellation artifacts:**
- Pool: `sota-pool/candidates.json` (25 candidates with verbatim abstracts, 5 families)
- Atlas: `sota-pool/atlas.json` (25 systems, 225 planets, 32 links)
- Viewer: `sota-pool/atlas.html`
- Checker result: `ATLAS_WELL_FORMED: 25 systems, 225 planets, 32 links; every quote verbatim in its pool abstract`
- Renderer result: `atlas rebuilt: 25 systems, 225 planets, 32 links -> sota-pool/atlas.html`
- Discovery note: Asta key was configured in the local store (`source: "store"`, not exported into the shell env); discovery combined WebSearch and `paper_cli.py resolve --resolver auto --role resolution --cache-dir sota-pool/metadata` (21 resolved via Asta, 3 via OpenAlex, 2 via arXiv; 1 unrelated arXiv match dropped; final pool = 25). Three classic DOIs returned no abstract (`10.1016/j.jmoneco.2022.06.003` — replaced by NBER working paper `10.3386/w28111` which carries the full abstract — `10.1016/j.patcog.2023.109804`, `10.1016/j.csda.2006.11.025`, and `10.1016/j.ins.2011.12.028`).

## Families in the Constellation (5 families, 25 systems)

| Family | Provenance | Systems |
| --- | --- | --- |
| Unemployment & Macro Regimes | `stated` | 5 |
| Time-Series Clustering & Manifold Projection | `stated` | 3 |
| Explainable Temporal Clustering & Counterfactuals | `stated` | 6 |
| Explanation Faithfulness & Shortcut Audits | `stated` | 6 |
| Selective Abstention, Validation & Temporal Evaluation | `grouped` | 5 |

## Claim-by-Claim Provisional Screening

*Every grade below is **provisional until ingestion** of the full PDFs.*

| # | Claim | Grade (provisional) | Verbatim Abstract Evidence | Implication for OE1 |
| --- | --- | --- | --- | --- |
| C1 | Cross-country macro-labor time-series clustering is novel. | `provisional-known` | `10.1057/s41294-026-00286-4`: *"time-series clustering is applied to identify groups of economies with synchronous business cycle characteristics"* | Do **not** claim clustering economies as new; differentiate unit (4-/8-quarter break-safe episodes vs. 1991–2022 Okun curves), data (Europe+Balkans+LatAm), and gating. |
| C2 | Discrete unemployment recovery types always exist across countries. | `provisional-tension` | `10.3386/w28111`: *"the annual reduction in the unemployment rate during cyclical recoveries was tightly distributed around 0.1 log points per year"* and *"unemployment declines slowly and smoothly at a near-constant proportional rate"* vs. `10.1057/s41294-026-00286-4`: *"The non-existence of common clusters testifies against a universal stabilization policy."* | Must benchmark discrete episode clusters directly against a **continuous proportional-recovery null** (Hall & Kudlyak) and allow reporting a continuous spectrum. |
| C3 | Local/global counterfactuals and surrogates for unsupervised time-series clustering are novel. | `provisional-known` | `2603.05318`: *"GALACTIC, the first unified framework to bridge local and global counterfactual explainability for unsupervised time-series clustering"*; `2409.12632`: *"a new, model-agnostic technique for explaining clustering algorithms with counterfactual statements"*; `2208.01152`: *"we train classification models to estimate the cluster labels"*. | Do **not** claim unsupervised temporal counterfactuals or surrogate explainers as novel. Use them as conceptual baselines/comparators. |
| C4 | Explanation stability or visual plausibility guarantees faithfulness. | `provisional-contradicted` | `1901.09392`: *"while the optimal explanation for sensitivity is a vacuous constant explanation"*; `1810.03292`: *"reliance, solely, on visual assessment can be misleading"* and *"some existing saliency methods are independent both of the model and of the data generating process"*; `1806.10758`: *"not better than a random designation of feature importance"*. | Strictly separate stability from perturbation faithfulness; validate against **matched random/control blocks** on **disjoint perturbation draws**. |
| C5 | Faithfulness-focused evaluation for unsupervised temporal explanations is already solved. | `provisional-novel` (explicit open gap) | `2507.20840`: *"interpretability is still primarily treated as an add-on"* and explicitly calls for *"(2) setting up clear, faithfulness-focused evaluation metrics for unsupervised explanations"*. | Strongest SOTA backing for OE1's core methodological niche — directly confirmed as open in 2025. |
| C6 | Selective abstention and out-of-sample cluster prediction strength are new concepts. | `provisional-known` | `1705.08500`: *"improve DNNs prediction performance by trading-off coverage"*; `1901.09192`: *"deep neural architecture with an integrated reject option"*; `10.1198/106186005X59243`: *"measures how many groups can be predicted from the data, and how well"*. | Treat these as established ingredients; do **not** transfer supervised risk guarantees blindly to unlabeled clusters. |
| C7 | Shortcuts/spurious correlations threaten time-series reliability unless constrained or audited. | `provisional-known` (supports motivation) | `2402.12921`: *"Deep time series models often suffer from reliability issues due to their tendency to rely on spurious correlations"* and *"prevent \"Clever-Hans\" moments in time series models"*; `10.1007/s10618-022-00894-5`: *"ML researchers oftentimes adopt flawed evaluation practices which results in spurious conclusions"*. | Supports OE1's nuisance isolation (level, seasonality, survey breaks, shared shock dates) and strict temporal split guards. |
| C8 | Headline unemployment sensitivity hides participation-flow and informality differences across economies. | `provisional-known` (supports P1.3) | `10.1057/s41294-026-00286-4`: *"labour market flows into and outside the labour force that are associated with informal sector size and translated into lesser sensitivity of official labour market variables across the business cycle"*. | Directly motivates OE1's multi-layer decoupling pillar (`une15` vs. `part15`, `emp15`, `une1524`/`une25`, `une_bas`/`int`/`adv`, `ltu12`) across LatAm vs. Balkans/Europe. |
| C9 | **Core OE1 candidate novelty:** using *independent decisive-segment faithfulness* as a selective pre-assignment gate (with typed abstention) for cross-country unemployment episodes under economy-, group-, and shock-block shift, paired with multi-layer demographic/duration decoupling. | `provisional-novel` | No abstract in the 25-paper pool combines unsupervised episode gating by independent faithfulness, typed abstention under cross-country/shock distribution shift, continuous-recovery null testing, and multi-layer labor-market decoupling. | Core, falsifiable thesis contribution for OE1 (`P1.1–P1.4`); remains provisional until full-text ingestion and empirical execution. |

## Ranked Top 5 for Later Ingestion (PDF reachability verified)

| Rank | Identifier | Resolver (PDF check) | Year | Venue | Title | Verified PDF URL |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `10.3390/computation13050116` | `openalex` | 2025 | Computation | An Explainable Framework Integrating Local Biplots and Gaussian Processes for Unemployment Rate Prediction in Colombia | `https://www.mdpi.com/2079-3197/13/5/116/pdf?version=1747049506` |
| 2 | `2603.05318` | `arxiv` | 2026 | arXiv | GALACTIC: Global and Local Agnostic Counterfactuals for Time-series Clustering | `https://arxiv.org/pdf/2603.05318v2` |
| 3 | `2507.20840` | `arxiv` | 2025 | arXiv | Towards Explainable Deep Clustering for Time Series Data | `https://arxiv.org/pdf/2507.20840v2` |
| 4 | `10.1057/s41294-026-00286-4` | `openalex` | 2026 | Comparative Economic Studies | (A)synchronicity in Okun Coefficients Amongst 38 OECD Countries | `https://link.springer.com/content/pdf/10.1057/s41294-026-00286-4.pdf` |
| 5 | `1901.09392` | `arxiv` | 2019 | arXiv | On the (In)fidelity and Sensitivity for Explanations. | `https://arxiv.org/pdf/1901.09392v4` |

*(Runners-up for a second pass: `10.3386/w28111` Hall & Kudlyak 2020 and `2402.12921` Kraus et al. 2024.)*

## Plausibility

Against this 25-abstract pool, OE1's individual building blocks are provisionally known rather than novel: macro-labor clustering (`provisional-known`, C1), unsupervised temporal counterfactuals (`provisional-known`, C3), selective abstention and cluster prediction strength (`provisional-known`, C6), shortcut/evaluation pitfalls (`provisional-known`, C7), and informality softening headline sensitivity (`provisional-known`, C8). At the same time, the literature directly rules out relying on stability or visual appeal as proof of faithfulness (`provisional-contradicted`, C4) and creates tension against assuming discrete cross-country recovery types without a continuous decay null (`provisional-tension`, C2). That narrows the proposal onto a defensible, falsifiable target: faithfulness-focused evaluation for unsupervised temporal explanations is explicitly open (`provisional-novel`, C5), and no pooled abstract tests gating cross-country unemployment episode analogies by independent decisive-segment faithfulness with typed abstention under economy, group, and shock-block shift alongside multi-layer demographic and duration decoupling (`provisional-novel`, C9). The single gap most likely to change this picture upon ingestion or execution is whether 4-quarter break-free windows (554 dev windows) contain discrete, repeatable shapes beyond Hall & Kudlyak's continuous recovery curve and whether GALACTIC's full text already treats distribution shift or abstention. All grades remain provisional until the top 5 PDFs are ingested and read in full.

## Operator Acceptance Gate (required before `/paper-type` or ingestion)

Please review and confirm:
1. Do you accept this provisional reading (grades C1–C9, closing paragraph, and ranked Top 5)?
2. Should the next step be `/paper-type` inside `ExplicableMLempleo` + ingesting the Top 5 PDFs, or adjusting the claims/pillars first?
