# Review of r17 (proposal mode)

**Verdict: overall 4 (Borderline accept), confidence 4.** r17 closes the three blockers of r16, and every figure I recomputed matches. I raise two new blockers. Both concern H5, and both need only text and stored results.

- **B1. The note on H5 leaves out the only version whose rule was fixed before reading, and that version held.** The note calls the documented share "not established in 2017-2025 nor with the reports issued by December". That is true only under the stricter counting rule adopted after the review of r14 (L82). Under the rule of L70 it was established in both. This hides a post hoc change and also undersells the result.
- **B2. H5 is not shown in recent years, and X1 cannot settle it as designed.** Under the observed-sentence rule, 2022-2025 gives 0.092 [-0.069, 0.240] **[mine]**. ECLAC and national reports of 2017-2025 also touch zero in `observed.json`, but the text names only the Commission.

A standing weakness, not a text blocker, is that no linear model has been read as a reference (X5, already owed).

Results marked **[mine]** are post hoc and need your own rerun.

**Provisional scores**, fixed before opening the r16 review: Quality 3, Clarity 2, Significance 2, Originality 3, Overall 3. Two things moved them:
- Clarity rose to 3 because I could reproduce the central tables from the text and code.
- Overall rose to 4 because the numbers hold, and because H5 also holds under the rule fixed before reading (B1).

## `did`

**Read**
- **Proposal:** r17 in full, its tree and `fig_documented_biplots.pdf`. The draft has the same body. It adds one status paragraph and lacks the workspace marker, graph link and appended paper guide.
- **Earlier review:** `docs/EXPLAINED-FORECAST-r16-REVIEW.md`, after forming my opinion.
- **Earlier wording:** the hypotheses and their result rows in r12 to r16.
- **Code:** `observed.py`, `robust_read.py` and `robust.py` in full; `common.py`, `hybrid.py` and `by_forecaster.py` in part.
- **Results:** `observed.json`, `robust.json`, `autumn_reading.json`, `autumn_record.json`, `quarters.json`, `hybrid.json`, and part of `exact_accuracy.json` and `attribution_check.json`.
- **Log and README:** L60 to L104 in part, and the README sections on the reports and on robustness.
- **Pool:** `sota-pool/candidates.json` (125 records).
- **Rules:** `paper-review.md` and `SKILL.md`, from the installed papersmith package. The `.claude/skills/` copy does not exist here.

**Ran.** `h5.py`, `rob.py`, `own.py`, `past.py`, `misc.py` and `lt.py`, all in `/tmp/claude-1000/s/772907086064/scratchpad/judge17/`. I retrained nothing and recomputed no Shapley values.

**Searched.** Two generic web searches, two arXiv pages and one ECB conference paper.

**Not used.** The README and log mention X5. I saw its rule and one line of its README section, and used neither.

**Working tree.** Clean at the end.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r17.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

### B1. The history of H5 is incomplete, and the missing part favours it

- **Place:** the H5 note: "*Reworded twice after seeing results. Until r15 it was about the share of the weight that own reports document, which is not established in 2017-2025 nor with the reports issued by December*".
- **What happened:**

| Revision | Statement of H5 | Counting rule | Result |
|---|---|---|---|
| r14 | Documented share | L70, fixed before reading: estimates and tables count | "**Holds**, also in 2008-2016 [...] and in 2017-2025, 0.071 [0.022, 0.128]" |
| r15 | Documented share | L82, after a review: observed sentences only | Nulls in 2017-2025 and by December |
| r16 | Limited to reports that look back | L82 | Holds for one source |
| r17 | Statements that are right | L82 | Holds, exploratory |

- **What is missing:** `autumn_reading.json` holds the L70 rule by December, 0.093 [0.053, 0.136], and in 2017-2025, 0.071 [0.022, 0.128]. r17 prints neither. Section 4 does disclose L82, but the note and the H5 row do not.
- **The current H5 also holds under the L70 rule [mine]:**

