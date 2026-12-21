# Armonización de horizontes, datasets, condiciones de prueba y criterios de desempeño

**Fecha:** 2026-12-20  
**Alcance:** Contrato de armonización entre **`ExplicableMLempleo` (`FG-TPL r06` / borrador `v06`)** y **`hamiltonianEconomia` (`PSANH r25` / `v13`)**.  
**Regla de independencia (`r06`):** se armonizan **definiciones públicas, códigos ISO3, banderas de corte, calendario nominal y métricas**; **no** se comparten pesos, pronósticos, residuales, errores, rankings, atribuciones ni listas de elegibilidad entre ambos artículos.

---

## 1. Horizontes (`W` historia de entrada vs. `H` horizonte de pronóstico)

| Dimensión | `ExplicableMLempleo` (`FG-TPL r06`) | `hamiltonianEconomia` (`PSANH r25/v13`) | Regla de armonización |
|---|---|---|---|
| **Ventana histórica (`W`)** | **`W = 8` trimestres** (primario; bloques interiores de 2 trimestres) y **`W = 4` trimestres** (sensibilidad y bloque pandémico) | **`W = 8` trimestres** (fijo, con autopista AR en los últimos 4 valores de `u`) | En comparaciones `W8–H4` se usan exactamente los mismos 8 trimestres brutos `o−7..o` (no las mismas *features* ajustadas). |
| **Contexto estacional previo** | **`8` trimestres (`o−15..o−8`)** dentro del mismo segmento continuo (solo pasado) | No requiere *warm-up* externo: la estacionalidad se aprende dentro de la red | En `FG-TPL`, un episodio sin 2 ciclos previos completos queda excluido de la pista con estacionalidad pasada. |
| **Horizonte de pronóstico (`H`)** | **`H = 1, 2, 3, 4` trimestres** (primario `h = 1` en `H1e.1`; trayectoria completa `h = 1..4` en `E5`/`E5g`). **`H = 8` solo exploratorio** | **`H = 1, 2, 3, 4` trimestres** (sin `H = 8`) | `W` nunca se confunde con `H`. Todo `H = 4` debe salir de un único ajuste congelado por origen (`e16_fit_year`), sin concatenar años. |
| **Bloque de estrés pandémico** | `W = 4`: **`2020Q2–2021Q4`** (7 trimestres). `W = 8`: **`2020Q2–2022Q1`** (8 trimestres, *shock & recovery*) | Cuartos marcados `2020Q2–2021Q1` con peso reducido `κ⁻²` en entrenamiento | En `FG-TPL`, `2020Q2–2021Q4` no contiene ninguna ventana `W = 8` completa; nunca mezclar ambos bloques ni contar la pandemia como 28 choques independientes. |

---

## 2. Armonización exacta de datasets

### Panel principal (mismos bytes verificados)
- **Archivo en `hamiltonianEconomia`:** `datasets/mixed-panel/panel.csv`
- **Registro en `ExplicableMLempleo`:** `datasets/registry.json` (`oe1-ilostat-quarterly`, CC BY 4.0)
- **SHA-256 idéntico:** `2068f33fb771239df052eda6776a2013aa29a6095ce3b965713bde74c74f5f50`
- **Dimensiones:** `2,712` filas × `22` columnas, **28 economías**, **`2000Q1–2026Q3`** (`107` trimestres), `34` banderas de corte ILOSTAT.
- **Estratos (4):**
  - `Europe` (19): AUT, BEL, CHE, CYP, CZE, DEU, FIN, GRC, HUN, ITA, LTU, NLD, NOR, POL, PRT, ROU, SVN, SWE, TUR
  - `Balkans` (3): MKD, MNE, SRB
  - `Pacific Alliance` (4): CHL, COL, MEX, PER
  - `Other Latin America` (2): DOM, URY
- **Particiones temporales comunes:**
  - Desarrollo (`≤ 2022Q4`): **`2,302` filas**
  - Retrospectivo (`2023Q1–2025Q4`): **`336` filas** (`252` caminos completos `W8–H4` sobre 9 orígenes nominales `2022Q4–2024Q4`)
  - Parcial (`2026Q1–2026Q3`): **`74` filas** (reportado aparte)
  - Prospectivo (`≥ 2026Q4`): reservado para emisiones futuras con marca de tiempo real.

| Indicador | Faltantes / 2,712 | Observado | Rol en `FG-TPL` (`r06`) | Rol en `PSANH` (`r25`) |
|---|---:|---:|---|---|
| `une15` | 0 | 100.0% | Variable titular (ventana `W`) | Objetivo `y_{c,o,h}` y entrada |
| `part15`, `emp15` | 4 | 99.9% | Capa estructural `E4` (post-emparejamiento) + Track X `E5` | Entrada multivariada / grupo Shapley |
| `une1524`, `une25` | 12 | 99.6% | Capa estructural `E4` + Track X `E5` | Entrada multivariada / grupo Shapley |
| `une_adv`, `une_bas` | 52 | 98.1% | Capa estructural `E4` + Track X `E5` | Entrada multivariada / grupo Shapley |
| `une_int` | 72 | 97.3% | Capa estructural `E4` + Track X `E5` | Entrada multivariada / grupo Shapley |
| `ltu12` | 324 | 88.1% | Capa complementaria (`E4` / perfil 4 grupos) | Entrada / plano de fase |

