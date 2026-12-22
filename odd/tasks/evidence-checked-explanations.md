# Evidence-checked explanations: historical prototype of RAG, SHAP and local biplots for OE1
Branch: feat/oe1-r05-pilot (workspace and implementations/fg-tpl). Delivery: ask-on-risk. Nothing is pushed without a new authorization.
Runner: implementations/fg-tpl/.venv/bin/python -B -m pytest -q -p no:cacheprovider. GPU: the ROCm environment of hamiltonianEconomia, read only.

## Specs
- S1 (user, verbatim): "explora tambien como puedes apeovechar el rag para la explicabilidad, la proyeccion sirve para el forecasting, pero debenos complementar explixabilidad, con local biplots, shap, y rag, no podemos desapeovechar todos los documentos, el paper debe ser buen forecaster pero sobre todo interpretable a nivel de variables de entrada de los modelos, shap, grupos de paises, docuemtnos y eventos, etc"
- S2 (user, verbatim): "si, pero aseguratw de hacer analisis por pais y grupos de paises, puede see util veriricar que paises estan aportando mas a la explixabilidad y cuales no, y que grupos de paises tienen explicabilidades similares y distintas, y aprovechas local biplot sobre algun espacio de prediccion y explicabilidad pir shap, relevancias y rag para buscar visualizaciones compactas de las miradas". The "si" answers: "¿Construyo el prototipo histórico del RAG (paso 1), enviando pasajes de informes públicos a Claude con tu sesión?"
- S3 (assumption) Development on historical cases only: targets end by 2016Q4. The recent period stays unseen for one declared test.
- S4 (assumption) The model that reads the documents never sees the data, the forecast or the SHAP values. A quote must be verbatim. The reference for every rate of support is the documents of other economies in the same year.

- S5 (assumption, written before any answer was read) Main measure: share of |SHAP| on variables whose direction the reports confirm, own reports minus reports of other economies in the same year, mean over cases, interval by resampling economies. By economy it is descriptive (4 to 8 cases each). Secondary: direction by variable, error of the forecast by support and by gap to the official projection, groups of economies by SHAP profile with a relabelling test, and stability of the profiles between odd and even years.
- S6 (user, verbatim, 2026-12-22): "deja plan para ejecutar en otra sesion". It asks for the plan only. The declared test was proposed, not authorized: the session that runs it first confirms sending the public passages to Claude and GPT with the user's sessions.
- S7 (assumption) Declared test. Origins 2022, 2023 and 2024 (targets 2023 to 2025): 66 cases with reports (13, 25, 28); 2025 has no complete target. Same ridge, features, retrieval, prompt, tolerance 0.3 and main measure as S5. Readers: claude-opus-5-6 and gpt-6.3-astra, blind to data and SHAP. Pass: the 95% interval of the gain, resampling economies, is above zero for each reader separately. Any other outcome is a fail, reported as it is, with no retuning. Secondary, descriptive: agreement between readers (kappa of the direction), gain by economy and group, group test of the profiles, both readers combined.
- S8 (assumption) Known before running: with the historical answers, 86% of the 2-year and 93% of the 3-year subsets had an interval above zero; those subsets share the data that suggested the measure, so this is optimistic. Recent reports were already read for cause labels in the source-agreement pilot, and the paper already evaluates forecasts on recent quarters; no SHAP support was computed there. State both in the declaration.

## Tasks
- [x] T1 S1, S3, S4 module evidence_rag.py with tests: cases, forecast with exact SHAP, retrieval cut by date, reading, verdicts — inline — fg-tpl 10018b4
- [x] T2 S1 run retrieval on the GPU and reading with Claude — inline — fg-tpl 8aca2c8
- [x] T3 S2 analysis by economy and group: support, similarity of profiles, stability — inline — fg-tpl 8aca2c8
- [x] T4 S2 compact figure with local biplot over the SHAP space, documents and events as supplementary variables — inline — fg-tpl 8aca2c8
- [ ] T5 S7, S8 tests first: `--years` and `--output-dir` for the recent run, the Q_TR_END_PP assertion kept for the historical default, a `read` route that sends gpt models to `ec.ask_codex`, `score` for one or two readers. The historical summary must come out identical — inline
- [ ] T6 S7 write FG-TPL/Benchmarks/evidence-rag-recent/{README.md,declaration.json} with the rule, the caveats of S8 and the hash of the packets; commit before any reading — inline
- [ ] T7 S6, S7 after the user confirms: read with both models in parallel (background, resumable), score once, record pass or fail — inline
- [ ] T8 S2 recent figure with figure_evidence.py; compare the order of economies and the group profiles with the historical ones — inline
- [ ] T9 S1 projections, exploratory and historical: read the European Commission tables with rules (pdftotext -layout) and find out why no projection was read for Latin America; check first in packets whether the passage was retrieved — inline
- [ ] T10 S1 proposal to the user, no edits before approval: paper outline and thesis objective 1. If T7 passes, checked explanations are the centre; if it fails, return to the margin and stability plan (fgtpl-gate-v2.md L27). Open decision: negatives in a scope paragraph and appendix, not removed — inline

## Resume
1. Read this file and fgtpl-gate-v2.md L27 and L28; `git status` in both repositories (nothing is pushed).
2. Work in implementations/fg-tpl. Commands: `PYTHONPATH=src .venv/bin/python -B -W ignore -m FG_TPL_Benchmark.evidence_rag <cases|packets|read|score>`.
3. Use a new `--work` directory, .papersmith/cache/oe1-r05/evidence-rag-recent, so the historical packets stay intact.
4. GPU: this computer is the Beelink (Radeon 890M). `HF_HOME=<cache> ~/Documents/hamiltonianEconomia/.micromamba/envs/papersmith/bin/python -B src/FG_TPL_Benchmark/evidence_embed.py texts.json texts.npy`; 15,838 texts took 247 s. The model cache was in the session scratchpad, so multilingual-e5-small may need a new download.
5. 179 packets with 8 workers took a few minutes with Claude; GPT was slower in the last pilot.

## Log
- L1 2026-12-22 Requests in S1 and S2. Background: fgtpl-gate-v2.md L28 (labels of cause discarded) and exploratory probes of the same day: projections flag bad analogues; mentions match SHAP only weakly; direction of total unemployment is confirmed 0.76 against 0.63 for other economies.
- L2 2026-12-22 Result, exploratory: own reports confirm 0.237 of SHAP against 0.167 for other economies of the year, gain 0.070 [0.034, 0.105], stable to the tolerance and to leaving out any economy. Largest gains ITA, MKD, TUR, PRT, LTU, CHL; none or negative MNE, COL, ROU, NOR. Profiles differ by group (p 0.001), mainly long-term unemployment in Europe. Support does not predict lower error. The gain of the official projection seen in the table probe did not repeat with the 26 projections read by the model. The figure script is in paper/scripts, which git ignores, with a copy beside the results. Next: decision of the user on the declared test.
- L3 2026-12-22 The user asked to leave the plan for another session (S6). Counts of recent cases and power were computed without looking at any recent result. Order: T5, T6, confirmation, T7, T8; T9 is independent; T10 last.
