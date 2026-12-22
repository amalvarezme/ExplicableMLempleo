# Paper outline: an interpretable forecast of unemployment across economies

Proposal of 2026-12-22. Nothing in `paper/` changes before the user approves it.

**Question.** Which inputs move the forecast of next year's unemployment in each economy and group, and do the dated reports of that economy describe the same movements?

**Type.** Applied AI method (experimental line), as today.

| Section | Content | Evidence |
|---|---|---|
| 1. Forecast | Pooled model with six labour inputs against no change, SARIMA for each economy and total unemployment only. States that the six inputs do not lower the error | `annual-forecast-baselines`; the quarterly table of the current paper, shortened |
| 2. Explanation by input | Exact Shapley values by input, economy and group; similarity of economies | `evidence-rag-historical`, `evidence-rag-recent` |
| 3. Joint local biplot (main figure) | Data, forecast and reports of each economy on one plane; contrast of two economies by input | `evidence-joint-biplot` |
| 4. Reports as documented context | Reading by two language models with verbatim quotes; agreement between contrasts; what reports do not state | `evidence-rag-recent` (declared), `evidence-joint-biplot` (exploratory) |
| 5. Historical analogies | Prototypes with margin + stability, shortened; keeps the link with thesis objective 1 | current paper |
| 6. Limits | One paragraph with the declared results that went against the method; table in the appendix | current paper |

**Forecaster.** Boosted trees instead of the ridge. Same six inputs, error 0.850 against 0.871 (their difference was not detectable: ridge minus trees 0.021 [-0.040, 0.080]), and agreement with reports in employment as well as in total unemployment. The choice is post hoc.

**Before writing.** One declared test on the origin of 2025, not used so far: 28 economies with inputs and reports. Rule to declare: agreement without total unemployment above that of reports exchanged between economies, for both readers. With 28 cases its power is limited. It needs new model calls and the user's authorization. The outcome of 2025 forecasts will be known in 2027.

**Not claimed.** Reports validate the Shapley values; the extra inputs or the reports improve the forecast; a new biplot method; agreement on youth, education, participation or long-term unemployment.
