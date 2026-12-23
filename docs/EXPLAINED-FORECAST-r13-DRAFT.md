# An explained forecast of unemployment for 28 economies

Draft of revision r13, 2026-12-23. The centre is a forecast that arrives with its reasons: exact parts by labour input that separate where an economy stands from what moved in the last year, relations that three explanation principles give with the same sign, and beside each reason the sentence of a public report that documents it, or the note that none does. Not published.

## Question

Why does the forecast of unemployment of an economy rise or fall, which labour inputs move it, and which of those movements did a public report describe?

The forecaster has to be acceptable, not a record. Total unemployment alone forecasts about as well as the six inputs together, so the six inputs are here to explain: they say which side of the labour market the forecast leans on. The work goes into its reasons. Each reason has three things to show: a size that adds up to the forecast, a sign that does not depend on the method that read it, and a document.

**Contribution claimed.** (i) An explained forecast for 28 economies, four horizons and six labour inputs. Its parts add up to the forecast and are exact Shapley values, nested by input and by moment: level, changes of the last year, older changes. (ii) A map of relations between the forecast and the inputs, read with three principles (Shapley values, integrated gradients, layer-wise relevance) in two families of forecasters. The level lowers the forecast with one sign in every reading for five of six inputs, and in total unemployment the last-year change acts against it. (iii) A documentary record of the reasons: what dated reports state about the movement behind each last-year part, with quote, document and date. Reports document the recent movement of the inputs behind each part. They do not validate the size or sign of the part. (iv) Two linked local biplots and a contrast of two economies that show parts, forecast and documents together.

**What is known.** Shapley values of groups [4] and of segments of time and variables [14, 15, 16], also by horizon [10, 17], and exact ones inside a transformer [18]; Shapley values passed through a series of models [19]; integrated gradients [5]; relevance for transformers with attention and normalisation held fixed [20] and its later refinement [6]; the merging of several explanations [1, 2] and where they agree [3]; language models that write explanations, which can contradict the attributions they receive [7]; local biplots for unemployment in one economy [8]. That high unemployment falls by a stable share of its level each year is known for the United States [21]. No work was found that gives each reason of an unemployment forecast its document, nor a panel of economies explained in this way. The search was short, ten queries and the works named by a review.

**Who uses it.** An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives.

## Problem tree

**Central problem.** Low traceability of multi-quarter unemployment forecasts to the labour inputs that move them in each of 28 economies. It is measured by the relations that keep their sign across forecasters and principles (8) and by the share of the reasons that a report documents (9).

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | Forecasters that use the labour inputs join them, and each method divides the forecast in its own way. | What single inputs leave unexplained is 0.33 to 0.46 of the movement in the trees and 0.33 to 0.41 in the transformer. Among the five inputs other than the total, two methods name the same first input in 0.58 to 0.90 of the cases |
| DC2 | One number for each input mixes where the economy stands with what moved lately. | Level and last-year part have opposite signs in 0.42 to 0.55 of the cases, by input, and 0.26 to 0.35 of the size of the parts cancels inside the input |
| DC3 | The reasons of a forecast are given without the documents published about each economy. | None found in the search. Of 1,470 last-year reasons examined here, reports are silent on 871 |

| Id | Effect | From |
|---|---|---|
| EF1 | The reasons given for a forecast change with the method chosen. | DC1 |
| EF2 | Opposite movements inside one input cancel, and its relation with the forecast stays hidden. | DC2 |
| EF3 | An analyst cannot tell a documented reason from one that only the forecaster gives. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Exact parts read by three principles | DC1 | Explains an acceptable forecaster with exact Shapley values between and inside the six inputs, and reads the sign of each relation again with integrated gradients and relevance | H1, H2 |
| P2 Level and movement | DC2 | Separates level, last-year changes and older changes of each input and reads their relation with the forecast by horizon and group | H3 |
| P3 Documented reasons | DC3 | Gives each last-year part the quote, document and date of the report that states the movement behind it, or the note that none does, and shows it in linked local biplots | H4, H5 |

- **H1. Acceptable forecaster (precondition).** The mean of the trees and the transformer with the six inputs has a lower error over the four-quarter path than SARIMA.
- **H2. Three principles, one sign.** Four quarters ahead, exact Shapley values, integrated gradients and relevance give the level of each input the same sign of relation with the forecast, in both forecasters.
- **H3. Level and movement act in opposite directions.** In total unemployment and in that of people with low education, a high level lowers the forecast and a rise during the last year raises it.
- **H4. Reports describe the economy of the forecast.** The inputs that weigh in a forecast moved as the reports of that economy state, more than as the reports of other economies of the year state.
- **H5. The last-year reasons can be documented.** Reports of the economy document a larger share of the weight of its last-year parts than reports of other economies do, also with documents dated before the forecast.

