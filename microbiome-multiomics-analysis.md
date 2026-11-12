# 🔗 microbiome-multiomics-analysis

🌐 **English** · [한국어](microbiome-multiomics-analysis-ko) · [日本語](microbiome-multiomics-analysis-ja) · [中文](microbiome-multiomics-analysis-zh) · [Español](microbiome-multiomics-analysis-es)

**Integrate** two or three paired omics — metagenome (taxa / function), metatranscriptome
(expression), metabolome (metabolites) — on the **same samples** — into one analysis: which layers
carry the condition signal, which features couple across layers, and whether the layers agree. Same
design as the other SciCo skills; figures reuse [scientific-data-viz](scientific-data-viz). Builds on
the per-omic skills ([shotgun-analysis](shotgun-analysis),
[metatranscriptome-analysis](metatranscriptome-analysis),
[microbiome-metabolome-analysis](microbiome-metabolome-analysis)) — run those first to get each table.

## 🤖 Use it in Claude

> *"Integrate this metagenome + metabolome table, condition = disease."*
>
> *"cross-omic correlation network + MOFA factors for these paired omics"*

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

## Example output

Real run via the skill on synthetic **paired 3-omics** (30 samples, Healthy vs Disease) — **A**
per-omic PERMANOVA (condition footprint), **B** cross-omic Spearman ρ heatmap (BH-FDR; the coupled
taxa–metabolite block is visible), **C** Procrustes + Mantel concordance. Code-rendered by
[scientific-data-viz](scientific-data-viz); the input is simulated demo data.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-example.png" width="96%" alt="microbiome-multiomics-analysis result: PERMANOVA per omic, cross-omic correlation heatmap, Procrustes concordance"/>
</p>

## Run it directly (Python)

The skill runs this for you; you can also run it yourself:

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

## Notes

- **Compositional omics are CLR-transformed** before correlation/PERMANOVA (raw relative abundance
  makes spurious negatives); metabolome is log + scaled.
- Cross-omic tests are bounded (prevalence / top-N) and BH-FDR'd **per omic-pair**; the tested count
  is reported. Correlation ≠ causation; < ~20 paired samples is exploratory.
- **DIABLO is R-only** — a concatenated-CLR PLS-DA is offered as the substitute. env `scico-multiomics`.
  See [Installation](Installation).

---

[← Home](Home)
