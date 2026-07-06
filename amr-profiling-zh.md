# 🛡️ amr-profiling

[English](amr-profiling) · [한국어](amr-profiling-ko) · [日本語](amr-profiling-ja) · 🌐 **中文** · [Español](amr-profiling-es)

在一个或多个**已组装的细菌基因组**中筛查 **AMR 基因、毒力因子和质粒复制子** —— 通过 **AMRFinderPlus** 和 **abricate**。输入是一个 contigs FASTA 或一个装有它们的文件夹（批处理）。设计与其他 SciCo 技能相同：conda 管理工具、结构化输出 + 日志、诚实的判定。

> 输入是**组装结果** —— 只有读段？请先用 [genome-analysis](genome-analysis-zh) 组装，再筛查。

## 🤖 在 Claude 中使用

> *"在这些组装结果中筛查 AMR、毒力和质粒。"*
>
> *"对这个基因组运行 amr-profiling —— AMRFinderPlus 加 --organism Escherichia"*

## 它会运行什么

| 目标 | 工具 | 数据库 |
|---|---|---|
| **AMR**（主要） | AMRFinderPlus | NCBI AMR（`amrfinder -u` / `--amrfinder-db`） |
| **AMR**（次要） | abricate | CARD / ResFinder（已内置） |
| **毒力** | abricate | VFDB（已内置） |
| **质粒复制子** | abricate | PlasmidFinder（已内置） |

批处理会得到一份跨基因组、按数据库的 abricate **存在/缺失汇总表**。

## 输出示例

对 12 株分离株的示例界面（模拟演示数据）—— **A** 抗性组：AMR 基因的存在/缺失，按抗生素类别分组并着色；**B** 毒力因子与质粒复制子。深浅 = 命中的一致性（% identity）。由 [scientific-data-viz](scientific-data-viz-zh) 用代码渲染。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amr-profiling-example.png" width="96%" alt="amr-profiling result: resistome heatmap by drug class, virulence and plasmid presence"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/amr-profiling")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    organism=None,                # e.g. "Escherichia"/"Salmonella" for organism-specific AMR calls
    amrfinder_db=None,            # prebuilt AMRFinderPlus DB path (else tool default)
    threads=4,
)
```

## ⚠️ 注意事项

- 一次基因命中预测的是**基因型，而非临床表型** —— 报告会如实说明。
- 数据库 + 版本以及一致性/覆盖度阈值始终会被报告。
- AMRFinderPlus 需要其数据库（`amrfinder -u`，或 `--amrfinder-db`）；缺少时 → 跳过并给出提示。

## 环境

单个 conda 环境 **`scico-amr`**（`ncbi-amrfinderplus`、`abricate`）—— 首次使用时创建（会先询问）。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
