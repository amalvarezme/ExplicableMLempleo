# W8–H4 | Common retrospective calendar for OE1 and OE2

Calendar annex for E0, E5 and E5g. [OE1 protocol v02](../experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v02.md) incorporates the [shared calendar and paired scoring rules](OE1-OE2-W8-H4-PROTOCOL.md) in E5. The [inventory](OE1-OE2-W8-H4.csv) and [input fingerprints](OE1-OE2-W8-H4.json) identify an existing evaluation universe, not new predictions. No result is used to choose a window. This annex does not authorize a run.

## Which observations correspond?

Match the country and the nominal last observed quarter **o**, not the year of the target alone. The shared input is the same quarterly ILOSTAT unemployment rate for ages 15 and over, in percentage points. Both copies of the 2,712-row main panel have the same SHA-256. The comparison uses the same eight raw observations, not the same fitted features. PSANH retains its multivariate predictors and preprocessing. FG-TPL compares historical shapes after a past-only seasonal adjustment.

| Field | Meaning |
|:--|:--|
| country, stratum, oe1_country_fold | ISO3, original geographic group and OE1 holdout ID. Never a truth class or the PSANH fit year. |
| origin, origin_index, archive_key | Nominal quarter, zero-based quarterly ordinal (four times year plus quarter minus one), and original OE2 lookup key. Not a public release date. |
| season_start, season_end | Two earlier annual cycles from o−15 to o−8 for the minimum context check, not extra forecast leads or an extension of W8. |
| history_start, history_end | Eight quarters from o−7 to o inclusive. Advance by one quarter only for the forecast comparison. |
| target_1 through target_4 | The four quarters o+1 to o+4, never inputs. Access outcome values only after eligibility and decisions have been frozen. |
| e16_fit_year | Year of target_1. Use that single frozen E16 fit for all four leads. |
| e10_spans_folds | One if the original per-lead evaluation would cross target-year fits. It is not an exclusion from E16. |
| ilostat_w8, ilostat_prior_w8 | Historical coverage without and with seasonal context. Only past observations may screen a query. |
| ilostat_w8_h4, ilostat_prior_w8_h4 | Retrospective calendar screens including the full target interval. Never feed these fields back to the classifier or gate. |
| auxiliary, common_eligibility, evidence | The auxiliary union is pending. A main-calendar failure rules out a strict full-path analysis; all other rows remain pending. No row certifies a live issue. |

For example, the origin 2023Q1 uses 2021Q2 through 2023Q1 and targets 2023Q2 through 2024Q1. Its last lead still comes from the 2023 fit. A join on target year would switch the model for that lead.

## Reconstruction and reconciliation

1. Verify the six OE2 files against the JSON manifest under its results root. For each annual file (2023, 2024, 2025), read only the key columns of rows.csv. Require one record per country, origin and lead and require the target year to equal the recorded annual fold. Keep keys with all four leads. The 1,344 lead records have 420 distinct country-origin keys; 252 have complete paths. Of these, 168 span annual folds in E10. Do not concatenate their E10 predictions.
2. Independently read only the key array named __keys__ from each unrounded.npz, with pickle disabled. Select a key if the first target falls in the archive year and all targets are in 2023Q1 through 2025Q4. Demand exact equality with step 1 and the Cartesian product of the 28 registered countries and nine origins from 2022Q4 through 2024Q4. Order by origin then country. Preserve the original four strata even where the published summary pools Latin America.
3. Join the [registered OE1 folds](../datasets/oe1-ilostat-quarterly/splits.json) by country. Check each closed interval separately. Record missing quarters or missing headline values as missing, any main break including at the first quarter as break, and more than one survey identifier as survey_change. Combine reasons with a plus sign. The label clear applies only to that screen.
4. Preserve every key. The three E16 years contribute 112, 112 and 28 paths; the four strata contribute 171 European, 27 Balkan, 36 Pacific Alliance and 18 other Latin American paths. These are overlapping observations, not 252 independent replications.

| Calendar screen | W8 and H4 | Also requiring the previous eight quarters |
|:--|--:|--:|
| Main ILOSTAT snapshot only, this inventory | 234 | 173 |
| Local v02 union of ILOSTAT and available Eurostat flags | 232 | 155 |

The [local v02 screen](../datasets/oe1-ilostat-quarterly/READINESS.md) independently reproduces the [earlier aggregate counts](OE1-R05-E0-FEASIBILITY.md) by key. Of the 79 excluded by the main extended screen, 62 have a break alone, nine have both a break and a survey change, and eight lack observations. The [Eurostat lookup](../datasets/oe1-eurostat-breaks/README.md) excludes another 18, nine each for North Macedonia and Montenegro. The remaining 155 span 20 economies and nine overlapping origins. These are calendar passes only. Check source coverage, fitted transformations, issue-time evidence and donor maturity separately. The original crosswalk retains the ILOSTAT-only snapshot; no auxiliary rows or forecast errors are included here.

## Comparison rule

Keep the disjoint OE1 episodes, W4 sensitivity, geographic exclusions and shock tests separate. The rolling W8–H4 comparison is secondary. A historical assignment does not require future labels. A complete evaluation path does. Report all nominal keys, each exclusion and the common scoring set before presenting errors. Within the scoring set retain refusals as unchanged baseline predictions. Report a second, clearly conditional view on the same F5-adjusted cases for every arm.

Use the frozen PSANH as F0. Compare F5 with F0 by lead and by trajectory; compare F4 with F5 at matched use. For E5g, hold the proposed adjustment and the issue quota fixed when comparing F6 and F7. A positive gain is the baseline loss minus the alternative loss on the same keys. Report percentage-point MAE by lead, terminal error, mean path absolute error, path RMSE and consecutive-change error. Apply the existing E5 decision rule in its original sign convention. Do not compare errors from different populations or interpret a scalar unemployment correction as joint reconciliation.

The nine nominal dates do not establish prospective efficacy. Reuse of archived keys does not establish access to a callable model or contemporaneous data releases. Preserve moving-block and country dependence and the support limits of v01. No authorization to train, override a license, publish data or declare a forecast improvement follows from this inventory.
