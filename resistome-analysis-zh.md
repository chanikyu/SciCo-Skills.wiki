# 💊 resistome-analysis

[English](resistome-analysis) · [한국어](resistome-analysis-ko) · [日本語](resistome-analysis-ja) · 🌐 **中文** · [Español](resistome-analysis-es)

直接从鸟枪法宏基因组的**读长**出发，刻画整个微生物**群落**的**抗性组（resistome）**——
即抗生素抗性基因（ARG）：检测 ARG → 归一化 → 汇总到药物类别 →
**ARG × 样本丰度** → 多样性 + 差异分析。与 [amr-profiling](amr-profiling-zh)
（单一分离株基因组）不同；此处输入是一个**群落**，并从读长定量。与其他 SciCo skills 采用相同设计。
下游**复用 [amplicon-analysis](amplicon-analysis-zh) 核心**；图表复用
[scientific-data-viz](scientific-data-viz-zh)；复用 [shotgun-analysis](shotgun-analysis-zh) 的质控。

## 🤖 在 Claude 中使用

> *"对这些读长运行 resistome-analysis —— DeepARG → 归一化 → 按分组做 ARG 差异分析。"*
>
> *"分析这份 ARG 丰度表：药物类别构成 + 多样性 + 差异分析"*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-workflow.png" width="92%" alt="resistome-analysis pipeline: QC'd reads → ARG detection + hAMRonization → normalization → drug-class summary, diversity and differential abundance → output"/>
</p>

```
QC'd reads (host-removed) ─(ARG detection: RGI bwt/CARD · DeepARG · AMR++/MEGARes)→ ARG hits
   ─(hAMRonization: harmonize outputs)→ ─(normalize: RPKM + per-single-copy-gene / per-16S)→ ARG × samples
ARG table ┬─(aggregate to drug classes / mechanisms via ARO)→ drug-class × samples summary
          └─ CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
             → differential abundance (which ARGs differ by group)
→ tables/ (arg_abundance.csv, drug_class.csv) images/ logs/ report.md
```

可从任意阶段进入：**读长 → 完整流程；hAMRonization 报告 → 归一化 + 下游；ARG 表 → 多样性 + 差异分析。**

## 数据库（用户自备）

**CARD**（RGI，约 200 MB；学术 / 非商业）或 **DeepARG**（已内置模型 —— 无需外部数据库，最简单）
或 **MEGARes**（AMR++，约 30 MB，可再分发）。缺少某个数据库 → 跳过对应引擎并附注说明。

## 示例输出

通过该 skill 在一份合成 ARG 表（30 个样本，对照 vs 抗生素处理）上运行的真实下游结果 ——
**A** 按药物类别的抗性组（β-内酰胺 + 四环素在处理下扩增），**B** 各分组的总 ARG
负载，**C** β 多样性（Bray–Curtis PCoA + PERMANOVA，95% 椭圆），**D** 差异 ARG（CLR
效应，按类别标注）。由 [scientific-data-viz](scientific-data-viz-zh) 以代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-example.png" width="96%" alt="resistome-analysis result: drug-class composition, total ARG load, Bray-Curtis PCoA, differential ARGs"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/resistome-analysis")
import pipeline
pipeline.run(
    input_path="arg_abundance.csv",  # reads dir / hAMRonization reports / ARG abundance table (auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    group_col="group",
    out_dir="results",
    engine="deeparg",                # "deeparg" (models bundled) | "rgi" (needs CARD)
    da_method="clr_test",            # differential abundance test
    metric="braycurtis",             # beta-diversity distance
)
```

## 说明

- **基因型 ≠ 临床表型** —— 检测到某个 ARG 预示的是风险，而非治疗结果。
- **数据库起主导作用** —— 不同数据库 / 流程之间的结果相差 **16–45×**；请注明数据库 + 版本 + 工具 + 阈值。
- 原始计数不可直接比较 —— 需**归一化**（RPKM + 每单拷贝基因 / 每 16S）。**ARG 丰富度受测序深度混杂**
  → alpha 多样性应基于**抽平（rarefied）计数**，而非 RPKM。CLR 差异分析具有尺度不变性，因此按标记归一化会
  影响 Bray–Curtis + 药物类别汇总，但不影响 CLR 检验。环境 `scico-resistome`
  （已内置 DeepARG 模型；RGI 需 CARD 约 200 MB）。参见 [Installation](Installation-zh)。

---

[← 返回主页](Home-zh)
