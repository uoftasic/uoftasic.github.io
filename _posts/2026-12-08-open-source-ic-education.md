---
title: "Twelve open-source IC courses and the UofT ASIC Workbench"
excerpt: "Our self-paced curriculum at edu.uoftasic.com now has twelve live courses across Core, Analog and Digital tracks, backed by our VS Code EDA workbench."
tags:
  - education
  - open-source
  - tooling
---

The hardest part of undergraduate chip design isn't the theory — it's getting past tool installation, undocumented EDA flows and the gap between textbook circuits and a real GDSII submission. Over the past semester, UofT ASIC built an open, self-paced curriculum at **[edu.uoftasic.com](https://edu.uoftasic.com)** designed to take any student from zero prior hardware experience to a verified silicon tapeout, entirely on open-source tools.

## Twelve live courses (and four more on the roadmap)

The curriculum is split into a shared **Core** ladder plus dedicated **Analog** and **Digital** tracks. Every live module has its own public repository under [github.com/uoftasic](https://github.com/uoftasic) built from our [course template](https://github.com/uoftasic/course-template):

| Course | Track | Status | What you build |
|---|---|---|---|
| [IC101](https://uoftasic.com/ic101/) | Core | Live | Install git, Docker and the open-source EDA workbench with SKY130 |
| [IC102-A](https://uoftasic.com/ic102-a/) / [IC102-D](https://uoftasic.com/ic102-d/) | Core | Live | Set up an analog (Magic/precheck) or digital (Verilog/CI) Tiny Tapeout repository |
| [PCB101](https://uoftasic.com/pcb101/) | Core | Live | Design an order-ready KiCad carrier / Pmod PCB for one of the team's chips |
| [AD101](https://uoftasic.com/ad101/) | Analog | Live | Signals in time and frequency using musical notes, chords and filters |
| [AD102](https://uoftasic.com/ad102/) | Analog | Live | Linear circuits and SKY130 physical resistor/capacitor sizing inside an area budget |
| [AD103](https://uoftasic.com/ad103/) | Analog | Live | Nonlinear circuits: XSchem/ngspice sweeps of SKY130 diodes, MOSFETs and a sized CMOS inverter |
| [AD104-K](https://uoftasic.com/ad104-k/) / [AD104-M](https://uoftasic.com/ad104-m/) | Analog | Live | Custom CMOS inverter layout, DRC/LVS, parasitic delay extraction and 4-cell hand P&R in KLayout (or legacy Magic) |
| AD201 & AD202 | Analog | Planned | Analog signal processing (filters, op-amps) and mixed-signal (ADCs, DACs) |
| [DD101](https://uoftasic.com/dd101/) | Digital | Live | Browser-based digital logic from relays and NAND gates up to a full adder |
| [DD102](https://uoftasic.com/dd102/) | Digital | Live | SystemVerilog RTL, simulation and FPGA bitstreams for a 4-bit adder |
| [DD103](https://uoftasic.com/dd103/) | Digital | Live | Run the same SystemVerilog through FPGA and SKY130 ASIC flows, hardening a 4-floor elevator controller to DRC/LVS-clean GDS |
| [DD104](https://uoftasic.com/dd104/) | Digital | Live | Pre-silicon verification: write cocotb tests that catch all 13 planted bugs in [SimProc](/projects/simproc/) |
| [DD105-A](https://uoftasic.com/dd105-a/) / [DD105-B](https://uoftasic.com/dd105-b/) | Digital | Live | Industry-style UVM testbenches in SystemVerilog on Verilator (`105-A`) or Python `pyuvm` (`105-B`) catching 15 bugs in a packet router |
| DD201 & DD202 | Digital | Planned | High-level synthesis (HLS) and computer architecture |

## Direct path from coursework to silicon

Every course feeds straight into an active team project rather than ending at an isolated lab:

- **DD104 + DD105 → [HART-1](/projects/hart-1/)** — jump straight from cocotb and UVM labs into verifying and extending our RISC-V microcontroller.
- **AD104-K → [ASIC Zoo](/projects/asic-zoo/) & [CrossWalk](/projects/crosswalk/)** — apply KLayout custom layout and SKY130 device intuition directly to real analog and mixed-signal tiles.
- **IC102-A / IC102-D → any Tiny Tapeout project** — learn the exact GitHub Actions precheck workflow required before contributing to team tapeout repos.

## Tooling behind the curriculum

To eliminate the multi-day Linux setup barrier that stops most beginners, we built three open-source infrastructure repositories supporting all courses:

- **UofT ASIC Workbench** ([uoftasic/asic-workspace](https://github.com/uoftasic/asic-workspace) & [uoftasic/workspace](https://github.com/uoftasic/workspace)) — a VS Code extension and Dev Container running the **IIC-OSIC-TOOLS** EDA desktop (XSchem, KLayout, Magic, ngspice, Verilator, cocotb) directly inside a VS Code tab with the **SKY130**, **GF180MCU** and **IHP SG13G2** PDKs pre-installed.
- **LibreLane Course CI** ([uoftasic/librelane-action](https://github.com/uoftasic/librelane-action)) — a reusable GitHub Action that hardens student RTL to GDSII on push, posting cell count, die area, timing slack, DRC/LVS checks and a KLayout render directly in the Actions summary.
- **Public Team Handbook** ([docs.uoftasic.com](https://docs.uoftasic.com) / [uoftasic/docs](https://github.com/uoftasic/docs)) — Quarto-based team documentation covering Design Kompetition proposals, subteam directorships, CanMUX and partnerships.

All courses are free and open to anyone at [edu.uoftasic.com](https://edu.uoftasic.com). Members who want to lead a workshop or share a project from PEY or coursework can also pitch a student guest lecture on Discord.
