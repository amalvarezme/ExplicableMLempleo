# Review of r18 (proposal mode)

**Verdict: overall 4 (Borderline accept), confidence 4.** r18 closes B1 of r17 and closes B2 in part. Almost every figure I recomputed matches the stored results. I raise three new blockers. All three can be fixed with text and stored results, plus a rerun of seconds.

- **B1. The new rival is printed only for all years, and it is a null since 2017.** In 2017-2025 the report beats the guess "same movement as the other economies" by 0.046 [-0.087, 0.205] **[mine]**. In 2022-2025 the difference is -0.036 [-0.238, 0.147] **[mine]**. r18 also dropped a recent null that r17 printed.
- **B2. X1 as designed will almost surely confirm what is already known and cannot settle what is open.** Its declared rule also contradicts the wording of H5.
- **B3. One reading that the rule of X5 fixed in advance is missing.** Within economies, the ridge has the level relation at two and three quarters only. r18 says that it "has both relations at every horizon".

Results marked **[mine]** are post hoc and need your own rerun.

**Provisional scores**, fixed before opening the r17 review: Quality 3, Clarity 2, Significance 2, Originality 3, Overall 3. Only Overall moved, to 4. The numbers hold, the r17 blockers were answered with computation and not only wording, and X5 is reported although it weakens contribution (ii).

## `did`

**Read**
- **Proposal:** r18 in full, its tree and `fig_documented_biplots.pdf`. The draft has the same body, apart from a status paragraph, the marker, the graph link and the appended guide.
- **Earlier review:** `docs/EXPLAINED-FORECAST-r17-REVIEW.md`, after forming my opinion.
- **Earlier wording:** H4 and H5 with their result rows, r12 to r17.
- **Code:** `common.py`, `observed.py`, `linear.py`, `robust_read.py` and `autumn_corpus.py`; part of `hybrid.py`.
- **Results:** `observed.json`, `linear.json`, `robust.json` and `autumn_record.json`; parts of `quarters.json` and `attribution_check.json`.
- **Log and README:** L60, L90 to L96 and L101 to L110, and the README sections on reports, robustness and X5.
- **Pool:** `sota-pool/candidates.json` (126 records).
- **Rules:** `skills/paper-writing/references/paper-review.md`. The `.claude/skills/` copy does not exist here.

**Ran.** `show.py`, `show2.py`, `h5.py`, `rel.py`, `rival.py` and `x1.py`, in `/tmp/claude-1000/s/772907086064/scratchpad/judge18/`. They use my own code for the slopes, the statements and the resampling. I retrained nothing and recomputed no Shapley values.

**Searched.** Five generic web searches and three arXiv pages.

**Working tree.** I edited nothing. `.gitignore`, `odd/tasks/evidence-checked-explanations.md` and `quote_check.py` changed or appeared while I worked. They belong to the parallel work, and I did not review them.

## `stoppedAt`

Full review reached, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r18.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

### B1. The recent nulls of H5 are again incomplete

- **Place:** Section 5, "A rival without reports": "*It is right in 0.54, and the reports are right 0.151 [0.028, 0.277] more often.*" There is no period.
- **What is missing [mine, from the stored rows]:**

| Report minus rival | Observed sentences | Rule fixed before reading |
|---|---|---|
| All years (stored) | 0.151 [0.028, 0.277] | 0.122 [0.032, 0.216] |
| 2008-2016 | 0.261 [0.084, 0.404] | 0.216 [0.089, 0.339] |
| 2017-2025 | **0.046 [-0.087, 0.205]** | **0.039 [-0.065, 0.167]** |
| 2017-2025, Commission | -0.026 [-0.163, 0.109] | 0.019 [-0.086, 0.132] |
| 2022-2025 | **-0.036 [-0.238, 0.147]** | **-0.014 [-0.170, 0.136]** |

