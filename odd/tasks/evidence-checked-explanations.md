# Evidence-checked explanations: historical prototype of RAG, SHAP and local biplots for OE1
Branch: feat/oe1-r05-pilot (workspace and implementations/fg-tpl). Delivery: ask-on-risk. Nothing is pushed without a new authorization.
Runner: implementations/fg-tpl/.venv/bin/python -B -m pytest -q -p no:cacheprovider. GPU: the ROCm environment of hamiltonianEconomia, read only.

## Specs
- S1 (user, verbatim): "explora tambien como puedes apeovechar el rag para la explicabilidad, la proyeccion sirve para el forecasting, pero debenos complementar explixabilidad, con local biplots, shap, y rag, no podemos desapeovechar todos los documentos, el paper debe ser buen forecaster pero sobre todo interpretable a nivel de variables de entrada de los modelos, shap, grupos de paises, docuemtnos y eventos, etc"
- S2 (user, verbatim): "si, pero aseguratw de hacer analisis por pais y grupos de paises, puede see util veriricar que paises estan aportando mas a la explixabilidad y cuales no, y que grupos de paises tienen explicabilidades similares y distintas, y aprovechas local biplot sobre algun espacio de prediccion y explicabilidad pir shap, relevancias y rag para buscar visualizaciones compactas de las miradas". The "si" answers: "¿Construyo el prototipo histórico del RAG (paso 1), enviando pasajes de informes públicos a Claude con tu sesión?"
- S3 (assumption) Development on historical cases only: targets end by 2016Q4. The recent period stays unseen for one declared test.
- S4 (assumption) The model that reads the documents never sees the data, the forecast or the SHAP values. A quote must be verbatim. The reference for every rate of support is the documents of other economies in the same year.

- S5 (assumption, written before any answer was read) Main measure: share of |SHAP| on variables whose direction the reports confirm, own reports minus reports of other economies in the same year, mean over cases, interval by resampling economies. By economy it is descriptive (4 to 8 cases each). Secondary: direction by variable, error of the forecast by support and by gap to the official projection, groups of economies by SHAP profile with a relabelling test, and stability of the profiles between odd and even years.

## Tasks
- [x] T1 S1, S3, S4 module evidence_rag.py with tests: cases, forecast with exact SHAP, retrieval cut by date, reading, verdicts — inline — fg-tpl 10018b4
- [x] T2 S1 run retrieval on the GPU and reading with Claude — inline — fg-tpl 8aca2c8
- [x] T3 S2 analysis by economy and group: support, similarity of profiles, stability — inline — fg-tpl 8aca2c8
- [x] T4 S2 compact figure with local biplot over the SHAP space, documents and events as supplementary variables — inline — fg-tpl 8aca2c8

## Log
- L1 2026-12-22 Requests in S1 and S2. Background: fgtpl-gate-v2.md L28 (labels of cause discarded) and exploratory probes of the same day: projections flag bad analogues; mentions match SHAP only weakly; direction of total unemployment is confirmed 0.76 against 0.63 for other economies.
- L2 2026-12-22 Result, exploratory: own reports confirm 0.237 of SHAP against 0.167 for other economies of the year, gain 0.070 [0.034, 0.105], stable to the tolerance and to leaving out any economy. Largest gains ITA, MKD, TUR, PRT, LTU, CHL; none or negative MNE, COL, ROU, NOR. Profiles differ by group (p 0.001), mainly long-term unemployment in Europe. Support does not predict lower error. The gain of the official projection seen in the table probe did not repeat with the 26 projections read by the model. The figure script is in paper/scripts, which git ignores, with a copy beside the results. Next: decision of the user on the declared test.
