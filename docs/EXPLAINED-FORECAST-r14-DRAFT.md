# An explained forecast of unemployment for 28 economies

Draft of revision r14, 2026-12-23. The centre is a forecast that arrives with its reasons: exact parts by labour input that separate where an economy stands from what moved in the last year, relations with the inputs read in two forecasters one by one, and beside each reason the sentence of a public report about the same period, or the note that none has it. Not published.

## Question

Why does the forecast of unemployment of an economy rise or fall, which labour inputs move it, and which of those movements did a public report describe?

The forecaster has to be acceptable, not a record. Total unemployment alone forecasts about as well as the six inputs together, so the six inputs are here to explain: they say which side of the labour market the forecast leans on. The work goes into its reasons. Each reason has three things to show: a size that adds up to the forecast, a sign that a second forecaster of another family confirms or not, and a document about the same months.

**Contribution claimed.** (i) An explained forecast for 28 economies, four horizons and six labour inputs. Its parts add up to the forecast and are exact Shapley values, nested by input and by moment: level, changes of the last year, older changes. (ii) A map of relations between the forecast and the inputs in two families of forecasters. Both lower the forecast where unemployment is high, at every horizon and also within economies. Over six inputs and four horizons they give the level the same sign in 21 of 24 relations and never clearly opposite ones. What a movement of the last year does depends more on the forecaster, so it is given for each one. (iii) A documentary record of the reasons: one report for each economy and year, read by three language models, and for each last-year part the quote, the document, its date and the quarters that it describes. Reports document the recent movement of the inputs behind each part. They do not validate the size or sign of the part. The display joins them in two linked local biplots and a contrast of two economies.

**What is known.** The closest work to (ii) forecasts unemployment in the United States one year ahead and tests its Shapley values [22, 23]; here the inputs are split into level and movement, for 28 economies, and read in two forecasters. The closest work to (iii) writes explanations of forecasts from factors and retrieved news [24]; here nothing is written, each exact part receives a verbatim quote or a recorded silence, and the quotes of other economies are the reference. The rest is known: Shapley values of groups [4], one value for all the lags of a variable [25], and of segments of time and variables [14, 15, 16], also by horizon [10, 17], and exact ones inside a transformer [18]; Shapley values passed through a series of models [19]; the gap between two forecasts divided exactly between groups of inputs [26]; integrated gradients [5]; relevance for transformers with attention and normalisation held fixed [20] and its later refinement [6]; the merging of several explanations [1, 2] and where they agree [3]; language models that write explanations, which can contradict the attributions they receive [7]; local biplots for unemployment in one economy [8]. That high unemployment falls by a stable share of its level each year is known for the United States [21]. No work was found that gives each reason of an unemployment forecast its document, nor a panel of economies explained in this way. The search was short: ten queries and the works named by two reviews.

**Who uses it.** An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives.

## Problem tree

**Central problem.** Low traceability of multi-quarter unemployment forecasts to the labour inputs that move them in each of 28 economies. It is measured by the relations that both forecasters give clearly with one sign (8), 24 of 48, and by the share of the reasons that a report of the same period documents (9), 0.29.

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | Forecasters that use the labour inputs join them, and each method divides the forecast in its own way. | What single inputs leave unexplained is 0.33 to 0.46 of the movement in the trees and 0.33 to 0.41 in the transformer. Among the five inputs other than the total, two methods name the same first input in 0.58 to 0.90 of the cases |
| DC2 | One number for each input mixes where the economy stands with what moved lately. | Level and last-year part have opposite signs in 0.42 to 0.55 of the cases, by input, and 0.26 to 0.35 of the size of the parts cancels inside the input |
| DC3 | The reasons of a forecast are given without the documents published about each economy. | None found in the search. Of 2,880 last-year reasons examined here, 601 have a report of the same period that states the movement |

| Id | Effect | From |
|---|---|---|
| EF1 | The reasons given for a forecast change with the method chosen. | DC1 |
| EF2 | Opposite movements inside one input cancel, and its relation with the forecast stays hidden. | DC2 |
| EF3 | An analyst cannot tell a documented reason from one that only the forecaster gives. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Exact parts in two forecasters | DC1 | Explains an acceptable forecaster with exact Shapley values between and inside the six inputs, in each of its two members, and reads the sign of each relation again with integrated gradients and relevance | H1, H2 |
| P2 Level and movement | DC2 | Separates level, last-year changes and older changes of each input and reads their relation with the forecast by horizon and group | H3 |
| P3 Documented reasons | DC3 | Gives each last-year part the quote, document, date and period of the report that states the movement behind it, or the note that none does, and shows it in linked local biplots | H4, H5 |

