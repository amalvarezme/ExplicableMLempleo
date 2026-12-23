# An explained forecast of unemployment for 28 economies

Draft of revision r18, 2026-12-23. The centre is a forecast that arrives with its reasons: exact parts by labour input that separate where an economy stands from what moved in the last year, relations with the inputs that hold in two forecasters and under other choices of the explanation, and beside each reason the sentence of a public report that saw the same movement, or the note that none did. Not published.

## Question

Why does the forecast of unemployment of an economy rise or fall, which labour inputs move it, and which of those movements did a public report describe?

The forecaster has to be acceptable, not a record. Total unemployment alone forecasts about as well as the six inputs together, so the six inputs are here to explain: they say which side of the labour market the forecast leans on. The work goes into its reasons. Each reason has three things to show: a size that adds up to the forecast, a sign that a second forecaster of another family confirms or not, and a report that saw the same movement in the same months.

**Contribution claimed.** (i) An explained forecast for 28 economies, four horizons and six labour inputs. Its parts add up to the forecast and are exact Shapley values, nested by input and by moment: level, changes of the last year, older changes. (ii) A map of relations between the forecast and the inputs in two families of forecasters. In both, high unemployment lowers the forecast at every horizon once the season is removed, by an amount near the one seen in the outcomes, and a rise of unemployment during the last year raises it. Of the 24 relations that are clear in both forecasters, 18 stay clear with other past origins, with another way to replace an input and with the origins of every quarter. The two forecasters agree on what the forecast does after a recent rise and differ on which unemployment rate carries it. A linear forecaster expects the same after a high level and after a recent rise, so these two relations do not need flexible forecasters. (iii) A documentary record of the reasons: one report for each economy and year, read by three language models, and for each last-year part the sentence that saw the movement, the document, its date and the quarters that it describes, or a recorded silence. Estimates for the year and rows of tables are kept apart. Reports match their own economy more often than others do, over 2008 to 2025 and in both kinds of source; in 2022 to 2025 alone this is not established. The display joins the parts and the documents in two linked local biplots and a contrast of two economies.

**What it does not claim.** Reports document the recent movement of the inputs behind each part. They do not validate the size or sign of the part. They are often silent: a sentence saw the movement behind 0.13 of the last-year weight, and none speaks of low-education unemployment, the input to which the trees give most of that weight.

**What is known.** The closest works:

| Work | What it does | What differs here |
|---|---|---|
| Buckmann and Joseph [22, 23] | Forecasts unemployment in the United States one year ahead and tests its Shapley values | 28 economies, level apart from movement, two forecasters |
| Insight generation from time series [24] | Writes explanations of forecasts from factors and retrieved news | Nothing is written: each exact part receives a verbatim quote or a recorded silence, and the quotes of other economies are the reference |
| Explanations grounded in a knowledge graph [32] | Joins Shapley values of a forecast to retrieved knowledge and checks the claims of the text it writes | No text is written, and the evidence is a dated public report |
| Quality of written explanations of forecasts [33] | Turns SHAP values of time series forecasts into text with language models and scores the text | No text is written, and what stands beside a part comes from outside the forecaster |
| Narratives of stock forecasts [27] | Checks what a narrative claims against the attributions behind it | The evidence is an outside report |
| Accurate models that disagree [28], and what good models agree on [29] | Show that the class of the model changes the attributions; keep what is common | Relations read in two classes, and for the whole forecast |
| Explanation multiplicity in SHAP [31] | Shows that Shapley values change between runs of the same estimator, and with a compressed background | Relations kept only if they stay under other past origins |
| Recoveries of unemployment [21, 30] | Show that unemployment falls in recoveries by a stable share of its level, in the United States, and in later work also in many advanced and emerging countries | That fact is not claimed. The reading of the forecasters is |

The rest is known: Shapley values of groups [4], one value for all the lags of a variable [25], and of segments of time and variables [14, 15, 16], also by horizon [10, 17], and exact ones inside a transformer [18]; Shapley values passed through a series of models [19]; the gap between two forecasts divided exactly between groups of inputs [26]; integrated gradients [5]; relevance for transformers with attention and normalisation held fixed [20] and its later refinement [6]; the merging of several explanations [1, 2] and where they agree [3]; language models that write explanations, which can contradict the attributions they receive [7]; local biplots for unemployment in one economy [8]. No work was found that gives each reason of an unemployment forecast its document, nor a panel of economies explained in this way. The search was short: the queries and works of three reviews.

**Who uses it.** An analyst who has to say why the forecast of a country moves, or why two countries differ, and must tell a documented reason from one that only the forecaster gives. The data already show the movement; the report adds a dated sentence of an institution that can be quoted. Whether that helps an analyst has not been tried (X4).

## Problem tree

**Central problem.** Low traceability of multi-quarter unemployment forecasts to the labour inputs that move them in each of 28 economies. It is measured by the relations that both forecasters give clearly with one sign (8) under the choices of the explanation tried, 18 of 48, and by the share of the weight of the last-year reasons that a report saw (9), 0.13.

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | Forecasters that use the labour inputs join them, and each method divides the forecast in its own way. | What single inputs leave unexplained is 0.33 to 0.46 of the movement in the trees and 0.33 to 0.41 in the transformer. Among the five inputs other than the total, two methods name the same first input in 0.58 to 0.90 of the cases |
| DC2 | One number for each input mixes where the economy stands with what moved lately. | Level and last-year part have opposite signs in 0.42 to 0.55 of the cases, by input, and 0.26 to 0.35 of the size of the parts cancels inside the input |
| DC3 | The reasons of a forecast are given without the documents published about each economy. | None found in the search. Of 2,880 last-year reasons examined here, 293 have a sentence of a report that saw the movement, and 308 more have only an estimate for the year or a row of a table |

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
| P3 Documented reasons | DC3 | Gives each last-year part the quote, document, date and period of the report that saw the movement behind it, or the note that none did, and shows it in linked local biplots | H4, H5 |

