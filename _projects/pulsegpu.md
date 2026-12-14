---
title: "PulseGPU (openGPU)"
slug: pulsegpu
summary: "A modular, parameterized open-source FPGA GPU achieving OpenGL 1.5 compliance and 119 FPS in Quake II at 1080p, expanding toward OpenGL 2.1 shaders."
status: in-design
date: 2026-12-01
featured: false
authors: "Realayan Ali"
specs:
  Track: Digital · FPGA GPU
  Graphics API: OpenGL 1.5 (2.1 next)
  Target FPGAs: Kria K26 · Agilex 7
  Peak fill rate: 4.0 Gpx/s (K26) · 10.4 Gpx/s (Agilex)
  Hardware demo: Quake II · 119 FPS @ 1080p
  Drivers: Custom Linux · Mesa (WIP)
  Lead: Realayan Ali
---

PulseGPU (also known as **openGPU**) aims to bring a modular, open-source ecosystem to graphics hardware the way RISC-V did for CPUs. It is built from parameterized RTL blocks that scale across FPGAs or can target an ASIC flow, so features and pixel pipelines can be added or stripped out to trade off power, performance and area (PPA).

## Current capabilities

PulseGPU already runs on real FPGA boards:

- **OpenGL 1.5 compliance** — full fixed-function 3D pipeline verified functionally across synthetic test scenes and real-world game workloads.
- **Live Quake II gameplay** — running directly on FPGA hardware, optimized from an initial ~30 FPS bring-up to **119 FPS at 1080p**.
- **Driver stack** — custom Linux kernel/userspace drivers are running today, and generalized **Mesa** drivers for Linux and Windows are functionally near-complete; they will open up standard OpenGL and GLSL shader tooling.
- **Custom PCIe carrier PCB** — a dedicated PCIe expansion card carrying the ~$350 AMD/Xilinx **Kria K26** SoM is in design to turn PulseGPU into an affordable desktop development card.

## Fill-rate benchmarks

Scaling the number of pixel pipelines across both a mid-range **Kria K26** (~20 W) and a flagship **Agilex 7** FPGA gives peak textured fill rates from 1.0 to 10.4 Gpx/s. The 8- and 10-pipe Agilex 7 builds pass the GeForce 6800 Ultra (2004); no configuration reaches the GeForce 8800 GTX (2006):

| GPU / Configuration | Peak textured fill (Gpx/s) |
|---|---:|
| GeForce 8800 GTX (2006, reference) | 13.8 |
| **PulseGPU — Agilex 7, 10 pipes** | **10.4** |
| **PulseGPU — Agilex 7, 8 pipes** | **9.6** |
| GeForce 6800 Ultra (2004, reference) | 6.4 |
| **PulseGPU — Agilex 7, 4 pipes** | **4.7** |
| **PulseGPU — Kria K26, 4 pipes** | **4.0** |
| Radeon 9700 Pro (2002, reference) | 2.6 |
| **PulseGPU — Agilex 7, 2 pipes** | **2.4** |
| **PulseGPU — Kria K26, 2 pipes** | **2.0** |
| FuryGPU — K26 (2023, reference) | 1.6 |
| **PulseGPU — Agilex 7, 1 pipe** | **1.2** |
| **PulseGPU — Kria K26, 1 pipe** | **1.0** |

## Roadmap

1. **Finalize and fabricate the Kria K26 PCIe carrier PCB** for repeatable hardware testing.
2. **Complete the generalized Mesa drivers** for clean Linux and Windows OpenGL integration.
3. **Rasterization PPA optimisation** to pack more throughput per LUT and watt.
4. **OpenGL 2.1 and programmable shaders** — moving beyond the fixed-function pipeline to GLSL vertex/fragment shaders, compute shaders, and matrix-multiply-friendly shader core extensions aimed at machine learning workloads.
