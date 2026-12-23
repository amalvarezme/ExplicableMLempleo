# Review of r13 (proposal mode)

**Verdict: overall 3 (Borderline reject), confidence 4.** r12 scored 2. r13 closes all seven earlier blockers, and nearly every number matches the stored results. Five new blockers remain. All five can be closed in the text without a paid call.

The two most serious:
- **Documents:** most documents counted as "dated before the forecast" describe an earlier period than the movement they are attached to.
- **Main last-year relation:** at one to three quarters the two forecasters disagree in sign on it, and r13 does not say so.

## `did`

**Read**
- **Proposal files:** r13; the r13 tree; the r12 review, opened after forming my view; `.papersmith/config.json`; the r13 entries of `.papersmith/citations.json`.
- **Pool:** titles in `sota-pool/candidates.json` and in three round pools.
- **Log:** L58 to L64.
- **Results in `multi-output-forecasters/`:** `quarters.json`, `pieces.json` (observed slopes), one entry of `explain.json`, the last README sections, and the figure.
- **Code:** `quarters.py`, `quarters_read.py` and `documented_figure.py` in full. Parts of `pieces_read.py`, `explain.py`, `hybrid.py`, `shapley.py`, `methods.py`, `evidence_rag.py`, `evidence_biplot.py` and `study.py`.
- **Declared test:** `evidence-rag-recent/README.md` and its stored readings.
- **Skill reference:** the first part of `skills/paper-writing/references/paper-review.md`. The `.claude/skills/` path does not exist here.

**Computed.** Three read-only scripts over stored arrays, `a.py`, `b.py` and `c.py`, in `/tmp/claude-1000/s/156667111446/scratchpad/judge13/`. Results marked **[mine]** come from them. They are post hoc and need your own rerun. No model was retrained and no workspace file was edited.

**Searched.** Seven generic web searches and a few paper pages. No personal, institution or project name was sent.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r13.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

**N1. "Documented" does not require the document to describe the period of the reason.**
- **Place:** lines 116-125, 164, 179 and 183; contribution (iii); H5.
- **The mismatch:** the last-year part covers third quarter to third quarter. The reader prompt in `evidence_rag.py` accepts "the closest period of about a year". The text says only "Reports speak of the year that ended".
- **Uneven treatment:** a mismatch is excused as "mostly a difference of period or of what counts as stable". A match over a different period counts as a document.
- **Dates [mine]:** of the 185 reasons documented by September, 138 come from documents dated June or earlier. These can cover at most part of the window. In 82 of the 185, the quote names only earlier years.
- **Fit by period [mine]:** there are 277 statements from documents dated June or earlier.

| Data window | Share of the 277 that match |
|---|---|
| Window of the reason (third quarter to third quarter) | 0.50 |
| Fourth quarter to fourth quarter, ending the year before the origin | 0.62 |

- **The flagship example fails:** both Italian quotes describe calendar 2023 ("the unemployment rate fell in 2023"; "Total employment rose in 2023 by 1.8%"). The part covers 2023Q3 to 2024Q3.
  - Italy's rate was 7.3, 7.5, 7.7, 6.7 and 5.6 over those quarters, not seasonally adjusted.
  - A spring 2024 report could not describe the fall behind the -0.27 part.
- **One quote is a quarterly change:** Turkey 2024, "decreased by 0.4 points ... compared to the previous quarter".
- **Smallest change:**
  - Add the period each quote covers.
  - Split "documented" into "same window", "part of the window" and "earlier period", and report (9) for each.
  - Replace the example, or label its Italian quotes "earlier period".
  - Reword "A document supports that the input moved as the part says".

**N2. The main last-year relation reverses between the two forecasters at three of four horizons, and the text omits it.**
- **Place:** contribution (ii), "in total unemployment the last-year change acts against it"; H3, "Holds in the total"; line 177.
- **Slopes of the exact parts, total unemployment, last-year change.** The slopes are in `quarters.json`. The intervals by model are **[mine]**.

| Quarters ahead | Trees | Transformer | Mean | Firm by (8) |
|---|---|---|---|---|
| 1 | -0.080 [-0.114, -0.058] | +0.062 [-0.013, 0.122] | -0.009 | No |
| 2 | -0.088 [-0.121, -0.053] | +0.154 [0.060, 0.247] | +0.033 | No |
| 3 | -0.073 [-0.134, -0.015] | +0.289 [0.168, 0.392] | +0.108 | No |
| 4 | +0.014 [-0.007, 0.040] | +0.353 [0.270, 0.442] | +0.184 | Yes |

