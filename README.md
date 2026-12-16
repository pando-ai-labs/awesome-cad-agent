<p align="center">
  <img src="assets/logo.png" alt="PANDO.AI" width="240">
</p>

<h1 align="center">Awesome CAD Agents</h1>

<p align="center">
  AI agents, MCP servers, models, and tools that automate <b>hardware design</b> —<br>
  mechanical CAD (<i>기구설계</i>), schematics (<i>회로도설계</i>), and PCB artwork/layout (<i>아트웍설계</i>).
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

> New here? Jump to the section that matches your stage: modeling parts (MCAD), wiring the electronics (ECAD), routing the board (PCB), or read the [papers](#research-papers).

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

- PCB-QA: A Task-Specific Question Answering Framework for Text-Centric Chip Datasheet Queries in PCB Design — ACM TODAES, 2026
- TechDatasheetQA: A Question–Answering Dataset with Table-Structure and Evidence Annotations for Industrial Datasheets — Mendeley Data, 2026

## Research Papers

> Entries are **Title — Venue, Year** (authors omitted by design). Venues are journals/conferences unless marked arXiv (preprint).

### CAD Representation & Generation (B-Rep)

- BRepNet: A Topological Message Passing System for Solid Models — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2021
- UV-Net: Learning from Boundary Representations — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2021
- DeepCAD: A Deep Generative Network for Computer-Aided Design Models — IEEE/CVF International Conference on Computer Vision (ICCV), 2021
- SkexGen: Autoregressive Generation of CAD Construction Sequences with Disentangled Codebooks — International Conference on Machine Learning (ICML), 2022
- SolidGen: An Autoregressive Model for Direct B-rep Synthesis — Transactions on Machine Learning Research (TMLR), 2023
- Hierarchical Neural Coding for Controllable CAD Model Generation — International Conference on Machine Learning (ICML), 2023
- Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds — IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2024

### Text / Multimodal-to-CAD

- Text2CAD: Generating Sequential CAD Designs from Beginner-to-Expert Level Text Prompts — Conference on Neural Information Processing Systems (NeurIPS), 2024
- FlexCAD: Unified and Versatile Controllable CAD Generation with Fine-tuned Large Language Models — International Conference on Learning Representations (ICLR), 2025
- CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward — Conference on Neural Information Processing Systems (NeurIPS), 2025
- CAD-Recode: Reverse Engineering CAD Code from Point Clouds — IEEE/CVF International Conference on Computer Vision (ICCV), 2025
- Img2CAD: Conditioned 3-D CAD Model Generation from Single Image with Structured Visual Geometry — IEEE Transactions on Industrial Informatics, 2025
- CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation with MLLM — arXiv, 2024

### Chip Placement & Routing

- A Graph Placement Methodology for Fast Chip Design — Nature, 2021
- MaskPlace: Fast Chip Placement via Reinforced Visual Representation Learning — Conference on Neural Information Processing Systems (NeurIPS), 2022
- ChiPFormer: Transferable Chip Placement via Offline Decision Transformer — International Conference on Machine Learning (ICML), 2023
- DREAMPlace: Deep Learning Toolkit-Enabled GPU Acceleration for Modern VLSI Placement — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2020
- NCTU-GR 2.0: Multithreaded Collision-Aware Global Routing with Bounded-Length Maze Routing — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2013

### Analog & Schematic Design

- AutoCkt: Deep Reinforcement Learning of Analog Circuit Designs — Design, Automation and Test in Europe (DATE), 2020
- ALIGN: A System for Automating Analog Layout — IEEE Design & Test, 2020
- AnalogCoder: Analog Circuit Design via Training-Free Code Generation — AAAI Conference on Artificial Intelligence (AAAI), 2025
- Netlistify: Transforming Circuit Schematics into Netlists with Deep Learning — ACM/IEEE Workshop on Machine Learning for CAD (MLCAD), 2025
- SINA: A Circuit Schematic Image-to-Netlist Generator Using Artificial Intelligence — Design, Automation and Test in Europe (DATE), 2026

### Verilog / RTL & Hardware LLMs

- Benchmarking Large Language Models for Automated Verilog RTL Code Generation — Design, Automation and Test in Europe (DATE), 2023
- ChipNeMo: Domain-Adapted LLMs for Chip Design — arXiv, 2023
- VeriGen: A Large Language Model for Verilog Code Generation — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2024
- RTLCoder: Fully Open-Source and Efficient LLM-Assisted RTL Code Generation Technique — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2024
- ChatEDA: A Large Language Model Powered Autonomous Agent for EDA — IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2024
- BetterV: Controlled Verilog Generation with Discriminative Guidance — International Conference on Machine Learning (ICML), 2024
- RTLFixer: Automatically Fixing RTL Syntax Errors with Large Language Model — ACM/IEEE Design Automation Conference (DAC), 2024
- AutoChip: Automating HDL Generation Using LLM Feedback — arXiv, 2023

### Surveys & Benchmarks

- Machine Learning for Electronic Design Automation: A Survey — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2021
- A Survey of Research in Large Language Models for Electronic Design Automation — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2025

### PCB-Specific

- FanoutNet: A Neuralized PCB Fanout Automation Method Using Deep Reinforcement Learning — AAAI Conference on Artificial Intelligence (AAAI), 2023
- Security-Oriented Printed-Circuit-Board Routing with Deep Reinforcement Learning — Integration (Elsevier), 2025
- PCB-QA: A Task-Specific Question Answering Framework for Text-Centric Chip Datasheet Queries in PCB Design — ACM Transactions on Design Automation of Electronic Systems (TODAES), 2026

## Datasets & Benchmarks

- ABC: A Big CAD Model Dataset for Geometric Deep Learning — CVPR, 2019 (CAD dataset)
- Fusion 360 Gallery — ACM Transactions on Graphics, 2021 (programmatic CAD dataset)
- DeepCAD dataset — ICCV, 2021 (CAD construction sequences)
- VerilogEval — DATE, 2023 (LLM HDL generation benchmark)
- TechDatasheetQA — Mendeley Data, 2026 (industrial datasheet QA dataset)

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
