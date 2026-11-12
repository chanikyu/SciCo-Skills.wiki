# 🧭 strain-tracking

[English](strain-tracking) · [한국어](strain-tracking-ko) · 🌐 **日本語** · [中文](strain-tracking-zh) · [Español](strain-tracking-es)

**複数サンプル**のショットガンメタゲノムコホートを通じて、**同一の細菌株をサンプル間で追跡**します —
個体間（**共有／伝播**）、または同一個体内で経時的に（**持続／置換**）。[strain-typing](strain-typing-ja)
（単一分離株ゲノム、MLST/cgMLST）とは異なり、ここでの入力は**メタゲノムのコホート**であり、問いは
*「2 か所にあるのは同じ株か？」* です。他の SciCo スキルと同じ設計で、[shotgun-analysis](shotgun-analysis-ja)
の QC を再利用し、図は [scientific-data-viz](scientific-data-viz-ja) を再利用します。

## 🤖 Claude での使い方

> *"これらのメタゲノムで strain-tracking — StrainPhlAn → 誰が株を共有しているか、被験者ごとに。"*
>
> *"これらの菌種ごとの株距離行列を解析: 共有ネットワーク + タイムポイント間の持続性"*

## パイプライン

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-workflow.png" width="92%" alt="strain-tracking pipeline: QC'd reads → strain profiling → same-strain calls → strain-sharing network and persistence → output"/>
</p>

```
QC'd reads (many samples) ─(profile: StrainPhlAn 4 [marker, default] · inStrain [popANI, ref/MAG])→
   per-species SNV/marker consensus ─(cross-sample compare)→ per-species strain DISTANCE / identity matrix
matrix ─(threshold "same strain": inStrain popANI ≥ 99.999% · StrainPhlAn nucleotide distance)→ shared pairs
   ┬─ across individuals → strain-SHARING network (networkx: who shares which species)
   └─ within individual over time → PERSISTENCE (retained / replaced / undetermined)
→ tables/ (shared_strains.csv, sharing_edges.csv, persistence.csv) images/ logs/ report.md
```

任意の段階から開始: **リード → フルパイプライン; 菌種ごとの株距離行列 → 同一株判定 + ネットワーク + 持続性。**

## データベース（ユーザー提供）

**StrainPhlAn / MetaPhlAn 4** のマーカー DB（~15 GB; 一度だけダウンロード — リファレンス不要のデフォルト）**または**
**inStrain**（ユーザーのゲノム／MAG セット + Bowtie2 インデックス; popANI、最高解像度）。**MIDAS2** は
*計画中 — まだ未接続*。DB が無い場合 → そのエンジンは注記とともにスキップされます。

## 出力例

合成コホート（3 世帯の 6 被験者 × 2 タイムポイント）に対する、スキルによる**実際のコア処理** — **A**
株共有ネットワーク（同一世帯のメンバーが株を共有; エッジ = 共有された菌種数）、**B** 経時的な持続性
（維持 / 置換 / 判定不能）、**C** 単一菌種の同一株行列（ブロック = 同一株）、**D** 世帯ごとの株距離 PCoA。
[scientific-data-viz](scientific-data-viz-ja) によるコード描画で、入力はシミュレーションのデモデータです。

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-example.png" width="96%" alt="strain-tracking result: sharing network, persistence, same-strain matrix, strain-distance PCoA"/>
</p>

## 直接実行する（Python）

スキルがこれを代わりに実行しますが、自分で実行することもできます:

```python
import sys; sys.path.insert(0, "skills/strain-tracking")
import pipeline
pipeline.run(
    input_path="strain_distance.csv",  # reads dir / per-species strain distance matrix (auto-detected)
    metadata="metadata.csv",           # sample_id + subject / timepoint / group columns
    out_dir="results",
    engine="strainphlan",              # "strainphlan" (marker, default) | "instrain" (popANI)
    metric="distance",                 # "distance" (same if <= threshold) | "identity" (same if >= threshold)
    subject_col="subject",             # cross-subject sharing + within-subject persistence
    time_col="timepoint",              # enables longitudinal persistence
)
```

## 注意

- **共有 ≠ 伝播** — 2 つの宿主に同一株が存在しても、共有された環境を反映している可能性があります; 疫学的な文脈が必要です。
- **菌種ごと** — すべての判定は 1 つの菌種内で行われ、ゲノム全体での答えはありません。
- **カバレッジが判定を左右します** — breadth／カバレッジが閾値を下回る場合 → 「異なる」ではなく **判定不能**
  （StrainPhlAn breadth ~80%; inStrain breadth ≥50%）。ツール + 閾値（**popANI ≥ 99.999%** / ヌクレオチド
  距離）+ DB を明記してください。環境は `scico-straintrack`（StrainPhlAn マーカー DB ~15 GB）。[Installation](Installation-ja) を参照。

---

[← ホーム](Home-ja)
