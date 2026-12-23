# Review of r14 (proposal mode)

**Verdict: overall 3 (Borderline reject), confidence 4.** r14 closes N1's period rule and N2 to N5 of the r13 review. The equations are correct, and nearly every number matches the stored results. Three new blockers remain, and all can be closed locally with stored results:
- **R1:** half of the "documented" reasons do not rest on a sentence about an observed movement. They rest on a projection or a table fragment.
- **R2:** the sentence that both forecasters expect high unemployment to fall "at one quarter as well" is wrong. The level part is negative there, but the forecast is not.
- **R3:** H5 does not show that the forecaster adds anything to the documentation, and its own strict reading reverses the small gain.

## `did`

**Read**
- **Proposal:** r14 in full, its tree, and `fig_documented_biplots.pdf`.
- **Log:** L66 to L77.
- **Code:** `quarters.py`, `quarters_read.py`, `by_forecaster.py`, `autumn_corpus.py`, `autumn_reading.py`, `autumn_record.py`, `documented_figure.py`, `documents_by_period.py`, `common.py`, and parts of `explain.py` and `hybrid.py`.
- **Results:** `by_forecaster.json`, `autumn_reading.json`, `autumn_record.json`, `quarters.json`, `pieces.json` (outcome slopes), the three raw answer files, and `autumn_packets.json`.
- **Declared test:** the first part of `evidence-rag-recent/README.md`.
- **Pool:** `candidates.json`, the round pools (by identifier) and `.papersmith/citations.json`.
- **Rules:** `skills/paper-writing/references/paper-review.md`. The `.claude/skills/` copy does not exist here.
- **Previous review:** r13. It was opened in the same batch as my first quote sample. R2, R3 and the counts in R1 were computed after I had seen it.

**Computed.** Eight read-only scripts, `a.py` to `h.py`, in `/tmp/claude-1000/s/013779302604/scratchpad/judge14/`. Results marked **[mine]** are post hoc and need your own rerun. I retrained nothing.

**Searched.** Eight generic web searches and four arXiv pages.

**Working tree.** `.papersmith/manuscript_graph.json` changed at 15:30 while I worked. None of my scripts writes there.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r14.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

### R1. "Documented" counts projections and table fragments as documents of an observed movement

- **Place:** lines 10, 24, 127 and 185; the central problem (line 18); equation (9).
- **Text:** "A document supports that the input moved in those quarters as the data say."
- **Stored kinds of the 601 documented reasons** (`autumn_record.json`):

| Kind | Reasons |
|---|---|
| Observed | 299 |
| Estimate | 176 |
| Table | 126 |

- **Wording [mine, by pattern]:** 189 quotes use projection words, and 76 of those name a later year. 105 quotes have fewer than three words.
- **Examples from `autumn_record.json`:**

| Case, input | Stored quote | Problem |
|---|---|---|
| SRB-2016, total | "22.1 19.4 17.9 16.5 15.6 15.0" | No input, no year |
| HUN-2008 and MKD-2015, total | "Unemployment rate (a)" | Only a row label |
| ITA-2024, total | "set to decrease to 6.2% in 2026, from 7.7% in 2023" | Three-year projection |
| SVN-2021, total | "projected to decline, reaching 4.4% by 2023" | Projection |
| ITA-2011, youth | "still more than 6 pps. higher than before the crisis" | A level, no movement in the year |

- **Projections to later years break the reader's own rule.** The prompt says "Movements projected for {y + 1} or later are not_stated".
- **What survives [mine]:** with observed movements and no tables, 293 reasons in 194 cases are documented, not 601 in 371. The documented share is 0.135, not 0.29. H5 still holds: 0.048 [0.009, 0.090].
- **What r14 already says:** it prints the "observed" and "no tables" contrasts. It does not say that they halve the counts used in the contribution and the central problem.
- **Smallest change:**
  - Split "documented" into "observed movement", "estimate for the year" and "table row", with counts and share for each.
  - Use the first as the headline.
  - Show a table row with its label and years, or do not call it a quote.
  - Reword line 127 so that an estimate supports only what the report expected.

### R2. The level part is negative at every horizon, but the forecast is not

- **Place:** line 179, "where unemployment is high, both forecasters expect it to fall over the year … They do so at one quarter as well"; contribution (ii), "Both lower the forecast where unemployment is high, at every horizon".
- **Slope of the whole forecast on the level of total unemployment [mine]:**

