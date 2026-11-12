<div align="center">

[English](Home) · [한국어](Home-ko) · [日本語](Home-ja) · [中文](Home-zh) · 🌐 **Español**

<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/logo.png" width="150" alt="SciCo-Skills logo"/>

# SciCo-Skills

### Una colección de **habilidades de Claude Code** para investigación científica y publicación.

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Skills-8A2BE2?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/version-1.6.0-1f77b4?style=for-the-badge" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-2ca02c?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <a href="https://github.com/chanikyu/SciCo-Skills"><img src="https://img.shields.io/badge/repo-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

Describe tus datos en lenguaje natural y Claude ejecuta la habilidad adecuada —
resultados científicos **renderizados por código, exactos y honestos** (diversidad, estadísticas, figuras).

</div>

---

## 📦 Habilidades

<details>
<summary><b>Microbioma — comunidad</b></summary>

**Metagenoma (ADN)**

| Habilidad | Qué hace |
|---|---|
| 🧬 [amplicon-analysis](amplicon-analysis-es) | Pipeline de microbioma 16S/ITS — FASTQ (DADA2) o tabla de características → preprocesamiento → diversidad **alfa** y **beta** (distancia, PCoA, PERMANOVA) → **abundancia diferencial** — con figuras de revista. Entra en cualquier etapa; impulsado por scikit-bio; reutiliza `scientific-data-viz`. |
| 🦠 [shotgun-analysis](shotgun-analysis-es) | Metagenómica shotgun — QC + eliminación del hospedador → perfilado **basado en lecturas** (MetaPhlAn / Kraken2+Bracken, HUMAnN) **o** MAGs **basados en ensamblaje** (MEGAHIT → MetaBAT2 + CONCOCT + SemiBin2 → DAS_Tool, CheckM2, GTDB-Tk) → diversidad y **abundancia diferencial**. Reutiliza el núcleo de amplicon-analysis. |
| 👾 [virome-analysis](virome-analysis-es) | Viroma / fagos a partir de un metagenoma — identificación viral con geNomad → QC con CheckV → vOTUs (95% ANI/85% AF) → abundancia con CoverM (amplitud de cobertura ≥75%) → diversidad y abundancia diferencial. Reutiliza el núcleo de amplicon; se apoya en el ensamblaje de shotgun. |
| 💊 [resistome-analysis](resistome-analysis-es) | Resistoma / AMR de comunidad a partir de las lecturas de un metagenoma — detección de ARG (RGI/CARD, DeepARG, AMR++) → hAMRonization → normalización (RPKM + por célula) → agregación por clase de fármaco → ARG × muestras → diversidad y diferencial. Reutiliza el núcleo de amplicon (frente a amr-profiling para un único aislado). |
| 🧭 [strain-tracking](strain-tracking-es) | Seguimiento de cepas a lo largo de una cohorte de metagenomas — compartición / transmisión / persistencia de una misma cepa: perfilado (StrainPhlAn 4, inStrain popANI) → matrices de distancia de cepas por especie → red de compartición + persistencia longitudinal. Para una cohorte (frente a strain-typing para un único aislado). |

**Metatranscriptoma (ARN)**

| Habilidad | Qué hace |
|---|---|
| 🧪 [metatranscriptome-analysis](metatranscriptome-analysis-es) | **RNA-seq** de comunidad — QC + eliminación del hospedador → **eliminación de rRNA (SortMeRNA)** → perfilado funcional (HUMAnN) y taxonómico (MetaPhlAn) de la comunidad activa → diversidad y **abundancia diferencial**. Reutiliza el núcleo de shotgun + amplicon. |

**Metaboloma**

| Habilidad | Qué hace |
|---|---|
| ⚗️ [microbiome-metabolome-analysis](microbiome-metabolome-analysis-es) | Metabolómica a partir de una tabla de features anotada — filtrado/imputación → PQN → log+Pareto → univariante (BH-FDR, volcano) → PCA / PLS-DA + VIP + permutación → heatmap; ORA opcional. |

**Integración multiómica**

| Habilidad | Qué hace |
|---|---|
| 🔗 [microbiome-multiomics-analysis](microbiome-multiomics-analysis-es) | Integra metagenoma + metatranscriptoma + metaboloma emparejados — CLR/log por ómica → PERMANOVA → red de Spearman inter-ómica (BH-FDR) → concordancia por Procrustes/Mantel; MOFA+ opcional. |

