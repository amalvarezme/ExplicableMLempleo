# Faithfulness-gated temporal prototype learning

**Review draft | r06 scientific proposal | 20 December 2026.** Not registered. No training, evaluation or release is authorized.

## When to decline a cross-country unemployment analogy

Faithfulness-gated temporal prototype learning. When to decline a cross-country unemployment analogy.

Similar unemployment paths can reflect a shared shock date, a survey break or a seasonal pattern. Even a stable assignment can depend on quarters other than those an explanation identifies. Two economies with similar headline movements may also differ in who absorbs the adjustment. The study asks whether independent tests of a proposed explanation can help decide which episode comparisons to report across 28 European, Balkan and Latin American economies.

FG-TPL is a working name. The candidate contribution is a selective decision rule evaluated across representations: unlike time-series clustering counterfactuals, prototype forecasters, residual-retrieval correctors or horizon-resolved attributions considered alone, it gates whether to *report* a historical episode analogy on an independent perturbation-selectivity audit (decisive segment versus boundary-compatible matched controls and a budget-matched placebo across disjoint discovery, decision and audit draws) before any downstream forecasting utility is evaluated. The proposal does not claim novelty for clustering, counterfactuals, recurrent networks or abstention in isolation. The method concerns the behavior of a model, not the causal effects of labor-market policies.

## Research questions and predictions

The five pillars are temporal representation, explanation faithfulness, selective abstention, structural comparison and out-of-sample forecast utility. The following predictions refine thesis H1. None is a measured result.

- H1a. Episode shapes transfer across economies, groups and periods with greater held-out representation gain, separation and stability than under autocorrelated noise, continuous recovery or shared nuisance variation.
- H1b. Before selection, decisive segments change assignments more often than matched controls and outperform a budget-matched placebo on the same auditable episodes.
- H1c. Under simulated shifts with known correspondences, adding faithfulness reduces incorrect query-to-medoid analogies at matched coverage relative to margin and stability, general sensitivity and a placebo explanation.
- H1d. At comparable headline similarity, cross-group analogues diverge more than within-group analogues in age, education and participation or employment. Duration is a complementary sensitivity analysis.
- H1e. At lead one, the common-donor correction is non-inferior to an independently estimated pooled direct ridge forecast (F0). Test superiority separately. Compare complete paths, their increments and late-lead harm across four quarters.
- H1f. On common auditable support, temporal selectivity exceeds the randomized-order reference. At matched coverage under unseen synthetic shifts, adding this contrast reduces incorrect analogies beyond the existing gate, geometry, a competitive explainer and counterfactual distance.
- H1g. At equal correction coverage in held-out economies or periods, adding episode-specific alignment between assignment sensitivity and lead-specific forecast sensitivity to a calibrated utility rule reduces four-quarter path MAE. Both rules must receive the same candidate correction at each issue.

The independent paper asks whether a reported analogy is defensible, not which network wins a leaderboard. **Phase boundary:** the co-primary concept study centers on `E0`–`E3` (`H1a`, `H1b`, `H1c`), while `E4` (`H1d`), `E5`/`E5g` (`H1e`, `H1g`, coupled ridge and directed country links) and `H1f` are secondary extensions that cannot block or substitute for the primary explanation-and-abstention tests. Separate three objects: resemblance of past episodes, the signed contribution of a source economy to a forecast adjustment, and the out-of-sample value of using that source. None entails either of the others. No external model, checkpoint, forecast archive, ranking, residual, explanation or eligibility list is an input. Rebuild the study from public series with a dedicated release ledger. Shared definitions and calendars do not authorize borrowing predictions or test cases.

H1f is a candidate extension of H1b and H1c. Its explanatory and decision tests are separate. Neither is an assumption of the original FG-TPL rule.

## 1. Episode representation

Let $i$ index an economy, $t$ the final quarter and $q(\tau)$ the calendar quarter. Use complete windows of $W\in\{4,8\}$ quarters within one continuous survey segment. Split at the union of ILOSTAT and Eurostat breaks. Estimate each national seasonal profile from observations available before the window.

$$
\mathbf{x}_{i,t}^{(W)}=\left[u_{i,\tau}-\widehat{s}_{i,q(\tau)}\right]_{\tau=t-W+1}^{t}.
\tag{1}
$$

For a single episode, suppress the economy and time indices. Separate its level, intensity and shape:

$$
\mu_x=\frac{1}{W}\sum_{j=1}^{W}x_j,\qquad
a_x=\|\mathbf{x}-\mu_x\mathbf{1}\|_2,\qquad
\mathbf{z}_x=\frac{\mathbf{x}-\mu_x\mathbf{1}}{a_x}.
\tag{2}
$$

Use the shape only when intensity exceeds a near-flat cutoff to be calibrated in development. Retain level and intensity for interpretation and sensitivity analysis. For masked reconstruction, select the visible set $V$ before computing either statistic. Supply an explicit mask. The numerical floor below prevents division by zero when the hidden segment contains the only variation.

$$
\mu_V=\frac{1}{|V|}\sum_{j\in V}x_j,\qquad
a_V=\max\left\{\sqrt{\sum_{j\in V}(x_j-\mu_V)^2},\varepsilon\right\},\qquad
z_{j,V}=\frac{x_j-\mu_V}{a_V}\quad(j\in V).
\tag{3}
$$

The floor is not a test of whether the complete episode is flat. For each scale fit a separate representation for each model $m$. From here on, $i$ indexes episodes within that scale.

$$
\mathbf{h}_i^{(m)}=f_{\theta_m}(\mathbf{z}_{x_i}).
\tag{4}
$$

Use the identity representation as a reference. Compare an echo state network and a masked one-dimensional convolutional autoencoder. A masked Transformer is a challenger; an LSTM autoencoder is optional. Preserve the UMAP and local biplot comparison from the Colombian study. Do not pool coordinates across spaces.

## 2. Observed prototypes and competing assignments

For each representation, select $K$ observed medoids from training embeddings $\mathcal{H}_m$. Keep each source economy, date and trajectory attached to its medoid.

$$
\mathcal{P}_m^*\in\underset{\mathcal{P}\subseteq\mathcal{H}_m,\ |\mathcal{P}|=K}{\operatorname{argmin}}
\sum_{i\in\mathcal{I}_{\mathrm{train}}}\min_{\mathbf{p}\in\mathcal{P}}
d_m(\mathbf{h}_i^{(m)},\mathbf{p}).
\tag{5}
$$

Choose $K$ within development, then test the frozen choice outside the selection folds. Keep k-Shape and UMAP with K-means as independent comparators. On centered unit-norm shapes, squared Euclidean distance equals twice one minus correlation. Use restricted dynamic time warping as a timing sensitivity check on ordered trajectories, not arbitrary latent coordinates.

For at least two prototypes, let $d_{i,1}^{(m)}$ and $d_{i,2}^{(m)}$ be the smallest and second-smallest distances. The provisional assignment and its geometric margin are

$$
g_m(\mathbf{x}_i)=\underset{k}{\operatorname{argmin}}\ d_m(\mathbf{h}_i^{(m)},\mathbf{p}_k^{(m)}),\qquad
M_i^{(m)}=\frac{d_{i,2}^{(m)}-d_{i,1}^{(m)}}{d_{i,2}^{(m)}+\varepsilon}.
\tag{6}
$$

A tie gives zero margin. Geometry does not establish faithfulness. If discrete types fail the transfer and continuous-recovery comparisons, report a continuum or evaluate pairwise analogues separately. The prototype rule does not establish a pairwise result by itself.

## 3. Decisive quarters and independent controls

