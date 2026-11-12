# 🔬 genome-analysis

[English](genome-analysis) · [한국어](genome-analysis-ko) · [日本語](genome-analysis-ja) · 🌐 **中文** · [Español](genome-analysis-es)

标准的**细菌分离株**基因组主干流程 —— 读段质控 → 组装 → 组装质控 → 注释 → 物种鉴定 —— 从原始 FASTQ 或已组装的 contigs FASTA 出发。设计与 [shotgun-analysis](shotgun-analysis-zh) 相同：可从任意阶段进入、conda 管理工具、用户自备数据库、结构化输出 + 日志。

## 🤖 在 Claude 中使用

**只需向 Claude 描述你的分离株** —— 它会搭建 conda 环境，逐阶段运行（并保存日志），最后指引你查看输出。例如：

> *"组装并注释这个分离株的读段，然后鉴定物种。"*
>
> *"对 contigs.fasta 运行 genome-analysis —— QUAST + CheckM2 + Bakta + GTDB-Tk"*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-workflow.png" width="92%" alt="genome-analysis pipeline: FASTQ → read QC → assembly → assembly QC, annotation and species identification → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ trimmed ─(assembler)→ contigs.fasta
  assembler — Illumina: SPAdes / Unicycler / Shovill / SKESA · long: Flye / Canu / Raven · hybrid: Unicycler(+long)
contigs.fasta ┬─(QUAST + CheckM2)→ assembly QC
              ├─(Bakta | Prokka)→ annotation
              └─(GTDB-Tk | fastANI)→ species identification
→ assembly/ qc/ annotation/ species/ logs/ report.md
```

可从任意阶段进入：**FASTQ → 完整流程；contigs FASTA → 从组装质控起。**

## 输出示例

真实运行 —— 在源自真实参考序列（*M. genitalium*，580 kb）的模拟读段上执行 质控 → SPAdes 组装 → QUAST → prodigal：**A** 组装连续性（2 条 contig，N50 410 kb，**恢复了基因组的 99.7%**），**B** contig 大小，**C** 组装 vs 参考（GC 匹配）。由 [scientific-data-viz](scientific-data-viz-zh) 精确地用代码渲染。（物种鉴定通过 GTDB-Tk 和 CheckM2，需使用大型用户自备数据库 —— 图中未展示。）

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-example.png" width="96%" alt="genome-analysis result: assembly contiguity, contig sizes, assembly vs reference (matching GC)"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/genome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / contigs FASTA / genome (stage auto-detected)
    out_dir="results",
    assembler="spades",           # short-read assembler (long/hybrid also supported)
    long_reads=None,              # path to long reads to enable hybrid assembly
    annotator="bakta",            # or "prokka"
    speciesid="gtdbtk",           # or "fastani"
    threads=8,
)
```

## ⚠️ 运行前须知 —— 注意事项

- **数据库体积庞大且需用户自备：** **GTDB-Tk 约 100 GB**、Bakta 约 30–70 GB、CheckM2（较小）。缺少某个数据库时 → 对应阶段会被跳过并给出提示，绝不伪造。
- **组装质控（QUAST + CheckM2）在注释之前运行**，这样你在相信注释结果之前就能知道组装是否可信。
- **超出范围（属于其他技能）：** MLST / 血清型分型 → [strain-typing](strain-typing-zh)；AMR / 毒力 / 质粒 → [amr-profiling](amr-profiling-zh)。
- **前端各阶段尚未经过端到端验证** —— 使用的是标准工具命令；请结合你的数据自行核对。

## 环境

单个 conda 环境 **`scico-genome`** —— 首次使用时创建（会先询问）。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