- **H1. Acceptable forecaster (precondition).** The mean of the trees and the transformer with the six inputs has a lower error over the four-quarter path than SARIMA.
- **H2. Two forecasters, one sign.** The level of each of the three unemployment rates (total, youth, low education) lowers its part of the forecast in the trees and in the transformer, also with other past origins, another replacement and the origins of every quarter. *Reworded twice after seeing results: r14 stated it for the six inputs, and r15 for four, before a review noted that the long-term input is a share and not a rate.*
- **H3. A high level lowers the forecast and a recent rise raises it.** A high level of total unemployment lowers the forecast and a rise of it during the last year raises it, in each of the two forecasters. *Until r15 it was read on the part of the total alone, and as worded then it was not supported: the rise had that sign only in the transformer. It is now read on the whole forecast.*
- **H4. Reports describe the economy of the forecast.** The inputs that weigh in a forecast moved as the reports of that economy state, more than as the reports of other economies of the year state.
- **H5. Reports match their own economy more often than others.** Among the observed statements about the last year, those of the report of the economy match its data more often than the statements on the same input in the reports of other economies of the year do. *Its measure, rule or scope changed three times after seeing results. In r14 it was about the share of the weight that own reports document, with a rule fixed before reading (L70: estimates and tables count), and it held, also in 2017-2025 and with the reports issued by December. In r15 a review led to counting observed sentences only (L82); that share is then not established in either of the two. r16 limited it to one kind of source, and r17 took the statements that are right in place of the share. The statement of r17 stays, and it is read below with both rules.*

## 1. The forecaster and its exact parts

Let $u_{i,t}$ be the unemployment rate of economy $i$ in quarter $t$. The target is its change over the next four quarters, $y_{i,t,h}=u_{i,t+h}-u_{i,t}$ with $h\in\{1,2,3,4\}$. The input $\mathbf{X}$ holds eight quarters of $J=6$ groups of series: total, youth, by education, participation, employment and long-term unemployment. The first three are unemployment rates, participation and employment are rates of the population, and the last one is the share of the unemployed who have been so for a year or more. The context $\mathbf{c}$ holds region, quarter, survey breaks and the usual size of the changes of the economy; the transformer also knows which economy it is. The forecaster is the mean of boosted trees and a transformer with exogenous inputs [9], itself the mean of three trained networks, trained on targets dated before the year of the origin,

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

Its sum over the pieces is the Shapley value $\phi_j$ of the input. Let $b$ be the mean forecast when all the inputs come from the past origins and the context stays that of the case. Then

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

The parts shown to the reader are always (2). The path (4) and the relevance (5) read the sign of the relations below again. With 24 steps the path of the transformer misses the total by 0.4%, as its theory says; the finite steps of the trees miss it by 9 to 19%, and relevance by 13 to 16%. The level takes in (5) the sum of all the gradients times the last value, less its mean over the past origins, and the path also carries the flags of missing quarters. A third use joins them: the Shapley total of an input shared by the shape $a$ that (4) or (5) gives,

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

A relation belongs to a part. The base $b$ also changes with the context, and unemployment rates that move together share the credit in a way that depends on the forecaster, so what a forecaster expects is read on the whole forecast, with the slopes of the base and of the parts beside it. The path (4), and in the transformer the relevance (5), read the sign again inside one forecaster. The joined readings (6) contain the exact totals and are left out. The same slope within economies takes from each value the mean of its economy, and is given in the unit of the pooled slopes, one standard deviation of the panel; the deviation of the level inside economies is 0.55 of it. The 48 relations are read without a correction for their number.

**Other choices of the explanation.** The values (2) depend on the past origins and on the way of replacing an input, so the relations are computed again with (a) three other samples of 16 past origins; (b) a near replacement, where the pieces left out come from the 16 past origins nearest to the case in the pieces kept, so that the mixed windows are like observed ones, close to the conditional estimates of [11]; with nothing kept it uses the sample of the text, so the base is the same; and (c) the origins of the four quarters, each with past origins of its own quarter. In (c) the season is removed: level, change, part, base and forecast lose the mean of their economy in that quarter and take back the mean of their economy. A relation is **firm** when (8) holds with the same sign in the sample of the text and in (a), (b) and (c). A fourth reading replaces with the past of the same economy, in the 462 cases that have at least three past origins, and takes level and change against that past; it asks another question and is reported apart.

**A linear forecaster as a third reader.** A ridge regression on the features of the trees, trained on the same dates, is explained with (2) in the same readings. Its rule was fixed before computing (L104). It does not enter (1) or the definition of firm: what it shares with the two forecasters is a relation that does not need them.

The relations belong to the forecaster. The same slopes are computed on the observed changes to see where the panel shows them too. They are not causes.

## 3. Documented reasons

Each economy and year has one public report, published after the third quarter of the origin year closed: the European Economic Forecast of autumn of the European Commission, the Preliminary Overview of ECLAC, or a national report where both are missing. They cover the 480 cases; 421 were issued by December of the origin year. Of long reports the pieces on labour and activity are kept, up to 20,000 characters. Three language models of different providers read each text once, without data or forecast. For each input they say whether it rose, fell or was stable, the first and last quarter of that movement, whether it was observed or an estimate for the year, and a verbatim quote, or that the report does not state it. A quote that is not in the text does not count. A statement is **observed** when the reader marks it so and its quote is a sentence, not a piece of a table. The statement kept is the direction that at least two readers give, with the median of the quarters that they found.

