# Review of r15 (proposal mode)

**Verdict: overall 3 (Borderline reject), confidence 4.** r15 closes R1, R2 and R3 of the r14 review. The equations are correct and match the code, `robust.py` does what the text says, and nearly every number matches the stored results. Three new blockers remain. All three can be fixed with stored results.

- **B1.** "A recent rise is read in two ways" is true of one part, not of the forecast. The forecast of the trees rises after a rise in unemployment, about as much as that of the transformer. This is the R2 mistake again, on the last-year change.
- **B2.** With observed sentences only, the H5 gain comes from the Latin American reports. In the 381 cases with a European Commission report it is not established.
- **B3.** "Long-term unemployment" is the share of the unemployed who are long-term, not a rate. The text never says so, and H2 and the document rule treat it as a rate.

Results marked **[mine]** are post hoc and need your own rerun.

## `did`

**Read**
- **Proposal:** r15 in full, its tree and `fig_documented_biplots.pdf`.
- **Log:** L66 to L87.
- **Code, in full:** `robust.py`, `robust_read.py`, `quarters.py`, `quarters_read.py`, `by_forecaster.py`, `observed.py`, `autumn_reading.py`, `autumn_record.py`, `documented_figure.py`.
- **Code, in part:** `common.py`, `shapley.py`, `hybrid.py`, `evidence_rag.py`.
- **Results:** `robust.json`, `observed.json`, `autumn_reading.json`, `quarters.json`, `by_forecaster.json`, the raw answers, `autumn_packets.json` and the stored parts of the new readings.
- **READMEs:** `multi-output-forecasters` (last sections) and `evidence-rag-recent`.
- **Pool:** `sota-pool/candidates.json`, one round pool and `.papersmith/citations.json`.
- **Rules:** `skills/paper-writing/references/paper-review.md`. The `.claude/skills/` copy does not exist here.
- **r14 review:** its verdict lines appeared early, in a batch with other files. I read the rest after the code and the quotes, and before computing B1 and B2.

**Ran.** Read-only scripts in `/tmp/claude-1000/s/013779302604/scratchpad/judge15/`, each under 15 seconds. I retrained neither forecaster.

**Searched.** Generic web searches, two arXiv pages and one IZA page. The NBER page refused access.

**Working tree.** `.papersmith/manuscript_graph.json` changed at 16:30 while I worked. None of my scripts writes there.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r15.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

### B1. The two forecasters agree on a recent rise; only its division among correlated inputs differs

- **Place:**
  - line 10: "What a rise of total unemployment in the last year does depends on the forecaster"
  - line 211: "The trees expect it to turn back within three quarters"
  - H3, line 166
- **Slopes on the last-year change of total unemployment, every quarter, season removed [mine, except the first two rows, which are stored]:**

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Part of the total, trees | -0.07 | -0.08 | -0.08 | +0.02 |
| Part of the total, transformer | +0.10 | +0.18 | +0.25 | +0.32 |
| Total, youth and low education together, trees | +0.02 [-0.01, 0.07] | +0.11 [0.06, 0.18] | +0.17 [0.10, 0.26] | +0.25 [0.19, 0.32] |
| The same, transformer | +0.12 [0.07, 0.16] | +0.20 [0.13, 0.27] | +0.26 [0.18, 0.34] | +0.31 [0.24, 0.39] |
| **Whole forecast, trees** | **+0.06 [0.01, 0.13]** | **+0.16 [0.08, 0.26]** | **+0.22 [0.11, 0.36]** | **+0.30 [0.20, 0.45]** |
| **Whole forecast, transformer** | **+0.12 [0.06, 0.18]** | **+0.20 [0.12, 0.31]** | **+0.26 [0.13, 0.41]** | **+0.30 [0.14, 0.47]** |

