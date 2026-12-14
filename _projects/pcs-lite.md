---
title: "PCS Lite"
slug: pcs-lite
summary: "A compact Physical Coding Sublayer with 8b/10b coding, asynchronous CDC FIFOs and an LTSSM arbiter across 66 MHz and 10 MHz clock domains, taped out on TTSKY26b."
status: taped-out
date: 2026-05-09
featured: false
render: /assets/projects/pcs-lite-die.png
hero: /assets/projects/pcs-lite-hero.png
pdk: SKY130
image: /assets/projects/pcs-lite-og.png
repo: https://github.com/uoftasic/pcs-link-controller-lite
authors: "Jolyan Ye"
specs:
  Shuttle: TTSKY26b
  Die area: 1 × 1 tile
  Clocks: 66 MHz / 10 MHz
  Coding: 8b/10b SerDes
  Total instances: "2,458 (incl. fill, tap)"
  Core utilisation: 76.31 %
  Wire length: 23,782 µm
  RTL: Verilog
  Flow: OpenLane / LibreLane
  Top module: tt_um_pcs_link_lite
  Author: Jolyan Ye
---

PCS Lite (PCS Link Controller LITE) is an area-optimised Physical Coding Sublayer (PCS) block designed to model high-speed serial link framing inside a single Tiny Tapeout tile on the **TTSKY26b** shuttle. It spans two asynchronous clock domains: a **66 MHz link clock** driving the serial interface and a **10 MHz system clock** handling parallel byte traffic.

## Architecture

The design combines the core building blocks of a digital SerDes datapath over a half-duplex, bidirectional 8-bit shared bus:

- **8b/10b encoder and decoder** (`encoder_8b10b.v`, `decoder_8b10b.v`) maintaining DC balance and transition density on the serial wire.
- **Asynchronous CDC FIFOs** (`cdc_fifo.v`) safely transferring transmit and receive payloads between the 10 MHz system clock domain and the 66 MHz link clock domain.
- **10-bit serializer and deserializer** (`serializer_10b.v`, `deserializer_10b.v`) converting encoded symbols to and from the 1-bit serial pins (`serial_out` / `serial_in`).
- **LTSSM arbiter** (`ltssm_arbiter.v`) managing link training, lock status (`link_lock_out`), bus occupancy and TX/RX direction turnaround on `uio[7:0]`.

## Pinout

| Pin | Function |
|---|---|
| `clk` | Primary 66 MHz link clock (`clk_link`) |
| `ui[0]` | `clk_sys` — 10 MHz system domain clock |
| `ui[1]` | `serial_in` — incoming 10-bit encoded serial stream |
| `ui[2]` | `rx_req` — requests RX direction on shared bus |
| `ui[3]` | `tx_valid` — valid strobe for outgoing parallel byte |
| `uo[0]` | `serial_out` — outgoing 10-bit encoded serial stream |
| `uo[1]` | `rx_ack` — acknowledges RX bus grant |
| `uo[2]` | `link_lock_out` — indicates symbol lock on receive path |
| `uo[3]` | `occupied` — shared data bus busy flag |
| `uo[4]` | `rx_valid` — valid strobe for decoded parallel byte |
| `uio[7:0]` | `data_bus[7:0]` — half-duplex bidirectional parallel byte bus |

## Physical implementation

Hardened in **SKY130** on a single 1 × 1 tile (17,955 µm² die area), PCS Lite closed timing with zero setup or hold violations across nominal, slow-slow (100 °C, 1.60 V) and fast-fast (−40 °C, 1.95 V) corners, zero DRC errors and **23,782 µm** of total wire length across 6,806 vias.

| Cell class | Count | Share |
|---|---:|---:|
| Fill | 1,243 | 50.57 % |
| Multi-input combinational | 466 | 18.96 % |
| Timing-repair buffers | 238 | 9.68 % |
| Tap | 225 | 9.15 % |
| Sequential (flip-flops) | 184 | 7.49 % |
| Clock buffers | 60 | 2.44 % |
| Inverters | 27 | 1.10 % |
| Buffers | 15 | 0.61 % |
| **Total instances** | **2,458** | **100 %** |

## Post-silicon validation plan

Two bring-up paths are prepared in the repository for when TTSKY26b silicon arrives:

1. **Standalone MicroPython bring-up** on the Tiny Tapeout demo board's microcontroller (`pcs_lite_clocks.py`, `post_sil_test.py`, `encoder.py`), driving both clocks at low kHz to verify TX serialization, LTSSM bus turnaround and RX 8b/10b decoding with no external hardware.
2. **At-speed 66 MHz validation** interfacing the demo board with a 3.3 V FPGA over a shared ground to exercise live 66 MHz / 10 MHz asynchronous link transfers.
