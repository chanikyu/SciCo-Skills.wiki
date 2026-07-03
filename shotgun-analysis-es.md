# 🦠 shotgun-analysis

[English](shotgun-analysis) · [한국어](shotgun-analysis-ko) · [日本語](shotgun-analysis-ja) · [中文](shotgun-analysis-zh) · 🌐 **Español**

El flujo de trabajo estándar de **metagenómica shotgun**, de principio a fin — desde FASTQ crudo o una tabla
de abundancia — con el **mismo diseño que [amplicon-analysis](amplicon-analysis-es)**: entra en cualquier etapa,
herramientas gestionadas por conda, bases de datos proporcionadas por el usuario. El análisis de comunidad posterior (diversidad +
abundancia diferencial) **reutiliza el núcleo de amplicon-analysis**; las figuras reutilizan
[scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

No ejecutas nada de Python tú mismo — **describe tus datos a Claude** y él ejecuta el pipeline
(configura el entorno conda, ejecuta las herramientas, calcula la diversidad + la abundancia diferencial, guarda las
figuras y el `report.md`). Por ejemplo:

> *"Ejecuta shotgun-analysis en este directorio FASTQ con MetaPhlAn, agrupa por `condition`."*
>
> *"pista de ensamblaje de metagenoma: MEGAHIT → MAGs (MetaBAT2 / CONCOCT / SemiBin2 + DAS_Tool) → CheckM2 + GTDB-Tk"*

Claude detecta en qué etapa está tu entrada, pide las rutas de las bases de datos que necesita, elige las
opciones de las herramientas a partir de tus datos, ejecuta cada etapa (guardando registros) y te indica dónde están las salidas.

## Pipeline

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

Elige la pista con `track="read"` (por defecto) o `track="assembly"`; el perfilador con
`profiler="metaphlan"` / `"kraken2"`. Puntos de entrada: FASTQ → pipeline completo; tabla de abundancia →
diversidad + diferencial; matriz de distancias → PCoA + PERMANOVA; tabla alfa → prueba de grupo.

## Ejemplo de salida

Ejemplo de resultado de 4 paneles del **análisis posterior probado** sobre una tabla sintética de abundancia de especies
(20 muestras, Healthy vs Disease) — **A** composición taxonómica (especie), **B** diversidad alfa
(Shannon), **C** diversidad beta (PCoA de Bray–Curtis + PERMANOVA, elipses de grupo al 95%), **D** abundancia
diferencial por especie. Renderizado por código de forma exacta a través de [scientific-data-viz](scientific-data-viz-es); la entrada son datos de demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/shotgun-example.png" width="96%" alt="shotgun-analysis result: species composition, alpha, beta PCoA with PERMANOVA and ellipses, differential abundance by species"/>
</p>

## ⚠️ Antes de ejecutar — precauciones

- **Las bases de datos son grandes y las proporciona el usuario.** Descárgalas tú mismo y pasa las rutas — la
  habilidad nunca las incluye ni las descarga en silencio:
  - DB estándar de Kraken2 **~50–100 GB**, **GTDB-Tk ~100 GB** (ensamblaje), DBs de HUMAnN (grandes),
    MetaPhlAn (~unos pocos GB), un índice Bowtie2 del hospedador. Una DB ausente → esa etapa opcional se **omite**, no se falsea.
- **La pista de ensamblaje exige mucho cómputo** — el ensamblaje (especialmente el co-ensamblaje) puede necesitar
  **decenas–100+ GB de RAM**; ejecútala en una estación de trabajo/clúster, no en un portátil.
- **El entorno conda es grande** — la primera creación de `scico-shotgun` descarga muchas herramientas (fastp, bowtie2,
  metaphlan, kraken2, humann, megahit, metabat2, concoct, semibin, das_tool, checkm2, gtdb-tk, coverm).

## Ejecútalo directamente (Python)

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

## Entorno

Un entorno conda, **`scico-shotgun`** — creado en el primer uso (pregunta primero). Consulta [Instalación](Installation-es).

## Honestidad

Cada herramienta, versión, base de datos y umbral se indica; se corrigen las pruebas múltiples; la eliminación
del hospedador y las etapas funcionales / de ensamblaje son opcionales y se informan; una base de datos ausente omite esa
etapa con una nota clara; la significancia nunca se inventa.

---

[← Inicio](Home-es)
