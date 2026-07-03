# 🦠 shotgun-analysis

🌐 **English** · [한국어](shotgun-analysis-ko) · [日本語](shotgun-analysis-ja) · [中文](shotgun-analysis-zh) · [Español](shotgun-analysis-es)

The standard **shotgun metagenomics** workflow, end to end — from raw FASTQ or an abundance
table — with the **same design as [amplicon-analysis](amplicon-analysis)**: enter at any stage,
conda-managed tools, user-provided databases. The downstream community analysis (diversity +
differential abundance) **reuses the amplicon-analysis core**; figures reuse
[scientific-data-viz](scientific-data-viz).

## 🤖 Use it in Claude

You don't run any Python yourself — **describe your data to Claude** and it runs the pipeline
(sets up the conda env, runs the tools, computes diversity + differential abundance, saves the
figures and `report.md`). For example:

> *"Run shotgun-analysis on this FASTQ dir with MetaPhlAn, group by `condition`."*
>
> *"metagenome assembly track: MEGAHIT → MAGs (MetaBAT2 / CONCOCT / SemiBin2 + DAS_Tool) → CheckM2 + GTDB-Tk"*

Claude detects which stage your input is at, asks for any database paths it needs, picks the
tool options from your data, runs each stage (saving logs), and points you to the outputs.

## Pipeline

```
raw FASTQ ─(fastp QC + host removal[optional, Bowtie2])→ clean reads
clean reads ┬─ READ track (default): MetaPhlAn | Kraken2+Bracken → species × samples abundance
            │                        (+ optional HUMAnN → pathway / gene-family abundance)
            └─ ASSEMBLY track: MEGAHIT|metaSPAdes → map → bin (MetaBAT2 + CONCOCT + SemiBin2
                               → DAS_Tool consensus) → CheckM2 QC → GTDB-Tk taxonomy → CoverM
                               → MAG × samples abundance
abundance table (taxa OR MAGs) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                               → differential abundance → tables/ images/ script/ logs/ report.md
```

Pick the track with `track="read"` (default) or `track="assembly"`; the profiler with
`profiler="metaphlan"` / `"kraken2"`. Entry points: FASTQ → full pipeline; abundance table →
diversity + differential; distance matrix → PCoA + PERMANOVA; alpha table → group test.

## Example output

Example 4-panel result from the **tested downstream** on a synthetic species abundance table
(20 samples, Healthy vs Disease) — **A** taxonomic composition (species), **B** alpha diversity
(Shannon), **C** beta diversity (Bray–Curtis PCoA + PERMANOVA, 95% group ellipses), **D** differential
abundance by species. Code-rendered exactly through [scientific-data-viz](scientific-data-viz); the input is simulated demo data.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/shotgun-example.png" width="96%" alt="shotgun-analysis result: species composition, alpha, beta PCoA with PERMANOVA and ellipses, differential abundance by species"/>
</p>

## ⚠️ Before you run — cautions

- **Databases are large and user-provided.** Download them yourself and pass the paths — the
  skill never bundles or silently downloads them:
  - Kraken2 standard DB **~50–100 GB**, **GTDB-Tk ~100 GB** (assembly), HUMAnN DBs (large),
    MetaPhlAn (~few GB), a host Bowtie2 index. A missing DB → that optional stage is **skipped**, not faked.
- **The assembly track is compute-heavy** — assembly (especially co-assembly) can need
  **tens–100+ GB RAM**; run it on a workstation/cluster, not a laptop.
- **The conda env is big** — first `scico-shotgun` create pulls many tools (fastp, bowtie2,
  metaphlan, kraken2, humann, megahit, metabat2, concoct, semibin, das_tool, checkm2, gtdb-tk, coverm).

## Run it directly (Python)

```python
import sys; sys.path.insert(0, "skills/shotgun-analysis")
import pipeline
pipeline.run(
    input_path="abundance.tsv",   # FASTQ dir / abundance table / distance matrix / alpha table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    profiler="metaphlan",         # read track: "metaphlan" or "kraken2"
    track="read",                 # or "assembly"
)
```

## Environment

One conda env, **`scico-shotgun`** — created on first use (asks first). See [Installation](Installation).

## Honesty

Every tool, version, database, and threshold is stated; multiple testing is corrected; host
removal and functional / assembly stages are opt-in and reported; a missing database skips that
stage with a clear note; significance is never invented.

---

[← Home](Home)