- **A null that r17 printed is gone.** The H5 row of r17 gave the Commission in 2017-2025 against its own kind of source, 0.058 [-0.065, 0.199]. It is still in `observed.json`. The table by period in r18 compares with all other reports only. Source and region cannot be told apart, so the same-kind comparison is the stricter one.
- **Why it matters:** this is the question an analyst asks today. Since 2017 the gain over other reports is shown, but the gain over simply looking at the other economies is not.
- **There is also a favourable result to add.** Without 2020 to 2022, H5 in 2017-2025 is 0.214 [0.075, 0.362] with observed sentences and 0.165 [0.078, 0.254] with the first rule **[mine]**. This supports your reading of the pandemic years, which r18 calls "a reading, not a test".
- **Smallest change:** add two columns to the table by period (same kind of source, and against the rival). Add one clause to (iii) or to the H5 row.
- **Needs:** text and stored results, with a rerun of seconds.

### B2. X1 does not test the open question, and its rule does not match H5

- **The wording and the rule contradict each other.** H5 is about "the **observed** statements about the last year". X1 tests "H5 as worded here" with the rule that also takes **estimates and tables**. Section 3 calls observed sentences "the main one". One of the two must change before anything is declared.
- **It would pass without teaching anything new.** I drew panels of 8 or 12 economies from the 22 of the Commission, with peers only inside the draw (60 draws). Share of intervals above zero **[mine]**:

| Period | First rule, 8 economies | First rule, 12 | Observed, 8 | Observed, 12 |
|---|---|---|---|---|
| All years | 1.00 | 1.00 | 0.18 | 0.48 |
| 2017-2025 | 0.32 | 0.52 | 0.00 | 0.00 |
| 2022-2025 | 0.13 | 0.12 | 0.00 | 0.00 |

- **New economies do not bring new years.** Most of the uncertainty comes from the years. For 2017-2025 the standard error is 0.051 from years alone and 0.024 from economies alone, with observed sentences **[mine]**. X1 reuses the same 18 years, the same shocks and largely the same annual Commission document.
- **What the design leaves out:** which economies, how many have the six inputs by quarter, the period, whether the peers are new reports or ones already read, and what a pass would claim.
- **The models may remember these years.** The reports are past ones. The scope section admits that "a reader model may remember an economy or a year". The pool already holds a work on this, "Lookahead Bias in Large Language Models".
- **The number of years is right but one-sided.** "About 8 years" and "about 15" match the stored 8.1 and 14.7. The same file holds 11 and 23 at the gain of 2022-2025, which r18 does not print.
- **Smallest change:** name the economies and the count, fix one rule and word H5 to match it. Say that X1 tests **transfer to other economies** and not recent years. Report the recent period as secondary, with its low power stated, and hide the name and year in a subsample of the readings.
- **Needs:** text now. Running it needs new data and paid readings.

### B3. A reading that the rule of X5 declared is not reported

- **Rule (L104), fixed before computing:** H3 is to be read in the linear forecaster "by horizon; **also within economies**".
- **Stored result** (`linear.json`), level within economies:

| One quarter | Two | Three | Four |
|---|---|---|---|
| -0.06 [-0.119, 0.002] | -0.13 [-0.252, -0.008] | -0.18 [-0.344, -0.020] | -0.23 [-0.462, 0.003] |

- **What the README says:** the level is clear "at two and three quarters". r18 does not say it.
- **What r18 says instead:** "*The linear forecaster has both relations at every horizon*", and "*H3 is what this panel teaches to three families of forecasters*".
- **With third quarters alone**, the ridge has a clear level at four quarters only, and at three it gives -0.16 [-0.30, 0.04] (stored). r18 gives this reading for the other two forecasters but not for the ridge.
- **Scale of the problem:** the misses are narrow and the sign holds at every horizon, so the conclusion survives. The fault is leaving out a declared reading that fell short.
- **Smallest change:** one row or two sentences beside the linear table, and "pooled" in the H3 row.
- **Needs:** text and stored results.

## Blockers of r17