Let $g_{ij}$ be the movement of input $j$ over the last four quarters in the data: rise or fall beyond 0.3 points, stable otherwise. The cut is a choice, the same for the six inputs, and it is small for the long-term share, whose median yearly change is 2.8 points; Section 5 reads H5 with others. Let $s_{ij}$ be the observed movement that the report of economy $i$ states and $n_{ij}$ how many of those four quarters it describes. A reason is **documented** when $s_{ij}=g_{ij}$ and $n_{ij}\ge 2$, and **stated otherwise** when $n_{ij}\ge 2$ and the report saw another movement. The rest has its own marks: only an estimate for the year, only a row of a table, a statement about another period, or nothing. The documented share of the last-year weight is

$$
D_i=\sum_{j}w_{ij}\,\mathbb{1}[s_{ij}=g_{ij},\,n_{ij}\ge 2],\qquad w_{ij}=\frac{|\phi_{i,j,\text{last year}}|}{\sum_{l}|\phi_{i,l,\text{last year}}|}.
\tag{9}
$$

Inputs without data stay in the sum of the weights. The share is compared with its mean when the statements $s$ come from the other economies of the year. It joins two things: how often reports speak and how often they are right. H5 is about the second. For each statement with $n_{ij}\ge 2$ it takes $\mathbb{1}[s_{ij}=g_{ij}]$ less the mean of $\mathbb{1}[s_{kj}=g_{ij}]$ over the other economies $k$ of the year whose reports state a movement of the same input, and gives each statement the same weight. Inputs without data are left out, and so is a statement when no other report of the year speaks of its input. H5 is read with two rules: observed sentences, the main one because only they say that something was seen, and the rule fixed before reading, which also takes estimates for the year and tables. A document supports that the input moved in those quarters as the data say; an estimate supports only what the report expected. That the movement raises or lowers the forecast is the word of the forecaster alone. "Stated otherwise" is shown with its quote and is not an error of either side: it may turn on what counts as stable, and reports may speak of the number of people employed or in the labour force, while the data are rates. This cuts both ways: 19 of the 127 documented employment quotes name a rate. A statement about a whole year compares two yearly means, not two third quarters: where the two give different directions, 138 statements of the wider rule, 67 follow the yearly mean and 38 the third quarter.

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

where $\mathbf{d}_m$ is the direction that keeps most of what $p$ leaves unexplained. The horizontals are parts of the forecast and are read without error. The axes are the inputs. In the first plane the economies with a documented reason are filled. The contrast (10) stands beside the planes with the mark of each last-year part in both economies and with the value that each of the two forecasters gives it. The figure is `fig_documented_biplots.pdf`.

## 4. Evidence so far

Outcomes and reports had been used before, so everything here is exploratory except the declared test of H4. Rules were fixed before computing each result (task log, L59, L60, L70 and L81), except the observed movement as the document (L82), set after a review had shown what it gives, the readings of the whole forecast after a recent rise and of the reports by source (L90), those of the statements of H5 and within economies (L101), and those of H5 by the first rule, by year and against a rival, and of the past of each economy (L107), each added after another review. The signs of the level and of the last-year change were already known when H2 and H3 were written. Brackets are 95% intervals with economies and years resampled unless stated. Explanations use the 480 third-quarter origins of 2008 to 2025 and four quarters ahead unless stated; the reports cover all of them.

| Mean absolute error | One quarter | Two | Three | Four | Path |
|---|---|---|---|---|---|
| Forecaster (1), 2012-2021 | 0.472 | 0.646 | 0.795 | 0.912 | 0.706 |
| SARIMA | 0.534 | 0.741 | 0.882 | 1.002 | 0.790 |
| Linear, same inputs | 0.521 | 0.719 | 0.871 | 0.972 | 0.771 |
| No change | 0.668 | 0.883 | 0.959 | 0.981 | 0.873 |
| Forecaster (1), 2022-2025 | 0.317 | 0.401 | 0.454 | 0.499 | 0.418 |
| SARIMA | 0.348 | 0.437 | 0.497 | 0.557 | 0.460 |
| Linear, same inputs | 0.375 | 0.441 | 0.470 | 0.483 | 0.442 |
| No change | 0.454 | 0.562 | 0.566 | 0.526 | 0.527 |

