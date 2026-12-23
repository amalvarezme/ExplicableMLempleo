# Review of the explained forecast, r12

Read on 2026-12-23 by the `paper-reviewer` agent in proposal mode, over the published r12. Its verdict follows unchanged.

**Own check of the blockers, same day.** All seven are confirmed, B1 and B3 to B5 with separate code (`after_review.py` in the benchmark folder). Brackets resample economies and years unless stated.

- B1: a sum of standardised last-year changes, with no forecaster, agrees with the reports by 0.48 [0.32, 0.62], and without the total by 0.37 [0.18, 0.54], against 0.33 and 0.26 of the coupled parts. The difference excludes zero over economies and not with years resampled. The log already said that the reports test the inputs and not the attribution (L8); r12 left it out.
- B2: the stored results hold the rows that the text leaves out.
- B3: with the same totals by input, the coupling still beats an equal correction: trees 0.179 against 0.212, -0.033 [-0.042, -0.025]; transformer 0.369 against 0.391, -0.021 [-0.033, -0.011]. This is the comparison to report.
- B4: the older piece of total unemployment correlates 0.65 with the last-year change and 0.37 with the earlier one.
- B5: path error minus SARIMA, weighting origins equally, -0.076 [-0.186, 0.013] in 2012-2021 and -0.042 [-0.147, 0.041] in 2022-2025.
- B6: at one quarter the observed slopes of participation and employment are -0.24 and -0.24, the sign of the forecaster. The sentence is false for these two.
- B7: `methods.py` follows Ali et al. (2022), not [6].

# Review of r12

**Verdict: overall 2 (Reject), confidence 4.** In journal terms this is a major revision with a usable centre. Nearly every number matches the stored results. The problem is what the two main results show:
- The contrast with reports is matched by a rule that uses no model (B1).
- Most of the gain of the coupling comes from being given the totals of its own reference (B3).

Closing B1 to B7 brings it to 3. Reaching 4 needs new evidence.

## `did`

**Read**
- The r12 revision; `.papersmith/model_spec.json`; the r12 tree; the r12 entries of `.papersmith/citations.json`; titles of all pool rounds and the abstracts I cite.
- `odd/tasks/evidence-checked-explanations.md`, L50 to L56, plus excerpts of earlier entries including L8.
- In `multi-output-forecasters/`:
  - Code: `pieces.py`, `pieces_read.py`, `hybrid.py`, `methods.py`, `shapley.py`, `common.py`, `nets.py`, `explain.py`, `coupled_figure.py`.
  - Results: `pieces.json`, parts of `joined.json`, `methods.json` and `summary.json`, the README sections and the figure. I did not open `hybrid.json`.
- The READMEs of `evidence-rag-recent` and `evidence-rag-historical`, and the 2024 readings for Norway and Greece.
- The opening part of the r11 review, after forming my view of r12.
- `skills/paper-writing/references/paper-review.md`, late and only its first part. The `.claude/skills/` path does not exist here.

**Computed.** Two read-only scripts over the stored arrays: `/tmp/claude-1000/s/156667111446/scratchpad/a.py` and `/tmp/claude-1000/s/156667111446/scratchpad/b.py`. Results marked **[mine]** come from them. They are post hoc and need your own rerun. No workspace file was edited.

**Searched.** Five generic web searches and a few arXiv pages. No author, institution or project name was sent.

## `stoppedAt`

Full review reached in proposal mode, on `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r12.md`. There is no `round` object, because no whole paper was reviewed.

## Blockers

**B1. The contrast with reports does not test the explanation, and an earlier check in this project already said so.**
- **Place:** contribution (iii), H4, H5, Section 3, pillar P3.
- **Known before r12:** `evidence-rag-recent/README.md` has a section titled "What the test measures: the inputs, not the attribution". It finds no gain of SHAP over weights taken from the data alone "in any sample". L8 records the same. r12 does not mention it.
- **Same check on r12 [mine]:** I replaced the last-year part by the standardised change of the input. The sign is + for the unemployment rates and − for participation and employment. No forecaster is involved.

