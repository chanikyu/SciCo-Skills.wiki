# 安装

[English](Installation) · [한국어](Installation-ko) · [日本語](Installation-ja) · 🌐 **中文** · [Español](Installation-es)

## 1. 将插件添加到 Claude Code

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

之后只需描述你的数据或想要的图表 —— Claude 会加载对应的技能。

## 2. Python 环境

每个技能都在 `skills/<skill>/requirements.txt` 中列出其依赖；虚拟环境会在首次使用时自动创建。各技能的说明如下：

| 技能 | 依赖 | Python |
|---|---|---|
| [scientific-data-viz](scientific-data-viz-zh) | matplotlib, numpy, scipy, pandas, squarify | 3.9+ |
| [amplicon-analysis](amplicon-analysis-zh) | + **scikit-bio** | **≤ 3.12**（scikit-bio） |
| [scientific-workflow-viz](scientific-workflow-viz-zh) | 无（提示词）；可选渲染仅使用标准库 | 任意 |

对于 `amplicon-analysis`，请使用 Python 3.12 创建虚拟环境（例如通过 [uv](https://github.com/astral-sh/uv)）：

```bash
uv venv --python 3.12 venv
uv pip install --python venv/bin/python -r skills/amplicon-analysis/requirements.txt
```

## 3. （可选）Nano Banana 渲染

`scientific-workflow-viz` 可以通过 Google 的 **Nano Banana**（Gemini 图像 API）将提示词渲染为图像。请在 [Google AI Studio](https://aistudio.google.com/apikey) 获取密钥，并通过环境变量提供 —— **切勿将其提交到代码库**：

```bash
export GEMINI_API_KEY="your-key"
```

详情见 [scientific-workflow-viz](scientific-workflow-viz-zh)。
