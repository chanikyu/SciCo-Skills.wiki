# 🔬 设计理念

[English](Design-philosophy) · [한국어](Design-philosophy-ko) · [日本語](Design-philosophy-ja) · 🌐 **中文** · [Español](Design-philosophy-es)

整套技能所共享的原则。

- **精确而非近似** —— 数据图表由代码渲染，数值绝不由图像模型伪造。
- **诚实的统计** —— 完整标注所用检验方法（例如 "Mann–Whitney U test, U = 41.0,
  P = 0.003"）；应用多重比较校正；不凭空捏造。
- **可复现** —— 每次运行都输出生成用脚本和可编辑的矢量结果，因此结果可以被重新生成和审核。
- **可组合** —— 技能之间相互复用（例如 [amplicon-analysis](amplicon-analysis-zh)
  通过 [scientific-data-viz](scientific-data-viz-zh) 渲染）。
- **省心易用** —— 工具设计为**低摩擦**：单条命令的 CLI、合理的默认值以及标准的 IO 格式，用户无需负担即可上手。

---

[← 主页](Home-zh)
