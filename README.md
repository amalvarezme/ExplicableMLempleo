# Explainable Unemployment Patterns Across Countries

This paper workspace is managed by `papersmith` 0.92.12.

- **Project**: `ExplicableMLempleo`
- **Research topic**: Explainable machine and deep learning for cross-country clustering of unemployment episodes
- **Configuration**: `papersmith.yaml`
- **Proposals**: `proposals/`
- **Implementations**: `implementations/`
- **Reference literature**: `guidance/reference-papers/`
- **Execution drops**: `kaggle-inbox/`

Framework files are synchronized with `smith upgrade`; research
artifacts remain protected by the workspace preservation contract.

## Paper

*FG-TPL: Faithfulness-Gated Temporal Prototype Learning for Reliable Unemployment Episode Analogies* (working draft).

- [Compiled PDF](https://amalvarezme.github.io/ExplicableMLempleo/snapshot/en/api/pdf.pdf)
- [Read-only project dashboard](https://amalvarezme.github.io/ExplicableMLempleo/)

Continuous margin drop is a better gating signal than label flips under synthetic
shift, but the complete rule does not improve on margin plus refit stability.
Results on the real panel are descriptive. The manuscript, proposals, protocols
and implementation stay in the local workspace; the dashboard is a dated snapshot.

## Research design

- [OE1 design on the 28-economy quarterly panel (shared with OE2)](docs/OE1-MIXED-PANEL-DESIGN.md)
- [OE1 provisional plausibility report (25-abstract pool & constellation)](docs/OE1-PLAUSIBILITY-REPORT.md)
- [Comparing unemployment episodes across countries: problem tree, hypotheses and proof of concept](docs/COMPARATIVE-UNEMPLOYMENT-DESIGN.md)
- [Initial research plan](docs/INITIAL-PLAN.md)
- [Candidate panel coverage](docs/data-coverage.csv)
- [Episode transfer: problem tree, pillars and tests](docs/EPISODE-TRANSFER-DESIGN.md)
- [Provisional plausibility and Smith status (earlier 22-abstract pass)](docs/PLAUSIBILITY-READBACK.md)

This is an experimental Smith workspace for explainable clustering of
country–time unemployment windows, separate from the Hamiltonian scenario
study. The raw panels and thesis are not vendored. Local tooling and research
files can be reviewed without the raw data or the resolver cache, which are not published.
