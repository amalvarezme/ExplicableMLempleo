# An explained forecast of unemployment for 28 economies

Draft of revision r12, 2026-12-23. The centre is the explanation of an acceptable forecaster that uses the six labour inputs: three post hoc methods coupled by role, the relations they show, and their contrast with dated reports in linked local biplots. Not published.

## Question

Which labour inputs move the forecast of unemployment in each of 28 economies, at what moment of their past, in which direction, and do the public reports of that economy describe the same movement?

The forecaster has to be acceptable, not a record: better than the usual reference and using the inputs. The work goes into its explanation. Three families of post hoc methods answer different parts of the question. Shapley values divide the forecast between inputs that act together, but at the cost of many evaluations for each further detail. Integrated gradients and layer-wise relevance place a contribution in time at little cost, but divide it between inputs less well. This proposal gives each method the part it does well, checks the result against an exact reference, and reads it beside what central banks, the European Commission and the IMF published.

**Contribution claimed.** (i) A coupled explanation: Shapley values between inputs, and integrated gradients with relevance inside each input, to separate where an economy stands from what moved in the last year. It adds up to the forecast and is closer to the exact nested Shapley values than integrated gradients or relevance alone. (ii) A map of relations between unemployment and six labour inputs, by horizon and group of economies, that two different forecasters and three methods give with the same sign. (iii) A contrast with dated reports read by language models that see neither data nor forecast. Differences between economies in the last-year part of the explanation go with what their reports state, also without total unemployment. (iv) Two linked local biplots that show economies, inputs, forecast and reports together.

**What is known.** Merging several explanations of one model [1, 2] and marking where they agree [3]; Shapley values of groups [4]; integrated gradients [5] and relevance for attention layers [6]; language models that write explanations, which can contradict the attributions they receive [7]; local biplots for unemployment in one economy [8]; attributions of a forecast resolved by horizon [10]. No work was found that sets the direction of each attribution against dated reports read without the data, nor a panel of economies explained in this way. The search was ten queries.

**Who uses it.** An analyst who has to say why the forecast of a country moves or why two countries differ, with reasons that add up to the number and with the sentence of a report beside each one that has it.

## Problem tree

**Central problem.** Low traceability of multi-quarter unemployment forecasts to the labour inputs that move them in each of 28 economies. It is measured by the error of the explanation against an exact reference (8), by the relations that keep their sign across forecasters and methods (9), and by its agreement with reports (10).

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | Forecasters that use the labour inputs join them, and each method divides the forecast in its own way. | What single inputs leave unexplained is 0.33 to 0.46 of the movement in the trees and 0.33 to 0.41 in the transformer. Two methods name the same first input in 0.58 to 0.90 of the cases |
| DC2 | One number for each input mixes where the economy stands with what moved lately. | In total unemployment, four quarters ahead, the level lowers the forecast by 0.30 points for each standard deviation and the last-year change raises it by 0.10 |
| DC3 | Explanations of forecasts are not set against what was published about each economy. | None found in the search; without the separation of DC2 the contrast fails beyond total unemployment, 0.09 [-0.15, 0.27] |

| Id | Effect | From |
|---|---|---|
| EF1 | The reasons given for a forecast change with the method chosen. | DC1 |
| EF2 | Opposite movements inside one input cancel, and its relation with unemployment stays hidden. | DC2 |
| EF3 | An analyst cannot tell a documented reason from one that only the forecaster gives. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Coupled explanation | DC1 | Explains an acceptable forecaster that uses the six inputs with Shapley values between them and integrated gradients and relevance inside them, and checks the result against an exact reference | H1, H2 |
| P2 Relations with the inputs | DC2 | Separates level, last-year changes and older changes of each input and reads their relation with the forecast by horizon and group | H3 |
| P3 Contrast with reports | DC3 | Sets the last-year part of each input against the direction stated in dated reports and shows both in linked local biplots | H4, H5 |

