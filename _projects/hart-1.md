---
title: "HART-1"
slug: hart-1
summary: "Our flagship digital project: a crowd-sourced RISC-V microcontroller built around the silicon-proven TinyQV core with student-designed peripherals."
status: in-design
date: 2026-11-15
featured: false
pdk: SKY130
repo: https://github.com/uoftasic/hart-1
specs:
  Track: Digital · Flagship
  Core: TinyQV (RV32)
  Target shuttle: Spring 2027
  Baseline tests: 52 cocotb · 3 formal
  Verification: cocotb · UVM · SymbiYosys
  Lint: Verilator
  RTL: Verilog / SystemVerilog
---

HART-1 is UofT ASIC's flagship digital design project: a crowd-sourced **RISC-V microcontroller** designed and verified by undergraduate students for open-source fabrication. Rather than taping out yet another bare processor core, HART-1 turns a silicon-proven CPU into a usable microcontroller by surrounding it with student-designed peripherals — UART, SPI, PWM, I2C, timers, or custom accelerator and bus blocks.

## Starting from silicon-proven RTL

The CPU core is [TinyQV](https://github.com/MichaelBell/tinyQV) (specifically the `ttsky25a` branch, commit `baf7d4d`, which was already fabricated on Tiny Tapeout SKY25a and includes 16 interrupt inputs). Starting from a verified core lets contributors focus immediately on the two skills that dominate real industry chip design: **pre-silicon verification** and **peripheral / SoC integration**.

The core was integrated into `src/tinyQV/` in November 2026 along with its existing verification baseline, which passes completely in the repository:

| Check | Tool | Coverage |
|---|---|---|
| Block testbenches | cocotb + Icarus Verilog | 8 testbenches (ALU, regfile, counters, decoder, core, CPU, memory controller, QSPI) · 52 tests |
| Formal proofs | SymbiYosys | 3 proofs (ALU, shifter, QSPI controller 65-cycle bounded check) |
| Static lint | Verilator | Full Verilog RTL lint pass |

## Verification-first roadmap

In real tapeouts, proving that a chip works takes roughly 70 % of the engineering effort. Before opening peripheral submissions, HART-1 is building a stronger **UVM verification environment** with functional coverage to expose untested corner cases in the core and peripheral bus.

| Milestone | Status | Scope |
|---|---|---|
| Core integration | Complete (Nov 2026) | TinyQV (`ttsky25a`) imported; all 52 cocotb tests and 3 formal proofs passing |
| UVM testbench | In progress | Coverage-driven UVM verification of the core and peripheral interface |
| Peripheral sprint | Winter 2027 | Students design and submit individual peripheral blocks (UART, SPI, PWM, I2C, timers, custom blocks) |
| Automated merge & integration | Winter 2027 | Every submitted block passes automated CI: Verilator lint → synthesis → simulation |
| Tapeout submission | Spring 2027 (target) | Full MCU hardened and submitted to open-source silicon |

## How to contribute

HART-1 is built to onboard students of any experience level directly through the team's self-paced curriculum at [edu.uoftasic.com](https://edu.uoftasic.com):

1. **New to digital design?** Complete `DD101` through `DD103` to go from logic gates to SystemVerilog and RTL-to-GDS.
2. **Ready for verification?** Complete `DD104` (cocotb verification against thirteen buggy versions of SimProc) and `DD105` (UVM testbenches in SystemVerilog or pyuvm), then pick up an issue on [github.com/uoftasic/hart-1](https://github.com/uoftasic/hart-1).
3. **Building a peripheral?** Claim a block on the `#hart-1` Discord channel, write and verify the RTL, pass the automated CI checks, and merge it into the chip.
