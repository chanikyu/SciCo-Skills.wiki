# 🔬 Filosofía de diseño

[English](Design-philosophy) · [한국어](Design-philosophy-ko) · [日本語](Design-philosophy-ja) · [中文](Design-philosophy-zh) · 🌐 **Español**

Los principios compartidos por todas las habilidades del conjunto.

- **Exacto, no aproximado** — las figuras de datos se renderizan por código; los valores nunca
  los fabrica un modelo de imagen.
- **Estadísticas honestas** — la prueba utilizada se nombra por completo (p. ej., "prueba U de
  Mann–Whitney, U = 41.0, P = 0.003"); se aplican correcciones por comparaciones múltiples; nada se inventa.
- **Reproducible** — cada ejecución emite el script generador y salidas vectoriales editables, de modo
  que un resultado puede regenerarse y auditarse.
- **Componible** — las habilidades se reutilizan entre sí (p. ej., [amplicon-analysis](amplicon-analysis-es)
  renderiza a través de [scientific-data-viz](scientific-data-viz-es)).
- **Sin esfuerzo** — las herramientas están diseñadas para ser de **baja fricción**: CLIs de un solo comando,
  valores por defecto sensatos y formatos de E/S estándar, para que los usuarios las adopten sin carga.

---

[← Inicio](Home-es)