| Hypothesis | Observed | Reading |
|---|---|---|
| H1 | Path error minus SARIMA -0.084 [-0.149, -0.024] in 2012-2021 and -0.042 [-0.082, -0.003] in 2022-2025, resampling economies. With years resampled too, each origin with the same weight, -0.076 [-0.186, 0.013] and -0.042 [-0.147, 0.041] | **Holds** over economies, not with years resampled. At four quarters alone the gain is not established, against SARIMA or against no change: -0.074 [-0.199, 0.042] and -0.026 [-0.123, 0.062] against the second. Against the linear forecaster the path gains -0.064 [-0.116, -0.024] in 2012-2021, also with years resampled, and in 2022-2025 it is not established, -0.025 [-0.066, 0.015] |
| H2 | Firm in 11 of 12: total and low education at every horizon, youth from two quarters on. Inside each forecaster the principles agree on the sign, 24 of 24 levels | **Holds, exploratory**, except for youth at one quarter. These are not twelve separate confirmations: the levels of the three rates go together and the horizons share their origins. With the six inputs of r14, 14 of 24 levels are firm, and both forecasters have one sign in 21 or 22 of 24 in every reading. The long-term share is firm from two quarters on; participation and employment are not. The linear forecaster has 9 of the 11 in every reading, all but the total at three and four quarters |
| H3 | Whole forecast, every quarter without season, level and last-year change taken together. Level: trees -0.06, -0.14, -0.24, -0.30; transformer -0.07, -0.14, -0.24, -0.31. Last-year change: trees +0.06, +0.16, +0.22, +0.31; transformer +0.12, +0.21, +0.26, +0.30. All clear | **Holds, exploratory**, at every horizon in both forecasters, and within economies too except for the level at one quarter in the trees. With third quarters alone both are clear in the two forecasters from three quarters on. For the part of the total alone, the rise has this sign only in the transformer. The linear forecaster has both relations at every horizon |
| H4 | Declared test, 66 cases of 2022 to 2024, whole weights of the forecaster in use then: 0.101 [0.051, 0.154] and 0.088 [0.034, 0.146] more weight confirmed by own reports than by those of others, one value for each reader | **Holds, declared before reading.** Without the total the intervals include zero |
| H5 | Observed sentences: right in 0.69 of 423 statements; own minus others 0.220 [0.133, 0.312] over the 409 that can be compared, and 0.192 [0.103, 0.287] over 401 against reports of the same kind of source. By December, 0.248 [0.152, 0.354] over 309. Rule fixed before reading: 0.187 [0.128, 0.250] over 898 | **Holds, exploratory**, with both rules and in both kinds of source over all years. In 2017-2025 it holds with both rules for all reports, and each source alone is at the limit with observed sentences. In 2022-2025 it is not established with either. It is a property of the reports, not of the forecaster |

**The relations.** Slopes (7) of the exact parts in each forecaster, in points for each standard deviation, four quarters ahead. Third-quarter origins. In bold, firm.

| Input | Level, trees | Level, transformer | Last-year change, trees | Last-year change, transformer |
|---|---|---|---|---|
| Total | **-0.09 [-0.16, -0.06]** | **-0.50 [-0.72, -0.39]** | +0.01 [-0.01, 0.04] | +0.35 [0.27, 0.44] |
| Low education | **-0.16 [-0.23, -0.12]** | **-0.09 [-0.11, -0.06]** | +0.16 [0.09, 0.25] | +0.01 [-0.03, 0.05] |
| Participation | -0.05 [-0.08, -0.02] | -0.05 [-0.06, -0.03] | +0.01 [-0.00, 0.02] | -0.03 [-0.06, -0.02] |
| Youth | **-0.04 [-0.07, -0.02]** | **-0.05 [-0.07, -0.03]** | +0.05 [0.03, 0.08] | -0.00 [-0.02, 0.01] |
| Long-term share | **-0.04 [-0.07, -0.02]** | **-0.04 [-0.06, -0.03]** | **-0.07 [-0.12, -0.05]** | **-0.04 [-0.08, -0.01]** |
| Employment | +0.00 [-0.00, 0.01] | -0.05 [-0.07, -0.03] | **-0.06 [-0.12, -0.04]** | **-0.04 [-0.08, -0.02]** |

**High unemployment lowers the forecast.** Slopes on the level of total unemployment, origins of the four quarters with the season removed, 1,901 cases, in points for each standard deviation:

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Level part, trees | -0.01 [-0.03, -0.01] | -0.04 [-0.08, -0.03] | -0.08 [-0.15, -0.06] | -0.09 [-0.15, -0.06] |
| Level part, transformer | -0.11 [-0.17, -0.07] | -0.24 [-0.36, -0.17] | -0.41 [-0.58, -0.31] | -0.54 [-0.76, -0.42] |
| Base | +0.03 [0.01, 0.06] | +0.08 [0.04, 0.13] | +0.13 [0.09, 0.21] | +0.18 [0.12, 0.28] |
| Whole forecast | -0.07 [-0.14, -0.02] | -0.14 [-0.24, -0.06] | -0.24 [-0.38, -0.14] | -0.30 [-0.46, -0.18] |
| Observed change, 1,806 cases | -0.09 [-0.18, -0.00] | -0.18 [-0.36, -0.03] | -0.27 [-0.51, -0.07] | -0.36 [-0.65, -0.12] |

The whole forecast falls with the level in each of the two forecasters and at every horizon, and the outcomes do the same by a similar amount, in line with what is known of recoveries [21, 30]. That fact is not new; what the table adds is that two forecasters of different families expect it. Nor are such forecasters needed for it: a linear one expects it too (below). The base goes the other way, because the usual size of the changes, region and economy enter it. The row of outcomes was added after the others had been read.

With third-quarter origins alone and the season left in, the whole forecast does not fall with the level at one and two quarters, +0.06 [-0.05, 0.16] and +0.04 [-0.08, 0.27], and does at three and four, -0.21 [-0.36, -0.08] and -0.30 [-0.49, -0.17]. The level part is negative at the four horizons there too.

**Within economies.** The same is seen when each economy is compared with its own mean. Whole forecast on level and last-year change taken together, in points for each standard deviation of the panel:

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Level, trees | -0.05 [-0.14, 0.01] | -0.12 [-0.28, -0.03] | -0.19 [-0.44, -0.07] | -0.21 [-0.48, -0.06] |
| Level, transformer | -0.10 [-0.26, -0.03] | -0.16 [-0.40, -0.04] | -0.28 [-0.63, -0.09] | -0.35 [-0.74, -0.14] |
| Last-year change, trees | +0.06 [0.01, 0.12] | +0.16 [0.09, 0.25] | +0.22 [0.13, 0.34] | +0.30 [0.22, 0.41] |
| Last-year change, transformer | +0.12 [0.06, 0.18] | +0.20 [0.11, 0.32] | +0.26 [0.11, 0.42] | +0.31 [0.14, 0.49] |