| Quarters ahead | Trees | Transformer | Mean |
|---|---|---|---|
| 1 | +0.03 [-0.05, 0.10] | +0.09 [-0.06, 0.22] | +0.06 [-0.05, 0.15] |
| 2 | +0.04 [-0.05, 0.24] | +0.04 [-0.12, 0.31] | +0.04 [-0.08, 0.26] |
| 3 | -0.23 [-0.38, -0.14] | -0.18 [-0.35, 0.00] | -0.21 [-0.35, -0.09] |
| 4 | -0.32 [-0.51, -0.21] | -0.29 [-0.49, -0.08] | -0.30 [-0.49, -0.17] |

- **High-unemployment cases [mine]:** in the third of cases with the highest unemployment, the mean forecast change is +0.02, +0.63, -0.37 and -0.56. The observed change is +0.09, +0.71, -0.29 and -0.54. At two quarters both forecasters expect a rise, and they are right.
- **Why:** the base also grows with the level, by +0.21 at two quarters [mine]. It carries season and the scale of the economy. Line 183 mentions season for the observed slopes only.
- **Within economies,** the four-quarter slope of the mean forecast is -0.17 [-0.46, 0.04] [mine]. The within-economy result belongs to the part, not to the forecast.
- **Smallest change:**
  - Write "the level part is negative at every horizon; the forecast itself falls with the level only at three and four quarters".
  - Print the slope of the base beside the slopes of the parts.
  - Describe $b$ in (3) as the mean forecast with past inputs and the context of the case. It is not "the mean forecast of the past origins".

### R3. H5 measures reports against data, and the forecaster adds nothing firm

- **Place:** H5 ("document a larger share of the weight of its last-year parts"), line 166, line 201.
- **The gain with other weights [mine, except the forecaster and no-forecaster gains, which are stored]:**

| Weights | Rule of (9) | Observed, no tables |
|---|---|---|
| Forecaster | 0.093 | 0.048 |
| Size of the change, no forecaster | 0.071 | 0.051 |
| Difference | 0.022 [0.000, 0.046] | -0.003 [-0.019, 0.016] |
| Trees only | 0.044 [0.019, 0.071] | 0.029 [0.002, 0.060] |
| Transformer only | 0.131 [0.082, 0.178] | 0.064 [0.011, 0.119] |

- **Without the total** the forecaster gives 0.032 and no forecaster 0.034 [mine].
- **What drives it:** the gain follows how much weight each member puts on total unemployment.
- Line 201 admits the main point honestly. H5 and its "**Holds**" still read as a property of the reasons.
- **Smallest change:** state H5 as "autumn reports describe the recent inputs of their own economy better than reports of others do". Print the difference row, and put the forecaster-free result in the H5 row.

## Blockers of r13

| | Closed? | Evidence |
|---|---|---|
| N1, period of the document | **Mostly** | Each statement has quarters, (9) asks for at least two, and background is apart (0.015 [-0.002, 0.036]). The old example is replaced. Projections and tables pass the rule (R1) |
| N2, last-year relation reverses | **Yes** | Lines 164, 172 and 181 give both forecasters and the two clearly opposite relations. (8) now needs both intervals |
| N3, three principles | **Yes** | Agreement inside and between forecasters is separate: 24 and 24, 21; 23 and 16, 18. The joined readings are left out |
| N4, one reader | **Yes** | Three readers on 480 cases: 0.097, 0.095 and 0.082, all intervals above zero |
| N5, closest works | **Yes** | [22] to [26] cited, with a sentence on how r14 differs |

The r13 minor points on the 0.3 cut, no change, sampling, the split of "stated otherwise", rates against people employed, and multiple tests are also closed.

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster is the mean of boosted trees and a transformer. Exact nested Shapley values divide each forecast by input, and then by level, last-year changes and older changes. Slopes of these parts on the inputs are compared between the two forecasters. One report for each economy and year, read by three language models, gives each last-year part a quote or a recorded silence. Two biplots and a contrast of two economies show the result.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Quality, strengths*
- The parts add up to the forecast within 2e-15 in all 480 cases [mine].
- All 601 documented quotes are found in the stored texts [mine].
- H5 also holds against economies of the same region: 0.075 [0.041, 0.111], and 0.029 [0.007, 0.054] without the total [mine]. This is a harder test than the printed one, and worth adding.
- The level relations keep their sign when only origins of one year are compared [mine]. Those origins share one set of past origins, so the choice of set does not create the relation. This helps with part of X2.
- Candour is high: "They do not validate the size or sign of the part".

