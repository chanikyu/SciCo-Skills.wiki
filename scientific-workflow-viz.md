# 🧫 scientific-workflow-viz

🌐 **English** · [한국어](scientific-workflow-viz-ko) · [日本語](scientific-workflow-viz-ja) · [中文](scientific-workflow-viz-zh) · [Español](scientific-workflow-viz-es)

Draw a high-quality, **BioRender-style** scientific illustration — a workflow, pipeline, mechanism,
comparison, timeline, or multi-panel infographic — **directly in the VectorCraft desktop app**.
You get **three files: PDF, SVG and PNG**, with real text labels (nothing to re-type afterwards).

> **Requires [VectorCraft](https://getartcraft.com/apps/vectorcraft)** — an open-source desktop
> vector editor ([source](https://github.com/storytold/vectorcraft)). Install it first; if it is
> missing, the skill stops and asks you to install it.

> The *concept-figure* sibling of [scientific-data-viz](scientific-data-viz): use this for
> schematics/diagrams (no data behind them); use `scientific-data-viz` to plot real data.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/scientific-workflow-viz-example.png" width="92%" alt="Example figure drawn in VectorCraft by scientific-workflow-viz — a four-stage shotgun-metagenomics workflow"/>
</p>

<p align="center"><sub>Example output — the shotgun-analysis pipeline, drawn in VectorCraft by this skill.</sub></p>

## 🤖 Use it in Claude

**Describe the method or process** you want to visualize — Claude designs the figure, draws it
in VectorCraft, and hands you the PDF, SVG and PNG. For example, just say:

> *"Make a BioRender-style workflow figure for this pipeline."*

The steps below are the method Claude follows.

## The 5-step process

1. **Analyze the content** — key entities, steps/relationships, single main message.
2. **Decide the design** — linear pipeline · multi-panel · comparison · stacked levels ·
   cycle/loop · mechanism/network · hybrid (panel count follows the content — never forced to 3).
3. **Set the components** — the concrete blocks and how they connect.
4. **Choose the illustrations** — icons / mini-diagrams grounded in the real method.
5. **Draw it in VectorCraft** — build it in the app, export, look at the render, fix what is
   wrong, and deliver **PDF + SVG + PNG**.

**House style:** flat scientific icons, white background, dark-grey text, soft color-coded
sections with rounded borders / colored header bars, clear arrows, default 16:9.

**Illustration quality:** stage tabs and saturated header bands, outlined two-tone icons, tool
names in chips, large bold type, panels filled with content — measured against the workflow
figures on this wiki.

**Arrows:** one thin dark-grey arrow style, one global reading direction, strictly horizontal
or vertical, each box drawn exactly once.

## Requirement: VectorCraft

1. Install the desktop app from **<https://getartcraft.com/apps/vectorcraft>**.
2. That is all — Claude starts its own VectorCraft window through the app's local control
   server and sends drawing commands with the bundled `vectorcraft_control.py`
   (standard library only, no install). It never attaches to a VectorCraft you already have open.

---

[← Home](Home)
