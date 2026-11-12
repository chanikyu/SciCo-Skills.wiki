# ⚛️ metabolomics-analysis

[English](metabolomics-analysis) · [한국어](metabolomics-analysis-ko) · 🌐 **日本語** · [中文](metabolomics-analysis-zh) · [Español](metabolomics-analysis-es)

**アップストリーム**のノンターゲットメタボロミクスパイプライン — raw LC-MS / GC-MS スペクトル → **アノテーション済み feature
table** — [microbiome-metabolome-analysis](microbiome-metabolome-analysis-ja)（ダウンストリームの
統計）が完了済みと想定する側の半分です。検出 → アライメント → QC → **アノテーション**を、**LC-MS と
GC-MS の両方**について実行します。他の SciCo スキルと同じ設計で、図は [scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

> *"Run metabolomics-analysis on this mzML dir, LC-MS, then annotate with this MoNA library."*
>
> *"QC this feature table (pooled QC + blanks) and drift-correct it → hand to stats"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-workflow.png" width="92%" alt="metabolomics-analysis pipeline: raw LC-MS / GC-MS → feature detection → feature QC → annotation → output"/>
</p>

```
raw (mzML/.CDF) ┬─ LC-MS ── feature detection (asari [Python] / XCMS) → RT alignment → gap-fill → isotope/adduct
                └─ GC-MS ── deconvolution (eRah / MS-DIAL) → retention index (RIAssigner) → EI matching
feature table ─(QC: pooled-QC RSD filter + blank filter + QC-RLSC drift correction)→ clean table
clean table + per-feature spectra ─(annotate: matchms spectral match, precursor-gated → MSI level)→ annotations
→ tables/ (feature_table_clean.csv, annotations.csv) images/ (QC RSD, annotation MSI) logs/ report.md
```

任意のステージから開始できます: **mzML → フル; feature table → QC + アノテーション; アノテーション済みテーブル → 統計。**

## 出力例

合成 LC-MS データ（pooled QC + blank を含む 30 サンプル、200 特徴量）に対してスキルで実際に実行した結果 —
**A** pooled-QC RSD フィルタ（再現性）、**B** QC-RLSC ドリフト補正（注入順に沿った raw と補正後の比較）、
**C** アノテーション信頼度（MSI レベル — ほとんどの特徴量は putative/unknown、という正直な現実）。
[scientific-data-viz](scientific-data-viz-ja) によってコードで描画されており、入力はシミュレートしたデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/metabolomics-example.png" width="96%" alt="metabolomics-analysis result: QC RSD, QC-RLSC drift correction, annotation MSI levels"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/metabolomics-analysis")
import pipeline
pipeline.run(
    input_path="feature_table.csv",  # raw dir (feature detection) or feature table (stage auto-detected)
    metadata="metadata.csv",         # sample_id + group column
    out_dir="results",
    platform="lc",                   # "lc" (LC-MS) or "gc" (GC-MS)
    engine="asari",                  # LC feature-detection engine
    mode="pos",                      # ionization mode: "pos" or "neg"
    max_rsd=0.30,                    # drop features with QC RSD above this
)
```

## Notes

- **QC の順序**: blank filter → QC-RLSC drift correction → RSD filter（ドリフト補正を RSD より先に）。
- **アノテーション**には特徴量ごとの MS2/EI スペクトルとライブラリが必要です; **レベル 2 にはプリカーサーの
  精密質量の一致が必要**で、スペクトルのみの一致はレベル 3 です; ノンターゲットの特徴量の大半はレベル 2〜3（putative）です。
- **GC-MS のデコンボリューションは eRah / MS-DIAL をラップします**（純 Python の選択肢はありません）; アルカン/FAME の
  リファレンスが与えられた場合は RIAssigner で RI を算出します。env `scico-metabolomics`。[Installation](Installation-ja) を参照。

---

[← Home](Home-ja)
