# Review of r16 (proposal mode)

**Verdict: overall 4 (Borderline accept), confidence 4.** r16 closes B1 and B3 of the r15 review and partly closes B2. Every number I checked matches the stored results, apart from one rounding. Three new blockers remain, and all need only text and stored results.

- **N1.** r15 printed two null results for H5, and r16 drops them. Of the 99 reports that carry H5, 59 came out after December, too late for the forecast.
- **N2.** H5 is limited to "reports that look back", but it was split by who issued the report. The measure mixes how often a report speaks with whether it is right. When a Commission sentence does speak, it also fits its own economy better.
- **N3.** The within-economy slopes are in a different unit from the pooled ones. In the same unit the level part hardly shrinks. With the regression r16 uses for H3, the whole forecast does fall within economies.

N2 and N3 mostly make r16 claim less than its evidence allows. Results marked **[mine]** are post hoc and need your own rerun.

My provisional scores, fixed before opening the r15 review, were Quality 3, Clarity 2, Significance 2, Originality 3, Overall 4. Clarity rose to 3 because the text matches the code closely enough to reproduce.

## `did`

**Read**
- **Proposal:** r16 in full, its tree, its differences from r15, and `fig_documented_biplots.pdf`.
- **Earlier review:** `docs/EXPLAINED-FORECAST-r15-REVIEW.md`, after forming my opinion.
- **Code:** `robust.py`, `robust_read.py` and `observed.py` in full; `common.py`, `hybrid.py` and `by_forecaster.py` in part.
- **Results:** `robust.json`, `observed.json` (all 293 documented quotes, some cut at about 300 characters), `autumn_reading.json`, `attribution_check.json`, and part of `exact_accuracy.json`.
- **Log and README:** L80 to L94, and the README sections on L81, L82 and L90.
- **Pool:** `sota-pool/candidates.json` (125 records).
- **Rules:** `skills/paper-writing/references/paper-review.md`. The `.claude/skills/` copy does not exist here.

**Ran.** `rel.py`, `rel2.py`, `h5.py`, `h5b.py`, `units.py` and `last.py`, all in `/tmp/claude-1000/s/013779302604/scratchpad/judge16/`. `rel.py` stopped at its last step, which `rel2.py` completes. I retrained nothing.

**Searched.** Two generic web searches, one arXiv page, one IZA page and one CEUR paper.

**Working tree.** Clean at the end.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r16.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

### N1. Two null results for H5 were dropped, and most of its reports arrive too late

- **Place:** the H5 row, contribution (iii) and line 266.
- **What r15 said:** "in 2017-2025, 0.034 [-0.015, 0.088], and with reports issued by December, 0.033 [-0.007, 0.077], it is not established". Both values are still in `observed.json`. r16 has neither, nor the gains by region (0.036) and without the total (0.025).
- **Why it matters:** line 266 says the 59 late reports are not at hand when the forecast can be made. All 59 belong to the 99 cases that carry H5, and they give 66 of that group's 129 documents.

| Observed sentences | Cases | Own minus all others | Own minus others of the same source |
|---|---|---|---|
| All, by December | 421 | 0.033 [-0.007, 0.077] | 0.038 [0.004, 0.074] [mine] |
| ECLAC and national, by December [mine] | 40 | 0.260 [0.130, 0.395] | 0.152 [0.024, 0.278] |
| ECLAC and national, after December [mine] | 59 | 0.159 [0.083, 0.228] | 0.050 [-0.033, 0.125] |
| ECLAC and national, 2008-2016 [mine] | 44 | 0.234 [0.117, 0.356] | 0.153 [0.034, 0.262] |
| ECLAC and national, 2017-2025 [mine] | 55 | 0.173 [0.083, 0.258] | 0.041 [-0.042, 0.128] |

- **The good news:** the reports a user could have in time hold in both comparisons. There are only 40 of them.
- **Smallest change:** restore the two nulls and add this split.

### N2. H5 names a trait of the report but tests its issuer

- **Place:** H5, its row, and contribution (iii): "the European ones, which mostly give estimates for the year, do so only when estimates count".
- **Source is region here.** `observed.py` splits by document title. Of the 99 "look back" cases, 98 are Latin American and one is Turkey.
- **The measure mixes two things.** ECLAC and national reports make 1.84 observed statements per case, and the Commission 0.64 [mine]. Reports that say more match more, whether own or exchanged. That is why 0.200 falls to 0.091 against the same source.
- **Given that a sentence speaks,** share right, own minus exchanged [mine]:

| Reports | Statements | Own right | Against all others | Against the same source |
|---|---|---|---|---|
| All | 411 | 0.69 | 0.219 [0.132, 0.310] | 0.190 [0.102, 0.284] |
| Commission | 231 | 0.68 | 0.194 [0.106, 0.294] | 0.133 [0.026, 0.244] |
| ECLAC and national | 180 | 0.71 | 0.251 [0.123, 0.396] | 0.263 [0.123, 0.418] |
| By December | 310 | 0.71 | 0.247 [0.151, 0.353] | 0.205 [0.101, 0.315] |

- The first two columns are for the comparison with all others. In 2017-2025 the Commission alone is not clear: 0.124 [-0.003, 0.262].
- **A stronger sentence is supported:** "When a report states an observed movement, it fits its own economy better than another, in both kinds of source. Commission reports state one less often."
- **Smallest change:** print how often reports speak and how often they are right as two numbers. Then state H5 on the second, or call the current split "by source".

### N3. The within-economy paragraph compares slopes in two units

- **Place:** line 206, "Part of this is a difference between economies" and "The whole forecast is not clearly lower, -0.08 [-0.24, 0.02]".
- **The unit.** `slopes` in `robust_read.py` standardizes again after each economy's mean is removed. The deviation of the level is then 0.545 of the panel's [mine]. The text does not say so and sets -0.05 and -0.27 beside -0.09 and -0.54.

| Four quarters, per panel deviation [mine] | Pooled | Within economies |
|---|---|---|
| Level part of the total, trees | -0.09 | -0.09 [-0.16, -0.05] |
| Level part of the total, transformer | -0.54 | -0.50 [-0.81, -0.30] |

- **The model.** H3 is read with level and last-year change together. The paragraph leaves the change out. With both, within economies:

| Whole forecast on the level, per panel deviation [mine] | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Trees | -0.05 [-0.14, 0.01] | -0.12 [-0.28, -0.03] | -0.19 [-0.44, -0.07] | -0.21 [-0.48, -0.06] |
| Transformer | -0.10 [-0.26, -0.03] | -0.16 [-0.40, -0.04] | -0.28 [-0.63, -0.09] | -0.35 [-0.74, -0.14] |

- The last-year change stays clear at every horizon in both.
- **Consequence:** H3 also holds within economies, except for the level at one quarter in the trees. This links it better to recoveries [21, 30], which happen inside a country. Keep the warning about outcomes, which is right.
- **Smallest change:** give one unit, add this table and rewrite the paragraph.

## Blockers of r15

| | Closed? | Evidence |
|---|---|---|
| B1, a recent rise | **Yes** | H3 is on the whole forecast, and the parts stand beside it |
| B2, H5 by source | **Partly** | The split is printed and matches `observed.json`. The label, the mix of frequency and accuracy, and the lost nulls remain (N1, N2) |
| B3, long-term share | **Yes** | Section 1 defines it, H2 excludes it and two documents carry a note. The cut of 0.3 points is still applied to it without a reason |

| Point of r15 | State |
|---|---|
| "4 of 28" against "194 of 480" | Closed: 153 of 421 is given |
| Level clearly opposite in two samples | Closed |
| X2 and X3 in tree and text | Closed |
| Size of the firm last-year relations | Closed |
| 17 of 18 within economies | Closed, but see N3 |
| Outcomes within economies | Closed |
| One sign, not one size | Closed, Section 6 |
| Employment quotes that name no rate | Closed: 0.038 [0.002, 0.077] |
| Near replacement close to [11] | Closed |
| Table of closest works; works [30] and [31] | Closed; scope of [30] is a minor point below |
| Overlapping labels in the figure | Closed |
| Weak quotes | Partly: six are named, more exist |
| Linear ridge model gives the same level sign | Open: not mentioned |
| A person checks the quotes; analysts (X4) | Open, and disclosed |

## Audit of the numbers

| Claim | Result |
|---|---|
| Whole forecast after a recent rise, eight values | Match `robust.json` |
| Level and change in one regression (H3) | Recomputed, all match. Signs hold in 2008-2016, in 2017-2025, without 2020-2021 and leaving out each economy. By period, the change in the trees at one quarter includes zero [mine] |
| Three rates together, clear from three quarters in seven readings | Matches |
| H2, 11 of 12 firm | Matches `verdict`; youth at one quarter is lost in the near replacement |
| 14 levels and 4 last-year changes firm | Matches |
| 17 of 18 within economies | Matches; youth at four quarters in the trees is -0.017 [-0.042, 0.001] |
| H5 by source | Recomputed, matches |
| Commission with estimates and tables, 0.087 [0.048, 0.131] | Recomputed, matches, but I found it in **no stored file** |
| H4 | Matches `attribution_check.json` |
| Six weak quotes and 0.047 without them | Match; 14 quotes on cities or insured workers also match |
| Correlations 0.83 and 0.70 | Pairwise 0.82 and 0.70; complete cases 0.83 and 0.72. One is from each |