The level part of the total is almost the same as the pooled one, -0.09 [-0.16, -0.05] in the trees and -0.50 [-0.81, -0.30] in the transformer at four quarters, and 17 of the 18 firm relations stay clear in both forecasters; youth at four quarters is lost in the trees. With third quarters alone the level is clear only at four quarters in the transformer and from three on in the trees.

A mean of the whole period holds later data. In its place, the mean level of the economy in the years before the origin can stand beside the level and the last-year change, in the 1,824 cases with twelve quarters or more of past:

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Level, trees | -0.06 [-0.13, 0.00] | -0.14 [-0.25, -0.04] | -0.23 [-0.42, -0.10] | -0.27 [-0.50, -0.10] |
| Level, transformer | -0.09 [-0.23, -0.01] | -0.15 [-0.35, -0.03] | -0.28 [-0.56, -0.08] | -0.38 [-0.72, -0.15] |
| Past mean, trees | -0.00 [-0.11, 0.04] | +0.00 [-0.16, 0.08] | -0.01 [-0.23, 0.09] | -0.04 [-0.28, 0.07] |
| Past mean, transformer | +0.02 [-0.06, 0.11] | +0.01 [-0.12, 0.14] | +0.05 [-0.14, 0.23] | +0.07 [-0.14, 0.30] |

The level keeps its size and the past mean adds nothing clear. The forecasters respond to how high unemployment is, not to how far it is from what is usual in the economy: on that distance the slope is not clear at any horizon in either. The outcomes cannot settle this: subtracting a mean that includes the future gives a negative slope even to random walks.

**A recent rise raises the forecast.** The same origins, slopes on the last-year change of total unemployment:

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Whole forecast, trees | +0.06 [0.01, 0.13] | +0.16 [0.07, 0.26] | +0.21 [0.10, 0.35] | +0.30 [0.20, 0.44] |
| Whole forecast, transformer | +0.12 [0.06, 0.18] | +0.20 [0.11, 0.31] | +0.26 [0.12, 0.41] | +0.30 [0.14, 0.47] |
| Last-year parts of the three rates together, trees | +0.02 [-0.01, 0.07] | +0.11 [0.05, 0.18] | +0.17 [0.10, 0.26] | +0.25 [0.19, 0.32] |
| The same, transformer | +0.11 [0.07, 0.16] | +0.20 [0.13, 0.27] | +0.26 [0.18, 0.34] | +0.31 [0.23, 0.39] |
| Last-year part of the total alone, trees | -0.07 [-0.09, -0.05] | -0.08 [-0.11, -0.06] | -0.08 [-0.11, -0.06] | +0.02 [-0.01, 0.04] |
| The same, transformer | +0.10 [0.06, 0.14] | +0.18 [0.11, 0.24] | +0.25 [0.17, 0.32] | +0.32 [0.24, 0.40] |
| Observed change, 1,806 cases | +0.10 [-0.05, 0.21] | +0.18 [-0.12, 0.40] | +0.24 [-0.15, 0.56] | +0.31 [-0.18, 0.72] |

Both forecasters expect part of a recent rise to go on, and by the same amount at four quarters. The outcomes move by a similar amount, but their intervals include zero. The two differ on which rate carries the rise. The last-year changes of youth and low-education unemployment go with those of the total, correlations 0.82 and 0.70; the transformer gives the credit to the total and the trees to low education, +0.13 at four quarters. So the sign of one rate among the three belongs to the division of the credit, and the three are read together. Together they are positive and clear in both forecasters from three quarters on in the seven readings. That accurate models of different classes divide the credit in different ways is known [28]. The figure shows the value of each forecaster beside each last-year part.

**What a linear forecaster shares.** Whole forecast of the ridge on level and last-year change together, every quarter without season:

| | One quarter | Two | Three | Four |
|---|---|---|---|---|
| Level | -0.06 [-0.09, -0.02] | -0.12 [-0.20, -0.04] | -0.18 [-0.30, -0.06] | -0.23 [-0.41, -0.07] |
| Last-year change | +0.06 [0.00, 0.12] | +0.16 [0.09, 0.24] | +0.26 [0.18, 0.35] | +0.39 [0.28, 0.49] |

Both are clear at every horizon, so H3 is what this panel teaches to three families of forecasters and not a finding about flexible ones. The ridge gives the credit of the rise to low education, +0.26 at four quarters, as the trees do, and not to the total, -0.01. Of the 18 firm relations below it has 13 in every reading: 12 of the 14 levels, all but the total at three and four quarters, and one of the four last-year changes, the long-term share. The effect of employment is the one that it does not give. What the two forecasters add is a lower error, established against the ridge in 2012-2021 only.

**Which relations are firm.**

| Reading | Levels with one sign in both, of 24 | Levels of the 19 kept | Last-year changes with one sign in both, of 24 | Last-year changes of the 5 kept | Last-year changes clearly opposite |
|---|---|---|---|---|---|
| Sample of the text | 21 | 19 | 18 | 5 | 2 |
| (a) Three other samples | 21, 21, 21 | 19, 19, 19 | 18, 17, 17 | 5, 4, 5 | 3, 4, 3 |
| (b) Near replacement | 22 | 15 | 19 | 4 | 0 |
| (c) Every quarter, no season | 21 | 18 | 18 | 5 | 5 |
| Past of the same economy | 21 | 19 | 17 | 4 | 4 |

