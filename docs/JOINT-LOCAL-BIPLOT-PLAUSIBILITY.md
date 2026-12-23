# Plausibility of one local biplot for forecast, SHAP and reports

Second round, 2026-12-22. Status: waits for the user's acceptance. Every grade is provisional and comes from abstracts. Pool (25 references, 21 new to the first round) and constellation: `sota-pool/rounds/joint-local-biplot/`. Measurements, code and figure: `implementations/fg-tpl/FG-TPL/Benchmarks/evidence-joint-biplot/`. The first round is in `EVIDENCE-CHECKED-PLAUSIBILITY.md`.

## Idea
Each economy has two points on one plane, in points of the forecast change in unemployment: one from the SHAP values of its data, one from the directions that its dated reports state. The horizontal axis is the forecast. The difference between two economies splits by input, for data and for reports.

## Grades
| Claim | Grade | Closest work | Reading |
|---|---|---|---|
| J1 One plane for SHAP, exact forecast and reports | provisional-novel, as a combination | 10.1002/wics.1246; 10.1016/j.ecoinf.2024.102892; PLS biplot 10.1080/02664763.2015.1043858 (outside the pool) | The exact axis follows from SHAP values adding up. A figure, not a new method. |
| J2 Reports turned into model inputs | provisional-known | 10.2991/978-94-6239-883-2_17 | Only a separate vector for the documents, comparable with SHAP, was not found. |
| J3 Contrast of two economies by input | provisional-known for data; provisional-novel, narrow, for reports | 2502.12525; 10.1111/sjoe.12302 | The part for reports follows by subtraction. |
| J4 Contrasts agree between reports and forecast | provisional-novel | none in the pool tests it | Holds, mainly through total unemployment, and is partly built in. |
| J5 Local planes keep more than a global one | provisional-known premise | 2201.04455; 10.3390/computation13050116 | Small gain; the interval excludes zero only in 2008 to 2015. |

## Own measurements (exploratory, stored readings)
| | Claude, 2022 to 2024 | GPT, 2022 to 2024 | Claude, 2008 to 2015 |
|---|---|---|---|
| Correlation of forecast and report contrasts | 0.46 [0.23, 0.64] | 0.43 [0.20, 0.62] | 0.38 [0.23, 0.50] |
| Without total unemployment | 0.17 [-0.06, 0.37] | 0.12 [-0.12, 0.34] | 0.09 [-0.08, 0.26] |
| Ceiling, directions seen in the data | 0.73 | 0.73 | 0.61 |
| Reports and outcome, given the forecast | 0.33 [0.06, 0.55] | 0.32 [-0.00, 0.55] | 0.05 [-0.13, 0.24] |

Fixing the forecast axis costs 2 to 3 points of SHAP variance in the pooled sets and nothing detectable for economies left out, but 26 points in the larger recent neighbourhood.

## Wording
Supported: within one origin, differences between the forecasts of economies correlate with the differences implied by the directions that their reports state, mainly through total unemployment; one plane shows both, at a measured cost in SHAP variance.
Not supported: a new biplot method, reports that validate SHAP, agreement input by input, a general gain from local planes, or better forecasts thanks to the reports.

## Before a paper relies on it
Baselines with the same calibration (best SHAP plane, stacked PCA, PLS), cluster means alone, one nonlinear forecaster, and a reader with country and year masked. The last one needs new model calls and the user's authorization.

## Top 5 for ingestion, only after acceptance
10.2991/978-94-6239-883-2_17, 10.1002/wics.1246, 10.1016/j.ecoinf.2024.102892, 2502.12525, 10.3390/computation13050116. To add to the pool: 10.1080/02664763.2015.1043858 and 10.1007/BF02294589.