- **Why:** the last-year changes of the three rates move together (correlation 0.79 between total and youth, 0.69 between total and low education). The trees credit the rise to low education, and the transformer credits it to the total.
- **It is robust [mine]:** the three rates together are positive and clear in both forecasters from two quarters on in four readings: the text's sample, the first other sample, the near replacement and every quarter. I did not run the other samples or the past of the same economy.
- **With third quarters alone,** both whole forecasts rise clearly only at three and four quarters.
- **This is good news.** The evidence supports a stronger sentence: "Both forecasters expect part of a recent rise to go on. They disagree on which unemployment rate carries it."
- **Smallest change:**
  - Print the whole forecast and the group of three rates beside the parts, as r15 already does for the level.
  - Rewrite lines 10, 166 and 211.
  - State H3 for the forecast and for the part separately.
  - Say that a sign for one rate among correlated rates belongs to the division.

### B2. The H5 gain comes from Latin American reports

- **Place:** H5 (line 44), its row (line 168) and contribution (iii) (line 10).
- **Gain by source, observed sentences [mine; the first row reproduces the stored value]:**

| Cases | Documented share | Own minus all others | Own minus others with the same kind of source |
|---|---|---|---|
| All, 480 | 0.13 | 0.048 [0.009, 0.090] | |
| European Commission report, 381 | 0.09 | 0.009 [-0.024, 0.047] | 0.026 [-0.006, 0.064] |
| ECLAC or national report, 99 | 0.29 | 0.200 [0.125, 0.273] | 0.091 [0.021, 0.166] |

- **Why:** ECLAC notes compare January to September with the year before. Commission chapters often give estimates for the year. The first kind has 1.84 observed statements of the period per case, and the second 0.64.
- **The wider rule is different.** With estimates and tables, the Commission cases do hold: 0.087 [0.048, 0.134], and 0.078 [0.038, 0.125] against Commission reports only.
- **Consequence:** "Holds, as a property of the reports" is too general. It holds for reports that describe the past year. r15 splits H5 by period and issue date, but not by source.
- **Smallest change:** print this table, limit H5 to what it shows, and give the documented share by source.

### B3. Long-term unemployment is a share, not a rate

- **Place:** line 41, "each of the four unemployment inputs (total, youth, low education, long-term)"; line 129, "while the data are rates"; lines 48 and 165.
- **Evidence:** the input is `ltu12` (`common.py`). In the panel its median is 32, and the 5th and 95th percentiles are 2 and 71 [mine]. Total unemployment has a median of 6.8. It is the percentage of the unemployed who are long-term.
- **What it breaks:**
  - H2 joins three rates and a composition. A high share is not "high unemployment".
  - The cut of 0.3 points is small for it: its median yearly change is 2.9 points, against 0.6 for the total.
  - Two of its four documents speak of a rate. PRT-2017: "reduced substantially both the headline and long-term unemployment rates". CYP-2018: "reducing their unemployment rates to 19% and 2.5%".
  - The readers were asked only about "long-term unemployment" (`evidence_rag.py`, line 33), so they could not separate the two.
- **Smallest change:**
  - Define the input in Section 1.
  - Write H2 as "three unemployment rates and the long-term share".
  - Mark those two documents as speaking of another measure.
  - Correct line 129.

## Blockers of r14

| | Closed? | Evidence |
|---|---|---|
| R1, projections and tables counted as documents | **Yes** | (9) counts observed sentences only. Estimates (182) and table rows (126) have their own rows, and all 293 quotes are in the stored texts [mine]. A few quotes are still weak (see the sample) |
| R2, the level part against the forecast | **Yes, for the level** | Line 193 says that the forecast does not fall at one and two quarters in third quarters. The base and the whole forecast have their own rows. The same mistake returns for the last-year change (B1) |
| R3, the forecaster adds nothing | **Yes** | H5 is reworded. Its row gives 0.051 without a forecaster and the difference, -0.003 [-0.020, 0.015] |

## Is the rewording of H2 disclosed well enough?

**Partly.** Line 165 says "It was worded for six inputs in r14; the level of participation and of employment is not firm". Three things are missing:

- **The reason and the moment.** L85 says that H2 was reworded "after these results". Line 151 says only that the signs were known, and line 41 says nothing. A reader of the hypotheses alone would take H2 as set in advance.
- **The verdict of the old H2.** With six inputs, 14 of 24 levels are firm. By the reading that L81 fixed before computing, one sign in both, it is 21 or 22 of 24 in every reading. Both numbers are in the text, but not in the H2 row.
- **The tree.** Its status says "under every choice of the explanation". It should say "under the choices tried". It also does not mention the rewording.

**Suggested text for H2:** "Reworded after X2 and X3. With the six inputs of r14, 14 of 24 levels are firm."

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster is the mean of boosted trees and a transformer. Exact nested Shapley values divide each forecast by input, and then into level, last-year changes and older changes. The slopes of the parts on the inputs are compared between the two forecasters, and again with other past origins, a near replacement and every quarter. Three language models read one public report per economy and year, and each last-year part receives a quote of an observed movement or a mark of what is missing. Two biplots and a contrast of two economies show the result.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Quality, strengths*
- The parts add up to the forecast within 2e-15, in the text's sample and in the near replacement [mine]. The stored parts are reproduced to 4e-16.
- The rule for the new readings was fixed before computing (L81) and followed. The relations that failed are named.
- **An unreported strength:** when each economy is compared with its own mean, 17 of the 18 firm relations stay clear in both forecasters, with third quarters and with every quarter [mine]. Only youth at four quarters is lost, in the trees. This answers much of line 195 and deserves a sentence.
- **A linear ridge model gives the same sign, clearly, in 11 of the 14 firm levels [mine].** The exceptions are the three of the long-term share. This supports the level relation. It also shows that the relation needs no complex forecaster, so say so.
- Candour is high: "They do not validate the size or sign of the part".

*Quality, weaknesses*
- B1 to B3.
- **The within-economy outcomes prove little.** Line 195 sets the forecast, -0.08, against the outcomes, -0.32 [-0.69, -0.09]. Subtracting a mean that includes the future gives a negative slope even to a random walk. Simulated walks with this panel's dates and variability give -0.49 [-0.72, -0.22] at four quarters [mine]. Drop the comparison or print this reference. The slopes between economies do not have the problem: the same walks give -0.01.
- **Firm means one sign, not one size.** At four quarters the level part of the total is -0.09 in the trees and -0.54 in the transformer. "By an amount near the one seen in the outcomes" is true of the whole forecast only.
- **Counts pass as rates in one direction.** Line 129 excuses disagreements because reports count people employed. Yet only 23 of the 127 documented employment quotes name a rate [mine, by pattern]. H5 survives if the others are dropped: 0.039 [0.003, 0.080] [mine].

*Clarity*
- The text is direct, and the tables carry the evidence well.
- Line 12 packs 29 references into one paragraph. A small table of the closest works would read better.
- In the figure, labels still overlap in panel (a) (URY and SWE).

*Significance*
- The use is real, but no analyst has tried it (X4).
- About half of the last-year weight can only be shown with data, and 0.13 is documented.
- "Total unemployment alone forecasts about as well as the six inputs together". The proposal says so.

*Originality*
- A verbatim quote or a recorded silence for each exact part, with the reports of other economies as reference, is a well-argued new combination.
- The attribution method is known, and r15 says so.

*Over-hedged*
- Line 211 leaves the reader with two forecasters that contradict each other. The stronger sentence of B1 is supported.

**Pertinence.** Good for applied forecasting: "An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives."

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | 2512.20514 [18], 2610.29036 [15], 2608.04547 [26] | The panel, and level against movement. The method is known |
| (ii) Relations in two forecasters | Buckmann and Joseph [22, 23]; Hall and Kudlyak (next point) | Read in forecasters, by input and horizon, under other choices of the explanation |
| (iii) Documentary record | 2607.18271 [24]: "constrains generation to verifiable evidence" | A quote or a silence for each exact part, and the exchange of reports. Novel as far as the pool and my searches reach |

