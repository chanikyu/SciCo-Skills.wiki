# 🧪 metatranscriptome-analysis

[English](metatranscriptome-analysis) · [한국어](metatranscriptome-analysis-ko) · [日本語](metatranscriptome-analysis-ja) · [中文](metatranscriptome-analysis-zh) · 🌐 **Español**

El pipeline estándar de **RNA-seq de comunidad (metatranscriptoma)** — QC → eliminación del hospedador → **eliminación de rRNA**
→ perfilado funcional + taxonómico de la comunidad **activa** → abundancia diferencial + diversidad —
a partir de FASTQ crudo o una tabla de abundancia. Mismo diseño que [shotgun-analysis](shotgun-analysis-es) (que
reutiliza); la diferencia es la **depleción de rRNA (SortMeRNA)** y que el perfilado se hace sobre RNA. El análisis posterior
reutiliza el núcleo de [amplicon-analysis](amplicon-analysis-es); las figuras reutilizan [scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

> *"metatranscriptome-analysis en esta tabla de pathabundance de HUMAnN, condition = disease."*
>
> *"RNA de comunidad desde FASTQ: eliminación de rRNA con SortMeRNA → HUMAnN → rutas diferenciales"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-workflow.png" width="92%" alt="metatranscriptome-analysis pipeline: FASTQ → QC, host and rRNA removal → function / taxonomy profiling → community analysis → output"/>
</p>

```
raw FASTQ ─(fastp QC + host removal[opt])→ ─(rRNA removal: SortMeRNA)→ non-rRNA mRNA
mRNA ┬─(HUMAnN)→ pathway / gene-family abundance (function expression)
     └─(MetaPhlAn)→ species abundance (active community)
abundance (functions OR taxa) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                              → differential abundance → tables/ images/ script/ logs/ report.md
```

Entra en cualquier etapa: **FASTQ → completo; una tabla de abundancia funcional/taxonómica → diversidad + diferencial.**

## Ejemplo de salida

Ejemplo del **análisis posterior probado** sobre una tabla sintética de abundancia de rutas (20 muestras, Healthy vs
Disease) — **A** composición de rutas expresadas, **B** diversidad alfa, **C** diversidad beta (PCoA de Bray–Curtis
+ PERMANOVA, elipses al 95%), **D** expresión diferencial por ruta. Renderizado por código de forma exacta por
[scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-example.png" width="96%" alt="metatranscriptome-analysis result: pathway composition, alpha, beta PCoA, differential by pathway"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/metatranscriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    profiler="humann",            # functional/taxonomic profiler
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
    threads=4,
)
```

## Notas

- **La eliminación de rRNA (SortMeRNA) es esencial** para los metatranscriptomas; se informa el % eliminado.
- La abundancia aquí es la **expresión** de funciones/taxones, no solo la presencia.
- Las DBs (hospedador / rRNA / HUMAnN / MetaPhlAn) las proporciona el usuario; entorno `scico-metatx` en el primer uso. Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