| | State | Evidence |
|---|---|---|
| B1, history of H5 | **Closed** | The note says "changed three times", names L70 and L82, and says the r14 version held in 2017-2025 and by December. Both values are printed, 0.093 and 0.071. I checked the note against the H5 text of r14 to r17 and it is accurate |
| B2, H5 fades with time; X1 too small | **Partly** | The 2022-2025 rows, the ECLAC row, the pattern by year and the new name of H5 are in. The rival by period is missing (new B1), and the redesigned X1 has other faults (new B2) |

## Minor points of r17

| Point | State |
|---|---|
| Counts of statements compared | Closed: 409, 401, 309 and 898 |
| Cut of 0.3 points | Closed: 0.131 to 0.220 for cuts from 0 to 1, matches |
| "Almost the same as between economies" | Closed: now "the pooled one" |
| "About one in six" employment quotes | Closed: 19 of 127 |
| Third quarters within economies | Closed, and right by my recomputation |
| Store the 0.022 and the 138, 67 and 38 | Closed: both in `observed.json` |
| README on robustness | Closed |
| Level beside the past mean | Closed: the table matches `robust.json` |
| No linear reference | Closed by X5, except new B3 |
| A rival without reports | Partly: no period |
| Unlabelled axis in the figure | Closed |
| "From XAI to Stories" | Closed: cited as [33] |
| Advantage shrinks in common shocks | Closed, in Section 7 |
| Section 4 too dense | Open: it was split in two and grew |
| Contribution (iii) packs too much | Open |
| H1 a weak precondition | Open and disclosed |
| X4 with analysts | Open and disclosed |

## Audit of the numbers

| Claim | Result |
|---|---|
| H5: 0.69 of 423; 0.220; by December 0.248; first rule 0.187 over 898 | Recomputed with my own code and other seeds; all match |
| H5 by period and by year | Match. My interval for 2022-2025 by December, observed, is [-0.001, 0.283] against [0.003, 0.286], so call it "at the limit" |
| Same kind of source, 0.192 | Matches `observed.json` |
| Rival 0.54 and 0.151; Commission 0.074 and 0.089 | Match |
| Documented share, its rows and nulls | Match |
| Marks: 293, 130, 182, 126, 179, 140, 1,768, 62 | Match, and add up to 2,880 |
| 138, 67 and 38 | Match `observed.json` |
| 194 cases; 153 of 421; 4 of 28 in 2024 | Match (CYP, DEU, FIN, MNE by December) |
| Linear, pooled: level -0.06 to -0.23, rise +0.06 to +0.39 | Recomputed, match. My interval for the rise at one quarter just touches zero, [-0.00, 0.13] |
| Linear: 13 of 18 firm (12 levels, 1 change); 9 of 11 of H2 | Match. The level part of the total is not clear at three and four quarters |
| Linear error 0.771 and 0.442; -0.064 and -0.025 | Match `linear.json` |
| Table with the past mean, 1,824 cases | Recomputed, matches |
| H3, 16 joint slopes and 16 within economies | Recomputed, match |
| 14 levels and 4 changes firm; the table of readings | Match `verdict` |
| Outcome slopes and their signs by input | Match |
| Germany minus Cyprus: 0.47 and -0.14, and the quotes | Match the rows |
| H4 | First reader matches `attribution_check.json` |

I did not trace the p of 0.14, the 23 of 24 and 16 of 24 signs, the kappa values, the 1.17, or the seconds per case.

## Is the disclosure adequate?

- **H2 and H3: yes.** Both say when and why they changed, and H3 keeps its failed wording.
- **H5: yes for its history, no for recent years (B1).**
- **X5: no (B3).**
- **One heading may mislead.** The column "Rule fixed before reading" is right about which statements count. The measure itself, right statements against other reports, was chosen after the review of r16. Add "the measure is later" to the caption.
- **A corrected count is not mentioned.** r17 gave 425 and 0.219; r18 gives 423 and 0.220. The log and the README explain the error. One clause in r18 would do.