| Correlation with the reports | Coupled last-year part | No model | Coupled minus no model: economies; both |
|---|---|---|---|
| All inputs | 0.33 | 0.48 | -0.14 [-0.24, -0.04]; [-0.34, 0.05] |
| Without total | 0.26 | 0.37 | -0.11 [-0.19, -0.03]; [-0.29, 0.05] |
| To September, all inputs | 0.17 | 0.30 | -0.13 [-0.23, -0.02]; [-0.32, 0.09] |
| To September, without total | 0.14 | 0.25 | -0.11 [-0.20, -0.04]; [-0.29, 0.07] |

- Of 500 random linear responses to the same changes, 23% agree with the reports as well as the forecaster does.
- Exchanging reports between economies only shows that reports carry information about their own economy. It cannot show that the explanation is right.
- The stored ceiling is also missing from the text: 0.52 with the directions seen in the data (`pieces.json`, `ceiling_with_the_data`).
- **Smallest change:**
  - Add the model-free row, the random responses and the ceiling to Section 4.
  - Reword (iii): "Reports document the recent movement of the inputs behind each part. They do not validate the size or sign of the part."
  - Title H4 "Reports document the inputs behind the last-year parts".

**B2. H4 and H5 are reported more favourably than the stored results allow.**
- **The other measure fixed in L52 is left out.** Rule (G) named two measures: own minus exchanged reports, and contrasts. Only contrasts appear. For the coupled last-year part, own minus exchanged is:
  - 0.059, economies [0.024, 0.096], both [-0.009, 0.125];
  - without total 0.063, economies [0.023, 0.108], both [-0.016, 0.144];
  - in the 66 recent cases 0.006, both [-0.108, 0.125].
- **The reference that "decides" gives less.** With the exact pieces, the correlation without total is 0.24, both [-0.002, 0.435].
- **H5 depends on late documents.** With reports to September its gain is 0.116, economies [-0.003, 0.226], both [-0.072, 0.279]. The text gives neither.
- **With all inputs there is no gain.** Last-year minus whole is 0.035 [-0.038, 0.140] over economies. This is not stated.
- **Contribution (iii) carries no qualifier**, although with clean dates both joint intervals include zero.
- **Smallest change:**
  - Print these rows.
  - Mark H4 "Holds over economies; with years resampled only when later documents are included, and only in one of the two measures".
  - Mark H5 "Not established with reports dated before the origin".

**B3. H2 is close to guaranteed by construction, so (7) is not a fair judge as used.**
- **Place:** H2, contribution (i), (5), (7), (8).
- **The reason:** the reference satisfies Σₘφ*ⱼₘ = φⱼ, and (5) is given that same φⱼ. Path and relevance are not. Take any shape a. Adding (φⱼ − Σa)/3 to each piece is the orthogonal projection onto a set that contains φ*. Its squared error therefore cannot rise.
- **Measured [mine]**, error (8):

| | Raw shape | Equal correction, same total | Coupling (5) |
|---|---|---|---|
| Trees, path | 0.230 | 0.212 | 0.179 |
| Transformer, path | 0.433 | 0.409 | 0.385 |
| Transformer, relevance | 0.622 | 0.578 | 0.559 |

- In the transformer, averaging the two raw shapes with no Shapley value already gives 0.419. The step from there to 0.369 is due to the shared totals.
- The scope sentence "Part of the gain ... is due to its exact totals" understates this.
- The text gives only the mean of the horizons, while everything else is read at four quarters. There the transformer's error is 0.51, not 0.37 (`by_horizon`).
- The reference is computed for all 480 cases. In this proposal the coupling therefore approximates something already available.
- **Smallest change:**
  - State the projection argument.
  - Compare only readings with the same total: equal thirds (0.86 and 0.89, stored but not reported), the equal correction, and (5).
  - Add the four-quarter errors.
  - Reword H2: "Given the Shapley totals, the path shape places them in time better than an equal split or an equal correction." The point estimates support this, and it is a stronger claim than the present one. The interval against the equal correction is still owed.