- **The level relation is already known outside the United States.** Lines 12 and 191 say it is known "for the United States" [21]. Hall and Kudlyak, "The Inexorable Recoveries of US Unemployment" (10.3386/w28111), is in your pool. Its abstract says that similar properties hold "for the unemployment rates of six other advanced countries". The published version (10.1016/j.jmoneco.2022.06.003) extends this to many other emerging and advanced countries. Cite it, and claim the reading of the forecasters, not the cross-country fact.
- **A work to add:** "Explanation Multiplicity in SHAP" (2601.12654). It studies how SHAP values change between runs and with the background. It is in a round pool, and is the closest precedent for reading (a).
- **The near replacement** is close to the conditional estimates of [11]. Say so in Section 2.

**Coherence**

| Claim | Traced to | Result |
|---|---|---|
| (i) Parts add up and are exact | (2), (3), stored parts | Holds |
| (ii) High unemployment lowers the forecast at every horizon, season removed | `robust.json` | Holds in each forecaster |
| (ii) 18 of 24 relations stay | `robust.json` | Holds: 14 levels and 4 last-year changes |
| (ii) The effect of a recent rise depends on the forecaster | One part only | Wrong for the forecast (B1) |
| (iii) A sentence that saw the movement | `observed.json` | Holds, with a few weak quotes and B2 |

**Adjusted novelty concordance.** The title is safe. Contribution (i) matches its evidence. Contribution (ii) is right for the level and wrong for the recent rise. Contribution (iii) needs the split by source.

**Equations against the code**

| Eq. | Verdict |
|---|---|
| (1), (3), (10) | Correct |
| (2) | Correct; the weights, 1,536 and 786,432 are right |
| (4), (5) | Correct, including the sign and the sum over earlier quarters |
| (6), (7), (8) | Correct and match the code |
| (9) | Correct; weights without data stay in the denominator, as the text now says |
| (11) | Consistent with the figure; I did not trace how the direction is computed |

**`robust.py` against the text**

| Text | Code |
|---|---|
| Past origins known before the year | Yes. In the two years checked, the last origin is the third quarter of the year before |
| Three other samples | Yes, drawn from 138 past origins in 2008 and more later |
| Near replacement | Yes, the 16 nearest in the pieces kept. With nothing kept it uses the sample of the text, so the base does not change; line 114 does not say this |
| Past of the same economy | Yes, with at least three origins, so 462 cases. The last-year change is also taken against that past. The text gives neither detail |
| Season removal | Yes, as described |

In the near replacement, 12 to 29% of the past origins come from the same economy, against 4% at random [mine].

**Sample of documented reasons.** I drew 60 of the 293 at random and then read all the quotes.
- **In the sample:** about 54 are plain sentences on the right input and an overlapping period. Two do not show the movement, and about four are weak.
- **Quotes that do not show the movement, from the sample and the full reading:**

| Case, input | Stored quote | Problem |
|---|---|---|
| PER-2021, employment, rise | "seguían sin recuperarse más de 149.000 puestos de trabajo" | Compares with 2019 and says jobs are still missing |
| ITA-2011, youth, rise | "still more than 6 pps. higher than before the crisis" | A level; the r14 review already named it |
| URY-2023, participation, rise | "por encima de la cifra anotada previo a la pandemia" | Compares with before the pandemic |
| COL-2010, employment, rise | "la tasa de desempleo nacional se mantuvo en" | Cut before its figure |

- **Other scope:** 14 quotes speak of Lima, urban areas or cities, or insured workers in Mexico [mine]. The data are for the whole country.
- **In the example:** the Germany and Cyprus quotes on total unemployment are exact. Germany's employment is "documented" as stable by "As employment growth flattened", which is weak.

**Numbers.** The tables of accuracy, relations, firm relations, marks and H5 match the stored files. I did not trace the p of 0.14 or the two seconds per case.

**Citations.** I found no hallucinated reference.

**4. Quality:** 2 fair. It goes to 3 when B1 to B3 are fixed. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 3 good.

