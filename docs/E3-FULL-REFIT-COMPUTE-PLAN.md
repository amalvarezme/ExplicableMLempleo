# Plan de cómputo y paralelismo — `E3` `full-refit` (`R = 200`, `r08 / v08`)

**Fecha:** 2026-12-20  
**Estado:** Plan medido en hardware real (sin autorización de lanzamiento; `remote-parallelism` nunca lanza trabajos).  
**Registro crudo:** [probe.json](../implementations/fg-tpl/FG-TPL/Benchmarks/e3-full-refit-timing-probe/probe.json).

## 1. Medición real en estación local (`24` núcleos CPU, `30 GiB` RAM, `24 GiB` libres, sin GPU NVIDIA)

| Unidad medida | Tiempo real | Detalle |
|---|---:|---|
| 1 refit `MaskedTransformer` (`W=8`, `135/33` windows, **1 hilo**) | **`0.1113 s`** | `18` épocas (*early stop* paciencia `8`), **`6.18 ms/época`** (`0.494 s` al tope de `80` épocas) |
| 1 refit `MaskedTransformer` (**4 hilos**) | `0.1118 s` | Sin ganancia sobre 1 hilo → conviene **multiproceso con `1` hilo/worker** |
| 1 ajuste de medoides (`K=4`, `10` inicios) | **`0.0029 s`** | `2.9 ms` |
| 10 episodios `run_assay` (`valid=64`, `attempts=512`, `caliper=0.25 SD`) | **`3.1716 s`** | **`0.3172 s/episodio`**, `9,113` llamadas al modelo, `8/10` auditables |
| Memoria pico por proceso | **`350.3 MiB`** | `10` workers ≈ `3.5 GiB` RAM (holgura total sobre `24 GiB` libres) |

## 2. Proyección de campañas (valores derivados de la sonda)

| Campaña | Unidades | Serial (1 core) | Paralelo local (`10–16` workers × 1 hilo) | Recomendación |
|---|---:|---:|---:|---|
| **`E3` `R = 200` `full-refit` + `v64/a512`** (`4` familias × `10` semillas, `~269` eps/unidad) | `40` | `72 min` (esperado) / `124 min` (cap 80 ép.) | **`~7–12 min`** (10 workers) | **LOCAL CPU** (no justifica GPU ni Kaggle) |
| **`E1` solo refits nulos** (`999 × 3` paneles, sin `assay`) | `2,997` | `5.7 min` (esperado) / `24.8 min` (cap 80 ép.) | **`~0.6–2.5 min`** (10 workers) | **LOCAL CPU** |
| **`E3` sobre `100` paneles `shift` reservados** (`R=200` + `v64/a512`) | `100` | `~180 min` (`3.0 h`) | **`~11–19 min`** (16 workers) | **LOCAL CPU** (cabe sobradamente < `5 h`) |
| **`E1` `999 × 3` CON `assay` completo dentro de cada nulo** | `2,997` | **`~71 h` core-CPU** | **`~4.4 h`** (16 workers local) | **Evaluar *sharding* por réplica** (si se exige *assay* completo dentro de cada nulo) |

> **Regla de `remote-parallelism` ("GPU never by default"):** en `W=8` con redes compactas (`~170` ventanas), la transferencia CPU↔GPU y el *setup* de sesión remota dominan por completo. `E3` `R=200` y los `100` paneles `shift` **se ejecutan mejor localmente en CPU multiproceso (`1` hilo/worker)**; solo la matriz completa `2,997 × assay` podría justificar paralelismo entre múltiples máquinas/cuentas.

## 3. Lista de reproducibilidad obligatoria (si se ejecuta local o por *shards*)

- **Eje de distribución:** `(family, seed)` o `replicate` — **nunca** por brazo (`B4`, `B7`, `B7+B5`, `placebo`) ni por comparación.
- **Hilos deterministas:** fijar `torch.set_num_threads(1)`, `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1` por worker.
- **Semillas independientes con clave:** simulación `2711`, intervenciones `3711`, remuestreo `4711`, ajuste `1701..1710` (mismos *streams* sin importar el número de workers).
- **Estampado (*stamp*):** commit de `fg-tpl`, digest de `r08`/`v08`, versión de Python/PyTorch/NumPy y flag `--no-overwrite` por salida.
- **Checkpointing:** 1 archivo JSON por unidad `(family, seed)` para reanudar sin perder progreso.
- **Parada humana:** ningún job o campaña real se lanza sin aprobación explícita.