**Claims more than the results support**
- **The report against the rival**, without a period (B1).
- **"Three families of forecasters"** at every horizon (B3).
- **"The forecasters respond to how high unemployment is, not to how far it is from what is usual in the economy."** The evidence given is that the slope on the distance "is not clear". That is absence of evidence: the point estimates are all negative, down to -0.19.

**Claims less than the results support**
- **That same sentence has a direct test, and it holds.** If the forecasters answered only to the distance, the slopes of level and past mean would add up to zero. At four quarters they add up to -0.31 [-0.55, -0.23] in the trees and -0.30 [-0.52, -0.21] in the transformer, and the sum is clear at every horizon **[mine]**. Write: "they do not respond to the distance alone; a part of it cannot be excluded".
- **H5 outside the years of common shocks**, as shown in B1.

## Are X1 and X6 sound?

**X1: not yet.** See B2. Using economies outside the panel is a good idea, because H5 needs no forecaster. It tests transfer between economies, not recency.

**X6: right test, incomplete design.** It is cheap and closes a real gap, "No person has checked the quotes". What it needs:
- **Direction and kind.** The question covers input, economy and months. It does not ask whether the sentence says rise, fall or stable, or whether the movement was observed. H5 rests on both.
- **A sampling frame.** "100 quotes drawn at random" does not say from which set. Stratify by mark, source and rule. If X1 uses the first rule, the sample must include estimates and tables.
- **Silences.** 1,768 reasons are "not stated", and nobody checks whether the readers missed a sentence. Add some 30 to 50 of them, with the report text.
- **Blinding.** The person should not see the data, the mark or the readers' answer. The log says so, but r18 does not.
- **Precision and a rule.** With 100 quotes and 0.90 correct, the interval is about ±0.06. State the threshold and what happens below it.
- **A second person on part of the sample**, to report agreement.

## Review form

**1. Summary.** The proposal explains unemployment forecasts for 28 economies, one to four quarters ahead, from six labour inputs. The forecaster averages boosted trees and a transformer. Exact nested Shapley values divide each forecast by input, and into level, last-year changes and older changes. Both forecasters expect lower unemployment after a high level and higher unemployment after a recent rise. They give the credit for the rise to different rates. A ridge regression shares most of these relations. Three language models read one public report for each economy and year, and each last-year part receives a verbatim quote or a mark of what is missing. Over all years, reports match their own economy more often than other reports do. Two linked biplots and a contrast of two economies show the result.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Quality, strengths*
- The numbers can be reproduced from the stores with independent code.
- Relations are tested under other origins, another replacement, every quarter and a third forecaster. The ones that fail are listed.
- X5 was fixed before computing and is reported although it cuts against the two forecasters.
- Candour is high: "They do not validate the size or sign of the part."

*Quality, weaknesses*
- B1 to B3.
- **The horizon that is explained is the weakest one.** The explanations and the documents are read four quarters ahead. There, no gain is established against no change. Against the ridge the difference is -0.053 [-0.177, 0.033] in 2012-2021 and +0.015 [-0.043, 0.086] in 2022-2025 (stored, not printed). The table already shows the ridge ahead in 2022-2025, 0.483 against 0.499. Say it in words.
- **The six inputs add no established accuracy** over the total alone (0.004 and 0.009). In 2012-2021 the ridge does slightly better with the total alone, 0.760 against 0.771 (stored).
- **The documents touch the data, not the explanation.** Weights with no forecaster give the same gain, 0.051 against 0.048. r18 says so.

*Clarity, strengths*
- Definitions match the code, and the table of closest works is useful.
- Each hypothesis carries its own history.

*Clarity, weaknesses*
- **Sections 4 and 5 hold 14 tables, dozens of intervals inside sentences, and one figure.** The reader has to rebuild the comparisons. Three figures would replace most of it:
  - slopes by horizon with bands for the two forecasters, the ridge and the outcomes, in place of four tables;
  - H5 by year, with the rival, in place of the table by period;
  - the marks as a stacked bar by input, in place of the table of marks.
