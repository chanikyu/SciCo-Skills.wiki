# Installation

[English](Installation) · [한국어](Installation-ko) · 🌐 **日本語** · [中文](Installation-zh) · [Español](Installation-es)

## 1. Claude Code にプラグインを追加

```
/plugin marketplace add chanikyu/SciCo-Skills
/plugin install scico-skills
```

あとはデータや図を説明するだけ — Claude が該当するスキルを読み込みます。

## 2. Python 環境

各スキルは依存関係を `skills/<skill>/requirements.txt` に記載しており、初回使用時に仮想
環境が作成されます。スキルごとの注意点:

| スキル | 依存関係 | Python |
|---|---|---|
| [scientific-data-viz](scientific-data-viz-ja) | matplotlib, numpy, scipy, pandas, squarify | 3.9+ |
| [amplicon-analysis](amplicon-analysis-ja) | + **scikit-bio** | **≤ 3.12**（scikit-bio） |
| [scientific-workflow-viz](scientific-workflow-viz-ja) | なし（プロンプト）。オプションの描画は標準ライブラリを使用 | 任意 |

`amplicon-analysis` では、Python 3.12 で venv を作成してください（例えば [uv](https://github.com/astral-sh/uv) 経由）:

```bash
uv venv --python 3.12 venv
uv pip install --python venv/bin/python -r skills/amplicon-analysis/requirements.txt
```

## 3. VectorCraft（scientific-workflow-viz に必須）

`scientific-workflow-viz` は **VectorCraft** デスクトップアプリで図を直接描画し、PDF・SVG・PNG で
書き出します。スキルを使う前に <https://getartcraft.com/apps/vectorcraft> からインストールしてください
— API キーは不要です。

詳細は [scientific-workflow-viz](scientific-workflow-viz-ja) を参照。
