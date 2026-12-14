---
title: "Andromeda"
slug: andromeda
summary: "UofT ASIC's first superscalar processor: a 4-wide, out-of-order RV32 core with floating-point support designed block by block in SystemVerilog."
status: in-design
date: 2026-11-22
featured: false
repo: https://github.com/uoftasic/andromeda
authors: 'Chenjia "Jerry" Hu'
specs:
  Track: Digital
  ISA: RV32 + FP (OpenHW CVFPU)
  Issue width: 4-wide superscalar
  Execution: Out-of-order
  RTL: SystemVerilog
  Verification: cocotb 2.0 · Icarus Verilog
  Lead: Chenjia "Jerry" Hu
---

Andromeda is the team's first superscalar processor: an open-source, **4-wide out-of-order RISC-V (RV32) core with IEEE floating-point support**. Each architectural block is owned end to end by one student, from specification and SystemVerilog RTL through standalone cocotb verification. The blocks progress in parallel and come together at core-level integration and place-and-route.

## Microarchitecture

The core follows a classic four-stage superscalar pipeline with in-order front-end dispatch and retirement around out-of-order execution:

1. **Front end (`Fetch/`)** — instruction fetch with prefetching. For now it is a simple `PC + 4` path; branch prediction is left open as an architecture research block.
2. **Dispatch (`Dispatch/`)** — register renaming, 4-wide in-order dispatch into issue queues, and out-of-order issue to execution units.
3. **Execute (`ALU/`, `FPU/`, `LSU/`)** — four execution paths covering integer ALU, branch unit (BRU), floating-point operations (via the integrated open-source **OpenHW CVFPU**), and memory loads/stores over a lightweight custom handshake interface.
4. **Retire (`Writeback/`)** — reorder buffer (ROB) writeback committing results in program order alongside control and status registers (CSRs) for precise exceptions and interrupts.

## Block status

Every unit lives in its own `rtl/` and `sim/` directory and runs standalone **cocotb 2.0** + Icarus Verilog testbenches before `top/sim/` compiles the full core:

| Unit | Directory | Status | Notes |
|---|---|---|---|
| Instruction prefetch | `Fetch/` | Done | Simple `PC + 4` fetch path feeding the pipeline |
| Integer ALU & BRU | `ALU/` | Done | Synthesizable RTL verified with cocotb |
| Floating-point unit | `FPU/` | Done | OpenHW CVFPU integrated |
| Reorder buffer writeback | `Writeback/` | Verification | Moving into block-level verification |
| Load/store unit | `LSU/` | Verification | Custom handshake memory interface; AXI bridge open for contributors |
| Dispatch, issue & rename | `Dispatch/` | Early stage | Critical path linking front end to all execution units |
| CSR & exception handling | `Writeback/` | Open | Basic CSR read/write in place; exception handlers and privilege transitions needed |
| Branch prediction | `Fetch/` | Open | Open architecture exploration block beyond `PC + 4` |

## Contributing

Andromeda is open to contributors interested in computer architecture and SystemVerilog RTL, and you do not need to have taken ECE552. Open areas include dispatch and register renaming, full Zicsr exception/interrupt handling, branch predictor exploration, an optional AXI memory interface, and upcoming core-level integration and physical design toward GDS.