"Kept" means clear in both forecasters with the sign of the text. In two of the three other samples one level is clearly opposite. Fourteen levels and four last-year changes are firm. The levels are the eleven of H2 and the long-term share from two quarters on. The last-year changes are small: employment from two quarters on, where a rise lowers the forecast by 0.03 to 0.06 in the trees and 0.02 to 0.04 in the transformer, and the long-term share at four quarters, where a rise lowers it by 0.07 and 0.04.

Inside each forecaster the path and the relevance give the last-year changes the sign of the exact parts in 23 of 24 relations in the trees and in 16 of 24 in the transformer, so there the exact parts are the only ones shown. The choice of past origins changes almost nothing. The way of replacing does: with the near replacement the level of participation, negative in the text, turns positive in both forecasters at three quarters. Its relation belongs to the way of asking and is not used as a reason. The level of employment is near zero in the trees of the text and changes sign in the transformer.

In the outcomes without season a rise in the total goes with a later rise, +0.31 [-0.18, 0.72] at four quarters, but no slope on its last-year change leaves zero out, so the panel does not settle which forecaster is right.

In the outcomes without season the level has the sign of the forecaster at every horizon in the total, low education and the long-term share, all clear, and in youth, clear at four quarters only. In participation and employment it has the opposite sign. These are again the inputs whose level is not firm.

**How to approximate the parts when they cannot be enumerated.** With eight moments for each input the exact values need 786,432 evaluations for each case. On 54 cases, with the error over the mean size of the exact values, sampling the nested Shapley values is better than joining principles by (6) at the same number of evaluations in the trees, 0.15 against 0.44. In the transformer the difference is not established with six steps, 0.44 against 0.50, and is clear with 24, 0.24 against 0.50. With three pieces and the same totals, (6) is nearer to (2) than an equal correction, by 0.064 [0.050, 0.082] in the trees and 0.024 [0.013, 0.037] in the transformer. There the path alone gives 0.30 and its mean with relevance 0.35, so relevance does not improve the size of the parts. For these reasons (6) is a reading and not the explanation.

## 5. Evidence on the documents

**The documents.** What the reports give for the 2,880 last-year reasons:

| Mark | Reasons | Share of the last-year weight |
|---|---|---|
| Documented: a sentence saw the movement | 293 | 0.13 |
| A sentence saw another movement | 130 | 0.05 |
| Only an estimate for the year, with the movement of the data | 182 | 0.09 |
| Only a row of a table, with the movement of the data | 126 | 0.07 |
| An estimate or table with another movement | 179 | 0.06 |
| A statement about another period | 140 | 0.05 |
| Not stated | 1,768 | 0.52 |
| No data | 62 | 0.02 |

In 194 of the 480 cases a sentence saw at least one movement. The documents speak of employment, 127, total unemployment, 116, and participation, 42; of youth and long-term unemployment, 4 each, and of low education none. Youth, low education and long-term unemployment carry 0.47 of the last-year weight, so close to half of it can only be shown with data. Low education has 0.33 of that weight in the trees, the largest of the six: the main reason that the trees give for a recent rise has no document here.

**How often reports speak and how often they are right.** Two kinds of source: the European Commission, and ECLAC with national offices, 98 cases of Latin America and one of Turkey, so source and region cannot be told apart.

| Reports, observed sentences | Cases | Statements for each case | Right | Own minus others | Against the same kind of source |
|---|---|---|---|---|---|
| All | 480 | 0.88 | 0.69 | 0.220 [0.133, 0.312] | 0.192 [0.103, 0.287] |
| Commission | 381 | 0.64 | 0.68 | 0.196 [0.107, 0.297] | 0.134 [0.030, 0.258] |
| ECLAC and national | 99 | 1.83 | 0.71 | 0.252 [0.130, 0.390] | 0.265 [0.134, 0.416] |
| ECLAC and national, by December | 40 | 2.00 | 0.79 | 0.402 [0.233, 0.577] | 0.411 [0.246, 0.588] |
| ECLAC and national, after December | 59 | 1.71 | 0.65 | 0.134 [-0.001, 0.272] | 0.146 [-0.031, 0.327] |

When a report speaks, it fits its own economy better than another in both kinds of source. Those of the Commission, which mostly give estimates for the year, speak one third as often. The reports of the Commission are all of autumn; the 59 issued after December are not at hand when the forecast is made, and the advantage does not depend on them.

**By period and by rule.** Own minus others, with the number of statements compared:

| Reports | Observed sentences | Rule fixed before reading |
|---|---|---|
| All years | 0.220 [0.133, 0.312], 409 | 0.187 [0.128, 0.250], 898 |
| By December | 0.248 [0.152, 0.354], 309 | 0.189 [0.130, 0.255], 789 |
| 2008-2016 | 0.314 [0.198, 0.424], 196 | 0.266 [0.188, 0.338], 417 |
| 2017-2025 | 0.135 [0.021, 0.262], 213 | 0.119 [0.045, 0.203], 481 |
| 2017-2025, Commission | 0.124 [0.000, 0.259], 114 | 0.109 [0.043, 0.186], 375 |
| 2017-2025, ECLAC and national | 0.147 [-0.000, 0.338], 99 | 0.154 [0.004, 0.343], 106 |
| 2022-2025 | 0.092 [-0.069, 0.240], 111 | 0.111 [-0.020, 0.239], 218 |
| 2022-2025, by December | 0.147 [0.003, 0.286], 88 | 0.143 [0.032, 0.250], 195 |

The two rules tell the same story, so H5 does not rest on the rule chosen after a review. The advantage is smaller in recent years. With observed sentences it is 0.00 in 2020 and 2021 and -0.04 in 2022, and 0.13, 0.04 and 0.27 in the three years after. In the years of the pandemic and its recovery the economies moved together, and then the report of any of them fits; this is a reading, not a test. With other cuts of what counts as a movement, from 0 to 1 point, the advantage stays between 0.131 and 0.220 and its interval above zero.

