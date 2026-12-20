# OE1 | Quarterly break lookup

Source: Eurostat, European Union, [EU Labour Force Survey](https://ec.europa.eu/eurostat/cache/metadata/en/employ_esms.htm), tables `lfsq_agaed`, `lfsq_ugad`, `lfsq_urgaed` and `une_ltu_q`. See the [Eurostat reuse notice](https://ec.europa.eu/eurostat/help/copyright-notice). The authors selected, normalized and combined the markers. These derived checks are not official statistics. Eurostat is not responsible for the authors' transformations or conclusions.

On 20 December 2026 the author authorized local academic preparation only, with attribution. Smith records an explicit exception (`overridden`), not a general licence change. No redistribution, upload or training. The extract and joined rows remain in the ignored local cache. Do not publish this lookup or treat it as a second sample.

## Reconstruct the local lookup

1. Check the local `colombia-contrast-panel` archives against the [data guidance](../../guidance/data-paper/oe1-quarterly-panel.md) and the combined manifest. Use only quarterly Eurostat break markers for the four named tables and registered countries. Normalize periods to year and quarter. Keep distinct country, table and quarter triples; require exact agreement with the filtered auxiliary ledger.
2. The 641 flagged source observations reduce to 22 table keys. The [QC report](qc.json) binds the extract at `.papersmith/cache/oe1-r05/eurostat/breaks.csv`. It has no missing or duplicate rows. The only warning is expected: frequency and provider are constant by design.
3. Collapse across tables before joining by country and quarter. Seven keys remain, two already flagged in ILOSTAT. Preserve the original 28 country folds. Smith reports no independent preparation for this lookup because the [main panel](../oe1-ilostat-quarterly/READINESS.md) owns the split.

The local auxiliary extract covers only North Macedonia, Montenegro and Serbia, with different start dates and gaps in Serbia. An absent marker elsewhere is not evidence of a complete Eurostat check. Retain coverage information in the local manifest and interpret all passes as conditional on the available records.