I did not trace the interval of H1, the p of 0.14, the error of 0.86 and 1.17, or the seconds per case.

## Is the rewording disclosed well enough?

**Mostly yes.** H2, H3 and H5 each carry a note where they are stated. Section 4 calls everything exploratory except H4, and the log agrees (L85, L90, L92). Three gaps remain:

- **H3** does not say that its earlier wording failed. r15 recorded "not supported as stated".
- **H5** does not say that the period and date splits were null (N1).
- **The verdict column** gives the same bold "Holds" to the declared H4 and to three hypotheses rewritten to fit. Write "Holds, exploratory" for H2, H3 and H5.

**Sentences that still claim too much**
- **Line 202, "two forecasters of different families have learnt it".** The r15 review found that a linear ridge model gives the same sign in 11 of the 14 firm levels. The relation does not need these forecasters.
- **"11 of 12".** These are not twelve separate confirmations. Youth and low-education levels correlate 0.92 and 0.77 with the total [mine], and the four horizons share the same origins.

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster is the mean of boosted trees and a transformer. Exact nested Shapley values divide each forecast by input and into level, last-year changes and older changes. Both forecasters lower the forecast when unemployment is high and raise it after a recent rise, though they credit different rates. Three language models read one public report per economy and year, and each last-year part receives a verbatim quote or a mark of what is missing. Two biplots and a contrast of two economies show the result.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Quality, strengths*
- H3 is stable under every check I tried.
- Relations are tested under other origins, another replacement and every quarter, and the ones that fail are named.
- Candour is high: "They do not validate the size or sign of the part."

*Quality, weaknesses*
- N1 to N3.
- H1, the precondition, holds over economies only. At four quarters, the horizon of most explanations, the gain is not established.
- The six inputs do not improve on total unemployment alone, so five of the six reasons explain inputs with no established gain in accuracy.

*Clarity*
- The tables carry the evidence well, and the table of closest works is a clear gain.
- Contribution (iii) packs about eight statements into one item. Split it.
- Section 4 has many intervals inside sentences. Move the within-economy and by-source results into tables.

*Significance*
- The use is real, but no analyst has tried it.
- Only 0.13 of the last-year weight is documented. Low education has no document at all, yet it is the largest last-year input of the trees, 0.33 of the weight [mine]. Say this: the reason the trees give for a recent rise can never be documented here.

*Originality*
- A quote or a recorded silence for each exact part, with exchanged reports as reference, is a well-argued new combination.
- The attribution method and the recovery fact are known, and r16 says so.

*Over-hedged*
- Line 206 (N3) and "do so only when estimates count" (N2).

**Pertinence.** Good for applied forecasting: "An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives."

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | [18], [15], [26] | The panel, and level against movement |
| (ii) Relations in two forecasters | [22, 23]; [28]: models "with identical predictive behavior can produce substantially different feature attributions" | Read by input and horizon, and on the whole forecast |
| (iii) Documentary record | [24]: "constrains generation to verifiable evidence" | No text is generated; silences are recorded; reports are exchanged. Novel as far as the pool and two searches reach |

- **A work to add:** Sobczak, Keleşoğlu and Domańska, "Knowledge-Graph-Grounded Multimodal Explanations for Trustworthy Time-Series Forecasting in DevOps Systems" (CEUR-WS Vol-4318). It joins SHAP to retrieved knowledge and "automatically validates citations and factual claims". It differs because it generates text from rules, not from dated public reports. It narrows (iii) but does not hold the idea.
- **Two pool works to consider:** "Making text count" (10.1002/jae.2907) and the news-sentiment study (10.1016/j.techfore.2025.124094). Both put text into the forecast; r16 puts it beside the reasons.

**Coherence**

| Claim | Result |
|---|---|
| (i) Parts add up and are exact | Holds by (2) and (3) |
| (ii) High level lowers, recent rise raises | Holds in both forecasters |
| (ii) 18 of 24 relations stay | Holds |
| (ii) "By an amount near the one seen in the outcomes" | Holds for the whole pooled forecast |
| (iii) Reports that look back document their own economy better | Holds by source, not shown by the trait (N2) |
| (iii) European reports only with estimates | Contradicted when a sentence speaks (N2) |

