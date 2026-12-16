<p align="center">
  <img src="assets/logo.png" alt="PANDO.AI" width="240">
</p>

<h1 align="center">Awesome CAD Agents</h1>

<p align="center">
  AI agents, MCP servers, models, and tools that automate <b>hardware design</b> —<br>
  mechanical CAD, schematics, and PCB artwork/layout.
</p>

<p align="center">
  Maintained by <a href="https://pando.co.kr">PANDO.AI</a> — building AI agents that automate end-to-end hardware design.
</p>

---

## Why this list?

Most "awesome CAD" lists are either **paper dumps** or **mechanical-only**. This one is different:

- Covers the **full hardware design chain**: MCAD → ECAD/schematic → PCB layout
- Focuses on **tools and agents you can actually run**, plus the **research** behind them
- Also maps the **file formats, BOM, and datasheet** plumbing that real automation depends on
- **Opinionated and maintained** — quality over quantity, open to community PRs

> New here? Jump to the section that matches your stage: modeling parts (MCAD), wiring the electronics (ECAD), routing the board (PCB), see [how good agents are today](#benchmarks-how-good-are-agents-today), or read the [papers](#research-papers).

## Contents

- [Software & Tools](#software--tools)
  - [Mechanical CAD (MCAD)](#mechanical-cad-mcad)
  - [ECAD & PCB (EDA)](#ecad--pcb-eda)
  - [PCB Automation & Manufacturing](#pcb-automation--manufacturing)
  - [Text-to-CAD / Generative](#text-to-cad--generative)
  - [AI Agents & MCP Servers](#ai-agents--mcp-servers)
  - [Chip Design (RTL-to-GDS)](#chip-design-rtl-to-gds)
- [File Formats & Extensions](#file-formats--extensions)
- [BOM (Bill of Materials)](#bom-bill-of-materials)
- [Datasheets & Component Data](#datasheets--component-data)
- [Benchmarks: How Good Are Agents Today?](#benchmarks-how-good-are-agents-today)
  - [Mechanical Design — CADAgentBench](#mechanical-design--cadagentbench)
  - [Circuit & Electrical Engineering — EEBench](#circuit--electrical-engineering--eebench)
  - [PCB Design & Routing — PCBBench](#pcb-design--routing--pcbbench)
- [Research Papers](#research-papers)
  - [CAD Representation & Generation (B-Rep)](#cad-representation--generation-b-rep)
  - [Text / Multimodal-to-CAD](#text--multimodal-to-cad)
  - [Chip Placement & Routing](#chip-placement--routing)
  - [Analog & Schematic Design](#analog--schematic-design)
  - [Verilog / RTL & Hardware LLMs](#verilog--rtl--hardware-llms)
  - [Surveys & Benchmarks](#surveys--benchmarks)
  - [PCB-Specific](#pcb-specific)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Contributing](#contributing)
- [License](#license)

## Software & Tools

### Mechanical CAD (MCAD)

- [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Free and open-source multiplatform 3D parametric modeler, fully scriptable in Python.
- [CadQuery](https://github.com/CadQuery/cadquery) - Python parametric CAD scripting framework built on OCCT.
- [build123d](https://github.com/gumyr/build123d) - Pythonic, code-first parametric CAD library.
- [OpenSCAD](https://github.com/openscad/openscad) - The programmers' solid 3D CAD modeler.

### ECAD & PCB (EDA)

- [KiCad](https://github.com/KiCad/kicad-source-mirror) - Open-source EDA suite for schematics and PCB design (development happens on GitLab).
- [LibrePCB](https://github.com/LibrePCB/LibrePCB) - Powerful, intuitive open-source EDA suite for schematics and PCBs.
- [Horizon EDA](https://github.com/horizon-eda/horizon) - Free, open-source EDA package with a modern data model.
- [atopile](https://github.com/atopile/atopile) - Design circuit boards with code — version control, validation, and reuse for electronics.
- [tscircuit](https://github.com/tscircuit/tscircuit) - Create real electronics with TypeScript and React.
- [SKiDL](https://github.com/devbisme/skidl) - Design electronic circuits using Python.

### PCB Automation & Manufacturing

- [FreeRouting](https://github.com/freerouting/freerouting) - Advanced automatic PCB router.
- [pcb-tools](https://github.com/curtacircuitos/pcb-tools) - Python tools for working with PCB data (Gerber, Excellon, NC files).
- [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom) - Interactive HTML BOM plugin for KiCad, EasyEDA, Eagle, Fusion360, and Allegro.
- [KiBot](https://github.com/INTI-CMNB/KiBot) - KiCad automation utility: build Gerbers, drills, BOM, and reports from CI.

### Text-to-CAD / Generative

- [CADAM](https://github.com/Adam-CAD/CADAM) - Open-source text-to-CAD web application: generate CAD models from natural language.
- [Amagine3D](https://github.com/amagine-ai/Amagine3D) - From hardware requirements to editable 3D designs.
- [Multi-Agent CAD (MAC)](https://github.com/Pan-Chera/Multi-Agent-CAD) - Decoupled multi-agent framework for text-to-CAD generation.
- [Zoo](https://zoo.dev) - Text-to-CAD API and modeling app (KittyCAD).

### AI Agents & MCP Servers

- [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - Model Context Protocol server that lets LLMs drive KiCad for PCB design.
- [freecad-ai](https://github.com/ghbalf/freecad-ai) - AI-powered assistant workbench for FreeCAD (natural language → 3D models).
- [awesome-cad-agent (mlightcad)](https://github.com/mlightcad/awesome-cad-agent) - Related curated list of open-source CAD MCP servers, agents, and skills.

### Chip Design (RTL-to-GDS)

- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) - Unified open-source RTL-to-GDS flow for digital chip design.

## File Formats & Extensions

The formats an automation agent actually has to read and write.

| Purpose | Format | Extensions | Notes |
|---|---|---|---|
| 3D CAD exchange | STEP | `.step` `.stp` | ISO 10303; the de-facto neutral CAD format |
| 3D CAD exchange | IGES | `.igs` `.iges` | Legacy neutral format |
| 3D CAD kernel | Parasolid | `.x_t` `.x_b` | Siemens Parasolid |
| 3D mesh | STL | `.stl` | 3D printing; triangles only |
| 3D mesh | OBJ | `.obj` | Mesh with optional materials |
| 3D printing | 3MF | `.3mf` | Modern, metadata-rich print format |
| 2D/3D drawing | DXF / DWG | `.dxf` `.dwg` | Drawing exchange (DXF is open) |
| IC layout | GDSII | `.gds` `.gds2` | Standard IC mask layout |
| IC layout | OASIS | `.oas` | Compact successor to GDSII (SEMI P39) |
| IC physical | LEF / DEF | `.lef` `.def` | Library exchange / design exchange |
| Circuit netlist | SPICE | `.cir` `.sp` `.spice` | Analog/mixed-signal simulation |
| Schematic/PCB | KiCad | `.kicad_sch` `.kicad_pcb` `.kicad_sym` `.kicad_mod` | KiCad project files |
| Schematic/PCB | Eagle | `.sch` `.brd` | Autodesk Eagle |
| Schematic/PCB | Altium | `.SchDoc` `.PcbDoc` | Altium Designer |
| PCB fabrication | Gerber (RS-274X) | `.gbr` `.gtl` `.gbl` `.gto` `.gbo` `.gts` `.gbs` | Copper, silk, mask, paste layers |
| PCB drilling | Excellon | `.drl` `.nc` `.xln` | Drill/hole data |
| PCB manufacturing | ODB++ | `.tgz` (ODB bundle) | CAM data from EDA tools |
| PCB manufacturing | IPC-2581 | `.xml` / `.cvg` | Open, single-file manufacturing data |
| PCB ↔ MCAD | IDF | `.emn` `.emp` | Board outline/placement exchange |
| Bill of materials | BOM | `.csv` `.xlsx` | Component list (see BOM section) |
| CNC / 3D print | G-code | `.gcode` `.nc` | Toolpath output |

## BOM (Bill of Materials)

Generating, sourcing, and validating the component list is half the work of a real design.

**Standards & specs**

- [IPC-1752A](https://www.ipc.org/) - Standard for BOM/data exchange between design and manufacturing.
- [IPC-2581](https://www.ipc2581.com/) - Open PCB manufacturing data format that carries BOM and netlist.

**Tools**

- [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom) - Interactive, visual BOM to hand-assemble and check boards.
- [KiBot](https://github.com/INTI-CMNB/KiBot) - Generate BOM plus Gerbers/drills in an automated, repeatable way.
- KiCad CLI (`kicad-cli sch export bom`) - Headless, scriptable BOM export from a schematic.
- [Octopart](https://octopart.com) - Parts search, pricing, and availability for sourcing a BOM.

## Datasheets & Component Data

Reading datasheets and mapping pins/footprints is where agents usually break — here's the supporting material.

**Tools & data sources**

- [KiCad symbol libraries](https://github.com/KiCad/kicad-symbols) - Official KiCad schematic symbols.
- [KiCad footprint libraries](https://github.com/KiCad/kicad-footprints) - Official KiCad PCB footprints.
- [Octopart](https://octopart.com) - Aggregated part data, datasheets, and stock across distributors.
- [SnapEDA](https://www.snapeda.com) - CAD models, symbols, and footprints for millions of parts.
- [Ultra Librarian](https://www.ultralibrarian.com) - Free CAD libraries generated from manufacturer data.
- [Digi-Key API](https://www.digikey.com/en/resources/api-solutions) - Programmatic part search, pricing, and datasheets.
- [Mouser API](https://www.mouser.com/api-hub/) - Distributor API for parts and datasheets.

**Research & datasets**

- [PCB-QA: A Task-Specific Question Answering Framework for Text-Centric Chip Datasheet Queries in PCB Design](https://dl.acm.org/doi/pdf/10.1145/3811922) — ACM TODAES, 2026
- [TechDatasheetQA: A Question–Answering Dataset with Table-Structure and Evidence Annotations for Industrial Datasheets](https://data.mendeley.com/) — Mendeley Data, 2026

## Benchmarks: How Good Are Agents Today?

Hardware automation has three testable skills: **model the part** (mechanical), **get the circuit right** (electrical), and **lay out a working board** (PCB + routing). The tables below are curated from the public leaderboards on **2026-12-14** — open the **[interactive, sortable version](https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html)** to compare cost and time at a glance.

> Snapshot, not gospel. These are public pilots; scores move as models and tasks change. Always check the source links.

### Mechanical Design — CADAgentBench

[CADAgentBench](https://cadagentbench.github.io/) · [Paper (PDF)](https://arxiv.org/pdf/2612.06015) — **200 tasks**: 100 *Reconstruction* (rebuild a solid from 2D drawings → scored on exact **Mass** and rendered **Visual** match) + 100 *Design* (optimize a load-bearing part under **FEM** load → **feasible %** and lightweighting **reward**).

| Model | Overall % | Recon solved % | Mass | Visual | Design feasible % | Reward | Time (min) | Cost/task |
|---|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | 75.0 | 89.0 | 0.918 | 0.916 | 61.0 | 1.082 | 60.9 | — |
| GPT-6.1 Sol | 73.0 | 76.0 | 0.995 | 0.961 | 70.0 | 1.054 | 26.4 | — |
| Claude Opus 5.5 | 63.0 | 65.0 | 0.980 | 0.922 | 61.0 | 0.994 | 44.1 | — |
| GPT-6.1 Terra | 62.0 | 62.0 | 0.930 | 0.886 | 62.0 | 0.738 | 21.6 | $0.38 |
| Gemini 3.8 Flash | 51.0 | 47.0 | 0.759 | 0.755 | 55.0 | 0.619 | 53.3 | — |
| DeepSeek V4.1 Flash | 34.0 | 20.0 | 0.211 | 0.210 | 48.0 | 0.509 | 67.8 | — |
| Claude Sonnet 5.5 | 26.5 | 30.0 | 0.673 | 0.689 | 23.0 | 0.322 | 38.1 | — |
| Qwen3.8-27B | 13.5 | 6.0 | 0.181 | 0.220 | 21.0 | 0.247 | 84.1 | — |
| GLM-5.3-Flash | 11.0 | 11.0 | 0.208 | 0.263 | 11.0 | 0.124 | 81.5 | — |
| Claude Haiku 4.5 | 0.5 | 1.0 | 0.100 | 0.139 | 0.0 | 0.000 | 22.7 | — |

<sub>† DeepSeek V4-Pro (text-only, Design track only): feasible 21.0, reward 0.225, 90.8 min. Costs are not published for most entries (—).</sub>

### Circuit & Electrical Engineering — EEBench

[EEBench](https://www.eebench.org/) by atopile · [Methodology](https://www.eebench.org/methodology.html) — **13 physics-graded EE questions**; score = % answered correctly, with API cost and wall-clock time per attempt.

| Model | Score % | Cost/task | Time (min) | Output tokens |
|---|---|---|---|---|
| Gemini 4 Carbon | 83.9 | $6.11 | 49.8 | 124,587 |
| Gemini 4 Neon | 79.2 | $2.02 | 11.3 | 64,820 |
| Claude Fable 5.2 | 77.3 | $8.87 | 29.5 | 139,765 |
| Claude Opus 5.5 | 75.0 | $2.37 | 13.4 | 65,077 |
| GPT-6.2 Astra | 74.6 | $2.31 | 9.3 | 21,271 |
| GPT-6.3 Astra | 73.4 | $1.99 | 4.9 | 13,575 |
| Gemini 4 Hydrogen | 69.8 | $1.92 | 9.6 | 71,280 |
| GPT-6 Astra | 69.3 | $0.83 | 1.8 | 5,967 |
| Claude Opus 5.5 (high) | 68.9 | $0.65 | 4.1 | 20,320 |
| Claude Sonnet 5.5 | 67.2 | $0.83 | 7.6 | 44,780 |
| GPT-6.1 Sol | 63.6 | $0.30 | 5.3 | 17,181 |

### PCB Design & Routing — PCBBench

[PCBBench](https://pcbbench.org/) · [Methodology](https://pcbbench.org/methodology) — **120 tasks / 10 suites**: Reasoning 24 · Datasheet 12 · Component selection 12 · Symbols/footprints 12 · Schematic 12 · Design review 16 · ECO 8 · **Placement & routing 12** · End-to-end board 6 · Debug 6. Pass = passes electrical checks (**ERC** = 회로 규칙 검사, **DRC** = 기판 설계 규칙 검사).

| Model | Pass rate % | Tasks passed | Cost/task | Cost/solved |
|---|---|---|---|---|
| Claude Opus 5.5 | 89.2 | 107 / 120 | $1.93 | $2.16 |
| GPT-6 Astra | 86.7 | 104 / 120 | — | — |
| GPT-6.1 Sol | 85.8 | 103 / 120 | — | — |
| Claude Sonnet 5.5 | 81.7 | 98 / 120 | $1.68 | $2.06 |
| GPT-6 Sol | 80.8 | 97 / 120 | — | — |
| GPT-5.6 Sol | 79.2 | 95 / 120 | — | — |
| GPT-6.1 Terra | 75.8 | 91 / 120 | — | — |
| GPT-6 Luna | 72.5 | 87 / 120 | — | — |
| Gemini 3.8 Flash · Antigravity High † | 70.3 | 83 / 118 † | $0.95 | $1.35 |
| DeepSeek V4.1 Flash | 65.0 | 78 / 120 | $0.07 | $0.10 |

<sub>† Partial public run (fewer tasks) — not directly comparable to full 120-task passes. Season 1 rankings are not yet published; these are pilot results.</sub>

**Reading the numbers**
- **Mass / Visual** — exact-mass ratio and rendered-view similarity vs. the reference solid (0–1).
- **FEM feasible** — passes stress checks under visible *and* held-out 10% overloads; **Reward** favors lighter parts.
- **Pass rate** — fraction of tasks passing electrical checks (ERC/DRC, netlist, etc.).
- **Cost/task vs cost/solved** — average spend per attempt vs per *solved* attempt (USD, list-price equivalent).
- **†** — partial run (fewer tasks), not directly comparable.

## Research Papers

> Entries are **Title — Venue, Year** (authors omitted by design). Titles link to a PDF or DOI; venues are journals/conferences unless marked arXiv (preprint).

### CAD Representation & Generation (B-Rep)

- [BRepNet: A Topological Message Passing System for Solid Models](https://arxiv.org/pdf/2104.00706) — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2021
- [UV-Net: Learning from Boundary Representations](https://arxiv.org/pdf/2006.10211) — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2021
- [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://arxiv.org/pdf/2105.09492) — IEEE/CVF International Conference on Computer Vision (ICCV), 2021
- [SkexGen: Autoregressive Generation of CAD Construction Sequences with Disentangled Codebooks](https://arxiv.org/pdf/2207.04632) — International Conference on Machine Learning (ICML), 2022
- [SolidGen: An Autoregressive Model for Direct B-rep Synthesis](https://arxiv.org/pdf/2203.13944) — Transactions on Machine Learning Research (TMLR), 2023
- [Hierarchical Neural Coding for Controllable CAD Model Generation](https://arxiv.org/pdf/2307.00149) — International Conference on Machine Learning (ICML), 2023
- [Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds](https://arxiv.org/pdf/2312.04962) — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2024

### Text / Multimodal-to-CAD

- [Text2CAD: Generating Sequential CAD Designs from Beginner-to-Expert Level Text Prompts](https://proceedings.neurips.cc/paper_files/paper/2024/file/0e5b96f97c1813bb75f6c28532c2ecc7-Paper-Conference.pdf) — Conference on Neural Information Processing Systems (NeurIPS), 2024
- [FlexCAD: Unified and Versatile Controllable CAD Generation with Fine-tuned Large Language Models](https://arxiv.org/pdf/2411.05823) — International Conference on Learning Representations (ICLR), 2025
- [CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward](https://arxiv.org/pdf/2505.19713) — Conference on Neural Information Processing Systems (NeurIPS), 2025
- [CAD-Recode: Reverse Engineering CAD Code from Point Clouds](https://arxiv.org/pdf/2412.14042) — IEEE/CVF International Conference on Computer Vision (ICCV), 2025
- [Img2CAD: Conditioned 3-D CAD Model Generation from Single Image with Structured Visual Geometry](https://arxiv.org/pdf/2410.03417) — IEEE Transactions on Industrial Informatics, 2025
- [CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation with MLLM](https://arxiv.org/pdf/2411.04954) — arXiv, 2024

### Chip Placement & Routing

- [A Graph Placement Methodology for Fast Chip Design](https://doi.org/10.1038/s41586-021-03544-w) — Nature, 2021
- [MaskPlace: Fast Chip Placement via Reinforced Visual Representation Learning](https://arxiv.org/pdf/2211.13382) — Conference on Neural Information Processing Systems (NeurIPS), 2022
- [ChiPFormer: Transferable Chip Placement via Offline Decision Transformer](https://arxiv.org/pdf/2306.14744) — International Conference on Machine Learning (ICML), 2023
- [DREAMPlace: Deep Learning Toolkit-Enabled GPU Acceleration for Modern VLSI Placement](https://doi.org/10.1109/tcad.2020.3003843) — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2020
- [NCTU-GR 2.0: Multithreaded Collision-Aware Global Routing with Bounded-Length Maze Routing](https://doi.org/10.1109/tcad.2012.2235124) — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2013

### Analog & Schematic Design

- [AutoCkt: Deep Reinforcement Learning of Analog Circuit Designs](https://arxiv.org/pdf/2001.01808) — Design, Automation and Test in Europe (DATE), 2020
- [ALIGN: A System for Automating Analog Layout](https://arxiv.org/pdf/2008.10682) — IEEE Design & Test, 2020
- [AnalogCoder: Analog Circuit Design via Training-Free Code Generation](https://ojs.aaai.org/index.php/AAAI/article/download/32016/34171) — AAAI Conference on Artificial Intelligence (AAAI), 2025
- [Netlistify: Transforming Circuit Schematics into Netlists with Deep Learning](https://doi.org/10.1109/mlcad65511.2025.11189145) — ACM/IEEE Workshop on Machine Learning for CAD (MLCAD), 2025
- [SINA: A Circuit Schematic Image-to-Netlist Generator Using Artificial Intelligence](https://arxiv.org/pdf/2601.22114) — Design, Automation and Test in Europe (DATE), 2026

### Verilog / RTL & Hardware LLMs

- [Benchmarking Large Language Models for Automated Verilog RTL Code Generation](https://arxiv.org/pdf/2212.11140) — Design, Automation and Test in Europe (DATE), 2023
- [ChipNeMo: Domain-Adapted LLMs for Chip Design](https://arxiv.org/pdf/2311.00176) — arXiv, 2023
- [VeriGen: A Large Language Model for Verilog Code Generation](https://arxiv.org/pdf/2308.00708) — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2024
- [RTLCoder: Fully Open-Source and Efficient LLM-Assisted RTL Code Generation Technique](https://doi.org/10.1109/tcad.2024.3483089) — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2024
- [ChatEDA: A Large Language Model Powered Autonomous Agent for EDA](https://arxiv.org/pdf/2308.10204) — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2024
- [BetterV: Controlled Verilog Generation with Discriminative Guidance](https://raw.githubusercontent.com/mlresearch/v235/main/assets/pei24e/pei24e.pdf) — International Conference on Machine Learning (ICML), 2024
- [RTLFixer: Automatically Fixing RTL Syntax Errors with Large Language Model](https://dl.acm.org/doi/pdf/10.1145/3649329.3657353?download=true) — ACM/IEEE Design Automation Conference (DAC), 2024
- [AutoChip: Automating HDL Generation Using LLM Feedback](https://arxiv.org/pdf/2311.04887) — arXiv, 2023

### Surveys & Benchmarks

- [Machine Learning for Electronic Design Automation: A Survey](https://arxiv.org/pdf/2102.03357) — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2021
- [A Survey of Research in Large Language Models for Electronic Design Automation](https://doi.org/10.1145/3715324) — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2025

### PCB-Specific

- [FanoutNet: A Neuralized PCB Fanout Automation Method Using Deep Reinforcement Learning](https://ojs.aaai.org/index.php/AAAI/article/download/26030/25802) — AAAI Conference on Artificial Intelligence (AAAI), 2023
- [Security-Oriented Printed-Circuit-Board Routing with Deep Reinforcement Learning](https://doi.org/10.1016/j.vlsi.2025.102602) — Integration (Elsevier), 2025
- [PCB-QA: A Task-Specific Question Answering Framework for Text-Centric Chip Datasheet Queries in PCB Design](https://dl.acm.org/doi/pdf/10.1145/3811922) — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2026

## Datasets & Benchmarks

- [ABC](https://deep-geometry.github.io/abc-dataset/) — CVPR, 2019 (CAD dataset)
- [Fusion 360 Gallery](https://github.com/AutodeskAILab/Fusion360GalleryDataset) — ACM Transactions on Graphics, 2021 (programmatic CAD dataset)
- [DeepCAD dataset](https://github.com/ChrisWu1997/DeepCAD) — ICCV, 2021 (CAD construction sequences)
- [VerilogEval](https://github.com/NVlabs/verilog-eval) — DATE, 2023 (LLM HDL generation benchmark)
- [TechDatasheetQA](https://data.mendeley.com/) — Mendeley Data, 2026 (industrial datasheet QA dataset)
- [CADAgentBench](https://cadagentbench.github.io/) · [PDF](https://arxiv.org/pdf/2612.06015) — 2026 (end-to-end mechanical engineering agent benchmark)
- [EEBench](https://www.eebench.org/) — atopile (physics-graded electrical-engineering agent benchmark)
- [PCBBench](https://pcbbench.org/) — ProtoFlow (PCB design & routing agent benchmark)

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

- Tools: `- [Name](url) - Short, factual description.`
- Papers: `- Title — Venue, Year` (**no authors**), journals/conferences preferred, mark `arXiv` for preprints.
- Must be **real, working, and relevant** to automating hardware design.
- No spam or pure self-promotion. One line per entry.
- Open a PR with a clear title and the section you're adding to.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, this list is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

---

<p align="center">
  Built with care by <a href="https://pando.co.kr">PANDO.AI</a> · Automating hardware design with AI.
</p>
