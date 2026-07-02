# Installation

## 1. Add the plugin to Claude Code

```
/plugin marketplace add chanikyu/sci-co-skills
/plugin install sci-co-skills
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

## 3. (Optional) Nano Banana rendering

`scientific-workflow-viz` can render a prompt to an image with Google's **Nano Banana**
(Gemini image API). Get a key at [Google AI Studio](https://aistudio.google.com/apikey) and
provide it via an environment variable — **never commit it**:

```bash
export GEMINI_API_KEY="your-key"
```

See [scientific-workflow-viz](scientific-workflow-viz) for details.
