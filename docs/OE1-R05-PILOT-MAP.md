# FG-TPL | Local pilot implementation map

**Research direction.** Review the independent [r06 proposal](independent-r06-v06/r06-proposal.md) and [v06 experimental design](independent-r06-v06/v06-experiments.md) before further work. The earlier registered r05/v05 and the historical pilot bindings below document previous work only. They are not instructions to reuse those forecast inputs. Only definitions and dates may be harmonized with other projects. This article must build its own source ledger and fit all of its own models. No data access, fitting or publication is authorized here.

## Priority: explain or decline a historical analogy

The [independent v06 draft](independent-r06-v06/v06-experiments.md)
retains E3 and separates it from the E5/E5g forecasting extension. The
previous two-section preview is withdrawn and must not be registered.

The next question is whether the explanation identifies what the **assignment actually depends on** and whether withholding unsupported analogies reduces mismatch at the same coverage. These are the co-primary H1b and H1c questions in E3. The D0–D5 losses in E2 are auxiliary representation diagnostics. Retain those results; do not choose an encoder from one validation seed or introduce extra weight for crises. Use shocks as stress tests. A common shock date alone should not establish a match.

### Post-hoc route to assess before any new training

1. **Fix what is being explained.** Start with W8 (W4 sensitivity). For a development feasibility test, use the registered convolutional reference and a direct normalized-shape control on identical histories. A saved encoder maps histories to coordinates, not to an observed analogue. Select the number of medoids and the observed representatives on training data only. Freeze the preprocessing, encoder, reference bank, distance and tie rule. Keep the nearest competitor and margin. Do not use masked reconstruction error as an assignment score.
2. **Audit the frozen assignment (H1b).** Replace plausible interior segments with compatible earlier training histories. Recompute normalization and call the same assignment, never refitting after an edit. Compare the selected segment against nonoverlapping controls matched on length, season, boundary change and displacement, and against a random selector with the same budget. Separate discovery, decision and independent audit draws. Audit all commonly supported queries before rejection. A large response everywhere is fragility, not a faithful explanation.
3. **Test refusal (H1c).** Use training-only, aligned resamples for stability. Calibrate decision thresholds on development and lock them before held-out use. B7 requires margin, stability and selective response. Compare it with B4 (margin and stability), B5 (general resistance to edits) and the matched placebo over the same supported coverage grid. Distinguish missing evidence from a failed test. Only labelled simulation identifies mismatch; development checks cannot confirm either hypothesis.
4. **Interpret the match (E4).** Show the observed query, medoid, runner-up and decisive quarters, with the raw level and changes in percentage points. Add age, education, participation and employment only after matching. Similar headline trajectories may reflect different labour-market adjustments. Report the difference and any refusal reasons, not a causal narrative.

This separates three operations: reading frozen weights, fitting a reference bank and calibrating a reporting policy. Only the first is immediately available from the encoder files. The second and third need their own training-side evidence but need not update encoder weights. A fixed-encoder bootstrap measures stability conditional on that encoder, not end-to-end retraining stability. Keep selection folds independent of encoder training for any confirmatory claim.

### Published motivation and independent extension