Freeze the preprocessing policy, encoder and prototypes. Perturb a contiguous block $S$ of the episode before recomputing its shape. Compare interpolation, compatible historical replacements and conditional Gaussian process draws. The Gaussian process proposes alternative segments, not forecasts. Reject invalid replacements rather than bridge gaps or breaks.

$$
\widetilde{\mathbf{x}}_{i,S}=\mathcal{T}_S(\mathbf{x}_i,\xi),\qquad
I_i^{(m)}(S)=\mathbb{E}_{\xi\sim Q_{i,S}}\left[\mathbf{1}\{g_m(\widetilde{\mathbf{x}}_{i,S})\ne g_m(\mathbf{x}_i)\}\right].
\tag{7}
$$

In (7), $Q_{i,S}$ is the perturbation law conditional on a valid replacement. Define validity before inspecting assignment flips. Reject gaps, break crossings, unsupported replacements and trajectories below the near-flat cutoff after the intervention. An undefined assignment is not a flip or a non-flip. Record attempted and valid draws by mechanism, episode and intervention arm. If either arm lacks the prespecified minimum number of valid draws, report the contrast as unavailable.

Recomputing (2) can change every normalized coordinate after an intervention on a single quarter. Report the resulting change in normalized shape alongside the raw intervention size. This contrast measures sensitivity of the full assignment pipeline, not the causal importance of an economic event. For a fixed representation and mechanism, estimate the probability in (7) separately on discovery, gate and audit draws. Deterministic interpolation is a sensitivity check, not three independent repetitions. Suppress $m$ below. Use only discovery estimates to select a candidate segment. Fix the eligible control set $\mathcal{C}_i$ by length, perturbation magnitude and boundary compatibility before examining gate or audit flips.

$$
S_i^*\in\underset{S}{\operatorname{argmax}}\ \widehat I_{i,\mathrm{discover}}(S),\qquad
F_{i,r}=\widehat I_{i,r}(S_i^*)-
\frac{1}{|\mathcal{C}_i|}\sum_{C\in\mathcal{C}_i}\widehat I_{i,r}(C),
\quad r\in\{\mathrm{gate},\mathrm{audit}\}.
\tag{8}
$$

Select the segment and its controls without using the gate or audit outcomes. Run a placebo selector over the same eligible blocks, with the same search and perturbation budgets, but choose the nominated segment at random rather than by its discovery score. Match its controls by the same rules. A missing matched control makes this contrast undefined. Do not count it as a zero flip rate or a successful explanation. Attention weights, local biplots, gradients and surrogate predictions may suggest segments but cannot validate themselves.

## 4. Selective assignment and typed abstention

To estimate full stability, resample economies and temporal blocks while respecting dependence, refit the representation and prototypes in each replicate, and align labels to the reference using training observations only. For $R$ aligned bootstrap replicates, estimate

$$
B_i=\frac{1}{R}\sum_{b=1}^{R}\mathbf{1}\{\pi_b(g^{(b)}(\mathbf{x}_i))=g(\mathbf{x}_i)\}.
\tag{9}
$$

When a frozen-checkpoint pilot resamples only the training prototype bank without refitting the encoder, denote the resulting quantity $B_i^{\mathrm{cond}}$ and label it as conditional stability: it diagnoses assignment sensitivity given fixed coordinates and never substitutes for full-refit $B_i$ in confirmatory `B7` claims.

For admissible episodes with all three measurements available, require each criterion separately. All thresholds are calibrated on development data and frozen before held-out evaluation.

$$
A_i=\mathbf{1}\{M_i\geq\tau_M\}\,\mathbf{1}\{B_i\geq\tau_B\}\,\mathbf{1}\{F_{i,\mathrm{gate}}\geq\tau_F\},\qquad
\widehat c_i=\begin{cases}g(\mathbf{x}_i),& A_i=1,\\ \bot,& A_i=0.\end{cases}
\tag{10}
$$

A large margin cannot override an unfaithful explanation. The audit draws never decide acceptance. Keep all applicable reasons for refusal: BREAK_ADJACENT, MISSING_WINDOW, NUISANCE_DOMINATED, LOW_MARGIN, UNSTABLE_BOOTSTRAP, UNFAITHFUL_EXPLANATION and OUT_OF_SUPPORT_GROUP. Record supporting measurements on each analogue card. Distinguish unavailable evidence from a measured failure in the audit record.

For a common eligible population of $N$ episodes, report the acceptance fraction and disclose prior exclusions separately.

$$
\mathrm{Coverage}=\frac{1}{N}\sum_{i=1}^{N}A_i.
\tag{11}
$$

Compare margin alone, margin plus stability and the full rule over their common coverage range. Always assigning is the full-coverage reference. Compare the rules using independent audit draws; report incorrect matches only when the generating process supplies the truth.

## 5. Statistical, experimental and economic validation

The primary comparisons ask whether the segment selector beats a placebo before abstention (H1b) and whether the gate reduces incorrect synthetic analogies at equal coverage (H1c). H1a tests the case for discrete patterns. H1d examines differences behind similar headline paths. H1e tests forecast utility separately. These are planned tests, not results.

### 5.1 Transfer across economies, groups and shocks

Use the 28-economy panel through 2022Q4 for development. In each outer split, reserve one economy, one group (Europe, the Balkans, the Pacific Alliance or other Latin American economies), or the shock interval. Fit representations, medoids, control generators and thresholds inside the training split. Select the model and number of prototypes without consulting the outer evaluation data.

The primary shock test uses four-quarter windows entirely within 2020Q2 to 2021Q4. Those seven quarters cannot contain a complete eight-quarter episode. For the separate eight-quarter sensitivity analysis, hold out 2020Q2 to 2022Q1 and describe it as shock and recovery. In each analysis, exclude from training and calibration every window that intersects the reserved interval. The shared pandemic constitutes one shock, not an independent shock per economy.

Measure assignment agreement on the same evaluation episodes across refits using the adjusted Rand index and agreement after training-only label alignment. Compare with autocorrelated surrogates and a continuous proportional-recovery reference. A stable partition alone does not establish discrete recovery types. If discrete types fail these checks, report a continuous spectrum or evaluate pairwise analogues separately.

For each representation and window, let $p_K(i)$ index the training medoid assigned to test episode $i$ before abstention. Measure distortion in the original normalized shape space, not in the encoder's coordinates. Use $D_K=N_{\mathrm{test}}^{-1}\sum_{i\in\mathrm{test}}\|\mathbf z_{x_i}-\mathbf z_{x_{p_K(i)}}\|_2^2$ on the same eligible episodes for every comparison. Compare with a single training medoid. Define $G_K=1-D_K/D_1$ only for $D_1>0$. A comparison without a defined baseline is not evidence of separation.

A continuous trajectory can also admit good prototypes. For example, with fixed $0<r<1$, (2) maps all admissible paths $x_t=b+ar^t$ with $a>0$ to the same shape. Continuously varying $r$ can produce stable partitions without discrete classes. Fit the following null families on training data alone:

- N0: autocorrelated noise around a level, $x_t=\mu+\rho(x_{t-1}-\mu)+\varepsilon_t$.
- N1: proportional recovery, $x_t=b+a\exp(-\lambda t)+\varepsilon_t$, with a continuously distributed positive decay rate and no class labels.
- N2: national levels and seasonality with shared shocks, $x_{i,t}=\mu_i+s_{i,q(t)}+\beta_i g_t+\eta_{i,t}$, where $g_t$ is a common time factor rather than an episode type.

