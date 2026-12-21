# OE1 | How much information could reach the forecast decision?

20 December 2026. Outcome-blind feasibility note for the [r05 design](OE1-R05-EXPERIMENTAL-DESIGN.md) and [its diagram](OE1-R05-EXPERIMENTAL-DESIGN.pdf#page=2). No encoder, policy or forecast was fitted. The bounds use only identifiers, nonmissing headline observations and break flags. They are not evidence for H1g.

## Calendar limits before any model sees a query

The main planning case uses eight historical quarters and four future targets. For a period of L quarters, at most L minus eleven starts fit entirely inside it. The [audit rows](OE1-R05-E0-CALENDAR-BOUNDS.csv) are overlapping country-origin pairs, not independent samples.

| Stage | Nominal origins | Max. dates | Raw pairs | Strict calendar | With two clean prior annual cycles | Proposed minimum |
|:--|:--|--:|--:|--:|--:|:--|
| Utility training | 2015Q4 to 2017Q4 | 9 | 252 | 231 | 186 | 100 cases |
| Later calibration | 2020Q4 to 2021Q4 | 5 | 140 | 82 | 82 | 50 cases on at least four issues |
| Previously seen replay | 2022Q4 to 2024Q4 | 9 | 252 | 232 | 155 | Descriptive only |

The fit and calibration periods cover 2014 through 2018 and 2019 through 2022. The replay fixes target quarters within 2023 through 2025; its earlier inputs are historical context. Purge overlapping examples from the fitted side for a strict replay. Do not count a training or calibration row that does not survive this purge. A training snapshot can precede a test target but still postdate the nominal issue. Audit each checkpoint separately. An as-of version may be missing for an entire date.

**Calibration is the bottleneck.** Losing more than 32 of the 82 calendar candidates rules out the proposed minimum even before checking the number of distinct dates. The minimum needs at least 61% of these candidates. Eligibility also requires a B7 match, mature donor errors, a nonzero adjustment, independent maps, enough reference episodes and the correct release history. The 82 cases are not an estimate of how many will qualify. Do not multiply them by the earlier synthetic acceptance rate or count ten fits as ten economies.

## Reproduction

Use the SHA-256 versions listed in the [data guidance](../guidance/data-paper/oe1-quarterly-panel.md). For each country build a quarterly presence mask for nonmissing une15, excluding any main-panel brk flag and the union of quarterly is_break flags in the contrast file after normalizing date keys. For each permitted origin o count the country only if all quarters o minus seven through o plus four pass. For the seasonal sensitivity extend the start back to o minus fifteen. Keep the end fixed. The last eight earlier observations are past-only context for seasonal estimation; they are not extra labels. The calculation does not inspect magnitudes, errors or forecast decisions. It is stricter than permitting a break at the first observation. See also the [earlier screen](OE1-R05-CALENDAR-SUPPORT.csv).

## What makes a comparison informative

The assignment tests may hold out one country. A quota within that single case can never compare the correction rankings. In a common cohort of size n with k interventions per rule, at most min(k, n minus k) cases can move from F6-only to F7-only. The proposed half quota maximizes that ceiling, not the expected gain. Identical rankings yield zero swaps even at full support. The native policy instead uses positive calibrated utility and can abstain everywhere.

Keep three levels separate:

1. **Development and simulation:** exercise the mechanism under known truth. Reuse neither old test labels nor the order pilot as new evidence.
2. **Temporal replay:** examine all synchronous, eligible cases at the same timestamp. If only nominal origins exist, label the result retrospective. Do not pool dates to fill a quota.
3. **Prospective confirmation:** check the dated archive first. A conservative floor of eight nonoverlapping twelve-quarter blocks requires 96 quarterly issues, not 96 countries or seeds. The current nine-origin replay cannot meet it. The thesis can report a descriptive forecast study and an independently evaluated assignment study without claiming prospective gain.

## Smith handoff

No managed experiment version has been published. The editable design file is the proposed instruction body for Smith, not an engine receipt. The local dry run used a source window of 4,184 bytes. It included the complete data card and only the introductory context of historical r01 because the engine orders proposal files by name. It reported SOURCE_WINDOW_TRUNCATED. The design explicitly binds the separately read r05 by its exact digest and accounts for equations 1 through 37. Do not treat the automatic excerpt as a full r05 import. Recheck this boundary, the data card and the exact design before any registration. No proposal revision, existing run or gate was updated by the dry run.