- **H1. Acceptable forecaster (precondition).** The mean of the trees and the transformer with the six inputs has a lower error over the four-quarter path than SARIMA.
- **H2. Two forecasters, one sign.** The trees and the transformer give the level of each input the same sign of relation with the forecast, at each of the four horizons, and also within economies.
- **H3. A high level lowers the forecast and a recent rise raises it.** In total unemployment, a high level lowers the forecast and a rise during the last year raises it, in each of the two forecasters.
- **H4. Reports describe the economy of the forecast.** The inputs that weigh in a forecast moved as the reports of that economy state, more than as the reports of other economies of the year state.
- **H5. The last-year reasons can be documented.** Reports of the economy that describe the same period document a larger share of the weight of its last-year parts than reports of other economies of the year do.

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

The parts shown to the reader are always (2). The path (4) and the relevance (5) read the sign of the relations below again. Neither adds up to the forecast. The level takes in (5) the sum of all the gradients times the last value, less its mean over the past origins, and the path also carries the flags of missing quarters. A third use joins them: the Shapley total of an input shared by the shape $a$ that (4) or (5) gives,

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

in points of forecast for each standard deviation. It is computed in each forecaster $k\in\{\mathrm{tree},\mathrm{att}\}$. With $I_k$ the interval of the slope of the exact parts (2) in forecaster $k$, economies and years resampled, the relation is clear in both when

$$
\operatorname{sign}\beta^{\mathrm{tree}}_{jm,h}=\operatorname{sign}\beta^{\mathrm{att}}_{jm,h}\quad\text{and}\quad 0\notin I_{\mathrm{tree}}(\beta_{jm,h}),\ 0\notin I_{\mathrm{att}}(\beta_{jm,h}).
\tag{8}
$$

The path (4), and in the transformer the relevance (5), read the sign again inside one forecaster. The joined readings (6) contain the exact totals and are left out. The same slope within economies takes from each value the mean of its economy. The 48 relations are read without a correction for their number.

The relations belong to the forecaster. The same slopes are computed on the observed changes to see where the panel shows them too. They are not causes.

## 3. Documented reasons

Each economy and year has one public report, published after the third quarter of the origin year closed: the European Economic Forecast of autumn of the European Commission, the Preliminary Overview of ECLAC, or a national report where both are missing. They cover the 480 cases; 421 were issued by December of the origin year. Of long reports the pieces on labour and activity are kept, up to 20,000 characters. Three language models of different providers read each text once, without data or forecast. For each input they say whether it rose, fell or was stable, the first and last quarter of that movement, whether it was observed or an estimate for the year, and a verbatim quote, or that the report does not state it. A quote that is not in the text does not count. The statement kept is the direction that at least two readers give, with the median of the quarters that they found.

Let $g_{ij}$ be the movement of input $j$ over the last four quarters in the data: rise or fall beyond 0.3 points, stable otherwise. Let $s_{ij}$ be what the report of economy $i$ states and $n_{ij}$ how many of those four quarters it describes. A reason is **documented** when $s_{ij}=g_{ij}$ and $n_{ij}\ge 2$, **stated otherwise** when $n_{ij}\ge 2$ and the report states another movement, and **not stated** in the remaining cases; a statement about an earlier or later period is shown apart, as background. The documented share of the last-year weight is

$$
D_i=\sum_{j}w_{ij}\,\mathbb{1}[s_{ij}=g_{ij},\,n_{ij}\ge 2],\qquad w_{ij}=\frac{|\phi_{i,j,\text{last year}}|}{\sum_{l}|\phi_{i,l,\text{last year}}|}.
\tag{9}
$$

It is compared with the mean of the same share when the statements $s$ come from the other economies of the year. A document supports that the input moved in those quarters as the data say. That the movement raises or lowers the forecast is the word of the forecaster alone. "Stated otherwise" is shown with its quote and is not an error of either side: of 309 such reasons, 73 are opposite directions and 236 turn on what counts as stable. Reports may speak of the number of people employed or in the labour force, while the data are rates.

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

