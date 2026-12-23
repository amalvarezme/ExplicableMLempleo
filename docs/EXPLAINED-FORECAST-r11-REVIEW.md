# Review of the explained forecast, r11

Read on 2026-12-23 by the `paper-reviewer` agent in proposal mode, over the published r11. Its verdict follows unchanged.

**Own check of the blockers, same day.** All five are confirmed with stored results.

- B1: rule L38 kept H4 and H5 only on (a) or (b); H5 was kept on (c), which was to be reported only. In `untrained.json`, (b) fails in the twelve comparisons (0.09 to 0.93 of untrained pairs reach the three sums).
- B2: L42 stated the condition; r11 dropped it.
- B3: Netherlands minus Greece is 1.27 in forecasts and 1.66 without the bases (-0.376 and 0.020). Leaving the base out reverses 0.12 to 0.15 of the pairs of economies.
- B4: `judged.json` holds the comparison with three members on the total only: -0.005 [-0.009, -0.001], both [-0.012, 0.002].
- B5: the constant is a sum of single inputs, so a share above one cannot be what no sum explains.

# Review of r11, proposal mode

**Verdict: overall 2 (Reject), confidence 4.** In journal terms this is a major revision, not a dead idea. The numbers are honest and reproduce. Five statements are wrong or inconsistent with the stored results, and all five can be closed in the text. Closing them brings it to 3. Reaching 4 needs new evidence.

## `did`

- **Workspace files read:**
  - The r11 revision, `.papersmith/model_spec.json`, `.papersmith/citations.json` and the r11 tree.
  - Both `candidates.json` files, `docs/EXPLANATION-METHODS.md` and `docs/EXPLAINED-FORECAST-r10-REVIEW.md` (read last, not used for scores).
  - In the benchmark folder: the README, the main result JSON files, and `opened.py`, `untrained.py`, `methods*.py`, `judged.py`, `exact.py`, `additive.py`, `common.py`, `tables.py`, `choose.py`.
  - The figure, and the task log `odd/tasks/evidence-checked-explanations.md` (L34 to L48).
- **Outside sources:** full texts of refs [4] and [8]. Pages for Bank of England SWP 1,143, arXiv 2106.04631 and arXiv 2607.22453. Six short generic web searches; no author, institution or project names were sent.
- **One calculation of mine:** I read the stored forecasts and bases with `/tmp/claude-1000/s/156667111446/scratchpad/rev_base.py`. No workspace file was edited.
- **Not available:** `.claude/skills/paper-writing/SKILL.md` does not exist here. I used `skills/paper-writing/references/paper-review.md`.

## `stoppedAt`

Full review reached in proposal mode, on r11.

## Blockers

**B1. H5 is kept by a different rule from the one fixed in advance, and from the one that rejects H4.**
- Place: hypothesis table, H4 and H5; Section 3; contribution (ii), "What exceeds that control is reported as learned, and nothing else is."
- The log (L38), fixed before computing, says: "H4 and H5 stay only if (a) or (b) exceed 0.95 of the random runs; (c) is reported." Here (b) is agreement against untrained pairs, and (c) is what is left after removing the untrained profile.
- `untrained.json` shows (b) fails in all twelve comparisons. H5 was then kept on (c).

| Horizon | H5 under H4's rule: untrained pairs at or above the three sums | H4 under H5's rule: persistence left after the control |
|---|---|---|
| 1 | 0.87, 0.75, 0.57 | 0.30, p 0.012 |
| 2 | 0.28, 0.10, 0.16 | 0.09, p 0.37 |
| 3 | 0.44, 0.09, 0.40 | 0.23, p 0.041 |
| 4 | 0.85, 0.13, 0.93 | 0.39, p 0.010 |

- One rule rejects both hypotheses. The other keeps H5 and keeps H4 at three of four horizons. The text reports neither column. It says only that the wording of H4 and H5 "come[s] from the review" and that the H4 threshold was fixed beforehand.
- Smallest change:
  - Mark H5 "Rejected by the rule fixed in advance; what is left after the control is exploratory".
  - Print both columns.
  - Replace "learned" with "not explained by linear untrained responses", until X1 runs its non-linear and exchanged-outcome controls.

