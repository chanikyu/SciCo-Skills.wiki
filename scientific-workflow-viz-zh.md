# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · [日本語](scientific-workflow-viz-ja) · 🌐 **中文** · [Español](scientific-workflow-viz-es)

为高质量的 **BioRender 风格**科学图 —— 工作流、流程、机制、对比、时间线或多面板信息图 —— 生成一段**可直接粘贴的图像提示词**。主要输出是一段文本提示词（粘贴到 FigureLabs / BioRender AI / 任意 AI 图像工具）；**可选**通过 Google **Nano Banana**（Gemini 图像 API）直接渲染成图像。

> 它是 [scientific-data-viz](scientific-data-viz-zh) 的*概念图*姊妹技能：用它来做示意图/图解（背后没有数据）；用 `scientific-data-viz` 来绘制真实数据。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure produced from a scientific-workflow-viz prompt — a BioRender-style scientific workflow infographic"/>
</p>

<p align="center"><sub>输出示例 —— 由 scientific-workflow-viz 提示词渲染出的一张图。</sub></p>

## 🤖 在 Claude 中使用

**描述你想要可视化的方法或过程** —— Claude 会写出可直接粘贴的图像提示词（如果你提供 Nano Banana 密钥，它还能直接渲染）。例如，你可以直接说：

> *"为这条流程做一张 BioRender 风格的工作流图。"*
>
> *"……并用 Nano Banana 渲染它"*（在你设置好 `GEMINI_API_KEY` 之后）

下面的步骤就是 Claude 编写该提示词所遵循的方法。

## 5 步流程

1. **分析内容** —— 关键实体、步骤/关系、单一的主信息。
2. **确定设计** —— 线性流程 · 多面板 · 对比 · 层叠层级 · 循环/回路 · 机制/网络 · 混合式（面板数量由内容决定 —— 绝不强行凑成 3 个）。
3. **设定组件** —— 具体的模块以及它们如何连接。
4. **选择插图** —— 基于真实方法的图标 / 小图解。
5. **写出提示词** —— 按惯用风格组装，放在一个纯代码块中。

**惯用风格：** 扁平化科学图标、白色背景、深灰色文字、带圆角边框 / 彩色标题栏的柔和配色分区、清晰的箭头、默认 16:9。

## 可选：用 Google Nano Banana 渲染

有了 **Google Gemini API 密钥**，即可直接渲染提示词（仅依赖标准库的辅助脚本，无需安装）：

```bash
export GEMINI_API_KEY="your-key"        # from https://aistudio.google.com/apikey — never commit it
python nano_banana.py --prompt-file prompt.txt --out figure.png --aspect 16:9
```

选项：`--model`（默认 `gemini-2.5-flash-image`）、`--aspect`、`--api-key`。密钥从 `GEMINI_API_KEY` / `GOOGLE_API_KEY` 读取，绝不存储或打印。AI 生成的图像仍会把文字弄乱 —— 请在 PowerPoint 中**重新键入标签/公式**以得到最终图。

---

[← 主页](Home-zh)