## 1. The forecaster and its exact parts

Let $u_{i,t}$ be the unemployment rate of economy $i$ in quarter $t$. The target is its change over the next four quarters, $y_{i,t,h}=u_{i,t+h}-u_{i,t}$ with $h\in\{1,2,3,4\}$. The input $\mathbf{X}$ holds eight quarters of $J=6$ groups of series: total, youth, by education, participation, employment and long-term unemployment. The context $\mathbf{c}$ holds region, quarter, survey breaks and the usual size of the changes of the economy; the transformer also knows which economy it is. The forecaster is the mean of boosted trees and a transformer with exogenous inputs [9], trained on targets dated before the year of the origin,

$$
f_h(\mathbf{X},\mathbf{c})=\frac{1}{2}\big[f^{\mathrm{tree}}_h(\mathbf{X},\mathbf{c})+f^{\mathrm{att}}_h(\mathbf{X},\mathbf{c})\big].
\tag{1}
$$

**Pieces of an input.** The window of a series is its last value and its seven quarterly changes, $x_t=x_8-\sum_{s=t}^{7}\delta_s$ with $\delta_s=x_{s+1}-x_s$. The pieces are $W=\{\text{level},\text{last year},\text{older}\}$: the last value, the last four changes $\delta_4,\dots,\delta_7$, and the three before them. A missing quarter takes the next observed value and its absence goes with the change that follows it.

**Exact values.** Let $v_j(S,T)$ be the mean forecast when the inputs in $S$ and the pieces $T$ of input $j$ are those of the case and the rest come from $R=16$ past origins of the same quarter. The part of piece $m$ of input $j$ is the nested Shapley value, or Owen value,

$$
\phi_{jm}=\sum_{S\not\ni j}\frac{|S|!\,(5-|S|)!}{6!}\sum_{T\subseteq W\setminus\{m\}}\frac{|T|!\,(2-|T|)!}{3!}\big[v_j(S,T\cup\{m\})-v_j(S,T)\big].
\tag{2}
$$

Its sum over the pieces is the Shapley value $\phi_j$ of the input, and with $b$ the mean forecast of the past origins,

$$
f=b+\sum_{j=1}^{6}\phi_j=b+\sum_{j=1}^{6}\sum_{m\in W}\phi_{jm}.
\tag{3}
$$

All 32 sets of other inputs and 8 sets of pieces are computed, so nothing is sampled: 1,536 mixed windows for each case and past origin, about two seconds for each case on one processor core. The values are exact for these past origins and this way of replacing an input. Another choice of either gives other values, and replacing an input without conditioning on the rest describes the forecaster, not the data [11, 12].

**Two other principles.** A Shapley value replaces inputs. The next two readings follow the response of the forecaster instead, and do not receive the totals of (2). Integrated gradients follow the path from each past origin $r$ to the case. For a differentiable forecaster and the change $s$ of a series,

$$
\alpha_{s}=-\frac{1}{R}\sum_{r=1}^{R}(\delta_s-\delta_{r,s})\int_0^1\sum_{t\le s}\frac{\partial f}{\partial x_t}\big(\mathbf{X}_r+a(\mathbf{X}-\mathbf{X}_r),\mathbf{c}\big)\,da ,
\tag{4}
$$

and the level takes the sum of all the gradients times the difference of last values. For trees, whose gradient is zero, the integral is a sum of finite steps in which one change moves at a time. Relevance is read in the transformer only. It is the gradient times the input with the attention weights and the scale of the normalisations held fixed, $\bar f$ [20], less its mean over the past origins,

$$
\rho_{s}=-\delta_s\sum_{t\le s}\frac{\partial\bar f}{\partial x_t}(\mathbf{X})+\frac{1}{R}\sum_{r=1}^{R}\delta_{r,s}\sum_{t\le s}\frac{\partial\bar f}{\partial x_t}(\mathbf{X}_r).
\tag{5}
$$

The parts shown to the reader are always (2). The path (4) and the relevance (5) test the sign of the relations below. A third use joins them: the Shapley total of an input shared by the shape $a$ that (4) or (5) gives,

$$
\phi_{jm}(a)=a_{jm}+\Big(\phi_j-\sum_{l}a_{jl}\Big)\frac{|a_{jm}|}{\sum_{l}|a_{jl}|},\qquad \textstyle\sum_l|a_{jl}|>0.
\tag{6}
$$

