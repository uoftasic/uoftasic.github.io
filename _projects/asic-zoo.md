---
title: "ASIC Zoo"
slug: asic-zoo
summary: "Our flagship analog project: up to twelve student-designed analog circuits sharing one multiplexed SKY130 chip on Tiny Tapeout."
status: in-design
date: 2026-11-11
featured: false
pdk: SKY130
repo: https://github.com/uoftasic/asic-zoo-template
specs:
  Track: Analog · Flagship
  Capacity: 12 circuits / chip
  Tile budget: 2 × 2 analog tiles
  Cell outline: 80 × 50 µm (4,000 µm²)
  Power budget: 1.8 V · < 1 mA
  Flow: XSchem · ngspice · KLayout / Magic
  Target: Tiny Tapeout
---

ASIC Zoo is UofT ASIC's flagship analog initiative: **twelve independent student-designed analog circuits fabricated together on a single shared SKY130 chip**. Each participant owns one circuit end to end — choosing a topology from a course, textbook or original idea, writing a one-page specification, drawing the schematic in **XSchem**, running corner and temperature simulations in **ngspice**, completing a DRC/LVS-clean layout, and characterizing their own silicon on the lab bench once the chip returns.

## Shared chip architecture

A Tiny Tapeout analog project supports up to 2 × 2 tiles (334.88 µm × 225.76 µm, of which roughly 72,250 µm² lies inside the power stripes). ASIC Zoo reserves 30 % of that area for shared infrastructure and splits the remaining 70 % into a **4 × 3 grid of 80 µm × 50 µm (4,000 µm²) slots**, with top-level integration routed over the cells on Metal 4:

- **Digital selector & analog multiplexer** connecting the active circuit's analog terminals to the chip's pins through output buffers.
- **Calibration bypass channel** routed directly through the multiplexer so students can measure mux resistance and capacitance on silicon and de-embed it from their own measurements.
- **Shared bias network** providing a reference current (`ibias`) to every slot.

Each student forks [uoftasic/asic-zoo-template](https://github.com/uoftasic/asic-zoo-template), which runs Tiny Tapeout's layout precheck automatically in GitHub Actions on every push.

## Standard cell interface

Every ASIC Zoo circuit conforms to the same port contract (unused inputs tie to `VGND`):

| Port | Type | Role |
|---|---|---|
| `VDPWR` / `VGND` | Supply (1.8 V / 0 V) | Core power rails (< 1 mA active budget) |
| `en` | Digital input (1.8 V) | High when selected; powers the circuit down when inactive |
| `ain` | Analog input | Primary signal input driven from the bench via the mux |
| `aout` | Analog output | Primary output driving the on-chip output buffer |
| `aux` | Analog bidirectional | Inverting input, reference voltage, second output or external bias override |
| `ibias` | Analog input | Reference current from the shared bias network |
| `ctrl[5:0]` | Digital inputs | Optional trim, gain or mode bits |
| `dout[1:0]` | Digital outputs | Optional comparator or digital status outputs |

## Suggested circuit tiers

Students can propose their own design or pick from three difficulty tiers depending on prior analog experience:

| Tier 1 — First circuit | Tier 2 — Intermediate | Tier 3 — Advanced |
|---|---|---|
| Current mirror | Source follower | Bandgap reference |
| Ring oscillator | 5-transistor OTA | Voltage regulator (LDO) |
| Inverter delay line | Comparator | Temperature sensor |
| Transistor characterization array | Relaxation oscillator | 6-bit DAC |

## Getting started

Start with `IC101` (workbench setup), `AD101` through `AD104-K` (signals, SKY130 passives, nonlinear devices and KLayout layout), and `IC102-A` (Tiny Tapeout analog repos) at [edu.uoftasic.com](https://edu.uoftasic.com), then join the ASIC Zoo channel on Discord to claim a slot and review your one-page spec sheet.
