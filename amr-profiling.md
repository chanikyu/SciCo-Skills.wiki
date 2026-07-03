# 🛡️ amr-profiling

🌐 **English** · [한국어](amr-profiling-ko) · [日本語](amr-profiling-ja) · [中文](amr-profiling-zh) · [Español](amr-profiling-es)

Screen one or more **assembled bacterial genomes** for **AMR genes, virulence factors, and
plasmid replicons** — via **AMRFinderPlus** and **abricate**. Input is a contigs FASTA or a
folder of them (batch). Same design as the other SciCo skills: conda-managed tools, structured
output + logs, honest calls.

> Input is an **assembly** — only have reads? Assemble first with
> [genome-analysis](genome-analysis), then screen.

## 🤖 Use it in Claude

> *"Screen these assemblies for AMR, virulence, and plasmids."*
>
> *"amr-profiling on this genome — AMRFinderPlus with --organism Escherichia"*

## What it runs

| Target | Tool | Database |
|---|---|---|
| **AMR** (primary) | AMRFinderPlus | NCBI AMR (`amrfinder -u` / `--amrfinder-db`) |
| **AMR** (secondary) | abricate | CARD / ResFinder (bundled) |
| **Virulence** | abricate | VFDB (bundled) |
| **Plasmid replicons** | abricate | PlasmidFinder (bundled) |

Batch runs get an abricate **presence/absence summary** across genomes per database.

## Example output

Example screen of 12 isolates (**simulated demo data**) — **A** resistome: AMR gene presence/absence
grouped and colored by antibiotic class; **B** virulence factors and plasmid replicons. Shade = %
identity of the hit. Code-rendered by [scientific-data-viz](scientific-data-viz).

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/amr-profiling-example.png" width="96%" alt="amr-profiling result: resistome heatmap by drug class, virulence and plasmid presence"/>
</p>

## ⚠️ Notes

- A gene hit predicts **genotype, not clinical phenotype** — the report says so.
- Database + version and identity/coverage thresholds are always reported.
- AMRFinderPlus needs its DB (`amrfinder -u`, or `--amrfinder-db`); missing → skipped with a note.

## Environment

One conda env, **`scico-amr`** (`ncbi-amrfinderplus`, `abricate`) — created on first use (asks
first). See [Installation](Installation).

---

[← Home](Home)
