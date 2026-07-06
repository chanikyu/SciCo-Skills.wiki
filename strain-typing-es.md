# 🏷️ strain-typing

[English](strain-typing) · [한국어](strain-typing-ko) · [日本語](strain-typing-ja) · [中文](strain-typing-zh) · 🌐 **Español**

Tipifica uno o más **genomas bacterianos ensamblados** — tipo de secuencia **MLST**, y opcionalmente
**serotipado** y **cgMLST**. La entrada es un FASTA de contigs o una carpeta con ellos (por lotes). Mismo diseño
que las otras habilidades de SciCo: herramientas gestionadas por conda, salida estructurada + registros, llamadas honestas.

> La entrada es un **ensamblaje** — ¿solo tienes lecturas? Ensambla primero con
> [genome-analysis](genome-analysis-es), luego tipifica.

## 🤖 Úsalo en Claude

> *"Tipifica por MLST estos ensamblajes."*
>
> *"strain-typing en esta carpeta de genomas — MLST + serotipado con SISTR"*

## Qué ejecuta (tú eliges el nivel)

| Nivel | Herramienta | Notas |
|---|---|---|
| **MLST** (por defecto) | `mlst` | ST + perfil de alelos; esquemas incluidos, sin descarga de DB |
| **Serotipado** (opcional) | SISTR / ECTyper | específico del organismo (Salmonella / E. coli / …) |
| **cgMLST** (opcional) | chewBBACA | necesita un esquema proporcionado por el usuario; tipificación epidemiológica precisa |

## Ejemplo de salida

Tipificación de ejemplo de 12 aislados (datos de demostración simulados) — **A** perfiles de alelos MLST de 7 loci → asignación del tipo de secuencia (ST) (los perfiles idénticos se agrupan en STs; se muestran las variantes de un solo locus), **B** agrupamiento por distancia alélica de cgMLST en clados de brote. Renderizado por código por [scientific-data-viz](scientific-data-viz-es).

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-typing-example.png" width="96%" alt="strain-typing result: MLST allele profiles with ST calls, cgMLST clustering dendrogram"/>
</p>

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/strain-typing")
import pipeline
pipeline.run(
    input_path="assembly.fasta",  # genome/contigs FASTA, or a directory of them
    out_dir="results",
    serotyper=None,               # e.g. "ectyper"/"seqsero2"/"sistr" to add serotyping
    cgmlst_scheme=None,           # cgMLST scheme name to add core-genome MLST
    threads=4,
)
```

## ⚠️ Notas

- El serotipado es **específico del organismo** — solo se ejecuta la herramienta correspondiente, y la habilidad dice cuál.
- Los alelos parciales / novedosos / ausentes se informan; nunca se fuerza un ST.
- cgMLST necesita la ruta de un esquema definido.

## Entorno

Un entorno conda, **`scico-typing`** (`mlst`, `sistr_cmd`, `ectyper`, `chewbbaca`) — creado en el
primer uso (pregunta primero). Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
