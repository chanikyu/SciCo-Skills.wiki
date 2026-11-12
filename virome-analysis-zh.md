# 👾 virome-analysis

[English](virome-analysis) · [한국어](virome-analysis-ko) · [日本語](virome-analysis-ja) · 🌐 **中文** · [Español](virome-analysis-es)

从宏基因组中恢复并分析**病毒组（virome）**——即细菌分析工具
（MetaPhlAn / Kraken）会忽略的病毒与噬菌体：鉴定病毒 contigs → 质控 → 去冗余为
**vOTUs** → 基于读段比对的丰度 → 多样性 + 差异分析。与其他 SciCo skills 采用相同设计。
下游**复用 [amplicon-analysis](amplicon-analysis-zh) 核心**；图表复用
[scientific-data-viz](scientific-data-viz-zh)；基于 [shotgun-analysis](shotgun-analysis-zh)（组装）。

## 🤖 在 Claude 中使用

> *"对这些 contigs 运行 virome-analysis —— geNomad → CheckV → vOTUs → 比对这些 reads → 按分组做差异分析。"*
>
> *"分析这个 vOTU 丰度表：Jaccard 多样性 + 差异 vOTUs"*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-workflow.png" width="92%" alt="virome-analysis pipeline: contigs → viral identification + QC (geNomad, CheckV, dereplication) → vOTU abundance → community analysis → output"/>
</p>

```
contigs (≥1.5 kb) ─(geNomad: viral identification)→ ─(CheckV: QC + provirus excision, keep Medium+)→
   ─(dereplicate: 95% ANI / 85% AF, MIUViG)→ vOTUs ─(map reads: CoverM, breadth ≥75%)→ vOTU × samples abundance
abundance → CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
          → differential abundance → tables/ images/ script/ logs/ report.md
```

可选 / 外部（不自动运行）：taxonomy 分类 · iPHoP 宿主预测 · BACPHLIP 生活方式 · vConTACT3 · VirSorter2。
可从任意阶段进入：**contigs → 完整流程；vOTU 丰度表 → 多样性 + 差异分析。**

## 示例输出

通过该 skill 在一个合成 vOTU 表（30 个样本，健康 vs 疾病）上运行的真实下游结果 —— **A** CheckV
质量分级 + 去冗余（210 个基因组 → 120 个 vOTUs），**B** 各分组的 vOTU 丰富度，**C** β 多样性
（**Jaccard** PCoA + PERMANOVA，95% 椭圆），**D** 差异 vOTUs。由
[scientific-data-viz](scientific-data-viz-zh) 以代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/virome-example.png" width="96%" alt="virome-analysis result: CheckV quality tiers, vOTU richness, Jaccard PCoA, differential vOTUs"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/virome-analysis")
import pipeline
pipeline.run(
    input_path="contigs.fasta",   # contigs FASTA / vOTU abundance table (stage auto-detected)
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    reads_dir="reads/",           # required at the contigs stage (maps reads for vOTU abundance)
    min_score=0.7,                # geNomad viral-score cutoff
    da_method="clr_test",         # differential abundance test
    metric="braycurtis",          # beta-diversity distance
)
```

## 说明

- **仅当覆盖广度（coverage-breadth）≥ 75% 时，某个 vOTU 才算存在**（而非仅凭一条零散的 read）。
- **宿主预测（iPHoP）置信度较低**，病毒分类也较粗糙 —— 均已明确标注，且不自动运行。
- 病毒 RPKM 是**成分型（compositional）**数据（CLR 可处理；virome 表稀疏 → 需调高 `min_prevalence`）；
  丰富度受**测序深度混杂（depth-confounded）**；报告 **Jaccard** 时应与 Bray–Curtis 并列呈现。数据库体积较大
  （geNomad ~1.4 GB、CheckV ~10 GB、iPHoP ~40 GB 可选）；环境 `scico-virome`。参见 [Installation](Installation-zh)。

---

[← 返回主页](Home-zh)
