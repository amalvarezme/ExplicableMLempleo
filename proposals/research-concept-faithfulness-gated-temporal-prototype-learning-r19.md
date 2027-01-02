<!-- proposal-workspace:artifact:v1 -->
# Hybrid Unemployment Forecasting and Explainability with Evidence from Public Reports

## Question

Why does the forecast of unemployment of an economy rise or fall, which inputs move it, do two methods and two models agree on the reason, and did a public report see the same movement?

This revision states the study as the paper reports it. It replaces the forecaster of six labour inputs of r18 with PTAH, which reads up to 26 series, and names the explanation DLEA.

**Contribution claimed.** The contribution is a way of explaining a forecast with evidence from inside and outside the model, and its test over 28 economies and 480 cases.

- **PTAH**, the Pooled Tree–Attention Hybrid, is the mean of boosted trees and a transformer. One model serves all the economies, reads up to 26 series on the labor market, activity, prices, expectations and institutions, and works where some of them are missing. Each forecast has an interval calibrated with past errors.
- **DLEA**, Document-Linked Evidence and Attribution, divides each forecast among the inputs and, inside each one, into its level, its last year and its older changes. Shapley values set the amount, integrated gradients confirm the sign and date it, and a verbatim quote of a public report, or a recorded silence, says whether an institution saw the movement.

**What it does not claim.** PTAH is the forecaster built for the explanation and is not offered as more accurate than the best ones. The reasons explain the forecast, not the causes of unemployment. A report documents how an input moved; it does not validate the size or the sign of a part.

**What is known.** The closest works:

| Work | What it does | What differs here |
|---|---|---|
| Companion study, PSANH [1] | Forecasts the same 28 economies and divides each forecast among nine groups | Level apart from movement, a second method and a second model for each sign, and a dated document |
| Buckmann and Joseph [2, 3] | Explains forecasts of unemployment in one country with Shapley values | A panel of economies and evidence from outside the model |
| Insight generation from time series [4] | Writes explanations from factors and retrieved news | No text is written: each reason receives a verbatim quote or a silence |
| Reasoning externalization for narratives [5] | Checks each claim of a narrative against the attributions behind it | The evidence is an outside report |
| Partial order [6] and hypothesis class [7] | Show what good models share, and that the class of the model changes the attributions | The agreement of two classes marks each reason and is tested against size |
| Recoveries of unemployment [8] | Show that unemployment falls by a stable share of its level | That fact is not claimed. The reading of the forecaster is |

**Who uses it.** An analyst who follows many economies, has to say why a forecast moves or why two countries differ, and must tell a reason with evidence from one that only the forecaster gives. Whether the display helps analysts has not been tested.

## Problem tree

**Central problem.** Low traceability of multi-quarter unemployment forecasts to the inputs that move them and to published evidence, in each of 28 economies.

| Id | Direct cause | Evidence |
|---|---|---|
| DC1 | Each explanation method and each model divides the same forecast in its own way. | Four quarters ahead, two methods give one sign in both members to 0.50 of the last-year reasons. The rank correlation by group between the parts of the two members is 0.38 |
| DC2 | One number for each input mixes where the economy stands with what moved lately. | Between 0.16 and 0.44 of the size of the parts cancels inside an input. Level and last year have opposite signs in 0.47 of the cases |
| DC3 | The reasons of a forecast are given without the documents published about each economy. | With one report for each case, a sentence describes the movement behind 591 of 9,120 pairs of case and input, 0.13 of the last-year weight |

| Id | Effect | From |
|---|---|---|
| EF1 | The reason given for a forecast depends on how it was computed. | DC1 |
| EF2 | Opposite movements inside one input cancel, and its relation with the forecast stays hidden. | DC2 |
| EF3 | An analyst cannot tell a documented reason from one that only the forecaster gives. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Confirmed reasons in a two-model hybrid | DC1 | Forecasts with trees and a transformer, divides the forecast with Shapley values, and marks a reason when integrated gradients and both members give it one sign | H1, H2 |
| P2 Level and movement | DC2 | Separates level, last-year changes and older changes of each input and reads their relation with the forecast over the panel | H3 |
| P3 Documented reasons | DC3 | Gives each last-year part the quote, document, date and quarters of the report that saw the movement behind it, or a recorded silence | H4, H5 |

- **H1. Accurate enough to be explained.** Over four quarters, no paired test separates PTAH from the best of the other forecasters.
- **H2. Confirmed reasons are more stable.** Reasons that two methods confirm in both members keep their sign under other choices of the explanation more often than other reasons of equal size.
- **H3. A high level lowers the forecast and a recent rise raises it.** A high level of total unemployment lowers the forecast and a rise of it during the last year raises it, in each of the two members.
- **H4. PTAH favors documented movements.** The weights of PTAH fall on the movements that the report of the economy documents more than weights made only from the size of each change do.
- **H5. Reports match their own economy more often than others.** The observed statements of the report of an economy match its data more often than the statements on the same input in the reports of other economies of the year do.