For each null $j$, repeat the entire split, preprocessing, representation and prototype selection procedure on each simulated panel. Preserve the observation schedule and apply the same break masks. Write $G^{\mathrm{obs}}$ and $G_b^{(j)}$ for gains after selection, allowing the chosen $K$ to vary by replicate. Report the observed gain minus the mean null gain and the one-sided Monte Carlo tail estimate $p_j=(1+\sum_{b=1}^{B}\mathbf{1}\{G_b^{(j)}\geq G^{\mathrm{obs}}\})/(B+1)$ for $B$ replicates. Check false positives under each fitted null and power under separated and hybrid alternatives. This simulation comparison is conditional on the chosen null families.

Assess density near assignment boundaries, separation and stability on held-out episodes against the same simulated references. Freeze the boundary statistic, thresholds and multiplicity families before scoring. Require concordant transfer, separation and stability beyond all three nulls to support discrete types. Excess gain alone cannot establish them. If a test lacks power, report it as inconclusive.

### 5.2 Synthetic episodes with known structure

Construct controlled episodes before seasonal correction. Here $i$ identifies a synthetic episode and $t$ indexes its quarters. The generator specifies a baseline $\mu_i$, amplitude $a_i$, class $c_i$, template $f_{c_i}$, seasonal term $s_i(t)$ and autocorrelated disturbance $\eta_{i,t}$. Generator parameters need not equal statistics estimated from a noisy window.

$$
x_{i,t}=\mu_i+a_i f_{c_i}(t)+s_i(t)+\eta_{i,t}.
\tag{12}
$$

Include rapid recovery, slow recovery, persistence and relapse. Specify the decisive segments before fitting and vary nuisance factors independently of the intended correspondence. Run continuous scenarios without discrete classes as negative controls. For those scenarios, report spurious partitions and abstention rather than scoring invented class labels.

### 5.3 Independent faithfulness and selective risk

For discrete synthetic generators define a single decision: do the query and its assigned observed medoid share a generating class? With $p_K(i)$ fixed before rejection, the loss is $\ell_i=\mathbf{1}\{c_i\ne c_{p_K(i)}\}$. Generator labels are used only for scoring. This definition does not equate a cluster ID with a class or require $K$ to equal the number of classes. Label alignment remains necessary for (9), not for this loss. Never compute this loss on continuous nulls or real episodes. Use the common eligible population and the coverage definition in (11). If no episode is accepted, risk is undefined, not zero.

$$
R_{\mathrm{sel}}=\frac{\sum_{i=1}^{N} A_i\ell_i}{\sum_{i=1}^{N} A_i},\qquad \sum_{i=1}^{N}A_i>0.
\tag{13}
$$

Contrast the full rule with the same representation, prototypes, margin and stability criteria but without the faithfulness requirement. Compare their risk curves only at supported common coverage $c$. Report the coverage each frozen rule achieves; do not extrapolate beyond their overlap or tune on audit outcomes. H1c predicts

$$
\Delta R(c)=R_{\mathrm{FG\text{-}TPL}}(c)-R_{\mathrm{margin+stability}}(c)<0.
\tag{14}
$$

Hold the representation, training medoids, admissibility rules and evaluation episodes fixed. B0 always assigns. B1 rejects at random. B2 uses distance alone, B3 the margin, and B4 margin plus bootstrap stability. B5 scores general resistance to random perturbations (one minus the random-block flip rate, so higher favors acceptance) without selecting explanatory segments. B6 uses faithfulness alone and B7 applies (10). A separate placebo keeps the B7 margin and stability checks but replaces the proposed explanation with the random selector from Section 3. Match perturbation budgets across methods that use them.

Use the target coverage grid $\{0.3,0.4,0.5,0.6,0.7,0.8,0.9\}$. Freeze rankings, threshold paths, rounding, tie handling and minimum common support in development. For matched-coverage comparisons select the same number of episodes from each ordering at supported grid points, never using test errors. This diagnostic does not change the deployed thresholds. Report native coverage separately. B0 is a reference at full coverage only.

Define $G_F(c)=R_{\mathrm{B4}}(c)-R_{\mathrm{B7}}(c)=-\Delta R(c)$. Average it with equal weight over the prespecified supported grid shared by B4, B5, B7 and the matched placebo. Report all unsupported points. If support is insufficient, the primary comparison is inconclusive. Require a positive one-sided 95% lower bound on mean gain over B4 and check superiority against B5 and the matched placebo with the same paired procedure and multiplicity control. A gain over B4 alone cannot isolate explanatory content.

For H1b, audit all eligible episodes irrespective of the gate decision. Define $\mathcal E$ by predeclared auditability criteria, including matched controls and valid draws for both selectors, without consulting scores, flips or acceptance. Record exclusions by reason and group. This estimand concerns auditable episodes only. Use independent audit draws for each mechanism and report the contrasts separately. Let $F_i=F_{i,\mathrm{audit}}$ and let $F_i^{\mathrm{pl}}$ denote the placebo contrast on the same episode.

$$
\begin{aligned}
F_{\mathrm{pop}}&=\frac{1}{|\mathcal E|}\sum_{i\in\mathcal E} F_i,\\
\Delta F_{\mathrm{XAI}}&=\frac{1}{|\mathcal E|}\sum_{i\in\mathcal E}(F_i-F_i^{\mathrm{pl}}).
\end{aligned}
\tag{15}
$$

H1b requires both one-sided 95% lower bounds to exceed zero after accounting for multiplicity. On this same support, report $F_{\mathrm{acc}}$ and $F_{\mathrm{rej}}$ as means for accepted and rejected episodes. For acceptance fraction $c$ within $\mathcal E$, the check $F_{\mathrm{pop}}=cF_{\mathrm{acc}}+(1-c)F_{\mathrm{rej}}$ holds when both strata exist. Report empty strata as undefined. Report the rate of unavailable contrasts, compare exclusion patterns and examine sensitivity to restricted support. Neither independent draws nor an accepted-only mean resolves missing audit support. On synthetic data also compare the selected segment with the known decisive segment.

### 5.4 Economic differences after matching

Use leave-one-economy-out evaluation. Before inspecting secondary indicators, freeze the headline matches. For each accepted query $i$, choose a donor from a different economy in the same group and another from a different group. Require comparable headline shape distances within a tolerance and with tie rules set in development. Neither donor may be the query economy. Do not replace a donor based on a secondary outcome. A group held out in its entirety cannot supply the required within-group training donor.

Use three primary layers: youth and adult unemployment; basic, intermediate and advanced education unemployment; and participation and employment. Treat participation and employment as one related layer, not two independent tests. Long-term unemployment is a complementary fourth layer. For each layer $\ell$, require its fixed indicator set $\mathcal V_\ell$ throughout the full window for all three episodes. Let $\mathcal A_\ell$ contain the reference episodes with complete triplets for that layer. Standardize each indicator using training statistics only.

$$
\begin{aligned}
D_\ell(i,j)&=\sqrt{\frac{1}{W|\mathcal V_\ell|}\sum_{t=1}^{W}\sum_{k\in\mathcal V_\ell}
(\widetilde v_{ikt}-\widetilde v_{jkt})^2},\\
\Delta_\ell&=\frac{1}{|\mathcal A_\ell|}\sum_{i\in\mathcal A_\ell}
\left[D_\ell(i,j_i^{\mathrm{inter}})-D_\ell(i,j_i^{\mathrm{intra}})\right].
\end{aligned}
\tag{16}
$$

H1d predicts a positive difference for the primary layers. Report each contrast with its interval, coverage by group, donor reuse and losses from matching or missing indicators. Rebuild matches in each economy and time-block resample. Treat empty support as undefined. Do not infer a full-panel effect from complete triplets or compare layers as if their samples were identical. Report duration separately without dropping otherwise usable primary triplets. Interpret the contrasts as associations.

### 5.5 Independent forecast utility and transfer

