# FG-TPL | Local pilot implementation map

**Scope.** [r05](../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md) and [v02](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v02.md), E0 to E3 only. This is a map of the local code and tests, not a result or an authorization to launch. The official [data preparation status](../datasets/oe1-ilostat-quarterly/READINESS.md) is partial.

## Decision and boundary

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
