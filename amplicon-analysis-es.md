# 🧬 amplicon-analysis

[English](amplicon-analysis) · [한국어](amplicon-analysis-ko) · [日本語](amplicon-analysis-ja) · [中文](amplicon-analysis-zh) · 🌐 **Español**

El flujo de trabajo estándar de **microbioma 16S/ITS**, de principio a fin, a partir de una tabla de
características (conteos o abundancia relativa) + metadatos de las muestras. La diversidad / PCoA / PERMANOVA
usan **scikit-bio**; las figuras y las estadísticas con nombre completo reutilizan [scientific-data-viz](scientific-data-viz-es).

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon_workflow.png" width="92%" alt="amplicon-analysis pipeline: input → preprocess → alpha / beta / differential abundance → output"/>
</p>

## 🤖 Úsalo en Claude

No ejecutas nada de Python tú mismo — **describe tus datos a Claude** y él ejecuta todo el
pipeline (carga las tablas, calcula la diversidad + la abundancia diferencial, guarda las figuras
y el `report.md`). Por ejemplo, solo di:

> *"Analiza esta tabla de características + metadatos para diversidad alfa y beta y abundancia diferencial, agrupando por `group`."*
>
> *"ejecuta amplicon-analysis en counts.csv + metadata.csv — rarefacción a profundidad uniforme, PCoA de Bray-Curtis + PERMANOVA, clr_test"*

Claude confirma las opciones (métrica, rarefacción, método de DA), lo ejecuta y te indica dónde están las
carpetas `tables/`, `images/` y el `report.md` que produjo.

## Pipeline

1. **Preprocesamiento** — detecta automáticamente conteos vs relativo; une por `sample_id` (informa de
   discrepancias, nunca descarta en silencio); filtra características de baja prevalencia; rarefacción con semilla opcional; CLR.
2. **Diversidad alfa** — observed / Shannon / Simpson / Pielou / Chao1, con una prueba de grupo con
   nombre completo (paramétrica vs no paramétrica elegida por una prueba de normalidad de Shapiro–Wilk).
3. **Diversidad beta** — Bray–Curtis / Jaccard → PCoA (etiquetas de eje con % de varianza) → **PERMANOVA**.
4. **Abundancia diferencial** — corregida por Benjamini–Hochberg (FDR):
   - `clr_test` (por defecto) — CLR + Mann–Whitney / Kruskal (consciente de la composicionalidad)
   - `kruskal_lfc` — Kruskal–Wallis + cambio de plegado log2 (log2 fold-change)
   - `pydeseq2` (opcional) — binomial negativa estilo DESeq2, **solo conteos**
5. **Salida** — `tables/*.csv`, `images/*.png,*.pdf` (box alfa, PCoA beta, volcano + barra de DA),
   `script/run_amplicon_analysis.py`, y un `report.md` en lenguaje llano.

## Ejemplo de salida

Ejemplo de resultado de 4 paneles del pipeline completo **FASTQ → DADA2 → taxonomía → diversidad → diferencial** sobre
**datos 16S sintéticos** (10 muestras, Healthy vs Disease) — **A** composición taxonómica (género), **B** diversidad
alfa (Shannon), **C** diversidad beta (PCoA de Bray–Curtis + PERMANOVA), **D** abundancia diferencial por género.
Cada valor se calcula realmente (DADA2 denoise + assignTaxonomy, PCoA/PERMANOVA de scikit-bio, CLR + BH-FDR) y
se renderiza por código de forma exacta con [scientific-data-viz](scientific-data-viz-es) — la entrada son **datos de demostración simulados, no un experimento real**.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amplicon-example.png" width="96%" alt="amplicon-analysis result: alpha diversity, beta PCoA with PERMANOVA, differential-abundance volcano"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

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

## Entorno

**scikit-bio requiere Python ≤ 3.12.** Consulta [Instalación](Installation-es).

## Honestidad

Los métodos y umbrales siempre se indican; se corrigen las pruebas múltiples; la rarefacción es
opcional y se informa (con la alternativa composicional ofrecida); Faith PD / UniFrac solo
con un árbol proporcionado; la significancia nunca se inventa.

---

[← Inicio](Home-es)