- **Colombia.** [Pérez-Rosero et al., Figure 13](https://www.mdpi.com/2079-3197/13/5/116) [verified: 2026-12-20] compare supervised GP relevance with unsupervised UL-Biplot relevance. The kernel parameters are learned; comparison of the two readings follows fitting. A local biplot can locate similar episodes and contextual variables, but proximity in the display does not verify the original assignment.
- **Independent forecast.** E5 uses an internally estimated direct ridge anchor, the quarterly GP adaptation, N-HiTS, TFT and matched controls. Compare iTransformer within the multivariate track. E5g compares the assignment with each lead of the same internally generated forecast. E5 separates donor contributions, removal effects and foreign-information value from historical similarity. An attribution vector is not a causal effect.
- **Contribution to test.** [GALACTIC](https://arxiv.org/abs/2603.05318) [verified: 2026-12-20] already studies counterfactual explanations for time-series clustering. The research question here is the incremental value of an independently audited explanation for deciding when to report an economic analogy, not whether a cluster can be explained post hoc.

### Feasibility boundary

At target revision d7af842 the 28 R-series and 24 D-series checkpoints loaded without optimization. Four D0/R0 pairs have identical named tensors. All 52 files accepted a query, interior edits and the unchanged query again using two fixed toy references. This is an interface check only, not a fitted prototype bank or a faithfulness result. W8 has five interior two-quarter starts; W4 has two interior singleton starts and no disjoint pair of interior two-quarter blocks.

The [frozen assignment and audit](../implementations/fg-tpl/src/FG_TPL_Benchmark/wiring.py) already separate explanation from fitting. Use the [E3 contract](../implementations/fg-tpl/FG-TPL/Selection-design.md) for admissibility and audit. Do not call the existing deep `fit_fold` path to reuse weights: it initializes and fits an encoder. A future pilot needs a frozen-checkpoint path, verified medoids, training-only donor support and separate calibration. No such pilot is reported here.

## Historical implementation boundary (not the new forecasting specification)

Local target: `implementations/fg-tpl`, product `FG-TPL/`, package `src/FG_TPL/`, harness `src/FG_TPL_Benchmark/`. Isolate dependencies in the new target's own virtual environment. Prefer CPU PyTorch for the masked convolutional encoder and optional Transformer, NumPy for the reference path and reservoir. Check availability before adding dependencies. No use of the Hamiltonian training environment. Do not change the r04 code, copy old results as new evidence, override a source licence or launch a run.

**Revision binding.** Proposal `research-concept-faithfulness-gated-temporal-prototype-learning-r05.md` and protocol `experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v02.md`. SHA-256 digests: `d1c445890ac7c81b9372dea70c9c312efb0942857e68a3ffe3821e3d0d734afc` and `b8aadd1b082bad4f517e9acd230f86e6d523e151c13481f20e64f16a698050f7`. The v02 change affects E5/E5g only. The pilot retains the original E0–E3 design and v01 data snapshot; this is not full-experiment gate approval.

**Premises.** Predict an observed training medoid or decline an analogy. Real assignment evidence uses paired held-out country episodes with country and calendar dependence. For synthetic error, the independent unit is the generated panel. The mismatch rate at matched coverage should be lower with B7 than with B4, B5 and the random-segment placebo. H1b separately requires greater preselection flip contrasts against matched segments and placebo. There are no true macroeconomic class labels in the real panel. Seeds are not countries.

## Build in dependency order

| Stage | Mathematical responsibility | Proposed modules | Checks blocking a handoff |
|---|---|---|---|
| E0 | Equations 1 to 3, origin and break constraints | `panel.py`, `windows.py` | Digest mismatch, repeated keys, survey change, hidden-value leakage, raw-period overlap, late input, missing auxiliary permission or calendar evidence. |
| E1 | Equation 12, synthetic process and truth masks | `simulation.py` | Independent panel draws; four discrete shapes, continuous alternatives, nuisance and common-shock nulls. Withhold the new delayed-shock and sign-switch family. Labels are scoring metadata only. |
| E2 | Equations 4 to 6, shape distortion and stability | `encoders.py`, `prototypes.py` | Compare identity, recurrent reservoir and masked convolution on identical histories. Show the mask cannot leak through normalization, even for a hidden singleton peak. Verify nearest observed training representative and train-only alignment. |
| E3 | Equations 7 to 11, 13 to 15 and 20 to 25 | `interventions.py`, `geometry.py`, `policies.py`, `evaluation.py` | Separate discovery, gate and audit; score the original model. B0 through B11 and placebo, common vs pair-specific support, failed searches, reranking and typed refusals. |
| Pilot harness | Evidence and controls | `FG_TPL_Benchmark/benchmark.py` | Plan by default. Require explicit execution for generation, fitting and result writing. Bind all model, data, split and seed identities. No overwrite of a prior record. |

The four-output forecasting probe, F6/F7 and reconciliation belong to later stages. Do not interpret nonlinear encoder distances as the analytic radius in the identity space. Real label-free data can test H1b and support diagnostics, not H1c mismatch.

## Synthetic E2 follow-up

The [R0–R5 supplement](OE1-R05-REGULARIZATION.md) specifies the planned
paired reconstruction ablation. It is separate from the v02 encoder pilot
and its existing checkpoints. Smith registered it in v03. The original
pilot stays pinned to v02. The [v03 resource assessment](OE1-R05-V03-RESOURCES.md)
separates the new workload from the prior pilot and does not authorize fitting.

The [registered v04 supplement](OE1-R05-V04-THREE-AXIS.md) adds secondary
robust and economic diagnostics to the same frozen reconstructions. It
preserves the v03 ablation decision, checkpoints and training provenance.

The [registered v05 study](OE1-R05-V05-DYNAMIC-LOSSES.md) separates change
magnitude, direction, sign reflection and mask coverage. The D-series uses
its own protocol binding and does not supersede any saved v02–v04 evidence.

## Scope of the first verification

- **E0.** Consume the existing 28 country folds; do not regenerate them. Derive the four group exclusions from the same roster. Mask every reserved raw period before any fitting or draw library. The ILOSTAT-only calendar is an upper screen: never admit it as the final union. Retain zero-support countries in reports.
- **E1.** For pipeline verification only, use a tiny independent panel per mechanism, never the protocol's testing library. The Smith classification and EEG generators do not implement the required processes. Do not mark such a generic fixture as the E1 dataset.
- **E2.** Primary: eight quarters with two adjacent positions hidden. Four-quarter sensitivity hides one. The recurrent reservoir has 32 states, spectral radius 0.8 and a last-state readout. The primary autoencoder has two width-three, 16-channel convolution layers, a four-coordinate bottleneck and a symmetric decoder. Use a visible-only normalization floor, explicit mask, hidden-only squared error, Adam at 0.001, batches of 32, 80 epochs at most and patience 8. Evaluate two through six medoids via training-only inner folds. A small masked Transformer is a separate challenger, not a substitute for the convolutional encoder.
- **E3.** Use the same admissible populations, edit budgets, model fit and calendar strata on both sides. The full protocol calls for 64 valid edits per block and phase, up to 512 attempts, and 200 stability refits. One flip proportion from 64 independent draws has maximum conditional standard error 0.0625. That is simulation noise for one block, not an interval on an economic effect. A smoke fixture cannot establish superiority.

The proposed first local smoke uses one split and seed 1701, simulation stream 2711, edit stream 3711 and resampling stream 4711. It is limited to the E0/E1/E2/E3 caps of 2/2/3/4 minutes (11 total). It checks the masked forward pass and a bounded engineering fixture. It is not the ten-start evaluation or a full campaign. No wall time is claimed without a new timing probe.

## Why not rebind the old target?

The legacy repository has an executed notebook and results outside its tracked commit. Its independent-episode premises, fixed number of medoids and identity features differ from a panel generator with a learned embedding. The r04 test suite passed 29 cases and skipped two optional cases. Under the r05 verification, five modules point at sections whose text changed; three reference unchanged sections but still name r04. This reports document reach, not proof of eight mathematical defects.

- Structure: OK, no unresolved paths or LFS objects. Prior-work package absent; local internal comparators are not external replications.
- Fidelity: drift. Position: stale. Agreements: open. Report: drift due to undeclared sidecars. Audit and validation: incomplete. Some notebook prose and symbols need review. The old benchmark identifies r04.
- Search and distribution: none. Remote execution: absent. Notebook coupling is present. No declared blocking, optional, production, placement or step-notebook gaps. No declared level ladder or named record map. These checks cannot certify a new r05 run.

The existing archive is evidence of the earlier synthetic order test, not evidence of panel transfer, deep representation quality or forecast gains.