Outcomes and reports had been used before, so everything here is exploratory except the declared test of H4. Rules were fixed before computing each result (task log, L59, L60 and L70), but the sign of the level was already known when H2 was written. Brackets are 95% intervals with economies and years resampled unless stated. Explanations use the 480 third-quarter origins of 2008 to 2025 and four quarters ahead unless stated; the reports cover all of them.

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
| H1 | Path error minus SARIMA -0.084 [-0.149, -0.024] in 2012-2021 and -0.042 [-0.082, -0.003] in 2022-2025, resampling economies. With years resampled too, each origin with the same weight, -0.076 [-0.186, 0.013] and -0.042 [-0.147, 0.041] | **Holds** over economies, not with years resampled. At four quarters alone the gain is not established, against SARIMA or against no change: -0.074 [-0.199, 0.042] and -0.026 [-0.123, 0.062] against the second |
| H2 | Level: the exact parts of both forecasters have one sign in 21 of 24 relations and are clear in both in 19; none has clearly opposite signs. The three without agreement are employment at three and four quarters and long-term unemployment at one, near zero in the trees. Inside each forecaster every principle agrees, 24 of 24. Within economies, four quarters ahead, both are negative in the five inputs other than employment | **Holds in the five inputs other than employment from two quarters on**, and in four of them at every horizon |
| H3 | Total, level: negative and clear in both at every horizon. Total, last-year change: transformer +0.06, +0.15, +0.29, +0.35, clear from two quarters on; trees -0.08, -0.09, -0.07, +0.01, clear and negative up to three | **Holds in the transformer** from two quarters on. The trees share the level only |
| H4 | Declared test, 66 cases of 2022 to 2024, whole weights of the forecaster in use then: 0.101 [0.051, 0.154] and 0.088 [0.034, 0.146] more weight confirmed by own reports than by those of others, one value for each reader | **Holds**, declared before reading. Without the total the intervals include zero |
| H5 | Rule fixed before reading, 480 cases. Documented share (9) 0.29 [0.24, 0.34], against 0.20 with reports of others: difference 0.093 [0.058, 0.131]; without the total 0.032 [0.009, 0.059]. With each reader alone 0.097, 0.095 and 0.082, all with intervals above zero | **Holds**, also in 2008-2016, 0.117 [0.071, 0.163], and in 2017-2025, 0.071 [0.022, 0.128] |

**The relations.** Slopes (7) of the exact parts in each forecaster, in points for each standard deviation, four quarters ahead. In bold, clear in both with one sign (8).

| Input | Level, trees | Level, transformer | Last-year change, trees | Last-year change, transformer |
|---|---|---|---|---|
| Total | **-0.09 [-0.16, -0.06]** | **-0.50 [-0.72, -0.39]** | +0.01 [-0.01, 0.04] | +0.35 [0.27, 0.44] |
| Low education | **-0.16 [-0.23, -0.12]** | **-0.09 [-0.11, -0.06]** | +0.16 [0.09, 0.25] | +0.01 [-0.03, 0.05] |
| Participation | **-0.05 [-0.08, -0.02]** | **-0.05 [-0.06, -0.03]** | +0.01 [-0.00, 0.02] | -0.03 [-0.06, -0.02] |
| Youth | **-0.04 [-0.07, -0.02]** | **-0.05 [-0.07, -0.03]** | +0.05 [0.03, 0.08] | -0.00 [-0.02, 0.01] |
| Long-term | **-0.04 [-0.07, -0.02]** | **-0.04 [-0.06, -0.03]** | **-0.07 [-0.12, -0.05]** | **-0.04 [-0.08, -0.01]** |
| Employment | +0.00 [-0.00, 0.01] | -0.05 [-0.07, -0.03] | **-0.06 [-0.12, -0.04]** | **-0.04 [-0.08, -0.02]** |

In words: where unemployment is high, both forecasters expect it to fall over the year, in line with what is known of recoveries [21]. They do so at one quarter as well, -0.02 in the trees and -0.10 in the transformer, and when each economy is compared with its own mean, -0.09 [-0.17, -0.05] and -0.42 [-0.72, -0.22]. So the relation is not only a difference between economies of high and low unemployment.

A movement of the last year is read in two ways. The transformer expects part of a rise in unemployment to go on. The trees expect it to turn back within three quarters, and give the persistence to the rate of people with low education, +0.16. The two agree on employment from two quarters on, where a rise lowers the forecast, and on long-term unemployment at three and four quarters: a rise in it also lowers the forecast, against the reading of the total. Over the last-year relations, both forecasters have one sign in 18 of 24, clear in 5, and clearly opposite ones in 2, the total at two and three quarters. Here the principles do inform: they agree in 23 of 24 relations in the trees and in 16 of 24 in the transformer. The mean of the two forecasters is used because it is more accurate, and its last-year parts are shown with the part of each one beside them.

