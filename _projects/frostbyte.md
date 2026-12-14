---
title: "Frostbyte"
slug: frostbyte
summary: "A cryogenic 10–20 GHz ultra-low-noise amplifier (ULNA) for millimeter-wave qubit readout, modeled in MATLAB/Simulink ahead of SiGe HBT BiCMOS design."
status: concept
date: 2026-10-18
featured: false
pdk: SiGe HBT BiCMOS
repo: https://github.com/uoftasic/frostbyte
authors: "Christoph Kassir, Muhammad"
specs:
  Track: RF · Cryogenic Analog
  Frequency band: 10–20 GHz
  Readout stage: 0.8 K (20 mK qubit)
  Topology: 4-stage cascode LNA
  Modeling: MATLAB · Simulink
  Target CAD: Cadence Virtuoso (planned)
  Leads: Christoph Kassir, Muhammad
---

Frostbyte is an RF and cryogenic analog IC project designing an **ultra-low-noise amplifier (ULNA)** for quantum readout chains. Millimeter-wave qubits operating at **20 mK** emit extremely weak readout signals sitting close to the noise floor; a cryogenic SiGe LNA placed at an intermediate **0.8 K** stage must amplify those signals cleanly — adding as little noise and dissipating as little power as possible — before room-temperature (300 K) down-conversion and digitization.

Frostbyte is also one of UofT ASIC's first projects exploring an industry closed-source process node alongside open-source silicon: the team is working with **Prof. Liscidini** and CMC Microsystems to arrange academic access to **Cadence Virtuoso** and a **SiGe HBT BiCMOS** PDK.

## Reference topology and design goals

The starting point reproduces and extends a published four-stage SiGe HBT cascode LNA operating across the **10–20 GHz** band (targeting ~30 dB peak `S21` gain near 15 GHz):

- **Four-stage cascode amplification** (`Q1`–`Q8`) biased via `VCC1`/`VCC2` and `VB1`–`VB4` with inductive degeneration and inter-stage matching networks.
- **Tunable second-stage balun** incorporating a switched-capacitor varactor (`C_var`, four discrete states via `M_sw1`/`M_sw2`) that shifts the resonant gain peak across the band post-tapeout.
- **Planned original modifications** once device models are in hand, refining tuning circuitry and cryogenic noise/power trade-offs rather than producing a blind clone.

## Current work: analytical and system-level modeling

While PDK and Virtuoso access is finalized, the team is building reusable analytical and mixed-signal modeling workflows in **MATLAB and Simulink**:

| Workstream | Owner | Focus |
|---|---|---|
| Transistor-level modeling | Christoph Kassir | Reverse-engineering gain and phase transfer functions, input/output impedances, S-parameters and cryogenic low-power noise equations directly from literature data, paired with analog rules-of-thumb documentation for future team members. |
| System-level noise modeling | Muhammad | Mixed-signal Simulink modeling of noise contributions across the full readout chain — signal, biasing, control, power paths, PLL clocking and downstream ADC/DAC interfaces. |

Students interested in RF circuits, cryogenic electronics, analog noise analysis or Cadence Virtuoso workflows can reach out on the Frostbyte Discord channel.
