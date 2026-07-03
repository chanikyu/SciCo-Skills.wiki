# 🛠️ bioinfo-tool-builder

[English](bioinfo-tool-builder) · [한국어](bioinfo-tool-builder-ko) · [日本語](bioinfo-tool-builder-ja) · 🌐 **中文** · [Español](bioinfo-tool-builder-es)

将**研究目标转化为一个经过验证、低摩擦的生物信息学工具** —— 大体上自主完成。它驱动整个流程：调研 → 差距分析 → 算法设计 → 可行性验证 → 规模化 → **诚实的基准测试**，其中运用**深度并行子代理**对论文和现有工具进行分析、**conda 隔离**的开发，以及**双视角审查**（代码 + 流程流向）。它**仅在 4 个关键关卡处**打断你。

## 🤖 在 Claude 中使用

> *"构建一个能<目标>的生物信息学工具，比现有工具更准确。"*

Claude 会运行整条流程，并在 4 个关卡处汇报 —— 当已有工具本就更胜一筹时推荐**复用**，当没有任何方案能真正胜过竞品时则建议**STOP（终止）**。

## 工作原理

- **深度调研**（并行子代理）：论文 + 现有工具 → SOTA 基线 + 差距。
- **关卡**：G1 可评估吗？ · G2 **复用 / 封装 / 构建** · G3 **相对真实竞品的 Go/No-Go（继续/不继续）** · G4 诚实报告。
- **胜出条件** —— 比实际竞品更接近**真值**（准确性为首要；速度/内存为次要；**必须具备单命令 CLI + 低摩擦**）。
- **诚实性** —— 胜不过任何竞品 → **STOP**；相对平凡基线的胜出绝不会被包装成相对竞品的胜出。

## 输出示例

一次演示运行构建了 **`kani`**（一个 ANI 估计器），并在具有精确真值的模拟基准上将其与真实竞品 `sourmash` **正面对比测评**。kani（自适应 *k*）在低分歧度下与 sourmash 打平，而在高分歧度下**更接近真实 ANI** —— 此时固定 *k* 的 MinHash 会失效。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/bioinfo-tool-builder-example.png" width="82%" alt="kani vs sourmash: ANI estimation error vs sequence divergence"/>
</p>

<p align="center"><sub>来自一次演示运行的输出示例（模拟基准，精确真值）。数值越低 = 越接近真实 ANI。</sub></p>

## 风险缓解措施（内置）

- **基准真值分级** —— 既有基准 → 模拟精确真值 → 正交代理指标 → 不变量。
- **双尺度计算** —— 用于 POC/测试的微型 CPU 层，仅在通过 Go 后（先做资源估算）才全规模运行。
- **无测试不主张** —— 一个数字只有来自经测试的测评框架才会被报告；每一句 "我们胜过 SOTA" 的主张都会由一个独立子代理进行**对抗性验证**。

## 环境

按关注点分别 conda 隔离（工具用一个开发环境，各竞品用各自固定版本的独立环境）；相关规格保存在清单文件中，以确保构建可复现。见[安装](Installation-zh)。

---

[← 主页](Home-zh)
