<!-- proposal-workspace:artifact:v1 -->
# Hybrid unemployment forecasting and explanation with evidence from public reports

## One forecast, its reasons and the evidence behind them

This protocol states the evaluation of PTAH and DLEA as the paper reports it. It was written after the runs, so it records what was compared and how, and it is not a registration made before looking at the results. The designs on historical analogies stay in v01 to v10.

**Dataset:** quarterly panel of 28 economies with 2,712 economy-quarters and 2,520 windows of eight quarters; 26 series, 18 of them on the labor market from ILOSTAT and Eurostat, with GDP, consumer prices, expected growth, economic sentiment, vacancies and three institutions; 480 public reports of 2008 to 2025, one for each economy and year, and a second one for 433 of the cases; design on the origins of 2012 to 2021, held-out targets 2023Q1 to 2025Q4.

**Validation scheme:** yearly expanding window, models trained only on targets dated before the year of the forecast, 336 held-out forecasts of the next quarter and 252 held-out paths of four quarters; Friedman test over 28 economies, then paired Wilcoxon signed-rank tests with Holm correction, and 95% bootstrap intervals over economies; 3 seeds for each network, 4 repetitions of the explanation with independent draws of past origins.

**Authority.** Bound to the published `research-concept-faithfulness-gated-temporal-prototype-learning-r19.md` (SHA-256: `457464b2f0373240f9691821ec4a356bb397e3970c4b4e916b8699ba59467e0d`). The held-out years were known when the comparison was made, so it is not an independent test.

## Which claim does each comparison answer?

- H1: is PTAH accurate enough for its reasons to be worth reading [tests:E1]? The inputs that it reads and the date at which they are known are varied apart [tests:E7].
- H2: do reasons confirmed by two methods in two members keep their sign more often than others of equal size [tests:E2]? The same is asked of other forecasters [tests:E6].
- H3: do a high level and a recent rise move the forecast in opposite directions in both members [tests:E3]?
- H4: do the weights of PTAH fall on documented movements more than weights made without a forecaster [tests:E4]?
- H5: does a report match the data of its own economy more often than the reports of others do [tests:E5]?

**Reading order.** Accuracy first, then the parts, then the relations over the panel, and last the documents. No result on the documents can change a part, and no part is chosen because a report supports it.

## Shared partitions and leakage controls

**Calendar.** Each year from 2008 to 2025 is forecast by models trained on targets dated before that year. The number of epochs is chosen on the year before the forecast, and the network is then trained again with that year included. No fit or choice uses a date later than an origin that it serves.

**Missing quarters.** A quarter without a labor force survey is left missing and is not estimated. A target that crosses a survey break is excluded. When one of the last six series has no value in an economy, the past origins are read without it too and its part is zero.

**Explanation.** The parts use 64 past origins of the same quarter of the year, in four draws of 16, all earlier than the case.

**Reports.** The document is fixed by economy and year before a model is called. The readers do not see the data, the forecast or the parts. The rule of each set of questions was fixed before its reading.

## Inference and reporting rules

**Unit.** Economies are the unit of resampling. Where a claim concerns time, quarters or years are resampled as well and both intervals are given.

**Words.** "Separated" is used only for a corrected test, "established" only for an interval that excludes zero, and "nominally" for the rest.

**Checks on the tests.** A test over quarters that allows for correlation in time is reported beside the one over economies, because economies share shocks.

## Experiment [exp:E0] | Which quarters, series and reports can be used?

- **Hypothesis:** precondition of all the others. It covers the inputs of the forecaster [claims:1] and the documents [claims:9].
- **Priority:** core
- **Success criterion:** no origin uses a value dated after it, no target crosses a survey break, and every explained case has a report assigned by economy and year.
- **Estimated cost:** minutes on one processor.

**Procedure.** Count the windows by economy and the quarters without a survey, list the series that each economy publishes, and list the reports with their date and source. A failed count stops the comparison that depends on it.

### Expected Report: Coverage of the panel and of the reports

| Economy | Windows | Quarters without survey | Series missing | Reports | Second reports |
|:--|--:|--:|:--|--:|--:|
| Each of 28 | | | | | |

## Experiment [exp:E1] | Is PTAH accurate enough to be explained?

- **Hypothesis:** H1, on the mean of the two members [claims:1].
- **Priority:** core
- **Success criterion:** over the path of four quarters no corrected paired test separates PTAH from the best of the other forecasters, and PTAH is separated from persistence.
- **Estimated cost:** the networks and the pre-trained models on a GPU; the trees and the linear models on a processor.

**Procedure.** Twelve forecasters issue the same held-out origins. Those that can read the added series receive them, and the comparison is repeated with the 18 labor series in the others. Mean absolute error in points is read at one quarter, over the path, by horizon, by economy and by period. Intervals of PTAH are scored for coverage, width and interval score.

