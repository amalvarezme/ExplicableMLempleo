# Hybrid Unemployment Forecasting and Explainability with Evidence from Public Reports

This workspace holds the paper on **PTAH** and **DLEA**, managed by [papersmith](https://github.com/LIAUNAL/papersmith-ai) (`smith`) 0.93.2.

- **PTAH** (Pooled Tree–Attention Hybrid) forecasts unemployment one to four quarters
  ahead for 28 economies. It is the mean of boosted trees and a transformer and reads up
  to 26 series on the labor market, activity, prices, expectations and institutions.
- **DLEA** (Document-Linked Evidence and Attribution) explains each forecast. Shapley
  values set the size of each reason, integrated gradients confirm its sign and date it,
  and a quote from a public report shows who saw the same movement.

## Article and sources

| Version | PDF | LaTeX sources |
|---|---|---|
| Article (arXiv layout) | [`paper/main.pdf`](paper/main.pdf) | [`paper/main.tex`](paper/main.tex), `paper/refs.bib`, `paper/Figures/`; upload package in [`paper/arxiv/`](paper/arxiv/) |
| Version for a journal | [`paper/journal/article.pdf`](paper/journal/article.pdf) | [`paper/journal/article.tex`](paper/journal/article.tex) |
| Its online resource | [`paper/journal/online_resource_1.pdf`](paper/journal/online_resource_1.pdf) | [`paper/journal/online_resource_1.tex`](paper/journal/online_resource_1.tex) |

To compile any of them, run `latexmk -pdf` on its `.tex` file inside its folder. The article
has not been posted on arXiv yet.

## Code and tests

The forecasters, the explanations, the tables of reports and quotes, the stored results and the
tests are in [ptah-dlea](https://github.com/amalvarezme/ptah-dlea), linked here as a submodule. Its folder
[`PTAH-DLEA`](https://github.com/amalvarezme/ptah-dlea/tree/main/PTAH-DLEA) holds the main tables and figures.

```
git clone --recursive https://github.com/amalvarezme/ExplicableMLempleo.git
cd ExplicableMLempleo/implementations/fg-tpl
```

The companion study, PSANH, is in [arXiv:2612.42420](https://arxiv.org/abs/2612.42420), with its
[workspace](https://github.com/amalvarezme/hamiltonianEconomia) and its
[code](https://github.com/amalvarezme/unemployment-forecast).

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

## Workspace

[The dashboard](https://amalvarezme.github.io/ExplicableMLempleo/) is a dated, read-only snapshot of
the complete workspace. After cloning, run `npm install` once, then `smith status .` checks the workspace
and `smith ui .` opens it.

| Path | Content |
|---|---|
| `proposals/`, `experiments/` | Current proposal (r19) and experiment protocol (v12) |
| `sota-pool/` | Pool of references behind the citations |
| `odd/tasks/evidence-checked-explanations.md` | Specification, tasks and log of the work |
| `datasets/` | Dataset cards |
| `papersmith.yaml`, `.papersmith/`, `skills/`, `sections/` | Workspace configuration and tooling |

Earlier proposals, internal reviews, the raw panels and the reports stay in the local workspace.

## Earlier line of work

The project began with episode analogies between economies (FG-TPL, faithfulness-gated
temporal prototype learning). That line is closed and is not part of the paper. Its design
documents stay in [`docs/`](docs/) as a record.

## License

The code is released under the Apache License 2.0 (`LICENSE`). The text and figures of the article
belong to their authors, and the data and the reports keep the terms of their sources.