**A rival without reports.** For the same statements, guess the movement that was the commonest that year in the data of the other economies. It is right in 0.54, and the reports are right 0.151 [0.028, 0.277] more often. For the Commission alone the difference is not established with observed sentences, 0.074 [-0.055, 0.215], and is with the first rule, 0.089 [0.006, 0.185].

**The share of the weight.** The documented share (9), which joins both things, is higher with own reports than with those of others over all cases, but not in every split:

| Observed sentences | Cases | Own minus others | Against the same kind of source |
|---|---|---|---|
| All | 480 | 0.048 [0.009, 0.091] | 0.040 [0.009, 0.073] |
| Issued by December | 421 | 0.033 [-0.007, 0.077] | 0.038 [0.004, 0.074] |
| 2017-2025 | 250 | 0.034 [-0.015, 0.088] | 0.023 [-0.018, 0.070] |
| Commission | 381 | 0.009 [-0.025, 0.046] | 0.026 [-0.006, 0.062] |
| ECLAC and national | 99 | 0.200 [0.127, 0.272] | 0.091 [0.022, 0.163] |
| ECLAC and national, by December | 40 | 0.260 [0.130, 0.395] | 0.152 [0.024, 0.278] |

Against economies of the same region it is 0.036 [0.002, 0.071], and without the total 0.025 [0.003, 0.052]. Of the 293 documents, 66 come from reports issued after December of the origin year and are marked so in the record.

No person has checked the quotes. A reviewer model read them twice and named twelve that do not show the movement of the input, or barely: levels, comparisons with a year before the last, a rate of long-term unemployment in place of the share, or another subject. They keep their place with a note. Without them H5 gives 0.221 [0.132, 0.317], and the share (9) 0.047 [0.009, 0.087]. Without the employment quotes that name no rate the share gives 0.038 [0.002, 0.077]. Fourteen quotes speak of cities or of insured workers, while the data are for the country.

The three readers agree on the direction (kappa 0.91 to 0.95), and none states anything in 20 decoys that hold the report of another economy. With each reader alone the gain of the share (9) is 0.051, 0.050 and 0.045, all with intervals above zero. The rule fixed before reading accepts estimates and tables too. With it the share was established by December, 0.093 [0.053, 0.136], and in 2017-2025, 0.071 [0.022, 0.128]:

| Statements that count | Documented share | Own minus others |
|---|---|---|
| Observed sentences, the rule of (9) | 0.13 [0.09, 0.18] | 0.048 [0.009, 0.091] |
| Also estimates and tables, fixed before reading | 0.29 [0.24, 0.34] | 0.093 [0.058, 0.131] |
| The same, without tables | | 0.067 [0.025, 0.110] |
| The same, statements about another period only | | 0.015 [-0.002, 0.036] |

The last row is the check of the period: a statement about other months documents almost nothing. The forecast needs the data of the third quarter, which Eurostat published on 13 December in 2024, so the reports of autumn are at hand when it can be made. With estimates and tables, the reports of the Commission document their own economy better too, 0.087 [0.048, 0.131].

**What the documents do not show.** The advantage of own reports in the share (9) is the same with weights that no forecaster made, 0.051 [0.016, 0.092]. With the wider rule the forecaster adds 0.022 [0.001, 0.045], and in H4 the weights without a forecaster give 0.087 and 0.080 against 0.101 and 0.088. The agreement belongs to the inputs. That is why reports are a document of each reason and not a test of the explanation.

**An example with its documents.** Origin 2024Q3, Germany minus Cyprus, the widest gap between economies whose reason of total unemployment is documented: 0.33 points. The rule of the example was set after seeing the quotes. The last-year change of total unemployment gives 0.47. For Germany, "the unemployment rate increased by 0.5 pps y-o-y to 3.5% by September 2024"; for Cyprus, "the unemployment rate fell by one pp., reaching 4.9% by the end of the second quarter" (both European Commission, November 2024). The data say +0.5 and -1.1. Against it act the last-year change of the long-term share, -0.14, the level of the total, -0.12, and the base, -0.11; no report states the first. The part of the total for Cyprus is -0.63 in the transformer and -0.18 in the trees, and for Germany +0.11 and +0.02: here both forecasters give the same sign. Employment is documented for Germany, as stable, by a weak sentence, "as employment growth flattened", and stated otherwise for Cyprus, where the report counts people employed, up 2.7%, and the rate moved 0.1. At this origin 4 of 28 economies have a reason documented by a report issued by December, a low year: over all years they are 153 of 421 cases, and 194 of 480 with the later reports. The planes of (11) keep 85% of the last-year parts and 86% of the levels.

## 6. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | The same reading of reports that nobody has read, with H5 as worded here and the rule fixed before reading as the declared rule, because it gives twice as many statements | H5 | Origins of 2026 alone cannot settle it: at the gain of 2017-2025, an interval above zero in eight of ten cases needs about 8 years of origins, and about 15 with observed sentences. The way that does not wait is the past reports of economies outside the panel, since H5 needs data and reports and no forecaster. H5 is dropped if the interval includes zero there. Three readings for each case |
| X2, X3 | Relations with other past origins, another replacement and every quarter | H2, H3 | Done in r15 |
| X5 | A linear forecaster as a third reader of level and recent rise | H2, H3 | Done here |
| X6 | A person checks 100 quotes drawn at random: is the sentence about that input, that economy and those months? | H4, H5 | A few hours of one person |
| X4 | Reading task: analysts say why two economies differ and which reasons are documented, with the planes (11), the contrast (10) and the quotes, and with Shapley values alone | Use | Needs people |

