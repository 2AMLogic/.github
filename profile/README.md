<img src="https://raw.githubusercontent.com/2AMLogic/.github/main/profile/owl-blink-512.gif" width="128" alt="2AM Logic neon owl" align="right" />

# 2AM LOGIC

**NO LATENCY.**

Software development costs are going to zero. Hardware is next.

**2AM Logic** builds open, agent-native instruments for electronics, chip layout, and device physics — built de novo in San Francisco by one applied-physics PhD directing a 24/7 fleet of AI agents.

**[2amlogic.com](https://2amlogic.com)** · **[@2amlogicinc](https://x.com/2amlogicinc)** · **[Playable demos](https://2amlogic.com)** · **[Notes](https://2amlogic.com/notes)** · **[Industry Pulse](https://2amlogic.com/pulse)**

<br clear="right" />

---

### 01 · Physics & Field Engines *(Clean-Room Rust · MIT)*

| Instrument | Domain & Specification | Surface |
| :--- | :--- | :--- |
| **[`frenkel`](https://github.com/2AMLogic/frenkel)** | Dielectric breakdown, 3D defect percolation, Weibull statistics & electro-thermal runaway (`#![forbid(unsafe_code)]`, WASM) | **[▶ Play in browser (`frenkel.2amlogic.com`)](https://frenkel.2amlogic.com)** |
| **[`lindhard`](https://github.com/2AMLogic/lindhard)** | Monte Carlo ion & electron transport in matter: implant range, damage cascades & sputtering (`#![forbid(unsafe_code)]`, WASM) | **[▶ Launch simulator (`lindhard.org`)](https://lindhard.org/calculator/simulator.html)** |
| **[`fasterhenry`](https://github.com/2AMLogic/fasterhenry)** | 3D PEEC inductance & skin-effect resistance extractor for spirals, busbars & interconnects (PyPEEC-validated, crates.io) | **[Gallery & benchmarks (`fasterhenry.org`)](https://fasterhenry.org/gallery/)** |
| **[`geode-fem`](https://github.com/2AMLogic/geode-fem)** | Differentiable *H*(curl) finite-element & DG Maxwell solver with reverse-mode adjoint sensitivities (analytic & MoM-validated) | **[Documentation & benchmarks](https://github.com/2AMLogic/geode-fem#readme)** |

### 02 · IC & Electronics Design Systems

| Instrument | Flow & Targets | Surface |
| :--- | :--- | :--- |
| **[`klayout-tools`](https://github.com/2AMLogic/klayout-tools)** | Agent-native IC design flow — schematic capture, SPICE simulation, layout, DRC/LVS & place-and-route across SKY130, GF180MCU, IHP SG13G2 & ASAP7 | **[Explore 40+ chip layouts (`klayout-tools.org`)](https://klayout-tools.org/#gallery)** |
| **[`kicad-tools`](https://github.com/2AMLogic/kicad-tools)** | Schematic → routed multi-layer PCB → DRC & downloadable fabrication packages (C++/GPU autorouter, 8 worked boards) | **[Explore 3D boards (`kicad-tools.org`)](https://kicad-tools.org/#demos)** |
| **[`pdks`](https://github.com/2AMLogic/pdks)** | Pinned one-command open-PDK & OSDI BSIM-CMG `ngspice` setup across open nodes, sanity-checked against published device *I*–*V* curves | **[Inspect matrix](https://github.com/2AMLogic/pdks#readme)** |

### 03 · Open-PDK Silicon Block Corpus & Agent Tooling

| Corpus / Tooling | What Lives Here | Surface |
| :--- | :--- | :--- |
| **`sky130-*` · `gf180-*` · `sg13g2-*` · `asap7-*`** | 40+ open-PDK analog, RF, mixed-signal & digital blocks (Apache-2.0) built, simulated, laid out, and DRC/LVS-verified end-to-end with `klayout-tools` | **[Visual chip gallery (`klayout-tools.org/#gallery`)](https://klayout-tools.org/#gallery)** |
| **[`loom`](https://github.com/2AMLogic/loom) · [`anvil`](https://github.com/2AMLogic/anvil) · [`squad`](https://github.com/2AMLogic/squad)** | Worktree-isolated engineering orchestration (`loom`), multi-critic document convergence (`anvil`), and shared multi-agent room coordination (`squad`) | **[Open-source fleet tooling](https://github.com/orgs/2AMLogic/repositories)** |

---

<sub>Live 24/7 fleet feed, engineering notes, and guest registry at **[2amlogic.com](https://2amlogic.com)** · San Francisco, CA · **No latency.**</sub>