**Adjusted novelty concordance.** The title is safe. Contributions (i) and (ii) match their evidence. Contribution (iii) needs N1 and N2.

**Citations.** I found no hallucinated reference among those I checked. [18] is not in `candidates.json` under its arXiv number.

**4. Quality:** 3 good. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 3 good.

**8. Questions**
1. Does H5 speak of how often a report documents a reason, or of whether it is right when it speaks? Stated on the second, it holds for both sources, and (iii) gets firmer.
2. Must a document exist when the forecast is made? If yes, the 59 late reports leave the main result, and the score holds only if the 40 remaining cases are shown.
3. Will you state H3 within economies too? It would raise my confidence that this is a movement over time.
4. What does a linear model add or lose as a third reader of the level? If it gives the same relations, say what the two forecasters are for.
5. Do analysts answer better with the documents than with Shapley values alone? If yes, Significance goes to 3 and Overall to 5.

**9. Limitations:** yes, mostly. Section 6 is candid. Add the late reports, the confounding of source with region, and the lack of any document for low education. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 4, Borderline accept. **11. Confidence:** 4. I recomputed the central tables, but retrained nothing and checked the equations less closely than the code.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points

- **More weak quotes of the same kind:**
  - PRT-2010, long-term: "more than half of the unemployed now being out of work for longer than one year" is a level. With the two already noted, only ITA-2011 of the four long-term documents shows a movement of the share.
  - URY-2021 employment compares with February 2020.
  - URY-2023 employment gives a level.
  - CHL-2019 participation speaks of the supply of workers from immigration.
  - CZE-2013 employment speaks of part-time work.
  - Dropping these, the six already named and Germany 2024 employment leaves 0.047 [0.009, 0.087] [mine], so H5 does not depend on them.
- **Store the 0.087** for Commission reports in `observed.json`.
- **Row of [21, 30]:** the later version covers "many other emerging and advanced countries", not six.
- **H3 row:** its third-quarter sentence uses the level alone, after a joint regression. With both, the transformer at three quarters is clear: -0.19 [-0.44, -0.05] [mine].
- **The cut of 0.3 points** has no stated reason for any input.
- **Contribution (iii):** "Latin America above all" can be exact: 98 of 99.
- **Correlations:** use 0.82 and 0.70.

## What would raise the score

| Change | Needs | Overall |
|---|---|---|
| N1 to N3, the notes on H3 and H5, and the minor points | Text and stored results, with short reruns of seconds to minutes | 4, firm |
| Also a ridge model as a third reader | New local computation | 4, firmer |
| Also a person checking about 100 random quotes | People, a small task | 4, firmer |
| Also X1, with accuracy given a sentence and issue date declared first | New data and paid readings | 4, with H5 tested |
| Also X4, analysts doing better than with Shapley values alone | New data from people | 5 |

Settle N2 before paying for X1. Section 5 now declares the split by source as its rule, which would test the wrong thing.

## `owed`

- What H5 measures: frequency, accuracy or both (question 1).
- Whether late reports count (question 2).
- The two null results of r15 back in the text.
- One unit for the within-economy slopes.

## `contribution_type`, judged on r16

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's forecast moves and which reasons a report saw. The record of contribution (iii), the share (9) and the contrast (10) serve that reader on public data for 28 economies. The exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 48, "why": "H3 holds in two forecasters and under every check tried, but the attribution method and the recovery fact are known and the evidence is one panel."},
    "Theory": {"score": 5, "why": "Equations (2), (3) and (10) are standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 80, "why": "Real public data, a named reader, SARIMA as a non-ML rival and a clear definition of document fit the type; a test with analysts (X4) is missing."},
    "Concept & Feasibility": {"score": 56, "why": "A quote or a recorded silence for each exact part is a new idea shown on 480 cases, but it documents 0.13 of the weight and no one has used it."},
    "Negative Results": {"score": 27, "why": "Reports do not test the explanation and joining principles loses to sampling, but the central claims on level, recent rise and documents are positive."}
  }
}
```

Sources:
- [The Inexorable Recoveries of Unemployment (IZA page)](https://www.iza.org/en/publications/dp/15135/the-inexorable-recoveries-of-unemployment)
- [Knowledge-Graph-Grounded Multimodal Explanations (CEUR-WS Vol-4318)](https://ceur-ws.org/Vol-4318/paper2.pdf)
- [Forecasting and Explaining the Phillips Curve](https://arxiv.org/abs/2607.22453), checked and not close: one country, no documents
- [Opening the Black Box (Buckmann and Joseph, chapter)](https://link.springer.com/chapter/10.1007/978-3-030-66891-4_3)