Where each one stands is in Section 4. H1, H2 and H5 hold with the limits given there, H3 holds over the panel and not for the level inside one economy, and H4 is not established with observed sentences.

## 1. The forecaster and its exact parts

**Forecaster.** PTAH forecasts the change of the unemployment rate one to four quarters ahead from the last eight quarters,

$$
f_h(\mathbf X,\mathbf c)=\tfrac12\left[f^{\mathrm{tree}}_h(\mathbf X,\mathbf c)+f^{\mathrm{att}}_h(\mathbf X,\mathbf c)\right],\qquad h\in\{1,2,3,4\}.
\tag{1}
$$

The first member adds 200 regression trees for each horizon. The second is a transformer in the design of TimeXer [9]: five tokens hold the recent path of the total rate, each of the other 25 series is one token, and the four horizons leave the model at once. It is the mean of three networks. Both members are trained on all the economies, and the models are trained again for each year with the targets known by then. Two more fits give the 5% and 95% limits of an interval, corrected with past errors by horizon and group of economies.

**Parts.** The inputs are played as a nested game: eight groups, the inputs of a group, and three pieces of each input, the level, the last four changes and the older ones. With $v_j(S,K,T)$ the mean forecast when the groups in $S$, the inputs $K$ of the same group $g$ and the pieces $T$ of input $j$ are those of the case, and everything else comes from 64 past origins,

$$
\phi_{jm}=\sum_{S\not\ni g}\omega_S\sum_{K\subseteq g\setminus\{j\}}\omega_K\sum_{T\subseteq W\setminus\{m\}}\omega_T\left[v_j(S,K,T\cup\{m\})-v_j(S,K,T)\right],
\tag{2}
$$

where each $\omega$ is the Shapley weight of its level. All the sets are evaluated, so the parts have no sampling error over those origins and add up to the forecast,

$$
f=b+\sum_{j=1}^{J}\sum_{m\in W}\phi_{jm},
\tag{3}
$$

with $b$ the mean forecast when all the inputs come from the past origins. The part of PTAH is the mean of the parts of its two members.

**Second method.** Integrated gradients follow the straight line from each past origin to the case. Over the entries $E_{jm}$ of piece $m$,

$$
\psi_{jm}=\frac1R\sum_{r=1}^{R}\sum_{e\in E_{jm}}\left(z_e-z^{(r)}_e\right)\int_0^1\frac{\partial f}{\partial z_e}\left(\mathbf z^{(r)}+\alpha(\mathbf z-\mathbf z^{(r)})\right)d\alpha .
\tag{4}
$$

It divides the same distance $f-b$ into the same pieces. In the trees, which have no gradient, the line is walked in 16 steps. A reason is confirmed when both methods give it one sign in both members,

$$
\operatorname{sign}\phi^{\mathrm{tree}}_{jm}=\operatorname{sign}\phi^{\mathrm{att}}_{jm}=\operatorname{sign}\psi^{\mathrm{tree}}_{jm}=\operatorname{sign}\psi^{\mathrm{att}}_{jm}.
\tag{5}
$$

The amount shown is always the Shapley part. The two methods are never averaged. The path also dates it: with $\phi^{\mathrm{ly}}_j$ the last-year part and $\psi_{js}$ the path part of the change of quarter $s$, the amount placed there is

$$
\phi_{js}=\psi_{js}+\left(\phi^{\mathrm{ly}}_{j}-\sum_{l=4}^{7}\psi_{jl}\right)\frac{|\psi_{js}|}{\sum_{l=4}^{7}|\psi_{jl}|}.
\tag{6}
$$

**Inner readings.** Two readings accompany the parts. The precedents are the past cases that each member finds closest, by shared leaves in the trees and by similar tokens in the transformer. The share of attention says where the transformer looks, without sign or amount.

## 2. Relations with the inputs

A relation is the slope of a part on the quantity behind it, the level of the input or its change over the last year, in standard deviations of the panel,

$$
\beta^{k}_{jm,h}=\frac{\operatorname{Cov}(\phi^{k}_{jm,h},z_{jm})}{\operatorname{Var}(z_{jm})},\qquad k\in\{\mathrm{tree},\mathrm{att}\}.
\tag{7}
$$

It is clear in both members when

$$
\operatorname{sign}\beta^{\mathrm{tree}}_{jm,h}=\operatorname{sign}\beta^{\mathrm{att}}_{jm,h},\qquad 0\notin I(\beta^{\mathrm{tree}}_{jm,h})\cup I(\beta^{\mathrm{att}}_{jm,h}),
\tag{8}
$$