**B2. "Between inputs the parts do not depend on the attribution method" is false as written.**
- Place: "What changes in the reading"; the heading before (4); "What still depends on a choice is the set of past origins".
- It holds for complete methods that credit an input only through its own function, with the same reference. The log (L42) states that condition; r11 dropped it.
- Counterexample: take f = x₁ + x₂ with standard normal inputs of correlation ρ. The conditional Shapley value of x₁ is x₁ + ρ(x₁ − x₂)/2, not x₁. The labour rates here are strongly related, so this matters.
- The cited source says so itself. Theorem 8 of [4] requires interventional SHAP or independent features, and adds that it "depends on the choice of the value function". The pool also holds 1903.10464 and 2006.16234 on this point; neither is cited.
- Smallest change: "For the same past origins and with inputs replaced rather than conditioned on, every complete method that credits an input only through its own function gives the same parts." Cite those two references.

**B3. The contrast between two economies leaves out the base, which differs by economy.**
- Place: the sentence after (11), "with the three pieces of (5) inside the own-history term"; the text after (12); panel (c) of `fig_linked_biplots.pdf`.
- Equation (11) is correct, because o contains b. The three pieces do not make up its first term: the base difference is missing.
- Panel (c) labels the bar "Forecast +1.66" for the Netherlands minus Greece. The stored forecasts are 0.388 and −0.879, a difference of **1.27**. The bases are −0.376 and 0.020.
- At that origin the base runs from −0.60 to 0.02 across economies. Over all origins, dropping it reverses the order of 12% to 15% of pairs, by horizon. At one quarter the mean size of the base (0.33) exceeds that of all parts together (0.25).
- This hits the stated use directly: "why two countries differ".
- Smallest change:
  - Write (11) as (b_a − b_a′) + Σφ₁ₘ + Σφⱼ.
  - Add a "Base (region, scale, breaks, economy)" bar and correct the total.
  - Report the size of the base.

**B4. H2 is read against the comparator that favours it.**
- Place: H2, its table row, and the accuracy table.
- The comparator has two members and the exact forecaster has three, so a third model is confounded with the five inputs. The like-for-like comparator, three members on the total only, is in `judged.json` and is not mentioned in r11.

| Path, 2012-2025 | Difference | Economies | Both resampled |
|---|---|---|---|
| Against two members (reported) | −0.009 | [−0.016, −0.001] | [−0.021, 0.002] |
| Against three members on the total only (omitted) | −0.005 | [−0.009, −0.001] | [−0.012, 0.002] |

- It also weakens H1. The three members on the total only are themselves level with the unrestricted mean: 0.002 [−0.009, 0.014]. Restricting costs nothing largely because the inputs add almost nothing.
- Smallest change: add that row to both tables, use it for H2, and say this under H1.

**B5. The statement about (6) is contradicted by its own values.**
- Place: "the joint share is the size of what no sum of single inputs explains".
- The constant v(∅) is also a sum of single inputs, and its ratio is exactly 1. The tabular model gives 1.16 to 1.37, so a better sum exists. Λ measures what these particular single effects miss, not what every sum misses.
- Replacing one related rate at a time also creates unrealistic inputs, which can inflate Λ. DC1 rests on this number.
- Smallest change: "what the single effects, taken against the past origins, leave unexplained", plus one sentence on unrealistic combinations.

## Minor points

1. **H7 has no control**, although the text "submits each sign to a control". A pooled autoregression with mean reversion would probably show the same shift. The split also depends on writing the window from its last value. Run H7 on such a regression, or call it a description.
2. **The H6 control is easy to beat.** Untrained responses lose error in the median (−0.084, −0.080, −0.010). State this, and the number of draws (1000).
3. **Omitted result in favour.** The five inputs together exceed 99% of untrained responses in error saved: 0.023, both [−0.028, 0.065].
4. **"What the planes keep" is selective.** The figure is drawn at four quarters, where youth goes only from 0.43 to 0.50. At one quarter employment (0.39) and long-term (0.20) are also poorly kept, not only participation.
5. **North Macedonia is a weak example for DC3.** Its long-term rate is missing throughout one period, which inflates education. Use Greece, and give the figures for the 23 complete economies (0.46, 0.52, 0.50, 0.36).
6. **Equation (4) needs a finite-step form.** Result 1 of [8] assumes differentiable parts, and a literal gradient of a tree is zero.
7. **"Best unrestricted combination"** in the claim should read "the unrestricted mean of the same families", as in H1.
8. **"Recover the truth equally well"** holds for additive truths. With a product, the exact parts miss by 0.006 [0.000, 0.013] more.
9. **The transformer also carries an economy effect**, which goes to the base. Say so beside "it is a description".

