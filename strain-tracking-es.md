# 🧭 strain-tracking

[English](strain-tracking) · [한국어](strain-tracking-ko) · [日本語](strain-tracking-ja) · [中文](strain-tracking-zh) · 🌐 **Español**

Sigue la **misma cepa bacteriana a través de las muestras** en una cohorte de metagenoma shotgun **con
múltiples muestras** — entre individuos (**compartición / transmisión**) o dentro de un individuo a lo
largo del tiempo (**persistencia / reemplazo**). Se distingue de [strain-typing](strain-typing-es) (un
genoma de aislado, MLST/cgMLST): aquí la entrada es una **cohorte de metagenomas** y la pregunta es
*«¿es la misma cepa en dos lugares?»*. Mismo diseño que las demás skills de SciCo; reutiliza el QC de
[shotgun-analysis](shotgun-analysis-es); las figuras reutilizan [scientific-data-viz](scientific-data-viz-es).

## 🤖 Úsalo en Claude

> *«strain-tracking en estos metagenomas — StrainPhlAn → quién comparte cepas, por sujeto.»*
>
> *«analiza estas matrices de distancia de cepas por especie: red de compartición + persistencia a lo largo de los puntos temporales»*

## Pipeline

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

Entra en cualquier etapa: **lecturas → completo; una matriz de distancia de cepas por especie → llamadas de misma cepa + red + persistencia.**

## Bases de datos (proporcionadas por el usuario)

BD de marcadores de **StrainPhlAn / MetaPhlAn 4** (~15 GB; se descarga una vez — el valor por defecto
sin referencia) **o** **inStrain** (un conjunto de genomas/MAG del usuario + un índice Bowtie2; popANI,
la máxima resolución). **MIDAS2** está *planificado — aún no integrado*. Una BD ausente → ese motor se
omite con una nota.

## Ejemplo de salida

Núcleo real mediante la skill sobre una cohorte sintética (6 sujetos en 3 hogares × 2 puntos temporales)
— **A** red de compartición de cepas (los miembros de un hogar comparten cepas; arista = nº de especies
compartidas), **B** persistencia longitudinal (retenida / reemplazada / indeterminada), **C** matriz de
misma cepa para una especie (bloques = misma cepa), **D** PCoA de distancia de cepas por hogar.
Renderizado por código con [scientific-data-viz](scientific-data-viz-es); la entrada son datos de
demostración simulados.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/strain-tracking-example.png" width="96%" alt="strain-tracking result: sharing network, persistence, same-strain matrix, strain-distance PCoA"/>
</p>

## Ejecútalo directamente (Python)

La skill ejecuta esto por ti; también puedes ejecutarlo tú mismo:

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

## Notas

- **Compartición ≠ transmisión** — la misma cepa en dos hospedadores puede reflejar un entorno compartido; requiere contexto epidemiológico.
- **Especie por especie** — cada llamada es dentro de una única especie; no hay una respuesta a escala de genoma completo.
- **La cobertura condiciona la llamada** — por debajo de la amplitud/cobertura → **indeterminada**, no
  «diferente» (amplitud de StrainPhlAn ~80%; inStrain ≥50% de amplitud). Indica la herramienta + el umbral
  (**popANI ≥ 99.999%** / distancia de nucleótidos) + la BD. env `scico-straintrack` (BD de marcadores de
  StrainPhlAn ~15 GB). Consulta [Installation](Installation-es).

---

[← Inicio](Home-es)
