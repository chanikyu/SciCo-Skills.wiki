# ⚗️ microbiome-metabolome-analysis

🌐 **English** · [한국어](microbiome-metabolome-analysis-ko) · [日本語](microbiome-metabolome-analysis-ja) · [中文](microbiome-metabolome-analysis-zh) · [Español](microbiome-metabolome-analysis-es)

The standard **untargeted-metabolomics statistical workflow** — from an **annotated feature table**
(the MetaboAnalyst "Statistical Analysis" scope; raw peak-picking assumed done) — filtering →
normalization → transform + scale → univariate → multivariate → heatmap → optional enrichment. Same
design as the other SciCo skills: enter at any stage, conda-managed **pure-Python** stats. Figures
reuse [scientific-data-viz](scientific-data-viz).

## 🤖 Use it in Claude

> *"Run microbiome-metabolome-analysis on this metabolite table, group = condition."*
>
> *"metabolomics stats: PQN → log+Pareto → PLS-DA + VIP with a permutation test"*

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

Enter at any stage: **feature table → full; a stats/results table → figures.**

## Example output

Real run via the skill on synthetic data (40 samples × 200 metabolites, Control vs Disease) — **A**
metabolome PCA, **B** univariate volcano (BH-FDR), **C** PLS-DA scores with the honest permutation
*P*, **D** top features by VIP (>1). Code-rendered by [scientific-data-viz](scientific-data-viz); the
input is simulated demo data.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-example.png" width="96%" alt="microbiome-metabolome-analysis result: PCA, volcano, PLS-DA, VIP"/>
</p>

## Run it directly (Python)

The skill runs this for you; you can also run it yourself:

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

## Notes

- Order is fixed: **filter → PQN → log + Pareto → stats**, all group-blind (no leakage).
- **PLS-DA overfits** — CV accuracy + a permutation test are always reported.
- Enrichment (ORA) is a **separate helper** (needs KEGG/HMDB IDs), not auto-run; results inherit
  annotation-confidence (MSI level) uncertainty. Pure Python; env `scico-metabolome`. See [Installation](Installation).

---

[← Home](Home)
