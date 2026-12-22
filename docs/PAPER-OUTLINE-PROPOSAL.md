# Paper outline: an interpretable forecast of unemployment across economies

Proposal of 2026-12-22, second version. Nothing in `paper/` changes before the user approves it.

**Question.** Which labour inputs move the forecast of the next four quarters of unemployment in each economy, and how do economies differ?

**Type.** Applied AI method (experimental line), as today; still to be agreed again.

**Forecaster.** Mean of TabICLv2, boosted trees and TimeXer, with six groups of inputs, adopted by the user. Mean error over four quarters 0.700 in 2012-2021 and 0.415 in 2022-2025, against 0.790 and 0.460 of SARIMA.

| Section | Content | Evidence (`implementations/fg-tpl/FG-TPL/Benchmarks/`) |
|---|---|---|
| 1. Forecast | Quarterly path for 28 economies against no change, SARIMA and single models, with and without the extra inputs. States that the extra inputs neither lower nor raise the error measurably, and that the gain at four quarters is not established in 2022-2025 | `multi-output-forecasters` |
| 2. Explanation by input and economy (centre) | Exact Shapley values by group of inputs. Total unemployment 0.34 and education 0.24 of the contribution; the profile of an economy repeats in other years (0.63); regions do not differ detectably (p 0.17) | `multi-output-forecasters` |
| 3. Joint local biplot (main figure) | Forecast, inputs and reports of each economy on one plane; contrast of two economies by input | `multi-output-forecasters`, `evidence-joint-biplot` |
| 4. Reports as documented context | What the dated reports state on each input, with verbatim quotes read by two language models; agreement of contrasts, 0.21 to 0.32, not established without total unemployment | `evidence-rag-recent`, `multi-output-forecasters` |
| 5. Historical analogies | Prototypes with margin and stability, shortened; keeps the link with thesis objective 1 | current paper |
| 6. Limits | One paragraph with the declared results that went against the method; table in the appendix | current paper |

**Dropped.** The declared test on the origin of 2025. It asked for agreement without total unemployment, which the present results do not show, with 28 cases only.

**Not claimed.** Reports validate the Shapley values; the extra inputs or the reports improve the forecast; contributions are causes; regions have their own profiles; a new biplot method.

**To state in the paper.** The Shapley analysis is exploratory. Its main rule was fixed before computing it, but the reports were already known, and the tests of regions and stability were added later. Agreement with reports was higher with an earlier yearly ridge (0.42 to 0.53). Origins of 2022-2024 had been seen in comparisons of other models. Data are the latest vintage, not what was published at each date.

**Open.** Approval of this outline and agreement on the paper type.
