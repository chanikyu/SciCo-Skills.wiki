# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · 🌐 **日本語** · [中文](scientific-workflow-viz-zh) · [Español](scientific-workflow-viz-es)

高品質な **BioRender スタイル**の科学図 — ワークフロー、パイプライン、メカニズム、比較、
タイムライン、マルチパネルインフォグラフィック — のための、**そのまま貼り付けられる画像プロンプト**を
生成します。主な出力は TEXT プロンプト（FigureLabs / BioRender AI / 任意の AI 画像ツールに貼り付け）で、
**オプションで**、Google **Nano Banana**（Gemini 画像 API）でそのまま画像に描画することもできます。

> [scientific-data-viz](scientific-data-viz-ja) の*概念図*版の姉妹スキル: 図式/ダイアグラム
> （背後にデータが無いもの）にはこちらを、実データのプロットには `scientific-data-viz` を使います。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure produced from a scientific-workflow-viz prompt — a BioRender-style scientific workflow infographic"/>
</p>

<p align="center"><sub>出力例 — scientific-workflow-viz のプロンプトから描画された図。</sub></p>

## 🤖 Claude での使い方

**可視化したい手法やプロセスを説明するだけ** — Claude がそのまま貼り付けられる画像プロンプトを
書きます（Nano Banana のキーを提供すれば描画も可能）。例えば、こう言うだけです:

> *"このパイプラインの BioRender スタイルのワークフロー図を作って。"*
>
> *"...そして Nano Banana で描画して"*（`GEMINI_API_KEY` を設定した後）

以下のステップは、Claude がそのプロンプトを書くために従う手順です。

## 5 ステップのプロセス

1. **内容を分析** — 主要なエンティティ、ステップ/関係、単一の主要メッセージ。
2. **デザインを決定** — 線形パイプライン · マルチパネル · 比較 · 積層レベル ·
   サイクル/ループ · メカニズム/ネットワーク · ハイブリッド（パネル数は内容に従い、決して 3 に強制しない）。
3. **コンポーネントを設定** — 具体的なブロックとその接続方法。
4. **イラストを選択** — 実際の手法に根ざしたアイコン / ミニダイアグラム。
5. **プロンプトを書く** — ハウススタイルで組み立て、プレーンなコードブロックに。

**ハウススタイル:** フラットな科学アイコン、白背景、濃いグレーのテキスト、丸みのある枠 /
色付きヘッダーバーで色分けされた柔らかいセクション、明瞭な矢印、デフォルト 16:9。

## オプション: Google Nano Banana で描画

**Google Gemini API キー**があれば、プロンプトを直接描画できます（標準ライブラリのみのヘルパー、インストール不要）:

```bash
export GEMINI_API_KEY="your-key"        # from https://aistudio.google.com/apikey — never commit it
python nano_banana.py --prompt-file prompt.txt --out figure.png --aspect 16:9
```

オプション: `--model`（デフォルト `gemini-2.5-flash-image`）、`--aspect`、`--api-key`。キーは
`GEMINI_API_KEY` / `GOOGLE_API_KEY` から読み込まれ、保存も表示もされません。AI 生成
画像はテキストが崩れるため — 最終図では **PowerPoint でラベル/数式を打ち直してください**。

---

[← ホーム](Home-ja)
