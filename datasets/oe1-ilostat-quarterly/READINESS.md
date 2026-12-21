# OE1 | Geographic preparation and provisional calendar

20 December 2026. [Protocol v01](../../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v01.md) and [proposal r05](../../proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r05.md). No experiment was run. The native preparation entry covers the outer country partition only. It is not a training-ready E0 release.

## What is ready

The main statistical source is [ILOSTAT](https://ilostat.ilo.org/data/) (International Labour Organization, labour force survey aggregates). See [ILO reuse policy](https://www.ilo.org/rights-and-permissions) and [citation guidance](https://ilostat.ilo.org/about/dissemination-and-analysis/). Smith recorded CC BY 4.0 for this public source. The companion study selected and aligned published quarterly series. These checks use its dated local extract, not microdata, restricted records or a new download. The calendar and group summaries below are derived checks, not official statistics.

The [QC record](qc.json) covers 2,712 rows and 22 columns. All 2,712 country-quarter keys are distinct. The headline field is observed on all available rows; this does not imply a continuous calendar. Fifteen fields have missing entries, including 324 in the duration indicator. Do not impute these or use secondary coverage to select headline matches. Keep layer-specific population counts.

Use the official [country assignment](splits.json) as the outer fold key. Each of the 28 folds holds exactly one economy. Seed 1701 orders folds; it does not generate new observations. The native label called group is the existing geographic stratum, never an economic class, input target or clustering truth. The four group exclusions in the [scope file](e0-scope-v1.json) use the same roster, not another random split. An inner validation country must come only from the allowed training set. The source copy lives in an ignored local cache; restore it only from the pinned, authorized snapshot and only after checking its digest. Neither the source CSV nor any model is distributed here.

## Availability is not eligibility

[Calendar index](e0-calendar-v1.csv). Count disjoint histories on a common grid back from 2022Q4, including candidate slots without observations. Require every history position, then eight immediately preceding quarters for a past-only seasonal estimate. In this conservative screen reject any main-panel break flag in either interval, including the first observation, and any survey-source switch. There were 34 main-panel flags across the source snapshot. Counts below precede auxiliary breaks, holdout-specific purges, flatness, model checks and edit admissibility.

| History | Grid slots | Complete history, no main flag | Plus prior history and same source | Of those outside the shock embargo |
|:--|--:|--:|--:|--:|
| Four quarters | 644 | 527 | 437 | 376 |
| Eight quarters | 308 | 242 | 202 | 161 |

The shock embargo covers the entire history and its warm-up. The separate shock rows enumerate all four possible four-quarter starts in 2020Q2 to 2021Q4, and the sole eight-quarter start in 2020Q2 to 2022Q1. The latter is shock and recovery. Do not append these rows to the disjoint sample, count them as independent events or admit them to the corresponding training split.

| Stratum | Economies | Four-quarter candidates | Eight-quarter candidates |
|:--|--:|--:|--:|
| Europe | 19 | 353 | 167 |
| Balkans | 3 | 29 | 14 |
| Pacific Alliance | 4 | 42 | 17 |
| Other Latin America | 2 | 13 | 4 |

The Dominican Republic contributes no usable eight-quarter slot to this grid after warm-up. The four remaining slots in its two-country stratum all belong to Uruguay. With Uruguay withheld, that stratum therefore has no within-group donor on this grid. Preserve the fold and report unsupported comparisons; do not assign a donor from another stratum or interpret missing support as zero error.

## Retrospective W8–H4 preparation (v02)

[Protocol v02](../../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v02.md) retains the v01 panel and split. The ignored local cache at `.papersmith/cache/oe1-r05/w8-h4-v02/` preserves the [crosswalk](../../docs/OE1-OE2-W8-H4.csv) order and all 252 country–origin keys. Its manifest records the protocol, source and output hashes. No auxiliary data, imputation, fitting or scoring is involved.

- Build `inputs.csv` by looking up raw `une15` by country and quarter relative to each origin: lags 15–8 for seasonal context, then 7–0 for history. Copy only the two historical screens. The 26 missing values are all in the context of eight keys; keep them blank.
- Build `targets.csv` separately from leads 1–4 and the two full-path screens. Do not join these fields to inputs before freezing assignment decisions. There are no missing W8 or H4 values, but breaks and survey changes still matter.
- On ILOSTAT alone, 234 histories pass the W8 screen and 173 also pass the context screen. Extending each screen through H4 happens to preserve both counts in this snapshot. Neither count is the final scoring population.

## Combined retrospective screen (v02, 20 December 2026)

The [Eurostat lookup](../oe1-eurostat-breaks/README.md) adds five distinct break keys to the 34 ILOSTAT keys. Keep the original screens for comparison. The new local files under `.papersmith/cache/oe1-r05/e0-union-v02/` are separate from the main-only cache:

- `e0-calendar.csv` retains all 1,092 rows and counts auxiliary break quarters separately in the prior and history intervals. Require the main candidate screen and no auxiliary flag in either interval, including the first quarter. Of the development slots, 425 W4 and 195 W8 pass; 369 and 157 remain outside the shock embargo. The separate shock and recovery checks retain 72 W4 and 16 W8. Do not pool the latter with development.
- `inputs.csv` and `targets.csv` preserve all 252 ordered keys and raw fields. The combined W8 and extended screens cover [−7, 0] and [−15, 0] relative to origin. Only the target file extends each through +4. Use only historical fields for assignment. Both sets of screens yield 232 and 155 passes respectively; 155 is a calendar count across 20 economies, not an approved evaluation sample.
- `manifest.json` binds every source and output by SHA-256, records coverage and marks training and redistribution false. Its SHA-256 is `4bab5359d19624828790ab4cb09c79abf9472ed2d3cca8b6b98c429316849473`.

## What blocks final E0

The standard pilot inventory remains ILOSTAT-only. For explicit local inspection, call `FG_TPL.panel.load_checked_panel(workspace, auxiliary=EUROSTAT_V02)` using the pin from the same module. The result is `retrospective_break_union`, not an allowed training source. It reproduces the combined screens above. The training donor guard still rejects the override. No fitting, model-input authorization or first-release evidence follows from these screens.

Only a retrospective inventory is possible here. Source editions, publication times, model timestamps, the actual calibration intervals and matured donor forecasts still need separate checks. The [prior forecast screen](../../docs/OE1-R05-E0-FEASIBILITY.md) counts overlapping origins with future targets under a different audit. Its denominators must not be mixed with these disjoint development histories. Keep the synthetic research generator separate from generic classification or EEG fixtures.
