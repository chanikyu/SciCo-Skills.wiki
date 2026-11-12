# 🔗 microbiome-multiomics-analysis

[English](microbiome-multiomics-analysis) · [한국어](microbiome-multiomics-analysis-ko) · [日本語](microbiome-multiomics-analysis-ja) · 🌐 **中文** · [Español](microbiome-multiomics-analysis-es)

**整合**两到三种配对组学 —— 宏基因组（分类 / 功能）、宏转录组（表达）、代谢组（代谢物）
—— 在**相同样本**上 —— 汇入同一个分析：哪些层携带了条件信号、哪些特征在层间彼此耦合、
以及各层是否一致。与其他 SciCo 技能设计一致；图表复用 [scientific-data-viz](scientific-data-viz-zh)。
构建于各单组学技能之上（[shotgun-analysis](shotgun-analysis-zh)、
[metatranscriptome-analysis](metatranscriptome-analysis-zh)、
[microbiome-metabolome-analysis](microbiome-metabolome-analysis-zh)）—— 请先运行它们以得到各自的表。

## 🤖 在 Claude 中使用

> *"整合这个宏基因组 + 代谢组表，condition = disease。"*
>
> *"为这些配对组学生成跨组学相关性网络 + MOFA 因子"*

## 流程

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

## 示例输出

通过该技能在合成的**配对三组学**数据（30 个样本，Healthy 对比 Disease）上的真实运行 —— **A**
各组学 PERMANOVA（条件足迹），**B** 跨组学 Spearman ρ 热图（BH-FDR；可见彼此耦合的
分类群–代谢物区块），**C** Procrustes + Mantel 一致性。由
[scientific-data-viz](scientific-data-viz-zh) 以代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-multiomics-example.png" width="96%" alt="microbiome-multiomics-analysis result: PERMANOVA per omic, cross-omic correlation heatmap, Procrustes concordance"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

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

## 说明

- **组成型组学在相关性/PERMANOVA 之前先做 CLR 变换**（原始相对丰度会产生虚假的负相关）；
  代谢组则做 log + 缩放。
- 跨组学检验有界限（按流行度 / top-N 限定），并**按组学对**做 BH-FDR 校正；会报告受检的数量。
  相关 ≠ 因果；配对样本少于约 20 个时仅为探索性分析。
- **DIABLO 仅有 R 版本** —— 提供拼接式 CLR PLS-DA 作为替代方案。环境 `scico-multiomics`。
  参见 [Installation](Installation-zh)。

---

[← 首页](Home-zh)