## Review form

**1. Summary.** The proposal forecasts the change in unemployment over four quarters in 28 economies. The forecast is a base plus the own history plus one part for each of five labour inputs. Two members see only the total rate; the third is a set of trees that never joins two inputs. Accuracy matches the unrestricted mean. Three signs of trust are then tested: error saved, agreement between accurate models, and repetition over time. Repetition does not exceed that of untrained responses, and the gain from the inputs is not firm.

**2. Contribution type.** Negative Results; the object is at the end.

**3. Strengths**
- The additive identities hold: (1) to (3), (8), and the split g_j.
- Failed hypotheses are printed as failed, with economies and years resampled.
- The untrained control is a good idea, and it overturned the author's own earlier claim.

**3. Weaknesses**
- Blockers B1 to B5.
- One panel, one target, latest-vintage data, and every outcome already used.
- The instrument is known, and the five inputs barely matter.

**4-7. Ratings**

| Criterion | Rating | Reason |
|---|---|---|
| Quality | 2 fair | Sound calculations; B1 to B5 affect central statements |
| Clarity | 3 good | Compact and candid; B3 misleads a reader of the figure |
| Significance | 2 fair | A useful warning, shown in one setting only |
| Originality | 2 fair | New combination and application; each piece has a precedent |

**8. Questions**
- Which single rule decides H4 and H5? If H5 fails, does the paper stand as a purely negative result? I think it can.
- Does H5 survive non-linear untrained responses and exchanged outcomes (X1)? Yes would raise the score; no would make a cleaner negative paper.
- Does the failure of repetition hold on a second target or panel?
- Does a plain autoregression reproduce H7?

**9. Limitations.** Yes. Section 6 and the hypothesis table are candid. Add the base and the choice of value function.

**10. Overall.** 2: Reject.

**11. Confidence.** 4. I checked the algebra and the main numbers. I did not rerun any model.

**12. Ethical concerns.** NO or VERY MINOR ethics concerns only.

**13. Paper formatting.** Not applicable to a proposal, and neither is the clarity of a manuscript.

## Your questions

### Is it new?

As a combination, yes, as far as the pool and six short searches reach. Each idea has a holder:

| Idea | Closest reference | What is left for r11 |
|---|---|---|
| Block-additive macro forecast | [1], [2] | Unemployment, 28 economies, black boxes in one block |
| Parts equal Shapley values | [4], Theorem 8 | Nothing; r11 says so |
| Split of error saved | [3]: "contributions of individual predictors in fitted models to the out-of-sample loss" | Nothing; r11 says so |
| Agreement among accurate models | [5]; [6]: "a practical diagnostic of reliability" | A test on forecasts |
| Untrained control | [7], images | Applied to profiles over time |
| **Agreement between trained models and an untrained model, together** | **Zafar et al. 2021, 2106.04631, text classifiers; not in the pool, not cited** | Forecasts, repetition over years, profiles by economy |
| Different horizons rest on different past values (H7) | "Explaining Time Series Forecasting with Horizon-Resolved Attribution", in the pool, not cited | Level against recent changes for unemployment |
| Shapley values for unemployment forecasts | "Opening the Black Box", 2021, in the pool, not cited | An exact sum, many economies |

"What is known" must add the last three.

### Is it significant for a Q1 journal?

Not yet. For applied AI, one panel is thin for a general warning about explanations. For economic forecasting, the inputs bring no firm gain, there is no established gain over no change at four quarters, and the data are not real-time. The most publishable message is the negative one.

### Do causes, pillars and hypotheses fit?

Partly.
- P1 answers DC1, but H6 and H7 concern the own history, not joined inputs.
- P2 answers DC2 with one hypothesis, which is not established.
- DC3 says panel averages hide differences between economies. H4 and H5 test repetition and sharing, so no hypothesis tests DC3. The contrast (11) is its real answer.
- Measure (6) is zero by construction for the proposed forecaster, so it cannot show success.