- The text gives only "0.35 against 0.01 in the trees". At four quarters the interval of the trees includes zero, so the relation belongs to the transformer.
- Rule (8) calls it firm because it asks for equal signs, however small, and one interval for the mean.
- The text reports "21 of 24 relations are firm" for the level. It never says that only 9 of 24 last-year relations are.
- **Smallest change:**
  - Print this table and the 9 of 24.
  - Write H3 as "Holds four quarters ahead in the transformer; the trees give the opposite sign at one to three quarters".
  - Add "four quarters ahead" to contribution (ii).

**N3. The agreement of "three principles" on the level carries almost no information.**
- **Place:** title of P1; contribution (ii); H2; "a sign that does not depend on the method that read it".
- **Within one forecaster the principles always agree on the level [mine]:** 24 of 24 relations in the trees and 24 of 24 in the transformer. All three failures come from trees against transformer. The test that decides is two forecasters, not three principles.
- **The seven readings are not independent:** the two joined readings (6) are built from the exact totals and from the path or relevance.
- **The principles do matter for the last-year change:** they agree in 16 of 24 relations in the transformer. That is the informative result, and it is missing.
- **H2 says "in both forecasters"**, but relevance exists only in the transformer.
- **Smallest change:**
  - Report agreement within a forecaster and between forecasters separately.
  - Count five raw readings, with (6) apart.
  - Claim "both forecasters give the level the same sign in 21 of 24 relations".

**N4. H5 "Holds" rests on the older sample with one reader.**
- **Place:** lines 43-44 and 164.
- **In the 66 cases with two readers:**

| Own minus others | All inputs | Without total |
|---|---|---|
| All documents (`quarters.json`) | 0.089 [0.019, 0.163] | 0.021 [-0.043, 0.089] |
| Dated to September [mine] | 0.038 [-0.022, 0.133] | 0.006 [-0.043, 0.091] |

- The clause "also with documents dated before the forecast" is therefore not established where the reading is strongest. The text does not say so.
- 0.21 of the 0.30 documented share is also reached with reports of other economies. The own-report gain is about one third of it.
- **Smallest change:** print these rows and mark H5 "Holds in the pooled cases; with dated documents, not in the 66 cases read by two models".

