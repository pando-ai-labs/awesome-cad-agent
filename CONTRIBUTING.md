# Contributing to Awesome CAD Agents

Thanks for helping keep this list sharp and accurate! This repository tracks **AI agents, funded startups, MCP servers, benchmarks, and open-source tools** automating physical hardware design: **Schematics (ECAD), PCB Artwork, and Mechanical CAD (MCAD)**.

## Sections

- **Funded AI Hardware & CAD Startups**: ECAD (Schematics & PCB Artwork) · MCAD
- **Live Benchmarks**: EEBench · PCBBench · CADAgentBench
- **AI Agents & MCP Servers**: Schematic & PCB MCPs · MCAD MCPs · Open-Source Agents & Generative CAD
- **Open-Source CAD & EDA Stack**: ECAD · PCB Artwork & CI · Mechanical CAD
- **Verification & Simulation**: Headless ERC/DRC, SPICE, and FEM solvers
- **File Formats & Plumbing**: File formats table · Datasheets, component libraries & sourcing APIs
- **Research Papers & Datasets**: PCB & Schematic · Text/Multimodal-to-CAD · B-Rep Foundations · Datasets

## Entry Formats

**Tools / MCP servers:**

```markdown
- <img src="https://github.com/<org>.png?size=40" width="16" valign="middle">&nbsp; [Name](https://link) - One short, factual sentence (no hype, no emoji).
```

**Funded startups (table row):**

- Must include a **verifiable public source** (TechCrunch, press release, official blog) in the PR description for funding round and amount.
- Clearly mark domain coverage (`✅` Core · `⚠️` Partial · `❌` Not covered · `🗓️` Roadmap).

**Papers:**

```markdown
- [Paper Title](https://pdf-or-doi-url) — **Venue, Year** · One-line method takeaway.
```

- Authors are intentionally omitted for scannability.
- Prefer peer-reviewed venues (CVPR, ICCV, ICML, NeurIPS, ICLR, DATE, MLCAD, AAAI, TODAES, TMLR, etc.); mark preprints as `arXiv`.

## What Does NOT Belong Here

- Dead or archived repositories (no activity in 12+ months unless foundational)
- Silicon / VLSI / Verilog / RTL-only tools (out of scope — we focus on board-level & mechanical hardware)
- Unverified funding rumors or pure marketing hype
- Duplicate entries across sections

## Quality Bar

- Every link must resolve to the canonical source (checked automatically by GitHub Actions).
- Keep entries alphabetical within each list section.
- Keep descriptions factual and concise — no superlatives like "best" or "revolutionary".

## Reporting Issues

Found a broken link, outdated funding round, new benchmark score, or missing MCP server? Open an issue or PR with the section name and source link.
