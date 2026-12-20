# W8–H4 retrospective crosswalk for OE1 and OE2
Branch feat/oe1-r05-pilot; local only, ask-on-risk. Forecast 190 authored lines plus generated metadata.
Checks: independent keys, calendar arithmetic, Smith preview, Morfeo structure and offline PDF.

## Specs
- S1. “las ventanas no son comparables con las de hamiltonianoeconomia? la idea es dejar los datos lo mas parecidos posibles para luego contrastar en la tesis economiaDiego” Align the calendar and definitions, without replacing either study design.
- S2. “¿Apruebas que armonice ambos proyectos con este esquema W8–H4 y prepare el inventario común de las 252 trayectorias, todavía sin entrenar modelos?” → “si”. Cross-check frozen E16 metadata, add the local OE1 protocol supplement and align the active Morfeo methodology. No training, publication, auxiliary license change or alteration to OE2.

## Tasks
- T1 [S1,S2] checked 44dd0d0 | inline, after read-only cross-repository mapping | reconcile all 252 keys and document a reproducible local inventory.
- T2 [S1,S2] checked 78a31e2 | inline, depends on T1 | make the comparison explicit in the OE1 protocol supplement and Smith preview.
- T3 [S1,S2] checked locally (ignored Morfeo run; no thesis commit) | inline, depends on T1/T2 | align Morfeo in its active ignored proposal, verify and rebuild locally.

## Log
- L1 “si” to “¿Apruebas que armonice ambos proyectos con este esquema W8–H4 y prepare el inventario común de las 252 trayectorias, todavía sin entrenar modelos?”
- L2 Separate deliverables require tracking. No production behavior change: structural checks on generated data and documents instead of behavioral RED. Active Morfeo proposal is ignored in economiaDiego and not available in a fresh checkout. Preserve local author files, do not force-add them. Maintain independent cohort and release decisions. RDD disabled/unmanaged. Risk: none.
- L3 Independent E10 complete keys and E16 single-fit archive keys agree exactly (252). The 28-by-9 readback checked dates, all four screening intervals and the CSV digest. Main-only 234/173, distinct from historical 232/155. No scores, auxiliary rows, models or authorizations used. RDD disabled.
- L4 Smith STATUS latest v01. E5 resolved and previewed in the native engine. One decision, two patches (not one as initially assumed), no warnings or lost atoms, awaiting_acceptance. Exact insertion persisted in the protocol supplement. No lineage change.
- L5 Edited 57_data.tex and 60_methodology.tex in ../economiaDiego/proposals/2026-12-tesis-desempleo/redaccion/sections. Copied the identical CSV and JSON to artefactos/tesis/OE1-OE2-W8-H4. Prior sources and PDF preserved under artefactos/reestructuracion/w8-h4-before-20261220.tar.gz. Delegated offline build succeeded. Both structural checks returned zero errors and warnings, also on parent readback. PDF 68 pages, shared calendar on PDF 42 and method on PDF 55. No overfull boxes or unresolved references; 85 underfull notices. No changes to the thesis structure, references or gates.
- L6 Closing checks: all pinned input hashes unchanged, including the six OE2 archives and two panel copies. A concurrent OE2 manuscript update was left alone. CSV SHA-256 04bc9c46931fa8a88e3b8d8eade24658b48d9586a392467aa2e4ea2bbcb77453. Local commits contain 57 authored annex lines plus tracking and 320 generated lines. No model runs. Smith v02 publication and Eurostat authorization remain separate human decisions. Risk: none.