*Quality, weaknesses*
- R1 to R3.
- **Period of calendar-year statements.** 465 of the 601 documented reasons have three quarters, the value that the prompt gives to "in {y}". A yearly average compares two years, not two third quarters. These statements match the change of the annual mean more often (0.71) than the third-quarter change (0.66). Where the two differ, 74 of 148 match the annual mean and 39 the third quarter [mine].
- **H3 fails as written.** It says "in each of the two forecasters", and the trees are clear and negative for three quarters. "**Holds in the transformer**" should read "Not supported as stated; holds in the transformer".

*Clarity*
- The text is short and direct, and the tables carry the evidence well.
- "What is known" (line 12) packs 26 references into one paragraph. A small table of the four closest works would read better.
- In the figure, labels overlap in panel (a) (URY and SWE), and the text is small.

*Significance*
- The use is real, but no analyst has tried it (X4).
- "Total unemployment alone forecasts about as well as the six inputs together", and 0.47 of the last-year weight can almost never be documented.
- Explanations are read at four quarters, where the gain over no change is not established. r14 says so.

*Originality*
- A verbatim quote or a recorded silence for each exact part, with reports of other economies as reference, is a well-argued new combination. The attribution method is known, and r14 says so.

*Over-hedged*
- "The forecaster has to be acceptable, not a record" undersells it. The data support: "The forecaster beats SARIMA and no change over the four-quarter path in both periods, across economies."

**Pertinence.** Good for applied AI and forecasting: "An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives."

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | SHAPformer (2512.20514) [18], which nests past days inside a load input; GRAIL (2610.29036) [15]; 2608.04547 [26] | The panel, and level against movement. The method is known |
| (ii) Relations in two forecasters | Buckmann and Joseph [22, 23]; Hall and Kudlyak [21]: "stable at around one tenth of the current level of unemployment" | 28 economies, six inputs, two families |
| (iii) Documentary record | 2607.18271 [24]: "constrains generation to verifiable evidence" | Exact parts, a quote for each, silence recorded, exchange of reports. Novel as far as the pool and my searches reach |

**Works to add**
- **2609.38869** (2026). It checks claims in stock forecast narratives against linked evidence from temporal SHAP. It is in your `evidence-checked-explanations` pool but not in r14. Its abstract mentions no external documents, so (iii) survives.
- **2603.15821** (2026). Models with the same predictions give different attributions, and the model class drives it, trees included. This is prior work for the last-year finding of (ii). It is not in the pool.
- **2110.13369.** It keeps only what all good models say. `citations.json` uses it for (8), but the text does not cite it.

**Coherence**
- Line 18 calls 0.29 "the share of the reasons". It is the share of the weight. The share of the reasons is 601 of 2,880, or 0.21.
- Line 149 says that the sign of the level was known when H2 was written. The last-year signs by forecaster were also known when H3 was reworded (L72, then L74).

**Adjusted novelty concordance.** The title is safe. Contribution (i) matches its evidence. Contribution (ii) is right for the parts and wrong for the forecast (R2). Contribution (iii) needs the split of R1.

**Equations against the code**

| Eq. | Verdict |
|---|---|
| (1) | Correct. Say that the transformer is a mean of three trained networks |
| (2) | Correct; 1,536 and 786,432 are right |
| (3) | Correct; the description of $b$ omits the context (R2) |
| (4) | Correct. "Neither adds up to the forecast" is wrong for the transformer: the path misses the total by 0.3 to 0.4% [mine], as its theory says. In the trees the miss is 9 to 19%, and for relevance 12 to 16% |
| (5), (6), (7), (8) | Correct and match the code |
| (9) | Matches the code. Inputs without data stay in the denominator; say so |
| (10), (11) | Correct; the planes keep 85% and 86% |

**Sample of documented reasons.** I read 34 drawn at random against their input and period.
- About half are plain sentences on the right input and a period that overlaps the reason. One is CHL-2016, "un aumento de 0,4 puntos porcentuales con respecto al mismo trimestre del año anterior" (read outside the draw, as an example).
- The rest are projections, table fragments or passing mentions, such as SRB-2016 "gains in employment".
- Only 39 of the 259 employment quotes name a rate [mine].
- The Germany and Cyprus quotes are exact, and so are the values in that example.