Fix F0 before any comparison. At origin $o$ in economy $c$, let the feature vector contain the last eight consecutive quarterly unemployment rates in chronological order and the issue quarter's sine and cosine. The responses are the four future changes from the same origin. Train a pooled ridge with one slope vector per lead and an unpenalized intercept on complete, matured development paths. Use a common penalty chosen inside rolling development, country-balanced rows, training-only scaling and no country identifier. Freeze each origin-specific fit before any adjustment. This transparent anchor makes a transfer claim falsifiable even if a nonlinear competitor has lower error. F0 is not a winner selected on the held-out panel.

Compare assisted and unassisted forecasts on identical origins and targets. At one quarter, test non-inferiority with the one-sided 95% upper confidence bound $U_{95\%}$:

$$
\Delta_{\mathrm{MAE}}=\mathrm{MAE}_{\mathrm{F0+analogues}}-\mathrm{MAE}_{\mathrm{F0}},\qquad
U_{95\%}(\Delta_{\mathrm{MAE}})<0.05\ \text{percentage points}.
\tag{17}
$$

Equation (17) is H1e.1, a non-inferiority test. The candidate margin of 0.05 percentage points is provisional. Justify the tolerable loss using development data and an external economic tolerance before confirmatory evaluation. Prespecify sensitivity at 0.01, 0.02, 0.03 and 0.05 percentage points. Do not select a margin by its test outcome. For H1e.2, superiority requires $U_{95\%}(\Delta_{\mathrm{MAE}})<0$. Without a justified margin, report the bounds without claiming economically acceptable non-inferiority.

At each issue $i$, use the internally fitted four-output F0 forecast $\widehat{\mathbf U}^{\mathrm{F0}}_i$ from one fit and one data vintage, with $H=4$ future quarters. A direct scalar fit per lead is not a joint conditional distribution. The historical episode length $W$ is not the forecast horizon. Require training targets, inputs, preprocessing, validation choices and calibration outcomes to have been released by their respective issues. Never join forecasts from different annual fits to form a path. The year of the target alone does not enforce this restriction.

The supervised comparison retains a seasonal naive forecast and seasonal ARIMA, Elastic Net, a shallow multilayer perceptron and Gaussian process regression with automatic relevance determination. Adapt the Colombian design to quarterly vintages rather than importing fitted parameters, ranks or monthly windows. Use N-HiTS as the multiscale deep model and a compact Temporal Fusion Transformer as the attention model. Compare both directly on the common headline history; introduce other indicators in a separate paired information block, with iTransformer as a variate-token sensitivity. A model trained across economies does not necessarily use contemporaneous foreign inputs. Partition the information set before comparing models: compare the univariate history track separately from a multivariate track, and compare foreign signals with a local-information control under the same model.

A donor $j$ contributes one historical out-of-sample error vector $\mathbf e_j$ (observed minus forecast). Its forecast must have been issued with only the information available then. Every outcome through lead $H$ must have been released by the query issue, with no intervening survey break. Exclude incomplete vectors, fitted residuals and the query itself. Select the common set $\mathcal N_i$ and nonnegative similarity weights $w_{ij}$ from past episode information alone. Normalize the weights to sum to one and keep them fixed across leads. Calibrate $\boldsymbol\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_H)$ in development only.

$$
\begin{aligned}
\mathbf e_j&=\left(u_{j+h}-\widehat u^{\mathrm{F0}}_{j+h\mid j}\right)_{h=1}^{H},\\
\widehat{\mathbf U}^{\mathrm{FG}}_i&=\widehat{\mathbf U}^{\mathrm{F0}}_i+
\begin{cases}
\boldsymbol\Lambda\sum_{j\in\mathcal N_i} w_{ij}\mathbf e_j,&
A_i=1,\ \mathcal N_i\ne\varnothing,\\
\mathbf 0,&\text{otherwise}.
\end{cases}
\end{aligned}
\tag{18}
$$

This correction changes the path, not the direct ridge training loss. Use the complete donor rule even for the first component of (18). Retain the earlier lead-specific correction as a sensitivity analysis to quantify the price of waiting for all four donor outcomes. If the gate declines or no eligible path exists, return the original vector unchanged. Denote genuine nonzero adjustments separately from accepted matches.

Compare F0 (unadjusted direct ridge), F1 (mean available historical error), F2 (random analogues), F3 (distance), F4 (margin and stability) and F5 (FG-TPL). Apply the same release cutoff to all corrections. Report use, nonzero adjustment and fallback frequencies. Compare paired MAE on all common forecast origins first and separately on the same F5-corrected subset for every comparator. If that subset is empty, its MAE is undefined. Always falling back to F0 provides no evidence of incremental value. A gain over F0 alone does not isolate the value of faithfulness.

For the secondary trajectory analysis, let $\mathcal I$ be the common set of complete evaluation paths, $n=|\mathcal I|$ and $r_{ih}=\widehat u_{i+h\mid i}-u_{i+h}$ the evaluation error for a given method. This sign is the reverse of the historical correction residual. Report separate lead MAEs, terminal MAE and the following paired summaries:

$$
\begin{aligned}
L_{\mathrm{path}}&=\frac{1}{nH}\sum_{i\in\mathcal I}\sum_{h=1}^{H}|r_{ih}|,\\
L_{\Delta}&=\frac{1}{n(H-1)}\sum_{i\in\mathcal I}\sum_{h=2}^{H}|r_{ih}-r_{i,h-1}|.
\end{aligned}
\tag{19}
$$

The first score averages level errors. The second measures errors in the three changes between future points. A constant offset affects only the first. Also report the error in the four-quarter mean, pooled path RMSE, direction agreement, shape correlation for non-flat paths and peak or recovery timing when observable. Report ties, missing support and censoring. If intervals are available, distinguish per-lead coverage from simultaneous coverage; recalibrate the corrected forecast on past data before interpreting its bands.

Report gains as comparator loss minus F5 loss, so positive values favor F5. Keep the opposite sign for the non-inferiority criterion in (17). The paired F4 versus F5 comparison isolates the contribution of explanation-based selection only if the donor universe, correction policy, tuning budget and effective coverage are comparable. Contrast against F0 as well. Report all four leads even if the average improves. Use paired country and calendar-block resampling with entire paths intact; with too few issue dates report descriptive contrasts only. These secondary comparisons cannot rescue a failed primary endpoint or establish economic causality.

Keep $H=8$ exploratory. It requires eight separately specified direct forecasts from the same issue, mature donor paths and new calibration. Do not concatenate four-quarter predictions or confuse this extension with the eight-quarter input window.

Treat 2023 through 2025 as a descriptive historical replay, not a new holdout. Report partial 2026 targets separately. A prospective comparison starts only after registration, with timestamped inputs, locked decisions and vintages fixed before the corresponding target releases. Keep any territorial extension outside this paper.

### 5.6 Uncertainty and comparisons

Use paired bootstrap resampling across economies and temporal blocks. Preserve common calendar shocks and pair the variants within each replicate. Overlapping windows, seeds and perturbation draws do not provide independent economic observations. Report effect sizes and intervals. Use $\alpha=0.05$ and apply Holm correction within prespecified families of multiple tests. Before scoring, specify the block length, resampling budget, seeds, minimum grid support and comparison families in the experimental protocol. Check interval behavior in the synthetic scenarios.

### 5.7 Experimental matrix

