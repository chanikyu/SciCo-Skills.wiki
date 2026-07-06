# 🛡️ amr-profiling

[English](amr-profiling) · [한국어](amr-profiling-ko) · [日本語](amr-profiling-ja) · [中文](amr-profiling-zh) · 🌐 **Español**

Rastrea uno o más **genomas bacterianos ensamblados** en busca de **genes de AMR, factores de virulencia y
replicones de plásmidos** — mediante **AMRFinderPlus** y **abricate**. La entrada es un FASTA de contigs o una
carpeta con ellos (por lotes). Mismo diseño que las otras habilidades de SciCo: herramientas gestionadas por conda, salida
estructurada + registros, llamadas honestas.

> La entrada es un **ensamblaje** — ¿solo tienes lecturas? Ensambla primero con
> [genome-analysis](genome-analysis-es), luego rastrea.

## 🤖 Úsalo en Claude

> *"Rastrea estos ensamblajes en busca de AMR, virulencia y plásmidos."*
>
> *"amr-profiling en este genoma — AMRFinderPlus con --organism Escherichia"*

## Qué ejecuta

| Objetivo | Herramienta | Base de datos |
|---|---|---|
| **AMR** (primaria) | AMRFinderPlus | NCBI AMR (`amrfinder -u` / `--amrfinder-db`) |
| **AMR** (secundaria) | abricate | CARD / ResFinder (incluidas) |
| **Virulencia** | abricate | VFDB (incluida) |
| **Replicones de plásmidos** | abricate | PlasmidFinder (incluida) |

Las ejecuciones por lotes obtienen un **resumen de presencia/ausencia** de abricate entre genomas por base de datos.

## Ejemplo de salida

Pantalla de ejemplo de 12 aislados (datos de demostración simulados) — **A** resistoma: presencia/ausencia de genes de AMR agrupados y coloreados por clase de antibiótico; **B** factores de virulencia y replicones de plásmidos. El sombreado = % de identidad del acierto. Renderizado por código por [scientific-data-viz](scientific-data-viz-es).

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amr-profiling-example.png" width="96%" alt="amr-profiling result: resistome heatmap by drug class, virulence and plasmid presence"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/amr-profiling")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    organism=None,                # e.g. "Escherichia"/"Salmonella" for organism-specific AMR calls
    amrfinder_db=None,            # prebuilt AMRFinderPlus DB path (else tool default)
    threads=4,
)
```

## ⚠️ Notas

- Un acierto de gen predice el **genotipo, no el fenotipo clínico** — el informe lo indica.
- La base de datos + versión y los umbrales de identidad/cobertura siempre se informan.
- AMRFinderPlus necesita su DB (`amrfinder -u`, o `--amrfinder-db`); ausente → se omite con una nota.

## Entorno

Un entorno conda, **`scico-amr`** (`ncbi-amrfinderplus`, `abricate`) — creado en el primer uso (pregunta
primero). Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
