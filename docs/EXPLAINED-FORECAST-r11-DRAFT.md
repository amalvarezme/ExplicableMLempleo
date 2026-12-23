# An explained forecast of unemployment for 28 economies

Draft of revision r11, 2026-12-23. It changes r10 in three points: the own history is opened in three parts, the independence of the parts from the attribution method is stated, and the figure becomes two linked local biplots. Not published.

## Question

Can unemployment in 28 economies be forecast over four quarters as what its own history says plus one reason for each other labour input, without losing accuracy, and what can those reasons be trusted for?

An accurate model explained afterwards has no contribution of its own for an input: what the input adds depends on which others are present. A forecaster that is a sum by input removes that ambiguity. It does not say whether its reasons deserve trust. Three signs are commonly taken for trust: the reasons save error, other accurate models share them, and they repeat over time. This proposal builds the sum and submits each sign to a control that a useless explanation would also have to face.

**Contribution claimed.** An empirical one. (i) A block-additive combination, whose black-box members see only the past of the target, has an error over the path within 0.02 points of the best unrestricted combination, with economies resampled, and splits every forecast exactly. (ii) The signs of trust are set against size, own history and untrained responses. Two of them turn out to be weak here: the profile of an economy repeats after years, and accurate models agree on it, but untrained responses to the same series do the same. What exceeds that control is reported as learned, and nothing else is.

**What changes in the reading.** Between inputs the parts do not depend on the attribution method, since integrated gradients and Shapley values are the same for a sum [8]. The own history, which holds most of the forecast, is opened in level, changes of the last year and older changes. That split is an attribution and is reported as such.

**What is known.** Block-additive models, and good accuracy with them for inflation [1, 2]; the equality between their parts and Shapley values [4]; the split of the error saved for any model, with a score of accordance between importance and accuracy [3]; reporting only what all good models agree on [5], and agreement as a sign of reliability in simulations [6]; comparing explanations with those of an untrained model, for images [7]. What is left is this panel and path, and the control of repeated and shared profiles with untrained responses in a forecast. That explanation methods disagree on one model is documented [9], and so is their equality on additive models [8]. The searches were short.

**Who uses it.** An analyst who has to say why the forecast of a country moves, or why two countries differ, and needs reasons that add up to the number.

## Problem tree

**Central problem.** Low traceability of accurate multi-quarter unemployment forecasts to the labour inputs that move them in each of 28 economies. It is measured for one forecaster by the joint share (6) and between equally accurate forecasters by the reasons they share at a date (7) and for an economy (9).

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | Accurate forecasters join their labour inputs, so the contribution of one depends on which others are present. | Joint share by horizon 0.56 to 0.79 in the mean of the unrestricted families: 0.33 to 0.46 in the trees, 0.33 to 0.41 in the transformer and 1.16 to 1.37 in the tabular model. On one unrestricted model two attribution methods name the same first input in 0.58 to 0.90 of the cases |
| DC2 | Forecasters of similar accuracy give different reasons for the same date. | Correlation between the parts of three exact sums, third member alone: youth 0.48 to 0.81, education 0.44 to 0.88, employment 0.01 to 0.60 |
| DC3 | Panel averages hide which labour inputs move the forecast of each economy. | Among the five inputs the leading one differs: youth in Finland and Sweden, education in Greece and North Macedonia |

| Id | Effect | From |
|---|---|---|
| EF1 | The reasons given for a forecast can change with the inputs taken as present. | DC1 |
| EF2 | An analyst can act on a reason that another equally accurate forecaster would not give. | DC2 |
| EF3 | Two economies with the same forecast can be read as alike when different inputs move them. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Forecast as a sum | DC1 | Builds the forecast from its own history, opened in three parts, and one part per input, and measures what the restriction costs and what the parts add | H1, H2, H6, H7 |
| P2 Reasons at a date | DC2 | Separates the reasons that three exact sums share and sets them against outcomes and size | H3 |
| P3 Reasons of an economy | DC3 | Compares the profile of each economy across periods and forecasters with that of untrained responses, and contrasts pairs | H4, H5 |