| Statements, estimates and tables included | Compared | Own minus others | Against the same kind of source |
|---|---|---|---|
| All | 902 | 0.186 [0.128, 0.248] | 0.164 [0.105, 0.227] |
| By December | 791 | 0.188 [0.130, 0.255] | 0.166 [0.103, 0.233] |
| Commission | 708 | 0.164 [0.111, 0.226] | 0.139 [0.080, 0.205] |
| 2017-2025 | 481 | 0.119 [0.045, 0.203] | 0.100 [0.032, 0.174] |
| Commission, 2017-2025 | 375 | 0.109 [0.043, 0.186] | 0.085 [0.014, 0.165] |
| 2022-2025 | 218 | 0.111 [-0.020, 0.239] | 0.116 [-0.012, 0.234] |

- **Why it matters:** H5 then no longer rests on a counting rule chosen after the fact. Its wording is still post hoc, so "exploratory" stays.
- **Smallest change:** state three changes, not two. Say which rule each null belongs to. Print the two stored values and add the table above after rerunning it.

### B2. H5 fades with time, and the text shows only part of that

- **Place:** contribution (iii), "in the reports of both kinds of source"; the heading of H5; its row; and X1.
- **Observed sentences, own minus others:**

| Period and source | Compared | Own minus others | Same kind of source | Where |
|---|---|---|---|---|
| 2008-2016 | 198 | 0.310 [0.191, 0.420] | 0.279 [0.147, 0.398] | Printed |
| 2017-2025 | 213 | 0.135 [0.021, 0.262] | 0.108 [0.002, 0.220] | Printed |
| ECLAC and national, 2017-2025 | 99 | 0.147 [-0.0004, 0.338] | 0.165 [-0.000005, 0.350] | Stored, **not printed** |
| 2022-2025 [mine] | 111 | 0.092 [-0.069, 0.240] | 0.095 [-0.071, 0.235] | Nowhere |
| 2022-2025, by December [mine] | 88 | 0.147 [0.003, 0.286] | not computed | Nowhere |

- **By year [mine]:** the advantage is 0.00 in 2020 and 2021 and -0.04 in 2022, then 0.13, 0.04 and 0.27. When every economy moves together, any report fits. That is an explanation worth one sentence.
- **So:** in 2017-2025 the advantage is at the limit in each source taken alone, not only in the Commission.
- **The heading claims too much.** "When a report states a recent movement, it is that of its own economy" is false for 0.31 of the statements. The sentence below it is right.
- **X1 is too small.** The declared rule gives about 22 statements a year (88 in four years), and four years still leave an interval 0.28 wide. The origins of 2026 alone cannot test H5. The L70 rule gives about 55 a year.
- **Smallest change:** print the two missing rows and qualify (iii) by period. Rename H5, for example "Reports match their own economy more often than others". Give X1 a sample size, or several years, before paying for readings.

## Blockers of r16

| | State | Evidence |
|---|---|---|
| N1, dropped nulls and late reports | **Closed** | Both nulls are in the table of the share (0.033 and 0.034). Late reports have their own row, and "the advantage does not depend on them" is right. B1 is about how those nulls are described |
| N2, issuer against trait, frequency against accuracy | **Closed** | H5 is on accuracy. Frequency (0.89, 0.64, 1.84) stands beside it, and the text says that "source and region cannot be told apart" |
| N3, units within economies | **Closed** | One unit, the 0.55 ratio is stated, and all 16 values match `robust.json` |

## Minor points and disclosure gaps of r16

| Point | State |
|---|---|
| H3 did not say its earlier wording failed | Closed: "as worded then it was not supported" |
| H5 did not say the splits were null | Partly: see B1 |
| Same bold "Holds" for declared and reworded hypotheses | Closed: "Holds, exploratory" |
| "Two forecasters of different families have learnt it" | Closed: now "expect it", with the linear caveat |
| "11 of 12" as separate confirmations | Closed |
| More weak quotes | Closed: twelve named, 0.220 [0.131, 0.314] and 0.047 [0.009, 0.087] without them |
| 0.087 for the Commission in no stored file | Closed: `wider rule by source` |
| Scope of [21, 30]; the CEUR work | Closed |
| Third quarters read on the level alone | Closed: now a joint regression |
| Cut of 0.3 points without a reason | Partly: called "a choice", but no check is printed (see minor points) |
| 98 of 99 cases; correlations 0.82 and 0.70 | Closed |
| No document for low education | Closed, said plainly |
| Contribution (iii) packs too much | Open: still five sentences |
| Two pool works on text in forecasts | Open, optional |
| Linear model; X4 with analysts; a person checking quotes | Open and disclosed |

