# 🧬 amplicon-analysis

[English](amplicon-analysis) · [한국어](amplicon-analysis-ko) · [日本語](amplicon-analysis-ja) · 🌐 **中文** · [Español](amplicon-analysis-es)

标准的 **16S/ITS 微生物组**工作流，端到端，从特征表（计数或相对丰度）+ 样本元数据出发。多样性 / PCoA / PERMANOVA 使用 **scikit-bio**；图表和完整命名的统计复用 [scientific-data-viz](scientific-data-viz-zh)。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon_workflow.png" width="92%" alt="amplicon-analysis pipeline: input → preprocess → alpha / beta / differential abundance → output"/>
</p>

## 🤖 在 Claude 中使用

你无需自己运行任何 Python —— **只需向 Claude 描述你的数据**，它就会运行整条流程（加载表格、计算多样性 + 差异丰度、保存图表和 `report.md`）。例如，你可以直接说：

> *"分析这份特征表 + 元数据的 α 与 β 多样性以及差异丰度，按 `group` 分组。"*
>
> *"对 counts.csv + metadata.csv 运行 amplicon-analysis —— 抽平到相同深度、Bray-Curtis PCoA + PERMANOVA、clr_test"*

Claude 会确认各项选项（度量指标、抽平、DA 方法），运行流程，并指引你查看它生成的 `tables/`、`images/` 和 `report.md`。

## 流程

1. **预处理** —— 自动识别计数还是相对丰度；按 `sample_id` 合并（报告不匹配项，绝不静默丢弃）；过滤低流行度特征；可选带种子的抽平；CLR。
2. **α 多样性** —— observed / Shannon / Simpson / Pielou / Chao1，附带完整命名的组间检验（参数还是非参数由 Shapiro–Wilk 正态性检验决定）。
3. **β 多样性** —— Bray–Curtis / Jaccard → PCoA（坐标轴标注方差百分比）→ **PERMANOVA**。
4. **差异丰度** —— 经 Benjamini–Hochberg（FDR）校正：
   - `clr_test`（默认）—— CLR + Mann–Whitney / Kruskal（组成数据感知）
   - `kruskal_lfc` —— Kruskal–Wallis + log2 倍数变化
   - `pydeseq2`（可选）—— DESeq2 风格的负二项模型，**仅限计数**
5. **输出** —— `tables/*.csv`、`images/*.png,*.pdf`（α 箱线图、β PCoA、DA 火山图 + 条形图）、`script/run_amplicon_analysis.py`，以及一份通俗易懂的 `report.md`。

## 输出示例

以下 4 面板结果来自在**合成 16S 数据**（10 个样本，健康 vs 疾病）上运行的**完整 FASTQ → DADA2 → 分类 → 多样性 → 差异**流程 —— **A** 分类组成（属水平），**B** α 多样性（Shannon），**C** β 多样性（Bray–Curtis PCoA + PERMANOVA），**D** 按属的差异丰度。每个数值都是真实计算得出的（DADA2 去噪 + assignTaxonomy、scikit-bio PCoA/PERMANOVA、CLR + BH-FDR），并由 [scientific-data-viz](scientific-data-viz-zh) 精确地用代码渲染 —— 输入是**模拟的演示数据，而非真实实验**。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon-example.png" width="96%" alt="amplicon-analysis result: alpha diversity, beta PCoA with PERMANOVA, differential-abundance volcano"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/amplicon-analysis")
import analyze
analyze.run(
    feature_table="feature_table.csv",   # samples × taxa (counts or relative); index=sample_id
    metadata="metadata.csv",             # sample_id + group column
    group_col="group",
    out_dir="results",
    da_method="clr_test",                # or "kruskal_lfc", "pydeseq2"
    metric="braycurtis",                 # or "jaccard"
    do_rarefy=False,                     # True (counts only) to rarefy; reported
)
```

## 环境

**scikit-bio 需要 Python ≤ 3.12。** 见[安装](Installation-zh)。

## 诚实性

方法和阈值始终会被标明；多重检验会被校正；抽平为可选项且会被报告（同时提供组成数据的替代方案）；Faith PD / UniFrac 仅在提供进化树时才使用；显著性绝不凭空捏造。

---

[← 主页](Home-zh)
