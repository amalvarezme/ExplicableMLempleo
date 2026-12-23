# What a multi-economy unemployment forecast owes to its inputs

Draft of revision r10, 2026-12-22, third version, after two readings by the judge (`EXPLAINED-FORECAST-r10-REVIEW.md`). Not published: `proposals/` still holds r09, and the author decides whether this draft replaces it. Measurements and code are in `implementations/fg-tpl/FG-TPL/Benchmarks/multi-output-forecasters/`.

## Question

A pooled model forecasts unemployment for the next four quarters in 28 economies from six groups of labour series. Attributions say which inputs carry the forecast. Does the weight of an input tell whether the forecast needs it?

Three quantities are kept apart. **Weight** is how far an input moves the forecast. **Calibration** is whether those movements agree with what happened. **Need** is the error added by training without the input. That weight and predictive value can disagree is known for inflation forecasts [1] and credit scoring [2]; for US unemployment, permutation importance and Shapley values were found broadly in line [3]. No abstract found covers a panel of economies with labour series.

**Who would be misled.** An analyst who decides which labour surveys to follow, or explains a country's forecast, from the weights.

**Contribution claimed.** An empirical one: five labour groups beyond the unemployment rate carry about two thirds of the forecast, yet training without them leaves the error over the path unchanged within 0.02 points, and model families of similar error give those groups between one third and more than four fifths of the weight four quarters ahead. The group Shapley values, the split of the error and the regression test come from earlier work.

## Problem tree

**Central problem.** Low correspondence between the weight of labour inputs in unemployment forecasts and the error those inputs save across 28 economies. It is measured by setting the weight (5) of a set of inputs beside the error that training without it adds (9); X3 gives one pair for each group and so a rank correlation.

| Id | Direct cause | Evidence so far |
|---|---|---|
| DC1 | The forecaster gives weight to labour inputs whose information it can replace or whose movements it follows too far. | Replaceable over the path; followed too far at four quarters, and sensitive to 2019-2020 |
| DC2 | Model families of similar accuracy assign different weights to the same labour inputs. | 0.84, 0.82 and 0.36 for errors of 0.729, 0.722 and 0.734 |
| DC3 | Panel averages hide a saving of error concentrated in a few economies. | Greece, North Macedonia and Serbia; seen after the values |

| Id | Effect | From |
|---|---|---|
| EF1 | An analyst can keep or drop a labour series for its weight and not for its need. | DC1, DC2 |
| EF2 | A comparison of two economies by input can change with the model family behind the forecast. | DC2 |
| EF3 | A summary of the panel can misstate which inputs help one economy. | DC3 |

## Pillars and hypotheses

| Pillar | Answers | What it does | Hypotheses |
|---|---|---|---|
| P1 Weight against need | DC1 | Compares the contributions of each group with their calibration and with training without the group | H1, H2 |
| P2 Agreement between families | DC2 | Compares the weights of three families on the same cases | H3 |
| P3 Economies | DC3 | Follows profiles and savings by economy across distant years | H4, H5 |

- **H1.** The groups other than total unemployment make more than half of the contributions, and training without them raises the mean absolute error over the four-quarter path by less than 0.02 points.
- **H2.** Four quarters ahead, the joint slope of the outcome on the contributions of those groups is below one, and their shortfall is below zero.
- **H3.** The range of the weight (5) of the same groups is wider between model families than between seeds or backgrounds of any one family.
- **H4.** What is particular to the weight profile of an economy repeats in distant years more than among relabelled economies.
- **H5.** The squared error saved by those groups in Greece, North Macedonia and Serbia exceeds that of the other 25 economies on origins not used so far.

The accuracy of the forecaster is a condition and not a hypothesis: explaining it makes most sense where it beats simple rules, which is one to three quarters ahead. H2 to H5 were studied four quarters ahead, the horizon fixed before computing any contribution, where that gain is not established; X1 must repeat them at every horizon. The local biplot and the dated reports illustrate and document the contrasts between economies; they test nothing here.

## 1. Forecast

Let $u_{i,t}$ be the unemployment rate of economy $i$ in quarter $t$. The target is its change over the next four quarters,

$$
y_{i,t,h}=u_{i,t+h}-u_{i,t},\qquad h\in\{1,2,3,4\}.
\tag{1}
$$

The input $\mathbf{X}_{i,t}=(\mathbf{x}^{(1)}_{i,t},\dots,\mathbf{x}^{(J)}_{i,t})$ holds eight quarters of $J=6$ groups: total, youth, education, participation, employment and long-term unemployment. The context $\mathbf{c}_{i,t}$ holds economy or region, quarter and survey breaks. The forecaster is the mean of $M=3$ families, a tabular foundation model, boosted trees and a transformer with exogenous inputs, each trained on targets dated before the year of the origin:

$$
f_h(\mathbf{X},\mathbf{c})=\frac{1}{M}\sum_{m=1}^{M}f^{(m)}_h(\mathbf{X},\mathbf{c}).
\tag{2}
$$

## 2. Weight

For a set of groups $S$, the other groups are replaced by whole windows from $R=16$ past third-quarter origins whose first target was known when the models were trained:

$$
v_h(S)=\frac{1}{R}\sum_{r=1}^{R}f_h\big(\mathbf{X}^{(S)}_{i,t},\mathbf{X}^{(\bar S)}_{r},\mathbf{c}_{i,t}\big),\qquad
\phi_{j,h}=\sum_{S\subseteq\{1,\dots,J\}\setminus\{j\}}\frac{|S|!\,(J-|S|-1)!}{J!}\big[v_h(S\cup\{j\})-v_h(S)\big].
\tag{3}
$$

All 64 sets are evaluated, so nothing is sampled except the background. With the base $b_h=v_h(\varnothing)$,

$$
f_h=b_h+\sum_{j=1}^{J}\phi_{j,h}.
\tag{4}
$$

Shapley values are linear in the model, so the contributions of (2) are the mean of those of its members. The base keeps the context of the case and differs by economy. Replacing whole windows of one group while keeping another breaks the dependence between them; the contributions describe the forecaster on such mixtures and are not causes.

Drop the horizon. The weight of a set $A$ of groups in the panel gives every economy the same share, with $n_i$ its number of origins and $N$ the number of economies:

$$
W_A=\frac{\sum_{j\in A}\overline{|\phi_j|}}{\sum_{k}\overline{|\phi_k|}},\qquad
\overline{q}=\frac{1}{N}\sum_{i=1}^{N}\frac{1}{n_i}\sum_{t}q_{i,t}.
\tag{5}
$$

Adding five absolute values against one favours the larger set. The net weight, which lets the members of $A$ offset each other before taking the absolute value, is reported beside it.

The profile of an economy averages the shares of its own cases over a set of years $\mathcal{Y}$, $\pi_{i,j}(\mathcal{Y})$, and is centred over economies, $\tilde\pi_{i,j}$. Two disjoint sets of years give the persistence

$$
\rho=\operatorname{corr}\big(\tilde\pi_{i,j}(\mathcal{Y}_1),\tilde\pi_{i,j}(\mathcal{Y}_2)\big)\quad\text{over all }(i,j),
\tag{6}
$$

read against economies relabelled between the two sets.

## 3. Calibration

The squared error saved against the base splits exactly over given contributions, as Borup et al. show for linear models [1]:

$$
(y-b)^2-(y-f)^2=\sum_{j=1}^{J}g_j,\qquad g_j=\phi_j\big[2(y-b)-(f-b)\big]=\underbrace{\phi_j(f-b)}_{\text{promise}}+\underbrace{2\phi_j(y-f)}_{\text{shortfall}}.
\tag{7}
$$

$g_j$ is the Shapley value of $j$ in the game $w(S)=(y-b)^2-(y-b-\sum_{k\in S}\phi_k)^2$. Adding $j$ to $S$ changes $w$ by $2\phi_j(y-b)-\phi_j^2-2\phi_j\sum_{k\in S}\phi_k$, and in a uniformly random order every other input precedes $j$ with probability one half. This game takes the contributions as given; loss-based importance recomputes the error of $v(S)$ for every set [1, 5], and the two coincide when $v$ is additive in the groups.

The shortfall has mean zero when the errors of the forecast have mean zero and are uncorrelated with $\phi_j$. Below zero it is marginal evidence: a bias, an overshoot on every input or a correlated input also produce it. The joint regression conditions on the total, with $\phi_{\mathrm{tot}}$ its contribution and $\Phi$ the sum of the others [4]:

$$
y-b=\alpha+\beta_{\mathrm{tot}}\,\phi_{\mathrm{tot}}+\beta\,\Phi+\varepsilon.
\tag{8}
$$

With $\alpha=0$ and both slopes equal to one the contributions are right on average; $\beta=0$ means that $\Phi$ carries no signal beyond the total. H2 is tested directly, by $\beta<1$ and by the mean of $2\Phi(y-f)$ below zero. Comparing $\beta$ with $\beta_{\mathrm{tot}}$ is a different question and is not evidence for H2.

## 4. Need

Neither weight nor calibration says what happens without the input, because a model trained without it can recover the same information from the others. Need is measured by training again,

$$
D=\operatorname{MAE}\big(f^{\text{rate only}}\big)-\operatorname{MAE}\big(f^{\text{all}}\big),
\tag{9}
$$