## Audit of the numbers

| Claim | Result |
|---|---|
| H5: 0.69 of 425; 0.219 and 0.190; by December, source and period | Recomputed from the raw readings; all match |
| H5 count | **Mismatch in meaning.** 0.69 uses 425 statements, but 0.219 uses 411 and 0.190 uses 403, because some have no peer. By December it is 323, 310 and 305 |
| H5 stability [mine] | Leaving out any year gives 0.207 to 0.243; any economy, 0.208 to 0.225 |
| Documented share, its nine nulls and gains | Match `observed.json` |
| Marks: 293, 130, 182, 126, 179, 140, 1,768, 62 | Match, and add up to 2,880 |
| 194 cases; 153 of 421; 4 of 28; 66 late documents | Match |
| H2, 11 of 12; 14 levels and 4 changes firm; 18 of 24 | Match `verdict` |
| H3, 16 joint slopes, and third quarters from three on | Recomputed, match. H3 also holds in 2022-2025 and without 2020-2021; in 2017-2025 only the change in the trees at one quarter includes zero [mine] |
| Slopes within economies, unit of the panel | Match |
| Tables of level and recent rise, outcomes included | Match |
| Near replacement turns participation positive at three quarters | Matches: 0.026 and 0.020, both clear |
| H1 and accuracy table | Match `quarters.json` |
| H4 | Matches `attribution_check.json` |
| Voting -0.014; equal correction 0.064 and 0.024 | Intervals match `hybrid.json` and `quarters.json` |
| "The forecaster adds 0.022 [0.001, 0.045]" | Recomputed, matches, but I found it in **no stored file** |
| 138, 67 and 38 statements on yearly means | Only in the log; not traced to a result file |
| Germany minus Cyprus: 0.47 and -0.14 | Match the rows |
| Contributions, tables, hypotheses and tree | Agree with one another, apart from B1, B2 and the count above |

I did not trace the p of 0.14, the errors 0.86 and 1.17, the 23 of 24 and 16 of 24 signs, or the seconds per case.

## Is the rewording disclosed well enough?

- **H2: yes.** It gives both changes and the reason, and prints the result with the six original inputs.
- **H3: yes.** It says the old wording was not supported and keeps the failing result in the row.
- **H5: not yet.** One change is missing, and the note gives only the unfavourable history (B1).

**Claims more than the results support**
- The heading of H5, and "in the reports of both kinds of source" with no period (B2).

**Claims less than the results support**
- **H5**, by omitting the L70 rule (B1).
- **H3 within economies.** r17 says the forecast does not fall "with the distance of the economy to its own past", and the sentence reads as if leaving out the change were the cause. It is not. With the change included, that slope is still flat at four quarters: +0.013 [-0.203, 0.193] in the trees and -0.008 [-0.247, 0.194] in the transformer [mine].
  - A better check exists. Put the level, the economy's mean over **past** years only, and the change in one regression (1,824 cases [mine]):

| Level, given the past mean | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Trees | -0.06 [-0.13, 0.00] | -0.14 [-0.26, -0.03] | -0.23 [-0.42, -0.10] | -0.27 [-0.50, -0.11] |
| Transformer | -0.09 [-0.23, -0.02] | -0.15 [-0.35, -0.04] | -0.28 [-0.56, -0.09] | -0.38 [-0.72, -0.16] |

  - The past mean itself adds nothing clear in either. So the forecasters respond to the level, not to the distance from what is usual for the economy. This economy mean uses no future data, unlike the one in the current table, although the season is still removed with whole-period means.

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster averages boosted trees and a transformer. Exact nested Shapley values divide each forecast by input and into level, last-year changes and older changes. Both forecasters expect lower unemployment after a high level and higher unemployment after a recent rise, but they credit different rates for the rise. Three language models read one public report per economy and year. Each last-year part then gets a verbatim quote or a mark of what is missing. When a report states a recent movement, it matches its own economy more often than other reports do. Two biplots and a contrast of two economies display the result.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Quality, strengths*
- Relations are tested under other origins, another replacement and every quarter, and the ones that fail are listed.
- H3 is stable in almost every split I tried.
- Null results stand in the tables, and candour is high: "They do not validate the size or sign of the part."

