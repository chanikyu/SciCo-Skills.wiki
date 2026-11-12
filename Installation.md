# Installation

🌐 **English** · [한국어](Installation-ko) · [日本語](Installation-ja) · [中文](Installation-zh) · [Español](Installation-es)

## 1. Add the plugin to Claude Code

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

Then just describe your data or figure — Claude loads the matching skill.

## 2. Python environment

Each skill lists its dependencies in `skills/<skill>/requirements.txt`; a virtual
environment is created on first use. Notes per skill:

| Skill | Dependencies | Python |
|---|---|---|
| [scientific-data-viz](scientific-data-viz) | matplotlib, numpy, scipy, pandas, squarify | 3.9+ |
| [amplicon-analysis](amplicon-analysis) | + **scikit-bio** | **≤ 3.12** (scikit-bio) |
| [scientific-workflow-viz](scientific-workflow-viz) | none (prompt); optional rendering uses stdlib | any |

For `amplicon-analysis`, create the venv with Python 3.12 (e.g. via [uv](https://github.com/astral-sh/uv)):

```bash
uv venv --python 3.12 venv
uv pip install --python venv/bin/python -r skills/amplicon-analysis/requirements.txt
```

## 3. VectorCraft (required for scientific-workflow-viz)

`scientific-workflow-viz` draws its figures in the **VectorCraft** desktop app and exports them as
PDF, SVG and PNG. Install it from <https://getartcraft.com/apps/vectorcraft> before using the
skill — no API key is needed.

See [scientific-workflow-viz](scientific-workflow-viz) for details.
