# Hybrid Unemployment Forecasting and Explainability with Evidence from Public Reports

This workspace holds the paper on **PTAH** and **DLEA**, managed by `papersmith` 0.92.16.

- **PTAH** (Pooled Tree–Attention Hybrid) forecasts unemployment one to four quarters
  ahead for 28 economies. It is the mean of boosted trees and a transformer and reads up
  to 26 series on the labor market, activity, prices, expectations and institutions.
- **DLEA** (Document-Linked Evidence and Attribution) explains each forecast. Shapley
  values set the size of each reason, integrated gradients confirm its sign and date it,
  and a quote from a public report shows who saw the same movement.

## Paper

- [Paper (PDF)](https://amalvarezme.github.io/ExplicableMLempleo/explained-forecasts.pdf)
- [Read-only project dashboard](https://amalvarezme.github.io/ExplicableMLempleo/), a dated snapshot
- [Code, tests, tables of reports and quotes](https://github.com/amalvarezme/ptah-dlea), with the
  [main tables and figures](https://github.com/amalvarezme/ptah-dlea/tree/main/PTAH-DLEA) apart
- Companion study, PSANH: [arXiv:2612.42420](https://arxiv.org/abs/2612.42420) and its
  [code](https://github.com/amalvarezme/unemployment-forecast)

## Main findings

- In 2023–2025 PTAH was among the most accurate of twelve forecasters, with a mean error of
  0.401 points over four quarters. Paired tests did not separate it from PSANH, a seasonal
  autoregressive model, TabICLv2 or Chronos-2.
- The series on activity, prices, expectations and institutions brought no established gain
  in accuracy. They widen the reasons that the forecast can give.
- Confirmed last-year reasons kept their sign under other choices of the explanation more
  often than others of equal size, by 0.064 (95% interval 0.020 to 0.110).
- On labor inputs, reports matched their own economy more often than other reports did, by
  0.220 (0.133 to 0.312). Over all inputs they documented 0.13 of the total size of the
  last-year reasons, and 0.20 with a second report.
- The reasons explain the forecast, not the causes of unemployment.

## Layout

| Path | Content |
|---|---|
| `paper-explained/main.pdf` | The paper |
| `odd/tasks/evidence-checked-explanations.md` | Specification, tasks and log of the work |
| `datasets/` | Dataset cards |
| `papersmith.yaml`, `skills/`, `sections/` | Workspace configuration and tooling |

The LaTeX sources, proposals, protocols and implementation stay in the local workspace. The
raw panels and reports are not included.

## Earlier line of work

The project began with episode analogies between economies (FG-TPL, faithfulness-gated
temporal prototype learning). That line is closed and is not part of the paper. Its design
documents stay in [`docs/`](docs/) as a record.
