# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · [日本語](scientific-workflow-viz-ja) · [中文](scientific-workflow-viz-zh) · 🌐 **Español**

Produce un **prompt de imagen listo para pegar** para una figura científica de alta calidad y **estilo
BioRender** — un flujo de trabajo, pipeline, mecanismo, comparación, cronología o infografía multipanel.
La salida principal es un PROMPT DE TEXTO (pégalo en FigureLabs / BioRender AI / cualquier herramienta de imagen con IA);
**opcionalmente**, renderízalo directamente a una imagen con **Nano Banana** de Google (API de imágenes de Gemini).

> El hermano de *figuras conceptuales* de [scientific-data-viz](scientific-data-viz-es): usa este para
> esquemas/diagramas (sin datos detrás); usa `scientific-data-viz` para graficar datos reales.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure produced from a scientific-workflow-viz prompt — a BioRender-style scientific workflow infographic"/>
</p>

<p align="center"><sub>Ejemplo de salida — una figura renderizada a partir de un prompt de scientific-workflow-viz.</sub></p>

## 🤖 Úsalo en Claude

**Describe el método o proceso** que quieres visualizar — Claude escribe el prompt de imagen
listo para pegar (y puede renderizarlo si proporcionas una clave de Nano Banana). Por ejemplo, solo di:

> *"Haz una figura de flujo de trabajo estilo BioRender para este pipeline."*
>
> *"...y renderízala con Nano Banana"* (después de establecer `GEMINI_API_KEY`)

Los pasos de abajo son el método que Claude sigue para escribir ese prompt.

## El proceso de 5 pasos

1. **Analizar el contenido** — entidades clave, pasos/relaciones, un único mensaje principal.
2. **Decidir el diseño** — pipeline lineal · multipanel · comparación · niveles apilados ·
   ciclo/bucle · mecanismo/red · híbrido (el número de paneles sigue al contenido — nunca forzado a 3).
3. **Definir los componentes** — los bloques concretos y cómo se conectan.
4. **Elegir las ilustraciones** — iconos / minidiagramas anclados en el método real.
5. **Escribir el prompt** — ensamblado en el estilo de la casa, en un bloque de código simple.

**Estilo de la casa:** iconos científicos planos, fondo blanco, texto gris oscuro, secciones suaves
con código de color, bordes redondeados / barras de encabezado coloreadas, flechas claras, 16:9 por defecto.

## Opcional: renderiza con Nano Banana de Google

Con una **clave de API de Google Gemini**, renderiza el prompt directamente (ayudante solo con stdlib, sin instalación):

```bash
export GEMINI_API_KEY="your-key"        # from https://aistudio.google.com/apikey — never commit it
python nano_banana.py --prompt-file prompt.txt --out figure.png --aspect 16:9
```

Opciones: `--model` (por defecto `gemini-2.5-flash-image`), `--aspect`, `--api-key`. La clave se
lee de `GEMINI_API_KEY` / `GOOGLE_API_KEY` y nunca se almacena ni se imprime. Las imágenes generadas por
IA aún distorsionan el texto — **vuelve a escribir las etiquetas/ecuaciones en PowerPoint** para una figura final.

---

[← Inicio](Home-es)
