---
title: "Sentry"
slug: sentry
summary: "A real-time hardware ransomware detector placed in the storage datapath to monitor disk I/O metadata and flag suspicious encryption patterns."
status: in-design
date: 2026-12-03
featured: false
pdk: SKY130
repo: https://github.com/uoftasic/sentry
authors: "Andrew Tan, Ilia Javan"
specs:
  Track: Digital · Security
  Placement: Storage datapath
  Die area: 2 × 2 tiles (target)
  RTL: SystemVerilog
  Reference model: Python
  Verification: cocotb · UVM (planned)
  Top module: tt_um_sentry
  Leads: Andrew Tan, Ilia Javan
---

Sentry is a real-time **hardware ransomware detector** targeting Tiny Tapeout SKY130 silicon. Rather than relying on host-side antivirus software — which a compromised operating system can disable and which consumes substantial CPU cycles — Sentry sits directly in the storage datapath alongside the storage controller. Running in dedicated hardware gives it OS isolation, deterministic low-latency monitoring and a minimal power footprint.

## Detection pipeline

Sentry inspects a compact stream of block-level storage metadata without stalling normal host reads and writes, reconstructing events across the 8-bit Tiny Tapeout input bus:

1. **Event Decoder** — unpacks incoming storage metadata (`opcode[3:0]`, 32-bit logical block address `lba[31:0]`, `block_count[7:0]`, `time_delta[15:0]` and `data_sample[63:0]`) over a valid/ready handshake.
2. **Window Controller** — aggregates events across observation windows (fixed-size or exponentially decaying) and triggers feature resets and inference passes.
3. **Feature Trackers** — compute compact behavioural indicators associated with ransomware encryption bursts:
   - **Write entropy** — measures randomness of written payload samples (encrypted data drives entropy sharply upward).
   - **LBA distribution** — tracks spatial spread of disk writes across logical block addresses.
   - **Read-then-write sequences** — detects sequential file reads rapidly followed by overwrites.
4. **Hardware Classifier** — maps the aggregated feature vector to a suspicion score and alert decision returned to the storage controller. The initial prototype starts with a low-area weighted-sum classifier and plans to move to hardware **decision trees** to capture non-linear feature combinations.

## Current progress and roadmap

Storage I/O-based ransomware classifiers in academic literature reach **96–99 %** detection accuracy. Sentry's first end-to-end **Python reference prototype** currently reaches **75 %** accuracy, giving the team a fast software loop to refine feature extraction and compact decision-tree weights before locking hardware parameters.

| Milestone | Status |
|---|---|
| Literature survey & feature selection | Complete |
| Python reference model & dataset traces (`ata_read.csv`, `ata_write.csv`) | Prototype complete (75 % accuracy; iterating toward 96 %+) |
| Event Decoder & Window Controller RTL | Complete (`src/`) |
| Feature trackers & hardware classifier RTL | In progress |
| SystemVerilog / cocotb & UVM testbenches | Planned |
| Hardening & Tiny Tapeout submission (2 × 2 tiles) | Planned |

## Team

Led by **Andrew Tan** (ECE 2T9) and **Ilia Javan** (ECE 2T8) with team members **James Jiang**, **Yujie Seah**, **Benny Wang**, **Sudhanya Golla**, **Henry Lin**, **Anna Zheng** and **Aadit Gupta**. Students interested in Verilog/SystemVerilog, UVM verification, hardware machine learning or cybersecurity can join the Sentry channel on Discord.