- **H1. No loss of accuracy.** The mean absolute error of the exact forecaster over the four-quarter path is less than 0.02 points above that of the mean of the same families without the restriction.
- **H2. The inputs add.** That error is lower than the error of the two members that see the total rate only.
- **H3. Shared reasons hold.** On average over the four horizons, the parts to which three exact sums give the same sign save more squared error than other parts of the same input and size.
- **H4. Profiles repeat because of what was learned.** What is particular to the profile of an economy among the five inputs repeats in distant years more than in 95% of untrained responses to the same series.
- **H5. Something learned is shared.** After removing the profile that untrained responses give, three exact sums still give an economy the same profile more than economies relabelled within their region.
- **H6. The own history saves error.** Level, last-year changes and older changes each save squared error, with economies and years resampled, and more than 95% of untrained non-linear responses of the same size.
- **H7. The level takes over.** The weight of the level against the last-year changes grows between one and four quarters ahead in each of the three members.

## 1. Forecast as a sum

Let $u_{i,t}$ be the unemployment rate of economy $i$ in quarter $t$. The target is its change over the next four quarters, $y_{i,t,h}=u_{i,t+h}-u_{i,t}$ with $h\in\{1,2,3,4\}$. The input holds eight quarters of $J=6$ groups of series, $\mathbf{X}=(\mathbf{x}^{(1)},\dots,\mathbf{x}^{(6)})$: total, youth, education, participation, employment and long-term unemployment. The context $\mathbf{c}$ holds region, quarter, survey breaks and the usual size of the changes of the economy; the transformer also knows which economy it is. The forecaster averages three members, trained on targets dated before the year of the origin:

$$
f_h(\mathbf{X},\mathbf{c})=\frac{1}{3}\Big[f^{\mathrm{tab}}_h(\mathbf{x}^{(1)},\mathbf{c})+f^{\mathrm{att}}_h(\mathbf{x}^{(1)},\mathbf{c})+\sum_{j=1}^{J}s_{j,h}(\mathbf{x}^{(j)},\mathbf{c})\Big].
\tag{1}
$$

The first is a tabular foundation model and the second a transformer; both see the past of the target only. The third is a set of boosted trees in which a path may use one group and the context, and no path joins two groups. Given the context, (1) is a sum of one function per group, $f_h=\sum_jF_{j,h}(\mathbf{x}^{(j)},\mathbf{c})$: a block-additive model [1] in which one block holds two black boxes.

**Parts.** With $R=16$ past origins of the same quarter whose first target was known when the models were trained,

$$
\phi_{j,h}=F_{j,h}(\mathbf{x}^{(j)}_{i,t},\mathbf{c}_{i,t})-\frac{1}{R}\sum_{r=1}^{R}F_{j,h}(\mathbf{x}^{(j)}_{r},\mathbf{c}_{i,t}).
\tag{2}
$$

What an input adds is the same in every order, so (2) is also its Shapley value with the context held fixed [4], and no set of inputs is enumerated. With the base $b_h$, the mean forecast over those past origins, the report of a case is

$$
f_h=o_h+\sum_{j=2}^{J}\phi_{j,h},\qquad o_h=b_h+\phi_{1,h}.
\tag{3}
$$

The own-history term $o_h$ is what the forecaster says with the total rate of the case and the other inputs as in those past origins of the panel. It joins the base to the part of the total because the base alone is a poor forecast. By design the five inputs enter one member of three, so the forecaster limits their weight; what it reads is their relative weight. The parts describe the forecaster and are not causes.

**The parts do not depend on the method.** The path attribution, or integrated gradients, of a group is, for a differentiable forecaster $g$,

$$
\psi_{j}=\frac{1}{R}\sum_{r=1}^{R}\int_0^1\nabla_{j}\,g\big(\mathbf{X}_r+\alpha(\mathbf{X}-\mathbf{X}_r),\mathbf{c}\big)^{\top}\big(\mathbf{x}^{(j)}-\mathbf{x}^{(j)}_{r}\big)\,d\alpha .
\tag{4}
$$

For (1) the integrand depends on group $j$ alone, so $\psi_{j}=\phi_{j}$ [8]; for trees the integral is a sum of steps, with the same result. For an unrestricted forecaster the two differ. What still depends on a choice is the set of past origins.

**The own history opened.** The window of the total rate is written as its last value plus the changes to it, and split in $\mathcal{M}=\{\text{level},\text{last year},\text{older}\}$: the last value, the changes over the last four quarters and those before. With $w(S)$ the mean of $F_{1,h}$ over the past origins when the pieces in $S$ are those of the case,