- **H1. Acceptable forecaster.** The mean of the trees and the transformer with the six inputs has a lower error over the four-quarter path than SARIMA.
- **H2. The coupling explains better.** The coupled parts are closer to the exact nested Shapley values than integrated gradients alone and than relevance alone.
- **H3. Relations that do not depend on the method.** Four quarters ahead the level of each input keeps one sign of relation with the forecast in both forecasters and in every method.
- **H4. Reports go with the explanation.** Between economies of one date, differences in the last-year parts go with the differences that their reports state, more than with reports exchanged between economies.
- **H5. Separating the last year helps the contrast.** Without total unemployment, the last-year parts agree with the reports more than the whole parts do.

## 1. The forecaster and its coupled explanation

Let $u_{i,t}$ be the unemployment rate of economy $i$ in quarter $t$. The target is its change over the next four quarters, $y_{i,t,h}=u_{i,t+h}-u_{i,t}$ with $h\in\{1,2,3,4\}$. The input $\mathbf{X}$ holds eight quarters of $J=6$ groups of series: total, youth, by education, participation, employment and long-term unemployment. The context $\mathbf{c}$ holds region, quarter, survey breaks and the usual size of the changes of the economy; the transformer also knows which economy it is. The forecaster is the mean of boosted trees and a transformer with exogenous inputs [9], trained on targets dated before the year of the origin,

$$
f_h(\mathbf{X},\mathbf{c})=\frac{1}{2}\big[f^{\mathrm{tree}}_h(\mathbf{X},\mathbf{c})+f^{\mathrm{att}}_h(\mathbf{X},\mathbf{c})\big].
\tag{1}
$$

**Between inputs: Shapley values.** With $v(S)$ the mean forecast when the groups in $S$ are those of the case and the others come from $R=16$ past origins of the same quarter,

$$
\phi_{j}=\sum_{S\subseteq\{1,\dots,J\}\setminus\{j\}}\frac{|S|!\,(J-|S|-1)!}{J!}\big[v(S\cup\{j\})-v(S)\big],\qquad f=b+\sum_{j=1}^{J}\phi_j,\quad b=v(\varnothing).
\tag{2}
$$

The 64 sets are enumerated, so the values are exact for these past origins and this way of replacing an input. Another choice of either gives other values, and replacing an input without conditioning on the rest describes the forecaster, not the data [11, 12].

**Inside an input: three pieces.** The window of each input is its last value plus the changes to it. The pieces are $m\in\{\text{level},\text{last year},\text{older}\}$: the last value, the changes over the last four quarters and the earlier ones. For a differentiable forecaster the path attribution, or integrated gradients, of a cell $x_k$ is

$$
\alpha_{k}=\frac{1}{R}\sum_{r=1}^{R}(x_k-x_{r,k})\int_0^1\frac{\partial f}{\partial x_k}\big(\mathbf{X}_r+s(\mathbf{X}-\mathbf{X}_r),\mathbf{c}\big)\,ds .
\tag{3}
$$

For trees, whose gradient is zero, the integral is a sum of finite steps in which one piece moves at a time. Relevance is read in the transformer only. It is the gradient times the input with the attention weights and the scale of the normalisations held fixed [6], less its mean over the past origins,

$$
\rho_{k}=x_k\,\frac{\partial\bar f}{\partial x_k}(\mathbf{X})-\frac{1}{R}\sum_{r=1}^{R}x_{r,k}\,\frac{\partial\bar f}{\partial x_k}(\mathbf{X}_r).
\tag{4}
$$

**The coupling.** Let $a_{jm}$ be the sum of (3) or of (4) over the cells of piece $m$ of input $j$. It gives the shape, and the Shapley value gives the total:

$$
\phi_{jm}(a)=a_{jm}+\Big(\phi_j-\sum_{l}a_{jl}\Big)\frac{|a_{jm}|}{\sum_{l}|a_{jl}|}.
\tag{5}
$$

The trees use the path. The transformer uses the mean of both shapes, $\tfrac12[\phi_{jm}(\alpha)+\phi_{jm}(\rho)]$. The coupled part $\phi_{jm}$ is the mean of the two forecasters, and

