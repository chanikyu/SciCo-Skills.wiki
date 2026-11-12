# 🔗 microbiome-multiomics-analysis

[English](microbiome-multiomics-analysis) · [한국어](microbiome-multiomics-analysis-ko) · [日本語](microbiome-multiomics-analysis-ja) · [中文](microbiome-multiomics-analysis-zh) · 🌐 **Español**

**Integra** dos o tres ómicas emparejadas — metagenoma (taxones / función), metatranscriptoma
(expresión), metaboloma (metabolitos) — sobre las **mismas muestras** — en un único análisis: qué capas
portan la señal de la condición, qué features se acoplan entre capas y si las capas concuerdan. Mismo
diseño que las demás skills de SciCo; las figuras reutilizan [scientific-data-viz](scientific-data-viz-es). Se apoya en
las skills por ómica ([shotgun-analysis](shotgun-analysis-es),
[metatranscriptome-analysis](metatranscriptome-analysis-es),
[microbiome-metabolome-analysis](microbiome-metabolome-analysis-es)) — ejecútalas primero para obtener cada tabla.

## 🤖 Úsalo en Claude

> *"Integra esta tabla de metagenoma + metaboloma, condition = disease."*
>
> *"red de correlación inter-ómica + factores MOFA para estas ómicas emparejadas"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-workflow.png" width="92%" alt="microbiome-multiomics-analysis pipeline: paired omic tables → align + transform → per-omic footprint, cross-omic correlation, concordance → output"/>
</p>

```
{omic tables} + metadata ─(align samples; report drops)→ per omic ─(CLR [compositional] · log+scale [metabolome])→
 per omic ── PERMANOVA (Aitchison) + dispersion check → condition footprint (R², p) per layer
 cross-omic ── Spearman correlation (A×B) + BH-FDR → significant pairs + bipartite network
 concordance ── Procrustes (PCoA overlay) + Mantel → do the layers arrange samples congruently?
 (optional) MOFA+ shared factors · concatenated-CLR PLS-DA (DIABLO substitute)
→ tables/ images/ (correlation heatmap, PERMANOVA, Procrustes) script/ logs/ report.md
```

## Ejemplo de salida

Ejecución real mediante la skill sobre **3 ómicas emparejadas** sintéticas (30 muestras, Healthy vs Disease) — **A**
PERMANOVA por ómica (huella de la condición), **B** heatmap de ρ de Spearman inter-ómica (BH-FDR; se ve el bloque
acoplado taxón–metabolito), **C** concordancia por Procrustes + Mantel. Renderizado por código con
[scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-example.png" width="96%" alt="microbiome-multiomics-analysis result: PERMANOVA per omic, cross-omic correlation heatmap, Procrustes concordance"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/microbiome-multiomics-analysis")
import pipeline
pipeline.run(
    omics={                       # one table per omic (samples x features)
        "microbiome": "genus.csv",
        "metabolome": "metabolites.csv",
    },
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    min_overlap=8,                # min shared samples required across omics
    top_n=200,                    # features kept per omic for integration
    do_mofa=False,                # True to add MOFA+ latent factors
    do_plsda=False,               # True to add PLS-DA
)
```

## Notas

- **Las ómicas composicionales se transforman con CLR** antes de la correlación/PERMANOVA (la abundancia relativa
  cruda genera negativos espurios); el metaboloma se transforma con log + escalado.
- Las pruebas inter-ómicas están acotadas (prevalencia / top-N) y se corrigen con BH-FDR **por par de ómicas**; se
  informa el número de pruebas realizadas. Correlación ≠ causalidad; < ~20 muestras emparejadas es exploratorio.
- **DIABLO es solo para R** — se ofrece un PLS-DA sobre CLR concatenado como sustituto. entorno `scico-multiomics`.
  Consulta [Installation](Installation-es).

---

[← Home](Home-es)