### Capas auxiliares y diferencias de acceso

| Fuente auxiliar | Qué añade | `FG-TPL` (`r06`) | `PSANH` (`r25`) |
|---|---|---|---|
| **Eurostat breaks** (`lfsq_agaed`, `lfsq_ugad`, `lfsq_urgaed`, `une_ltu_q`) | `5` llaves de corte nuevas sobre las `34` de ILOSTAT → **`39` en total** (solo `MKD`, `MNE`, `SRB`, con huecos en Serbia) | Excepción local `overridden` (`datasets/oe1-eurostat-breaks/`): inspección retrospectiva académica únicamente (sin redistribución ni autorización de entrenamiento). | Solo banderas de origen ILOSTAT/Eurostat documentadas en el *lock* de `v13`. |
| **Eurostat flows** (`lfsi_long_q`, 22 economías europeas/balcánicas) | Transiciones E/U/I | **No entra al modelo** (ausente en América Latina; solo contexto descriptivo opcional). | Entrada enmascarada y lente exploratorio `H14` (relajación y circulación). |

---

## 3. Diferencias obligatorias en condiciones de prueba (por tipo de contribución)

| Eje de diseño | `FG-TPL` (`ExplicableMLempleo`) — **analogías y explicación selectiva** | `PSANH` (`hamiltonianEconomia`) — **pronóstico *pooled* y lentes post-hoc** | Por qué difieren |
|---|---|---|---|
| **Esquema de splits** | `leave-one-economy-out` (28), `leave-one-group-out` (4) y bloqueo pandémico con **embargo total** | *Expanding rolling-origin* anual (`2012–2022` dev; `2023–2026` test). **No** transfiere a grupos omitidos | `FG-TPL` prueba transferibilidad de *formas* entre economías/grupos; `PSANH` prueba precisión temporal *pooled*. |
| **Política de cortes** | **Estricta:** excluye cualquier ventana con corte en historia o contexto (unión: `39` llaves). `W8–H4` retrospectivo: `232` sin contexto / **`155` con contexto** en 20 economías | Marca `brk` pero **no descarta** targets del test (ej. Francia `2024Q1`, Mayotte) | Un corte de encuesta fabrica una «forma» falsa para clustering; en evaluación de pronóstico se reporta sin amputar el calendario. |
| **Cuidado con grupos pequeños** | En la grilla `W8` disjunta de desarrollo (`195` candidatos; `157` fuera de pandemia), **`DOM` tiene `0` huecos** tras *warm-up* → al retener `URY`, `Other LatAm` queda sin donante intra-grupo | Todos los grupos entran en entrenamiento; la evaluación conformal reporta cobertura por grupo | Nunca imputar donantes de otro grupo ni convertir ausencia de soporte en error cero. |
| **Tratamiento pandémico** | Exclusión total de entrenamiento/calibración y evaluación como **estrés descriptivo separado** (1 evento) | Incluida con **peso reducido `κ⁻²`** en pérdida de entrenamiento y retenida en calibración conformal | `FG-TPL` evita aprender atajos por fecha común de choque; `PSANH` busca calibración realista bajo choques. |
| **Estacionalidad** | **Estrictamente pasada** (`o−15..o−8`, fija antes del origen) | **Aprendida dentro de la red** (`S_{c,·} = G_{g(c),·} + D_{c,·}`) | `FG-TPL` separa forma de estacionalidad antes de comparar; `PSANH` la estima conjuntamente con la dinámica. |
| **Verdad conocida (sintéticos)** | **Obligatoria** (`N0`, `N1`, `N2`, `discrete`, `hybrid`, `shift` sellado) para `H1a` y `H1c` | Opcional / diagnóstica (verificación de planos de fase y controles suavizados) | En el panel real **no existen etiquetas verdaderas de tipo de episodio**, así que `H1c` solo es identificable en sintético. |
| **Grilla de ventanas** | **Disjuntas** en desarrollo (`425` W4 / `195` W8 tras unión; `369` / `157` fuera de pandemia) + *rolling* secundario en `E5` | **Solapadas** por origen/año (`252` caminos `W8–H4` reconstruidos en `E16`) | Evita inflar falsamente el tamaño muestral efectivo al evaluar similitud/agrupamiento. |

---

## 4. Criterios de desempeño más allá de la capacidad predictiva