and firm when that holds with the mean of the four draws of past origins, with each draw alone, with a replacement taken from the past origins most similar to the case, and with the origins of the four quarters of the year once the season is removed. What the forecaster expects is read on the whole forecast, since unemployment rates that move together share the credit in a way that depends on the model.

## 3. Documented reasons

The document is fixed by economy and year before any model is called. Three language models of different providers read the same text with the same form, without the data, the forecast or the parts, and each returns for each input a direction, its quarters, whether it is observed or an estimate, and a passage copied word for word. A program checks that the passage is in the text and counts its quarters inside the last year. A direction $s_{ij}$ needs two of the three readers.

A reason is documented when the direction of observed sentences is that of the data, $s_{ij}=d^{\circ}_{ij}$, over at least two of the four quarters. The documented share of the last-year weight of a case is

$$
D_i=\sum_{j=1}^{J}w_{ij}\,\mathbf 1\left[s_{ij}=d^{\circ}_{ij},\ n_{ij}\ge 2\right],\qquad w_{ij}=\frac{|\phi_{i,j,\mathrm{ly}}|}{\sum_{l}|\phi_{i,l,\mathrm{ly}}|}.
\tag{9}
$$

The advantage of a report is how often its statement matches the data of its own economy, less how often the statements of the reports of other economies of the year do. Each last-year reason ends with one of four grades: confirmed and documented, confirmed only, documented only, or open.

**Two economies.** The difference of their forecasts is divided into the same parts, each with its evidence,