$$
\phi_{1,h}=\sum_{m\in\mathcal{M}}\phi_{1m,h},\qquad \phi_{1m,h}=\sum_{S\subseteq\mathcal{M}\setminus\{m\}}\frac{|S|!\,(2-|S|)!}{3!}\big[w(S\cup\{m\})-w(S)\big].
\tag{5}
$$

The forecast is then the base plus eight parts. Five are exact and three are an attribution, because the two black boxes may join level and changes; (4) is computed as a check on the transformer.

**What the restriction gives up.** For an unrestricted forecaster $g$ with value $v(S)$ of a set $S$ of groups, the others replaced by those of the past origins, the joint share is the size of what no sum of single inputs explains over the size of the movement. It is zero for (1) by construction and passes one when the single effects miss the forecast by more than it moves:

$$
\Lambda=\overline{\Big|g-v(\varnothing)-\sum_j\big[v(\{j\})-v(\varnothing)\big]\Big|}\Big/\overline{\big|g-v(\varnothing)\big|}.
\tag{6}
$$

Bars average the cases of each economy and then economies with equal weight.

## 2. Reasons at a date

The third member of (1) can be any sum by group. Let $\phi^{(1)},\phi^{(2)},\phi^{(3)}$ be the parts with trees by group, with a ridge regression and with trees in which every lag enters alone. For $j>1$ a reason is shared when

$$
\operatorname{sign}\phi^{(1)}_{j,h}=\operatorname{sign}\phi^{(2)}_{j,h}=\operatorname{sign}\phi^{(3)}_{j,h},
\tag{7}
$$

which is known on the date of the forecast; three unrelated sums would share one reason in four. The squared error saved splits over the parts [3], $g_j=\phi_j[2(y-b)-(f-b)]$. H3 compares $g_j$ between shared and other parts, less the difference expected from their size: the rate of sharing of each part is replaced by that of its input and tenth of size. What the five inputs save beyond own history is

$$
(y-o)^2-(y-f)^2=\Phi\big[2(y-o)-\Phi\big],\qquad \Phi=\sum_{j>1}\phi_j.
\tag{8}
$$

## 3. Reasons of an economy

The profile of an economy over a set of years $\mathcal{Y}$ is the share of each of the five inputs in the mean size of their parts,

$$
\pi_{i,j}(\mathcal{Y})=\overline{|\phi_{i,j}|}\Big/\sum_{k>1}\overline{|\phi_{i,k}|},\qquad j>1,
\tag{9}
$$

centred over economies, $\tilde\pi_{i,j}$. The correlation of $\tilde\pi$ over all pairs $(i,j)$ measures how far profiles repeat between two periods and how far two forecasters share them.

**Untrained responses.** A part follows its series, and series have a lasting behaviour, so a profile can repeat without anything having been learned. The control draws responses at random, the same for all economies,

$$
\phi^{(0)}_{j}=\kappa_j\,\mathbf{w}_j^{\top}\Big(\mathbf{z}^{(j)}_{i,t}-\frac{1}{R}\sum_r\mathbf{z}^{(j)}_r\Big),\qquad \mathbf{w}_j\sim\mathcal{N}(\mathbf{0},\mathbf{I}),
\tag{10}
$$

with $\mathbf{z}^{(j)}$ the features the third member sees and $\kappa_j$ the constant that gives the input its trained mean size in the panel. Two hundred draws give the distribution against which H4 is read. For H5 the mean untrained profile is removed by regression, apart for each input, and economies are relabelled within their region.

For two economies at the same origin the difference of their forecasts adds up as well,