**8. Questions**
1. Do you want the sign of a recent rise for the forecast, for the unemployment rates together, or for the total alone? With the first two beside the third, (ii) gets stronger and Quality goes to 3.
2. Does H5 speak of all reports or of those that describe the past year? If the split by source is printed and the claim follows it, B2 closes.
3. Why keep the long-term share among the unemployment inputs? Without it, 11 of 12 levels are firm.
4. Has a person checked a sample of the quotes? Precision of 0.9 or more on a random sample would make (iii) firm.
5. Does an analyst answer better with the documents than with Shapley values alone? If yes, Significance goes to 3.

**9. Limitations:** yes, mostly. Section 6 is candid. B1 to B3 and the lack of a human check of the quotes are missing. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 3, Borderline reject. **11. Confidence:** 4. I checked the equations against the code and most numbers, but retrained neither forecaster.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points
- **Line 243:** "4 of 28" counts only reports issued by December, but "194 of 480" counts all of them. For 2024 it is 6 with all reports. By December, over all years, it is 153 of 421.
- **Lines 199 to 205:** the table omits that one level is clearly opposite in two of the three other samples.
- **Tree:** H2 and H3 name X2 and X3, but Section 5 lists only X1 and X4. Mark them as done.
- **Line 207:** give the size of the firm last-year relations. They are small, -0.02 to -0.07.

## What would raise the score

| Change | Needs | Overall |
|---|---|---|
| B1 to B3, the H2 note, the works above and the minor points | Stored results and text | 4; Quality to 3 |
| Also a ridge model as a third forecaster, and the 17 of 18 within economies | Local computation | 4, firmer |
| Also a person checking about 100 random quotes | People, a small task | 4, firm |
| Also X1, with the observed rule and the split by source declared first | New data and paid readings | 4, firm, with H5 tested |
| Also X4, analysts doing better than with Shapley values alone | People | 5 |

Fix B2 before paying for X1. With the observed rule, Commission reports may again show no gain.

## `owed`
- Your decision on how H3 is stated (question 1).
- The scope of H5 by source (question 2).
- The definition of the long-term input and its place in H2 (question 3).
- A note at H2 saying when and why it was reworded.

## `contribution_type`, judged on r15

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's forecast moves and which reasons a report saw. The record of contribution (iii), the share (9) and the contrast (10) serve that reader on public data for 28 economies. The exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 45, "why": "Relations checked under other origins, another replacement and every quarter are solid work, but the attribution method is known and the evidence is one panel."},
    "Theory": {"score": 5, "why": "Equations (2), (3) and (10) are correct standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 79, "why": "Real public data, a named reader, SARIMA as a non-ML rival and a clear definition of document fit the type; a test with analysts (X4) is missing."},
    "Concept & Feasibility": {"score": 55, "why": "A quote or a recorded silence for each exact part is a new idea shown on 480 cases, but it documents 0.13 of the weight and its gain rests on Latin American reports."},
    "Negative Results": {"score": 33, "why": "Reports do not test the explanation, joining principles loses to sampling and H3 fails as stated, but the central claims on level and documents are positive."}
  }
}
```

Sources:
- [The Inexorable Recoveries of Unemployment (IZA page)](https://www.iza.org/en/publications/dp/15135/the-inexorable-recoveries-of-unemployment)
- [The Inexorable Recoveries of Unemployment (journal record)](https://econpapers.repec.org/RePEc:eee:moneco:v:131:y:2022:i:c:p:15-25)
- [Explanation Multiplicity in SHAP](https://arxiv.org/abs/2601.12654)
- [Using LLMs for Explainable, Data-Driven Insight Generation from Time Series](https://arxiv.org/abs/2607.18271)
- [Reasoning Externalization for Faithful Large Language Model Narratives of Stock Return Predictions](https://arxiv.org/pdf/2609.38869)
- [Opening the Black Box (Buckmann and Joseph, chapter)](https://link.springer.com/chapter/10.1007/978-3-030-66891-4_3)