**Verdict.** Supported when the criterion holds. A lower mean error alone is reported as nominal.

### Expected Report: Error of the twelve forecasters

| Forecaster | Error, one quarter | Error, path | Mean rank | Corrected p | Difference from PTAH | Interval |
|:--|--:|--:|--:|--:|--:|:--|
| Each of twelve | | | | | | |

## Experiment [exp:E2] | Are confirmed reasons more stable?

- **Hypothesis:** H2, on the nested parts [claims:2] [claims:3], the second method [claims:4], the mark [claims:5] and the dates [claims:6].
- **Priority:** core
- **Success criterion:** the share of confirmed last-year reasons that keep their sign under the other choices of the explanation exceeds that of other reasons of equal size, with an interval above zero.
- **Estimated cost:** the longest step of the study, split over several GPU sessions.

**Procedure.** The parts are computed again with each draw of past origins, with a replacement taken from the most similar origins and with a replacement from the past of the same economy. A reason is stable when it keeps its sign in all of them. Confirmed reasons are compared with others in the same class of size. Two rivals are reported: the same number of reasons chosen only by size, and reasons on which the two members agree with Shapley values alone. The dates are compared with the Shapley values of single quarters.

**Verdict.** Supported, refuted or not established, for the last year and for the levels apart.

### Expected Report: Stability of the reasons

| Piece | Confirmed | Others of equal size | Difference | Interval | Largest reasons |
|:--|--:|--:|--:|:--|--:|
| Last year | | | | | |
| Level | | | | | |

## Experiment [exp:E3] | What does the forecast expect after a high level and after a rise?

- **Hypothesis:** H3, on the slopes [claims:7] and on the rule for a firm relation [claims:8].
- **Priority:** core
- **Success criterion:** in both members, at every horizon, the slope of the whole forecast on the level of unemployment is below zero and the one on its last-year change is above zero.
- **Estimated cost:** no new training; explanation of 1,901 origins of the four quarters.

**Procedure.** Slopes are read by input, piece, horizon and member, without season and also inside economies. A relation is firm only when it stays clear in the four conditions of the proposal. The slopes of the observed changes are set beside those of the forecast.

**Verdict.** Given for the panel and for the reading inside economies apart.

### Expected Report: Slopes of the forecast

| Member | Horizon | Slope on the level | Interval | Slope on the last-year change | Interval | Inside economies |
|:--|--:|--:|:--|--:|:--|:--|
| Trees | | | | | | |
| Transformer | | | | | | |

## Experiment [exp:E4] | Do the weights fall on documented movements?

- **Hypothesis:** H4, on the documented share of the weight [claims:9].
- **Priority:** secondary
- **Success criterion:** the documented share, beyond what the reports of other economies document, is larger with the weights of PTAH than with weights made from the size of each change, with an interval above zero under the observed rule.
- **Estimated cost:** three readings of each report for every set of questions.

**Procedure.** The share is computed with the own report and with those of other economies of the year, under the observed rule and under the wide one, which also takes estimates and tables.

### Expected Report: Documented share of the last-year weight

| Weights | Rule | Own report | Reports of others | Difference | Interval |
|:--|:--|--:|--:|--:|:--|
| PTAH | | | | | |
| Size of the change | | | | | |

## Experiment [exp:E5] | Does a report describe its own economy?

- **Hypothesis:** H5, on the statements behind the documented share [claims:9] and on the display that carries them [claims:10] [claims:11].
- **Priority:** core
- **Success criterion:** the statements of the own report match the data more often than those of the reports of other economies of the year, with an interval above zero.
- **Estimated cost:** the readings of E4 are used again.

**Procedure.** Three language models of different providers read each report without tools, and a program checks each quote letter by letter. Decoys pair the name of one economy with the report of another. The advantage is read by source, by period and by set of questions, and against a guess made from the commonest movement of the year. A person reads 100 quotes drawn at random, with a rule fixed before the draw.

**Verdict.** Given for the labor inputs, for GDP and prices, and for the last six inputs apart, and for 2022 to 2025 alone.

### Expected Report: Own report against others

| Set of questions | Period | Statements | Own | Others | Difference | Interval |
|:--|:--|--:|--:|--:|--:|:--|
| Labor inputs | | | | | | |
| GDP and prices | | | | | | |
| Last six inputs | | | | | | |
| Second documents | | | | | | |

## Experiment [exp:E6] | Do other forecasters give the same reasons?

- **Hypothesis:** H2 and H3 in other designs, with the same parts [claims:2] and the same rule for a relation [claims:8].
- **Priority:** secondary
- **Success criterion:** descriptive. Count the relations with one sign in every forecaster that reads the input, and compare the parts by rank correlation.
- **Estimated cost:** one GPU session for each network; one origin only for TabICLv2.

