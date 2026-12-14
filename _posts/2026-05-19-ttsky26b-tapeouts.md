---
title: "Two more chips in fabrication: tinyCGRA and PCS Lite on TTSKY26b"
excerpt: "In May 2026, two single-tile UofT ASIC designs went to fabrication on Tiny Tapeout TTSKY26b: a 2 × 2 reconfigurable array and an asynchronous 8b/10b SerDes."
tags:
  - tapeout
  - tiny-tapeout
  - sky130
---

Six months after submitting [SimProc](/projects/simproc/) on `TTSKY25b`, UofT ASIC sent two more student designs to fabrication on Tiny Tapeout's **TTSKY26b** shuttle in SkyWater **SKY130**: **[tinyCGRA](/projects/tinycgra/)** by Rikuto Ide and **[PCS Lite](/projects/pcs-lite/)** by Jolyan Ye.

Each chip fits in a single **1 × 1 Tiny Tapeout tile** (17,955 µm² die area), a quarter of SimProc's footprint. They cover two different areas of digital IC engineering: tinyCGRA is a reconfigurable compute fabric, and PCS Lite handles serial link framing across more than one clock.

## Side-by-side comparison

| Metric | [tinyCGRA](/projects/tinycgra/) | [PCS Lite](/projects/pcs-lite/) |
|---|---:|---:|
| Author | Rikuto Ide | Jolyan Ye |
| Top module | `tt_um_tinycgra` | `tt_um_pcs_link_lite` |
| Shuttle / PDK | TTSKY26b · SKY130 | TTSKY26b · SKY130 |
| Tile area | 1 × 1 tile | 1 × 1 tile |
| Clock domain(s) | Single clock | 66 MHz link / 10 MHz system |
| Total instances (incl. fill, tap) | 2,315 | 2,458 |
| Instances excl. fill (incl. tap) | 1,536 | 1,215 |
| Core utilisation | 87.75 % | 76.31 % |
| Routed wire length | 42,350 µm | 23,782 µm |
| Vias | 10,933 | 6,806 |
| RTL | SystemVerilog | Verilog |

## tinyCGRA: a 2 × 2 reconfigurable mesh

![Re-inked SKY130 layout render of tinyCGRA](/assets/projects/tinycgra-die.png)

[tinyCGRA](/projects/tinycgra/) packs four processing elements (PEs) into a single tile at **87.75 % core utilisation**, configured over a 24-bit serial scan chain (six bits per PE selecting two directional operands and a 2-bit ALU operation). An external byte latches onto the north and west edges, and a debug XOR mode folds all four PE outputs onto `uo[7:0]` so they can be watched on one port. Pre-tapeout verification paired **cocotb** with a cycle-accurate Python golden model.

## PCS Lite: asynchronous 8b/10b SerDes

![Re-inked SKY130 layout render of PCS Lite](/assets/projects/pcs-lite-die.png)

[PCS Lite](/projects/pcs-lite/) implements a compact Physical Coding Sublayer across two asynchronous clock domains (**66 MHz** on the serial wire, **10 MHz** on the parallel system side), with 8b/10b encoding and decoding, asynchronous CDC FIFOs, a 10-bit serializer/deserializer, and an LTSSM arbiter sharing a half-duplex 8-bit bus. The repository already includes both a standalone MicroPython bring-up script for the Tiny Tapeout demo board's microcontroller and a 66 MHz FPGA test plan for when `TTSKY26b` silicon returns.

That makes three student-designed UofT ASIC chips across two shuttles: **SimProc**, **tinyCGRA** and **PCS Lite**. More digital, analog, mixed-signal, RF and power designs are aiming at 2027 tapeouts.
