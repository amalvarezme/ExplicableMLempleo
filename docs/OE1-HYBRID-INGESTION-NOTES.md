# OE1 | Source checks for the four hybrid references

20 December 2026 · Companion to the [five-paper review](OE1-HYBRID-FULL-TEXT-REVIEW.md). The Colombian source was already in Smith. The links below use local PDF page numbers. The PDF is authoritative; the Markdown and its character offsets were left untouched.

| Source | Pages | Indexed display blocks | Markdown tables | Linked images | Reference rows |
|---|---:|---:|---:|---:|---:|
| [MURECAST](../guidance/reference-papers/jin-2026-murecast/jin-2026-murecast.pdf) | 24 | 25 | 4 | 13 | 49 |
| [PRR v3](../guidance/reference-papers/choi-prr-2608.23221v3/choi-prr-2608.23221v3.pdf) | 30 | 34 | 28 | 2 | 25 |
| [HRX v3](../guidance/reference-papers/lee-hrx-2609.12639v3/lee-hrx-2609.12639v3.pdf) | 50 | 10 | 53 | 14 | 69 |
| [Masood et al.](../guidance/reference-papers/masood-2026-explanation-audits/masood-2026-explanation-audits.pdf) | 38 | 34 | 16 | 12 | 40 |
| **Total** | **142** | **103** | **101** | **41** | **183** |

These are extraction counts, not a count of unique numbered equations, figures or bibliographic works. Each source folder includes the original PDF, Markdown and a JSON index with page ranges and references. All four PDF digests match the pre-ingestion copies.

## Reading corrections from the originals

- [MURECAST, p. 5, Eq. 1](../guidance/reference-papers/jin-2026-murecast/jin-2026-murecast.pdf#page=5). The base forecast uses capital **Y**, not the Greek upsilon in the extracted expression. Read it as $\widehat{\mathbf Y}^{0}_{t+1:t+H}=F_\theta(\mathbf X_{t-L+1:t},\mathbf C_t^h,\mathbf C_{t+1:t+H}^f,\mathbf A)$. Check subsequent target and residual symbols against the PDF as well.
- [MURECAST, p. 22](../guidance/reference-papers/jin-2026-murecast/jin-2026-murecast.pdf#page=22). The Markdown body ends early. The continuation discusses future drift-aware recalibration, broader networks and horizons, transfer to other forecasting backbones, repeated seeds and time-dependent uncertainty. These are future directions, not reported validations. See the same page for availability conditions on code, splits and logs.
- [HRX, p. 21, Appendix F.3](../guidance/reference-papers/lee-hrx-2609.12639v3/lee-hrx-2609.12639v3.pdf#page=21). Ignore stray markup before the first metric. Its definition is $\mathrm{Comprehensiveness}(h)=|R|^{-1}\sum_{\rho\in R}\varepsilon(h,\rho;v)$. This deletion error is relative to the unperturbed model output, not the realized future.
- [Masood et al., p. 7, Eq. 1](../guidance/reference-papers/masood-2026-explanation-audits/masood-2026-explanation-audits.pdf#page=7). The distribution-shift condition is $P_{\mathrm{tr}}(X,Y)\ne P_{\mathrm{te}}(X,Y)$. The extracted slash, equality and alignment characters do not represent a ratio.

The checks above are targeted, not a line-by-line certification. Verify any formula or numerical result used in the manuscript against its PDF page.