$$
f=b+\sum_{j=1}^{J}\sum_{m}\phi_{jm}.
\tag{6}
$$

**The exact reference.** Three pieces are few enough to compute nested Shapley values, or Owen values, in full. With $W=\{\text{level},\text{last year},\text{older}\}$ and $v_j(S,T)$ the mean forecast when the groups in $S$ and the pieces $T$ of input $j$ are those of the case,

$$
\phi^{*}_{jm}=\sum_{S\not\ni j}\frac{|S|!\,(5-|S|)!}{6!}\sum_{T\subseteq W\setminus\{m\}}\frac{|T|!\,(2-|T|)!}{3!}\big[v_j(S,T\cup\{m\})-v_j(S,T)\big],\qquad \sum_m\phi^{*}_{jm}=\phi_j.
\tag{7}
$$

It needs 1,536 mixed windows for each case and past origin with three pieces, and the number doubles with each further piece. The reference decides whether the coupling can be trusted here, where it can be checked. The error of a reading $\hat\phi$ is

$$
E(\hat\phi)=\overline{|\hat\phi_{jm}-\phi^{*}_{jm}|}\Big/\overline{|\phi^{*}_{jm}|}.
\tag{8}
$$

## 2. Relations with the inputs

Let $z_{jm}$ be the level of input $j$, or its change over the last four quarters, in standard deviations of the panel. The relation is the slope of the matching piece on it,

$$
\beta_{jm,h}=\operatorname{Cov}(\phi_{jm,h},z_{jm})/\operatorname{Var}(z_{jm}),
\tag{9}
$$

in points of forecast for each standard deviation. It is firm when five readings give its sign and its interval, with economies and years resampled, leaves zero out. The readings are the exact and the coupled pieces of the trees, and the exact pieces of the transformer with its two couplings. For education $z$ is the unemployment rate of people with low education. The relations belong to the forecaster. The same slopes are computed on the observed changes to see where the panel shows them too. They are not causes.

## 3. Contrast with the reports

Passages are retrieved from public reports of the economy and year. A language model reads them without data or forecast, and says for each input whether it rose, fell or was stable, with a verbatim quote, or that the reports do not state it. For 2022 to 2024 two models of different providers read the same passages, and only what both state is kept. Reports speak of the year that ended, so their direction is set against the last-year piece. The report point of a case is

