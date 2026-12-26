# ODIN - planning: bus interface, FPGA and on-board memory

Status: research and planning, 2026-12-17. The rev1 (Tang Nano 20K) schematic is done, see
[BUS-INTERFACE.md](BUS-INTERFACE.md). Decisions still open are listed at the end.

ODIN is the CPU card of the RetroCore ND-100 family: the ND-120 CPU (the 3202D board,
reconstructed in Verilog in the [`nd-120`](https://github.com/RetroCoreLabs/nd-120) repo) in an FPGA, on a card that plugs into the
ND-100 C connector of slot 1 - on [Bifrost](https://github.com/RetroCoreLabs/Bifrost), or in a real ND crate. It is the opposite of [LOKI](https://github.com/RetroCoreLabs/LOKI):
LOKI is a device on the bus, ODIN is the bus master, the bus control unit (BCU) and the
on-board memory that device cards DMA into.

Sources used (all local):

- [`nd-120/Verilog/docs/nd-bus-interface-3202d.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/docs/nd-bus-interface-3202d.md) - every C-plug signal of the 3202D, from
  the RTL (READ/PROBE/DOC tags as in that file).
- [`nd-120/Verilog/docs/bus-timing-vs-clock-analysis.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/docs/bus-timing-vs-clock-analysis.md) - bus timing in ticks of the CPU
  clock.
- [`nd-120/Verilog/fpga/README.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/fpga/README.md) and [`nexys4ddr/timing-analysis/TIMING_CLOSURE_REPORT.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/fpga/nexys4ddr/timing-analysis/TIMING_CLOSURE_REPORT.md) -
  measured CPU clock ceilings per FPGA.
- [`nd-120/Verilog/docs/cga-idb-loop-timing.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/docs/cga-idb-loop-timing.md) - the combinational loop that limits timing.
- [LOKI `docs/BUS-INTERFACE-HW.md`](https://github.com/RetroCoreLabs/LOKI/blob/main/docs/BUS-INTERFACE-HW.md) - the drive review (49 mA / 39 mA) and the parts chosen.
- [Bifrost `docs/DESIGN.md`](https://github.com/RetroCoreLabs/Bifrost/blob/main/docs/DESIGN.md) - the termination this card drives into.

## 1. What the 3202D does on the C plug

All lines are active low. The 3202D is the head of every daisy chain: it has OUTIDENT and
OUTGRANT but no IN pins.

| Group | Signals | Direction | 3202D output stage |
|---|---|---|---|
| Address/data | BD0-23 | both | 3 x 74AS648 (registered transceivers) |
| Shared handshake | BAPR, BDAP, BINPUT, BDRY, SEMRQ | both (also driven by DMA masters and memory) | open collector 7407 / 7438 |
| CPU-only strobes | BIOXE, BINACK, BERROR | out (BIOXE also read back) | 74F241 3-state |
| Arbitration | BREF, BMEM | out | open collector |
| Status/reset | RUN, BMCL | out | open collector 7407 / 7406 |
| Chains | OUTIDENT, OUTGRANT | out | 74F241 / 74F00 gate, push-pull |
| Requests | BREQ, BINT10-13, BINT15 | in | 74244 33C / 5C receivers |
| Panel | LOAD, CONTINUE, STOP, RESTART | in | 74244 33C |
| Other inputs | BPERR (disabled in the RTL), POWSENSE (ignored in the RTL) | in | - |

Things the RTL shows that matter for the card:

- **The board hears itself:** its internal copy of every two-way line is its own output ANDed
  with the bus line (`ND3202D.v:980-987`). So every shared line needs a driver and a receiver.
- **Inputs go through sync registers** (two Am29C821, the `...25/50/75` stages) clocked by the
  bus clock. In the FPGA these already exist in the RTL; ODIN only has to deliver the raw
  level to an FPGA pin.
- **The on-board memory answers DMA** from cards such as LOKI (BDAP in, BDRY out), and the BCU
  makes refresh (BREF/BMEM) and the bus time-out (BERROR + BDRY pulse).
- **CPU clock = bus clock.** Every short bus edge is a count of CPU clock ticks. At the
  original 39.3216 MHz one tick is 25.43 ns. Running ODIN's CPU at 39.3216 MHz makes every
  bus cycle tick-for-tick the 3202D's (bus-timing analysis, section 3). Refresh and the
  time-out are already in real time on every clock (Part A of that analysis).

FPGA pins for the bus: 24 BD + 2-3 transceiver controls + 12 open-drain outputs + about 18
receivers + 2 chain outputs = **about 60 pins**.

## 2. Bus interface parts

The electrical problem is the same as on LOKI: the backplane terminates every line at both
ends (Bifrost / ND sheet 880630), so holding a line low takes about **49 mA** (control lines,
180/390 ohm each end) or **39 mA** (BD, 220/330 ohm), at 0.4 V. No FPGA pin can sink that,
and no FPGA pin tolerates 5 V. ODIN reuses LOKI's reviewed choices; stock is JLCPCB's on
2026-12-17.

| Function | Part | Why | LCSC (stock) |
|---|---|---|---|
| BD0-23 | 2 x Nexperia 74LVT16245BDGG | 64 mA sink at 0.55 V, 5 V tolerant, Ioff (unpowered card does not load the bus), 3-state at power-up | C458772 (14,028) |
| 12 open-drain outputs (BAPR, BDAP, BINPUT, BDRY, SEMRQ, BIOXE, BINACK, BERROR, BREF, BMEM, RUN, BMCL) | DMG1012T-7 N-MOSFET each, 100 k gate pull-down | Sinks the 49 mA easily, own source to ground, no body-diode path to the 3.3 V rail | C20512 (38,970) |
| About 18 receivers | SN74LV14A (Schmitt, Ioff) - or 74LVC14A | Hysteresis as ND recommends; Ioff matters because six lines sit on +5 V standby while the card may be off | C7780 (58,774) / C6065 (7,416) |
| OUTIDENT, OUTGRANT | SN74AHCT125 on +5 V | Push-pull 5 V into the next card's input, TTL input from a 3.3 V pin | C155176 (5,061) |

Notes:

- **BIOXE, BINACK, BERROR are 3-state on the 3202D**, but they only ever pull low against the
  termination (BERROR's driver input is tied to GND). Open drain gives the same bus levels.
- **Receiver choice:** SN74LV14A guarantees Ioff (5 uA, 0-5.5 V) but its VT+ can reach
  2.31 V at 3.3 V, close to ND's 2.4 V minimum high (the terminated lines actually rest at
  3.0-3.4 V). 74LVC14A has better thresholds but no Ioff figure. Same trade-off LOKI made;
  decide in the schematic.
- **Configuration safety (Xilinx):** during configuration the I/O have weak pull-ups unless
  PUDC_B is tied high. Tie PUDC_B high so that the 100 k gate pull-downs keep every MOSFET off,
  and give the 74LVT16245 /OE a pull-up, until the design has loaded.
- **Timing at 39.3 MHz:** one tick is 25.4 ns. A MOSFET switches in a few ns and the
  74LVT16245 adds about 3-4 ns (typical, check datasheet). The RTL's register stages already
  absorb this; outputs should be registered in the IOB.
- **Pull-ups on the card:** the 3202D carries RN3 1 k pull-ups on BINT, LOAD, CONTINUE and
  RESTART, but Bifrost terminates those lines on the backplane. Leave footprints, not fitted,
  for use in a crate whose termination is not known.

## 3. FPGA: what can run the core at about 40 MHz

The core has one critical path everywhere: the full microcycle, WCS microcode BRAM through
decode, ALU, TRAP, PALs and MIC to the register-file clock-enables, about 30 logic levels
with no register in between. Only a pipeline would break it, which would cost
cycle-faithfulness. So the question is purely how fast a fabric runs 30 levels.

Measured in the nd-120 repo ([`Verilog/fpga/README.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/fpga/README.md)):

| Fabric | Measured | On silicon |
|---|---|---|
| Artix-7 -1 (xc7a100t, Nexys 4 DDR) | 29-30 levels, ~0.73 ns/level, 21.7 ns path. Closes 45.45 MHz default flow, 50 MHz with phys_opt | SINTRAN at 45.45 MHz (4 h soak) and 50 MHz; deployed at 33.3 MHz with cache |
| Artix-7 -1 (xc7a35t, QMTECH) | Closes 20 MHz with +4.6 ns; ceiling not measured | not run yet |
| Gowin GW2AR-18 (Tang Nano 20K) | 32 levels, ~1.5 ns/level, Fmax 22.9 MHz | SINTRAN at 20.25 MHz |
| Cyclone V (MiSTer) | not measured | SINTRAN at 20 MHz |
| Gowin GW5A (Tang Primer 25K), Lattice ECP5 | never built | - |

Conclusion: **only the 28 nm Xilinx 7-series fabric is proven above 40 MHz.** A -1 part has
already booted SINTRAN at 45-50 MHz; a -2 part should add margin at 39.3 MHz (estimate, not
measured). The Gowin GW2A runs at about half the speed and cannot reach 40 MHz without
breaking the microcycle. GW5A and ECP5 would need a build to know.

Requirements for the part: about 13 k LUT6 for CPU + memory bridge + storage (QMTECH build:
12,619 LUTs, 22 BRAM tiles, cache off), room for the cache, about 130 I/O at 3.3 V (60 bus,
about 40 memory, SD, console/panel UARTs, LEDs, debug), Vivado's free edition.

Candidates at JLCPCB on 2026-12-17 (price for 1 piece, stock):

| Part | LUT6 / BRAM36 | Package | Price, stock | Comment |
|---|---|---|---|---|
| XC7A35T-2FGG484I | 20,800 / 50 | 23x23 BGA, 1.0 mm | $24.31, 504 | Fits the core with margin; cheapest -2 |
| XC7A50T-2FGG484I | 32,600 / 75 | same | $34.55, 166 | Room for cache and debug ILA |
| XC7A100T-2FGG484I | 63,400 / 135 | same | $51.76, 1,043 | Same die as the Nexys that boots at 45-50 MHz |
| XC7S50-2CSGA324I | 32,600 / 75 | 15x15 BGA, 0.8 mm | $63.42, 58 | Spartan-7, same fabric, no advantage here |
| XC7A35T-2FTG256C | 20,800 / 50 | 17x17 BGA, 1.0 mm | $89.10, 76 | Smaller package, much dearer |

The FGG484 prices are low for these parts; confirm the listing before relying on them. All
are BGA: JLCPCB assembles BGA, and a 484-ball part with about 130 I/O used routes on 6 layers
(4 may do, to be checked in layout).

Clock: no special oscillator is needed. A 50 MHz (or 100 MHz) oscillator into the MMCM with
M = 39.125, D = 2 (D = 4 for 100 MHz), CLKOUT0 = 24.875 gives 39.321608 MHz, 0.2 ppm from the
original crystal.

### Plug-in module instead of an FPGA on the card

| Module | For | Against |
|---|---|---|
| Tang Nano 20K | Cheapest; SINTRAN already boots on it; the rig already exists | 22.9 MHz Fmax - cannot reach 40 MHz. Too few header pins for direct BD: the LOKI rig already uses 33 wires and needs latches like LOKI's |
| QMTECH XC7A35T SDRAM core board (or the XC7A100T Wukong) | Artix-7, 32 MB SDRAM on the module, about 100 I/O on two 2.54 mm headers, the `qmtech-a35t` target already builds with timing met; ODIN would need no BGA and could be 2-4 layers | -1 speed grade; its SDRAM bridge runs at 2x the CPU clock and caps at 66.7 MHz, so 40 MHz needs bridge work; module height on the card; module price and supply are outside JLCPCB |

## 4. On-board memory

The 3202D decodes on-board memory in the bottom **2M words = 4 MB** (`PAL_44445B.v:85`).
That is the whole on-board space: more on-board RAM could not be addressed as main store. 8 MB
in total therefore means 4 MB on ODIN plus memory over the bus. Block RAM cannot do it: an
XC7A100T has 4.86 Mbit (about 607 KB) in total, and the microcode store and cache need most of
the smaller parts' BRAM.

| Option | Speed | Cost | RTL work |
|---|---|---|---|
| **A. Async SRAM, ISSI IS61WV204816BLL-10TLI** (2M x 16, 10 ns, TSOP-48) | 10 ns access: one read or write fits in one 25.4 ns tick with FPGA pad delays. No refresh, fully deterministic | $28.26, 193 in stock (C1349134). One chip = the full 4 MB | Simplest bridge of all; parity computed as in pack16 |
| **B. SDRAM, Winbond W9825G6KH-6** (32 MB, 16-bit, 166 MHz) | About 40-60 ns per random access plus refresh collisions; needs its own faster clock domain | $5.32, 2,866 in stock (C62246) | The existing sheet-49 bridge (QMTECH, MiSTer, MEGA65) runs at 2x CPU clock and caps at 66.7 MHz (about 33 MHz CPU). For 40 MHz: run it at 80 MHz, or decouple it behind a small cache as the Nexys DDR2 build does |
| **C. HyperRAM / PSRAM** | Fast, few pins | IS66WVH8M8 not in stock at JLCPCB | New controller |
| **D. Memory card on the ND-100 bus** | Bus cycles: 200-320 ns for a CPU access on a real ND-100, 550-650 ns for DMA | Own PCB | Uses the bus logic that is already in the RTL. Gives the space above 2M words (the bus has 24 address bits: 16M words) |

Recommendation: **A (one IS61WV204816 SRAM = 4 MB on-board, fast and simple)**, optionally
with **D later** for memory beyond 4 MB, exactly like a real ND-120 with an extra memory card.
B is the cheaper alternative if the SRAM price or stock is a problem; it costs RTL work at
40 MHz. Option A also fits the module path: the SRAM sits on ODIN next to the module.

## 5. Verilog work for 40 MHz

1. **CPU clock 39.3216 MHz** from the MMCM (above). Bus edges then equal the 3202D's.
2. **Memory bridge** for the chosen RAM: SRAM bridge (new, small), or the SDRAM bridge moved
   to its own clock with a cache/handshake seam.
3. **Cut the CGA IDB ring in RTL** (`cga-idb-loop-timing.md`). Today the tools break the loop
   automatically, which makes every CPU slack figure a floor; at 40 MHz the margin must be
   real.
4. **Bus I/O wrapper:** register outputs in the IOB, drive MOSFET gates and the LVT16245
   DIR/OE, bring receivers in as raw levels into the existing sync stages; BMCL/RUN/BERROR as
   open drain.
5. **Timing closure at 25.4 ns** with a WNS gate (Vivado refuses a bitstream over negative
   slack). The -1 Nexys closed 22 ns with the default flow, so a -2 part at 25.4 ns should
   close; to be shown by a build.

## 6. Proposed path

1. **Bus bring-up first, on what exists:** finish the Tang Nano 20K rig against LOKI (bus
   protocol, DMA into CPU memory, IDENT) at the Tang's 20 MHz. No new hardware needed.
2. **Verilog at 40 MHz on the Nexys 4 DDR** (already boots at 45 MHz): add the 39.3216 MHz
   clock, cut the IDB ring, write the SRAM bridge, measure with a -2 target in Vivado
   (an XC7A35T-2 or XC7A100T-2 build for the ODIN pinout, no board needed).
3. **ODIN rev1 PCB:** XC7A35T-2 or XC7A100T-2 (FGG484) on the card, one IS61WV204816 SRAM,
   the bus interface of section 2, QSPI configuration flash, JTAG header, USB-UART console,
   microSD, panel/console UART in the RCL pinout, Odin logo on the silkscreen. Same mechanics
   as LOKI: C connector only, size to be fixed with the card guide in mind.
   Alternative rev1: a carrier for a QMTECH Artix-7 module (2-4 layers, no BGA), then rev2 with
   the FPGA on the card.

## 7. Cost estimates (5 boards, JLCPCB, 2026-12-17)

**Superseded for rev1 by JLCPCB's real quote:** $146.03 for five assembled boards (green mask,
Economic PCBA) without the Tang Nano 20K, in [COST.md](COST.md). The estimates below are the planning figures for all options.

Part prices are JLCPCB's 1-piece prices on 2026-12-17. PCB and assembly figures are
**estimates**: the bare-board prices are guesses for a LOKI-sized card (about 160 x 100 mm)
until JLCPCB's instant quote is run on a real outline, and module prices are AliExpress
listings. Shipping, VAT and customs are not included.

Common to every option, per board:

| Item | Price |
|---|---|
| 2 x 74LVT16245B (C458772) | $1.29 |
| 12 x DMG1012T-7 (C20512) | $0.87 |
| 3 x SN74LV14A (C7780) | $0.45 |
| SN74AHCT125 (C155176) | $0.45 |
| C connector, HCTL HC-CZ254-3-32-W-12.89-G0-M (C53054908) | $1.69 |
| CH343P USB-UART (C2846043) | $0.99 |
| Passives, LEDs, USB-C, microSD socket, headers (estimate) | about $4.00 |
| **Bus interface + I/O** | **about $9.75** |
| W25Q128JVSIQ config flash (C97521, Basic) | $2.08 |
| 50 MHz oscillator (C717684) | $0.52 |
| Regulators 1.0 / 1.8 / 3.3 V with inductors (TPS62A01, TLV62569, LDO; estimate) | about $1.50 |
| **FPGA support (on-board FPGA only)** | **about $4.10** |

Main parts, per board:

| Part | Price |
|---|---|
| XC7A35T-2FGG484I (C1521727) | $24.31 |
| XC7A50T-2FGG484I (C506728) | $34.55 |
| XC7A100T-2FGG484I (C410276) | $51.76 |
| IS61WV204816BLL-10TLI SRAM, 4 MB (C1349134) | $28.26 |
| W9825G6KH-6 SDRAM, 32 MB (C62246) | $5.32 |
| QMTECH XC7A35T SDRAM core board (AliExpress, estimate) | about $50 |
| Tang Nano 20K (estimate) | about $27 |

Fab and assembly assumptions:

- On-board BGA: 6-layer PCB (estimate $70 for 5) and **Standard PCBA** (BGA needs it):
  setup $25.56, stencil $8.21, X-ray $1.64 per board, about 12 Extended parts at $3.07, the
  C connector's 96 through-hole joints at $0.0164 each plus $3.58 labour, plus about $10 for
  SMT joints - about $100 for 5 boards.
- Module carriers: 4-layer PCB (estimate $35 for 5), **Economic PCBA**, about $54 for 5
  boards. The module itself is bought separately and plugged in.

Totals for 5 assembled boards:

| Option | Memory | Parts | PCB | Assembly | **Total** | Per board | Reaches 40 MHz? |
|---|---|---|---|---|---|---|---|
| XC7A35T-2 on board | SRAM 4 MB | $332 | $70 | $100 | **about $500** | $100 | Yes, expected (-2 part) |
| XC7A35T-2 on board | SDRAM 32 MB | $217 | $70 | $100 | **about $390** | $78 | Yes, after SDRAM bridge work |
| XC7A50T-2 on board | SRAM 4 MB | $383 | $70 | $100 | **about $555** | $111 | Yes, expected |
| XC7A50T-2 on board | SDRAM 32 MB | $269 | $70 | $100 | **about $440** | $88 | Yes, after bridge work |
| XC7A100T-2 on board | SRAM 4 MB | $469 | $70 | $100 | **about $640** | $128 | Yes, expected (Nexys die) |
| XC7A100T-2 on board | SDRAM 32 MB | $355 | $70 | $100 | **about $525** | $105 | Yes, after bridge work |
| QMTECH XC7A35T module carrier | SDRAM on module | $304 | $35 | $54 | **about $390** | $78 | Uncertain: -1 part, bridge work |
| Tang Nano 20K carrier | SDRAM on module | $197 | $35 | $54 | **about $285** | $57 | No (about 23 MHz) |

What moves the numbers most:

- **Memory:** SRAM instead of SDRAM adds about $23 a board ($115 for 5).
- **FPGA size:** XC7A35T to XC7A100T adds about $27 a board ($137 for 5).
- **BGA on the card** costs Standard PCBA and 6 layers (about $80 more for 5 than a module
  carrier in fab and assembly), but removes the $50 module from every board.
- With a module carrier, an on-board SRAM does not fit: the headers have about 90 usable pins
  and the bus (60) plus SRAM (41) need about 100. The carrier uses the module's SDRAM.
- Assembling only 2 of the 5 boards cuts the parts cost by 60 % but not the fixed fees
  (setup, stencil, PCB).

## 8. Decisions needed

1. FPGA on the card (BGA, 6 layers) or a plug-in Artix-7 module for rev1?
2. Which part: XC7A35T-2 (cheapest, fits) or XC7A100T-2 (same die as the board that already
   runs 45-50 MHz, room for cache and debug)?
3. On-board memory: SRAM (4 MB, fast, about $28) or SDRAM (32 MB chip, cheap, RTL work)?
4. Console and panel: USB-UART plus the RCL UART connector for a control-panel board, or also
   the CPU A plug (console RS-232, panel contacts) later?
5. Receivers: SN74LV14A (Ioff) or 74LVC14A (better thresholds)?
