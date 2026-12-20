# E2 | Synthetic ablation resource assessment

20 December 2026 · [Protocol v03](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v03.md) · [Design](OE1-R05-REGULARIZATION.md) · [Counts, input hashes and no-fit measurements](OE1-R05-V03-RESOURCES.json)

**Update: [v03 single-epoch CPU timing completed](../implementations/fg-tpl/FG-TPL/Benchmarks/regularization-v03/README.md).**
All 28 configurations completed one epoch at seed 1701 (1,778 updates,
6.87 s process wall time, 288 MiB peak). At the 80-epoch ceiling the
measurement-based planning ranges are 16.90–25.35 minutes for R0–R5 and
2.84–4.27 minutes for R5b. The primary upper bound exceeds the local
20-minute threshold. No full run or external work was authorized.

The conditional scenarios below preceded the measurement and are retained
for provenance, not placement. The [existing design ledger](../implementations/fg-tpl/FG-TPL/Design/regularization.json)
was prepared from v02 plus the approved insertion. Its digest and the
published v03 digest are paired in the resource record. Do not change the
v02 pilot binding or pool its timing rows with future v03 measurements.

## Workload

Each width has two architectures and ten paired seeds. The six primary
arms give 120 fits per width; R5b adds 20 per width only if separately
requested. A batch of 32 gives 93 updates per W4 epoch (2,966 histories)
and 34 per W8 epoch (1,065 histories), retaining the final partial batch.
There are 729 and 255 validation windows respectively. One epoch in each
of the 28 distinct configurations would require 1,778 updates at one seed.

| Scope | Fits | Maximum epochs | Maximum updates | Same pilot stopping epochs | All fits at 80 epochs |
| --- | ---: | ---: | ---: | ---: | ---: |
| R0–R5 | 240 | 19,200 | 1,219,200 | 3.86 min | 28.00 min |
| R5b only | 40 | 3,200 | 203,200 | 0.64 min | 4.67 min |
| Combined | 280 | 22,400 | 1,422,400 | 4.50 min | 32.67 min |

The last two columns are **conditional scenarios, not measured durations,
confidence bounds or a Smith estimate**. For each encoder and width, use
the [previous fit time](../implementations/fg-tpl/FG-TPL/Results/synthetic-pilot-v02/summary.json)
divided by completed epochs and batches per epoch (2 for W8, 5 for W4).
Multiply by the new batch count, number of fits and assumed epochs, then sum.
The first scenario repeats each old stop (9 or 13); the second uses the
epoch cap. Neither is a runtime bound. The proxy spreads old validation and
fixed costs across batches and cannot measure the effects of Huber, AdamW,
dropout or new stopping behavior. It excludes setup, exhaustive evaluation,
bootstrap inference, serialization and reporting.

## Capacity checks

At target commit `fb4a530`, a single local process with four CPU threads
rebuilt the synthetic training and validation partitions, verified their
tensor and panel-span digests and recomputed the two training-only floors.
For each encoder, width and variant, it used seed 1701, evaluation mode,
disabled gradients and one pass over the paired batches plus fixed-mask
validation. Objectives and scores were finite. Parameters stayed byte-equal
and optimizer states empty. No reserved panel, real data or networked worker
was used. The recorded forward-only seconds **exclude** backward passes,
optimizer steps and active dropout. They are not epoch timings.

- Preparation: 0.25 s. Process peak: 288,064 KiB (281.3 MiB). This is not
  the training peak or a memory reservation for parallel workers.
- One best float32 parameter set per fit: 2,656,800 bytes primary and
  442,800 bytes extra for R5b, excluding optimizer state and container overhead.
- With 100 reserved panels of eight economies and 48 quarters, an eight-quarter
  warm-up leaves at most ten W4 or five W8 windows per economy. Before
  exclusions, each model has at most 32,000 or 28,000 mask views respectively.
  The primary block therefore has at most 7.2 million window-mask records.
  Three float32 scores per record alone take up to 86.4 MB, without identifiers,
  controls, diagnostics or formatting. Stream these by panel; do not assume
  every nominal history is supported.

## Original measurement boundary (now completed)

Obtain separate approval for one fresh synthetic epoch per configuration
before measuring actual updates. Use isolated v03 timing records for R0–R5
and R5b, the registered training and validation tensors, and no evaluation
access. Compare CPU settings on equivalent batches, record setup, peak
memory and training plus validation time, and check that no arm is missing.
Use Smith's native estimate and plan on those measurements, not the v02
timing file. At 80 epochs the primary workload alone would need less than
0.9843 ms per update including overhead to fit 20 minutes, even before the
native upper-bound margin. If the measured upper bound exceeds that limit,
do not launch the full block locally. Any remote measurement, transfer or
run needs separate authorization. No remote host has been measured here.
