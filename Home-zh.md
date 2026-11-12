<div align="center">

[English](Home) · [한국어](Home-ko) · [日本語](Home-ja) · 🌐 **中文** · [Español](Home-es)

<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/logo.png" width="150" alt="SciCo-Skills logo"/>

# SciCo-Skills

### 用于科学研究与论文发表的 **Claude Code 技能** 集合。

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Skills-8A2BE2?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/version-1.6.0-1f77b4?style=for-the-badge" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-2ca02c?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <a href="https://github.com/chanikyu/SciCo-Skills"><img src="https://img.shields.io/badge/repo-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

用自然语言描述你的数据，Claude 就会运行对应的技能 ——
生成**由代码渲染、精确、诚实**的科学结果（多样性、统计、图表）。

</div>

---

## 📦 技能

<details>
<summary><b>微生物组 —— 群落</b></summary>

**宏基因组（DNA）**

| 技能 | 功能 |
|---|---|
| 🧬 [amplicon-analysis](amplicon-analysis-zh) | 16S/ITS 微生物组流程 —— 从 FASTQ（DADA2）或特征表出发 → 预处理 → **α** 与 **β** 多样性（距离、PCoA、PERMANOVA）→ **差异丰度** —— 附带期刊级图表。可从任意阶段进入；基于 scikit-bio；复用 `scientific-data-viz`。 |
| 🦠 [shotgun-analysis](shotgun-analysis-zh) | 鸟枪法宏基因组学 —— 质控 + 去宿主 → **基于读段**的分析（MetaPhlAn / Kraken2+Bracken，HUMAnN）**或****基于组装**的 MAG（MEGAHIT → MetaBAT2 + CONCOCT + SemiBin2 → DAS_Tool、CheckM2、GTDB-Tk）→ 多样性与**差异丰度**。复用 amplicon-analysis 核心。 |
| 👾 [virome-analysis](virome-analysis-zh) | 从宏基因组中恢复病毒组 / 噬菌体 —— geNomad **病毒鉴定** → CheckV 质控 → **vOTUs**（95% ANI/85% AF）→ CoverM 丰度（广度 ≥75%）→ 多样性与**差异丰度**。复用 amplicon 核心；基于 shotgun 组装。 |
| 💊 [resistome-analysis](resistome-analysis-zh) | 从宏基因组读长中分析抗性组 / 群落 AMR —— **ARG 检测**（RGI/CARD、DeepARG、AMR++）→ hAMRonization → **归一化**（RPKM + 每细胞）→ 按**药物类别**汇总 → ARG × 样本 → 多样性与**差异分析**。复用 amplicon 核心（与针对单一分离株的 amr-profiling 相对）。 |
| 🧭 [strain-tracking](strain-tracking-zh) | 在宏基因组队列中追踪菌株 —— 同株**共享 / 传播 / 持留**：分型（StrainPhlAn 4、inStrain popANI）→ 各物种菌株距离矩阵 → 共享网络 + 纵向持留。面向队列（与针对单一分离株的 strain-typing 相对）。 |

**宏转录组（RNA）**

| 技能 | 功能 |
|---|---|
| 🧪 [metatranscriptome-analysis](metatranscriptome-analysis-zh) | 群落 **RNA-seq** —— 质控 + 去宿主 → **去除 rRNA（SortMeRNA）** → 对活跃群落进行功能（HUMAnN）与分类（MetaPhlAn）分析 → 多样性与**差异丰度**。复用 shotgun + amplicon 核心。 |

**代谢组**

| 技能 | 功能 |
|---|---|
| ⚗️ [microbiome-metabolome-analysis](microbiome-metabolome-analysis-zh) | 从已注释特征表出发的代谢组学 —— 过滤 / 插补 → PQN → log+Pareto → **单变量**（BH-FDR、火山图）→ PCA / PLS-DA + VIP + 置换检验 → 热图；可选 ORA。 |

**多组学整合**

| 技能 | 功能 |
|---|---|
| 🔗 [microbiome-multiomics-analysis](microbiome-multiomics-analysis-zh) | 整合配对的宏基因组 + 宏转录组 + 代谢组 —— 各组学 CLR/log → **PERMANOVA** → 跨组学 Spearman 网络（BH-FDR）→ Procrustes/Mantel 一致性；可选 MOFA+。 |

