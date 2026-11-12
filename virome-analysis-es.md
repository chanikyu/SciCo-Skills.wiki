# 👾 virome-analysis

[English](virome-analysis) · [한국어](virome-analysis-ko) · [日本語](virome-analysis-ja) · [中文](virome-analysis-zh) · 🌐 **Español**

Recupera y analiza el **viroma** — los virus y bacteriófagos que los perfiladores bacterianos
(MetaPhlAn / Kraken) ignoran — a partir de un metagenoma: identifica contigs virales → QC → dereplica en
**vOTUs** → abundancia por mapeo de lecturas → diversidad + diferencial. El mismo diseño que las demás skills de SciCo.
El análisis posterior **reutiliza el núcleo de [amplicon-analysis](amplicon-analysis-es)**; las figuras reutilizan
[scientific-data-viz](scientific-data-viz-es); se apoya en [shotgun-analysis](shotgun-analysis-es) (ensamblaje).

## 🤖 Úsalo en Claude

> *"virome-analysis sobre estos contigs — geNomad → CheckV → vOTUs → mapea estas lecturas → diferencial por grupo."*
>
> *"analiza esta tabla de abundancia de vOTUs: diversidad de Jaccard + vOTUs diferenciales"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-workflow.png" width="92%" alt="virome-analysis pipeline: contigs → viral identification + QC (geNomad, CheckV, dereplication) → vOTU abundance → community analysis → output"/>
</p>

```
contigs (≥1.5 kb) ─(geNomad: viral identification)→ ─(CheckV: QC + provirus excision, keep Medium+)→
   ─(dereplicate: 95% ANI / 85% AF, MIUViG)→ vOTUs ─(map reads: CoverM, breadth ≥75%)→ vOTU × samples abundance
abundance → CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
          → differential abundance → tables/ images/ script/ logs/ report.md
```

Opcional / externo (no se ejecuta automáticamente): taxonomía · hospedador con iPHoP · estilo de vida con BACPHLIP · vConTACT3 · VirSorter2.
Entra en cualquier etapa: **contigs → completo; una tabla de abundancia de vOTUs → diversidad + diferencial.**

## Ejemplo de salida

Análisis posterior real mediante la skill sobre una tabla sintética de vOTUs (30 muestras, Sano vs Enfermo) — **A** niveles de
calidad de CheckV + dereplicación (210 genomas → 120 vOTUs), **B** riqueza de vOTUs por grupo, **C** diversidad beta
(PCoA de **Jaccard** + PERMANOVA, elipses del 95%), **D** vOTUs diferenciales. Renderizado por código con
[scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-example.png" width="96%" alt="virome-analysis result: CheckV quality tiers, vOTU richness, Jaccard PCoA, differential vOTUs"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/virome-analysis")
import pipeline
pipeline.run(
    input_path="contigs.fasta",   # contigs FASTA / vOTU abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    reads_dir="reads/",           # required at the contigs stage (maps reads for vOTU abundance)
    min_score=0.7,                # geNomad viral-score cutoff
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
)
```

## Notas

- **Un vOTU se cuenta como presente solo por encima de una amplitud de cobertura ≥ 75%** (no por una lectura suelta).
- **La predicción del hospedador (iPHoP) es de baja confianza** y la taxonomía viral es aproximada — se indica, y no se ejecuta automáticamente.
- El RPKM viral es **composicional** (CLR lo maneja; las tablas de viroma son dispersas → mayor `min_prevalence`);
  la riqueza está **confundida por la profundidad**; reporta **Jaccard** junto con Bray–Curtis. Las bases de datos son grandes (geNomad ~1.4 GB,
  CheckV ~10 GB, iPHoP ~40 GB opcional); entorno `scico-virome`. Consulta [Installation](Installation-es).

---

[← Home](Home-es)