### Do the numbers match?

Yes. The accuracy table and the hypothesis results match the JSON files to rounding. So do the DC1 and DC2 ranges, the opened history, the planes and the input profiles. The exception is the forecast bar in the figure (B3). I found no invented number.

### Are the equations right?

| Equation | Verdict |
|---|---|
| (1), (2), (3) | Correct, given the context and replaced inputs |
| (4) | Equality correct for the same reference; the wider claim is false (B2) |
| (5) | **Correct.** The weights are right for three pieces and the parts add up to φ₁. It depends on how the window is written |
| (6) | Definition fine; its description is wrong (B5) |
| (7), (8) | Correct; "one in four" holds if signs are equally likely |
| (9), (10) | Correct as definitions |
| (11) | Correct; the sentence after it omits the base (B3) |
| (12) | Correct; the horizontals add up to the forecast without its base, which cannot be compared across economies |

### Do the citations support the reasons?

All quotes for r11's ideas are verbatim in the pool, and there is no hallucinated citation. The weak ones:
- **DC1:** both references concern correlated inputs, not models that join inputs. 1903.10464 and 2209.04012 fit better.
- **DC3:** both are about Okun's law, not forecasts. The reasons admit partial support.
- **P3:** GeoShapley makes place part of the explanation; r11 puts it in the base.
- **H7:** the third reference is generic. The horizon-resolved paper fits better.
- **Refs [1] and [2]** exist, but are not records in either `candidates.json`.

## `owed`: what would raise the score

| Change | Overall |
|---|---|
| Close B1 to B5 in text, tables and figure, using stored results | 3 |
| Also run X1, H7 on an autoregression, and the control on a second target or panel, with the negative result as the centre | 4 |
| Also clean outcomes (X3) or the reading task (X4) | 4 to 5 |

## `contribution_type`, judged on revision r11

Record `r11` in `contribution_type_revision`, outside the object. The file currently holds the r09 object.

```json
{"type": "Negative Results",
 "why": "The claim that carries r11 is that common signs of trust fail a control: untrained responses (10) repeat the profiles as much as the trained forecaster (H4 rejected, 0.55 to 0.65 of draws) and agree as much between sums. H2, H3 and H6 are not established either. The exact sum (1)-(3) with H1 is the instrument: its form and its link to Shapley values are known. The result needs deeper analysis (X1, a second setting) to be a strong negative result.",
 "affinity": {
  "Negative Results": {"score": 70, "why": "H4 is rejected and H2, H3 and H6 are not established, with a control that explains why profiles repeat. Missing: non-linear and exchanged-outcome controls, and a second panel or target that shows the failure is not particular to this one."},
  "Use-Inspired": {"score": 56, "why": "A real task, 28 economies over four quarters, with SARIMA and no change as references and a report made for an analyst. Missing: a reading task with people (X4), data as published at each date, and a use where the five inputs improve the forecast."},
  "General": {"score": 40, "why": "The control of explanations with untrained responses could serve any forecaster, but it is tested on one panel, one target and one forecaster, and the block-additive form is taken from earlier work."},
  "Concept & Feasibility": {"score": 34, "why": "Joining an exact sum, an opened own history and controls for trust is a workable concept shown on real data. It does not yet change how forecasts are explained, and most hypotheses on its use fail or stay open."},
  "Theory": {"score": 12, "why": "Equations (1) to (12) are definitions and known identities: additive parts equal to Shapley values and to path attributions, and the split of squared error. No new theorem or proof is offered."}
 }}
```

Sources:
- [From Shapley Values to Generalized Additive Models and back](https://arxiv.org/pdf/2209.04012)
- [Comparing Baseline Shapley and Integrated Gradients](https://arxiv.org/pdf/2208.06096)
- [On the Lack of Robust Interpretability of Neural Text Classifiers](https://arxiv.org/abs/2106.04631)
- [Infusing economically motivated structure into machine learning methods](https://www.bankofengland.co.uk/working-paper/2025/infusing-economically-motivated-structure-into-machine-learning-methods)
- [Blockwise Boosted Inflation](https://www.bankofengland.co.uk/working-paper/2025/blockwise-boosted-inflation-non-linear-determinants-of-inflation-using-machine-learning)
