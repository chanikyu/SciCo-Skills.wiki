# ⚗️ microbiome-metabolome-analysis

[English](microbiome-metabolome-analysis) · [한국어](microbiome-metabolome-analysis-ko) · [日本語](microbiome-metabolome-analysis-ja) · [中文](microbiome-metabolome-analysis-zh) · 🌐 **Español**

El **flujo de trabajo estadístico estándar de metabolómica no dirigida** — a partir de una **tabla de features anotada**
(el ámbito de "Statistical Analysis" de MetaboAnalyst; se asume que el picado de picos ya está hecho) — filtrado →
normalización → transformación + escalado → univariante → multivariante → heatmap → enriquecimiento opcional. Mismo
diseño que las demás skills de SciCo: entra en cualquier etapa, estadística **puramente en Python** gestionada con
conda. Las figuras reutilizan [scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

> *"Ejecuta microbiome-metabolome-analysis en esta tabla de metabolitos, group = condition."*
>
> *"estadística de metabolómica: PQN → log+Pareto → PLS-DA + VIP con un test de permutación"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-workflow.png" width="92%" alt="microbiome-metabolome-analysis pipeline: annotated feature table → clean → normalize, transform, scale → univariate + multivariate statistics → output"/>
</p>

```
annotated table ─(clean: drop >50% missing → half-min impute → prevalence/variance filter, group-blind)→
   ─(normalize: PQN)→ ─(transform: log)→ ─(scale: Pareto)→
univariate: t / Mann-Whitney (2 grp) · ANOVA / Kruskal (>2) + fold-change → BH-FDR → volcano
multivariate: PCA → PLS-DA + VIP + CV accuracy + permutation test → heatmap (top features)
→ tables/ images/ (PCA, volcano, PLS-DA + VIP, heatmap) script/ logs/ report.md
```

Entra en cualquier etapa: **tabla de features → completo; una tabla de estadísticas/resultados → figuras.**

## Ejemplo de salida

Ejecución real mediante la skill sobre datos sintéticos (40 muestras × 200 metabolitos, Control vs Disease) — **A**
PCA del metaboloma, **B** volcano univariante (BH-FDR), **C** puntuaciones (scores) de PLS-DA con el *P* honesto de
permutación, **D** features principales por VIP (>1). Renderizado por código con
[scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-example.png" width="96%" alt="microbiome-metabolome-analysis result: PCA, volcano, PLS-DA, VIP"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/microbiome-metabolome-analysis")
import pipeline
pipeline.run(
    input_path="metabolites.csv", # samples x metabolites table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    impute="halfmin",             # missing-value imputation
    norm="pqn",                   # normalization (probabilistic quotient)
    scale="pareto",               # scaling before multivariate stats
    padj_thr=0.05, lfc_thr=1.0,
)
```

## Notas

- El orden es fijo: **filtrado → PQN → log + Pareto → estadística**, todo ciego al grupo (sin fuga de información).
- **PLS-DA sobreajusta** — siempre se informan la exactitud (accuracy) por validación cruzada (CV) y un test de permutación.
- El enriquecimiento (ORA) es un **ayudante separado** (necesita IDs de KEGG/HMDB), no se ejecuta automáticamente; los
  resultados heredan la incertidumbre de la confianza de anotación (nivel MSI). Puramente en Python; entorno
  `scico-metabolome`. Consulta [Installation](Installation-es).

---

[← Home](Home-es)
