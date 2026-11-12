# 💊 resistome-analysis

[English](resistome-analysis) · [한국어](resistome-analysis-ko) · [日本語](resistome-analysis-ja) · [中文](resistome-analysis-zh) · 🌐 **Español**

Perfila el **resistoma** — los genes de resistencia a antibióticos (ARG) de toda una **comunidad**
microbiana — directamente a partir de las **lecturas** de un metagenoma shotgun: detecta ARG → normaliza →
agrega por clases de fármaco → **abundancia ARG × muestras** → diversidad + diferencial. Se distingue de
[amr-profiling](amr-profiling-es) (un genoma de un único aislado); aquí la entrada es una **comunidad**,
cuantificada a partir de las lecturas. El mismo diseño que las demás skills de SciCo. El análisis posterior
**reutiliza el núcleo de [amplicon-analysis](amplicon-analysis-es)**; las figuras reutilizan
[scientific-data-viz](scientific-data-viz-es); reutiliza el QC de [shotgun-analysis](shotgun-analysis-es).

## 🤖 Úsalo en Claude

> *"resistome-analysis sobre estas lecturas — DeepARG → normaliza → ARG diferenciales por grupo."*
>
> *"analiza esta tabla de abundancia de ARG: composición por clase de fármaco + diversidad + diferencial"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-workflow.png" width="92%" alt="resistome-analysis pipeline: QC'd reads → ARG detection + hAMRonization → normalization → drug-class summary, diversity and differential abundance → output"/>
</p>

```
QC'd reads (host-removed) ─(ARG detection: RGI bwt/CARD · DeepARG · AMR++/MEGARes)→ ARG hits
   ─(hAMRonization: harmonize outputs)→ ─(normalize: RPKM + per-single-copy-gene / per-16S)→ ARG × samples
ARG table ┬─(aggregate to drug classes / mechanisms via ARO)→ drug-class × samples summary
          └─ CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
             → differential abundance (which ARGs differ by group)
→ tables/ (arg_abundance.csv, drug_class.csv) images/ logs/ report.md
```

Entra en cualquier etapa: **lecturas → completo; informes de hAMRonization → normalización + aguas abajo; una tabla de ARG → diversidad + diferencial.**

## Bases de datos (proporcionadas por el usuario)

**CARD** (RGI, ~200 MB; académica/no comercial) o **DeepARG** (modelos incluidos — sin BD externa, la más simple)
o **MEGARes** (AMR++, ~30 MB, redistribuible). Una BD ausente → ese motor se omite con una nota.

## Ejemplo de salida

Análisis posterior real mediante la skill sobre una tabla de ARG sintética (30 muestras, Control vs Tratado con
antibiótico) — **A** resistoma por clase de fármaco (β-lactámicos + tetraciclinas se expanden bajo tratamiento),
**B** carga total de ARG por grupo, **C** diversidad beta (PCoA de Bray–Curtis + PERMANOVA, elipses del 95%),
**D** ARG diferenciales (efecto CLR, etiquetados por clase). Renderizado por código con
[scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-example.png" width="96%" alt="resistome-analysis result: drug-class composition, total ARG load, Bray-Curtis PCoA, differential ARGs"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/resistome-analysis")
import pipeline
pipeline.run(
    input_path="arg_abundance.csv",  # reads dir / hAMRonization reports / ARG abundance table (auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    group_col="group",
    out_dir="results",
    engine="deeparg",                # "deeparg" (models bundled) | "rgi" (needs CARD)
    da_method="clr_test",            # differential abundance test
    metric="braycurtis",             # beta-diversity distance
)
```

## Notas

- **Genotipo ≠ fenotipo clínico** — un ARG detectado predice riesgo, no el resultado del tratamiento.
- **La base de datos domina** — las BD/pipelines discrepan **16–45×**; indica BD + versión + herramienta + umbrales.
- Los conteos crudos no son comparables — **normaliza** (RPKM + por gen de copia única / por 16S). **La riqueza de ARG
  está confundida por la profundidad** → alfa sobre **conteos rarefactados**, no RPKM. El diferencial CLR es invariante
  a la escala, de modo que la normalización por marcador afecta a Bray–Curtis + al resumen por clase de fármaco, no a la
  prueba CLR. entorno `scico-resistome` (modelos de DeepARG incluidos; CARD ~200 MB para RGI). Consulta [Installation](Installation-es).

---

[← Home](Home-es)
