# 📊 scientific-data-viz

[English](scientific-data-viz) · [한국어](scientific-data-viz-ko) · [日本語](scientific-data-viz-ja) · [中文](scientific-data-viz-zh) · 🌐 **Español**

Convierte **datos reales** en **figuras de revista con calidad de publicación** (estilo Nature / Cell / eLife).
No es un generador de imágenes con IA — escribe código `matplotlib` que renderiza tus números **exactos**,
y luego exporta un PDF vectorial editable más un script reproducible.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/plot_catalogue.png" width="82%" alt="Plot catalogue"/>
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/palettes.png" width="66%" alt="Palettes"/>
</p>

## 🤖 Úsalo en Claude

**Describe tus datos y la figura que quieres** — Claude elige el gráfico adecuado, pregunta qué
paleta, lo renderiza y guarda el PNG + el PDF editable. Por ejemplo, solo di:

> *"Haz un box plot de publicación de estos grupos con una prueba de Mann-Whitney."*
>
> *"grafica un PCoA / forest plot / heatmap a partir de este CSV, estilo de revista"*

Los módulos `journal_style` / `stats` son los que Claude usa por debajo.

## Características

| | |
|---|---|
| 🎯 El gráfico correcto, automáticamente | Una guía basada en la intención mapea la forma de los datos → el gráfico más claro |
| 🧑‍🔬 Estilo de casa de revista | Fondo blanco, cromo mínimo, letras de panel en negrita, puntos rellenos, PDF editable |
| 🎨 20 paletas | Seguras para daltónicos · de revista (NPG/AAAS/NEJM/Lancet/JAMA/JCO/D3) · de muchas categorías (tab20/igv/kelly) |
| 📐 Leyendas fuera | Nunca solapan los datos |
| 📈 Estadísticas opcionales | t de Welch / Mann–Whitney / t pareada / Wilcoxon / ANOVA / Kruskal / correlación / log-rank / PERMANOVA — nombres completos de las pruebas, posthoc de Holm |
| 📁 Salida estructurada | `images/*.png,*.pdf` + `script/*.py` |

## Gráficos admitidos

Comparación (barra+puntos, dot, barra agrupada) · Distribución (box, violín, raincloud,
strip/swarm, histograma, KDE, ECDF) · Relación (dispersión+ajuste+CI, bubble, hexbin) ·
Tendencia (línea+banda, multilínea, área) · Composición (apilada, apilada al 100%, treemap, pastel) ·
Ranking (barra ordenada, lollipop) · Pareado (slope, diferencia) · Tamaño del efecto (forest) ·
Matriz (heatmap, clustermap, mosaic) · Supervivencia (Kaplan–Meier, incidencia acumulada) ·
Concordancia (Bland–Altman) · Multivariante (PCA, UMAP, PCoA) · Flujo (Sankey, chord).

## Ejecútalo directamente (Python)

La habilidad ejecuta esto por ti; también puedes ejecutarlo tú mismo:

```python
import sys; sys.path.insert(0, "skills/scientific-data-viz")
import journal_style as J
J.set_style(palette="tab20")           # 20 palettes; default tab20
fig, axes = J.figure_grid(1, 3, width="2col", panel_h=2.6)
# ...plot exact data; J.legend_outside(ax); J.sig_bracket(...)...
J.save(fig, f"{images_dir}/figure1")   # -> .png (300 dpi) + editable .pdf
```

Las estadísticas viven en `stats.py` (`compare`, `posthoc`, `permanova`, `report`). Dependencias:
matplotlib, numpy, scipy, pandas, squarify.

---

[← Inicio](Home-es)
