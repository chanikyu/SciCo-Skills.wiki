<div align="center">

🌐 **English** · [한국어](Home-ko) · [日本語](Home-ja) · [中文](Home-zh) · [Español](Home-es)

<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/logo.png" width="150" alt="SciCo-Skills logo"/>

# SciCo-Skills

### A collection of **Claude Code skills** for scientific research & publication.

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Skills-8A2BE2?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/version-1.6.0-1f77b4?style=for-the-badge" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-2ca02c?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <a href="https://github.com/chanikyu/SciCo-Skills"><img src="https://img.shields.io/badge/repo-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

Describe your data in natural language and Claude runs the right skill —
**code-rendered, exact, honest** science outputs (diversity, statistics, figures).

</div>

---

## 📦 Skills

<details>
<summary><b>🦠 Microbiome — community</b></summary>

**Metagenome (DNA)**

| Skill | What it does |
|---|---|
| 🧬 [amplicon-analysis](amplicon-analysis) | 16S/ITS microbiome pipeline — FASTQ (DADA2) or feature table → preprocess → **alpha** & **beta** diversity (distance, PCoA, PERMANOVA) → **differential abundance** — with journal figures. Enter at any stage; powered by scikit-bio; reuses `scientific-data-viz`. |
| 🦠 [shotgun-analysis](shotgun-analysis) | Shotgun metagenomics — QC + host removal → **read-based** profiling (MetaPhlAn / Kraken2+Bracken, HUMAnN) **or** **assembly-based** MAGs (MEGAHIT → MetaBAT2 + CONCOCT + SemiBin2 → DAS_Tool, CheckM2, GTDB-Tk) → diversity & **differential abundance**. Reuses the amplicon-analysis core. |
| 👾 [virome-analysis](virome-analysis) | **Virome / phages** from a metagenome — geNomad viral identification → CheckV QC → **vOTUs** (95% ANI/85% AF) → CoverM abundance (breadth ≥75%) → diversity & **differential**. Reuses the amplicon core; builds on shotgun assembly. |
| 💊 [resistome-analysis](resistome-analysis) | **Resistome / community AMR** from a metagenome's reads — ARG detection (RGI/CARD, DeepARG, AMR++) → hAMRonization → normalize (RPKM + per-cell) → drug-class aggregation → ARG × samples → diversity & **differential**. Reuses the amplicon core (vs amr-profiling for a single isolate). |
| 🧭 [strain-tracking](strain-tracking) | **Strain tracking** across a metagenome cohort — same-strain sharing / transmission / persistence: profiling (StrainPhlAn 4, inStrain popANI) → per-species strain distance matrices → sharing network + longitudinal persistence. For a cohort (vs strain-typing for one isolate). |

**Metatranscriptome (RNA)**

| Skill | What it does |
|---|---|
| 🧪 [metatranscriptome-analysis](metatranscriptome-analysis) | Community **RNA-seq** — QC + host removal → **rRNA removal (SortMeRNA)** → functional (HUMAnN) & taxonomic (MetaPhlAn) profiling of the active community → diversity & **differential abundance**. Reuses shotgun + amplicon core. |

**Metabolome**

| Skill | What it does |
|---|---|
| ⚗️ [microbiome-metabolome-analysis](microbiome-metabolome-analysis) | **Metabolomics** from an annotated feature table — filtering/imputation → PQN → log+Pareto → univariate (BH-FDR, volcano) → PCA / **PLS-DA + VIP + permutation** → heatmap; optional pathway ORA. |

**Multi-omics integration**

| Skill | What it does |
|---|---|
| 🔗 [microbiome-multiomics-analysis](microbiome-multiomics-analysis) | **Integrate** paired metagenome + metatranscriptome + metabolome — CLR/log per omic → per-omic **PERMANOVA** → cross-omic **Spearman network (BH-FDR)** → **Procrustes/Mantel** concordance; optional MOFA+. |

</details>

<details>
<summary><b>🧬 Isolate — single organism</b></summary>

**Genome (DNA)**

| Skill | What it does |
|---|---|
| 🔬 [genome-analysis](genome-analysis) | Bacterial **isolate genome** backbone — FASTQ or contigs → QC → assembly (SPAdes/Unicycler/Shovill/SKESA/Flye/Canu/Raven) → **assembly QC** (QUAST, CheckM2) → annotation (Bakta/Prokka) → **species ID** (GTDB-Tk/ANI). Enter at any stage. |
| 🏷️ [strain-typing](strain-typing) | Strain typing of assembled genomes — **MLST** sequence type (mlst), optional **serotyping** (SISTR/ECTyper) and **cgMLST** (chewBBACA). |
| 🛡️ [amr-profiling](amr-profiling) | Screen assembled genomes for **AMR genes**, **virulence factors**, and **plasmid replicons** — AMRFinderPlus + abricate (CARD/ResFinder, VFDB, PlasmidFinder). |

**Transcriptome (RNA)**

| Skill | What it does |
|---|---|
| 📈 [transcriptome-analysis](transcriptome-analysis) | Bulk **RNA-seq** — FASTQ or count matrix → QC → quantify (Salmon/kallisto/STAR via `--aligner`) → **differential expression (pydeseq2)** → enrichment, with PCA / volcano / heatmap. Enter at any stage. |

**Metabolome (metabolites)**

| Skill | What it does |
|---|---|
| ⚛️ [metabolomics-analysis](metabolomics-analysis) | **Metabolomics upstream** — raw LC-MS/GC-MS (mzML/.CDF) → feature detection (asari/XCMS · eRah/MS-DIAL) → alignment → **QC (RSD, QC-RLSC drift)** → **annotation (matchms, MSI levels)** → annotated feature table. Hands off to microbiome-metabolome-analysis. |

</details>

<details>
<summary><b>📊 Visualization</b></summary>

| Skill | What it does |
|---|---|
| 📊 [scientific-data-viz](scientific-data-viz) | Publication-quality journal figures from real data — code-rendered so every value is exact. 20 palettes, legends outside, optional statistics (t / ANOVA / Mann–Whitney / Kruskal / correlation / log-rank / **PERMANOVA**), structured `images/` + `script/` output. |
| 🧫 [scientific-workflow-viz](scientific-workflow-viz) | High-quality, BioRender-style **concept figures** (workflow / mechanism / comparison) **drawn in the [VectorCraft](https://getartcraft.com/apps/vectorcraft) desktop app** (**required**) and delivered as **PDF + SVG + PNG**, with real text labels. |

</details>

<details>
<summary><b>🛠️ Tool building</b></summary>

| Skill | What it does |
|---|---|
| 🛠️ [bioinfo-tool-builder](bioinfo-tool-builder) | Autonomously **build a new bioinformatics tool** from a research goal — deep paper/tool survey → algorithm design → feasibility → **honest benchmark vs the real competitors** (closer to ground truth), conda-isolated, two-lens review, low-friction CLI. Reports only at 4 gates. |

</details>

## 🚀 Quick start

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

Full setup on the [Installation](Installation) page.

## 🔬 Design philosophy

- **Exact, not approximate** — data figures are code-rendered; values are never fabricated.
- **Honest statistics** — the test used is named in full; corrections applied; nothing invented.
- **Reproducible** — every run emits the script and editable vector outputs.
- **Composable** — skills reuse each other (amplicon-analysis renders through scientific-data-viz).

---

Repository: [github.com/chanikyu/SciCo-Skills](https://github.com/chanikyu/SciCo-Skills) ·
README available in English / 한국어 / 日本語 / 中文 / Español · MIT licensed.
