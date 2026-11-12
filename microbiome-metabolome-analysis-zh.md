# ⚗️ microbiome-metabolome-analysis

[English](microbiome-metabolome-analysis) · [한국어](microbiome-metabolome-analysis-ko) · [日本語](microbiome-metabolome-analysis-ja) · 🌐 **中文** · [Español](microbiome-metabolome-analysis-es)

标准的**非靶向代谢组学统计工作流** —— 从**已注释的特征表**出发
（即 MetaboAnalyst 的 "Statistical Analysis" 范畴；假定原始峰提取已完成）—— 过滤 →
归一化 → 变换 + 缩放 → 单变量 → 多变量 → 热图 → 可选富集分析。与其他 SciCo 技能设计
一致：可从任意阶段进入，由 conda 管理的**纯 Python** 统计。图表复用
[scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

> *"对这个代谢物表运行 microbiome-metabolome-analysis，group = condition。"*
>
> *"代谢组学统计：PQN → log+Pareto → PLS-DA + VIP，并做置换检验"*

## 流程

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

可从任意阶段进入：**特征表 → 完整流程；统计/结果表 → 仅出图。**

## 示例输出

通过该技能在合成数据（40 个样本 × 200 个代谢物，Control 对比 Disease）上的真实运行 —— **A**
代谢组 PCA，**B** 单变量火山图（BH-FDR），**C** 带诚实置换 *P* 值的 PLS-DA 得分，**D**
按 VIP（>1）排序的重要特征。由 [scientific-data-viz](scientific-data-viz-zh) 以代码渲染；
输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/microbiome-metabolome-example.png" width="96%" alt="microbiome-metabolome-analysis result: PCA, volcano, PLS-DA, VIP"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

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

## 说明

- 顺序固定：**过滤 → PQN → log + Pareto → 统计**，全部对分组无感知（无信息泄漏）。
- **PLS-DA 容易过拟合** —— 始终报告交叉验证准确率与置换检验。
- 富集分析（ORA）是一个**独立的辅助工具**（需要 KEGG/HMDB ID），不会自动运行；其结果会继承
  注释置信度（MSI 等级）带来的不确定性。纯 Python；环境 `scico-metabolome`。参见 [Installation](Installation-zh)。

---

[← 首页](Home-zh)
