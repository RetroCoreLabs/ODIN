<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Odin-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/Odin.svg">
    <img alt="ODIN" src="assets/Odin.svg" width="420">
  </picture>
</p>

# ODIN - ND-120 CPU card for the ND-100 bus

ODIN puts the ND-120 CPU (the Norsk Data 3202D board, reconstructed in Verilog in the
`nd-120` repo) in an FPGA on a card for the ND-100 C connector. It sits in slot 1 of the
Bifrost backplane, or of a real ND crate, and is the bus master, the bus control unit and the
on-board memory that device cards such as LOKI use for DMA.

Target: the original 39.3216 MHz CPU clock, so every bus cycle is tick-for-tick the 3202D's.

Status: rev1 schematic done (Tang Nano 20K carrier, 7-sheet hierarchy, PDF in
[docs/hardware/odin-rev1-schematic.pdf](docs/hardware/odin-rev1-schematic.pdf)); PCB routed (4 layers, DRC clean); JLCPCB files made and placement-checked
([hardware/kicad/rev1/ODIN-manufacturing](hardware/kicad/rev1/ODIN-manufacturing/README.md),
[interactive BOM](docs/hardware/odin-rev1-ibom.html)). Five assembled boards cost $146.03 at JLCPCB
(green mask, Economic PCBA) without the Tang Nano 20K: [docs/COST.md](docs/COST.md). Open items: [TODO.md](TODO.md).
See [docs/BUS-INTERFACE.md](docs/BUS-INTERFACE.md) for the bus interface spec and [docs/PLAN.md](docs/PLAN.md) for the FPGA, memory and cost planning.

![ODIN rev1 PCB](docs/images/odin-rev1-3d-iso.png)

![ODIN rev1 schematic, bus control sheet](docs/images/odin-rev1-schematic.png)

Documentation site: <https://retrocorelabs.github.io/ODIN/> (search, page tree, every document of this
repository; built by `.github/workflows/docs.yml` on every push to `main`).

Part of RetroCore Labs: LOKI (device card), Bifrost (backplane), ODIN (CPU card).

Copyright Ronny Hansen, 2026.
