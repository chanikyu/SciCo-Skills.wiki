# 🦠 shotgun-analysis

[English](shotgun-analysis) · [한국어](shotgun-analysis-ko) · 🌐 **日本語** · [中文](shotgun-analysis-zh) · [Español](shotgun-analysis-es)

標準的な**ショットガンメタゲノミクス**ワークフローを、生の FASTQ または存在量
テーブルからエンドツーエンドで実行 — **[amplicon-analysis](amplicon-analysis-ja) と同じ設計**: 任意の段階から開始、
conda 管理のツール、ユーザー提供のデータベース。下流の群集解析（多様性＋
示差的存在量）は **amplicon-analysis のコアを再利用**し、図は
[scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

Python を自分で実行する必要はありません — **データを Claude に説明するだけ**で、パイプラインを実行します
（conda 環境の構築、ツールの実行、多様性＋示差的存在量の計算、図と `report.md` の保存）。
例えば:

> *"この FASTQ ディレクトリで shotgun-analysis を MetaPhlAn で実行し、`condition` でグループ分けして。"*
>
> *"メタゲノムアセンブリトラック: MEGAHIT → MAGs（MetaBAT2 / CONCOCT / SemiBin2 + DAS_Tool）→ CheckM2 + GTDB-Tk"*

Claude は入力がどの段階にあるかを検出し、必要なデータベースのパスを尋ね、データから
ツールのオプションを選び、各段階を実行し（ログを保存）、出力の場所を案内します。

## パイプライン

```
raw FASTQ ─(fastp QC + host removal[optional, Bowtie2])→ clean reads
clean reads ┬─ READ track (default): MetaPhlAn | Kraken2+Bracken → species × samples abundance
            │                        (+ optional HUMAnN → pathway / gene-family abundance)
            └─ ASSEMBLY track: MEGAHIT|metaSPAdes → map → bin (MetaBAT2 + CONCOCT + SemiBin2
                               → DAS_Tool consensus) → CheckM2 QC → GTDB-Tk taxonomy → CoverM
                               → MAG × samples abundance
abundance table (taxa OR MAGs) → CORE (reused): preprocess → alpha → beta (PCoA, PERMANOVA)
                               → differential abundance → tables/ images/ script/ logs/ report.md
```

トラックは `track="read"`（デフォルト）または `track="assembly"` で選択。プロファイラは
`profiler="metaphlan"` / `"kraken2"`。開始点: FASTQ → フルパイプライン。存在量テーブル →
多様性＋示差解析。距離行列 → PCoA + PERMANOVA。アルファテーブル → グループ検定。

## 出力例

合成種存在量テーブル（20 サンプル、Healthy vs Disease）に対する**検証済みの下流**による
4 パネルの結果例 — **A** 分類組成（種）、**B** アルファ多様性
（Shannon）、**C** ベータ多様性（Bray–Curtis PCoA + PERMANOVA、95% グループ楕円）、**D** 種ごとの示差的
存在量。[scientific-data-viz](scientific-data-viz-ja) を通して正確にコード描画。入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/shotgun-example.png" width="96%" alt="shotgun-analysis result: species composition, alpha, beta PCoA with PERMANOVA and ellipses, differential abundance by species"/>
</p>

## ⚠️ 実行前の注意

- **データベースは大きく、ユーザー提供です。** 自分でダウンロードしてパスを渡してください —
  スキルは決してそれらを同梱したり黙ってダウンロードしたりしません:
  - Kraken2 標準 DB **~50–100 GB**、**GTDB-Tk ~100 GB**（アセンブリ）、HUMAnN の DB（大）、
    MetaPhlAn（数 GB 程度）、宿主 Bowtie2 インデックス。DB が無ければそのオプション段階は**スキップ**され、偽装されません。
- **アセンブリトラックは計算負荷が高い** — アセンブリ（特に共アセンブリ）は
  **数十〜100 GB 超の RAM** を要することがあります。ラップトップではなくワークステーション/クラスタで実行してください。
- **conda 環境は大きい** — 初回の `scico-shotgun` 作成で多数のツール（fastp、bowtie2、
  metaphlan、kraken2、humann、megahit、metabat2、concoct、semibin、das_tool、checkm2、gtdb-tk、coverm）を取得します。

## 直接実行する（Python）

```python
import sys; sys.path.insert(0, "skills/shotgun-analysis")
import pipeline
pipeline.run(
    input_path="abundance.tsv",   # FASTQ dir / abundance table / distance matrix / alpha table
    metadata="metadata.csv",      # sample_id + group column
    group_col="group",
    out_dir="results",
    profiler="metaphlan",         # read track: "metaphlan" or "kraken2"
    track="read",                 # or "assembly"
)
```

## 環境

conda 環境は 1 つ、**`scico-shotgun`** — 初回使用時に作成（事前に確認）。[Installation](Installation-ja) を参照。

## 誠実さ

すべてのツール、バージョン、データベース、しきい値を明示。多重検定は補正。宿主
除去や機能 / アセンブリの段階はオプトインで報告。DB が無ければその段階は明確な注記つきで
スキップ。有意性は決して捏造しません。

---

[← ホーム](Home-ja)
