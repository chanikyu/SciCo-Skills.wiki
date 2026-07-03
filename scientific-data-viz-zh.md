# 📊 scientific-data-viz

[English](scientific-data-viz) · [한국어](scientific-data-viz-ko) · [日本語](scientific-data-viz-ja) · 🌐 **中文** · [Español](scientific-data-viz-es)

将**真实数据**转化为**出版级期刊图表**（Nature / Cell / eLife 风格）。它不是 AI 图像生成器 —— 而是编写 `matplotlib` 代码来渲染你的**精确**数值，然后导出可编辑的矢量 PDF 以及一份可复现的脚本。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/plot_catalogue.png" width="82%" alt="Plot catalogue"/>
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/palettes.png" width="66%" alt="Palettes"/>
</p>

## 🤖 在 Claude 中使用

**描述你的数据和想要的图表** —— Claude 会挑选合适的图型，询问用哪种配色方案，渲染它，并保存 PNG + 可编辑的 PDF。例如，你可以直接说：

> *"用这些分组做一张出版级箱线图，附 Mann-Whitney 检验。"*
>
> *"用这份 CSV 画一张 PCoA / 森林图 / 热图，期刊风格"*

`journal_style` / `stats` 模块就是 Claude 在底层所使用的。

## 特性

| | |
|---|---|
| 🎯 自动选择正确图型 | 基于意图的向导将数据形态 → 映射到最清晰的图表 |
| 🧑‍🔬 期刊惯用风格 | 白色背景、极简修饰、加粗的面板字母、实心点、可编辑的 PDF |
| 🎨 20 种配色方案 | 色盲友好 · 期刊风格（NPG/AAAS/NEJM/Lancet/JAMA/JCO/D3）· 多类别（tab20/igv/kelly） |
| 📐 图例置于图外 | 绝不遮挡数据 |
| 📈 可选统计检验 | Welch's t / Mann–Whitney / 配对 t / Wilcoxon / ANOVA / Kruskal / 相关性 / log-rank / PERMANOVA —— 完整检验名称、Holm 事后检验 |
| 📁 结构化输出 | `images/*.png,*.pdf` + `script/*.py` |

## 支持的图型

比较（条形图+散点、点图、分组条形图）· 分布（箱线图、小提琴图、云雨图、条带/蜂群图、直方图、KDE、ECDF）· 关系（散点+拟合+CI、气泡图、hexbin）· 趋势（折线+带、多折线、面积图）· 组成（堆叠图、100% 堆叠图、树状图、饼图）· 排名（有序条形图、棒棒糖图）· 配对（斜率图、差值图）· 效应量（森林图）· 矩阵（热图、聚类图、马赛克图）· 生存（Kaplan–Meier、累积发生率）· 一致性（Bland–Altman）· 多元（PCA、UMAP、PCoA）· 流向（Sankey、弦图）。

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/scientific-data-viz")
import journal_style as J
J.set_style(palette="tab20")           # 20 palettes; default tab20
fig, axes = J.figure_grid(1, 3, width="2col", panel_h=2.6)
# ...plot exact data; J.legend_outside(ax); J.sig_bracket(...)...
J.save(fig, f"{images_dir}/figure1")   # -> .png (300 dpi) + editable .pdf
```

统计功能位于 `stats.py`（`compare`、`posthoc`、`permanova`、`report`）。依赖：matplotlib、numpy、scipy、pandas、squarify。

---

[← 主页](Home-zh)
