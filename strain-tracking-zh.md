# 🧭 strain-tracking

[English](strain-tracking) · [한국어](strain-tracking-ko) · [日本語](strain-tracking-ja) · 🌐 **中文** · [Español](strain-tracking-es)

在**多样本**鸟枪法宏基因组队列中，跨样本追踪**同一株细菌** ——
既可比较个体之间（**共享 / 传播**），也可比较同一个体在不同时间点上的变化（**持留 /
更替**）。这与 [strain-typing](strain-typing-zh)（单个分离株基因组，MLST/cgMLST）不同：这里
输入的是一个**宏基因组队列**，要回答的问题是*“两处是否为同一株？”*。
与其他 SciCo 技能设计一致；复用 [shotgun-analysis](shotgun-analysis-zh) 的质控；图表复用
[scientific-data-viz](scientific-data-viz-zh)。

## 🤖 在 Claude 中使用

> *“对这些宏基因组做 strain-tracking —— 用 StrainPhlAn → 谁与谁共享菌株，按受试者划分。”*
>
> *“分析这些各物种的菌株距离矩阵：共享网络 + 跨时间点的持留”*

## 流程

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-workflow.png" width="92%" alt="strain-tracking pipeline: QC'd reads → strain profiling → same-strain calls → strain-sharing network and persistence → output"/>
</p>

```
QC'd reads (many samples) ─(profile: StrainPhlAn 4 [marker, default] · inStrain [popANI, ref/MAG])→
   per-species SNV/marker consensus ─(cross-sample compare)→ per-species strain DISTANCE / identity matrix
matrix ─(threshold "same strain": inStrain popANI ≥ 99.999% · StrainPhlAn nucleotide distance)→ shared pairs
   ┬─ across individuals → strain-SHARING network (networkx: who shares which species)
   └─ within individual over time → PERSISTENCE (retained / replaced / undetermined)
→ tables/ (shared_strains.csv, sharing_edges.csv, persistence.csv) images/ logs/ report.md
```

可从任意阶段进入：**reads → 全流程；某个物种的菌株距离矩阵 → 同株判定 + 网络 + 持留分析。**

## 数据库（用户自备）

**StrainPhlAn / MetaPhlAn 4** marker 数据库（约 15 GB；只需下载一次 —— 无需参考的默认方案）**或**
**inStrain**（用户提供的基因组/MAG 集合 + 一个 Bowtie2 索引；popANI，分辨率最高）。**MIDAS2** 目前
*在规划中 —— 尚未接入*。缺少某个数据库时，会跳过对应引擎并附上说明。

## 输出示例

在一个合成队列（3 个家庭共 6 名受试者 × 2 个时间点）上通过本技能运行的真实核心流程 —— **A**
菌株共享网络（同一家庭成员共享菌株；边 = 共享物种数），**B** 纵向
持留（保留 / 更替 / 未确定），**C** 某个物种的同株矩阵（色块 =
同一株），**D** 按家庭划分的菌株距离 PCoA。图表由
[scientific-data-viz](scientific-data-viz-zh) 以代码渲染；输入为模拟的演示数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-example.png" width="96%" alt="strain-tracking result: sharing network, persistence, same-strain matrix, strain-distance PCoA"/>
</p>

## Run it directly (Python)

技能会为你运行这段代码；你也可以自行运行：

```python
import sys; sys.path.insert(0, "skills/strain-tracking")
import pipeline
pipeline.run(
    input_path="strain_distance.csv",  # reads dir / per-species strain distance matrix (auto-detected)
    metadata="metadata.csv",           # sample_id + subject / timepoint / group columns
    out_dir="results",
    engine="strainphlan",              # "strainphlan" (marker, default) | "instrain" (popANI)
    metric="distance",                 # "distance" (same if <= threshold) | "identity" (same if >= threshold)
    subject_col="subject",             # cross-subject sharing + within-subject persistence
    time_col="timepoint",              # enables longitudinal persistence
)
```

## 注意事项

- **共享 ≠ 传播** —— 两个宿主携带同一株可能只是共处同一环境所致；需要流行病学背景来判断。
- **逐物种进行** —— 每次判定都在单一物种内进行；不存在全基因组层面的答案。
- **覆盖度决定能否判定** —— 低于广度/覆盖度阈值 → **未确定**，而非“不同”（StrainPhlAn
  广度约 80%；inStrain 广度 ≥50%）。需注明工具 + 阈值（**popANI ≥ 99.999%** / 核苷酸
  距离）+ 数据库。环境 `scico-straintrack`（StrainPhlAn marker 数据库约 15 GB）。参见 [Installation](Installation-zh)。

---

[← Home](Home-zh)
