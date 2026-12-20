**OE1   /   MATHEMATICAL PREVIEW      •      20 DECEMBER 2026**

# Should this analogy change the four-quarter forecast?

**Candidate r05, not registered.** The current Smith proposal is [r04](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r04.md). Only the additions are shown. The transfer example, evidence note and final checks are not part of the candidate text.

- H1g. At equal correction coverage in held-out economies or periods, adding episode-specific alignment between assignment sensitivity and lead-specific forecast sensitivity to a calibrated utility rule reduces four-quarter path MAE. Both rules must receive the same candidate correction at each issue.

**E5g.** Compare F6 with F7 on fixed four-quarter corrections. Test episode and lead specificity, shared versus independent encoders, and harm at each lead.

## 7. Does agreement between explanations help choose a forecast correction?

H1g concerns the fifth pillar. It asks when to act on an accepted analogy, not whether to accept it. Preserve H1a to H1f, the one-quarter criterion in (17), F0 to F5 and the original assignment rule in (10). Neither a positive H1g result nor an attractive explanation rescues an unsupported assignment. No end-to-end retraining of OE2 is part of this test.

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

For the primary comparison, let $b_h(\mathcal X_i)$ be lead $h$ of the separately trained, frozen OE2 forecast from issue history $\mathcal X_i$. Use output rates in percentage points, not internal network coordinates. Choose in advance a common set $\mathcal S_i$ of comparable block positions, aligned on the last observed quarter. Use one fixed length per analysis, not only the segment that maximized (8). Apply a valid edit of the same unemployment history to each pipeline, recomputing its derived inputs. Hold unrelated inputs fixed. Never supply future measurements or input variables at a release date at which they were unavailable.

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

\newpage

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

\newpage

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

\newpage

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

\newpage

### 7.6 Conditions for transfer to Colombia

F0 is a seasonal autoregressive neural hybrid (PSANH), not a Hamiltonian predictor. Its retrospective advantage over pooled LSTNet at one quarter did not persist at four. Its exploratory 252 paths use one fit per origin, not first-release data. Verify every donor cutoff. OE2 groups forecast attributions; OE1 compares observed histories. Three of four observed planes showed rotation beyond smoothed controls, but none supported a port-Hamiltonian reading. No such mechanism enters F6 or F7.

The primary OE1 task remains to explain or decline a historical analogy. H1g tests a scalar forecast correction. Joint rates require a separate OE2 extension and a distinct transfer test in OE3. For compatible unemployment, employment and participation rates in percent with $p>0$,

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

Recompute alignment and utility for the actual changes in (37). Calibrate on local development data. If reconciliation erases the proposed change, count a fallback. Report all three rates and their discrepancies before and after reconciliation. Never apply the three-month metropolitan margin to annual department outcomes. These conditions do not change H1e.

**Transfer example (constructed, not fitted).** If participation is 60% and employment is 54% of the same population, unemployment is 10%. A scalar increase of 0.5 percentage points in unemployment alone creates a discrepancy of 0.5 points. Holding participation fixed, employment would have to fall to 53.7% for unemployment of 10.5% to be consistent. This is an arithmetic illustration, not a direction to change employment mechanically. If the chosen reconciliation instead fixes both employment and participation, unemployment returns to 10% and the effective correction is zero.

**Evidence boundary.** The [Morfeo thesis proposal](../../economiaDiego/proposals/2026-12-tesis-desempleo/artefactos/tesis/EVIDENCE-ALIGNMENT.md) separates the 19-economy joint-rate pilot from the 28-economy PSANH evaluation. The latter is retrospective. The assignment experiment used synthetic episodes and the identity encoder. Neither supplies a measured benefit of alignment.

\newpage

## Checks for the proposed formulation

### What alignment can and cannot tell us

The following numbers are constructed, not measurements from the unemployment panel. Suppose the four absolute adjustments, in percentage points, are $(0.50,0.30,0.15,0.05)$. They already sum to one, so they also give the weights in (29). The same average agreement can conceal opposite alignment.

| Excess agreement by lead | Mean | Weighted mean | Alignment |
|:---|---:|---:|---:|
| 0.80, 0.60, 0.20, 0.00 | 0.40 | 0.61 | +0.21 |
| 0.00, 0.20, 0.60, 0.80 | 0.40 | 0.19 | -0.21 |
| 0.40, 0.40, 0.40, 0.40 | 0.40 | 0.40 | 0.00 |

**Direction check.** Keep the first row and let the observed baseline errors (truth minus baseline) be $(0.50,0.30,0.15,0.05)$. Applying exactly this adjustment eliminates the errors. Applying its negative doubles them. The alignment stays at $+0.21$, but the path gain changes from $+0.25$ to $-0.25$ percentage points. The sign reversal is a diagnostic, not an alternate proposal in the matched comparison.

**Decision check.** Suppose four eligible origins have realized gains $(0.35,-0.15,0.05,0.20)$. F6 selects the first two and F7 the first and fourth. Both activate on half the origins. Only one swap matters. From (35), the all-origin MAE improvement is $(0.20-(-0.15))/4=0.0875$ percentage points. The common first decision contributes nothing to this difference.

### Arithmetic checks, not fitted results

- For (30), all 24 permutations were enumerated for 16 pairs of four-lead vectors, including flat agreements and zero-weight leads. The permutation mean, variance and bound agreed with the formulas.
- For (32), the normalized-gain identity was checked on 2,040 signed pairs with nonzero adjustment. For (35), all 70 ordered pairs of equal-size selections over the four example origins matched direct loss differences, including identical decisions.
- All absolute discrepancies in these finite checks were below $10^{-12}$. These checks do not establish predictive improvement, calibration, transfer or scientific priority.

### Scope of the preview

The proposed changes are the H1g line, the E5g comparison and Section 7. The companion link would point to the new graph only upon registration. The existing hypotheses and equations (1) to (25) are preserved. The primary rate, feature and block support rules, reference-bank size, temporal cutoffs and multiplicity family must be specified before any confirmatory test. No forecast is trained or evaluated by this document.
