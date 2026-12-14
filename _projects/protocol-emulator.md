---
title: "Protocol Emulator (PEm)"
slug: protocol-emulator
summary: "A four-core programmable protocol ASIC with deterministic cycle-accurate GPIO timing, built for the Jane Street Protocol Emulator ASIC Challenge."
status: verification
date: 2026-12-13
featured: false
pdk: SKY130
repo: https://github.com/uoftasic/protocol-emulator
authors: "Yiou, Saptarshi Talukdar, Hridhay"
specs:
  Track: Digital
  Competition: Jane Street ASIC Challenge
  Architecture: 4 PEm cores + pin map
  Host interfaces: UART (prog) · SPI (data)
  Die area: 6 × 2 tiles (target)
  RTL: SystemVerilog
  Verification: cocotb · Icarus · Surfer
  Top module: tt_um_uoftasic_protocol_emulator
  Directors: Yiou, Saptarshi Talukdar, Hridhay
---

Protocol Emulator (**PEm**) is a small, open-source programmable ASIC that implements digital communication protocols (UART, SPI, I2C, or custom undocumented buses) in firmware rather than fixed-function hardware blocks. Built for the **Jane Street Protocol Emulator ASIC Challenge** (January 18, 2027 submission deadline) and inspired by the Raspberry Pi RP2040's PIO subsystem, PEm provides a custom instruction set built around deterministic GPIO reads and writes, cycle counting, branching and tightly controlled pin latency.

Because its protocols are firmware, PEm stays useful in the field when a new or undocumented protocol turns up, which an ASIC with hardcoded peripherals does not. That suits it to hardware bring-up, bus debugging, reverse engineering and teaching.

## System architecture

At the system level (L1), a host computer configures PEm over UART and exchanges protocol payloads over SPI while the internal cores drive physical I/O pins directly:

| Subsystem (L2) | Lead | Role & status |
|---|---|---|
| **PEm Engine** | Saptarshi Talukdar | Four independent PEm cores sharing instruction memory, global CSRs, synchronization flags, and a validated **GPIO Mapping Table** (`gpio_mapping_table.sv`) that routes virtual core endpoints to up to 18 physical input, output and bidirectional slots. Core RTL, core array, GPIO Mapping Table and L2 Engine top level are complete and merged with block tests. |
| **PEm Link** | Yiou | Custom single/dual-mode SPI controller feeding a packet decoder and per-core FIFOs bridging the host data bus to each core. RTL complete; block verification wrapping up. |
| **Programmer** | Hridhay | UART controller and FIFO feeding a packet assembler/decoder that loads instruction memory and writes the CSR bus. Wrapping up implementation ahead of L1 integration. |

## Verification and tooling

Every L4/L3/L2 block ships with standalone **cocotb** + Icarus Verilog testbenches, Yosys RTL-netlist and FSM diagram extraction (`make synth`), and custom ASCII instruction/phase waveform decoding for the **Surfer** waveform viewer (`docs/pem_core_waveforms.md`).

With individual L2 subsystems reaching sign-off, the team is moving into **L1 full-system integration** and end-to-end cocotb verification.

## Firmware roadmap

Once full-chip RTL integration and verification close, the team is building the companion software stack to run live hardware demos:

1. **Custom assembler** — defines the PEm assembly language and compiles protocol programs to binary instruction images.
2. **UART CLI programmer** — loads binaries and configures CSRs from a host computer over serial.
3. **STM32 SPI harness** — streams live bidirectional data to and from the Protocol Emulator over SPI.

## Team

Directed by **Yiou**, **Saptarshi Talukdar** and **Hridhay**, alongside team members **Gowtham**, **Marcell**, **Dazhou**, **Sumedha**, **Harshpreet**, **Joseph**, **Ramanathan**, **Hieu**, **Mars** and **Anushivan**. The team is looking for contributors for L1 system integration, cocotb system-level testing and the upcoming firmware toolchain.