In the observed changes, four quarters ahead, the level has the same sign in the total, -0.35 [-0.70, -0.08], low education, -0.33 [-0.54, -0.13], youth, -0.31 [-0.63, 0.01], and long-term unemployment, -0.24 [-0.48, 0.01], and the opposite one in participation, +0.15 [-0.07, 0.40], and employment, +0.25 [0.00, 0.50], each input taken alone. At one quarter the observed level has the opposite sign of the forecaster in the total, youth, low education and long-term unemployment, and the same in participation and employment, -0.24 and -0.23; third-quarter origins mix it with the season. No observed slope on a last-year change leaves zero out.

**The documents.** Of the 2,880 last-year reasons, 601 are documented, 309 are stated otherwise, 140 have a statement about another period, 1,768 are not stated and 62 have no data. In 371 of the 480 cases at least one reason is documented. When a report states a movement of the period, it is that of the data in 0.66. Reports state total unemployment in 0.85 of the cases and employment in 0.83, participation in 0.20, and youth, long-term and low education almost never: 8, 4 and 0 cases. These three carry 0.47 of the last-year weight, so close to half of it can only be shown with data.

The three readers agree on the direction (kappa 0.92 to 0.95), and none states anything in 20 decoys that hold the report of another economy. The advantage of own reports stays when the rule is stricter:

| Statements that count | Own minus others |
|---|---|
| Rule of (9) | 0.093 [0.058, 0.131] |
| Three or four of the four quarters | 0.086 [0.051, 0.124] |
| Report issued by December of the origin year, 421 cases | 0.093 [0.053, 0.136] |
| Without quotes from tables, separated after scoring | 0.067 [0.025, 0.110] |
| Movements already observed, no estimates for the year | 0.048 [0.009, 0.091] |
| Statements about another period only | 0.015 [-0.002, 0.036] |

The last row is the check of the period: a statement about other months documents almost nothing. The forecast needs the data of the third quarter, which Eurostat published on 13 December in 2024, so the reports of autumn are at hand when it can be made. The 59 reports issued after December are not.


**What the documents do not show.** Weights made from the size of the last-year change alone, with no forecaster, give an advantage of own reports as well: 0.071 [0.041, 0.104] against 0.093 in H5, and 0.087 and 0.080 against 0.101 and 0.088 in H4. The agreement belongs to the inputs, not to the way the forecaster uses them. That is why reports are a document of each reason and not a test of the explanation.

**An example with its documents.** Origin 2024Q3, Germany minus Cyprus, the widest gap between economies whose reason of total unemployment is documented by a movement that had already happened: 0.33 points. The last-year change of total unemployment gives 0.47. For Germany, "the unemployment rate increased by 0.5 pps y-o-y to 3.5% by September 2024"; for Cyprus, "the unemployment rate fell by one pp., reaching 4.9% by the end of the second quarter" (both European Commission, November 2024). The data say +0.5 and -1.1. Against it act the last-year change of long-term unemployment, -0.14, the level of the total, -0.12, and the base, -0.11; no report states the first. The part of the total for Cyprus is -0.63 in the transformer and -0.18 in the trees, and for Germany +0.11 and +0.02: here both forecasters give the same sign. Employment is documented for Germany and stated otherwise for Cyprus, where the report counts people employed, up 2.7%, and the rate moved 0.1. At this origin 11 of 28 economies have a documented reason. The planes of (11) keep 85% of the last-year parts and 86% of the levels.

**How to approximate the parts when they cannot be enumerated.** With eight moments for each input the exact values need 786,432 evaluations for each case. On 54 cases, with the error over the mean size of the exact values, sampling the nested Shapley values is better than joining principles by (6) at the same number of evaluations in the trees, 0.15 against 0.44. In the transformer the difference, 0.44 against 0.50, is not established. With three pieces and the same totals, (6) is nearer to (2) than an equal correction, by 0.064 [0.050, 0.082] in the trees and 0.024 [0.013, 0.037] in the transformer. There the path alone gives 0.30 and its mean with relevance 0.35, so relevance does not improve the size of the parts. For these reasons (6) is a reading and not the explanation.

