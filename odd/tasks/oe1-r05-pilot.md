# OE1 | Data preparation and deep pilot for r05
Branch feat/oe1-r05-pilot; local only, ask-on-risk. Estimate 1,000 to 1,800 authored lines excluding outputs.
Checks: Smith dataset records and cohort invariants; target-only Python pytest, native proposal verification and smoke preflight.

## Specs
- S1. “¿Continuamos con la preparación de datos y la implementación del nuevo piloto E0–E3, incorporando ya las arquitecturas profundas?” → “si”. Prepare the v01 panel without moving the original inputs or using outcome labels for grouping.
- S2. Same approval, “implementación del nuevo piloto E0–E3, incorporando ya las arquitecturas profundas”. Keep the previous r04 evidence separate. Follow the Smith object mapping and independent launch gates.

## Tasks
- T1 [S1] partial (Eurostat approval pending) | delegated source licensing and data checks per datasets skill; inline consistency checks | 28 country folds verified in afc7e4e. Retrospective calendar only; no training-ready E0.
- T2 [S2] blocked on operator map approval | inline design and delegated Smith build after operator map approval | see docs/OE1-R05-PILOT-MAP.md; code and run pending.

## Log
- L1 “si” to “¿Continuamos con la preparación de datos y la implementación del nuevo piloto E0–E3, incorporando ya las arquitecturas profundas?”
- L2 Bound r05 (d1c44589) and v01 (f0ccac35). Before changes: Smith dataset registry empty. The old GCTF-Falsification target contains untracked pilot outputs and an executed notebook. Its r04 suite returned 29 passed, 2 skipped. Its structure is valid; the r05 comparison reports stale provenance in eight modules, stale position, report drift, validation and audit incomplete. Do not change the old target. Smith mapping approval remains separate from authorization to implement. No full runs, external compute, uploads or gate approvals.
- L3 Source scout and curator confirmed the official ILOSTAT aggregate and retained the separately refused Eurostat terms without override. Native QC warns about 15 fields with gaps. Development grid before the break union: 437 four-quarter / 202 eight-quarter candidates with two prior annual cycles. The latter has no DOM support. Three digests and all 1,092 calendar rows checked. No pseudo-labels: group is the geographic stratum only. The data cache remains untracked. RDD disabled/unmanaged, no application code changed.
- L4 Native QC and 28-fold split records, derived row-level calendar flags and a four-group roster committed locally. Generated outputs excluded from the authored-line estimate. No study target code written. Prior git state and hashes verified. Pilot product recommendation: a new local FG-TPL under implementations/fg-tpl. Before object materialization the operator must approve the r05/v01 mapping and premises; request Eurostat override separately before applying auxiliary flags. Do not import generic toy labels, approve a gate or launch training. Board phase 5.6 active. Risk: none (research metadata and planning only).