## 7. Scope

The parts explain the forecaster, not the economy. On a target with known parts, the exact values of trained trees miss them by 0.86 of their size and those of a transformer by 1.17: a forecaster trained on this panel recovers little of what made the target, and no explanation can repair that. Voting between methods was tried and is not used: parts on whose sign five readings agree are not right more often than others of the same size, -0.014 [-0.080, 0.052]. The relations that are not firm are listed and not used. Firm means one sign under the choices tried, not one size: at four quarters the level part of the total is six times larger in the transformer than in the trees. How often a reason has a document depends on the kind of report, source and region go together, and no person has checked the quotes. The advantage of own reports shrinks when the economies move together. The relations of level and recent rise are shared by a linear forecaster, so they are not evidence for flexible ones. The season is removed with means of the whole period, which is a way of reading and not of forecasting. The six inputs lower the path error against the same two models on total unemployment alone by 0.004 and 0.009, not established. Earlier checks found that profiles of an economy repeat as much in untrained responses, as was found for text classifiers [13], so no claim rests on repetition. The documented origin of the change in activity (trade, finance, energy) does not go with the reasons, p 0.14. Data are the latest vintage. A reader model may remember an economy or a year. The analogies with prototypes (Equations 1 to 42 of revision r09) stand as published there and stay as a shortened section of the paper.

## References

[1] When Can You Trust Your Explanations? A Robustness Analysis on Feature Importances, xAI 2024, 2406.14349. [2] Aggregating explanation methods for stable and robust explainability, 2019, 1903.00519. [3] Quantifying overall agreement between explanation methods to address the disagreement problem, Evolutionary Intelligence, 2026, 10.1007/s12065-026-01145-y. [4] groupShapley: Efficient prediction explanation with Shapley values for feature groups, 2021, 2106.12228. [5] Sundararajan et al., Axiomatic Attribution for Deep Networks, ICML 2017, 1703.01365. [6] AttnLRP: Attention-Aware Layer-wise Relevance Propagation for Transformers, 2024, 2402.05602. [7] Accurate Ensembles, Fragile Narratives, 2026, 2608.08126. [8] An Explainable Framework Integrating Local Biplots and Gaussian Processes for Unemployment Rate Prediction in Colombia, Computation, 2025, 10.3390/computation13050116. [9] TimeXer: Empowering Transformers for Time Series Forecasting with Exogenous Variables, 2024, 2402.19072. [10] Explaining Time Series Forecasting with Horizon-Resolved Attribution, 2026, 2609.12639. [11] Explaining individual predictions when features are dependent: More accurate approximations to Shapley values, 2019, 1903.10464. [12] True to the Model or True to the Data?, 2020, 2006.16234. [13] On the Lack of Robust Interpretability of Neural Text Classifiers, 2021, 2106.04631. [14] GroupSegment-SHAP: Shapley Value Explanations with Group-Segment Players for Multivariate Time Series, 2026, 2601.06114. [15] GRAIL: From Saliency to Semantics in Time-Series Explanation, 2026, 2610.29036. [16] WindowSHAP: An Efficient Framework for Explaining Time-series Classifiers based on Shapley Values, Journal of Biomedical Informatics, 2022, 2211.06507. [17] TempShap: When and How Much a Feature Matters in Time-Series Forecasting, 2026, 2610.33330. [18] Explainable time-series forecasting with sampling-free SHAP for Transformers, 2025, 2512.20514. [19] Explaining a series of models by propagating Shapley values, Nature Communications, 2021, 2105.00108. [20] XAI for Transformers: Better Explanations through Conservative Propagation, 2022, 2202.07304. [21] Hall and Kudlyak, Why Has the US Economy Recovered So Consistently from Every Recession in the Past 70 Years?, NBER Macroeconomics Annual 2021, volume 36, 10.1086/718588. [22] Buckmann and Joseph, An Interpretable Machine Learning Workflow with an Application to Economic Forecasting, International Journal of Central Banking 19(4), 2023. [23] Opening the Black Box: Machine Learning Interpretability and Inference Tools with an Application to Economic Forecasting, 2021, 10.1007/978-3-030-66891-4_3. [24] Using LLMs for Explainable, Data-Driven Insight Generation from Time Series, 2026, 2607.18271. [25] Vector SHAP Values for Machine Learning Time Series Forecasting, Journal of Forecasting 44(2), 2025, 10.1002/for.3220. [26] Attributing Differences Between Forecast Runs to Input Changes, 2026, 2608.04547. [27] Reasoning Externalization for Faithful Large Language Model Narratives of Stock Return Predictions, 2026, 2609.38869. [28] Hypothesis Class Determines Explanation: Why Accurate Models Disagree on Feature Attribution, 2026, 2603.15821. [29] Partial Order in Chaos: Consensus on Feature Attributions in the Rashomon Set, Journal of Machine Learning Research, 2021, 2110.13369. [30] Hall and Kudlyak, The Inexorable Recoveries of US Unemployment, 2020, 10.3386/w28111; later version, The inexorable recoveries of unemployment, Journal of Monetary Economics, 2022, 10.1016/j.jmoneco.2022.06.003. [31] Explanation Multiplicity in SHAP: Characterization and Assessment, 2026, 2601.12654. [32] Sobczak, Keleşoğlu and Domańska, Knowledge-Graph-Grounded Multimodal Explanations for Trustworthy Time-Series Forecasting in DevOps Systems, CEUR Workshop Proceedings 4318, paper 2. [33] Lukassen et al., From XAI to Stories: A Factorial Study of LLM-Generated Explanation Quality, 2026, 2601.02224.