| ID | Planned comparison or check | Hypotheses |
| --- | --- | --- |
| E0 | Check fit cutoffs, release vintages, single-issue path keys, survey breaks, missingness and split leakage. | Prerequisite |
| E1 | Check recovery of synthetic correspondences and segments, false positives under N0 to N2 and power under discrete and hybrid alternatives. Check the geometric null and reserve an unseen generator family. | H1a, H1b, H1c, H1f |
| E2 | Compare representations on held-out shape distortion, boundary density, separation and stability. | H1a |
| E3 | Retain B0 to B7 and the matched placebo. Compare B8 to B11, pre-gate audits, unavailable contrasts and matched-coverage risk. | H1b, H1c, H1f |
| E4 | Rebuild within-group and cross-group triplets by layer. Report support and complementary duration results. | H1d |
| E5 | Compare the internal F0 to F5 on four-quarter paths, with lead one specified first. Separate global fitting from donor utility. Separate level and change error, late-lead harm, use and fallback. Keep eight leads exploratory. | H1e |
| E5g | Compare F6 with F7 on identical internally generated corrections, not a different forecasting model. Test episode and lead specificity, shared versus independent encoders, and harm at each lead. | H1g |
| E6 | Repeat transfer checks under economy, group and shock exclusions. Use unseen synthetic shifts for known errors and economy holdouts for H1d. | H1a, H1b, H1c, H1d, H1f |

## 6. Geometry-controlled temporal faithfulness

A segment can flip a label because it points directly toward a nearby boundary. The question is whether its temporal ordering contributes useful information relative to an explicit reference. Geometry-controlled temporal faithfulness (GCTF) is a candidate contrast, not a claim that geometry has been removed. Keep B7 in (10) as the original FG-TPL rule.

### 6.1 Exact geometric reference

Consider the identity encoder with Euclidean assignment. The frozen medoids $\mathbf p_k$ are centered and have unit norm. Let $a$ denote the unique winner for a nondegenerate, seasonally corrected window $\mathbf x$. The preprocessing parameters stay fixed, but the perturbed window is centered and rescaled again as in (2). For each rival $b\ne a$ define

$$
\begin{aligned}
\mathbf w_{ab}&=\mathbf p_a-\mathbf p_b,\qquad m_{ab}(\mathbf x)=\mathbf x^\top\mathbf w_{ab},\\
\|\mathbf z_x-\mathbf p_b\|_2^2-\|\mathbf z_x-\mathbf p_a\|_2^2
&=2\,m_{ab}(\mathbf x)/a_x .
\end{aligned}
\tag{20}
$$

The two squared prototype norms cancel, as does the mean of the window in the inner product with a centered difference. Thus $m_{ab}>0$ for a strict winner. For a raw additive perturbation supported on a contiguous segment $S$, the smallest Euclidean magnitude needed to reach a tie with any rival in the unconstrained linear geometry is

$$
\rho_i(S)=\min_{b\ne a}\frac{m_{ab}(\mathbf x_i)}{\|(\mathbf w_{ab})_S\|_2}.
\tag{21}
$$

A zero denominator contributes infinity. For a given rival, the Cauchy-Schwarz bound is attained by moving along the negative restricted normal until the score difference vanishes. A tie need not be a flip. Economic constraints or a near-flat replacement can exclude the optimizer, so this is a lower bound on the magnitude of an admissible flip. Check all rivals, not only the second-nearest medoid.

### 6.2 Ordered and randomized interventions

Freeze the candidate segment from discovery, its matched controls and their weights before either gate or audit. Within each phase compare two conditional laws on the same episode and block. Under $T$, use historically compatible replacements or conditional Gaussian process draws. Under $R$, randomize the order of the same replacement values within the block. Apply the same validity checks in both arms. Keep the remainder of the episode fixed. A randomized ordering is a reference, not a simulated policy change.

For each candidate or control block, screen distinct orderings for compatibility at both ends, admissibility and prespecified tolerances on raw edit size and normalized displacement. Use the same admissible replacement multisets for both arms. Average uniformly over the admissible distinct orders, including the observed order, or sample from that distribution within the locked budget. Count ties in value only once. Report the residual imbalance in both distances. Do not match on the outcome or force equal projections on every boundary.

The contrast requires at least two admissible orders. A single quarter cannot meet that requirement. Two unequal values have at most two distinct orders, and the support can shrink further at the window boundary. Require valid matched controls and enough paired draws for both arms. Report support separately for four and eight quarters, by mechanism, block length and group. If no valid contrast exists, mark it unavailable, not zero. Do not drop these episodes from the original H1b audit or claim a result for a window without support.

Write $q\in\{T,R\}$, let $r$ denote gate or audit and use the same frozen assignment function in both arms. With $Q^q_{i,S}$ denoting the valid paired marginal and $\boldsymbol\delta$ zero outside $S$, define

$$
I_i^q(S)=\Pr_{\boldsymbol\delta\sim Q^q_{i,S}}
\{g(\mathbf x_i+\boldsymbol\delta)\ne g(\mathbf x_i)\}.
\tag{22}
$$

Estimate the same difference against matched control blocks as in (8) under each law:

$$
\begin{aligned}
F_{i,r}^q&=\widehat I_{i,r}^q(S_i^*)-
\frac{1}{|\mathcal C_i|}\sum_{C\in\mathcal C_i}\widehat I_{i,r}^q(C),\\
\widehat\Psi_{i,r}&=F_{i,r}^T-F_{i,r}^R .
\end{aligned}
\tag{23}
$$

A positive value means that the selected block exceeds its matched controls more under the ordered mechanism than under the reference. It does not measure economic truth. Use paired draws within a contrast and disjoint draws across discovery, gate and audit. Deterministic interpolation remains a sensitivity check. Randomizing order does not imply that the observed economic process is exchangeable.

### 6.3 Invariance under equal joint projections

**Proposition.** Under (20), condition on the episode, frozen prototypes, segment selection and matched controls. For each of these blocks suppose the valid laws $T$ and $R$ induce identical joint distributions of $(\boldsymbol\delta^\top\mathbf w_{ab})_{b\ne a}$. Assume ties have zero probability or are resolved by the same fixed priority over labels. Then the population flip probabilities in (22) agree for that block. If this holds for the selected block and every matched control, the population counterpart of (23) is zero.

**Proof.** The original winner remains ahead of rival $b$ precisely when $m_{ab}(\mathbf x_i)+\boldsymbol\delta^\top\mathbf w_{ab}>0$, with the prescribed rule at equality. The positive rescaling of an admissible perturbed window cannot change that sign. The flip event is therefore the same measurable function of the joint projection vector under both laws. Equal joint laws give equal probabilities. Subtracting equal control averages proves the claim. This sufficient condition does not imply a converse or an exactly zero finite-sample estimate.

Equal perturbation norms alone are insufficient. Take $\mathbf x=(5,6,6,5)$ and medoids $(0,1,0,-1)/\sqrt 2$ and $(1,0,0,-1)/\sqrt 2$. Replacing the middle pair by $(4.8,6.2)$ or $(6.2,4.8)$ yields the same raw and normalized displacement magnitudes but opposite winners. This is a geometric check, not empirical evidence for H1f.

The proposition is not an exact certificate for nonlinear encoders, non-Euclidean distances or unnormalized centroids. For differentiable models compare local Jacobian predictions with actual finite interventions through the full preprocessing and encoder pipeline. For other models measure changes directly. Report approximation error and unsupported comparisons separately.

### 6.4 Decision value and competitive controls

| Arm | Decision signal | Restriction |
| --- | --- | --- |
| B7 | Original FG-TPL, Eq. (10) | Retain the original gate and report its native coverage. |
| B8 | Smallest restricted boundary radius over the allowed blocks | Exact geometric reference only in the domain of (21). A larger radius means greater resistance to perturbation. |
| B9 | GALACTIC-inspired segment selector with the same downstream gate and audit | Learn importance masks on training assignments. Verify flips on the original frozen model, not just the surrogate. Label this an adaptation. |
| B10 | Distance to an admissible counterfactual that changes the assignment | Track search failures separately. Failure to find a flip is not a certificate of robustness. |
| B11 | FG-TPL plus the order contrast | Candidate fourth requirement, not a mandatory replacement for B7. |

