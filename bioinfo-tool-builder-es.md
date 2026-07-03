# 🛠️ bioinfo-tool-builder

[English](bioinfo-tool-builder) · [한국어](bioinfo-tool-builder-ko) · [日本語](bioinfo-tool-builder-ja) · [中文](bioinfo-tool-builder-zh) · 🌐 **Español**

Convierte un **objetivo de investigación en una herramienta bioinformática validada y de baja fricción** — de forma mayormente autónoma.
Impulsa investigación → análisis de brechas → diseño de algoritmo → prueba de viabilidad → escalado → **benchmark
honesto**, usando análisis **profundo con subagentes en paralelo** de artículos y herramientas existentes, desarrollo **aislado
con conda** y **revisión de doble enfoque** (código + flujo del pipeline). Solo te interrumpe **en 4 puertas críticas**.

## 🤖 Úsalo en Claude

> *"Construye una herramienta bioinformática que <objetivo>, más precisa que las herramientas existentes."*

Claude ejecuta todo el pipeline e informa en las 4 puertas — recomendando **reutilizar** cuando una herramienta
existente ya gana, y **STOP** cuando nada supera genuinamente a los competidores.

## Cómo funciona

- **Estudio profundo** (subagentes en paralelo): artículos + herramientas existentes → la línea base SOTA + la brecha.
- **Puertas**: G1 ¿evaluable? · G2 **reutilizar / envolver / construir** · G3 **Go/No-Go frente a los competidores reales** · G4 informe honesto.
- **Condición de victoria** — más cercano a la **verdad fundamental** que las herramientas competidoras reales (la precisión es primaria;
  velocidad/memoria secundarias; se requiere **una CLI de un solo comando + baja fricción**).
- **Honestidad** — no supera a nada → **STOP**; una victoria sobre una línea base trivial nunca se vende como una victoria sobre el competidor.

## Ejemplo de salida

Una ejecución de demostración construyó **`kani`**, un estimador de ANI, y lo comparó **cara a cara frente al competidor
real `sourmash`** en un benchmark simulado con verdad exacta. kani (*k* adaptativo) empata con sourmash en
baja divergencia y está **mucho más cerca del ANI verdadero en alta divergencia**, donde el MinHash de *k* fijo se rompe.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/bioinfo-tool-builder-example.png" width="82%" alt="kani vs sourmash: ANI estimation error vs sequence divergence"/>
</p>

<p align="center"><sub>Ejemplo de salida de una ejecución de demostración (benchmark simulado, verdad exacta). Menor = más cerca del ANI verdadero.</sub></p>

## Mitigaciones de riesgo (integradas)

- **Niveles de verdad del benchmark** — benchmark establecido → simular verdad exacta → proxy ortogonal → invariantes.
- **Cómputo en dos escalas** — un nivel de CPU diminuto para POC/pruebas, escala completa solo después del Go (estimación de recursos primero).
- **Sin afirmaciones sin prueba** — un número solo se informa a partir del arnés probado; cada afirmación de "superamos al SOTA"
  es **verificada de forma adversarial** por un subagente independiente.

## Entorno

Aislado con conda por cada preocupación (un entorno de desarrollo para la herramienta, entornos fijados separados para los competidores); las especificaciones se
preservan en un manifiesto para que la construcción sea reproducible. Consulta [Instalación](Installation-es).

---

[← Inicio](Home-es)
