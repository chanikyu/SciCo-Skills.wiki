# 🔬 Design philosophy

🌐 **English** · [한국어](Design-philosophy-ko) · [日本語](Design-philosophy-ja) · [中文](Design-philosophy-zh) · [Español](Design-philosophy-es)

The principles shared across every skill in the suite.

- **Exact, not approximate** — data figures are code-rendered; values are never fabricated
  by an image model.
- **Honest statistics** — the test used is named in full (e.g. "Mann–Whitney U test, U = 41.0,
  P = 0.003"); multiple-comparison corrections are applied; nothing is invented.
- **Reproducible** — every run emits the generating script and editable vector outputs, so a
  result can be regenerated and audited.
- **Composable** — skills reuse each other (e.g. [amplicon-analysis](amplicon-analysis)
  renders through [scientific-data-viz](scientific-data-viz)).
- **Effortless** — tools are built to be **low-friction**: one-command CLIs, sensible defaults, and
  standard IO formats, so users adopt them without burden.

---

[← Home](Home)
