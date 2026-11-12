# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · [日本語](scientific-workflow-viz-ja) · 🌐 **中文** · [Español](scientific-workflow-viz-es)

在 **VectorCraft 桌面应用中直接绘制**高质量的 **BioRender 风格**科学插图 —— 工作流、流程、机制、对比、时间线或多面板信息图。
交付 **PDF、SVG、PNG 三个文件**，标签是真实文字，无需事后重新输入。

> **需要安装 [VectorCraft](https://getartcraft.com/apps/vectorcraft)** —— 一款开源桌面矢量编辑器（[源码](https://github.com/storytold/vectorcraft)）。请先安装；如果未安装，技能会停下并请你安装。

> [scientific-data-viz](scientific-data-viz-zh) 的*概念图*姊妹技能：没有数据支撑的示意图/图解用本技能；绘制真实数据请用 `scientific-data-viz`。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure drawn in VectorCraft by scientific-workflow-viz — a four-stage shotgun-metagenomics workflow"/>
</p>

<p align="center"><sub>示例输出 —— 本技能用 VectorCraft 绘制的 shotgun-analysis 流程图。</sub></p>

## 🤖 在 Claude 中使用

**描述你想要可视化的方法或过程** —— Claude 会设计图形、在 VectorCraft 中绘制，并交付 PDF、SVG 和 PNG。例如，只需说：

> *"为这个流程做一张 BioRender 风格的工作流图。"*

以下步骤是 Claude 遵循的方法。

## 五步流程

1. **分析内容** —— 关键实体、步骤/关系、一个核心信息。
2. **确定设计** —— 线性流程 · 多面板 · 对比 · 层级堆叠 · 循环 · 机制/网络 · 混合（面板数量随内容而定，绝不强制为 3 个）。
3. **设定组成部分** —— 具体的模块及其连接方式。
4. **选择插图** —— 基于真实方法的图标 / 小图。
5. **在 VectorCraft 中绘制** —— 在应用中绘制，导出后目视检查，修正问题，然后交付 **PDF + SVG + PNG**。

**风格规范：** 扁平科学图标、白色背景、深灰文字、圆角边框 / 彩色标题栏的柔和分色区块、清晰的箭头，默认 16:9。

**插图质量：** 阶段标签与饱和的标题色带、带轮廓和双色调的图标、放在胶囊标签里的工具名、大而粗的文字、内容充实的面板 —— 以本 Wiki 中的工作流图为基准。

**箭头：** 统一的细深灰箭头、全图单一方向、只走水平或垂直、每个方框只画一次。

## 必需：VectorCraft

1. 从 **<https://getartcraft.com/apps/vectorcraft>** 安装桌面应用。
2. 仅此而已 —— Claude 会通过应用的本地控制服务器启动自己的 VectorCraft 窗口，并用随附的 `vectorcraft_control.py`（仅标准库，无需安装）发送绘图命令。它不会连接到你已打开的 VectorCraft。

---

[← 主页](Home-zh)
