# 🧪 metatranscriptome-analysis

[English](metatranscriptome-analysis) · [한국어](metatranscriptome-analysis-ko) · [日本語](metatranscriptome-analysis-ja) · 🌐 **中文** · [Español](metatranscriptome-analysis-es)

标准的**群落 RNA-seq（宏转录组）**流程 —— 质控 → 去宿主 → **去除 rRNA** → 对**活跃**群落进行功能 + 分类分析 → 差异丰度 + 多样性 —— 从原始 FASTQ 或丰度表出发。设计与 [shotgun-analysis](shotgun-analysis-zh) 相同（并复用它）；区别在于**去除 rRNA（SortMeRNA）**以及分析对象是 RNA。下游复用 [amplicon-analysis](amplicon-analysis-zh) 核心；图表复用 [scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

> *"对这个 HUMAnN pathabundance 表运行 metatranscriptome-analysis，condition = disease。"*
>
> *"从 FASTQ 开始的群落 RNA：SortMeRNA 去除 rRNA → HUMAnN → 差异通路"*

## 流程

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

可从任意阶段进入：**FASTQ → 完整；功能/分类丰度表 → 多样性 + 差异。**

## 输出示例

以下示例来自在合成通路丰度表（20 个样本，健康 vs 疾病）上运行的**已测试下游流程** —— **A** 表达通路组成，**B** α 多样性，**C** β 多样性（Bray–Curtis PCoA + PERMANOVA，95% 椭圆），**D** 按通路的差异表达。由 [scientific-data-viz](scientific-data-viz-zh) 精确地用代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metatranscriptome-example.png" width="96%" alt="metatranscriptome-analysis result: pathway composition, alpha, beta PCoA, differential by pathway"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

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

## 注意事项

- **去除 rRNA（SortMeRNA）对宏转录组至关重要**；被去除的百分比会被报告。
- 这里的丰度是功能/分类的**表达量**，而不仅仅是存在与否。
- 数据库（宿主 / rRNA / HUMAnN / MetaPhlAn）由用户自备；环境 `scico-metatx` 在首次使用时创建。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