$$
r_{i,j}=\operatorname{mean}\big\{\phi_{i',j,\text{last year}}:\ t'<t,\ \text{input } j \text{ moved in case } (i',t') \text{ as the reports of } i \text{ state}\big\},
\tag{10}
$$

and zero when they do not state it. No data of the case enter it. Agreement is the correlation of $\sum_j\phi_{i,j,\text{last year}}$ and $\sum_j r_{i,j}$ after removing the mean of each year, so only differences between economies count. It is compared with that of reports exchanged between economies of the year.

**Two economies.** At one origin the difference of two forecasts is

$$
f_a-f_{a'}=(b_a-b_{a'})+\sum_{j}\sum_{m}\big(\phi_{a,jm}-\phi_{a',jm}\big).
\tag{11}
$$

The base differs because region, quarter, breaks, scale and economy enter the context, and it is shown as its own bar.

**Two linked local biplots.** For the economies of one origin, one plane shows what moved in the last year and another where each economy stands. For the piece $m$ of a plane,

$$
p_i=\sum_{j}\phi_{i,jm},\qquad q_i=\mathbf{d}_m^{\top}\big(\boldsymbol\phi_{i,m}-\bar{\boldsymbol\phi}_{m}\big),
\tag{12}
$$

where $\mathbf{d}_m$ is the direction that keeps most of what $p$ leaves unexplained. The horizontals are parts of the forecast and are read without error. In the first plane the report point (10) is a second point of the same economy, joined to it by a line. The axes are the inputs. The contrast (11) stands beside them, with a mark on the inputs whose movement the reports of both economies state. The figure is `fig_coupled_biplots.pdf`.

## 4. Evidence so far

Exploratory: outcomes and reports had been used before. The rule for H2 to H4 was fixed before computing. H5, the check with dates and the slopes of the outcomes were added after seeing those results. Brackets are 95% intervals; "both" resamples economies and years together. Explanations use the 480 third-quarter origins of 2008 to 2025 and four quarters ahead unless stated; the contrast uses the 245 of them with reports, 179 of 2008 to 2015 and 66 of 2022 to 2024.

| Mean absolute error | One quarter | Two | Three | Four | Path |
|---|---|---|---|---|---|
| Forecaster (1), 2012-2021 | 0.472 | 0.646 | 0.795 | 0.912 | 0.706 |
| SARIMA | 0.534 | 0.741 | 0.882 | 1.002 | 0.790 |
| No change | 0.668 | 0.883 | 0.959 | 0.981 | 0.873 |
| Forecaster (1), 2022-2025 | 0.317 | 0.401 | 0.454 | 0.499 | 0.418 |
| SARIMA | 0.348 | 0.437 | 0.497 | 0.557 | 0.460 |
| No change | 0.454 | 0.562 | 0.566 | 0.526 | 0.527 |

| Hypothesis | Observed | Reading |
|---|---|---|
| H1 | Path error minus SARIMA -0.084 [-0.149, -0.024] in 2012-2021 and -0.042 [-0.082, -0.003] in 2022-2025, over economies | **Holds** over economies. At four quarters alone the gain is not established |
| H2 | Error (8), mean of the four horizons. Transformer: coupled 0.37, path 0.43, relevance 0.62; coupled minus path -0.063, both [-0.137, -0.015]; minus relevance -0.253, both [-0.319, -0.194]. Trees: coupled 0.18, path 0.23, difference -0.051, both [-0.063, -0.040] | **Holds** |
| H3 | Level: one sign in every reading and firm in five of the six inputs; in employment the trees give no relation. Over all horizons 21 of 24 are firm. By group of economies 23 of 24 slopes are negative | **Holds in five of six inputs** |
| H4 | Correlation 0.33, both [0.15, 0.50]; without total unemployment 0.26, both [0.02, 0.45]; exchanged reports p 0.0005 in each | **Holds**, exploratory. With the 66 recent cases alone the intervals include zero |
| H5 | Without total: last-year parts 0.26, whole parts 0.09; difference 0.175 [0.053, 0.317], both [-0.016, 0.381] | **Holds over economies**, not with years resampled |

**The relations.** Slopes (9) of the forecast on the level grow with the horizon.

| Input | Level, one quarter | Level, four quarters | Last-year change, four quarters |
|---|---|---|---|
| Total | -0.06 [-0.09, -0.04] | -0.30 [-0.43, -0.23] | +0.10 [0.04, 0.15] |
| Low education | -0.03 [-0.04, -0.02] | -0.13 [-0.16, -0.10] | +0.07 [0.03, 0.12] |
| Participation | -0.02 [-0.03, -0.02] | -0.05 [-0.07, -0.03] | -0.01 [-0.04, 0.01] |
| Youth | -0.01 [-0.02, -0.01] | -0.04 [-0.06, -0.03] | +0.03 [0.01, 0.04], not in every reading |
| Long-term | -0.01 [-0.01, -0.00], not in every reading | -0.04 [-0.06, -0.03] | -0.01 [-0.03, 0.00] |
| Employment | -0.01 [-0.02, -0.01] | -0.02 [-0.04, -0.02], not in every reading | -0.03 [-0.08, -0.01], not in every reading |

Intervals resample both. Read in words: where unemployment, and above all that of people with low education, is high, the forecaster expects it to fall over the year; where it rose during the last year, it expects part of the rise to go on. In the observed changes the same signs appear four quarters ahead for the level of total, -0.35 [-0.70, -0.08], low education, -0.33 [-0.54, -0.13], youth, -0.31 [-0.63, 0.01], and long-term unemployment, -0.24 [-0.48, 0.01]. For participation and employment the observed slope has the other sign, +0.15 and +0.25, when each input is taken alone, so those two relations of the forecaster are not backed by the panel. At one quarter the observed level slopes also have the other sign; third-quarter origins mix them with the season.

**An example with its documents.** Origin 2024Q3, Norway minus Greece: 1.04 points. The base takes 0.35 away. Total unemployment gives 1.00: 0.33 by level, 0.49 by the last year and 0.18 by older changes. The reports go with the last-year part. For Greece, "The unemployment rate fell to 9.5% in August" (European Commission, autumn 2024, published after the origin); for Norway, "Unemployment has ticked up slightly over the past year" (central bank, March 2024). Low education gives 0.50 more and no report states it: it is a reason of the forecaster without a document.

**What the reports back, and what they do not.** They back the direction in which an input moved, not its effect on the forecast. Of the inputs, they state employment in 196 of the 245 cases, total unemployment in 185, participation in 108, youth in 31, long-term in 30 and education in 2.

**Dates.** Two in five statements come from reports of October to December, after the origin. The forecast never sees them. With reports dated up to September only, 331 statements, the correlation is 0.17 [0.06, 0.27], both [-0.02, 0.36], p 0.01, and without total 0.14 [0.02, 0.23], both [-0.08, 0.34], p 0.04.

## 5. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | Declared test: origin 2025Q3 with its reports, dated up to September, rule and code frozen before reading | H4, H5 | Paid readings of 28 economies by two models; needs the consent of the author |
| X2 | The coupling by quarter, on a forecaster built with known parts by quarter | H2 | Local, about an hour |
| X3 | The relations on the origins of every quarter, with the season removed | H3 | Local, hours |
| X4 | Reading task: analysts say why two economies differ, with the planes (12), the contrast (11) and the quotes, and with Shapley values alone | Use | Needs people |

## 6. Scope

Voting between methods was tried and is not used: parts on whose sign five readings agree are not right more often than others of the same size on a target with known parts, -0.014, both [-0.080, 0.052]. Relevance does not add detectably to Shapley values with the path, -0.016, both [-0.076, 0.026]; it stays as a second reading of the transformer. Part of the gain of the coupling is due to its exact totals by input. The six inputs lower the path error against the same two models on total unemployment alone by 0.004 and 0.009, not established; their place here is to explain. Earlier checks found that profiles of an economy repeat as much in untrained responses, as was found for text classifiers [13], so no claim rests on repetition. The documented origin of the change in activity (trade, finance, energy) does not go with the reasons, p 0.14. Data are the latest vintage. A reader model may remember an economy or a year. The analogies with prototypes (Equations 1 to 42 of revision r09) stand as published there and stay as a shortened section of the paper.

## References

[1] When Can You Trust Your Explanations? A Robustness Analysis on Feature Importances, xAI 2024, 2406.14349. [2] Aggregating explanation methods for stable and robust explainability, 2019, 1903.00519. [3] Quantifying overall agreement between explanation methods to address the disagreement problem, Evolutionary Intelligence, 2026, 10.1007/s12065-026-01145-y. [4] groupShapley: Efficient prediction explanation with Shapley values for feature groups, 2021, 2106.12228. [5] Sundararajan et al., Axiomatic Attribution for Deep Networks, ICML 2017, 1703.01365. [6] AttnLRP: Attention-Aware Layer-wise Relevance Propagation for Transformers, 2024, 2402.05602. [7] Accurate Ensembles, Fragile Narratives, 2026, 2608.08126. [8] An Explainable Framework Integrating Local Biplots and Gaussian Processes for Unemployment Rate Prediction in Colombia, Computation, 2025, 10.3390/computation13050116. [9] TimeXer: Empowering Transformers for Time Series Forecasting with Exogenous Variables, 2024, 2402.19072. [10] Explaining Time Series Forecasting with Horizon-Resolved Attribution, 2026, 2609.12639. [11] Explaining individual predictions when features are dependent: More accurate approximations to Shapley values, 2019, 1903.10464. [12] True to the Model or True to the Data?, 2020, 2006.16234. [13] On the Lack of Robust Interpretability of Neural Text Classifiers, 2021, 2106.04631.