**Procedure.** PSANH, SARIMA, LSTNet and the ridge regression are explained with the inputs, past origins and pieces of PTAH. TabICLv2 is explained at one origin. None of them enters the definition of a confirmed reason.

### Expected Report: Relations common to the forecasters

| Input | Piece | PTAH | PSANH | SARIMA | LSTNet | Ridge |
|:--|:--|:--|:--|:--|:--|:--|
| Each relation | | | | | | |

## Experiment [exp:E7] | Which inputs, and known when?

- **Hypothesis:** H1 and the relations of the added series [claims:1] [claims:8].
- **Priority:** secondary
- **Success criterion:** an established fall of the error over the origins of 2012 to 2021 without a rise over those of 2022 to 2025.
- **Estimated cost:** one training of PTAH for each set of inputs.

**Procedure.** PTAH is trained with the six first labor inputs, with 18 series, with GDP and prices, with each group of the last six series, and with the 26. It is trained again with GDP one quarter late. Error, firm relations and stability of the reasons are compared. The rule for the last six series was fixed beforehand. Whether they stay does not rest on the rule alone, because theory names them, and the paper says so.

### Expected Report: Sets of inputs

| Inputs | Error, 2012 to 2021 | Error, 2022 to 2025 | Change | Interval | Firm relations | Stable reasons |
|:--|--:|--:|--:|:--|--:|--:|
| Each set | | | | | | |

## Reporting contract and order of execution

**Order.** E0, then E1 and E7, then E2, E3 and E6 on the fitted models, and last E4 and E5. The readings of the reports do not depend on the forecaster and are not repeated when it changes.

**Always shown.** Every table gives the number of cases, the interval and the rule used. Results that go against the proposal stay in the main text: the comparison when the others read only the labor series, the years up to 2022, and the periods in which the advantage of the reports is not established.

**Discussion.** Comparative for E1 and E6, sensitivity for E2 and E7, interpretability for E3, E4 and E5. Failure analysis covers the shock of 2020 and 2021 and the economies with the largest error.

**Owed.** Independent people check the quotes with the title of the chapter in view, analysts try the display, and the data known at each date replace the revised ones.

## Comparison sources and external validation

The unit is a short panel of economies. No public benchmark fixes the folds or the seeds for it, so the partition is the one of the companion study.

| Baseline | Repository | Venue and reason |
|:--|:--|:--|
| PSANH, persistence, seasonal naive, local linear, SARIMA, ridge | [Companion study](https://github.com/amalvarezme/unemployment-forecast) [verified: 2026-12-29] | arXiv 2026, preprint version. Same economies, held-out years and tests. |
| Gradient boosting | [scikit-learn](https://github.com/scikit-learn/scikit-learn) [verified: 2026-12-29] | JMLR 2011. Pooled trees with one model for each horizon. |
| LSTNet | [LSTNet](https://github.com/laiguokun/LSTNet) [verified: 2026-12-29] | SIGIR 2018. Pooled network with a linear term; run with the code of the companion study. |
| TabICLv2 | [TabICL](https://github.com/soda-inria/tabicl) [verified: 2026-12-29] | ICML 2026. Pre-trained on synthetic tables; reads the panel without changing its weights. |
| Chronos-2 | [Chronos](https://github.com/amazon-science/chronos-forecasting) [verified: 2026-12-29] | arXiv 2025, preprint version. Pre-trained on series; sees each economy alone. |
| TSMixer | [TSMixer](https://github.com/google-research/google-research/tree/master/tsmixer) [verified: 2026-12-29] | TMLR 2023. A compact version written for this study, not the published code. |
| TimeXer | [TimeXer](https://github.com/thuml/TimeXer) [verified: 2026-12-29] | NeurIPS 2024. Design of the transformer inside PTAH, not a rival. |

**Limits of the comparison.** Each recent design has one setting. The three had been seen in the exploration that led to PTAH. An overlap of the series that trained Chronos-2 with this panel cannot be excluded.

## Reference Sources

Labor series come from the ILOSTAT quarterly tables, and the worker flows from Eurostat. GDP and prices come from Eurostat and the World Bank, with one series each from the IMF; expected growth from the IMF outlooks; sentiment and vacancies from Eurostat; employment protection from the OECD; union density from the ILO; and self-employment from the World Bank. The reports are those of the European Commission, ECLAC and national offices. The [code repository](https://github.com/amalvarezme/ptah-dlea) [verified: 2026-12-29] lists every report with its link and holds every quote with the record of each reader. The panel holds revised data.

## Changes

**What:** Replace the design on historical analogies with the evaluation of PTAH and DLEA: accuracy, stability of confirmed reasons, relations over the panel, documented reasons, other forecasters and sets of inputs.

**Why:** The paper explains a hybrid forecaster with evidence from public reports, and the protocol of the workspace has to describe that study.