- **No forecast is shown.** The results open on aggregate errors. Show first one or two economies with window, outcome, forecast, rivals and band.
- **H5 has two rules and two wordings** (B2).
- The approximation paragraph and equation (6) serve no contribution: "(6) is a reading and not the explanation". Move them to a supplement.
- In figure (c) the marks of the two forecasters are very small.

*Significance*
- The use is real, but no analyst has tried it.
- Only 0.13 of the last-year weight is documented, and the main reason of the trees has no document at all.
- Contribution (ii) got narrower with X5: level and rise do not need the forecasters that are explained.
- [33] is a warning for X4: "XAI provides only small improvements over no-XAI baselines, and only for expert audiences". Plan X4 with that risk in mind.

*Originality*
- A dated quote or a recorded silence for each exact part, with exchanged reports as the reference, is a well-argued new combination.
- The attribution method and the recovery fact are known, and r18 says so.

**Pertinence.** Good for applied forecasting: "An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives."

**Novelty by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Exact nested parts | [26], which examines "the exact Shapley value, hierarchical or nested Shapley values, Integrated Gradients" for forecast gaps | The panel, and level apart from movement. The method itself is not new |
| (ii) Relations in two forecasters | [23], Shapley values for "changes in US unemployment on a 1-year horizon"; [28], where cross-class pairs "(e.g., tree-based vs. linear)" show "substantially reduced agreement" | 28 economies, by input and horizon, and on the whole forecast. The agreement with the ridge on the whole forecast is an interesting contrast with [28], and r18 could say so |
| (iii) Documentary record | [24], which "explicitly constrains generation to verifiable evidence"; [27], where "Each generated claim is verified against provenance-linked evidence" | No text is generated, the evidence is an outside dated report, silences are recorded and reports are exchanged. Novel as far as the pool (126 records) and five searches reach |

- **Two works of the pool put text inside the forecast** and could share one sentence: "Making text count" and "Enhancing economic cycle forecasting based on interpretable machine learning and news narrative sentiment". Neither abstract gives a document for each reason.
- **One work found:** "Forecasting and Explaining the Phillips Curve" (2607.22453) applies SHAP to monthly Canadian data. It covers one country, and I saw no documents in what I read. It is not close enough to require a citation.

**Coherence**

| Claim | Result |
|---|---|
| (i) Parts add up and are exact | Holds by (2) and (3), for the chosen past origins |
| (ii) High level lowers, recent rise raises | Holds in both forecasters |
| (ii) "By an amount near the one seen in the outcomes" | Holds: -0.30 against -0.36 |
| (ii) 18 of 24 relations stay clear | Holds |
| (ii) "A linear forecaster expects the same" | Holds pooled; incomplete within economies (B3) |
| (iii) Own economy more often than others, 2008 to 2025 | Holds, and "in 2022 to 2025 alone this is not established" is right |
| (iii) A sentence saw 0.13 of the weight | Holds |
| X1 tests H5 "as worded here" | Does not hold: the rule differs from the wording (B2) |

**Adjusted novelty concordance.** The title is safe. Contributions (i) to (iii) match their evidence. The gaps are in Section 5 (B1), the H3 row (B3) and X1 (B2). The tree repeats B3: "in both forecasters and in a linear one, without season, and within economies except the level at one quarter in the trees".

**Citations.** No hallucinated reference among those I checked: [22] (journal, volume and issue), [33] (authors and abstract), and [23], [24], [26], [27] and [28] against their abstracts. I did not reopen all 33.

**4. Quality:** 3 good. **5. Clarity:** 2 fair. The r17 review gave 3. I weigh the 14 tables against one figure more heavily, and r18 added material without removing any. **6. Significance:** 2 fair. **7. Originality:** 3 good.