</details>

<details>
<summary><b>Aislado — organismo único</b></summary>

**Genoma (ADN)**

| Habilidad | Qué hace |
|---|---|
| 🔬 [genome-analysis](genome-analysis-es) | Columna vertebral para **genoma de aislado** bacteriano — FASTQ o contigs → QC → ensamblaje (SPAdes/Unicycler/Shovill/SKESA/Flye/Canu/Raven) → **QC del ensamblaje** (QUAST, CheckM2) → anotación (Bakta/Prokka) → **identificación de especie** (GTDB-Tk/ANI). Entra en cualquier etapa. |
| 🏷️ [strain-typing](strain-typing-es) | Tipificación de cepas de genomas ensamblados — tipo de secuencia **MLST** (mlst), **serotipado** opcional (SISTR/ECTyper) y **cgMLST** (chewBBACA). |
| 🛡️ [amr-profiling](amr-profiling-es) | Rastrea genomas ensamblados en busca de **genes de AMR**, **factores de virulencia** y **replicones de plásmidos** — AMRFinderPlus + abricate (CARD/ResFinder, VFDB, PlasmidFinder). |

**Transcriptoma (ARN)**

| Habilidad | Qué hace |
|---|---|
| 📈 [transcriptome-analysis](transcriptome-analysis-es) | **RNA-seq** en masa (bulk) — FASTQ o matriz de conteos → QC → cuantificación (Salmon/kallisto/STAR mediante `--aligner`) → **expresión diferencial (pydeseq2)** → enriquecimiento, con PCA / volcano / heatmap. Entra en cualquier etapa. |

**Metaboloma (metabolitos)**

| Habilidad | Qué hace |
|---|---|
| ⚛️ [metabolomics-analysis](metabolomics-analysis-es) | Metabolómica upstream — LC-MS/GC-MS crudo → detección de features (asari/XCMS · eRah/MS-DIAL) → alineamiento → QC (RSD, deriva QC-RLSC) → anotación (matchms, niveles MSI) → tabla de features anotada. Pasa el testigo a microbiome-metabolome-analysis. |

</details>

<details>
<summary><b>Visualización</b></summary>

| Habilidad | Qué hace |
|---|---|
| 📊 [scientific-data-viz](scientific-data-viz-es) | Figuras de revista con calidad de publicación a partir de datos reales — renderizadas por código para que cada valor sea exacto. 20 paletas, leyendas fuera del gráfico, estadísticas opcionales (t / ANOVA / Mann–Whitney / Kruskal / correlación / log-rank / **PERMANOVA**), salida estructurada `images/` + `script/`. |
| 🧫 [scientific-workflow-viz](scientific-workflow-viz-es) | **Figuras conceptuales** de alta calidad estilo BioRender (flujo de trabajo / mecanismo / comparación), **dibujadas en la aplicación de escritorio [VectorCraft](https://getartcraft.com/apps/vectorcraft)** (**obligatoria**) y entregadas en **PDF + SVG + PNG**, con etiquetas de texto reales. |

</details>

<details>
<summary><b>Construcción de herramientas</b></summary>

| Habilidad | Qué hace |
|---|---|
| 🛠️ [bioinfo-tool-builder](bioinfo-tool-builder-es) | **Construye de forma autónoma una nueva herramienta bioinformática** a partir de un objetivo de investigación — estudio profundo de artículos/herramientas → diseño de algoritmo → viabilidad → **benchmark honesto frente a los competidores reales** (más cercano a la verdad fundamental), aislado con conda, revisión de doble enfoque, CLI de baja fricción. Solo informa en 4 puertas. |

</details>

## 🚀 Inicio rápido

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

Configuración completa en la página de [Instalación](Installation-es).

## 🔬 Filosofía de diseño

- **Exacto, no aproximado** — las figuras de datos se renderizan por código; los valores nunca se fabrican.
- **Estadísticas honestas** — la prueba utilizada se nombra por completo; se aplican correcciones; nada se inventa.
- **Reproducible** — cada ejecución emite el script y salidas vectoriales editables.
- **Componible** — las habilidades se reutilizan entre sí (amplicon-analysis renderiza a través de scientific-data-viz).

---

Repositorio: [github.com/chanikyu/SciCo-Skills](https://github.com/chanikyu/SciCo-Skills) ·
README disponible en English / 한국어 / 日本語 / 中文 / Español · Licencia MIT.
