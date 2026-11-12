# 📈 transcriptome-analysis

[English](transcriptome-analysis) · [한국어](transcriptome-analysis-ko) · [日本語](transcriptome-analysis-ja) · [中文](transcriptome-analysis-zh) · 🌐 **Español**

El pipeline estándar de **RNA-seq en masa (bulk)** — QC → cuantificación → **expresión diferencial** →
enriquecimiento — a partir de FASTQ crudo o una matriz de conteos de genes. Mismo diseño que las otras habilidades de SciCo: entra en
cualquier etapa, herramientas gestionadas por conda, referencias proporcionadas por el usuario. La DE usa **pydeseq2** (modelo DESeq2, Python
puro); las figuras reutilizan [scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

> *"Ejecuta transcriptome-analysis en esta matriz de conteos, condition = treatment."*
>
> *"RNA-seq desde FASTQ: salmon quant → DE con pydeseq2 → volcano + PCA"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-workflow.png" width="92%" alt="transcriptome-analysis pipeline: FASTQ → QC + quantification → gene count matrix → differential expression + enrichment → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ ─(quantify, --aligner salmon | kallisto | star)→ gene × samples counts
counts + metadata ─(pydeseq2: size factors → dispersion → Wald → BH-FDR)→ DE genes ─(enrichment)→
→ tables/ images/ (PCA, volcano, heatmap) script/ logs/ report.md
```

Entra en cualquier etapa: **FASTQ → completo; una matriz de conteos de genes → desde la DE en adelante; una tabla de DE → figuras.**

## Ejemplo de salida

Ejecución real de **pydeseq2** sobre conteos sintéticos (2000 genes × 12 muestras, Control vs Treatment) — **A**
PCA de muestras (elipses al 95%), **B** volcano (genes DE), **C** heatmap (genes DE principales). Renderizado por código de forma
exacta por [scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-example.png" width="96%" alt="transcriptome-analysis result: PCA, volcano, heatmap"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/transcriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / count matrix (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    aligner="salmon",             # quantifier (e.g. salmon)
    ref_level=None,               # baseline/control level of the condition
    min_count=10,                 # low-count gene filter
    padj_thr=0.05, lfc_thr=1.0,
    threads=4,
)
```

## Notas

- pydeseq2 necesita **conteos** crudos (no TPM/FPKM); los genes de bajo conteo se filtran y se informan.
- El índice de referencia / GTF / conjuntos de genes los proporciona el usuario; entorno `scico-transcriptome` en el primer uso. Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
