# Alternatives to Shapley values, hybrids and local biplots

Exploration of 2026-12-23, asked by the author after accepting r10 (task log L41, L42). It changes nothing in r10 or in `paper/`. Code and numbers: `implementations/fg-tpl/FG-TPL/Benchmarks/multi-output-forecasters/methods*.py`, `methods.json`, `fig_methods_biplot.pdf`. The search was short.

## Answer

1. **Between inputs there is nothing to mix.** The forecaster of r10 is a sum by input. For additive models Shapley values and integrated gradients are the same [1], and here the measured difference is 3e-15. This is an argument for r10: its reasons do not depend on the method.
2. **Averaging methods is not worth it.** On a target with known parts the average is no better than Shapley values alone.
3. **A hybrid by place is worth it.** Exact parts between inputs, and an attribution method only inside the block of the own history, which r10 leaves closed and which holds most of the forecast.
4. **Draw two linked local biplots, not one.** In one plane the own history hides the five inputs.

## Methods considered

| Method | What it needs | Use here |
|---|---|---|
| Shapley values by group | Forecasts only | Main reading; exact with few groups |
| Integrated gradients [1, 2] | Gradients, or a grid for trees | Second reading inside the own history. Complete: its parts add up to the forecast |
| Layer-wise relevance for transformers [3, 4] | The inside of the network | TimeXer only. Not kept: its sum misses the forecast by 14% on average |
| Occlusion, one input alone | Forecasts only | Contrast. Their parts do not add up when inputs are joined |
| Integrated gradients for time series, TIMING [5] | Gradients | Not tested. Eight quarters are few for it |
| Forecasters that give Shapley values themselves [6] | Training a new model | Not tested. Precedent to cite |
| Average of explanations [7] | Several methods | Tested, not kept |

Methods that differ is a known problem [8], and no method is best in every neighbourhood [9].

## What was measured

Third-quarter origins of 2012-2025; same past origins as reference for all methods.

| Agreement with Shapley values, five inputs | Correlation | Same first input |
|---|---|---|
| Path, trees | 0.97 | 0.90 |
| Path, TimeXer | 0.92 | 0.78 |
| Relevance, TimeXer | 0.82 | 0.58 |
| Alone and left out, TabICLv2 | 0.77 and 0.83 | 0.67 and 0.72 |
| Path, exact sum | 1 | 1 |

| Error on known parts (mean part 0.146) | Trees | TimeXer |
|---|---|---|
| Shapley | 0.070 | 0.146 |
| Path | 0.075 | 0.147 |
| Relevance | does not apply | 0.146 |
| Left out | 0.083 | 0.147 |
| Average of all | 0.071 | 0.146 |

The error of TimeXer is that of the model, which learned the parts badly; no method repairs it.

| Own history opened, mean size in points | 1 quarter | 2 | 3 | 4 |
|---|---|---|---|---|
| Level of the total | 0.06 | 0.15 | 0.27 | 0.36 |
| Changes of the last year | 0.13 | 0.19 | 0.27 | 0.17 |
| Older changes | 0.04 | 0.08 | 0.09 | 0.10 |
| Five inputs together | 0.05 | 0.06 | 0.11 | 0.13 |

At one quarter the forecast follows the recent path; at four, the level weighs most. This part is an attribution and depends on the method. Path and Shapley values correlate in TimeXer by 0.96 to 0.97 for the level and by 0.52 to 0.78 for the older changes, on which the three members also agree little (0.25 to 0.60).

## Proposed change for a next revision

- Open $\phi_{1,h}$ of Equation 2 in three parts that add up to it: level, last year and older. The forecast becomes eight parts.
- Add to pillar 1 the statement that the parts between inputs do not depend on the method, with [1], against 0.58 to 0.90 of equal first inputs in unrestricted models.
- State which parts are exact (five inputs) and which are attributed (own history), and use integrated gradients as the check of the second.
- Main figure: a local biplot of the own history beside one of the five inputs, whose horizontals add up to the forecast without its base, and the contrast of two economies by part.

**Limits.** The equality is known, so it is an argument and not a contribution. The opened history was not tested against outcomes or against untrained responses, which r10 asks of any reading of an economy. No joint biplot of several explanation methods was found, in one search only.

## References

[1] Comparing Baseline Shapley and Integrated Gradients for Local Explanation, 2022, 2208.06096. [2] Sundararajan and Najmi, The Many Shapley Values for Model Explanation, ICML 2020, 1908.08474. [3] Ali et al., XAI for Transformers: Better Explanations through Conservative Propagation, ICML 2022, 2202.07304. [4] AttnLRP, 2024, 2402.05602. [5] Jang et al., TIMING, ICML 2025, 2506.05035. [6] SHAPformer, 2025, 2512.20514. [7] When Can You Trust Your Explanations?, 2024, 2406.14349. [8] The Disagreement Problem in Explainable Machine Learning, 2022, 2202.01602. [9] Which Explanation Should I Choose?, 2022, 2206.01254.