For a clean incremental comparison, recompute B7 on the same paired support and ordered draws as B11. Denote that reference by $A_i^{7,T}$. It retains the margin, stability and ordered faithfulness requirements in (10). On supported episodes, the candidate rule is

$$
A_i^{11}=A_i^{7,T}\,\mathbf1\{\widehat\Psi_{i,\mathrm{gate}}\geq\tau_\Psi\}.
\tag{24}
$$

Keep the original B7 result separate from this support-matched reference. B11 cannot affirm a match when its contrast is unavailable. Count these nondecisions separately in the upstream denominator. Freeze thresholds, rankings, valid-draw budgets and the coverage grid in development. Match search and evaluation budgets where applicable; report actual model calls and cost, including the analytic shortcut for B8.

**Explanation test.** Evaluate mean audit contrast before selection, on common auditable support, separately by mechanism and scale. Check the zero reference on projection-matched simulations and test sensitivity to geometric imbalance. Never select a mechanism on the held-out contrast.

**Decision test.** On synthetic data use the query-to-medoid loss in Section 5.3 with known generator labels, not audit flips. At common coverage $c$ compute

$$
G_{\Psi,b}(c)=R_b(c)-R_{\mathrm{B11}}(c),
\qquad b\in\{\mathrm{B7\ matched},\mathrm{B8},\mathrm{B9},\mathrm{B10}\}.
\tag{25}
$$

A positive gain favors B11. Compare identical numbers of accepted episodes using the frozen ordering, not identical accepted identities. Report native coverage as well as common-support contrasts. Restrict B8 claims to the analytic reference setting. Retain an entire generator family and nuisance dependence pattern outside fitting, tuning and calibration. Apply the paired uncertainty and multiplicity rules of Section 5.6 to prespecified comparisons. No overlap means inconclusive, not a win. A reproducible positive contrast without incremental risk reduction supports only the explanation result. Keep B7 as the reference if B11 has no demonstrated benefit.