</details>

<details>
<summary><b>分离株 —— 单一生物</b></summary>

**基因组（DNA）**

| 技能 | 功能 |
|---|---|
| 🔬 [genome-analysis](genome-analysis-zh) | 细菌**分离株基因组**主干流程 —— 从 FASTQ 或 contigs 出发 → 质控 → 组装（SPAdes/Unicycler/Shovill/SKESA/Flye/Canu/Raven）→ **组装质控**（QUAST、CheckM2）→ 注释（Bakta/Prokka）→ **物种鉴定**（GTDB-Tk/ANI）。可从任意阶段进入。 |
| 🏷️ [strain-typing](strain-typing-zh) | 对已组装基因组进行菌株分型 —— **MLST** 序列型（mlst），可选**血清型分型**（SISTR/ECTyper）与 **cgMLST**（chewBBACA）。 |
| 🛡️ [amr-profiling](amr-profiling-zh) | 在已组装基因组中筛查 **AMR 基因**、**毒力因子**和**质粒复制子** —— AMRFinderPlus + abricate（CARD/ResFinder、VFDB、PlasmidFinder）。 |

**转录组（RNA）**

| 技能 | 功能 |
|---|---|
| 📈 [transcriptome-analysis](transcriptome-analysis-zh) | Bulk **RNA-seq** —— 从 FASTQ 或计数矩阵出发 → 质控 → 定量（通过 `--aligner` 选择 Salmon/kallisto/STAR）→ **差异表达（pydeseq2）** → 富集分析，附带 PCA / 火山图 / 热图。可从任意阶段进入。 |

**代谢组（代谢物）**

| 技能 | 功能 |
|---|---|
| ⚛️ [metabolomics-analysis](metabolomics-analysis-zh) | 代谢组学上游 —— 从原始 LC-MS/GC-MS → 特征检测（asari/XCMS · eRah/MS-DIAL）→ 对齐 → 质控（RSD、QC-RLSC 漂移）→ 注释（matchms、MSI 级别）→ 已注释特征表。衔接至 microbiome-metabolome-analysis。 |

</details>

<details>
<summary><b>可视化</b></summary>

| 技能 | 功能 |
|---|---|
| 📊 [scientific-data-viz](scientific-data-viz-zh) | 从真实数据生成出版级期刊图表 —— 由代码渲染，每个数值都精确无误。20 种配色方案、图例置于图外、可选统计检验（t / ANOVA / Mann–Whitney / Kruskal / 相关性 / log-rank / **PERMANOVA**）、结构化的 `images/` + `script/` 输出。 |
| 🧫 [scientific-workflow-viz](scientific-workflow-viz-zh) | 高质量的 BioRender 风格**概念图**（工作流 / 机制 / 对比），在 [VectorCraft](https://getartcraft.com/apps/vectorcraft) 桌面应用（**必须安装**）中**直接绘制**，并以 **PDF + SVG + PNG** 三个文件交付，文字标签准确。 |

</details>

<details>
<summary><b>工具构建</b></summary>

| 技能 | 功能 |
|---|---|
| 🛠️ [bioinfo-tool-builder](bioinfo-tool-builder-zh) | 从研究目标出发，自主**构建全新的生物信息学工具** —— 深度调研论文/工具 → 算法设计 → 可行性验证 → **与真实竞品的诚实基准测试**（更接近真值），conda 隔离、双视角审查、低摩擦 CLI。仅在 4 个关卡处汇报。 |

</details>

## 🚀 快速开始

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

完整安装说明见[安装](Installation-zh)页面。

## 🔬 设计理念

- **精确而非近似** —— 数据图表由代码渲染，数值绝不由图像模型伪造。
- **诚实的统计** —— 完整标注所用检验方法；应用多重校正；不凭空捏造。
- **可复现** —— 每次运行都输出脚本和可编辑的矢量结果。
- **可组合** —— 技能之间相互复用（amplicon-analysis 通过 scientific-data-viz 渲染）。

---

仓库：[github.com/chanikyu/SciCo-Skills](https://github.com/chanikyu/SciCo-Skills) ·
README 提供 English / 한국어 / 日本語 / 中文 / Español 版本 · 采用 MIT 许可证。