| Pilar / etapa | Métrica / criterio exacto | Regla / contraste | Tipo de evidencia |
|---|---|---|---|
| **Representación (`H1a` / `E2`)** | Ganancia de distorsión en espacio de forma original `G_K = 1 − D_K/D_1`, *silhouette*, masa de frontera (`margin < 0.10`), ARI ante refits | Superar los 3 nulos (`N0`, `N1`, `N2`), familia de **12 pruebas Holm** | Sintético + real *out-of-fold* |
| **Fidelidad (`H1b`, co-primaria / `E3`)** | Contraste pre-compuerta `F_pop` (bloque decisivo − controles emparejados, caliper `0.25 SD`) y exceso sobre placebo `ΔF_XAI`, con `F_pop = c·F_acc + (1−c)·F_rej` | Límite inferior unilateral 95% `> 0` en **ambos** antes de filtrar (incluye rechazados) | Real + sintético |
| **Abstención selectiva (`H1c`, co-primaria / `E3`)** | Riesgo de desacuerdo `R_b(c)` a **cobertura igualada** en `{0.3..0.9}`, cobertura nativa y razones tipadas (`BREAK_ADJACENT`, `LOW_MARGIN`, `UNSTABLE_BOOTSTRAP`, `UNFAITHFUL_EXPLANATION`, `OUT_OF_SUPPORT_GROUP`) | `B7` < `B4`, `B5` y `placebo` en media igualitaria de la grilla (familia de 5 pruebas con `H1b`) | **Solo sintético etiquetado** (`shift` reservado) |
| **Orden temporal (`H1f`, secundaria / `E3`)** | Exceso `Ψ = F^T − F^R` (ordenado vs. reordenado con mismos valores admisibles) y radio geométrico `B8` | Contraste positivo pre-compuerta + ganancia sobre `B7_matched`, `B8`, `B9`, `B10` (familia de 5 pruebas) | Sintético + real descriptivo |
| **Divergencia estructural (`H1d` / `E4`)** | `Δ_ℓ` = distancia RMSE estandarizada inter-grupo − intra-grupo en edad, educación y participación/empleo (duración aparte) | Límite inferior unilateral 95% `> 0` en las 3 capas primarias (Holm), tripletas congeladas | Real (asociativo) |
| **Seguridad y disciplina de pronóstico (`H1e` / `H1g` / `E5`–`E5g`)** | No-inferioridad en `h = 1` (`U_95% < 0.05 pp` vs. `F0` interno), `L_path`, `L_Δ`, daño tardío (`h = 4`), **tasa de uso / ajuste no nulo / *fallback***, swaps `m_swap` a igual cuota, especificidad frente a episodio equivocado y *lead* permutado | Ningún promedio positivo justifica daño en `h = 1` o `h = 4`; `F7` debe vencer a `F6` y placebos | Real retrospectivo (`2023–2025` descriptivo) + prospectivo futuro |
| **Incertidumbre calibrada** | Bandas simultáneas (máx. residual absoluto sobre los 4 horizontes) en `FG-TPL`; cobertura conformal `85–95%` por grupo en `PSANH` | Calibración estrictamente pasada; nunca reportar cobertura nominal sin soporte | Real + sintético |
| **Integridad y frontera contable (`E0` / `E6`)** | `0` admisiones inválidas (fugas de futuro, donantes inmaduros, ajustes mezclados), `% auditable`, y residuo `B(u,e,p) = u − 100(1 − e/p)` a tolerancia `10⁻⁸ pp` | Aserciones deterministas; ausencia de evidencia **no** es cero | Auditoría de sistema |
| **Enlaces dirigidos (`§7.7`, ecs. 38–39)** | Frecuencia normalizada por oportunidad, contribución firmada `C^src_{ibh}`, pérdida por borrado fijo `V_{b→a,h}` (con piso `n_{b→a,h} ≥ n_min`), ganancia por reentrenar vecino | Reportar conteos y estabilidad de signo; nunca leer como causalidad | Descriptivo salvo piso de 8 bloques de 12 trimestres |

---

## 5. Nota del piloto de concepto `E3` (ya verificado en local)

En `implementations/fg-tpl/FG-TPL/Benchmarks/e3-concept-pilot/summary.json` (CPU local, `148.7 s`, caliper `0.25 SD`, estabilidad condicional `B_i^cond`):
- Anclar los bloques donantes a la media local elevó la auditabilidad de `0/20` a **`61–85%`**.
- `conv_frozen` mostró **alta sensibilidad general** (`thr_res = 0.637–0.787`), generando `ΔF_XAI ≈ 0.24–0.27` **incluso bajo `N0`, `N1` y `N2`**. Esto confirma por qué **el desempeño no puede medirse solo por `ΔF_XAI` positivo o precisión**: hay que exigir los controles nulos `N0–N2`, la resistencia `B5` y el riesgo a cobertura igualada.