It is one more reading, not a replacement of (2); Section 4 says how near it comes.

## 2. Relations with the inputs

Let $z_{jm}$ be the level of input $j$, or its change over the last four quarters, in standard deviations of the panel. For education it is the unemployment rate of people with low education. The relation is the slope of the matching part on it,

$$
\beta_{jm,h}=\operatorname{Cov}(\phi_{jm,h},z_{jm})/\operatorname{Var}(z_{jm}),
\tag{7}
$$

in points of forecast for each standard deviation. Seven readings give it: exact (2), joined (6) and raw path (4) in the trees, and the same three with raw relevance (5) in the transformer. With $\mathcal{R}$ those readings and $I$ the interval of the slope of (2) in the mean forecaster, economies and years resampled, the relation is firm when

$$
\operatorname{sign}\beta^{(r)}_{jm,h}\ \text{is the same for every } r\in\mathcal{R}\quad\text{and}\quad 0\notin I(\beta_{jm,h}).
\tag{8}
$$

The relations belong to the forecaster. The same slopes are computed on the observed changes to see where the panel shows them too. They are not causes.

## 3. Documented reasons

Passages are retrieved from public reports of the economy and year. A language model reads them without data or forecast, and says for each input whether it rose, fell or was stable, with a verbatim quote, or that the reports do not state it. For 2022 to 2024 two models of different providers read the same passages, and only what both state is kept; for 2008 to 2015 there is one reader. Reports speak of the year that ended, so their statement goes beside the last-year part.

Let $g_{ij}$ be the movement of input $j$ over the last four quarters in the data (rise, fall or stable) and $s_{ij}$ what the reports of economy $i$ state. A reason is **documented** when $s_{ij}=g_{ij}$, **stated otherwise** when the reports state another movement, and **not stated** when they are silent. The documented share of the last-year weight is

$$
D_i=\sum_{j}w_{ij}\,\mathbb{1}[s_{ij}=g_{ij}],\qquad w_{ij}=\frac{|\phi_{i,j,\text{last year}}|}{\sum_{l}|\phi_{i,l,\text{last year}}|}.
\tag{9}
$$

It is compared with the mean of the same share when the statements $s$ come from the other economies of the year. A document supports that the input moved as the part says. That the movement raises or lowers the forecast is the word of the forecaster alone. "Stated otherwise" is mostly a difference of period or of what counts as stable, and it is shown as such, not as an error of either side.

**Two economies.** At one origin the difference of two forecasts is

