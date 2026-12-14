---
title: "Fall 2026 General Meeting: ten projects, new teams, and what's next"
excerpt: "Recording, slides and recap from our December 3 general meeting — celebrating SimProc's return from the fab, showcasing ten active projects, and launching new teams for 2027."
tags:
  - general-meeting
  - projects
  - community
---

On **December 3, 2026**, we held the UofT ASIC Fall General Meeting to recap our busiest term yet, celebrate our first silicon chip returning from the fab, showcase ten active student hardware projects, and open new teams heading into Winter and Summer 2027.

{% include video.html id="jO6UiRZ8p3k" provider="youtube" title="UofT ASIC Fall 2026 General Meeting Recording" %}

The full presentation deck is available on [Google Drive](https://drive.google.com/file/d/1tN9LybvGHl6GNGrOyPy6DK6G7DsUQKcr/view).

## Fall 2026 by the numbers

Since opening membership to anyone at U of T with no prior tapeout experience required, the team has grown past **100+ registered members** (roughly 150 on our roster):

- **Sep 10 — Fall Kickoff** (~75 students) onboarding new members across tracks.
- **Weekly IC Jam Seshes** — ten Sunday drop-in build sessions in Bahen (with session #11 on Dec 6 wrapping up the year), where project teams sit side by side to write RTL, draw schematics and debug layouts.
- **Oct 15 — OLIX Guest Lecture** (~18 attendees) on building a novel AI accelerator from the ground up.
- **Nov 21 — Full-Custom Layout Workshop** (~22 attendees), a six-hour hands-on seminar led by Nanik Adnani from StarIC.

## Ten projects on the bench and in design

Our first chip, **[SimProc](/projects/simproc/)**, just arrived back from SkyWater on its Tiny Tapeout demo board — kicking off post-silicon bring-up — while **[tinyCGRA](/projects/tinycgra/)** and **[PCS Lite](/projects/pcs-lite/)** remain in fabrication on `TTSKY26b`. Alongside bring-up, project leads presented nine active hardware designs spanning every corner of IC engineering:

| Project | Track | What it is |
|---|---|---|
| [SimProc Bring-up](/projects/simproc/) | Digital · Silicon back | Post-silicon validation, MicroPython SDK scripting and characterization of our TTSKY25b 8-bit CPU |
| [HART-1](/projects/hart-1/) | Digital · Flagship | Crowd-sourced RISC-V microcontroller built on TinyQV with student-contributed peripherals |
| [ASIC Zoo](/projects/asic-zoo/) | Analog · Flagship | Up to twelve student-designed SKY130 analog circuits sharing one multiplexed chip |
| [CrossWalk](/projects/crosswalk/) | Mixed-signal | 8-bit, 400 kS/s SAR ADC on SKY130A targeting Tiny Tapeout in May 2027 |
| [Frostbyte](/projects/frostbyte/) | RF · Cryo | 10–20 GHz ultra-low-noise cryogenic amplifier for 0.8 K qubit readout |
| [Andromeda](/projects/andromeda/) | Digital | 4-wide out-of-order superscalar RV32 + FP RISC-V processor |
| [PulseGPU (openGPU)](/projects/pulsegpu/) | Digital · FPGA | Open-source OpenGL 1.5 FPGA GPU (119 FPS in Quake II at 1080p), heading to OpenGL 2.1 |
| [Chipalooza Buck Converter](/projects/chipalooza-buck/) | Power · SKY130 | Integrated COT synchronous buck converter IP alongside new KLayout/XSchem EDA tools |
| [Protocol Emulator (PEm)](/projects/protocol-emulator/) | Digital | Four-core programmable protocol ASIC for the Jane Street ASIC Challenge (Jan 18 deadline) |
| [Sentry](/projects/sentry/) | Digital · Security | Real-time hardware ransomware detector sitting in the storage datapath |

Got a chip idea of your own? Our **Design Kompetition** accepts project proposals on a rolling basis year-round — check our [project proposal guide](/join/#proposing-a-project) or the [team handbook](https://docs.uoftasic.com).

## New teams and open roles

Not every contribution requires writing Verilog or drawing polygons. At the GM we opened four new subteams and four core operations roles — all open to any student via our [Discord]({{ site.organisation.discord }}):

- **SimProc Bring-up Team** — power up, script and characterize our first physical silicon (see our [bring-up announcement](/blog/simproc-silicon-back/)).
- **Hackathon Planning Team** — organizing [IC Hackathon 2027](/blog/ic-hackathon-2027/) for Winter Reading Week (Feb 15–19, 2027) on St. George campus.
- **CanMUX Conference Team** — building the [Canadian Microelectronics Undergraduate eXpo](/blog/canmux-2027/) with UWaterloo, York and UCalgary for Summer 2027 in Toronto.
- **Merch Team (`#merch`)** — design team apparel and gear over the winter break; members vote in late January, and designers earn a **$50 commission** for every design selected for production.
- **UGC Content Team (`#content`)** — producing approachable 16:9 explainers, 9:16 shorts and weekly IC memes inspired by 3Blue1Brown and Veritasium.
- **Core operations roles** — **Treasurer** (~4 hr/wk), **Secretary** (~4 hr/wk), **Webmaster** (~3 hr/wk across `uoftasic.com` and `edu.uoftasic.com`), and **Sponsorship Team** (~3 hr/wk managing industry partnerships).

## Education and tooling

We also walked through our self-paced curriculum at [edu.uoftasic.com](https://edu.uoftasic.com) — now up to **12 live open-source courses** across Core, Analog and Digital tracks, supported by the [UofT ASIC Workbench](/blog/open-source-ic-education/) — as well as the custom [open-source analog EDA tooling](/blog/open-source-analog-eda-tooling/) built by members this fall.

## Guest spotlights

Two guests joined the GM to share national opportunities for undergraduate chip designers:

- **CSSIC 2027 (Mattias Zeni)** — the **Canadian Student Semiconductor Industry Conference**, taking place **January 22, 2027** at Nokia's Ottawa campus in Kanata North. Features keynotes (including Ranovus CEO Hamid Arabzadeh and CPFC Director General Dr. Velko Tzolov), Ciena R&D lab tours, recruiting from Ciena, Nokia, Astera Labs, Marvell, Qualcomm and CPFC, buses and hotel included from Toronto (~$75 entry fee), plus the two-week **#Hacks27 FPGA Networking Challenge** with Nokia and Fidus Systems kicking off January 6. Apply at [cssic.ca/apply](https://cssic.ca/apply).
- **Tape Out (Shehroz)** — a free 6 AM ET weekday semiconductor supply chain brief and Friday *First Chip Jobs Weekly* board read by ~1,000 industry engineers and students, with an open offer to feature UofT ASIC student tapeouts. Subscribe at [tapeout.substack.com](https://tapeout.substack.com).
