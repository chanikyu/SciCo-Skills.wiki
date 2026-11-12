# 🧫 scientific-workflow-viz

[English](scientific-workflow-viz) · [한국어](scientific-workflow-viz-ko) · [日本語](scientific-workflow-viz-ja) · [中文](scientific-workflow-viz-zh) · 🌐 **Español**

Dibuja una ilustración científica de alta calidad, **estilo BioRender** — un flujo de trabajo,
pipeline, mecanismo, comparación, línea de tiempo o infografía de varios paneles — **directamente
en la aplicación de escritorio VectorCraft**. Recibes **tres archivos: PDF, SVG y PNG**, con
etiquetas de texto reales (no hay que volver a escribir nada después).

> **Requiere [VectorCraft](https://getartcraft.com/apps/vectorcraft)** — un editor vectorial de
> escritorio de código abierto ([código fuente](https://github.com/storytold/vectorcraft)).
> Instálalo primero; si falta, la skill se detiene y te pide que lo instales.

> La skill hermana de *figuras conceptuales* de [scientific-data-viz](scientific-data-viz-es): usa
> esta para esquemas/diagramas (sin datos detrás); usa `scientific-data-viz` para graficar datos reales.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure drawn in VectorCraft by scientific-workflow-viz — a four-stage shotgun-metagenomics workflow"/>
</p>

<p align="center"><sub>Ejemplo de salida — el pipeline de shotgun-analysis, dibujado en VectorCraft por esta skill.</sub></p>

## 🤖 Úsala en Claude

**Describe el método o proceso** que quieres visualizar — Claude diseña la figura, la dibuja en
VectorCraft y te entrega el PDF, el SVG y el PNG. Por ejemplo, basta con decir:

> *"Haz una figura de flujo de trabajo estilo BioRender para este pipeline."*

Los pasos siguientes son el método que sigue Claude.

## El proceso de 5 pasos

1. **Analizar el contenido** — entidades clave, pasos/relaciones, un único mensaje principal.
2. **Decidir el diseño** — pipeline lineal · multipanel · comparación · niveles apilados ·
   ciclo/bucle · mecanismo/red · híbrido (el número de paneles sigue al contenido — nunca se fuerza a 3).
3. **Definir los componentes** — los bloques concretos y cómo se conectan.
4. **Elegir las ilustraciones** — iconos / minidiagramas basados en el método real.
5. **Dibujarla en VectorCraft** — construirla en la aplicación, exportar, mirar el resultado,
   corregir lo que esté mal y entregar **PDF + SVG + PNG**.

**Estilo de la casa:** iconos científicos planos, fondo blanco, texto gris oscuro, secciones con
códigos de color suaves con bordes redondeados / barras de encabezado de color, flechas claras, 16:9 por defecto.

**Calidad de ilustración:** pestañas de etapa y bandas de encabezado saturadas, iconos con contorno
y dos tonos, nombres de herramientas en chips, tipografía grande y en negrita, paneles llenos de
contenido — con las figuras de flujo de trabajo de esta wiki como referencia.

**Flechas:** un único estilo de flecha fina gris oscuro, una sola dirección de lectura,
estrictamente horizontales o verticales, cada caja dibujada una sola vez.

## Requisito: VectorCraft

1. Instala la aplicación de escritorio desde **<https://getartcraft.com/apps/vectorcraft>**.
2. Eso es todo — Claude abre su propia ventana de VectorCraft mediante el servidor de control
   local de la aplicación y envía los comandos de dibujo con el `vectorcraft_control.py` incluido
   (solo biblioteca estándar, sin instalación). Nunca se conecta a un VectorCraft que ya tengas abierto.

---

[← Inicio](Home-es)
