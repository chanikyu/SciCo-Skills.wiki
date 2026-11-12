# ⚛️ metabolomics-analysis

[English](metabolomics-analysis) · [한국어](metabolomics-analysis-ko) · [日本語](metabolomics-analysis-ja) · 🌐 **中文** · [Español](metabolomics-analysis-es)

**上游**非靶向代谢组学流程 —— 从原始 LC-MS / GC-MS 谱图 → **已注释特征表** —— 这正是
[microbiome-metabolome-analysis](microbiome-metabolome-analysis-zh)（下游统计）默认已经完成的那一半。
检测 → 对齐 → 质控 → **注释**，同时支持 **LC-MS 与 GC-MS**。与其他 SciCo 技能设计一致；
图表复用 [scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

> *"Run metabolomics-analysis on this mzML dir, LC-MS, then annotate with this MoNA library."*
>
> *"QC this feature table (pooled QC + blanks) and drift-correct it → hand to stats"*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-workflow.png" width="92%" alt="metabolomics-analysis pipeline: raw LC-MS / GC-MS → feature detection → feature QC → annotation → output"/>
</p>

```
raw (mzML/.CDF) ┬─ LC-MS ── feature detection (asari [Python] / XCMS) → RT alignment → gap-fill → isotope/adduct
                └─ GC-MS ── deconvolution (eRah / MS-DIAL) → retention index (RIAssigner) → EI matching
feature table ─(QC: pooled-QC RSD filter + blank filter + QC-RLSC drift correction)→ clean table
clean table + per-feature spectra ─(annotate: matchms spectral match, precursor-gated → MSI level)→ annotations
→ tables/ (feature_table_clean.csv, annotations.csv) images/ (QC RSD, annotation MSI) logs/ report.md
```

可从任意阶段进入：**mzML → 全流程；特征表 → 质控 + 注释；已注释特征表 → 统计。**

## 示例输出

通过该技能在合成 LC-MS 数据上的真实运行（30 个样本，含混合 QC + 空白，200 个特征）——
**A** 混合 QC RSD 过滤（重现性），**B** QC-RLSC 漂移校正（按进样顺序展示原始 vs 校正后），
**C** 注释置信度（MSI 级别 —— 多数特征为推定/未知，这是诚实的现实）。由
[scientific-data-viz](scientific-data-viz-zh) 以代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-example.png" width="96%" alt="metabolomics-analysis result: QC RSD, QC-RLSC drift correction, annotation MSI levels"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/metabolomics-analysis")
import pipeline
pipeline.run(
    input_path="feature_table.csv",  # raw dir (feature detection) or feature table (stage auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    out_dir="results",
    platform="lc",                   # "lc" (LC-MS) or "gc" (GC-MS)
    engine="asari",                  # LC feature-detection engine
    mode="pos",                      # ionization mode: "pos" or "neg"
    max_rsd=0.30,                    # drop features with QC RSD above this
)
```

## 说明

- **质控顺序**：空白过滤 → QC-RLSC 漂移校正 → RSD 过滤（先漂移校正，后 RSD）。
- **注释**需要每个特征的 MS2/EI 谱图 + 一个谱库；**level 2 需要前体精确质量
  一致** —— 仅凭谱图匹配的为 level 3；多数非靶向特征属于 level 2–3（推定）。
- **GC-MS 反卷积封装 eRah / MS-DIAL**（无纯 Python 方案）；当提供
  烷烃/FAME 参考时，通过 RIAssigner 计算 RI。环境 `scico-metabolomics`。参见 [Installation](Installation-zh)。

---

[← Home](Home-zh)
