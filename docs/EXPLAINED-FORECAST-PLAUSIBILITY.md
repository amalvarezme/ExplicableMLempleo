# Plausibility of the explained forecast

## Fourth round: the explained forecast as an exact sum

2026-12-22. Status: waits for the user's acceptance. It grades only the claims that changed when the author returned to an explained forecast; the third round, below, was on weight against need. Provisional: abstracts, one working paper read in part, and a short search.

**Reading.** An empirical study built on known parts. The structure is not new.

| Claim | Grade | Closest work | What is left |
|---|---|---|---|
| C1 Black boxes on the past of the target, mixed with a sum by group | provisional-known as a structure; narrow as an assembly | Bank of England WP 1,144 (2025): "BAMs group predictors into economically meaningful blocks and impose additivity across blocks, while permitting non-linearities and interactions within them". Also WP 1,143, 2605.09740, 2209.04012 | Black boxes, one of them a tabular foundation model, confined to one block |
| C2 The restriction costs no accuracy here | provisional-known as an effect | WP 1,144, p. 18: "restrictions do not necessarily come at the expense of predictive performance" | 28 economies, unemployment, a path of four quarters |
| C3 Parts tested against outcomes | provisional-known | 10.29338/wp2022-16 | Reporting by input, horizon and economy |
| C4 Profiles of economies that repeat | withdrawn | 10.3390/jrfm19120986, reported by the screen; a later search did not find it, so it is not cited | Untrained responses to the same series repeat as much |
| C5 Reasons shared by several exact sums, tested against outcomes and against size | provisional-novel, narrow (own search of two queries) | 2110.13369 (JMLR 2023), consensus of attributions over good models; 2408.16987, agreement and true effects in simulations | The test against realised outcomes and size; its result is not established |
| C6 Repeated and shared profiles set against untrained responses in a forecast | provisional-novel, narrow (own search of one query) | 1810.03292 (NeurIPS 2018), trained against untrained models for image explanations | The control applied to profiles of economies and to agreement between accurate forecasters |

**Not supported.** A new model class, a new decomposition, "first", "no accuracy cost" in general, a fully transparent forecast (the part of the total stays a black box inside), or parts read as causes.

**Top 5 for ingestion, only after acceptance.** WP 1,144, WP 1,143, 10.29338/wp2022-16, 2110.13369, 2209.04012.

---

# Third round: weight against need


2026-12-22. Superseded as the centre of the proposal by the fourth round; kept as a record. Every grade is provisional and comes mostly from abstracts. Pool (25 references, none repeated) and constellation: `sota-pool/rounds/explained-forecast/`. Argument: third version of `EXPLAINED-FORECAST-r10-DRAFT.md`, commit `c8db355`.

**Reading.** The proposal stands as an empirical study, not as a method.

| Claim | Grade | Closest work | Reading |
|---|---|---|---|
| N1 Attribution profiles belong to the economy | provisional-novel, narrow | 10.3390/risks13120238; 10.3390/jrfm19120986 (outside the pool) has a similar test for funds and countries | Weak on own data: 0.30 [0.08, 0.49] between distant years. "Rather than its region" is not shown |
| N2a Split of the error saved by input | provisional-known | 10.29338/wp2022-16, eq. 22 | Taken from earlier work and cited. Promise against shortfall is a rearrangement |
| N2b Most of the forecast rests on inputs it does not need over the path, 28 economies (restated) | provisional-tension | For: 10.29338/wp2022-16, 10.1287/mnsc.2023.02025. Against: 10.1007/978-3-030-66891-4_3 | **The contribution.** No abstract covers a panel of labour series |
| N2c Models of similar error explain differently | provisional-novel in this setting | 2006.16234; 2408.16987 (outside the pool) | An instance of a known effect |
| N3 Exact group values of a combination with a tabular foundation model | provisional-novel, as an assembly | 2106.12228, 2403.10923; 2609.31806 (outside the pool) | Procedure, not contribution |
| N4 Extra labour series do not lower the error | provisional-tension | 10.3390/make7040135 for; 10.3390/e25081144 against | Limit to the four-quarter path |
| N5 Local biplot of two economies | provisional-novel, as a figure | 10.3390/computation13050116 | A figure |

**Checks run after the screen and the review.** Weight 0.63 to 0.70 by horizon; training without the extra inputs leaves the path error within 0.02; the slope of their contributions is below one at four quarters only. N2b is therefore restated as weight against need, not as "no established saving", which with these cases is true of the whole forecast.

**Not supported.** A new decomposition, "first", profiles that belong to the economy rather than the region, or "the extra inputs have no value": education keeps a positive slope, and an interval that includes zero is not a zero.

**Top 5 for ingestion, only after acceptance.** 10.29338/wp2022-16, 10.1007/978-3-030-66891-4_3, 10.1287/mnsc.2023.02025, 2004.00668, 2106.12228. To add to the pool: 1903.04209, 10.3390/jrfm19120986, 2410.06815, 2609.31806.