*Quality, weaknesses*
- B1 and B2.
- **No linear reference.** The text admits the level relation "does not show that such forecasters are needed". Until X5 is read, contribution (ii) cannot say what the two model families add.
- **H1 is a weak precondition.** It holds over economies only. At four quarters, the horizon of most explanations, no gain is established even against no change.
- **The six inputs add no established accuracy** over total unemployment alone (0.004 and 0.009), so five of the six reasons explain inputs with no proven use.
- **The documents touch the data, not the explanation.** Weights with no forecaster give the same gain, 0.051 against 0.048. r17 says so, but it limits what (iii) adds to an explanation method.

*Clarity, strengths*
- Definitions match the code, and the table of closest works is useful.

*Clarity, weaknesses*
- Section 4 holds about ten tables and many intervals inside sentences. Move the approximation paragraph and the readings of weak quotes to a supplement.
- H5 is spread over its note, its row and three tables. One table with source, period and rule would do.
- In the figure, the vertical axis of (a) and (b) has no label.

*Significance*
- The use is real, but no analyst has tried it.
- Only 0.13 of the last-year weight is documented, and the main reason the trees give has no document.
- **A simple rival is close.** The movement most common in the *data* of the other economies that year is right in 0.54 of the same statements, against 0.69 for the report: +0.148 [0.029, 0.270] overall, but +0.070 [-0.051, 0.205] for the Commission [mine]. Printing it would show what reading the report buys.

*Originality*
- A quote or a recorded silence for each exact part, with exchanged reports as reference, is a well-argued new combination.
- The attribution method and the recovery fact are known, and r17 says so.

**Pertinence.** Good for applied forecasting: "An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives."

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | [26], which examines "the exact Shapley value, hierarchical or nested Shapley values, Integrated Gradients" for forecast gaps | The panel, and level against movement. The method itself is not new |
| (ii) Relations in two forecasters | [22, 23] and [28] | Read by input and horizon, and on the whole forecast |
| (iii) Documentary record | [24], which "explicitly constrains generation to verifiable evidence"; [27], where "Each generated claim is verified against provenance-linked evidence" | No text is generated, the evidence is an outside dated report, silences are recorded and reports are exchanged. Novel as far as the pool (125 records) and two searches reach |

- **Two works found, neither holding the idea:** "The Predictive Power of Fedspeak" (Hallmark and Sokol, 2026) puts news headlines into the forecast. "From XAI to Stories" (2601.02224) turns SHAP values into text. Neither abstract mentions a dated document for each part. The second is worth citing beside [7].

**Coherence**

| Claim | Result |
|---|---|
| (i) Parts add up and are exact | Holds by (2) and (3), for the chosen past origins |
| (ii) High level lowers, recent rise raises | Holds in both forecasters |
| (ii) "By an amount near the one seen in the outcomes" | Holds: -0.30 against -0.36 |
| (ii) 18 of 24 relations stay clear | Holds |
| (iii) Own economy more often than others | Holds over all years; not shown for 2022-2025 under the observed rule (B2) |
| (iii) A sentence saw 0.13 of the weight | Holds |

**Adjusted novelty concordance.** The title is safe. Contributions (i) and (ii) match their evidence. Contribution (iii) needs the period (B2) and gains from the L70 rule (B1).

**Citations.** I found no hallucinated reference among those I checked ([24], [26], [27], [31]). I did not reopen all 32.

**4. Quality:** 3 good. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 3 good.

