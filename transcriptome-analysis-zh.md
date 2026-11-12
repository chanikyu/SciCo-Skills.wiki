# 📈 transcriptome-analysis

[English](transcriptome-analysis) · [한국어](transcriptome-analysis-ko) · [日本語](transcriptome-analysis-ja) · 🌐 **中文** · [Español](transcriptome-analysis-es)

标准的 **bulk RNA-seq** 流程 —— 质控 → 定量 → **差异表达** → 富集分析 —— 从原始 FASTQ 或基因计数矩阵出发。设计与其他 SciCo 技能相同：可从任意阶段进入、conda 管理工具、用户自备参考。差异表达使用 **pydeseq2**（DESeq2 模型，纯 Python）；图表复用 [scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

> *"对这个计数矩阵运行 transcriptome-analysis，condition = treatment。"*
>
> *"从 FASTQ 开始的 RNA-seq：salmon quant → pydeseq2 差异表达 → 火山图 + PCA"*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-workflow.png" width="92%" alt="transcriptome-analysis pipeline: FASTQ → QC + quantification → gene count matrix → differential expression + enrichment → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ ─(quantify, --aligner salmon | kallisto | star)→ gene × samples counts
counts + metadata ─(pydeseq2: size factors → dispersion → Wald → BH-FDR)→ DE genes ─(enrichment)→
→ tables/ images/ (PCA, volcano, heatmap) script/ logs/ report.md
```

可从任意阶段进入：**FASTQ → 完整；基因计数矩阵 → 从差异表达起；差异表达表 → 图表。**

## 输出示例

在合成计数数据（2000 个基因 × 12 个样本，对照 vs 处理）上的真实 **pydeseq2** 运行 —— **A** 样本 PCA（95% 椭圆），**B** 火山图（差异表达基因），**C** 热图（差异表达最显著的基因）。由 [scientific-data-viz](scientific-data-viz-zh) 精确地用代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/transcriptome-example.png" width="96%" alt="transcriptome-analysis result: PCA, volcano, heatmap"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/transcriptome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / count matrix (stage auto-detected)
    metadata="metadata.csv",      # sample_id + condition column
    condition="condition",
    out_dir="results",
    aligner="salmon",             # quantifier (e.g. salmon)
    ref_level=None,               # baseline/control level of the condition
    min_count=10,                 # low-count gene filter
    padj_thr=0.05, lfc_thr=1.0,
    threads=4,
)
```

## 注意事项

- pydeseq2 需要原始**计数**（而非 TPM/FPKM）；低计数基因会被过滤并报告。
- 参考索引 / GTF / 基因集由用户自备；环境 `scico-transcriptome` 在首次使用时创建。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
