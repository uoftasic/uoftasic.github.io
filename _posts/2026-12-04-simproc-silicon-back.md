---
title: "SimProc is back from the fab: post-silicon bring-up begins"
excerpt: "Our first chip on Tiny Tapeout TTSKY25b has arrived on its demo board. Here is how post-silicon bring-up works and how to join."
tags:
  - silicon-back
  - bring-up
  - sky130
  - tiny-tapeout
project: simproc
---

Thirteen months after we submitted [SimProc](/projects/simproc/) to Tiny Tapeout's `TTSKY25b` shuttle, our first physical chip has arrived back from SkyWater's fab, mounted on a **Tiny Tapeout ETR demo board**.

Getting silicon back is only half the story. In semiconductor engineering, the moment a chip first powers on starts **post-silicon validation** — better known as **bring-up**: the methodical process of proving that the physical die matches what pre-silicon simulations predicted.

## The six steps of bring-up

Every new ASIC goes through a structured bench checklist before we trust a single instruction result:

| Step | Stage | What we check |
|---|---|---|
| 01 | **Look** | Inspect the carrier and breakout boards for shipping or solder damage, then seat the ASIC breakout |
| 02 | **Power up** | Connect USB-C, verify both power LEDs illuminate and check supply current (~180–200 mA) |
| 03 | **Factory test** | Confirm the demo board's 7-segment self-test counts — proving the shuttle harness is alive |
| 04 | **Select SimProc** | Command the on-chip Tiny Tapeout multiplexer to route pins and clock to `tt_um_ieeeuoftasic_simproc` |
| 05 | **Talk to it** | Drive the clock, send three-byte UART packets to load programs into the 64-byte memory, and read state back out |
| 06 | **Push it** | Sweep clock frequency to find maximum operating speed, measure power draw, and hunt for silicon bugs |

## Scripting and browser access with TT Commander

The Tiny Tapeout demo board carries an onboard **RP2350** microcontroller running a **MicroPython SDK**, paired with the browser-based **TT Commander** (`commander.tinytapeout.com`). That gives us two ways to exercise SimProc:

- **Interactive bench debugging** — select SimProc from the shuttle project list, set clock frequency, toggle inputs, reset and single-step cycles from a browser.
- **Automated regression scripts** — drive repeatable UART test programs through MicroPython and compare real-silicon responses bit for bit against our cocotb simulation golden outputs.

We are also setting up a **locally hosted remote bench** so UofT ASIC members can connect from their own laptops and execute programs on real student-designed silicon over the network.

## Join the SimProc Bring-up Team

Post-silicon validation is a major industry discipline that rarely shows up in undergraduate coursework. We have launched the **SimProc Bring-up Team** so students can experience it firsthand — no prior hardware bring-up experience needed:

1. **Bench and power** — power the board safely, measure current rails and maintain a proper lab log.
2. **Test automation scripts** — build repeatable MicroPython test harnesses on the RP2350 SDK.
3. **SimProc test programs** — write assembly test cases covering all 11 instructions and check them against simulation.
4. **Characterization** — determine maximum clock frequency, power draw and errata, then publish the silicon report.

Everything we learn on SimProc's bench feeds directly into bring-up preparation for [tinyCGRA](/projects/tinycgra/), [PCS Lite](/projects/pcs-lite/), [HART-1](/projects/hart-1/) and every chip that follows. Reach out on the [UofT ASIC Discord]({{ site.organisation.discord }}) to join the bring-up channel.