**B4. The "older" piece contains the last-year change.**
- **Place:** "Inside an input: three pieces"; DC2; contribution (i), "separate where an economy stands from what moved in the last year"; the Norway and Greece example.
- **Evidence:** in `pieces.py`, `split` takes every quarter minus the last value, and "older" is the first three quarters of that. So x₁ − x₈ = (x₁ − x₄) + (x₄ − x₈), and the second term is the last-year change.
- **Effect [mine]:** for total unemployment at four quarters, the older piece correlates 0.65 with the last-year change and 0.37 with the earlier change.
- This touches (7) to (9), H4, H5 and the 0.18 "by older changes" in the example.
- **Smallest change in text:** define the pieces as they are coded ("distance of the three oldest quarters from the last value") and withdraw "separate".
- **Proper fix:** move x₄ − x₈ into the last-year piece and rerun `pieces.py`.

**B5. H1 is incomplete and has no result file.**
- I found no committed JSON with the row of forecaster (1) (0.706, 0.418) or its intervals. They do reproduce from the cached predictions [mine], and so do the 0.004 and 0.009 of Section 6.
- With years resampled as well, and origins weighted equally, the path gain over SARIMA is [-0.186, 0.013] in 2012-2021 and [-0.147, 0.041] in 2022-2025 [mine].
- H5 says "not with years resampled". H1 only says "over economies".
- **Smallest change:** store the table, and add "not with years resampled".

**B6. One statement about the observed slopes is false.**
- **Place:** "At one quarter the observed level slopes also have the other sign".
- `pieces.json` (`outcomes`) gives -0.24 for participation and -0.24 for employment at one quarter. The forecaster gives -0.02 and -0.01, which is the same sign.
- The sentence is true for the other four inputs. For three of them the interval excludes zero on the opposite side: youth [0.02, 0.36], education [0.02, 0.33], long-term [0.14, 0.42].
- So at one quarter the panel contradicts those relations of the forecaster. "Mix them with the season" is untested until X3.
- **Smallest change:** name the four inputs, give the intervals, and call the season a conjecture.

**B7. Reference [6] is cited for a rule that it argues against.**
- **Place:** the sentence before (4), "with the attention weights and the scale of the normalisations held fixed [6]".
- `methods.py` says its relevance "follows Ali et al. (2022)". The full text of [6] says that Ali et al. regard the attention matrix "as constant ... by stopping the relevance flow through the softmax", "which reduces the faithfulness". [6] propagates through the softmax.
- **Smallest change:** cite Ali et al. (2022) for (4), keep [6] as the alternative, and correct the "why" of `equation:4`.

## Review form

**1. Summary.** The proposal explains a four-quarter unemployment forecast for 28 economies. The forecaster is the mean of boosted trees and a transformer with six labour inputs. Shapley values divide the forecast between inputs. Integrated gradients and relevance divide each input into level, last year and older changes, rescaled to the Shapley total and checked against exact nested values. The parts are then related to the inputs, set against directions read from public reports, and drawn in two linked biplots.

**2. Contribution Type.** Use-Inspired (object at the end).

**3. Strengths and Weaknesses**

*Strengths*
- An exact reference with 1,536 windows per case and past origin is a real asset. Few applied papers have one.
- Limits are stated openly: voting fails, relevance adds nothing detectable, and the inputs add no established accuracy.
- The sign of the level relations is sturdier than the text says. At four quarters, raw path and raw relevance, without Shapley totals, also give negative slopes in both forecasters for five inputs [mine]. Only employment in the trees differs.
- The base now has its own bar in the contrast of two economies, and (11) adds up.

*Weaknesses*
- **Quality:** B1 to B5.
- **Clarity:** the text is clear. The three-piece definition (B4) and the coordinates of (3) are not.
- **Significance:** the analyst's gain is untested (X4). The coupling is shown only where it is not needed.
- **Originality:** real in the contrast with reports, modest elsewhere.
- **Over-hedged:** the raw path and relevance slopes would support a stronger sentence in (ii) than the current five readings do.

**Pertinence.** The motivating sentence is good: "An analyst who has to say why the forecast of a country moves or why two countries differ". It fits applied AI or forecasting journals.

**Novelty, by contribution**

