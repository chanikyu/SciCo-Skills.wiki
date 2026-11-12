# Instalación

[English](Installation) · [한국어](Installation-ko) · [日本語](Installation-ja) · [中文](Installation-zh) · 🌐 **Español**

## 1. Añade el plugin a Claude Code

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

Luego solo describe tus datos o tu figura — Claude carga la habilidad correspondiente.

## 2. Entorno de Python

Cada habilidad enumera sus dependencias en `skills/<skill>/requirements.txt`; se crea un
entorno virtual en el primer uso. Notas por habilidad:

| Habilidad | Dependencias | Python |
|---|---|---|
| [scientific-data-viz](scientific-data-viz-es) | matplotlib, numpy, scipy, pandas, squarify | 3.9+ |
| [amplicon-analysis](amplicon-analysis-es) | + **scikit-bio** | **≤ 3.12** (scikit-bio) |
| [scientific-workflow-viz](scientific-workflow-viz-es) | ninguna (prompt); el renderizado opcional usa la stdlib | cualquiera |

Para `amplicon-analysis`, crea el venv con Python 3.12 (por ejemplo, con [uv](https://github.com/astral-sh/uv)):

```bash
uv venv --python 3.12 venv
uv pip install --python venv/bin/python -r skills/amplicon-analysis/requirements.txt
```

## 3. VectorCraft (obligatorio para scientific-workflow-viz)

`scientific-workflow-viz` dibuja sus figuras en la aplicación de escritorio **VectorCraft** y las
exporta en PDF, SVG y PNG. Instálala desde <https://getartcraft.com/apps/vectorcraft> antes de usar
la skill — no hace falta ninguna clave de API.

Consulta [scientific-workflow-viz](scientific-workflow-viz-es) para más detalles.