with the mean absolute error averaged over the horizons and then over economies with equal weight. H1 holds when the upper limit of its interval is below 0.02 points. The margin was set after seeing earlier results.

## 5. Contrasts between economies

For two economies with the same origin, (4) splits the difference of their forecasts by input:

$$
f_a-f_{a'}=(b_a-b_{a'})+\sum_{j=1}^{J}\big(\phi_{a,j}-\phi_{a',j}\big).
\tag{10}
$$

One local biplot draws both economies with $\sum_j\phi_j$ as its exact horizontal axis. Beside each stands a second point from the directions that its dated reports state, read by two language models that see neither data nor forecast. The size of each stated direction is the forecaster's own mean past contribution, so the two points are not independent.

## 6. Evidence so far

Exploratory: every outcome had been used before, and all tests of H2 to H5 were added after seeing other results. Intervals resample economies; "both" resamples economies and years together, because shocks are shared. Weights, calibration and profiles use third-quarter origins, of 2012-2024 unless another period is given; $D$ and the condition use all quarters.

**Condition.** Against no change and against SARIMA the forecaster has a lower error at one, two and three quarters in 2012-2021 and in 2022-2025. At four quarters neither gain is established in either period.

| Hypothesis | Observed | Reading |
|---|---|---|
| H1 | Weight 0.63, 0.70, 0.67 and 0.64 by horizon; net weight 0.55, 0.62, 0.58 and 0.55. $D$ over the path 0.003 [-0.011, 0.017] in 2012-2021 and 0.001 [-0.014, 0.018] in 2022-2025 | Holds over the path and at one quarter. By horizon the upper limit passes the margin at two and four quarters in 2012-2021 (0.0201 and 0.032) and at three and four in 2022-2025 (0.031 and 0.023) |
| H2 | $\beta$ -0.04 [-0.36, 0.31], both [-1.00, 0.67]; shortfall -0.30 [-0.48, -0.14], both [-0.66, -0.05] | Holds at four quarters. Without 2019-2020 the slope still does and the shortfall does not. Not established at one, two or three quarters with both resampled |
| H3 | Weight 0.84 in trees, 0.82 in the tabular model, 0.36 in the transformer; by half of the background 0.84 and 0.85, 0.82 and 0.82, 0.37 and 0.38 | Consistent; seeds not compared yet |
| H4 | $\rho$ 0.30 [0.08, 0.49] between 2012-2018 and 2019-2025, p 0.006 | Weak |
| H5 | Saving 1.95, 1.32 and 1.04 against -0.08 in the other 25 | Economies chosen after seeing the values |

By group, four quarters ahead, education saves error (0.15 [0.04, 0.28]) and participation adds it (-0.05 [-0.08, -0.02]). With both resampled the first interval reaches zero, and the saving of education is not established in 2022-2024 (0.06 [-0.03, 0.16]). With third-quarter origins only, the whole forecast has no established saving against its base when years are resampled (0.29 [-0.23, 0.89]). A saving that is not established is therefore not a saving of zero, for any input.

## 7. Experiments owed

| Id | Experiment | Tests | Cost |
|---|---|---|---|
| X1 | Shapley values on all four quarters of every year, storing $v(S)$: four times the cases, and loss-based importance [1, 5] and its agreement score on the same cases | H2, H5 | Local, hours |
| X2 | Weights by seed and by background for each family | H3 | Local, hours |
| X3 | Training again without each group in turn | H1 | Local |
| X4 | A group exchanged between economies, with weight and no value, and a synthetic panel with known value, to show that (7) and (8) find it | H2 | Local |
| X5 | Freeze models, background, code and rules before 2027, and read once the outcomes of origins from 2026Q3 | H1 to H5 | Outcomes from 2026Q4 on, four quarters ahead in late 2027. The panel already holds quarters up to 2026Q3, so earlier origins have outcomes that are not new |

## 8. Scope

Data are the latest vintage, not what was published at each date. Twenty-eight economies limit every test between regions, and none is claimed. The extra inputs stay in the model by decision of the author. The analogies with prototypes of r09 leave the centre and remain as a shortened section with their declared results.

## References

[1] Borup et al., The Anatomy of Out-of-Sample Forecasting Accuracy, 2022, 10.29338/wp2022-16 (equation 22 of the first version, A.4 of the appendix of the current one). [2] Hué et al., Measuring the Driving Forces of Predictive Performance: Application to Credit Scoring, 10.1287/mnsc.2023.02025. [3] Opening the Black Box: Machine Learning Interpretability and Inference Tools with an Application to Economic Forecasting, 2021, 10.1007/978-3-030-66891-4_3. [4] Joseph, 2019, 1903.04209. [5] Understanding Global Feature Contributions Through Additive Importance Measures, 2020, 2004.00668.
