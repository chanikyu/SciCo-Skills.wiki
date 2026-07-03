# 🧬 amplicon-analysis

[English](amplicon-analysis) · [한국어](amplicon-analysis-ko) · 🌐 **日本語** · [中文](amplicon-analysis-zh) · [Español](amplicon-analysis-es)

標準的な **16S/ITS マイクロバイオーム**ワークフローを、特徴量テーブル（カウントまたは
相対存在量）＋サンプルメタデータからエンドツーエンドで実行。多様性 / PCoA / PERMANOVA は **scikit-bio** を使用し、
図と正式名称つきの統計は [scientific-data-viz](scientific-data-viz-ja) を再利用します。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon_workflow.png" width="92%" alt="amplicon-analysis pipeline: input → preprocess → alpha / beta / differential abundance → output"/>
</p>

## 🤖 Claude での使い方

Python を自分で実行する必要はありません — **データを Claude に説明するだけ**で、パイプライン
全体を実行します（テーブルの読み込み、多様性＋示差的存在量の計算、図と `report.md` の保存）。
例えば、こう言うだけです:

> *"この特徴量テーブル＋メタデータを、`group` でグループ分けしてアルファ・ベータ多様性と示差的存在量について解析して。"*
>
> *"counts.csv ＋ metadata.csv で amplicon-analysis を実行 — 均等な深度にラレファクション、Bray-Curtis の PCoA + PERMANOVA、clr_test"*

Claude はオプション（指標、ラレファクション、DA 手法）を確認し、実行して、生成した
`tables/`、`images/`、`report.md` の場所を案内します。

## パイプライン

1. **前処理** — カウントか相対かを自動判定。`sample_id` で結合（不一致は報告し、
   決して黙って捨てない）。低出現頻度の特徴量をフィルタ。オプションでシード付きラレファクション。CLR。
2. **アルファ多様性** — observed / Shannon / Simpson / Pielou / Chao1 を、正式名称つきの
   グループ検定で（Shapiro–Wilk 正規性検定でパラメトリックか非パラメトリックかを選択）。
3. **ベータ多様性** — Bray–Curtis / Jaccard → PCoA（軸ラベルに分散の%）→ **PERMANOVA**。
4. **示差的存在量（differential abundance）** — Benjamini–Hochberg（FDR）補正:
   - `clr_test`（デフォルト）— CLR + Mann–Whitney / Kruskal（組成データ対応）
   - `kruskal_lfc` — Kruskal–Wallis + log2 フォールドチェンジ
   - `pydeseq2`（オプション）— DESeq2 型の負の二項分布、**カウントのみ**
5. **出力** — `tables/*.csv`、`images/*.png,*.pdf`（アルファのボックス、ベータの PCoA、DA のボルケーノ + バー）、
   `script/run_amplicon_analysis.py`、および平易な言葉の `report.md`。

## 出力例

**合成 16S データ**（10 サンプル、Healthy vs Disease）に対する **FASTQ → DADA2 → 分類 → 多様性 → 示差解析**の
フルパイプラインによる 4 パネルの結果例 — **A** 分類組成（属）、**B** アルファ
多様性（Shannon）、**C** ベータ多様性（Bray–Curtis PCoA + PERMANOVA）、**D** 属ごとの示差的存在量。
すべての値は実際に計算されており（DADA2 デノイズ + assignTaxonomy、scikit-bio PCoA/PERMANOVA、CLR + BH-FDR）、
[scientific-data-viz](scientific-data-viz-ja) によって正確にコード描画されています — 入力は**シミュレーションのデモデータであり、実際の実験ではありません**。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon-example.png" width="96%" alt="amplicon-analysis result: alpha diversity, beta PCoA with PERMANOVA, differential-abundance volcano"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/amplicon-analysis")
import analyze
analyze.run(
    feature_table="feature_table.csv",   # samples × taxa (counts or relative); index=sample_id
    metadata="metadata.csv",             # sample_id + group column
    group_col="group",
    out_dir="results",
    da_method="clr_test",                # or "kruskal_lfc", "pydeseq2"
    metric="braycurtis",                 # or "jaccard"
    do_rarefy=False,                     # True (counts only) to rarefy; reported
)
```

## 環境

**scikit-bio は Python ≤ 3.12 が必要です。** [Installation](Installation-ja) を参照。

## 誠実さ

手法としきい値は常に明示され、多重検定は補正され、ラレファクションはオプトインで報告され
（組成データ向けの代替手法も提示）、Faith PD / UniFrac は提供されたツリーがある場合のみ。
有意性は決して捏造しません。

---

[← ホーム](Home-ja)
