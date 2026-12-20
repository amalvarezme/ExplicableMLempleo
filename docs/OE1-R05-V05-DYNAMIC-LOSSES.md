# E2 | Magnitude and direction of quarterly changes

**Registered locally in [v05](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v05.md) on 20 December 2026.** The block below was appended to E2 of [v04](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v04.md), immediately before E3. The [three-axis protocol](OE1-R05-V04-THREE-AXIS.md) and [r05 formulation](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md) remain unchanged. Registration is not authorization to train or evaluate.

[Six-page pre-registration reading copy](OE1-R05-V05-DYNAMIC-LOSSES.pdf) · The exact insertion follows. The evidence notes and mathematical checks after it are not part of the insertion.

## Registered insertion

### D0–D5 | A secondary synthetic reconstruction study

**Question.** Can an encoder reconstruct quarterly changes more accurately without sacrificing level accuracy? A large error on rises can reflect larger shocks, different event types or which endpoint is hidden. Do not infer a preference against rises from an unpaired comparison. Test both directions symmetrically. This study probes a failure mode of E2. It does not replace H1a, the R0–R5 decisions or the E5 forecast experiment.

**Coordinates.** D0 is the v04 R0 reference for each encoder and width, not a model chosen from validation. Use its visible mean, numerical floor and scale \(b_V\) for every D arm. Let \(H\) be the hidden block, \(V\) its complement, \(u_j\) the raw unemployment rate in percent and \(\widehat s_j\) the seasonal component estimated from the prior context. Copy visible endpoints exactly. Restore each hidden endpoint in the same view before differencing:

$$
\widetilde u_j =
\begin{cases}
u_j & j\in V,\\
\widehat s_j+\mu_V+b_V\widehat z_j & j\in H.
\end{cases}
\qquad
E_H=\{j\in\{2,\ldots,W\}: \{j-1,j\}\cap H\ne\varnothing\}.
$$

Use only adjacent pairs inside the same eligible window. Retain a pair with both endpoints hidden, using both predictions from that mask. Never bridge a break, a gap or two windows. Hidden targets enter the loss, not the input statistics.

**Common units.** For each width and split let \(q_W\) be the v04 training-only 95th percentile of absolute raw changes in percentage points (pp), using linear interpolation and one copy per eligible transition before masking. Freeze it for every arm and seed. If it is zero, nonfinite or unavailable, declare the dynamic comparison unsupported. Use this scale on every transition, not as a filter or a higher weight for tail events:

$$
d_j=\frac{u_j-u_{j-1}}{q_W},\qquad
\widehat d_j=\frac{\widetilde u_j-\widetilde u_{j-1}}{q_W},\qquad
L_{\rm rec}=\frac{1}{|H|}\sum_{j\in H}
\left(\frac{\widetilde u_j-u_j}{b_V}\right)^2 .
$$

**Why not add a second squared residual?** With one hidden position \(h\) in W4, the error on every affected first difference is either \(e_h\) or \(-e_h\), where \(e_h=\widetilde u_h-u_h\). Averaging its square gives \(e_h^2\) again, before scaling. Changing the denominator reweights that residual but adds no new temporal relation. In W8, the interior of the hidden pair instead contributes \((e_{h+1}-e_h)^2\). To keep the question comparable, separate the size of a first difference from its sign at both widths.

### Dynamic loss and ablations

**Magnitude.** Smooth the absolute value near zero with \(\eta=0.01\) in dimensionless units. Use a Huber penalty on the difference of magnitudes. It limits the slope for large discrepancies but intentionally cannot distinguish a rise from an equal fall:

$$
g(a)=\sqrt{a^2+\eta^2}-\eta,\qquad
\rho(t)=
\begin{cases}
t^2/2 & |t|\leq 1,\\
|t|-1/2 & |t|>1.
\end{cases}
$$

$$
L_{\rm mag}=\frac{1}{|E_H|}\sum_{j\in E_H}
\rho\bigl(g(\widehat d_j)-g(d_j)\bigr).
$$

**Direction.** Set \(\operatorname{sgn}(0)=0\) and \([a]_+=\max(a,0)\). Use a squared hinge with a margin capped at one training-scale unit. A flat target has no direction penalty. The term penalizes a wrong sign or insufficient movement in the right direction. It is not a pure classifier. Once the margin is met, this term alone offers no reward for increasing the prediction further.

$$
m_j=\min(|d_j|,1),\qquad
L_{\rm dir}=\frac{1}{2|E_H|}\sum_{j\in E_H}
\bigl[m_j-\operatorname{sgn}(d_j)\widehat d_j\bigr]_+^2 .
$$

**Joint objective.** Average the following per-window loss over the batch. Fix the coefficients before fitting. Equal coefficients do not imply equal gradient strengths. Log each component, the combined loss and component gradient norms separately. Do not optimize the weights on validation.

$$
L=L_{\rm rec}+\lambda_m L_{\rm mag}+\lambda_d L_{\rm dir}.
$$

