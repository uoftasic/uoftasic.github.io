---
title: "Better open-source analog EDA: our KLayout, XSchem, and LTspice tools"
excerpt: "How UofT ASIC built Magic-backed KLayout PCells, schematic-driven custom IC layout, XSchem sweeps and LTspice open-PDK ports to make open-source analog design usable."
tags:
  - eda
  - fossi
  - analog
  - klayout
  - open-source
project: chipalooza-buck
math: true
---

Digital designers in open-source silicon enjoy a largely automated RTL-to-GDS flow via OpenLane and LibreLane. Custom analog and power IC designers have had a much rougher deal: drawing matched arrays by hand in Magic, debugging text-only `drc why` messages in a Tcl terminal, and manually tracking net connectivity without ratsnest lines or schematic-driven placement.

While developing our [Chipalooza synchronous buck converter](/projects/chipalooza-buck/) and transitioning our analog layout course ([AD104-K](https://uoftasic.com/ad104-k/)) from Magic to KLayout, UofT ASIC members built four open-source EDA repositories that bring modern schematic-driven custom IC features to the open-source flow.

## Four open-source EDA repositories

| Repository | Scope | Supported PDKs |
|---|---|---|
| [klayout-magic-pcells](https://github.com/uoftasic/klayout-magic-pcells) | KLayout PCell libraries driven by Magic's own device generators + in-KLayout Magic DRC, extraction and netgen LVS | SKY130A (73 PCells) · GF180MCU-D (59) · IHP SG13G2 (53) · IHP SG13CMOS5L (41) |
| [klayout-tools](https://github.com/uoftasic/klayout-tools) | Full schematic-driven custom IC layout flow in KLayout: XSchem import, routing, live DRC/connectivity, matched arrays, power FETs and RTL blocks | SKY130A · GF180MCU-D (IHP planned) |
| [xschem-tools](https://github.com/uoftasic/xschem-tools) | Non-invasive Tcl add-on for XSchem: LTspice-style hotkeys, `.step` sweeps, PVT batches, $g_m/I_D$ sizing, PyOPUS optimization and KLayout cross-probing | SKY130A · GF180MCU-D · IHP SG13G2 |
| [ltspice-pdk](https://github.com/uoftasic/ltspice-pdk) | Drop-in community LTspice simulation libraries, symbols and examples for open PDKs | SKY130A · GF180MCU-D · IHP SG13G2 (preview) |

## Magic's device fidelity inside KLayout's UI

Magic's greatest strength has always been its foundry-verified Tcl device generators, while KLayout offers a far more approachable graphical layout editor. **`klayout-magic-pcells`** bridges the two: every PCell invokes Magic's own device generator in the background and imports the resulting GDS verbatim, with parity tests verifying that devices placed in KLayout match Magic polygon-for-polygon. A built-in **Magic menu** runs Magic DRC, parasitic extraction and `netgen` LVS directly from inside KLayout — powering `AD104-K` on [edu.uoftasic.com](https://edu.uoftasic.com).

## Schematic-driven layout, matched arrays, and power FETs

Built on top of `klayout-magic-pcells`, **`klayout-tools`** adds the workflow pieces PCB and commercial-CAD users expect:

- **Schematic import & simulated-annealing placement** — pulls devices directly from an XSchem schematic into KLayout with ratsnest flight lines and net overlays so open connections are immediately visible.
- **Live DRC and connectivity** — highlights exact spacing and connectivity violations live on the canvas instead of forcing terminal lookups, alongside opt-in experimental RustDRC / RustLVS checks.
- **Common-centroid matched arrays** — automatically splits matched MOSFET pairs, uneven-ratio mirrors and capacitive DAC (CDAC) arrays into interleaved grids with dummy perimeters and over-cell trunks, verified clean through LVS with dummy filtering.
- **Power MOSFET generators** — generates millimetre-wide high-current switches in both conventional multi-finger layouts (`PWR_FINGER`) and lower-parasitic **WaffleFET** (`HW_FET`) geometries for our buck converter and LDO reference designs.
- **Integrated RTL hardening** — configures timing constraints and hardens digital control blocks into mixed-signal floorplans from a GUI rather than hand-written LibreLane scripts.

## Faster analog simulation and cross-probing

On the schematic side, **`xschem-tools`** layers LTspice-style shortcuts, parametric `.step` sweeps, multi-corner PVT batch runs, $g_m/I_D$ transistor readout and sizing, PyOPUS circuit optimization, post-layout `kpex` simulation and two-way cross-probing with `klayout-tools` onto XSchem without patching XSchem itself. For students who already live in LTspice on Windows or macOS, **`ltspice-pdk`** packages SKY130A, GF180MCU-D and preview IHP SG13G2 libraries as ready-to-extract ZIP bundles.

## Looking for beta testers and FOSSi contributors

All four tools are open-source and under active development. If you want to test-drive the flow on an [ASIC Zoo](/projects/asic-zoo/) or [CrossWalk](/projects/crosswalk/) block, file bug reports, or contribute Python, Tcl or Rust EDA code, reach out on the [UofT ASIC Discord]({{ site.organisation.discord }}) or open an issue on GitHub.
