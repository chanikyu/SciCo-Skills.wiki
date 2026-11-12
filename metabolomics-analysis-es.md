# ⚛️ metabolomics-analysis

[English](metabolomics-analysis) · [한국어](metabolomics-analysis-ko) · [日本語](metabolomics-analysis-ja) · [中文](metabolomics-analysis-zh) · 🌐 **Español**

El pipeline **upstream** (fase inicial) de metabolómica no dirigida — espectros crudos de LC-MS / GC-MS → **tabla
de features anotada** — la mitad que [microbiome-metabolome-analysis](microbiome-metabolome-analysis-es)
(estadística downstream) da por hecha. Detección → alineamiento → QC → **anotación**, para **LC-MS y
GC-MS por igual**. Mismo diseño que las demás skills de SciCo; las figuras reutilizan [scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

> *"Ejecuta metabolomics-analysis sobre este directorio mzML, LC-MS, y luego anota con esta biblioteca MoNA."*
>
> *"Haz QC de esta tabla de features (QC agrupado + blancos) y corrige la deriva → pásala a estadística"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-workflow.png" width="92%" alt="metabolomics-analysis pipeline: raw LC-MS / GC-MS → feature detection → feature QC → annotation → output"/>
</p>

```
raw (mzML/.CDF) ┬─ LC-MS ── feature detection (asari [Python] / XCMS) → RT alignment → gap-fill → isotope/adduct
                └─ GC-MS ── deconvolution (eRah / MS-DIAL) → retention index (RIAssigner) → EI matching
feature table ─(QC: pooled-QC RSD filter + blank filter + QC-RLSC drift correction)→ clean table
clean table + per-feature spectra ─(annotate: matchms spectral match, precursor-gated → MSI level)→ annotations
→ tables/ (feature_table_clean.csv, annotations.csv) images/ (QC RSD, annotation MSI) logs/ report.md
```

Entra en cualquier etapa: **mzML → completo; una tabla de features → QC + anotación; una tabla anotada → estadística.**

## Ejemplo de salida

Ejecución real mediante la skill sobre datos sintéticos de LC-MS (30 muestras con QC agrupado + blancos, 200 features) —
**A** filtro RSD de QC agrupado (reproducibilidad), **B** corrección de deriva QC-RLSC (crudo vs. corregido a lo largo del
orden de inyección), **C** confianza de la anotación (niveles MSI — la mayoría de los features son putativos/desconocidos, la
realidad honesta). Renderizado por código con [scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-example.png" width="96%" alt="metabolomics-analysis result: QC RSD, QC-RLSC drift correction, annotation MSI levels"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/metabolomics-analysis")
import pipeline
pipeline.run(
    input_path="feature_table.csv",  # raw dir (feature detection) or feature table (stage auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    out_dir="results",
    platform="lc",                   # "lc" (LC-MS) or "gc" (GC-MS)
    engine="asari",                  # LC feature-detection engine
    mode="pos",                      # ionization mode: "pos" or "neg"
    max_rsd=0.30,                    # drop features with QC RSD above this
)
```

## Notas

- **Orden del QC**: filtro de blancos → corrección de deriva QC-RLSC → filtro RSD (deriva antes que RSD).
- La **anotación** necesita espectros MS2/EI por feature + una biblioteca; **el nivel 2 requiere concordancia de masa
  exacta del precursor** — las coincidencias solo espectrales son de nivel 3; la mayoría de los features no dirigidos son de nivel 2–3 (putativos).
- **La deconvolución de GC-MS envuelve eRah / MS-DIAL** (sin opción en Python puro); RI mediante RIAssigner cuando se
  proporciona una referencia de alcanos/FAME. entorno `scico-metabolomics`. Consulta [Installation](Installation-es).

---

[← Home](Home-es)
