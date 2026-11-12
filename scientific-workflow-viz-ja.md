# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · 🌐 **日本語** · [中文](scientific-workflow-viz-zh) · [Español](scientific-workflow-viz-es)

高品質な **BioRender スタイル** の科学イラスト — ワークフロー、パイプライン、メカニズム、比較、
タイムライン、マルチパネルのインフォグラフィック — を **VectorCraft デスクトップアプリで直接描画**します。
成果物は **PDF・SVG・PNG の 3 ファイル**で、ラベルは本物のテキストなので後から打ち直す必要はありません。

> **[VectorCraft](https://getartcraft.com/apps/vectorcraft) が必要です** — オープンソースのデスクトップ
> ベクターエディタです（[ソース](https://github.com/storytold/vectorcraft)）。先にインストールしてください。
> 見つからない場合、スキルは停止してインストールを求めます。

> [scientific-data-viz](scientific-data-viz-ja) の*コンセプト図*版の姉妹スキル: データを伴わない
> 模式図/ダイアグラムにはこちらを、実データのプロットには `scientific-data-viz` を使ってください。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure drawn in VectorCraft by scientific-workflow-viz — a four-stage shotgun-metagenomics workflow"/>
</p>

<p align="center"><sub>出力例 — shotgun-analysis パイプラインを、このスキルが VectorCraft で描いた図。</sub></p>

## 🤖 Claude で使う

**可視化したい手法やプロセスを説明すると** — Claude が図を設計して VectorCraft で描き、
PDF・SVG・PNG を渡します。たとえば、こう言うだけです:

> *"このパイプラインの BioRender スタイルのワークフロー図を作って。"*

以下のステップは Claude が従う手順です。

## 5 ステップのプロセス

1. **内容を分析** — 主要な要素、ステップ/関係、ひとつの主要メッセージ。
2. **デザインを決定** — 線形パイプライン · マルチパネル · 比較 · 階層の積み重ね ·
   サイクル/ループ · メカニズム/ネットワーク · ハイブリッド（パネル数は内容に従い、3 枚に固定しない）。
3. **構成要素を設定** — 具体的なブロックとそのつながり方。
4. **イラストを選択** — 実際の手法に基づくアイコン / ミニ図。
5. **VectorCraft で描画** — アプリで描き、書き出して目で確認し、問題を直してから
   **PDF + SVG + PNG** を納品。

**ハウススタイル:** フラットな科学アイコン、白背景、濃いグレーの文字、角丸の枠 / 色付き
ヘッダーバーのあるやわらかい色分けセクション、明確な矢印、既定は 16:9。

**イラストの品質:** ステージのタブと濃いヘッダー帯、輪郭と 2 トーンを持つアイコン、チップに入れたツール名、
大きく太い文字、中身の詰まったパネル — この Wiki のワークフロー図を基準にします。

**矢印:** 細い濃いグレーの矢印 1 種類、全体でひとつの向き、水平または垂直のみ、
各ボックスは 1 回だけ描く。

## 必須: VectorCraft

1. **<https://getartcraft.com/apps/vectorcraft>** からデスクトップアプリをインストールします。
2. それだけです — Claude がアプリのローカル制御サーバーで専用の VectorCraft ウィンドウを起動し、
   同梱の `vectorcraft_control.py`（標準ライブラリのみ、インストール不要）で描画コマンドを送ります。
   すでに開いている VectorCraft には接続しません。

---

[← ホーム](Home-ja)