**8. Questions**
1. Does a report beat the commonest movement of the other economies after 2016? If the null is printed and discussed, my confidence rises. If it stays out, Quality falls to 2.
2. Which rule defines H5, and which economies and how many does X1 take? With one rule, a named sample and a claim limited to transfer, X1 would count in favour.
3. Why explain the trees and the transformer rather than the ridge? At four quarters no gain over it is established, and its parts are far simpler. An answer in terms of the path error or of what the ridge misses would help.
4. What does X6 do if fewer than, say, 85 of 100 quotes are right, and who checks the silences?
5. Do analysts do better with the documents than with Shapley values alone (X4)? If so, Significance goes to 3 and Overall to 5.

**9. Limitations:** yes. Section 7 is candid. Add that since 2017 the report is not shown to beat a guess from the other economies. The manuscript's own section is `not-applicable-to-a-proposal`.

**10. Overall:** 4, Borderline accept.

**11. Confidence:** 4. I recomputed the central tables with my own code and read equations (1) to (11), but I did not check every derivation line by line and reran no model.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points

- **H1 says "Holds" while its interval with years resampled includes zero.** Every other hypothesis is judged with years resampled. Write "Holds over economies only" in bold, as the tree does.
- **Years for a new test:** print 11 and 23 beside 8 and 15.
- **2022-2025 by December** is just above zero with both rules (0.147 and 0.143), and the text does not comment on it. One clause would do.
- **Third quarters within economies:** the sentence is right, but I found it in no stored file.
- **Reference [32]** is still outside the pool, as the log says. I found no pool record for [22] either, only for the related chapter [23].

## What would raise the score

| Change | Needs | Overall |
|---|---|---|
| B1 and B3, and the minor points | Text and stored results, with reruns of seconds | 4, firm |
| B2, one rule for H5 and a full design of X1 | Text only | 4, firm |
| Three figures in place of tables, and forecast examples | Local computation on stored parts | 4, with Clarity 3 |
| X6 with direction, silences, blinding and a threshold | People, a small task | 4, firmer |
| X1 run on named economies | New data and paid readings | 4, with transfer shown |
| X4, analysts doing better than with Shapley values alone | New data from people | 5 |

Text alone will not reach 5. What is missing is still evidence that somebody is helped.

## `owed`

- The rival by period, and the same-kind null of the Commission (question 1).
- One rule for H5, and the economies, count and claim of X1 (question 2).
- The linear forecaster within economies and with third quarters alone.
- The threshold and the sampling frame of X6 (question 4).

Sources:
- [From XAI to Stories: A Factorial Study of LLM-Generated Explanation Quality](https://arxiv.org/abs/2601.02224), cited as [33]
- [Using LLMs for Explainable, Data-Driven Insight Generation from Time Series](https://arxiv.org/abs/2607.18271), cited as [24]
- [An Interpretable Machine Learning Workflow with an Application to Economic Forecasting](https://www.ijcb.org/journal/v19n4/interpretable-machine-learning-workflow-application-economic-forecasting), cited as [22]
- [Forecasting and Explaining the Phillips Curve](https://arxiv.org/abs/2607.22453), checked and not close

## `contribution_type`, judged on r18

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's forecast moves and tell a documented reason from one only the forecaster gives. Contribution (iii), H5, the documented share (9) and the contrast (10) serve that reader on public data for 28 economies; the exact parts (2) are a known method applied well.",
  "affinity": {
    "General": {"score": 46, "why": "H3 holds in two forecasters and, pooled, in a linear one, but the attribution method and the recovery fact are known, and the evidence is one panel."},
    "Theory": {"score": 5, "why": "Equations (2), (3), (6) and (10) are standard identities, and there is no theorem or new proof."},
    "Use-Inspired": {"score": 80, "why": "Real public data, a named reader, SARIMA and a ridge as rivals and dated reports beside each reason fit the type; a test with analysts (X4) is missing."},
    "Concept & Feasibility": {"score": 56, "why": "A quote or a recorded silence for each exact part is a new idea shown on 480 cases, but it documents 0.13 of the weight and nobody has used it."},
    "Negative Results": {"score": 30, "why": "Reports do not test the explanation, joining principles loses to sampling and a linear model shares H3, but the central claims stay positive."}
  }
}
```