$$
f_a-f_{a'}=(o_a-o_{a'})+\sum_{j>1}\big(\phi_{a,j}-\phi_{a',j}\big),
\tag{11}
$$

with the three pieces of (5) inside the own-history term.

**Two linked local biplots.** The cases of one origin are drawn twice, with the block $B$ of the three own-history parts and with the block of the five inputs:

$$
a^{B}_i=\sum_{j\in B}\phi_{i,j},\qquad e^{B}_i=\mathbf{d}_B^{\top}\big(\boldsymbol{\phi}^{B}_i-\bar{\boldsymbol{\phi}}^{B}\big),
\tag{12}
$$

where $\mathbf{d}_B$ is the direction that keeps most of what $a^{B}$ leaves unexplained. The two horizontals add up to the forecast without its base. The contrast (11) goes beside them, because the short axes are not read on the planes. Dated reports stand as documented context; they validate nothing.

## 4. Evidence so far

Exploratory: every outcome had been used before. The form of (1) was chosen after seeing that the additive trees lose nothing, and rule (7) after seeing how far the sums agree. The opened history was read on third-quarter origins, and the rule of H6 was fixed before its run; the shift of H7 had been seen in its mean sizes. The control (10) and the wording of H4 and H5 come from the review; the threshold of H4 was fixed before its own run. Brackets are 95% intervals over economies; "both" resamples economies and years together. All quarters of 2012-2025 unless a period is given.

| Mean absolute error | One quarter | Two | Three | Four | Path |
|---|---|---|---|---|---|
| Exact forecaster, 2012-2021 | 0.458 | 0.639 | 0.780 | 0.914 | 0.698 |
| Own-history term | 0.475 | 0.646 | 0.784 | 0.921 | 0.707 |
| Two members on the total only | 0.461 | 0.640 | 0.782 | 0.935 | 0.705 |
| Mean of the unrestricted families | 0.464 | 0.637 | 0.788 | 0.911 | 0.701 |
| Exact forecaster, 2022-2025 | 0.310 | 0.395 | 0.449 | 0.490 | 0.417 |
| Own-history term | 0.310 | 0.396 | 0.447 | 0.492 | 0.418 |
| Two members on the total only | 0.316 | 0.406 | 0.460 | 0.511 | 0.429 |
| Mean of the unrestricted families | 0.311 | 0.395 | 0.448 | 0.504 | 0.420 |

Path errors use the origins with four outcomes. Against no change the gain is established at one, two and three quarters in both periods with both resampled, and at four in neither. Against SARIMA it is established over the path over economies in both periods, and not with both resampled.

| Hypothesis | Observed | Reading |
|---|---|---|
| H1 | -0.003 [-0.015, 0.008], both [-0.022, 0.015], in 2012-2021; -0.003 [-0.016, 0.011], both [-0.025, 0.022], in 2022-2025 | Holds over economies; with both resampled the later period passes the margin by 0.002 |
| H2 | -0.009 [-0.016, -0.001], both [-0.021, 0.002] | **Not firm.** Holds over economies and not with years resampled |
| H3 | 0.007 [0.000, 0.015], both [-0.005, 0.019]; 0.004 to 0.006 with four other draws of past origins | **Not established.** The largest value is at two quarters, 0.016, both [0.000, 0.033] |
| H4 | 0.53, 0.53, 0.52 and 0.42 by horizon; untrained responses give a median of 0.57, 0.56, 0.54 and 0.48, and 0.64, 0.59, 0.55 and 0.65 of them repeat at least as much | **Rejected.** The repetition comes from the series |
| H5 | Before the control the sums agree by 0.51 to 0.83, and untrained pairs by 0.71 to 0.73 in the median. After it, 0.24 to 0.56, 0.47 to 0.60, 0.45 to 0.65 and 0.40 to 0.76 by horizon, p 0.02 or less | **Holds after the control**, exploratory. The sums learn from the same data, so sharing is not proof of truth |
| H6 | Share of the squared error saved, mean of horizons: level 0.070, both [-0.012, 0.174]; last year 0.041, both [-0.172, 0.187]; older 0.022, both [-0.012, 0.058]. Untrained responses that save as much: 0.14, 0.01 and 0.02 | **Not established.** The last-year and older parts exceed the untrained ones, but no saving is firm with years resampled. The level saves at three quarters, 0.123 [0.024, 0.255], and four, 0.187 [0.036, 0.394] |
| H7 | Share of the level against the last year: 0.38, 0.46, 0.53 and 0.66 by horizon. From one to four quarters it grows by 0.29, both [0.21, 0.36]; tabular 0.36, transformer 0.17, trees 0.40, all above zero | **Holds**, exploratory. It describes the forecaster |

**What the explanation says.** Among the five inputs, youth carries most of the movement one and two quarters ahead (0.35 and 0.36) and education three and four quarters ahead (0.37 and 0.45). Some economies depart from that in both periods and in the three sums: Finland towards youth at one to three quarters and Sweden at all four, Greece and North Macedonia towards education at all four, Turkey towards participation at all four and Italy at two to four. By H4 this tells which series move in those economies as seen by the forecaster; it is a description, useful to contrast two countries, and not a finding on how each economy works. Trees that also know the name of the economy have the same error (0.001 [-0.002, 0.005]) and nearly the same profiles (0.79 to 0.88).

**What the own history says.** Its mean parts at one and four quarters are 0.06 and 0.36 points for the level, 0.13 and 0.17 for the last year and 0.04 and 0.10 for the older changes, against 0.05 and 0.13 for the five inputs together. In the transformer (4) and (5) correlate by 0.96 to 0.97 for the level, 0.87 to 0.96 for the last year and 0.52 to 0.78 for the older changes, on which the three members agree by 0.25 to 0.60. The older part is the one to trust least.

**What the planes keep.** Averaged over origins, two planes keep more of each input than one plane of eight parts: one quarter ahead, youth 0.97 against 0.43 and education 0.83 against 0.36. Participation stays at 0.14 to 0.28 and is read in the contrast.

**What the inputs add is small.** Over the own-history term they lower the error at one quarter, by 0.013 [0.004, 0.022], both [0.001, 0.025], and only in the first period. The squared error they save by (8) is not established at any horizon. The explanation tells why the forecast moves; it does not show that following those series improves it.

**Reasons at a date.** Sharing is a weak filter. On targets built from real windows with known parts, shared parts belong to inputs that act more often than other parts of the same size: 0.93 against 0.75 when large, 0.26 against 0.20 when medium; with a product of two inputs in the truth, 0.86 against 0.52 and 0.34 against 0.24. Another draw of past origins changes one label in five.

**Which sum.** With a ridge as third member the path error does not differ (-0.005 [-0.016, 0.004] and 0.005 [-0.005, 0.014] in the two periods); with single lags the trees by group are worse in 2022-2025, by 0.007 [0.002, 0.013]. The trees by group stay because they were fixed first.

**Against explaining afterwards.** On known targets the exact parts and the Shapley values of unrestricted trees recover the truth equally well. The gain of (1) is that nothing depends on the order of the inputs, not that its parts are closer to the truth. When the truth has a product of two inputs, the additive trees forecast worse, by 0.025 [0.006, 0.045] of the signal.

## 5. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | The control (10) with non-linear untrained responses and with members trained on exchanged outcomes | H4, H5 | Local, minutes |
| X2 | The opened history on the origins of every quarter | H6, H7 | Local, about half an hour |
| X3 | Freeze models, past origins, code and rules before 2027 and read once the outcomes of origins from 2026Q3 | H1 to H7 | First outcomes from 2026Q4, four quarters ahead in late 2027 |
| X4 | Reading task: analysts say why two economies differ, with the planes (12) and the contrast (11), and with Shapley values computed afterwards | Use | Needs people |

## 6. Scope

Data are the latest vintage, not what was published at each date. No difference between regions is claimed. Some series are missing for five economies in part of the period, among them the long-term rate of North Macedonia and Peru throughout one of them, which raises the share of their other inputs. The six inputs stay by decision of the author. The analogies with prototypes leave the centre. Their mathematics (Equations 1 to 42 of revision r09), protocol and declared results stand as published there, and the paper keeps them as a shortened section.

## References

[1] Buckmann and Potjagailo, Infusing economically motivated structure into machine learning methods, Bank of England Staff Working Paper 1,144, 2025. [2] Blockwise Boosted Inflation, Bank of England Staff Working Paper 1,143, 2025. [3] Borup et al., The Anatomy of Out-of-Sample Forecasting Accuracy, 2022, 10.29338/wp2022-16. [4] Bordt and von Luxburg, From Shapley Values to Generalized Additive Models and back, AISTATS 2023, 2209.04012. [5] Laberge et al., Partial Order in Chaos: Consensus on Feature Attributions in the Rashomon Set, JMLR 2023, 2110.13369. [6] From Model Explanation to Data Misinterpretation, 2024, 2408.16987. [7] Adebayo et al., Sanity Checks for Saliency Maps, NeurIPS 2018, 1810.03292. [8] Comparing Baseline Shapley and Integrated Gradients for Local Explanation: Some Additional Insights, 2022, 2208.06096. [9] The Disagreement Problem in Explainable Machine Learning: A Practitioner's Perspective, 2022, 2202.01602.
