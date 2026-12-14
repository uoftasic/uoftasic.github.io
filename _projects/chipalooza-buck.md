---
title: "Chipalooza Buck Converter"
slug: chipalooza-buck
summary: "An integrated Constant On-Time (COT) synchronous buck converter targeting SKY130 and the Chipalooza open-source analog IP contest."
status: in-design
date: 2026-12-02
featured: false
pdk: SKY130
repo: https://github.com/uoftasic/klayout-tools
authors: "Roshan Yan, Realayan Ali"
specs:
  Track: Power · Analog IP
  Contest: Chipalooza
  Topology: COT synchronous buck
  Die slot: 400 × 1,200 µm
  Dedicated pads: VIN · LX · PGND
  Current sensing: On-chip SenseFET + ZCD
  Leads: Roshan Yan, Realayan Ali
---

The Chipalooza Buck Converter is a custom **integrated synchronous buck converter** designed in SkyWater **SKY130** for the **Chipalooza** open-source analog IP contest. Unlike Tiny Tapeout's multiplexed user slots, the Chipalooza harness provides a large **400 µm × 1,200 µm** IP slot, shared bandgap and current references, and **three dedicated high-current pads** (`VIN`, `LX`, `PGND`) alongside an analog feedback line (`VOUT`) — making real integrated power conversion possible on open-source silicon.

## Why integrate a buck converter on silicon?

Discrete PCB buck controllers require bulky external shunt resistors, current-sense amplifiers and multiple discrete comparators to monitor switch current accurately. Inside an ASIC, transistors are cheap and tightly matched, enabling integrated power-management techniques directly on die:

- **SenseFET current sensing (`M_SNS`)** — a scaled mirror of the high-side power MOSFET (`M_HS`) senses switch current directly with minimal loss, replacing an external shunt resistor.
- **Zero-current detection (ZCD)** — an on-chip comparator monitors `LX` relative to `PGND` to prevent reverse inductor current under light loads.
- **Constant On-Time (COT) control loop** — combines a feedback divider, ripple injection, feedback comparator, COT timer, soft start, under-voltage lockout (UVLO) and a power-good indicator.
- **Adaptive dead-time gate drivers** — level shifters and tapered inverter chains drive the millimetre-scale high-side PMOS (`M_HS`) and low-side NMOS (`M_LS`) switches cleanly without shoot-through.

Only the input decoupling capacitor (`C_in`), power inductor (`L`) and output capacitor (`C_out`) remain off-chip.

## Custom power layouts and open-source EDA tooling

Building millimetre-wide power switches, matched feedback networks and mixed-signal control blocks exposed major usability gaps in the traditional XSchem-to-Magic custom layout workflow. Alongside the converter itself, the project spurred a suite of open-source analog EDA tools hosted under UofT ASIC:

- **Power MOSFET generators** in [uoftasic/klayout-tools](https://github.com/uoftasic/klayout-tools) (`designs/buck/`), generating both conventional multi-finger switches (`PWR_FINGER`, e.g., 2,000 µm PMOS and 1,000 µm NMOS devices with Metal 2/3 source-drain buses) and lower-parasitic **WaffleFET** (`HW_FET`) power transistors, verified with DRC, LVS and extracted-layout simulations on SKY130A and GF180MCU-D.
- **Schematic-driven custom layout** (`klayout-tools`, `klayout-magic-pcells`, `xschem-tools`) adding XSchem schematic import, ratsnest flight lines, live DRC overlays, common-centroid matched arrays and integrated RTL hardening inside KLayout.

See our [open-source analog EDA tooling write-up](/blog/open-source-analog-eda-tooling/) for details on the tool suite and how to get involved as a designer or beta tester.
