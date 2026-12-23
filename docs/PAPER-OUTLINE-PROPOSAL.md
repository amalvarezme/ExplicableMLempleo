# Paper outline: an interpretable forecast of unemployment across economies

Proposal of 2026-12-22, fourth version, after the author returned to the explained forecast. The problem tree, pillars and hypotheses are in `EXPLAINED-FORECAST-r10-DRAFT.md`. Nothing in `paper/` changes before the user approves it.

**Question.** Can unemployment in 28 economies be forecast over four quarters as what its own history says plus one reason for each other labour input, without losing accuracy, and what can those reasons be trusted for?

**Type.** To be agreed again. The judge reads it as negative results first and use-inspired second.

**Forecaster.** Mean of TabICLv2 and TimeXer on the total rate and boosted trees that never join two groups of inputs. Path error 0.697 and 0.411 in the two periods, against 0.700 and 0.415 of the mean of the unrestricted families adopted before and 0.790 and 0.460 of SARIMA. All six groups stay.

| Section | Content | Evidence (`multi-output-forecasters`) |
|---|---|---|
| 1. Forecast as a sum | Own history plus five parts; no loss of accuracy; what the inputs add is small and not firm | `exact.py`, `judged.py` |
| 2. Reasons at a date | Reasons shared by three exact sums, against outcomes and size | `agreed.py`, `judged.py` |
| 3. Reasons of an economy | Leading input by economy; profiles against untrained responses | `profiles.py`, `untrained.py` |
| 4. Local biplot (main figure) | Contrast of two economies by input, to be redrawn with the exact parts; dated reports as context | `figure.py`, `evidence-joint-biplot` |
| 5. Historical analogies | Prototypes, shortened; keeps the link with thesis objective 1 | current paper |
| 6. Limits | Results that went against the method | current paper |

**Not claimed.** A new model class or decomposition; that the inputs or the reports improve the forecast; that parts are causes; that a repeated or shared reason is a true one; differences between regions.

**Open.** Acceptance of the draft and agreement on the paper type.
