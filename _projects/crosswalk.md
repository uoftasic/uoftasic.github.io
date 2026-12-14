---
title: "CrossWalk"
slug: crosswalk
summary: "An 8-bit, 400 kS/s successive-approximation register (SAR) ADC in SKY130A targeting Tiny Tapeout in May 2027."
status: in-design
date: 2026-12-05
featured: false
pdk: SKY130A
repo: https://github.com/uoftasic/crosswalk
authors: "Darshan Kasundra, Michel Alejandro Herrera Viyella"
specs:
  Track: Mixed-signal
  Resolution: 8-bit unsigned
  Sample rate: 400 kS/s
  Clock: 4 MHz (10 cycles / conv)
  Supply: 1.8 V (Vref = VDD)
  Die area: 1 × 2 analog tiles
  Target shuttle: Tiny Tapeout (May 2027)
  Top module: tt_um_uoftasic_crosswalk
  Leads: Darshan Kasundra, Michel Herrera
---

CrossWalk is a beginner-accessible mixed-signal project taking an **8-bit successive-approximation register (SAR) analog-to-digital converter** from specification to silicon on SkyWater **SKY130A** through Tiny Tapeout. It is designed so that first- and second-year undergraduates can each own a clearly bounded analog or digital block, and the team splits into analog schematic/layout and digital RTL/verification subteams.

## Four-block architecture

A SAR ADC performs a binary search on voltage, resolving one bit per clock cycle from MSB to LSB:

1. **Merged S/H + CDAC (analog)** — samples the single-ended input voltage `Vin` (0 to `Vref`) directly onto a capacitive DAC and generates the trial voltage `Vdac` from `Dtrial[7:0]`.
2. **StrongARM dynamic comparator (analog)** — compares `Vdac` against `Vcm` (0.9 V) on the rising edge of `clk_sar` and latches `comp_bit` for the digital core.
3. **Synchronous SAR logic & output register (digital)** — updates `Dtrial[7:0]` on the falling edge of `clk_sar`, keeping or clearing each bit MSB-first and latching `final_code[7:0]` onto `D[7:0]` on `clk_door`.
4. **10-cycle frame clock generator (digital)** — derives `clk_sh`, `clk_sar`, `rst_n` and `clk_door` from the 4 MHz input clock.

## Conversion timing

Each conversion occupies a fixed 10-cycle frame at 4 MHz (250 ns per slot, 2.5 µs total -> **400 kS/s**, Nyquist 200 kHz):

| Phase | Slot | Action |
|---|---|---|
| `P0` | Sample & reset | `clk_sh` high for 100 ns to sample `Vin`; `rst_n` resets SAR state |
| `P1`–`P8` | Bit decisions | Eight MSB-first comparator cycles (`clk_sar` 100 ns high / 150 ns low) |
| `P9` | Output capture | `clk_door` rises to latch the resolved 8-bit code to `D[7:0]` |

## Target specifications (draft v0.2)

| Parameter | Target |
|---|---:|
| Resolution | 8 bits (unsigned, 0–255) |
| Supply / Reference | 1.8 V (1.7–1.9 V), `Vref = VDD`, `Vcm = 0.9 V` |
| LSB step size | 7.03 mV (half-LSB = 3.52 mV) |
| DNL / INL | within ±1 LSB (no missing codes) |
| Offset & gain error | within ±1 LSB |
| ENOB | ≥ 7.0 bits (SNDR ≥ 43.9 dB) |
| Average supply current | ≤ 100 µA |
| Operating temperature | −40 °C to 125 °C |

## Status and roadmap

Specification (`docs/spec.md`), block interfaces (`docs/interfaces.md`) and verification criteria (`docs/verification.md`) are drafted, and synchronous SAR logic RTL is committed. Transistor-level schematics in **XSchem** and digital testbenches are currently underway.

| Window | Milestone |
|---|---|
| Oct 2026 | Spec sheet drafted, SKY130A Tiny Tapeout route chosen (complete) |
| Nov 2026 | Architecture frozen; sample-and-hold merged with CDAC (complete) |
| Dec 2026 | Block-level XSchem schematics and digital RTL (in progress) |
| Jan–Mar 2027 | Full-ADC ngspice mixed-signal verification, custom layout, DRC & LVS sign-off |
| May 2027 | Target Tiny Tapeout shuttle submission |
