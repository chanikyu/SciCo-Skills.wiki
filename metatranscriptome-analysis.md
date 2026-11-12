# 🧪 metatranscriptome-analysis

🌐 **English** · [한국어](metatranscriptome-analysis-ko) · [日本語](metatranscriptome-analysis-ja) · [中文](metatranscriptome-analysis-zh) · [Español](metatranscriptome-analysis-es)

The standard **community RNA-seq (metatranscriptome)** pipeline — QC → host removal → **rRNA removal**
→ functional + taxonomic profiling of the **active** community → differential abundance + diversity —
from raw FASTQ or an abundance table. Same design as [shotgun-analysis](shotgun-analysis) (which it
reuses); the difference is **rRNA depletion (SortMeRNA)** and that profiling is on RNA. Downstream
reuses the [amplicon-analysis](amplicon-analysis) core; figures reuse [scientific-data-viz](scientific-data-viz).

## 🤖 Use it in Claude

> *"metatranscriptome-analysis on this HUMAnN pathabundance table, condition = disease."*
>
> *"community RNA from FASTQ: SortMeRNA rRNA removal → HUMAnN → differential pathways"*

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

Enter at any stage: **FASTQ → full; a function/taxonomic abundance table → diversity + differential.**

## Example output

Example from the **tested downstream** on a synthetic pathway abundance table (20 samples, Healthy vs
Disease) — **A** expressed-pathway composition, **B** alpha diversity, **C** beta diversity (Bray–Curtis
PCoA + PERMANOVA, 95% ellipses), **D** differential expression by pathway. Code-rendered exactly by
[scientific-data-viz](scientific-data-viz); the input is simulated demo data.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-example.png" width="96%" alt="metatranscriptome-analysis result: pathway composition, alpha, beta PCoA, differential by pathway"/>
</p>

## Run it directly (Python)

The skill runs this for you; you can also run it yourself:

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

## Notes

- **rRNA removal (SortMeRNA) is essential** for metatranscriptomes; the % removed is reported.
- Abundance here is **expression** of functions/taxa, not just presence.
- DBs (host / rRNA / HUMAnN / MetaPhlAn) are user-provided; env `scico-metatx` on first use. See [Installation](Installation).

---

[← Home](Home)