**8. Questions**
1. Which counting rule is the main one for H5, L70 or L82? If L70 is shown beside L82, my confidence in H5 rises. If the omission stays, Quality falls to 2.
2. What result in X1 would make you drop H5, and how many statements does that need? Without an answer, X1 adds nothing to the score.
3. Does a linear model give H2 and H3? If it does, say what the two forecasters are for. If it does not, contribution (ii) gets stronger.
4. What does a report add for an analyst who already has the data, which show the same movement? A cause, a date or an outside voice would each be an answer.
5. Do analysts do better with the documents than with Shapley values alone (X4)? If so, Significance goes to 3 and Overall to 5.

**9. Limitations:** yes. Section 6 is candid. Add that the advantage of own reports shrinks in years of common shocks. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 4, Borderline accept. **11. Confidence:** 4. I recomputed the central tables and checked equations (2) to (6) and (10) by hand, but reran no model.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points

- **Counts:** print 411 and 403 beside 425, and 310 and 305 beside 323.
- **The cut of 0.3 points:** H5 holds at every cut I tried from 0 to 1.0, from 0.219 at 0.3 down to 0.130 [0.068, 0.204] at 1.0 [mine]. One sentence closes this old point.
- **"Almost the same as between economies":** the comparison is with the pooled slope, not a between-economy one.
- **"About one in six" employment quotes name a rate:** it is 19 of 127, nearer one in seven.
- **Third quarters within economies [mine]:** the level in the transformer at three quarters is not clear, -0.19 [-0.51, 0.02].
- **Store** the 0.022 and the 138, 67 and 38 in a result file.
- **README:** its section on robustness still says the whole forecast "is not clearly so" within economies, which the later section corrects.

## What would raise the score

| Change | Needs | Overall |
|---|---|---|
| B1, B2 and the minor points | Text and stored results, with reruns of seconds to minutes | 4, firm |
| The past-mean table for H3 | Short local computation on stored parts | 4, firmer |
| X5, a linear model as a third reader | New local computation | 4, firmer; it decides how far (ii) can go |
| A person checking about 100 random quotes | People, a small task | 4, firmer |
| X1 with a sample size and one rule declared first | New data and paid readings | 4, with H5 tested |
| X4, analysts doing better than with Shapley values alone | New data from people | 5 |

Text alone will not reach 5. What is missing is evidence that somebody is helped.

## `owed`

- The main counting rule of H5, and its full history (question 1).
- The rows for ECLAC and national reports of 2017-2025, and for 2022-2025.
- A sample size for X1 (question 2).
- What the linear model shows (question 3).

## `contribution_type`, judged on r17

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's forecast moves and tell a documented reason from one only the forecaster gives. Contribution (iii), H5, the documented share (9) and the contrast (10) serve that reader on public data for 28 economies; the exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 48, "why": "H3 holds in two forecasters and in almost every split tried, but the attribution method and the recovery fact are known, no linear reference is read and the evidence is one panel."},
    "Theory": {"score": 5, "why": "Equations (2), (3), (6) and (10) are standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 80, "why": "Real public data, a named reader, SARIMA as a non-ML rival and dated reports beside each reason fit the type; a test with analysts (X4) is missing."},
    "Concept & Feasibility": {"score": 57, "why": "A quote or a recorded silence for each exact part is a new idea shown on 480 cases, but it documents 0.13 of the weight and nobody has used it."},
    "Negative Results": {"score": 27, "why": "Reports do not test the explanation and joining principles loses to sampling, but the central claims on level, recent rise and reports are positive."}
  }
}
```

Sources:
- [From XAI to Stories: A Factorial Study of LLM-Generated Explanation Quality](https://arxiv.org/abs/2601.02224)
- [The Predictive Power of Fedspeak (ECB conference paper)](https://www.ecb.europa.eu/press/conferences/shared/pdf/20260323_forecasting/Sokol_paper.pdf)
- [Semantics-Enhanced Retrieval-Augmented Time Series Forecasting](https://arxiv.org/html/2606.14941), checked and not close: it retrieves past series, not reports
- [Knowledge-Graph-Grounded Multimodal Explanations (CEUR-WS Vol-4318)](https://ceur-ws.org/Vol-4318/paper2.pdf), already cited as [32]
- [Opening the Black Box (Buckmann and Joseph, chapter)](https://link.springer.com/chapter/10.1007/978-3-030-66891-4_3), already cited as [23]