| Parameter | Magnitude weight | Direction weight | Training intervention | Matched comparator |
| --- | --- | --- | --- | --- |
| D0 | 0 | 0 | Original R0 | Reference |
| D1 | 1 | 0 | Magnitude of first differences | D0 |
| D2 | 0 | 1 | Directional margin | D0 |
| D3 | 1 | 1 | Both terms | D0 |
| D4 | 1 | 1 | D3 plus random sign reflection | D3 |
| D5 | 1 | 1 | D3 plus position balancing | D3 |

**D4, reflection.** Independently replace each training presentation with probability one half by its reflection about 10 percent. Reflect the full synthetic history and prior context together: \(u'_j=20-u_j\), \(\widehat s'_j=-\widehat s_j\), \(\mu'_V=20-\mu_V\). The scale and mask are unchanged; normalized inputs, normalized targets and signed changes reverse sign. This is an artificial symmetry control, not a new observation or an economic claim. Never clip, duplicate or reflect evaluation inputs for the ordinary score. Use a separate random stream keyed by fit seed, epoch and episode; keep the number of updates fixed. Loss symmetry is not proof of encoder equivariance.

**D5, position balance.** Each episode visits the legal contiguous mask starts in an independently shuffled cycle, without replacement, across epochs. Let \(B\) denote the number of starts and \(c_j\) the number covering position \(j\). Replace only the reconstruction term in D5 by

$$
L_{\rm pos}=\sum_{j\in H}\frac{B}{W c_j}
\left(\frac{\widetilde u_j-u_j}{b_V}\right)^2 .
$$

For W4, \(B=4\) and every count is one; only the finite-sample schedule differs. For W8, \(B=7\) and the counts are \(1,2,2,2,2,2,2,1\). A complete cycle gives every position mean coefficient \(1/W\), not identical raw exposure. Do not renormalize within each mask. Keep all mask starts and the original averaging over affected transitions in the dynamic terms. Record incomplete cycles and realized counts at early stopping. D5 is a joint schedule-and-weight intervention; do not attribute its effect to either component alone.

### Paired evaluation and decision

**Controls and cost.** Reuse E2's synthetic training, validation and reserved evaluation IDs, with the shift family sealed. Pair convolution and Transformer runs within W4 and W8 on seeds 1701–1710. Hold initialization, training order and mask draws fixed across arms except for the declared interventions. Use Adam at 0.001, batches of 32, at most 80 epochs and patience eight. Stop on the unchanged v04 fixed-mask geometric validation MSE, not the new training loss. Record epoch zero separately and restore the earliest best trained epoch. No warm starts. This is an ablation, not a hyperparameter search. Budget 240 fits and at most 19,200 epochs before any valid reuse. Measure the new workload separately before execution. Do not change or reuse the reserved panels for development.

**Endpoint.** Freeze all checkpoints and the analysis plan before opening evaluation data. The D-block endpoint is change MAE in pp over all eligible within-window transitions, not only jumps. Average absolute signed-change residuals over masks that hide at least one endpoint, then over transitions within each panel and over paired seeds. Average panels within family and families equally. Compare on common support, report missing panels and never score an absent transition as zero. Keep v04 geometric MSE, robust MSE, level MAE and level MSE; report direction agreement on nonzero changes and signed attenuation separately for rises and falls. Include the visible-mean control without fitting it.

**Asymmetry diagnostics.** Show the distribution of observed magnitudes and the largest absolute change before the tables, with the v04 tie rule. Stratify by earlier-only, later-only and both-hidden masks, and compare mask types on transitions where each compared type is possible. Both-hidden is structurally absent in W4. Display the v04 abrupt strata, synthetic onset and common-shock flags, and their complements; flags are reporting metadata only. For a nonzero change, define signed attenuation in pp by

$$
A_j=q_W\left(|d_j|-\operatorname{sgn}(d_j)\widehat d_j\right).
$$

Positive values mean insufficient movement in the observed direction, including reversals; negative values mean overshoot. Report direction agreement as well. A predicted zero is a mismatch for a nonzero target. For a true zero include the error in overall MAE but do not assign a direction. After freezing, mirror the same view for a diagnostic paired sign check. Subtract absolute change error on the negative member from that on the positive member, with the same magnitude and mask. Average within original rise and fall groups separately, then give those groups equal weight. Report both groups to expose cancellation. Reflections never increase the sample size. Do not use post-event strata for fitting, selection or a claim of causal effects.

**Decision rule.** For the five matched contrasts in the table at each width and encoder, define effects as candidate minus comparator. Use one family of 20 two-sided paired sign tests across independent synthetic panels, Holm correction at 0.05, exact ties excluded and counted. The sign test addresses the balance of wins, not the mean. Report the equal-family mean difference and a descriptive 95% percentile interval from 4,999 paired whole-panel bootstrap draws within family, seed 4711. Keep every seed and mask of each sampled panel together. These contrasts are separate from the unchanged v04 R-arm family. A result is favorable only if the change MAE interval is entirely negative, the non-tied majority favors the candidate, the adjusted test rejects, and neither geometric nor original-unit level MSE increases on average. Missing paired support, all ties or an interval spanning zero are inconclusive. Report an error trade-off separately from a favorable result. Other contrasts are descriptive. No inference about real unemployment, generalization to a new regime or Hamiltonian dynamics follows from this diagnostic.

| Contrast | Width | Encoder | Panels | Change MAE difference (pp) | Interval | Wins | Ties | Raw p | Holm p | Geometric MSE difference | Level MSE difference | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 vs D0 | | | | | | | | | | | | |
| D2 vs D0 | | | | | | | | | | | | |
| D3 vs D0 | | | | | | | | | | | | |
| D4 vs D3 | | | | | | | | | | | | |
| D5 vs D3 | | | | | | | | | | | | |

| Direction | Arm | Mask type | Magnitude stratum | Onset or shock | Panels | Transitions | Signed attenuation (pp) | Direction agreement | Paired sign gap (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rise | | | | | | | | | |
| Fall | | | | | | | | | |

## Evidence and limits

The [v04 frozen replay](../implementations/fg-tpl/FG-TPL/Benchmarks/three-axis-v04/README.md) informed this design, so it is development evidence only. The experimental motivation is to distinguish damping from sign-specific error, not to claim that rises intrinsically deserve more weight.

- [Le Guen and Thome, NeurIPS 2019](https://proceedings.neurips.cc/paper_files/paper/2019/hash/466accbac9a66b805ba50e42ad715740-Abstract.html) [verified: 2026-12-20] distinguish shape and timing in forecasting. This design uses local masked differences, not their alignment objective.
- [Mathieu et al., ICLR 2016](https://arxiv.org/abs/1511.05440) [verified: 2026-12-20] motivate a gradient-magnitude comparison in video. The one-dimensional smoothed Huber variant and capped directional margin here are proposed controls, not a published unemployment benchmark.
- [Timer, ICML 2024](https://github.com/thuml/Large-Time-Series-Model/blob/main/scripts/imputation/README.md) [verified: 2026-12-20] illustrates hidden-segment scoring. It does not prescribe the D5 correction.
- [Lerch et al., Statistical Science 2017](https://arxiv.org/abs/1512.09244) [verified: 2026-12-20] discuss the risk of restricting evaluation to realized extremes. The primary D-block comparison uses the complete transition set.

## Mathematical checks outside the insertion

**One hidden quarter.** Let \(D\) be the first-difference operator, and set the residual on visible quarters to zero. When only position \(h\) is hidden, each row of \(D e\) incident to \(h\) is either \(e_h\) or \(-e_h\). There is one such row at an endpoint and two inside the window. The average signed-difference squared error is therefore exactly \(e_h^2\). Summing rather than averaging would silently weight interior masks twice as much as endpoint masks.

**Gradient and sign check.** For one affected transition set \(a=\widehat d_j\), \(s=\operatorname{sgn}(d_j)\) and \(t=g(a)-g(d_j)\). The derivatives before averaging are

$$
\frac{\partial\ell_{\rm mag}}{\partial a}=
\max(-1,\min(1,t))\frac{a}{\sqrt{a^2+\eta^2}},\qquad
\frac{\partial\ell_{\rm dir}}{\partial a}=-s[m_j-sa]_+ .
$$

The magnitude derivative is bounded by one and vanishes at a zero prediction. The directional derivative there equals \(-s m_j\), so a nonzero target still supplies a gradient at that edge. Opposing edges can cancel at a shared hidden position. For a unit rise and a unit fall prediction, the magnitude penalty is zero but the direction penalty is two. At the correct signed change both terms vanish. Simultaneously negating prediction and target leaves both losses unchanged. Their gradients can overlap; the ablation does not assume orthogonality.

**Back to a hidden output.** Let \(p_j\) denote the weighted sum of the two displayed derivatives for transition \(j\), with zero for missing edges. For \(h\in H\), the dynamic contribution to the derivative with respect to the normalized prediction is

$$
\frac{b_V}{q_W |E_H|}\,(p_h-p_{h+1}).
$$

This shows why unit coefficients are a reproducible starting point, not evidence that the losses are balanced. For a nearly flat visible history, the dynamic gradient on the normalized prediction can be small compared with the reconstruction gradient. Preserve the component diagnostics instead of adjusting the weights after observing validation.

**Position check.** For each position \(j\), summing its coefficient over its \(c_j\) appearances and dividing by \(B\) gives \(1/W\). In W8 an exact equal-probability inclusion scheme without weighting would force the second start to have probability zero: positions one and two require equal inclusion but the second can also be hidden by start two. Continuing the argument would remove starts four and six as well. D5 keeps those views rather than claiming equal exposure counts.
