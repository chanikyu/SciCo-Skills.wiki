# 💊 resistome-analysis

[English](resistome-analysis) · [한국어](resistome-analysis-ko) · 🌐 **日本語** · [中文](resistome-analysis-zh) · [Español](resistome-analysis-es)

微生物**群集**全体の抗生物質耐性遺伝子（ARG）— すなわち**レジストーム（resistome）**— を、
ショットガンメタゲノムの**リード**から直接プロファイリングします: ARG の検出 → 正規化 → 薬剤クラスへの集約 →
**ARG × サンプルの存在量** → 多様性＋示差解析。[amr-profiling](amr-profiling-ja)
（単一分離株のゲノム）とは異なり、ここでの入力は**群集**であり、リードから定量します。他の SciCo スキルと
同じ設計思想です。下流は **[amplicon-analysis](amplicon-analysis-ja) のコアを再利用**し、図は
[scientific-data-viz](scientific-data-viz-ja) を再利用、[shotgun-analysis](shotgun-analysis-ja) の QC を再利用します。

## 🤖 Claude での使い方

> *"resistome-analysis on these reads — DeepARG → normalize → differential ARGs by group."*
>
> *"analyse this ARG abundance table: drug-class composition + diversity + differential"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-workflow.png" width="92%" alt="resistome-analysis pipeline: QC'd reads → ARG detection + hAMRonization → normalization → drug-class summary, diversity and differential abundance → output"/>
</p>

```
QC'd reads (host-removed) ─(ARG detection: RGI bwt/CARD · DeepARG · AMR++/MEGARes)→ ARG hits
   ─(hAMRonization: harmonize outputs)→ ─(normalize: RPKM + per-single-copy-gene / per-16S)→ ARG × samples
ARG table ┬─(aggregate to drug classes / mechanisms via ARO)→ drug-class × samples summary
          └─ CORE (reused from amplicon-analysis): preprocess → alpha → beta (PCoA, PERMANOVA)
             → differential abundance (which ARGs differ by group)
→ tables/ (arg_abundance.csv, drug_class.csv) images/ logs/ report.md
```

任意の段階から開始: **リード → フルパイプライン; hAMRonization レポート → 正規化＋下流; ARG テーブル → 多様性＋示差解析。**

## データベース（ユーザー提供）

**CARD**（RGI、~200 MB; 学術・非商用）、**DeepARG**（モデル同梱 — 外部 DB 不要で最も手軽）、
または **MEGARes**（AMR++、~30 MB、再配布可）。DB が無い場合 → そのエンジンは注記とともにスキップされます。

## 出力例

合成 ARG テーブル（30 サンプル、Control vs 抗生物質 Treated）に対する、スキルによる**実際の下流処理** —
**A** 薬剤クラス別のレジストーム（β-ラクタム＋テトラサイクリンが処理下で拡大）、**B** グループごとの総 ARG
負荷、**C** ベータ多様性（Bray–Curtis PCoA + PERMANOVA、95% 楕円）、**D** 示差的 ARG（CLR 効果量、
クラスでラベル付け）。[scientific-data-viz](scientific-data-viz-ja) によるコード描画で、入力は
シミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/resistome-example.png" width="96%" alt="resistome-analysis result: drug-class composition, total ARG load, Bray-Curtis PCoA, differential ARGs"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/resistome-analysis")
import pipeline
pipeline.run(
    input_path="arg_abundance.csv",  # reads dir / hAMRonization reports / ARG abundance table (auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    group_col="group",
    out_dir="results",
    engine="deeparg",                # "deeparg" (models bundled) | "rgi" (needs CARD)
    da_method="clr_test",            # differential abundance test
    metric="braycurtis",             # beta-diversity distance
)
```

## 注意

- **遺伝子型 ≠ 臨床表現型** — 検出された ARG はハザード（危険性）を予測するもので、治療成績を予測するものではありません。
- **データベースが結果を大きく左右します** — DB／パイプラインの結果は **16–45 倍**も食い違います; DB＋バージョン＋ツール＋カットオフを明記してください。
- 生カウントは比較できません — **正規化**（RPKM + 単一コピー遺伝子あたり / 16S あたり）が必要です。**ARG リッチネスは
  シーケンス深度に交絡**します → アルファ多様性は RPKM ではなく**レアファクション後のカウント**で算出します。CLR による
  示差解析はスケール不変なので、マーカーあたりの正規化は Bray–Curtis と薬剤クラスサマリーには影響しますが、CLR 検定には
  影響しません。環境は `scico-resistome`（DeepARG モデル同梱; RGI 用に CARD ~200 MB）。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