$$
f_i-f_{i'}=(b_i-b_{i'})+\sum_{j=1}^{J}\sum_{m\in W}\left(\phi_{i,jm}-\phi_{i',jm}\right).
\tag{10}
$$

**All the economies.** UMAP places the cases so that those explained alike are near, and K-means divides the layout into clusters. Each cluster $c$ has a biplot of its own. With $\mathbf v_{jc}$ the loadings of input $j$ on its first two principal components, $\boldsymbol\tau_i$ the scores and $\mathbf p_i$ the place of case $i$, the arrow of the input starts at the center of the cluster and is

$$
\mathbf r_{jc}=\mathbf A_c^{\top}\mathbf v_{jc},\qquad (\mathbf A_c,\mathbf t_c)=\operatorname*{arg\,min}_{\mathbf A,\mathbf t}\sum_{i\in c}\left\|\mathbf p_i-\mathbf A^{\top}\boldsymbol\tau_i-\mathbf t\right\|^2 .
\tag{11}
$$

Directions are read only inside a cluster. A heat map gives the exact parts.

## 4. Evidence so far

Intervals are at 95%. "Established" means that the interval excludes zero.

| Hypothesis | Result | Where it stands |
|---|---|---|
| H1 | Error over the path in 2023–2025: PTAH 0.401 points, PSANH 0.416, TabICLv2 0.429. Paired tests do not separate PTAH from PSANH, SARIMA, TabICLv2 or Chronos-2 | Holds. PTAH is among the most accurate of twelve, not the most accurate. When the others read only the 18 labor series, PSANH has 0.399 and TabICLv2 0.408 |
| H2 | Confirmed last-year reasons keep their sign more often than others of equal size, by 0.064 [0.020, 0.110] | Holds. The largest reasons are more stable still, by 0.085 [0.050, 0.122] over the confirmed ones |
| H3 | Both members lower the forecast with a high level and raise it with a recent rise, at every horizon | Holds over the panel. Inside economies the recent rise remains and the level is clear in neither member |
| H4 | Weights of PTAH less weights made from the size of each change: 0.000 [-0.025, 0.026] with observed sentences, 0.040 [0.008, 0.071] when estimates and tables count too | Not established with observed sentences |
| H5 | Own report less the others on labor inputs: 0.220 [0.133, 0.312] over 409 statements | Holds over 2008–2025. For 2022–2025 it is established only with a second report and all the inputs, 0.128 [0.022, 0.228] |

**Accuracy.** At one quarter TabICLv2 has the lowest mean error, 0.290 points, and PTAH the second, 0.299. Over the paths up to 2022 PSANH and TabICLv2 were nominally ahead of PTAH. The eight series on activity, prices, expectations and institutions brought no established gain: the error over the path changes by -0.049 [-0.113, 0.015] over the origins of 2012–2021 and by -0.002 [-0.047, 0.051] over those of 2022–2025. They were adopted because theory names them and an explanation can only speak of what the model reads. The last-year reasons of the first six labor inputs are less stable with them, 0.52 against 0.61.

**Relations.** Of 152 relations, 37 are firm and all of them lower the forecast. They include the level of unemployment by education and of economic sentiment at every horizon, and a rise of sentiment and of vacancies. With intervals that hold for all the relations at once, five are clear. Eleven hold in every forecaster explained over the years that reads the input. The relations of GDP are not firm when its figure arrives one quarter late.

**A high rate, usual or recent.** The level parts do not tell a rate that is usually high from one that has just risen: one point more lowers the forecast by 0.040 and 0.039 points. Lowering the past growth of GDP by 2 points raises the forecast by 0.044 points at one quarter and 0.032 at four, in the direction of Okun's law and between an eighth and a quarter of the size seen in the panel.

## 5. Evidence on the documents

| Reading | Result |
|---|---|
| Documented reasons with one report | 591 of 9,120, in 315 of 480 cases, 0.13 of the last-year weight |
| With a second report, in 433 cases | 965, in 411 cases, 0.20 of the weight |
| Confirmed and documented, one report | 339 reasons |
| Own report against a guess from the commonest movement of the year | 0.151 [0.028, 0.277]; 0.254 [0.048, 0.431] in ECLAC and national reports, 0.074 [-0.055, 0.215] in those of the European Commission |
| GDP and prices | 0.151 [0.078, 0.221]; established for prices and not for GDP |
| The last six inputs | 0.093 [-0.083, 0.264], not established |
| Quotes that name a cause of the movement | 265 of 591 |

Prices and employment have 127 documented reasons each, total unemployment 116, GDP 105 and sentiment 39. The reports almost never speak of youth or long-term unemployment, and never of the unemployment of people with low education, although both members rely on it. One author read 100 quotes, and that check did not reach the condition set beforehand, since the passages shown often left the country unnamed.

## 6. Experiments owed

| Id | Experiment | Tests | State |
|---|---|---|---|
| X6 | Several independent people check the quotes and see the title of the chapter beside each passage | H5 | The rows are prepared; the reading is pending |
| X4 | Reading task: analysts say why two economies differ, with and without documented reasons | Use | Needs people |
| X7 | The data known at each date in place of the revised ones, in the forecaster and in the contrast with the reports | H1, H5 | Not started |
| X8 | TabICLv2 explained at more origins than one | H2 | Not started |
| X1 | Reports of economies outside the panel, with the rule fixed before reading | H5 | Not started |

## 7. Scope

The parts explain the forecaster and not the economy. They hold for 64 past origins, for one way of replacing an input and for the inputs that the model reads. About three in ten confirmed last-year reasons still change sign under other choices. The relations belong to the policies and institutions under which the data arose, as job retention in Europe in 2020 shows, and are not levers of policy. The study is exploratory: the data and the reports were also used to design the method, and the held-out years were known when the comparison was made. The panel is the revised one. Reports often restate the surveys from which the series are made, so a quote shows that an institution published the movement and is not a second measurement of it. Only 4 of the 1,176 held-out intervals exclude a change of zero, so the forecast serves to rank economies and to read reasons, and rarely gives a safe direction. Averages of methods, layer-wise relevance as a third method and other ways of joining the two members were tried and brought no established gain. The analogies with prototypes of r01 to r09 are a closed line and are not part of the paper.

## References

[1] Manrique-Cabezas, Muñetón-Santa and Álvarez-Meza, Explainable Pooled Hybrid Forecasting of Unemployment, 2026, 2612.42420. [2] Buckmann and Joseph, An Interpretable Machine Learning Workflow with an Application to Economic Forecasting, International Journal of Central Banking 19(4), 2023. [3] Opening the Black Box: Machine Learning Interpretability and Inference Tools with an Application to Economic Forecasting, 2021, 10.1007/978-3-030-66891-4_3. [4] Using LLMs for Explainable, Data-Driven Insight Generation from Time Series, 2026, 2607.18271. [5] Reasoning Externalization for Faithful Large Language Model Narratives of Stock Return Predictions, 2026, 2609.38869. [6] Partial Order in Chaos: Consensus on Feature Attributions in the Rashomon Set, 2021, 2110.13369. [7] Hypothesis Class Determines Explanation, 2026, 2603.15821. [8] Hall and Kudlyak, The inexorable recoveries of unemployment, Journal of Monetary Economics, 2022, 10.1016/j.jmoneco.2022.06.003. [9] TimeXer, 2024, 2402.19072. The paper gives the full list.

[Proposal and literature graph for r19](research-concept-faithfulness-gated-temporal-prototype-learning-r19.graph.html)

The historical guide below supplies background only.

## Paper Guide Reference

### guidance/paper-guide/unemployment-patterns.md

\# Working idea for Smith
Cross-country unemployment series can show similar deterioration, persistence
and recovery despite different national averages, while gaps and survey
changes can create false patterns. We will cluster comparable country–time
windows using classical and compact deep machine learning, then verify
assignments with representative episodes, realistic perturbations and
country/time holdouts so that explanations are faithful to the model.

The study-specific data and forecast ledger must be regenerated independently from public primary sources before use. This historical motivation does not bind a dataset or import an empirical result.