**Methodological precedents.** [TIME](https://arxiv.org/abs/2102.11934) studies temporal ordering; [GALACTIC](https://arxiv.org/abs/2603.05318) motivates the competitive segment selector. [Nearest-prototype robustness](https://proceedings.mlr.press/v162/voracek22a.html) and [counterfactual-distance abstention](https://doi.org/10.1109/ACCESS.2026.3705102) motivate B8 and B10. None of these comparisons establishes priority for the proposed combination.

## 7. Does agreement between explanations help choose a forecast correction?

H1g concerns the fifth pillar. It asks when to act on an accepted analogy, not whether to accept it. Preserve H1a to H1f, the one-quarter criterion in (17), F0 to F5 and the original assignment rule in (10). Neither a positive H1g result nor an attractive explanation rescues an unsupported assignment. Freeze F0 before explanation. Evaluate the same protocol separately on other registered predictors, without mixing their residuals.

### 7.1 Distinct targets on a common history

The [Colombian study, Figure 13](https://doi.org/10.3390/computation13050116) compares high-relevance variables across a local biplot and a Gaussian process. Here the unit of comparison is a historical block at a particular forecast issue, not a global list of variables. Do not treat an overlap of lists as evidence that a correction helps.

Keep the representation comparison in (4) separate from the forecast. Learn the masked convolutional encoder from historical reconstruction, not future labels. Apply (3) before filling masked positions. Compare it with the identity and echo state representations, retaining the masked Transformer as a challenger. Use the same training folds and evaluation origins within each comparison. Do not concatenate different latent spaces. For a diagnostic only, fit a four-output linear probe to each frozen embedding. Let $\mathbf y_i=(u_{i+h})_{h=1}^4$ and let $\mathcal D$ contain earlier, fully observed training paths. Suppress the representation index.

$$
(\widehat{\mathbf c},\widehat{\mathbf W})\in
\underset{\mathbf c,\mathbf W}{\operatorname{argmin}}\,
\frac{1}{|\mathcal D|}\sum_{i\in\mathcal D}
\|\mathbf y_i-\mathbf c-\mathbf W\mathbf h_i\|_2^2+
\zeta\|\mathbf W\|_F^2 .
\tag{26}
$$

The four rows of $\mathbf W$ predict the four leads jointly from one history. Choose $\zeta>0$ in development, using a common tuning budget as in a [linear evaluation of learned representations](https://arxiv.org/pdf/2106.10466v4). Compare with a level-only reference and report the sensitivity to adding the same historical level and intensity to each probe. This diagnostic must not select the encoder, medoids, donors or thresholds. Its explanations share the representation and cannot independently confirm H1g.

For the primary comparison, let $b_h(\mathcal X_i)$ be lead $h$ of the separately estimated, frozen F0 forecast from issue history $\mathcal X_i$. Use output rates in percentage points, not internal network coordinates. Choose in advance a common set $\mathcal S_i$ of comparable block positions, aligned on the last observed quarter. Use one fixed length per analysis, not only the segment that maximized (8). Apply a valid edit of the same unemployment history to each pipeline, recomputing its derived inputs. Hold unrelated inputs fixed. Never supply future measurements or input variables at a release date at which they were unavailable.

$$
\begin{aligned}
U_i(S)&=\widehat I_{i,\mathrm{align}}(S),\\
P_{ih}(S)&=\frac{1}{K_{iS}}\sum_{k=1}^{K_{iS}}
\left|b_h(\widetilde{\mathcal X}_{i,S,k})-b_h(\mathcal X_i)\right|,
\qquad S\in\mathcal S_i .
\end{aligned}
\tag{27}
$$

Use (7) for the assignment flip frequency $U_i(S)$, not the probability of changing the final decision to abstain. $K_{iS}$ counts valid forecast edits. Average over the same conditional edit law in both branches, using independent draws by branch and fresh draws distinct from discovery, gate and audit. Repeat with shared draws to measure mechanical agreement. Restrict edits to overlapping observed positions for unequal lookbacks. Keep $W=4$ and $W=8$ separate; neither specifies the forecast length.

### 7.2 Agreement above a matched reference

Let $\rho_S$ denote Spearman correlation with midranks over block positions, not over economies. For each issue, choose a nonempty set $\mathcal M_i$ of other historical episodes using only information available by that issue. Match scale, calendar season, positions, edit mechanism and predictor version. For each issue use a training-only bank. Exclude self-matches, overlapping histories and held-out observations. Use a common position mask and the same reference episodes for all four leads. A reference pairing is a placebo, not a known economic mismatch.

$$
\begin{aligned}
C_{ih}&=\rho_S(U_i,P_{ih}),\\
C^0_{ih}&=\frac{1}{|\mathcal M_i|}\sum_{j\in\mathcal M_i}\rho_S(U_i,P_{jh}),\\
\Gamma_{ih}&=C_{ih}-C^0_{ih},\qquad
\overline\Gamma_i=\frac14\sum_{h=1}^4\Gamma_{ih}.
\end{aligned}
\tag{28}
$$

Fix minimum support, draw budgets and handling of invalid pairings in development. Require at least three comparable positions and nonconstant ranked maps for every correlation used. If support fails, mark alignment unavailable, not zero. Record the denominator before each restriction. Do not relax a block rule just to recover the shorter window. This agreement does not require the randomized-order contrast in (23).

Use $d_{ih}$ here for a signed adjustment at lead $h$, distinct from the ordered distances in (6). Given an accepted analogy and mature donors, form the adjustment in (18) before testing whether to apply it. Let $s_i$ be the mean absolute change proposed to the path. The donor weights $w_{ij}$ remain fixed across leads. The distinct weights $\omega_{ih}$ describe where that adjustment matters; they never reweight the forecast loss or the donor pool.

$$
\begin{aligned}
d_{ih}&=\lambda_h\sum_{j\in\mathcal N_i}w_{ij}e_{jh},\qquad
s_i=\tfrac14\sum_{h=1}^4 |d_{ih}|,\\
\omega_{ih}&=\frac{|d_{ih}|}{4s_i},\qquad
T_i=\sum_{h=1}^4(\omega_{ih}-\tfrac14)\Gamma_{ih}
=\sum_{h=1}^4\omega_{ih}(\Gamma_{ih}-\overline\Gamma_i).
\end{aligned}
\tag{29}
$$

Only define weights and alignment for $s_i>0$. With no adjustment, retain F0. Equal nonzero magnitudes or constant excess agreement give a measured zero, not missing evidence. Positive alignment means greater agreement where the proposed changes are larger. Reversing the signs of the changes preserves alignment, so the statistic alone cannot certify a benefit.

**Finite check.** Because $\Gamma_{ih}\in[-2,2]$, the difference between any component and the four-lead mean has magnitude at most three. Its weighted average therefore satisfies $|T_i|\leq3$. For a uniform permutation $\pi$ of the four agreement entries with weights fixed,

$$
\begin{aligned}
\mathbb E_\pi T_i^\pi&=0,\\
\operatorname{Var}_\pi(T_i^\pi)&=
\frac{\sum_h(\omega_{ih}-1/4)^2
\sum_h(\Gamma_{ih}-\overline\Gamma_i)^2}{3}.
\end{aligned}
\tag{30}
$$

**Proof.** A randomly assigned centered entry has variance equal to one fourth of the centered sum of squares. Two different positions have covariance equal to minus one third of that variance because their full sum is fixed. Expand the variance of the weighted sum and use the zero sum of the centered weights. This is a descriptive identity for all 24 permutations, not a significance test: quarterly leads need not be exchangeable.

### 7.3 Learning whether to intervene

Use one path decision. Define eligibility $E_i=1$ only if (10) accepts, the common four-lead donor path in (18) exists, $s_i>0$, and both selectors have valid inputs including the maps and reference in (28). Otherwise return F0 in both arms and record why. This common-support restriction is for the comparison; separately report how often F6 could operate without the explanation requirements. Do not use B11 to replace B7.

Let $b_{ih}=b_h(\mathcal H_i)$ and $v_{ih}=y_{ih}-b_{ih}$. Compute the following labels only after the outcomes are released, for every eligible proposal, including those the selector would decline:

$$
g_{ih}=|v_{ih}|-|v_{ih}-d_{ih}|,\qquad
G_i=\tfrac14\sum_{h=1}^4 g_{ih},\qquad
|G_i|\leq s_i .
\tag{31}
$$

The bound follows from the reverse triangle inequality. Thus $s_i$ measures the maximum possible absolute gain or harm for that proposal. Define $r^*_{ih}=g_{ih}/|d_{ih}|$ for a nonzero component and set it to zero for a zero component. The latter has zero weight. Then

$$
\frac{G_i}{s_i}=\sum_h\omega_{ih} r^*_{ih},\qquad
r^*_{ih}=2\min\{1,\max\{0,v_{ih}/d_{ih}\}\}-1
\quad(d_{ih}\ne0).
\tag{32}
$$

The second identity follows by considering ratios below zero, between zero and one, and above one. It explains why the sign of a correction matters. As a working hypothesis, suppose expected normalized gains on nonzero leads change by $\gamma(\Gamma_{ih}-\overline\Gamma_i)$ beyond a baseline conditional on forecast-time controls. Under that linear specification the extra expected path gain is $\gamma s_i T_i$ by (29) and (32). Neither the specification nor the sign of $\gamma$ follows from the identities.

**Matched utility models.** Let $\mathbf Z_i$ contain the four forecasts, signed corrections, scale, historical level and intensity, assignment margin, stability, gate faithfulness and donor dispersion. Use only information visible at issue. For an operational dispersion summary use the donor-weighted mean squared Euclidean distance of residual vectors from their donor-weighted mean. Standardize predictors in training only. Include an intercept. Use a nested pair of utility regressions:

$$
\begin{aligned}
f_6(i)&=s_i(\alpha+\boldsymbol\beta^\top\mathbf Z_i),\\
f_7(i)&=s_i(\alpha+\boldsymbol\beta^\top\mathbf Z_i+\gamma T_i),\\
\widehat\theta_r&\in\underset{\theta_r}{\operatorname{argmin}}
\ \frac{1}{|\mathcal D_E|}\sum_{i\in\mathcal D_E}(G_i-f_r(i))^2
+\nu\|\theta_{r,-0}\|_2^2,\qquad r\in\{6,7\}.
\end{aligned}
\tag{33}
$$

Here $\theta_r$ collects the coefficients of rule $r$ and $\theta_{r,-0}$ excludes the intercept. Fit separately, leaving each intercept unpenalized. $\mathcal D_E$ contains eligible, fully matured, rolling out-of-sample development proposals. Match the tuning grid, folds and selection budget for $\nu>0$. Score later calibration origins with previously fitted models. Fit a nondecreasing least-squares calibration of realized gain on those scores separately by arm, using constant endpoint extrapolation. Clip the calibrated score to $[-s_i,s_i]$ and call it $\widehat G_{ri}$. Freeze all choices before evaluation. F6 adapts the utility principle of [MURECAST](https://doi.org/10.3390/sym18091485), not its traffic model.

### 7.4 F6 against F7 at the same intervention rate

For $\mathbf b_i=(b_{ih})_{h=1}^4$ and $\mathbf d_i=(d_{ih})_{h=1}^4$, apply the following native policy, using the zero vector if no candidate exists:

$$
\begin{aligned}
a_{ri}^{\mathrm{nat}}&=
\begin{cases}
\mathbf1\{\widehat G_{ri}>0\},& E_i=1,\\
0,& E_i=0,
\end{cases}\\
\widehat{\mathbf U}^{(r)}_i&=\mathbf b_i+a_{ri}\mathbf d_i,\qquad r\in\{6,7\}.
\end{aligned}
\tag{34}
$$

Use $a_{ri}=a_{ri}^{\mathrm{nat}}$ to report actual use. For the matched comparison replace the first line with an equal quota: among the $n_t$ eligible economies observable at the same issue $t$, rank each arm by decreasing calibrated gain and activate the first $\lfloor c n_t\rfloor$. Use a shared outcome-independent tie order. Freeze a primary fraction $0<c<1$ before testing. Do not rank an early decision against future origins. If simultaneous decisions are impossible, label a pooled ranking as retrospective only. The quota may force negative scores; it diagnoses ranking, not deployment. Disclose ties, forced activations, nonzero proposals, exclusions, refusals and fallbacks. A quota selecting nobody or everybody cannot distinguish selectors. Without enough informative issues, report the comparison as inconclusive.

Let $\mathcal I$ denote the same complete evaluation paths as in (19), including fallbacks. Set the contribution of absent proposals to zero without imputing a missing explanation. Define $\mathcal S_+$ and $\mathcal S_-$ as origins activated only by F7 and only by F6 respectively. Equal quotas imply $|\mathcal S_+|=|\mathcal S_-|=m_{\mathrm{swap}}$.

$$
\begin{aligned}
\Delta_{76}(c)&=L_{\mathrm{path}}^{(6)}-L_{\mathrm{path}}^{(7)}
=\frac{1}{n}\sum_{i\in\mathcal I}(a_{7i}-a_{6i})G_i\\
&=\frac{m_{\mathrm{swap}}}{n}
\left(\overline G_{\mathcal S_+}-\overline G_{\mathcal S_-}\right)
\qquad(m_{\mathrm{swap}}>0).
\end{aligned}
\tag{35}
$$

**Proof.** For a binary decision the path loss is the baseline loss minus the decision times (31). Subtraction cancels the common forecasts. Identical decisions cancel as well. The final line groups the remaining terms; with no swaps the first line is zero and the two means are undefined. Preserve complete issue cohorts in the matched calculation. If any required outcome is missing, withhold the whole affected cohort from the paired endpoint, disclose attrition and do not rerank after observing outcomes.

### 7.5 What would falsify the explanation?

Use a shifted evaluation set disjoint from representation selection, utility fitting and calibration. Enforce the release and holdout rules of Sections 5.5 and 5.6. Use paired country and calendar-block resampling with entire paths intact, rebuilding paired quotas within each sampled issue. A positive one-sided 95% lower bound for (35) at the prespecified coverage supports decision value, subject to the declared multiplicity adjustment. Report all leads, especially the terminal error, changes, swaps and native policy outcomes. A positive path average does not imply better performance at every lead. Do not apply the binary assignment-loss bounds to continuous gains.

Require separate specificity checks before attributing any advantage to alignment. Compare against each map alone, mean agreement, an unadjusted agreement score, a shared forecast map, and a flexible joint learner with both maps and the same reference information. Repeat the complete development procedure with a matched alternative episode and with lead labels permuted relative to the fixed correction. Keep outcomes at their true leads. Preserve reference-bank size and avoid matching a placebo episode to itself. Control for shared recency, signed adjustments and the concentration of their magnitudes. Test the aligned rule against these controls using prespecified paired contrasts. The statistic is deterministic given its inputs: it can help finite-sample decisions, not create information beyond the full maps, reference and adjustments.

[HRX](https://arxiv.org/pdf/2609.12639v3) distinguishes model response by lead, [PRR](https://arxiv.org/pdf/2608.23221v3) separates retrieval from utility, and [Masood et al.](https://doi.org/10.1007/s44163-026-02012-6) distinguish aggregate diagnostics from individual decisions. If alignment does not beat the matched utility control, retain it for diagnosis only. If the advantage persists with mismatched episodes or leads, do not claim episode or lead specificity.

### 7.6 Conditions for transfer to Colombia

Colombia enters once as a held-out economy, with its history available at the issue but no Colombian observations used to fit the transport model. Separately report local rolling adaptation after domestic data are admitted. Compare on common dates. Do not use the results of either condition to select a model for the other. A positive result is neither a causal statement nor evidence for subnational transfer.

This study forecasts unemployment. Participation and employment are contextual checks, not predicted outcomes. The following identity limits interpretation in any future joint application. For compatible unemployment, employment and participation rates in percent with $p>0$,

$$
\mathcal B(u,e,p)=u-100(1-e/p),\qquad
\mathcal B(u+d,e,p)=\mathcal B(u,e,p)+d .
\tag{36}
$$

A nonzero scalar change breaks a coherent triple if the other rates stay fixed. For transfer, reconcile both possible joint forecasts with the same rule $\mathcal R$, without observed future rates. Write $\mathbf v^0_{ih}$ for the baseline, $\mathbf v^1_{ih}$ for its candidate and $[\cdot]_u$ for unemployment.

$$
\begin{aligned}
b^{\mathrm{joint}}_{ih}&=[\mathcal R(\mathbf v^0_{ih})]_u,\\
d^{\mathrm{joint}}_{ih}&=[\mathcal R(\mathbf v^1_{ih})]_u-b^{\mathrm{joint}}_{ih}.
\end{aligned}
\tag{37}
$$

These are boundary checks only. No joint or territorial estimator is required for this paper. Do not report a scalar improvement as improved accounting consistency.

### 7.7 Independent horizon structure and country links

For complete training origins let $X$ stack the standardized F0 predictors, $Y$ the four direct changes and $W_{\rm row}$ the diagonal matrix of nonnegative country-balanced row weights summing to one. Let $D_H$ be the first-difference matrix acting along leads. Fit intercepts separately by weighted centering. A controlled extension of F0 solves

$$
\underset{B}{\operatorname{minimize}}\quad
\|W_{\rm row}^{1/2}(Y-XB)\|_F^2+\alpha_{\rm rid}\|B\|_F^2+
\gamma_{\rm lead}\|BD_H^\top\|_F^2 .
\tag{38}
$$

Use $\alpha_{\rm rid}>0$ and $\gamma_{\rm lead}\geq 0$. With $B\in\mathbb{R}^{p\times H}$ and first-difference matrix $D_H\in\mathbb{R}^{(H-1)\times H}$, setting the matrix gradient to zero yields the unique vectorized normal equation

$$
\left(I_H\otimes X^\top W_{\rm row}X+\alpha_{\rm rid}I_{pH}+\gamma_{\rm lead}(D_H^\top D_H\otimes I_p)\right)\operatorname{vec}(B)=\operatorname{vec}(X^\top W_{\rm row}Y).
$$

Because $X^\top W_{\rm row}X\succeq 0$, $D_H^\top D_H\succeq 0$, $\gamma_{\rm lead}\geq 0$ and $\alpha_{\rm rid}>0$, the coefficient matrix is strictly symmetric positive definite, guaranteeing a unique global minimizer (of dimension $pH\times pH=40\times 40$ on the F0 track). At zero coupling this reduces exactly to four direct ridge problems with a common penalty and support. A vector output alone is not evidence of sharing across leads. A positive coupling penalizes differences between adjacent slope vectors, not changes in the observed unemployment rate. Compare this restriction with four single-lead fits and with a shared neural encoder returning four outputs. Never choose the coupling by the final trajectory.

Keep an independent post-hoc comparison at two resolutions. At each origin, query the same admissible historical positions in the prototype and forecast pipelines as in (27). At cohort level, compare between-cluster shares of labour-indicator variation with group contributions to a separately fitted multivariate predictor. Context is not an input attribution of the univariate assignment. Neither comparison can change the gate. A forecast trained on the same representation is a probe, not independent corroboration.

Let $a(i)$ denote the recipient economy of query $i$ and $a(j)$ the source of donor $j$. For the actual F5 adjustment define the signed source contribution and its frozen-deletion contrast:

$$
\begin{aligned}
C^{\rm src}_{ib h}
 &= A_i\lambda_h\sum_{j\in\mathcal N_i:\ a(j)=b} w_{ij}e_{jh},\\
V_{b\to a,h}
 &= \operatorname{mean}_{i:\ a(i)=a}
 \left[|y_{ih}-(\widehat U^{\rm FG}_{ih}-C^{\rm src}_{ib h})|
       -|y_{ih}-\widehat U^{\rm FG}_{ih}|\right].
\end{aligned}
\tag{39}
$$

Set contributions to zero on fallback. Their sum over sources is exactly the adjustment in (18). Removing a term without renormalizing asks what that contribution did on the issued path. Positive values of (39) indicate lower absolute loss with the source present. Effects on absolute loss do not add across sources. Require a prespecified minimum exposure count $n_{b\to a,h}\geq n_{\min}$ before reporting a numerical edge value; below that floor report only counts and mark the edge sparse/unresolved. A separate removal that rebuilds the donor set asks about replacement, and a training-country exclusion asks about pooling. Neither is (39). Report counts alongside every edge; no eligible exposure is not a measured zero effect. These are directed predictive relationships, never causal flows.

The historical guide below supplies background only. The current design does not assume that discrete clusters exist.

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
