# 🦠 shotgun-analysis

[English](shotgun-analysis) · [한국어](shotgun-analysis-ko) · [日本語](shotgun-analysis-ja) · 🌐 **中文** · [Español](shotgun-analysis-es)

标准的**鸟枪法宏基因组学**工作流，端到端 —— 从原始 FASTQ 或丰度表出发 —— 采用**与 [amplicon-analysis](amplicon-analysis-zh) 相同的设计**：可从任意阶段进入、conda 管理工具、用户自备数据库。下游的群落分析（多样性 + 差异丰度）**复用 amplicon-analysis 核心**；图表复用 [scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

你无需自己运行任何 Python —— **只需向 Claude 描述你的数据**，它就会运行整条流程（搭建 conda 环境、运行工具、计算多样性 + 差异丰度、保存图表和 `report.md`）。例如：

> *"用 MetaPhlAn 对这个 FASTQ 目录运行 shotgun-analysis，按 `condition` 分组。"*
>
> *"宏基因组组装路线：MEGAHIT → MAG（MetaBAT2 / CONCOCT / SemiBin2 + DAS_Tool）→ CheckM2 + GTDB-Tk"*

Claude 会检测你的输入处于哪个阶段，询问它所需的数据库路径，根据你的数据选择工具选项，逐阶段运行（并保存日志），最后指引你查看输出。

## 流程

```
raw FASTQ ─(fastp QC + host removal[optional, Bowtie2])→ clean reads
clean reads ┬─ READ track (default): MetaPhlAn | Kraken2+Bracken → species × samples abundance
            │                        (+ optional HUMAnN → pathway / gene-family abundance)
            └─ ASSEMBLY track: MEGAHIT|metaSPAdes → map → bin (MetaBAT2 + CONCOCT + SemiBin2
                               → DAS_Tool consensus) → CheckM2 QC → GTDB-Tk taxonomy → CoverM
                               → MAG × samples abundance
abundance table (taxa OR MAGs) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                               → differential abundance → tables/ images/ script/ logs/ report.md
```

用 `track="read"`（默认）或 `track="assembly"` 选择路线；用 `profiler="metaphlan"` / `"kraken2"` 选择分析器。入口：FASTQ → 完整流程；丰度表 → 多样性 + 差异；距离矩阵 → PCoA + PERMANOVA；α 表 → 组间检验。

## 输出示例

以下 4 面板结果来自在合成物种丰度表（20 个样本，健康 vs 疾病）上运行的**已测试下游流程** —— **A** 分类组成（物种），**B** α 多样性（Shannon），**C** β 多样性（Bray–Curtis PCoA + PERMANOVA，95% 分组椭圆），**D** 按物种的差异丰度。由 [scientific-data-viz](scientific-data-viz-zh) 精确地用代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/shotgun-example.png" width="96%" alt="shotgun-analysis result: species composition, alpha, beta PCoA with PERMANOVA and ellipses, differential abundance by species"/>
</p>

## ⚠️ 运行前须知 —— 注意事项

- **数据库体积庞大且需用户自备。** 请自行下载并传入路径 —— 技能绝不会捆绑或静默下载：
  - Kraken2 标准数据库 **约 50–100 GB**、**GTDB-Tk 约 100 GB**（组装路线）、HUMAnN 数据库（很大）、MetaPhlAn（约几 GB）、以及一个宿主 Bowtie2 索引。缺少某个数据库时 → 对应的可选阶段会被**跳过**，而非伪造。
- **组装路线计算量很大** —— 组装（尤其是共组装）可能需要**数十至 100+ GB 内存**；请在工作站/集群上运行，而不是笔记本电脑。
- **conda 环境很大** —— 首次创建 `scico-shotgun` 会拉取大量工具（fastp、bowtie2、metaphlan、kraken2、humann、megahit、metabat2、concoct、semibin、das_tool、checkm2、gtdb-tk、coverm）。

## 直接运行（Python）

```python
import sys; sys.path.insert(0, "skills/shotgun-analysis")
import pipeline
pipeline.run(
    input_path="abundance.tsv",   # FASTQ dir / abundance table / distance matrix / alpha table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    profiler="metaphlan",         # read track: "metaphlan" or "kraken2"
    track="read",                 # or "assembly"
)
```

## 环境

单个 conda 环境 **`scico-shotgun`** —— 首次使用时创建（会先询问）。见[安装](Installation-zh)。

## 诚实性

每个工具、版本、数据库和阈值都会被标明；多重检验会被校正；去宿主以及功能 / 组装阶段为可选项且会被报告；缺少数据库时会跳过该阶段并给出明确提示；显著性绝不凭空捏造。

---

[← 主页](Home-zh)