**N5. The closest works are missing, and two are already in your round pools.**
- **Place:** "What is known", line 12.
- **[2607.18271](https://arxiv.org/abs/2607.18271)**, in `sota-pool/rounds/hybrid-explained-forecast`. It explains time series forecasts and uses factors "to retrieve related news articles and documents". This is the nearest work to contribution (iii).
  - r13 still differs: exact parts, a verbatim quote for each part, a "not stated" label, and an exchange with other economies.
- **[Buckmann and Joseph](https://www.ijcb.org/journal/v19n4/interpretable-machine-learning-workflow-application-economic-forecasting)** (IJCB 19(4), 2023). It reads a one-year US unemployment forecast with Shapley values and inference on them. The r12 review named it. An earlier chapter by the same authors (10.1007/978-3-030-66891-4_3) is in the `explained-forecast` pool. This is the nearest work to (i) and (ii).
- **[2608.04547](https://arxiv.org/abs/2608.04547).** It divides the gap between two forecasts exactly by input groups. It states that the two-level result "is the Owen value for games with a priori unions". This is near (2) and (10).
- **[Vector SHAP](https://ideas.repec.org/a/wly/jforec/v44y2025i2p635-645.html)** (10.1002/for.3220). One value for all lags of a variable.
- **Smallest change:** cite these four and say in one sentence how r13 differs from the first two.

## Blockers of r12

| | Closed? | Evidence |
|---|---|---|
| B1 | **Yes** | Lines 10 and 181: reports "do not validate the size or sign"; model-free weights 0.085 against 0.092 |
| B2 | **Yes for r12; a new omission appears** | Old contrasts withdrawn, dated results printed. The split by sample is missing (N4) |
| B3 | **Yes** | The parts are now the exact values. (6) is compared at equal totals and equal cost, and its loss is reported |
| B4 | **Yes** | The code uses last value, last four changes and three earlier ones. Correlation of the older piece with the last-year change fell from 0.65 to 0.29 |
| B5 | **Yes** | Stored under `accuracy`; H1 says "not with years resampled" |
| B6 | **Yes** | Line 177 names four inputs with the opposite sign and gives -0.24 and -0.23 for the other two, as in `pieces.json` |
| B7 | **Yes** | (5) now cites [20], which the code follows; [6] is "its later refinement" |

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster is the mean of boosted trees and a transformer. Exact nested Shapley values divide each forecast by input, and then by level, last-year change and older changes. Integrated gradients and relevance check the signs of the relations. Public reports give each last-year part a quote, or the note that none exists. Two linked biplots and a contrast of two economies show everything together.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Strengths*
- **Quality:** the parts are exact and correct.
  - Formula (2) equals a full count over all orders on a random game [mine].
  - The parts add up to the forecast within 2e-15 in all 480 cases [mine].
- **Quality:** candour is high. The text says that sampling beats its own reading (6), and that model-free weights do as well.
- **Originality:** "documented, stated otherwise, not stated" beside each exact part is a clear idea. I found no work that does it.
- **Significance:** the level relation is sturdier than the text says. It keeps its sign within economies in all six inputs, for example -0.26 in the total [mine]. This is worth adding.

*Weaknesses*
- **Quality:** N1 to N4.
- **Significance:** explanations are read at four quarters, where the forecaster is weakest.
  - Against no change its gain there is -0.074 [-0.199, 0.042] in 2012-2021 and -0.026 [-0.123, 0.062] in 2022-2025.
  - The text admits the lack of an established gain against SARIMA, but not against no change.
- **Significance:** no reader has used it (X4).
- **Clarity:** the 0.3-point cut for "stable" is never given. It decides 185 of the 263 "stated otherwise" cases [mine].
- **Clarity:** the example leaves out its two largest negative parts: participation level -0.20 and long-term last year -0.15. The listed parts add up to about 0.59 against a gap of 0.38.
- **Over-hedged:** "Low traceability" and the use sentence undersell the result. A stronger sentence the data support: "Both forecasters lower the forecast where unemployment is high, at every horizon, and also within economies."

**Pertinence.** Good for applied AI and forecasting journals: "An analyst who has to say why the forecast of a country moves, or why two countries differ".

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | [GRAIL](https://arxiv.org/abs/2610.29036), [GroupSegment-SHAP](https://arxiv.org/abs/2601.06114), 2608.04547 | The panel and the level/movement pieces. The method is known |
| (ii) Map of relations | Buckmann and Joseph; Hall and Kudlyak [21]: "stable at around one tenth of the current level of unemployment" | 28 economies, six inputs, two families |
| (iii) Documents | 2607.18271; [7] | Quote for each part, silence recorded, exchange test. Novel as far as the pool and my searches reach |
| (iv) Biplots and contrast | [8]; 10.1016/j.ecoinf.2024.102892 | A display, not a separate contribution |

**Coherence**
- H4 holds as declared, but its weights come from an earlier forecaster, as the text says. With the present one the gain is 0.100 for each reader, and 0.013 and 0.015 without the total [mine]. Adding this would join H4 to (1).
- The "central problem" is measured by (8) and (9), but the total for (8), 30 of 48, is not given.
- DC1 is supported only by your own forecasters. The cited sources in `citations.json` would support it better.
- "Rules were fixed before computing each result" is true of L59. The level result was already known from r12, with 21 of 24. Say so.

**Adjusted novelty concordance.** The title is safe. Contribution (i) matches its evidence. Contribution (ii) claims more than it has (N2, N3). Contribution (iii) needs the period (N1). (iv) is fine.

**Equations against the code**

| Eq. | Verdict |
|---|---|
| (1), (3), (7), (10) | Correct |
| (2) | Correct, and 1,536 and 786,432 are right. The first is for each past origin, the second for all 16 |
| (4) | Correct sign and sum. The code also adds the effect of missing-quarter flags, which the formula leaves out |
| (5) | Correct for the changes. State the level term too, and that these values do not add up to the forecast |
| (6) | Correct |
| (8) | Matches the code. Its weakness is N2 |
| (9) | Matches the code. The 0.3 cut is missing |
| (11) | Horizontal exact. The planes keep 85% and 86% of the parts; say so in the text |

**Numbers.** Tables, intervals and counts match `quarters.json` and `pieces.json`, including 187 and 117 cases. I did not trace the p of 0.14 or the two seconds per case.

**Citations.** I found no hallucinated reference. [13] (2106.04631) and [19] (2105.00108) are in none of the pools I searched, so their claims have no stored quote.

**4. Quality:** 2 fair. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 2 fair.

**8. Questions**
1. How many reasons keep a document when the quote must cover the same window? If H5 survives, Quality goes to 3. If not, (iii) should become "the latest published statement".
2. Why average two forecasters that disagree on the last-year change of the total? An answer, or parts shown by forecaster, would raise Quality.
3. Do the relations hold with other past origins and in every quarter (X2, X3)? If they do, (ii) becomes a solid result.
4. Does an analyst answer better with the documents than with Shapley values alone? If yes, Significance goes to 3.

**9. Limitations:** yes, mostly. N1, N2 and N4 are missing. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 3, Borderline reject. **11. Confidence:** 4. I checked the equations and most numbers, but retrained nothing.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points
- **Line 185:** "sampling ... is better" in the transformer, 0.44 against 0.50, has an interval that includes zero [-0.012, 0.174]. The README says so and the text does not. The same holds at two and four steps.
- **Line 125:** 78 of the 263 "stated otherwise" cases (30%) are opposite directions, not a matter of "stable" [mine]. Give the split.
- **Line 177:** say that a rise in long-term unemployment lowers the forecast. It is firm at two to four quarters and runs against the reading of the total.
- **Units:** the reader accepts the number of people employed or the size of the labour force, while the data are rates.
- **Firm relations:** 48 are tested with no correction for multiple tests. State it.
- **Reference [21]:** 2020 looks like the working paper year. Check it against the DOI.

## What would raise the score

| Change | Overall |
|---|---|
| Close N1 to N5 in the text with stored results | 3, firm; Quality could reach 3 |
| Also show H5 with documents of the same window, read by two models, on new origins (X1), plus X2 and X3 | 4 |
| Also X4, analysts doing better than with Shapley values alone | 5 |

**Before paying for X1,** add the period of each quote to its rule. As designed, it would repeat N1.

## `owed`
- Your decision on what "documented" means: same window, or latest published statement.
- The period of each of the 336 matching quotes, which can be read from stored text.
- The last-year table by forecaster and horizon.

## `contribution_type`, judged on r13

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's unemployment forecast moves and which reasons a report describes. Contribution (iii), the status in (9) and the contrast (10) are built for that reader, on real data for 28 economies. The exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 40, "why": "It joins exact parts, relations and documents with intervals, but the attribution method is known and the results cover one forecaster and one panel."},
    "Theory": {"score": 6, "why": "Equations (2), (3) and (10) are correct standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 74, "why": "Real public data, a named reader, SARIMA as a non-ML rival and a document beside each reason fit the type; still missing are documents of the same period and a test with analysts (X4)."},
    "Concept & Feasibility": {"score": 55, "why": "Giving each exact part a dated quote or a recorded silence is a new idea at pilot scale, but the type asks for strong support and the period of the quotes is not matched."},
    "Negative Results": {"score": 30, "why": "Reports do not test the explanation, voting fails and the joined reading loses to sampling, which is useful, but the hypotheses are positive and these failures are not the centre."}
  }
}
```

Sources:
- [Using LLMs for Explainable, Data-Driven Insight Generation from Time Series](https://arxiv.org/abs/2607.18271)
- [Attributing Differences Between Forecast Runs to Input Changes](https://arxiv.org/abs/2608.04547)
- [An Interpretable Machine Learning Workflow with an Application to Economic Forecasting](https://www.ijcb.org/journal/v19n4/interpretable-machine-learning-workflow-application-economic-forecasting)
- [Vector SHAP Values for Machine Learning Time Series Forecasting](https://ideas.repec.org/a/wly/jforec/v44y2025i2p635-645.html)
- [GRAIL](https://arxiv.org/abs/2610.29036)
- [GroupSegment-SHAP](https://arxiv.org/abs/2601.06114)
