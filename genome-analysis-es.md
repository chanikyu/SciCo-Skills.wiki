# 🔬 genome-analysis

[English](genome-analysis) · [한국어](genome-analysis-ko) · [日本語](genome-analysis-ja) · [中文](genome-analysis-zh) · 🌐 **Español**

La columna vertebral estándar del genoma de un **aislado bacteriano** — QC de lecturas → ensamblaje → QC del ensamblaje →
anotación → identificación de especie — a partir de FASTQ crudo o un FASTA de contigs ensamblados. Mismo diseño
que [shotgun-analysis](shotgun-analysis-es): entra en cualquier etapa, herramientas gestionadas por conda, bases de datos
proporcionadas por el usuario, salida estructurada + registros.

## 🤖 Úsalo en Claude

**Describe tu aislado a Claude** — configura el entorno conda, ejecuta cada etapa (guardando registros)
y te indica dónde están las salidas. Por ejemplo:

> *"Ensambla y anota las lecturas de este aislado, luego identifica la especie."*
>
> *"ejecuta genome-analysis en contigs.fasta — QUAST + CheckM2 + Bakta + GTDB-Tk"*

## Pipeline

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-workflow.png" width="92%" alt="genome-analysis pipeline: FASTQ → read QC → assembly → assembly QC, annotation and species identification → output"/>
</p>

```
raw FASTQ ─(fastp QC)→ trimmed ─(assembler)→ contigs.fasta
  assembler — Illumina: SPAdes / Unicycler / Shovill / SKESA · long: Flye / Canu / Raven · hybrid: Unicycler(+long)
contigs.fasta ┬─(QUAST + CheckM2)→ assembly QC
              ├─(Bakta | Prokka)→ annotation
              └─(GTDB-Tk | fastANI)→ species identification
→ assembly/ qc/ annotation/ species/ logs/ report.md
```

Entra en cualquier etapa: **FASTQ → pipeline completo; FASTA de contigs → desde el QC del ensamblaje en adelante.**

## Ejemplo de salida

Ejecución real — QC → ensamblaje con SPAdes → QUAST → prodigal sobre lecturas simuladas de una referencia real
(*M. genitalium*, 580 kb): **A** contigüidad del ensamblaje (2 contigs, N50 410 kb, **99.7% del genoma
recuperado**), **B** tamaños de los contigs, **C** ensamblaje vs referencia (GC coincidente). Renderizado por código de forma exacta por
[scientific-data-viz](scientific-data-viz-es). (La identificación de especie mediante GTDB-Tk y CheckM2 usa grandes DBs proporcionadas por el usuario — no se muestra.)

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/genome-example.png" width="96%" alt="genome-analysis result: assembly contiguity, contig sizes, assembly vs reference (matching GC)"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/genome-analysis")
import pipeline
pipeline.run(
    input_path="reads/",          # FASTQ dir / contigs FASTA / genome (stage auto-detected)
    out_dir="results",
    assembler="spades",           # short-read assembler (long/hybrid also supported)
    long_reads=None,              # path to long reads to enable hybrid assembly
    annotator="bakta",            # or "prokka"
    speciesid="gtdbtk",           # or "fastani"
    threads=8,
)
```

## ⚠️ Antes de ejecutar — precauciones

- **Las bases de datos son grandes y las proporciona el usuario:** **GTDB-Tk ~100 GB**, Bakta ~30–70 GB, CheckM2
  (pequeña). Una DB ausente → esa etapa se omite con una nota, nunca se falsea.
- **El QC del ensamblaje (QUAST + CheckM2) se ejecuta antes de la anotación** para que sepas si el ensamblaje es
  fiable antes de creer la anotación.
- **Fuera de alcance (habilidades separadas):** MLST / serotipado → [strain-typing](strain-typing-es);
  AMR / virulencia / plásmidos → [amr-profiling](amr-profiling-es).
- **Las etapas iniciales aún no están verificadas de extremo a extremo** — comandos estándar de las herramientas; verifícalos con tus datos.

## Entorno

Un entorno conda, **`scico-genome`** — creado en el primer uso (pregunta primero). Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