| Claim | Closest work | What differs |
|---|---|---|
| (i) Coupling | [GroupSegment-SHAP](https://arxiv.org/abs/2601.06114) (feature group by time segment) and [GRAIL](https://arxiv.org/abs/2610.29036) (Owen values over temporal regions), neither in the pool. In the pool: TempShap (2610.33330), WindowSHAP (2211.06507), SHAPformer (10.1038/s41467-026-73243-5). [G-DeepSHAP](https://arxiv.org/abs/2105.00108) has a group rescale rule that restores the sum | I found no work that places Shapley totals in time with a gradient shape. The parts are known, so the novelty is the recombination |
| (ii) Relations | Hall and Kudlyak (10.1086/718588, in the pool): the yearly fall "is stable at around one tenth of the current level of unemployment" | Extends a known relation to six inputs and 28 economies. This source should be cited in the text |
| (iii) Contrast with reports | [7] runs the other way, from attributions to text. 10.1016/j.techfore.2025.124094 uses text as an input | Novel as far as the pool and my searches reach. B1 limits what it shows |
| (iv) Linked biplots | [8], and 10.1016/j.ecoinf.2024.102892 (biplots for predictions) | A useful display, not a separate contribution |

The claim of no panel "explained in this way" also survived my search. The nearest are single-country studies, such as the [Bank of England workflow](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2022/an-interpretable-machine-learning-workflow-with-an-application-to-economic-forecasting.pdf) for the United States.

**Coherence of causes, pillars and hypotheses**
- DC1 to P1 holds, but H1 (accuracy) does not answer DC1. It is a precondition and could be labelled so.
- DC2 is answered by the pieces, which are built in P1. In P2, H3 covers only the level, so nothing in P2 tests the separation. H5 does, but sits under P3.
- DC3 to P3 is the weak link. The cause speaks of explanations; the test measures inputs (B1).
- EF2 is illustrated (level -0.30, last year +0.10) but has no hypothesis.

**Order of events**
- "The rule for H2 to H4 was fixed before computing" is true of L52.
- L52 was written after reading the voting results on the same cases and reports. It already noted that relations agree "mainly with the level at four quarters". H3 is stated for exactly that.
- Rule (H) also covered the last-year relations. Only 2 of 6 are firm at four quarters, and none at one or two. Say both things.

**Adjusted novelty concordance.** The title is safe. Contributions (i) and (iii) claim more than their evidence (B1 to B4). Contribution (ii) says "three methods", but all five readings are rescaled to the same Shapley totals. Add the raw readings.

**Equations**

| Eq. | Verdict |
|---|---|
| (1), (2), (6), (11) | Correct |
| (3) | Correct only if the cells are the last value and the changes to it, as in the code. As written, over 𝐗, no sum of raw cells gives a "level". Say so |
| (4) | Usable, but the frozen model differs at 𝐗 and at 𝐗ᵣ, and the parts do not add up to the forecast. State both |
| (5) | Adds up, unless every aₗ is zero, where it is undefined (the code uses thirds). "Gives the shape" can fail: signs flip in 0.5% to 3.4% of pieces [mine]. φⱼ here belongs to one forecaster, unlike in (2) |
| (7) | Correct: weights, sum and the count of 1,536 all check. It is exact for this split, these past origins and this nesting only |
| (8) | Correct. It pools the horizons, so the later ones weigh more |
| (9) | Correct, but the table uses the exact pieces, while the text defines φⱼₘ as the coupled ones |
| (10) | Correct as coded. "Moved" also includes "stable". "No data of the case enter it" is true |
| (12) | Correct. The horizontal is exact. Say how the report point is projected on the vertical |

**Citations.** All quotes for the r12 ideas and for equations (1) to (12) appear in the pooled abstracts. The "partial support" labels are honest. No source supports H4 or H5 directly, and the file says so. The only mismatch I found is B7. No hallucinated reference was found.

**4. Quality:** 2 fair. **5. Clarity:** 3 good. **6. Significance:** 2 fair. **7. Originality:** 2 fair.

**8. Questions**
1. Does any explanation-specific quantity agree with the reports better than the model-free change? If yes, Quality and Significance rise.
2. At a finer resolution, does the coupling beat sampled nested Shapley values at equal cost? If yes, (i) becomes useful.
3. Do H4 and H5 survive the corrected split of B4?
4. Why explain six inputs when total unemployment alone forecasts as well? The scope answers "to explain"; the introduction should say it first.

**9. Limitations:** yes, mostly. Missing are B1 and the single reader for the 179 older cases. `not-applicable-to-a-proposal` for the manuscript's own section.

**10. Overall:** 2, Reject. **11. Confidence:** 4. I checked the equations and most numbers, but did not retrain any model.

**12. Ethical concerns:** NO or VERY MINOR ethics concerns only.

**13. Paper Formatting Concerns:** `not-applicable-to-a-proposal`.

## Minor points
- "Two methods name the same first input in 0.58 to 0.90" refers to the five inputs other than the total. Say so.
- Long-term, last-year change: the readings differ in sign, but the table lacks "not in every reading".
- "Two in five statements come from reports of October to December": 206 of 552 (37%) do. Another 15 are undated.
- Counts such as "employment in 196" cover only rise and fall. With "stable", total unemployment is stated most, 210 against 206.
- The asterisk in panel (c) also requires agreement with the data. The text says only that both reports state the movement.
- In panel (a) the labels overlap and the report points bunch together. A dot plot by input may read better.

## What would raise the score

| Change | Overall |
|---|---|
| Close B1 to B7 in the text, with the stored and recomputed rows | 3 |
| Also rerun with the corrected split, and show the coupling beating same-total and equal-cost rivals on known parts by quarter (X2, extended) | 4 |
| Also a declared contrast in which the explanation beats the model-free rule, with enough cases | 4, firm |
| Also X4, analysts doing better with the planes and quotes than with Shapley values alone | 5 |

**X1 as designed cannot decide H4.** With 28 economies, a one-sided 5% test has power of about 0.53 if the true correlation is 0.33, and 0.22 if it is 0.17, the value with clean dates. Detecting 0.17 with 80% power needs about 213 independent cases. Pool several origins, and add the model-free rival to the rule, before paying for readings.

## `owed`
- Your decision on (iii): recast it as documentation of the inputs, or find a contrast that tests the explanation.
- The rerun with the corrected split (B4) before any paid reading.
- A stored result file for H1.

## `contribution_type`, judged on r12

```json
{
  "type": "Use-Inspired",
  "why": "The use decides it: an analyst who must say why a country's unemployment forecast moves, for 28 economies, with six labour inputs and dated reports. Equations (10) to (12) and H4 are built for that reader. The coupling (5) recombines known attributions, and H2 shows it only where the exact values (7) can be computed.",
  "affinity": {
    "General": {"score": 45, "why": "It has a method (5), an exact reference (7) and tests with intervals. But the gain in H2 comes mostly from sharing the totals of the reference, and it is shown for one forecaster and one panel."},
    "Theory": {"score": 8, "why": "The additive identities (2), (6), (7) and (11) are correct but standard. There is no theorem on the error of (5), not even the projection argument that explains most of H2."},
    "Use-Inspired": {"score": 68, "why": "Real public data, a named reader, a non-ML comparator (SARIMA) and a contrast with official reports fit the type. Missing: evidence that analysts gain from it (X4) and a contrast that tests the explanation."},
    "Concept & Feasibility": {"score": 52, "why": "Setting attributions against reports read blind to the data is a new idea at pilot scale, exploratory by its own account. The type asks for strong support, and a model-free rule agrees with the reports at least as well."},
    "Negative Results": {"score": 22, "why": "Voting between methods, the gain of relevance and the documented origin all fail, but they stand in the scope section as limits. The hypotheses are positive and no surprising failure is analysed."}
  }
}
```

Sources:
- [AttnLRP](https://arxiv.org/abs/2402.05602)
- [GroupSegment-SHAP](https://arxiv.org/abs/2601.06114)
- [GRAIL](https://arxiv.org/abs/2610.29036)
- [Explaining a Series of Models by Propagating Shapley Values](https://arxiv.org/abs/2105.00108)
- [Bank of England interpretable machine learning workflow](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2022/an-interpretable-machine-learning-workflow-with-an-application-to-economic-forecasting.pdf)