$$
f_a-f_{a'}=(b_a-b_{a'})+\sum_{j}\sum_{m}\big(\phi_{a,jm}-\phi_{a',jm}\big).
\tag{10}
$$

The base differs because region, quarter, breaks, scale and economy enter the context, and it is shown as its own bar.

**Two linked local biplots.** For the economies of one origin, one plane shows what moved in the last year and another where each economy stands. For the piece $m$ of a plane,

$$
p_i=\sum_{j}\phi_{i,jm},\qquad q_i=\mathbf{d}_m^{\top}\big(\boldsymbol\phi_{i,m}-\bar{\boldsymbol\phi}_{m}\big),
\tag{11}
$$

where $\mathbf{d}_m$ is the direction that keeps most of what $p$ leaves unexplained. The horizontals are parts of the forecast and are read without error. The axes are the inputs. In the first plane the economies with a documented reason are filled. The contrast (10) stands beside the planes with the status of each last-year part in both economies. The figure is `fig_documented_biplots.pdf`.

## 4. Evidence so far

Outcomes and reports had been used before, so everything here is exploratory except the declared test of H4. Rules were fixed before computing each result (task log, L59 and L60). Brackets are 95% intervals with economies and years resampled unless stated. Explanations use the 480 third-quarter origins of 2008 to 2025 and four quarters ahead unless stated; the documents cover 245 of them, 179 of 2008 to 2015 and 66 of 2022 to 2024.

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
| H1 | Path error minus SARIMA -0.084 [-0.149, -0.024] in 2012-2021 and -0.042 [-0.082, -0.003] in 2022-2025, resampling economies. With years resampled too, each origin with the same weight, -0.076 [-0.186, 0.013] and -0.042 [-0.147, 0.041] | **Holds** over economies, not with years resampled. At four quarters alone the gain is not established |
| H2 | Level: the seven readings give one sign in five of six inputs, raw path and raw relevance included. In employment the trees give +0.004 and the transformer -0.05. Over the four horizons 21 of 24 relations are firm | **Holds in five of six inputs** |
| H3 | Total: level -0.30 [-0.43, -0.23], last-year change +0.18 [0.14, 0.23], both firm. Low education: -0.13 [-0.16, -0.10], firm, and +0.08 [0.04, 0.13], which three of the readings of the transformer do not give | **Holds in the total**, not established in low education |
| H4 | Declared test, 66 cases of 2022 to 2024, whole weights of the forecaster in use then: 0.101 [0.051, 0.154] and 0.088 [0.034, 0.146] more weight confirmed by own reports than by those of others, one value for each reader | **Holds**, declared before reading. Without the total the intervals include zero |
| H5 | Documented share (9) 0.30, against 0.21 with reports of others: difference 0.092 [0.048, 0.144]; without the total 0.048 [0.012, 0.091]. With documents dated up to September, 0.16 and a difference of 0.042 [0.008, 0.080]; without the total 0.026 [-0.003, 0.058] | **Holds** |

**The relations.** Slopes (7) of the exact parts.

| Input | Level, one quarter | Level, four quarters | Last-year change, four quarters |
|---|---|---|---|
| Total | -0.06 [-0.09, -0.04] | -0.30 [-0.43, -0.23] | +0.18 [0.14, 0.23] |
| Low education | -0.03 [-0.04, -0.02] | -0.13 [-0.16, -0.10] | +0.08 [0.04, 0.13], not firm |
| Participation | -0.02 [-0.03, -0.02] | -0.05 [-0.07, -0.03] | -0.01 [-0.02, -0.00], not firm |
| Youth | -0.01 [-0.02, -0.01] | -0.04 [-0.06, -0.03] | +0.02 [0.01, 0.04], not firm |
| Long-term | -0.01 [-0.01, -0.00], not firm | -0.04 [-0.06, -0.03] | -0.06 [-0.09, -0.03] |
| Employment | -0.01 [-0.02, -0.01] | -0.02 [-0.04, -0.01], not firm | -0.05 [-0.10, -0.03] |

In words: where unemployment is high the forecaster expects it to fall over the year, in line with what is known of recoveries [21]; where it rose during the last year it expects part of the rise to go on; and where employment grew it expects lower unemployment, at every horizon and in every reading. The last-year relation of the total comes mostly from the transformer, 0.35 against 0.01 in the trees. In the observed changes, four quarters ahead, the level has the same sign in the total, -0.35 [-0.70, -0.08], low education, -0.33 [-0.54, -0.13], youth, -0.31 [-0.63, 0.01], and long-term unemployment, -0.24 [-0.48, 0.01], and the opposite one in participation, +0.15 [-0.07, 0.40], and employment, +0.25 [0.00, 0.50], each input taken alone. At one quarter the observed level has the opposite sign of the forecaster in the total, youth, low education and long-term unemployment, and the same in participation and employment, -0.24 and -0.23; third-quarter origins mix it with the season. No observed slope on a last-year change leaves zero out.

**The documents.** Of the 1,470 last-year reasons of the 245 cases, 336 are documented, 263 are stated otherwise and 871 are not stated; 187 cases have at least one documented reason. Reports state total unemployment in 0.86 of the cases and employment in 0.84, participation in 0.47, youth in 0.14, long-term in 0.13 and education in 0.01. So the reason with the second largest weight, education with 0.20, almost never has a document. Reports do not state an input more often when its part is large, 0.01 [-0.28, 0.26]. With documents dated up to September, 185 reasons are documented in 117 cases.

**What the documents do not show.** Weights made from the size of the last-year change alone, with no forecaster, give the same advantage of own reports: 0.085 [0.044, 0.133] against 0.092 in H5, and 0.087 and 0.080 against 0.101 and 0.088 in H4. The agreement belongs to the inputs, not to the way the forecaster uses them. That is why reports are a document of each reason and not a test of the explanation.

**An example with its documents.** Origin 2024Q3, Norway minus Italy, the widest gap between economies with two or more reasons documented before the forecast: 0.38 points. The base takes 0.08 away. The last-year change of total unemployment gives 0.30. For Norway, "Unemployment has ticked up slightly over the past year." (central bank, March 2024); for Italy, "In spite of an increase in participation, the unemployment rate fell in 2023" (European Commission, spring 2024). The last-year change of employment gives 0.14, documented for Italy, "Total employment rose in 2023 by 1.8%", and not for Norway. Low education gives 0.23 by level and last year, and no report states it: it is a reason of the forecaster without a document. At this origin 10 of 28 economies have a reason documented before the forecast.

**How to approximate the parts when they cannot be enumerated.** With eight moments for each input the exact values need 786,432 evaluations for each case. On 54 cases, with the error over the mean size of the exact values, sampling the nested Shapley values is better than joining principles by (6) at the same number of evaluations: 0.15 against 0.44 in the trees and 0.44 against 0.50 in the transformer, and also with small budgets. With three pieces and the same totals, (6) is nearer to (2) than an equal correction, by 0.064 [0.050, 0.082] in the trees and 0.024 [0.013, 0.037] in the transformer. There the path alone gives 0.30 and its mean with relevance 0.35, so relevance does not improve the size of the parts. For these reasons (6) is a reading and not the explanation.

## 5. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | Documents dated before the forecast for several new origins, with a second reader for 2008 to 2015, rule and code frozen before reading, weights without a forecaster beside them | H5 | Paid readings by two models; needs the consent of the author |
| X2 | The parts and relations with other past origins and another way to replace an input | H2, H3 | Local, hours |
| X3 | The relations on the origins of every quarter, with the season removed | H2, H3 | Local, hours |
| X4 | Reading task: analysts say why two economies differ and which reasons are documented, with the planes (11), the contrast (10) and the quotes, and with Shapley values alone | Use | Needs people |

## 6. Scope

The parts explain the forecaster, not the economy. On a target with known parts, the exact values of trained trees miss them by 0.86 of their size and those of a transformer by 1.17: a forecaster trained on this panel recovers little of what made the target, and no explanation can repair that. Voting between methods was tried and is not used: parts on whose sign five readings agree are not right more often than others of the same size, -0.014 [-0.080, 0.052]. The six inputs lower the path error against the same two models on total unemployment alone by 0.004 and 0.009, not established. Earlier checks found that profiles of an economy repeat as much in untrained responses, as was found for text classifiers [13], so no claim rests on repetition. The documented origin of the change in activity (trade, finance, energy) does not go with the reasons, p 0.14. Data are the latest vintage. A reader model may remember an economy or a year. The analogies with prototypes (Equations 1 to 42 of revision r09) stand as published there and stay as a shortened section of the paper.

## References

[1] When Can You Trust Your Explanations? A Robustness Analysis on Feature Importances, xAI 2024, 2406.14349. [2] Aggregating explanation methods for stable and robust explainability, 2019, 1903.00519. [3] Quantifying overall agreement between explanation methods to address the disagreement problem, Evolutionary Intelligence, 2026, 10.1007/s12065-026-01145-y. [4] groupShapley: Efficient prediction explanation with Shapley values for feature groups, 2021, 2106.12228. [5] Sundararajan et al., Axiomatic Attribution for Deep Networks, ICML 2017, 1703.01365. [6] AttnLRP: Attention-Aware Layer-wise Relevance Propagation for Transformers, 2024, 2402.05602. [7] Accurate Ensembles, Fragile Narratives, 2026, 2608.08126. [8] An Explainable Framework Integrating Local Biplots and Gaussian Processes for Unemployment Rate Prediction in Colombia, Computation, 2025, 10.3390/computation13050116. [9] TimeXer: Empowering Transformers for Time Series Forecasting with Exogenous Variables, 2024, 2402.19072. [10] Explaining Time Series Forecasting with Horizon-Resolved Attribution, 2026, 2609.12639. [11] Explaining individual predictions when features are dependent: More accurate approximations to Shapley values, 2019, 1903.10464. [12] True to the Model or True to the Data?, 2020, 2006.16234. [13] On the Lack of Robust Interpretability of Neural Text Classifiers, 2021, 2106.04631. [14] GroupSegment-SHAP: Shapley Value Explanations with Group-Segment Players for Multivariate Time Series, 2026, 2601.06114. [15] GRAIL: From Saliency to Semantics in Time-Series Explanation, 2026, 2610.29036. [16] WindowSHAP: An Efficient Framework for Explaining Time-series Classifiers based on Shapley Values, Journal of Biomedical Informatics, 2022, 2211.06507. [17] TempShap: When and How Much a Feature Matters in Time-Series Forecasting, 2026, 2610.33330. [18] Explainable time-series forecasting with sampling-free SHAP for Transformers, 2025, 2512.20514. [19] Explaining a series of models by propagating Shapley values, Nature Communications, 2021, 2105.00108. [20] XAI for Transformers: Better Explanations through Conservative Propagation, 2022, 2202.07304. [21] Why Has the US Economy Recovered So Consistently from Every Recession in the Past 70 Years?, NBER Macroeconomics Annual, 2020, 10.1086/718588.