**Numbers.** The tables of accuracy, relations and H5 match the stored files, and so do the counts and the example. There is one slip: the lowest kappa is 0.915, so line 187 should say 0.91. I did not trace the p of 0.14 or the two seconds per case.

**Citations.** I found no hallucinated reference. [13] and [19] are in no pool, so their claims have no stored quote.

**4. Quality:** 2 fair. It goes to 3 when R1 to R3 are fixed. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 3 good.

**8. Questions**
1. What is a document: an observed movement, or also what the report expected? With the first as headline, Quality goes to 3.
2. Do the level relations hold with other past origins, another replacement and every quarter with the season removed (X2, X3)? If they do, (ii) becomes a firm result. If the one- and two-quarter relations vanish, (ii) must shrink to three and four quarters.
3. Why show the mean forecaster's last-year part of the total, when its members clearly disagree at two and three quarters? Showing both by default would answer it.
4. Does an analyst answer better with the documents than with Shapley values alone? If yes, Significance goes to 3.

**9. Limitations:** yes, mostly. Section 6 is candid. R1 and R2 are missing from it. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 3, Borderline reject. **11. Confidence:** 4. I checked the equations against the code and most numbers, but retrained nothing.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points
- **Line 163:** "both are negative in the five inputs" within economies. In the trees, youth is -0.035 [-0.091, 0.001], so it is not clear.
- **Line 185:** 72 of the 601 documented reasons come from reports issued after December. Line 198 says that these are not at hand, so mark them in the record.
- **Line 203:** the rule for the example was changed after seeing the quotes (L75). Say so.
- **Line 203:** "11 of 28" leaves out two economies whose reports came later, and 2024 is a low year. Over all years it is 371 of 480.
- **Line 205:** with 24 steps, sampling is clearly better in the transformer too: 0.24 against 0.50, difference 0.261 [0.147, 0.452]. Only the 6-step case is open.
- **Tree file:** its note still says "Not published".

## What would raise the score

| Change | Needs | Overall |
|---|---|---|
| R1 to R3 in the text, same-region contrast, works above | Stored results, local | 3, firm; Quality to 3 |
| Also X2 and X3, with (ii) limited to what survives | Local computation, hours | 4 |
| Also X1, with "observed movement" as the declared rule | New data and paid readings | 4, firm |
| Also X4, analysts doing better than with Shapley values alone | People | 5 |

Fix the rule of R1 before paying for X1, or it will repeat the problem.

## `owed`
- Your decision on what counts as a document (question 1).
- The slope of the base and of the forecast beside those of the parts.
- X2 and X3, which are local and decide how strong (ii) is.

## `contribution_type`, judged on r14

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's forecast moves and which reasons a report describes. The documentary record of contribution (iii), the share (9) and the contrast (10) serve that reader on real data for 28 economies. The exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 42, "why": "It joins exact parts, relations in two forecasters and documents with intervals, but the attribution method is known and the evidence is one panel."},
    "Theory": {"score": 5, "why": "Equations (2), (3) and (10) are correct standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 77, "why": "Real public data, a named reader, SARIMA as a non-ML rival and one report for each case fit the type; a cleaner definition of document and a test with analysts (X4) are missing."},
    "Concept & Feasibility": {"score": 56, "why": "A quote or a recorded silence for each exact part is a new idea shown on 480 cases, but half of the documents are projections or table rows and its use is untested."},
    "Negative Results": {"score": 32, "why": "Reports do not test the explanation, the two forecasters disagree on recent changes and the joined reading loses to sampling, but the central hypotheses are positive."}
  }
}
```

Sources:
- [Using LLMs for Explainable, Data-Driven Insight Generation from Time Series](https://arxiv.org/abs/2607.18271)
- [Reasoning Externalization for Faithful Large Language Model Narratives of Stock Return Predictions](https://arxiv.org/abs/2609.38869)
- [Hypothesis Class Determines Explanation](https://arxiv.org/abs/2603.15821)
- [Partial Order in Chaos: Consensus on Feature Attributions in the Rashomon Set](https://arxiv.org/pdf/2110.13369)
- [Explainable time-series forecasting with sampling-free SHAP for Transformers](https://arxiv.org/pdf/2512.20514)
- [GRAIL](https://arxiv.org/pdf/2610.29036)
- [Attributing Differences Between Forecast Runs to Input Changes](https://arxiv.org/pdf/2608.04547)
- [Opening the Black Box (Buckmann and Joseph, chapter)](https://link.springer.com/chapter/10.1007/978-3-030-66891-4_3)
