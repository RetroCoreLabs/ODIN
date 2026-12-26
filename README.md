<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Odin-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/Odin.svg">
    <img alt="ODIN" src="assets/Odin.svg" width="420">
  </picture>
</p>

# ODIN

**ODIN is a CPU card for the Norsk Data ND-100 bus: the ND-120 CPU, rebuilt in Verilog, runs in an FPGA
on a card that plugs into slot 1 of a real ND crate or of the [Bifrost](https://github.com/RetroCoreLabs/Bifrost)
backplane.**

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![Docs site](https://img.shields.io/badge/docs-retrocorelabs.github.io%2FODIN-1f6feb)](https://retrocorelabs.github.io/ODIN/)
[![Board: rev1](https://img.shields.io/badge/board-rev1%20ready%20to%20order-2ea043)](hardware/kicad/rev1/ODIN-manufacturing/README.md)
[![KiCad 9](https://img.shields.io/badge/KiCad-9-314cb0)](hardware/kicad/rev1/)
[![JLCPCB: 146 USD for 5](https://img.shields.io/badge/JLCPCB-146%20USD%20for%205-f39c12)](docs/COST.md)

[Why it exists](#why-it-exists) · [How it works](#how-it-works) · [Status](#status) ·
[The board (rev1)](#the-board-rev1) · [Documentation](#documentation) · [Related repositories](#related-repositories)

This repository holds the card's **KiCad hardware** and its design documents. The CPU itself is the
ND-120 in Verilog from the [nd-120](https://github.com/RetroCoreLabs/nd-120) repository.

Documentation site, with search and every document in a menu: <https://retrocorelabs.github.io/ODIN/>.
Source and issues: <https://github.com/RetroCoreLabs/ODIN>.

![ODIN rev1: the card in 3D, with the Tang Nano 20K, the bus latches and drivers, and the DIN 41612 C connector on the right](docs/images/odin-rev1-3d-iso.png)

**[Open the interactive BOM](https://retrocorelabs.github.io/ODIN/docs/hardware/odin-rev1-ibom.html)**: board
front and back with every part, track and net. Files to order the board and what it costs are under
[The board (rev1)](#the-board-rev1).

## Why it exists

The ND-100 family is a Norwegian 16-bit minicomputer range from the 1970s and 1980s. The ND-120 CPU
(the 3202D board) is the heart of the later machines, and working ones are getting rare. The
[nd-120](https://github.com/RetroCoreLabs/nd-120) project has rebuilt that CPU in Verilog, and SINTRAN III
boots on it in an FPGA. ODIN takes that CPU out of the simulator and puts it **on the real bus**:

- as the **bus master** in slot 1, driving the address and data lines BD0-23 and the bus handshake;
- as the **bus control unit** that answers interrupts and grants DMA through the daisy chains;
- as the **memory** that device cards such as [LOKI](https://github.com/RetroCoreLabs/LOKI) DMA into.

Together the three RetroCore Labs boards make a complete small ND-100: **ODIN** (CPU), **LOKI**
(disc, floppy and tape controller), and **Bifrost** (the 4-slot backplane they plug into).

## How it works

<p align="center">
  <img alt="ODIN block diagram: the Tang Nano 20K runs the ND-120 CPU; ODIN's 3.3 V latches, decoders and drivers connect it to the ND-100 bus on the DIN 41612 C connector" src="docs/images/odin-block-diagram.png" width="900">
</p>

- **The FPGA is a plug-in module.** A Sipeed Tang Nano 20K (GW2AR-18) sits in two sockets on the card
  and runs the ND-120 core. Its SDRAM is the on-board memory, its microSD the storage and its USB-C the
  console and programming port.
- **34 pins are not 60 bus lines.** The Tang has 34 free pins and a CPU card needs about 60 bus
  signals. ODIN uses the scheme LOKI proved: an 8-bit internal bus DBUS0-7 with latches and buffers on
  it, chosen by a 3-bit port address and read/write strobes, plus direct pins for the strobes that
  must react within one bus tick. 31 of the 34 pins are used.
- **No Tang pin touches the 5 V bus.** Every bus line goes through a driver, buffer or MOSFET:
  74LVT16245B drivers (64 mA, 5 V tolerant) for BD0-23, open-drain MOSFETs for the control lines,
  Schmitt-trigger receivers for the inputs, and a 74AHCT125 on 5 V for the daisy-chain heads.
- **Power from the bus.** +5 V from the C connector through a 2 A fuse feeds the card and, through a
  diode, the Tang, so the bus never back-feeds a PC on the Tang's USB.

The full pin map, port map and timing: [docs/BUS-INTERFACE.md](docs/BUS-INTERFACE.md).

## Status

Only what has been checked:

- **Board rev1: designed, checked and ready to order; not fabricated yet.** Schematic (7 sheets) and
  4-layer PCB done; KiCad ERC 0 errors, DRC 0 violations, 0 unconnected, schematic and board agree.
  Gerbers, BOM and placement file for JLCPCB are made, and the placement file is checked against
  JLCPCB's own footprints (every part on its pads, pin 1 on pin 1).
- **CPU core:** the ND-120 runs SINTRAN on the Tang at 20.25 MHz today (in the
  [nd-120](https://github.com/RetroCoreLabs/nd-120) repo). The original 39.3216 MHz clock is not
  reachable on the Tang (about 23 MHz at most); rev1 is the bring-up board for the bus interface, and
  the same electrical design carries over to a later board with an Artix-7.
- **Gateware for the bus interface: not written yet.** What it has to do is specified in
  [BUS-INTERFACE.md](docs/BUS-INTERFACE.md) section 8.
- **Control panel:** the connector and its 3.3 V link are on the board; the protocol to a panel (the
  CYD display) is a future extension. Open items: [TODO.md](TODO.md).

## The board (rev1)

**[Open the interactive BOM](https://retrocorelabs.github.io/ODIN/docs/hardware/odin-rev1-ibom.html)**: board
front and back with every part, track and net; click a row to light up its parts.

[![Interactive BOM of ODIN rev1: parts list on the left, board front and back on the right](docs/hardware/odin-rev1-ibom.png)](https://retrocorelabs.github.io/ODIN/docs/hardware/odin-rev1-ibom.html)

| | |
|---|---|
| Size | 99.8 x 98.46 mm, 4 layers (signals outside, GND and +3V3 planes inside), 1.6 mm |
| Parts | 101 on the top side, 27 BOM lines, every one with an LCSC number; the Tang is bought separately |
| Bus connector | J1, DIN 41612 type C, 96 pins, right-angle male, at the same place as on LOKI |
| Cost | JLCPCB's quote for five boards, green, Economic PCBA: PCB 8.00 + PCBA 138.03 = **146.03 USD, 29.21 USD a board**, without the Tang Nano 20K: [docs/COST.md](docs/COST.md) |
| Files for JLCPCB | gerbers, BOM and placement file in [hardware/kicad/rev1/ODIN-manufacturing](hardware/kicad/rev1/ODIN-manufacturing/README.md), with the check to do in JLCPCB's preview before paying |
| Schematic | [PDF, 7 sheets](docs/hardware/odin-rev1-schematic.pdf) |
| 3D | [whole board, STEP](hardware/kicad/rev1/3d/ODIN-rev1.step); Tang Nano 20K stand-in model in `hardware/kicad/rev1/3d/` |

**Order with a green solder mask:** another colour moves the 4-layer board to Standard PCBA and the
same five boards cost 198.79 USD.

**Fitting the Tang Nano 20K:** USB-C to the left board edge, the end away from the bus connector, as the
silkscreen shows (USB-C outline and arrow).

<p align="center">
  <img alt="ODIN rev1 seen from the top" src="docs/images/odin-rev1-3d-top.png" width="49%">
  <img alt="ODIN rev1 seen from the back, with the ODIN logo" src="docs/images/odin-rev1-3d-bottom.png" width="49%">
</p>

![ODIN rev1 schematic, bus control sheet](docs/images/odin-rev1-schematic.png)

## Repository layout

| Path | What is there |
|---|---|
| `hardware/kicad/rev1/` | KiCad 9 project: `ODIN.kicad_pro`, the 7 schematic sheets, `ODIN.kicad_pcb` |
| `hardware/kicad/rev1/ODIN-manufacturing/` | gerbers, BOM and placement file for JLCPCB, with their README |
| `hardware/kicad/rev1/3d/` | STEP of the whole board, the Tang Nano 20K model and its FreeCAD source |
| `hardware/kicad/rev1/footprints/`, `symbols/` | the DIN 41612 connector and the panel connector drawn for this board |
| `docs/` | the documents below; `docs/hardware/` the interactive BOM and the schematic PDF; `docs/images/` pictures |
| `assets/` | the ODIN logo |
| `docs-site/`, `.github/workflows/docs.yml` | the documentation site |

## Documentation

| Document | What it covers |
|---|---|
| [Bus interface](docs/BUS-INTERFACE.md) | rev1 specification: the pin problem, Tang pin map, port map, bus side, power, control-panel UART, mechanics, schematic, what the gateware must do |
| [Planning](docs/PLAN.md) | what the 3202D does on the C connector, FPGA and on-board memory options, cost estimates for each option |
| [Cost](docs/COST.md) | JLCPCB's quote for five boards, every fee, and the Standard PCBA comparison |
| [Manufacturing files](hardware/kicad/rev1/ODIN-manufacturing/README.md) | what to upload, order settings, JLCPCB limits, stock, the placement check and what to look at in the preview |
| [Open items](TODO.md) | before ordering, gateware, later, and rev 2 (including the cable to the CYD panel) |

### Related repositories

| Repo | Role |
|---|---|
| [nd-120](https://github.com/RetroCoreLabs/nd-120) | the ND-120 CPU in Verilog that runs on ODIN, its simulations and the Tang Nano 20K gateware |
| [Bifrost](https://github.com/RetroCoreLabs/Bifrost) | the 4-slot ND-100 backplane; ODIN goes in slot 1 |
| [LOKI](https://github.com/RetroCoreLabs/LOKI) | the device card: disc, floppy and tape controllers that DMA into ODIN's memory |
| [NDInsight](https://github.com/RetroCoreLabs/NDInsight) | ND manuals, bus signal references and analysis the designs are based on |

## Documentation site

<https://retrocorelabs.github.io/ODIN/> is built from the Markdown files of this repository by MkDocs
with the Material theme, on every push to `main` (`.github/workflows/docs.yml`). What is on the site
and what is left out is in `docs-site/mkdocs.yml`. Build it before pushing a change to a document, into
a folder outside the checkout; it must end without a warning:

```
python -m venv ../odin-site-venv
../odin-site-venv/bin/pip install -r docs-site/requirements.txt
../odin-site-venv/bin/mkdocs build --strict -f docs-site/mkdocs.yml -d ../odin-site-out
```

On Windows the two programs are in `..\odin-site-venv\Scripts\`.

## Licence

MIT - see [LICENSE](LICENSE). Copyright Ronny Hansen, 2026. Third-party files keep their own
licences: the DIN 41612 connector model `hardware/kicad/rev1/3d/5650473-5.stp` is TE Connectivity's.
