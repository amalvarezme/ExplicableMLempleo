# Estado de preparación — `FG-TPL r08 / v08` (IA aplicada)

**Fecha:** 2026-12-20  
**Tipo de paper:** `applied-ai` (`.papersmith/paper_type.json`).  
**Independencia:** reconstrucción completa desde fuentes públicas (`0` pesos, pronósticos, residuales, rankings o atribuciones importadas de `PSANH`/`hamiltonianEconomia`).

## 1. Artefactos gestionados y sincronizados

| Artefacto | Versión / estado | Ruta |
|---|---|---|
| **Propuesta gestionada** | **`r08`** (`COMMITTED`, `PASS`, `SHA-256: d44d01a4…22bd`, **`0` menciones `PSANH/OE2`**) | `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r08.md` |
| **Protocolo experimental** | **`v08`** (`COMMITTED`, `PASS`, vinculado a `r08`) | `experiments/experiments-reliable-unemployment-analogies-and-four-quarter-corrections-v08.md` |
| **Grafo propuesta + SOTA** | `64` sistemas, `587` planetas, `121` enlaces | `proposals/research-concept-faithfulness-gated-temporal-prototype-learning-r08.graph.html` |
| **Clasificación (`contribution_type`)** | **`Use-Inspired` (`96/100`)**, `contribution_type_revision: r08` (actualizado inline según `paper-reviewer.md`) | `.papersmith/model_spec.json` |
| **Pool / Atlas SOTA** | `67` candidatos con *abstract* literal / `63` sistemas (`complete: true`) | `sota-pool/candidates.json`, `sota-pool/atlas.json` |
| **Citas verificadas** | **`68/68`** (`60` propuesta + `8` experimentos, `owed: []`) | `.papersmith/citations.json` |
| **Plausibilidad** | Aceptada (`r06/r07` independiente, Top 5) | `.papersmith/plausibility.json`, `docs/independent-r06-v06/R06-PLAUSIBILITY-SCREEN.md` |
| **Armonización de datos y criterios** | `panel.csv` (`2,712` filas, 28 economías, `SHA-256: 2068f33f…f5f50`) | `docs/HARMONIZATION-AND-CRITERIA.md` |

## 2. Código y pruebas verificadas (`implementations/fg-tpl`)

- **Contratos matemáticos `r07`:** [forecasting.py](../implementations/fg-tpl/src/FG_TPL/forecasting.py) implementa y [test_r07_contracts.py](../implementations/fg-tpl/tests/test_r07_contracts.py) verifica a `1e-12`:
  - Ec. `(38)`: *ridge* acoplado por horizonte (sistema normal Kronecker `pH × pH` SPD; equivale a 4 *ridge* escalares cuando `γ_lead = 0`).
  - Ec. `(18)` / `(19)` / `(39)`: corrección con donantes, `L_path` / `L_Δ`, contribuciones firmadas `C^src_{ibh}` y borrado fijo `V_{b→a,h}` con piso `n_min`.
  - Ec. `(29)`–`(32)`: estadístico `T_i`, momentos exactos sobre las 24 permutaciones e identidad firmada por tramos `G_i/s_i = Σ ω_{ih} r*_{ih}`.
  - Ec. `(36)`: residuo contable `B(u, e, p)`.
  - §4 (`r07`): conjunción `B7+B5` (`A_i^{7+5}`).
- **Suite completa (`pytest`):** **`103 passed, 1 skipped` (`6.50 s`)** + **`test_e3_concept.py`: `3 passed` (`64.15 s`)** = **`106` pruebas en verde, `0` fallas**.

## 3. Pilotos sintéticos `E3` completados (solo desarrollo, sin `shift` ni datos reales)

| Piloto | Alcance | Hallazgo principal |
|---|---|---|
| `e3-concept-pilot` (v1) | `discrete`, `N0–N2`; `identity`, `conv_frozen`; `K=3` | Sin anclaje de nivel `0/20` pasaban `0.25 SD`; con anclaje local subió a `61–85%`. |
| `e3-concept-pilot-v2` | Añade `esn` y `select_k` (`2..6` solo entrenamiento) | `esn` es ultra-rígido (`B7 = 0.0%`); `conv_frozen` infla `ΔF_XAI` bajo `N0–N2` (`0.22–0.39`). |
| `e3-concept-pilot-v3` | Añade `transformer_frozen`, L2-norm (`conv`/`transformer`) y `B7+B5` | L2-norm **no** arregla `conv_frozen`; **`MaskedTransformer` + `B7+B5`** suprime falsos positivos en nulos (`N0: 0.012`, `N1: 0.000`, `N2: 0.000`). |

## 4. Pendientes antes de abrir datos reales / gate `G-EXP-POC`

1. Completar estabilidad *full-refit* `B_i` (hoy `B_i^cond`) y el primer *run* controlado con `LOEO`/`LOGO` y `N0–N2` (con `MaskedTransformer` entrenado por *fold*, comparando `B7` vs. `B7+B5`).
2. Ejecutar verificación de comparadores (`5.7`: `k-Shape`, `UMAP+biplot`, `F0` ridge, `N-HiTS`, `TFT`, `iTransformer` en soporte acotado).
3. Respetar la excepción local de `oe1-eurostat-breaks`: sin redistribución ni entrenamiento no autorizado.