## 5. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | The same reading of reports on origins that nobody has seen, 2026 on, with this rule | H5 | Needs new data and three readings for each case |
| X2 | The parts and relations with other past origins and another way to replace an input | H2, H3 | Local, hours |
| X3 | The relations on the origins of every quarter, with the season removed | H2, H3 | Local, hours |
| X4 | Reading task: analysts say why two economies differ and which reasons are documented, with the planes (11), the contrast (10) and the quotes, and with Shapley values alone | Use | Needs people |

## 6. Scope

The parts explain the forecaster, not the economy. On a target with known parts, the exact values of trained trees miss them by 0.86 of their size and those of a transformer by 1.17: a forecaster trained on this panel recovers little of what made the target, and no explanation can repair that. Voting between methods was tried and is not used: parts on whose sign five readings agree are not right more often than others of the same size, -0.014 [-0.080, 0.052]. The six inputs lower the path error against the same two models on total unemployment alone by 0.004 and 0.009, not established. Earlier checks found that profiles of an economy repeat as much in untrained responses, as was found for text classifiers [13], so no claim rests on repetition. The documented origin of the change in activity (trade, finance, energy) does not go with the reasons, p 0.14. Data are the latest vintage. A reader model may remember an economy or a year. The analogies with prototypes (Equations 1 to 42 of revision r09) stand as published there and stay as a shortened section of the paper.

## References

[1] When Can You Trust Your Explanations? A Robustness Analysis on Feature Importances, xAI 2024, 2406.14349. [2] Aggregating explanation methods for stable and robust explainability, 2019, 1903.00519. [3] Quantifying overall agreement between explanation methods to address the disagreement problem, Evolutionary Intelligence, 2026, 10.1007/s12065-026-01145-y. [4] groupShapley: Efficient prediction explanation with Shapley values for feature groups, 2021, 2106.12228. [5] Sundararajan et al., Axiomatic Attribution for Deep Networks, ICML 2017, 1703.01365. [6] AttnLRP: Attention-Aware Layer-wise Relevance Propagation for Transformers, 2024, 2402.05602. [7] Accurate Ensembles, Fragile Narratives, 2026, 2608.08126. [8] An Explainable Framework Integrating Local Biplots and Gaussian Processes for Unemployment Rate Prediction in Colombia, Computation, 2025, 10.3390/computation13050116. [9] TimeXer: Empowering Transformers for Time Series Forecasting with Exogenous Variables, 2024, 2402.19072. [10] Explaining Time Series Forecasting with Horizon-Resolved Attribution, 2026, 2609.12639. [11] Explaining individual predictions when features are dependent: More accurate approximations to Shapley values, 2019, 1903.10464. [12] True to the Model or True to the Data?, 2020, 2006.16234. [13] On the Lack of Robust Interpretability of Neural Text Classifiers, 2021, 2106.04631. [14] GroupSegment-SHAP: Shapley Value Explanations with Group-Segment Players for Multivariate Time Series, 2026, 2601.06114. [15] GRAIL: From Saliency to Semantics in Time-Series Explanation, 2026, 2610.29036. [16] WindowSHAP: An Efficient Framework for Explaining Time-series Classifiers based on Shapley Values, Journal of Biomedical Informatics, 2022, 2211.06507. [17] TempShap: When and How Much a Feature Matters in Time-Series Forecasting, 2026, 2610.33330. [18] Explainable time-series forecasting with sampling-free SHAP for Transformers, 2025, 2512.20514. [19] Explaining a series of models by propagating Shapley values, Nature Communications, 2021, 2105.00108. [20] XAI for Transformers: Better Explanations through Conservative Propagation, 2022, 2202.07304. [21] Hall and Kudlyak, Why Has the US Economy Recovered So Consistently from Every Recession in the Past 70 Years?, NBER Macroeconomics Annual 2021, volume 36, 10.1086/718588. [22] Buckmann and Joseph, An Interpretable Machine Learning Workflow with an Application to Economic Forecasting, International Journal of Central Banking 19(4), 2023. [23] Opening the Black Box: Machine Learning Interpretability and Inference Tools with an Application to Economic Forecasting, 2021, 10.1007/978-3-030-66891-4_3. [24] Using LLMs for Explainable, Data-Driven Insight Generation from Time Series, 2026, 2607.18271. [25] Vector SHAP Values for Machine Learning Time Series Forecasting, Journal of Forecasting 44(2), 2025, 10.1002/for.3220. [26] Attributing Differences Between Forecast Runs to Input Changes, 2026, 2608.04547.
