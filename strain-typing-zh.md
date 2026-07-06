# 🏷️ strain-typing

[English](strain-typing) · [한국어](strain-typing-ko) · [日本語](strain-typing-ja) · 🌐 **中文** · [Español](strain-typing-es)

对一个或多个**已组装的细菌基因组**进行分型 —— **MLST** 序列型，以及可选的**血清型分型**和 **cgMLST**。输入是一个 contigs FASTA 或一个装有它们的文件夹（批处理）。设计与其他 SciCo 技能相同：conda 管理工具、结构化输出 + 日志、诚实的判定。

> 输入是**组装结果** —— 只有读段？请先用 [genome-analysis](genome-analysis-zh) 组装，再分型。

## 🤖 在 Claude 中使用

> *"对这些组装结果进行 MLST 分型。"*
>
> *"对这个基因组文件夹运行 strain-typing —— MLST + SISTR 血清型分型"*

## 它会运行什么（由你选择级别）

| 级别 | 工具 | 说明 |
|---|---|---|
| **MLST**（默认） | `mlst` | ST + 等位基因谱；方案已内置，无需下载数据库 |
| **血清型分型**（可选） | SISTR / ECTyper | 特定于物种（Salmonella / E. coli / …） |
| **cgMLST**（可选） | chewBBACA | 需用户自备方案；精确的流行病学分型 |

## 输出示例

对 12 株分离株的分型示例（模拟演示数据）—— **A** MLST 7 位点等位基因谱 → 序列型（ST）判定（相同的谱归为同一 ST；显示单位点变异体），**B** cgMLST 等位基因距离聚类为暴发进化分支。由 [scientific-data-viz](scientific-data-viz-zh) 用代码渲染。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-typing-example.png" width="96%" alt="strain-typing result: MLST allele profiles with ST calls, cgMLST clustering dendrogram"/>
</p>

## 直接运行（Python）

技能会替你运行以下代码；你也可以自己运行：

```python
import sys; sys.path.insert(0, "skills/strain-typing")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    serotyper=None,               # e.g. "ectyper"/"seqsero2"/"sistr" to add serotyping
    cgmlst_scheme=None,           # cgMLST scheme name to add core-genome MLST
    threads=4,
)
```

## ⚠️ 注意事项

- 血清型分型**特定于物种** —— 只会运行匹配的工具，且技能会说明用的是哪个。
- 部分 / 新型 / 缺失的等位基因都会被报告；绝不强行给出 ST。
- cgMLST 需要一个已定义的方案路径。

## 环境

单个 conda 环境 **`scico-typing`**（`mlst`、`sistr_cmd`、`ectyper`、`chewbbaca`）—— 首次使用时创建（会先询问）。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
