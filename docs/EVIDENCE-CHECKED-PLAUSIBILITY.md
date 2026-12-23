# Plausibility of the evidence-checked explanations

Round of 2026-12-22. Status: waits for the user's acceptance. Every grade is provisional and comes from abstracts. Pool (25 references, 22 new) and constellation: `sota-pool/rounds/evidence-checked-explanations/`.

| Claim | Grade | Closest work | Reading |
|---|---|---|---|
| C1 Attributions of a forecast checked against dated documents | provisional-novel, narrow | 2605.01189; 10.1257/aer.20161852 (outside the pool) | No study found that scores SHAP against documents. Economics already confronts model decompositions with narratives. |
| C2 Same-period reports of other units as reference | provisional-novel, narrow | 2303.00652; 2012.02748 | Placebos are known; the same-period swap is not. It controls the documents, not SHAP. |
| C3 Blind reader avoids circularity | provisional-tension | 2504.14765 against 2610.04109 | One circularity is removed; the memory of the reader model is not. |
| C4 Own reports confirm more | provisional-novel | 10.1257/aer.20150320 | Holds for the inputs. Not shown for the attribution. |
| C5 Local biplots over the SHAP space | provisional-novel as a combination | 10.1186/s13059-023-02858-4 already draws a PCA biplot of SHAP values | A figure, not a contribution. |

Shapley readings of unemployment forecasts are known (10.2139/ssrn.4130517).

## Checks run after the screen, with stored answers (post hoc)

SHAP weights do not beat weights taken from the data alone: +0.015 [-0.006, 0.036], +0.007 [-0.014, 0.028] and, for 2008 to 2015, -0.011 [-0.027, 0.006]. The gain holds against economies of the same group and year (0.089, 0.074, 0.047; intervals above zero). Without total unemployment it is 0.037, 0.029 and 0.030, and only the last interval is above zero. The verdict that uses the sign of SHAP was not run: it needs an assumed sign for each input.

## Wording

Supported: dated reports of an economy document the recent direction of the inputs of its forecast, mainly total unemployment, more than same-year reports of other economies do.
Not supported: that reports validate the explanation or the SHAP values, that the check works input by input, or that the reader is free of memory.

## Top 5 for ingestion, only after acceptance

2609.38869, 1810.03292, 2504.14765, 2605.01189, 10.1186/s13059-023-02858-4. To add to the pool: 10.1257/aer.20161852 and BIS Working Paper 1294.
