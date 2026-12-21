# Paper | Machine learning framing, forecasting results and Smith style validation
Branch feat/oe1-r05-pilot; delivery ask-on-risk, publish only when the user asks. paper/ is git-ignored, so backups live outside git.
Checks: latexmk on paper/main.tex, paper_cli.py ai_audit and recheck, implementations/fg-tpl pytest, reviewer and style judges.

## Specs
- S1. "el paper debe incluir tambien el concepto de aprendizaje de maquina y deep leanring, desde el titulo"
- S2. "debe incluir en mos metodos una introduccion matematica clara del problema, la derinicion de los metoods predictivos a probar y una explicacion mas detallada de los modelos propuestos"
- S3. "el related quitale las subsecciok y armoniza conexiones entre parrafos"
- S4. "en experimental setup debe alcararse disgrama de las arquitecuras usadas, como se optimizo y nociones de las metricas de rendimiento, incluidas las de forecasting (multi salida)"
- S5. "en los resultados debe incluirse resultados de prediccion y comparaciin y discusion de metodos de prediccion, incluyendo pais, horizontes, etc."
- S6. "debe quedar claro si entrenamos pais dependiente o independiente y porque"
- S7. "el experimental setup debe describie los datos y poner ejemplos de como de organizan datos de entrada y salida generando un diagrama explixativo al respecto (mira paper hamiltonianoeconomia)"
- S8. "explora si vale la pena incluir analisis cualitativos y cuantitativos tipo local biplots con umap como en hamiltonianoEconomia para ilustar mejor la propuesta"
- S9. "revisa la estrucutra de limitaciones, evita escribir con items"
- S10. "asegurate de que la revision de estilo, humanizacion y reglas de escritura smith para este tipo de paper si se esten validando"
- Assumption: re-evaluating the already reported forecasting models to store per-country errors is in scope of S5. Descriptive training-scope runs (ridge and MLP per economy) were added to answer S6, and three short checks to answer the reviewer. New hypotheses and null tests are not in scope.

## Tasks
- T1 map sources: Hamiltonian structure, Smith rules, model and forecast code (S1-S10), delegated read-only, done
- T2 per-economy and per-horizon forecasts, training scopes, episode map (S5, S6, S8), inline, done; fg-tpl suite 134 passed, 1 skipped; fg-tpl commit 0bda7fe
- T3 data-organization, architecture, forecasting and map figures (S4, S7, S8), inline, done; pages viewed
- T4 rewrite of all sections (S1-S9), inline, done; latexmk clean, 29 pages
- T5 Smith validation (S10), done: ai_audit clear at 0.05; every contract block judged and recorded with recheck, 36 of 51 without findings, 49 findings open in 15 blocks
- T6 reviewer and style judges (S10), done: 18 defects and 30 style findings, one correction batch and one recheck (overall 3 of 6, Quality 2 to 3)

## Log
- L1 2026-12-21 "antes: explora e itera: el paper debe incluir tambien el concepto de aprendizaje de maquina y deep leanring, desde el titulo, debe incluir en mos metodos una introduccion matematica clara del problema, la derinicion de los metoods predictivos a probar y una explicacion mas detallada de los modelos propuestos. el related quitale las subsecciok y armoniza conexiones entre parrafos. en experimental setup debe alcararse disgrama de las arquitecuras usadas, como se optimizo y nociones de las metricas de rendimiento, incluidas las de forecasting (multi salida). en los resultados debe incluirse resultados de prediccion y comparaciin y discusion de metodos de prediccion, incluyendo pais, horizontes, etc. debe quedar claro si entrenamos pais dependiente o independiente y porque. el experimental setup debe describie los datos y poner ejemplos de como de organizan datos de entrada y salida generando un diagrama explixativo al respecto (mira paper hamiltonianoeconomia). explora si vale la pena incluir analisis cualitativos y cuantitativos tipo local biplots con umap como en hamiltonianoEconomia para ilustar mejor la propuesta. revisa la estrucutra de limitaciones, evita escribir con items y asegurate de que la revision de estilo, humanizacion y reglas de escritura smith para este tipo de paper si se esten validando"
- L2 2026-12-21 "Antes" refers to the null-model comparison proposed in the previous turn; that experiment stays unapproved and unstarted.
- L3 2026-12-21 Defects found and corrected in the forecasting code: network weights were drawn before the seed was set, and SARIMA collapsed absent quarters in seven economies (path MAE 0.399 to 0.393). Evidence: real-ilostat-forecast-detail/summary.json.
- L4 2026-12-21 Rule conflicts resolved in favor of the user: Related Work has no subsections (contract asks for them) and tested models are defined in Methods (contract places them in Setup).
- L5 2026-12-21 The title omits "Explainable" because the reviewer showed that no forecaster is explained; the contract prefers a property adjective first. Left to the user.
- L6 2026-12-21 Open contract findings kept on purpose or for the user: title adjective, Limitations as its own section, models in Methods, more than 40 cited works, tolerance of 0.50 without a recorded reason, interval widths without a table. The new version is not published.
- L7 2026-12-21 "revisa pendientews, que tengas acceso a github, y que este actualizado artefsctos, fases smith, smith ui, github pages, con comit, merge y push". Board refreshed (Phase 5 active, 8 of 11 phases, open gates G-EXP-POC, G-NOVELTY, G2); merged into main as a881bb2 and pushed; Pages snapshot 75e1436 built, live PDF SHA-256 equals paper/main.pdf.
