# ODIN rev1 - bus interface specification (Tang Nano 20K carrier)

Status: specification for the rev1 schematic, 2026-12-17.

ODIN rev1 is a carrier for a **Sipeed Tang Nano 20K** that turns it into an ND-120 CPU card for
slot 1 of an ND-100 bus ([Bifrost](https://github.com/RetroCoreLabs/Bifrost) or a real crate, C connector only). The Tang runs the [nd-120](https://github.com/RetroCoreLabs/nd-120)
core (SINTRAN boots on it at 20.25 MHz today). The board carries the bus drivers and receivers;
everything else - the CPU, its on-board memory (the Tang's SDRAM), storage (the Tang's microSD)
and the console (the Tang's USB-UART) - stays on the Tang.

The 40 MHz target of [PLAN.md](PLAN.md) is not reachable on the Tang (Fmax about 23 MHz). rev1 is
the bring-up board for the bus interface; the electrical design carries over to a later board
with an Artix-7 on it.

**github.io:** the documents of the repository are published at
<https://retrocorelabs.github.io/ODIN/> by `.github/workflows/docs.yml` on every push to `main`
(MkDocs, set up in `docs-site/`). The interactive BOM is at
<https://retrocorelabs.github.io/ODIN/docs/hardware/odin-rev1-ibom.html>; the files for JLCPCB
(gerbers, BOM, placement) are listed in the
[manufacturing README](../hardware/kicad/rev1/ODIN-manufacturing/README.md).

## 1. The pin problem and how it is solved

The Tang's two 20-pin headers expose **34 FPGA pins** (Sipeed datasheet: "2x20P 2.54 mm DIP pin
headers with 34 free IOs"). A CPU card needs about 60 bus signals (PLAN.md section 1). ODIN uses
the architecture [LOKI](https://github.com/RetroCoreLabs/LOKI) already proved: an 8-bit internal bus **DBUS0-7** with latches and buffers
hanging off it, plus direct pins only for the strobes that must react within one bus tick.

The latches and buffers are not given a pin each. A 3-bit port address **PA0-2** with a read
strobe **/RD** and a write strobe **/WR** goes to two 74LVC138 decoders: the read decoder
enables one source onto DBUS, the write decoder clocks one latch from DBUS. Seven pins select
eight read and eight write ports.

| Path | Parts | Tang pins |
|---|---|---|
| Internal data bus | DBUS0-7 | 8 |
| Port select | PA0-2, /RD, /WR -> U17 (read) and U18 (write) 74LVC138 | 5 |
| BD0-23 out: CPU address and write data onto the bus | write ports 0-2 -> U1-U3 74LVC574 -> U4/U5 74LVT16245B | /BD_OE: 1 |
| BD0-23 in: read data, DMA address and DMA write data | U6-U8 74LVC574 on the bus lines -> read ports 0-2 | CAP_STROBE: 1 |
| Input latch clock | U9 74LVC1G86: LATCH_CLK = BAPR_IN XOR CAP_STROBE (as LOKI) | - |
| Slow open-drain outputs: BINPUT, BMEM, SEMRQ, BREF, BERROR, BMCL, RUN | write port 3 -> U10 74LVC574 control latch -> Q6-Q12 | /OE_CTL: 1 |
| Fast open-drain outputs: BAPR, BDAP, BIOXE, BDRY, BINACK | U11 74LVC14A -> Q1-Q5 | 5 |
| Fast inputs: BAPR, BREQ, BDAP, BDRY, BINPUT | U12 74LVC14A (Schmitt, inverting) | 5 |
| Slow inputs: BINT10-13, BINT15, SEMRQ, BPARERR, BMEM | read port 3 -> U13 74LVC541A | - |
| Slow inputs: LOAD, CONTINUE, STOP, RESTART, POWSENSE, BIOXE, LOCK and AUTO switches | read port 4 -> U14 74LVC541A | - |
| Daisy chain heads: OUTIDENT, OUTGRANT | U15 74AHCT125 on +5 V | 2 |
| Control-panel UART (RCL CYD P1 pinout) | 1 k series resistors, USBLC6-2SC6 | 2 |
| Spare, on test point TP1 | ball 31 | 1 |
| **Total used** | | **31 of 34** |

Three balls stay with the Tang: 85 (microSD DAT1), 80 (microSD DAT2) and 79 (the WS2812 LED).
They are not connected on ODIN.

Why the fast set is what it is: the address must be captured at the BAPR edge (hardware does it
through the XOR), and the CPU's own cycle waits on BDRY and answers DMA on BDAP. BINPUT is read
directly so the on-board memory knows the direction of a DMA cycle at once. Everything in the
slow set is a level that is held for a whole cycle or longer, so one DBUS transfer (a few tens of
ns at the FPGA's I/O clock) is fast enough.

### Port map

| PA2-0 | Read (/RD low): drives DBUS | Write (/WR low): loads on the rising edge of /WR |
|---|---|---|
| 0 | U6: BD0-7 input latch | U1: BD0-7 output latch |
| 1 | U7: BD8-15 input latch | U2: BD8-15 output latch |
| 2 | U8: BD16-23 input latch | U3: BD16-23 output latch |
| 3 | U13: status 0 | U10: control latch |
| 4 | U14: status 1 | spare (U18 O4, not connected) |
| 5-7 | spare (U17 O5-O7, not connected) | spare (U18 O5-O7, not connected) |

- Read cycle: set PA, release DBUS (input), pull /RD low, sample DBUS after the 74LVC138 and
  buffer delays (74LVC138 about 5 ns, 74LVC541A/574A output enable about 6 ns at 3.3 V), release
  /RD. Never drive DBUS while /RD is low.
- Write cycle: set PA, drive DBUS, pull /WR low, release /WR: the 74LVC574 clocks on the rising
  edge of its /LD line, which is the end of the /WR pulse. Change PA only while /RD and /WR are
  both high, or the decoders glitch onto another port.

| Bit | Control latch (write port 3), 1 = line asserted | Status 0 (read port 3), 0 = asserted | Status 1 (read port 4), 0 = asserted |
|---|---|---|---|
| 0 | BINPUT~ | BINT10~ | LOAD~ |
| 1 | BMEM~ | BINT11~ | CONTINUE~ |
| 2 | SEMRQ~ | BINT12~ | STOP~ |
| 3 | BREF~ | BINT13~ | RESTART~ |
| 4 | BERROR~ | BINT15~ | POWSENSE~ |
| 5 | BMCL~ | SEMRQ~ | BIOXE~ |
| 6 | RUN~ | BPARERR~ | LOCK switch (SW1-1 on) |
| 7 | status LED LED3 | BMEM~ | AUTO switch (SW1-2 on) |

The status buffers pass the raw bus level, so 0 means the line is asserted. The control latch
drives MOSFET gates, so 1 asserts the line. Its outputs are enabled by /OE_CTL, which is pulled
high: after power-up the outputs float and the 100 k gate pull-downs keep Q6-Q12 off.

### LOCK and AUTO switch (SW1)

A 2-position SMD slide DIP switch (SHOU HAN 2.54-2P TPGT, LCSC C6331180) with 10 k pull-ups
(R25, R26) to 3.3 V; ON = closed = low = asserted, read on status 1 bits 6 and 7.

- **AUTO** stands in for the ND-120's EAUTO~ input (A plug c19, tied high in the nd-120 core,
  `ND120_CORE.v`): ON = boot automatically, OFF = stop in OPCOM.
- **LOCK** stands in for the panel key's lock position: the gateware ignores the panel's
  STOP/LOAD/MCL commands while it is on.

Both are read by the gateware; neither touches the bus.

## 2. Tang Nano 20K pin map

Header positions from the rig wiring ([`nd-120/Verilog/fpga/tang-nano-20k/rig/wiredef.json`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/fpga/tang-nano-20k/rig/wiredef.json)),
balls from the Sipeed pin sheet. Left header = J6 on the Tang, right header = J5, USB at the top.
During configuration the Tang's pins float; every strobe and enable on ODIN has a 10 k pull-up
to 3.3 V (R13-R23) and CAP_STROBE a 10 k pull-down (R24), so nothing is driven or clocked until
the design runs.

### Left header (Tang J6) -> ODIN J3

| Pin | Ball | ODIN signal | Dir (Tang view) | Level |
|---|---|---|---|---|
| 1 | 73 | PA0 | out | port address bit 0 |
| 2 | 74 | PA1 | out | port address bit 1 |
| 3 | 75 | PA2 | out | port address bit 2 |
| 4 | 85 | - | - | not connected (microSD DAT1) |
| 5 | 77 | /RD | out | low = selected read port drives DBUS |
| 6 | 15 | BAPR_IN | in | 1 = BAPR~ asserted (Tang LED0 lights when 0) |
| 7 | 16 | BREQ_IN | in | 1 = BREQ~ asserted |
| 8 | 27 | /WR | out | rising edge loads the selected write port |
| 9 | 28 | /OE_CTL | out | low = control latch drives Q6-Q12 |
| 10 | 25 | /BD_OE | out | low = 74LVT16245B drive BD0-23 |
| 11 | 26 | PANEL_TX | out | UART to the panel connector |
| 12 | 29 | PANEL_RX | in | UART from the panel connector |
| 13 | 30 | CAP_STROBE | out | toggles the input latch clock (XOR with BAPR_IN) |
| 14 | 31 | SPARE | - | test point TP1 |
| 15 | 17 | BINPUT_IN | in | 1 = BINPUT~ asserted |
| 16 | 20 | /OUTGRANT_T | out | low = assert OUTGRANT~ |
| 17 | 19 | /OUTIDENT_T | out | low = assert OUTIDENT~ |
| 18 | 18 | /BINACK_OUT | out | low = assert BINACK~ |
| 19 | - | 3V3 | power | Tang 3.3 V out, feeds ODIN's logic |
| 20 | - | GND | | |

### Right header (Tang J5) -> ODIN J2

| Pin | Ball | ODIN signal | Dir (Tang view) | Level |
|---|---|---|---|---|
| 1 | - | 5V | power | from the bus +5 V through F1 and D1 |
| 2 | - | GND | | |
| 3 | 76 | BDAP_IN | in | 1 = BDAP~ asserted |
| 4 | 80 | - | - | not connected (microSD DAT2) |
| 5-12 | 42, 41, 56, 54, 51, 48, 55, 49 | DBUS0-7 | bidir | internal data bus |
| 13 | 86 | BDRY_IN | in | 1 = BDRY~ asserted |
| 14 | 79 | - | - | not connected (WS2812 data) |
| 15 | - | GND | | |
| 16 | - | 3V3 | power | |
| 17 | 72 | /BAPR_OUT | out | low = assert BAPR~ |
| 18 | 71 | /BDAP_OUT | out | low = assert BDAP~ |
| 19 | 53 | /BIOXE_OUT | out | low = assert BIOXE~ |
| 20 | 52 | /BDRY_OUT | out | low = assert BDRY~ |

Pin notes: balls 15-20 drive the Tang's LEDs (LED to 3.3 V through 510 ohm), so those LEDs show
bus activity. Balls 41-56 include the audio amplifier's I2S/enable pins; with no speaker on the
Tang's J4 this is harmless. Balls 81-84 (microSD CLK/CMD/DAT0/DAT3) stay with the Tang's SD card.

## 3. Bus side

C-connector pins from the Bifrost netlist (which follows ND's documents):

| Signal | Pin | ODIN path |
|---|---|---|
| BD0-23 | c3/a3 ... b10 (BD0 c3, BD1 a3, ..., BD16-23 b3-b10) | U4/U5 74LVT16245B (out), U6-U8 74LVC574A (in) |
| BAPR~ | a20 | U11 -> Q1 out; U12 in |
| BDAP~ | c18 | U11 -> Q2 out; U12 in |
| BIOXE~ | c19 | U11 -> Q3 out; status 1 |
| BDRY~ | a19 | U11 -> Q4 out; U12 in |
| BINACK~ | b19 | U11 -> Q5 out |
| BINPUT~ | a18 | control latch -> Q6 out; U12 in |
| BMEM~ | c20 | control latch -> Q7 out; status 0 |
| SEMRQ~ | a17 | control latch -> Q8 out; status 0 |
| BREF~ | a12 | control latch -> Q9 out |
| BERROR~ | b21 | control latch -> Q10 out |
| BMCL~ | b20 | control latch -> Q11 out |
| RUN~ | b14 | control latch -> Q12 out |
| BREQ~ | c12 | U12 in |
| BINT10~, 11~, 12~, 13~, 15~ | a15, c15, a16, c16, c17 | status 0 |
| BPARERR~ | b18 | status 0 |
| LOAD~, RESTART~, CONTINUE~, STOP~ | b12, b13, b15, b16 | status 1 |
| POWSENSE~ | a29, b29, c29 | status 1 |
| OUTIDENT~ | c22 | U15 74AHCT125 |
| OUTGRANT~ | c23 | U15 74AHCT125 |
| +5V | a2, b2, c2, a31, b31, c31 | F1 -> card +5 V |
| GND | a1-c1, a11-c11, a24-c24, a32-c32 | ground |
| Not connected | PA0-3 (c13, a13, c14, a14), INCONTR/INIDENT/INGRANT (a21-a23; the CPU heads every chain), OUTCONTR (c21), BLANK (b17), BCRQ (b22), BMINH (b23), +5V standby, +/-15 V, +12 V, AN_RET | |

Note: [`nd-120/Verilog/docs/nd-bus-interface-3202d.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Verilog/docs/nd-bus-interface-3202d.md) gives BMEM~ as C28; Bifrost, LOKI and the
ND pin lists put BMEM~ on c20 (c28 is +12 V). ODIN follows c20.

### Drive and receive (unchanged from LOKI's drive review)

- Holding a terminated line low takes about 49 mA (control lines) or 39 mA (BD) at 0.4 V.
  74LVT16245B sinks 64 mA. DMG1012T: RDS(on) 0.4 ohm at 2.5 V gate, so 56 mA (worst
  case, line pulled to 0 V) gives about 0.02 V.
- **Open drain everywhere**, including BIOXE, BINACK and BERROR (3-state on the 3202D but only
  ever pulled low against the termination).
- MOSFET gates: fast outputs from a 74LVC14A (its input pulled high = MOSFET off until the Tang
  drives it); latched outputs from the control latch, with a 100 k pull-down on every gate
  (R1-R12) and /OE_CTL pulled high until the design enables it.
- 74LVT16245B: DIR fixed A to B (latch to bus), /OE from /BD_OE with a 10 k pull-up. Ioff: an
  unpowered ODIN does not load the bus.
- Input latches and status buffers read the 5 V bus lines directly (LVC inputs tolerate 5.5 V,
  and have Ioff). The five fast inputs go through 74LVC14A Schmitt inverters, as ND recommends
  hysteresis.
- No termination or pull-ups on the bus lines: Bifrost terminates every line at both ends.

### Level conversion: no Tang pin on the bus

Rule (Ronny Hansen, 2026-12-20): the Tang's pins are 3.3 V and are never connected directly to the
5 V ND-100 bus. As on LOKI, every signal passes through a chip between the two.

Checked on 2026-12-20 against the netlist exported from `ODIN.kicad_sch` (KiCad 9 CLI), for every
pin of the bus connector J1 and of the Tang sockets J2 and J3:

- **No shared net.** The only net that holds both a Tang socket pin and a bus pin is GND.
- **Nothing on 5 V drives a Tang pin.** U1-U14, U17 and U18 are on +3V3, the Tang's own 3.3 V.
  U15 is the only logic chip on +5V_CARD, and the Tang signals are on its inputs only.
- **All 52 bus signal pins end in a chip or a MOSFET** (the three POWSENSE~ pins are one net):

| Bus lines | Pins | Between the Tang and the bus |
|---|---|---|
| BD0-23 | 24 | 74LVT16245B out (U4, U5), 74LVC574A in (U6-U8) |
| BAPR~, BDAP~, BDRY~, BINPUT~ | 4 | DMG1012T drain out, 74LVC14A in (U12) |
| BIOXE~, BMEM~, SEMRQ~ | 3 | DMG1012T drain out, 74LVC541A in |
| BREF~, RUN~, BINACK~, BMCL~, BERROR~ | 5 | DMG1012T drain out, not read back |
| BREQ~ | 1 | 74LVC14A in (U12) |
| BINT10-13~, BINT15~, BPARERR~, LOAD~, RESTART~, CONTINUE~, STOP~, POWSENSE~ | 13 | 74LVC541A in (U13, U14) |
| OUTIDENT~, OUTGRANT~ | 2 | 74AHCT125 on +5V_CARD out (U15) |

- **The 5 V pull-ups stay on the bus side.** RN1, RN2 and R33 (10 k to +5V_CARD) are on bus lines
  that reach only 74LVC541A inputs.
- **Resistors on Tang nets go to +3V3 or GND**: the pull-ups R13-R23 and the pull-down R24. The
  two exceptions are the panel UART series resistors R28 and R29 (section 5), which are not on
  the bus.
- The MOSFET gates are driven at 3.3 V; only the drains are on the bus.

The 5 V tolerance of the LVC and LVT inputs is as given under "Drive and receive"; the datasheets
were not read again for this check.

Two places where a Tang pin meets something that is not a 3.3 V chip, neither of them the bus:
the Tang's 5 V supply pin, fed from +5V_CARD through D1 (section 4), and the panel UART
(section 5).

One effect of the boundary at U15: its inputs are pulled up to the Tang's 3.3 V (R22, R23) while
the chip runs on +5V_CARD. With +5 V present and 3.3 V absent (the moment before the Tang's
regulator is up, or no Tang fitted) both inputs are low, and OUTIDENT~ and OUTGRANT~ are driven
low, that is asserted. Not measured.

## 4. Power

- **+5 V from the bus** (a2-c2, a31-c31) -> F1 (2 A polyfuse) -> +5V_CARD, with an SMBJ5.0A TVS.
- **Tang 5 V pin** <- D1 (SS34) <- +5V_CARD. The Tang's own USB VBUS reaches its 5 V net through
  a 2 A fuse with no diode (Tang schematic, sheet 7), so the Schottky keeps the bus from feeding
  the PC; with USB and bus both present the higher one supplies the Tang.
- **3.3 V logic** (all LVC/LVT parts) from the Tang's 3V3 pins: one domain with the Tang's I/O, so
  no part is driven while unpowered on the Tang side. The bus side of the LVT16245B has Ioff.
- **74AHCT125** on +5V_CARD (it drives 5 V chain levels).
- LEDs: +5V_CARD (green), 3.3 V (yellow), and a status LED (yellow) on control latch Q7.

## 5. Control-panel UART

RCL connector convention ([LOKI `docs/HARDWARE.md`](https://github.com/RetroCoreLabs/LOKI/blob/main/docs/HARDWARE.md), "UART / console - CYD P1 pinout"): 4-pin
1.25 mm PicoBlade, pin 1 5 V out (500 mA polyfuse + Schottky), pin 2 TX, pin 3 RX, pin 4 GND,
1 k in series on TX and RX, USBLC6-2SC6 TVS. ODIN is the host card and swaps TX/RX in RTL if
needed.

The convention is **3.3 V logic** (the CYD and the RCL panel board are 3.3 V). TX and RX go from
the Tang's pins through the 1 k resistors to J4 with no level shifter: connect only a 3.3 V panel.
A panel with 5 V logic needs a level shifter in between.

### Panel protocol: future extension

**Not designed.** The protocol on J4's TX and RX is a future extension of ODIN (Ronny Hansen,
2026-12-20). Rev1 fixes only the hardware of the link: the connector, 3.3 V levels, the series
resistors and the ESD protection. Nothing is decided about what the two lines carry: baud rate,
framing, message set, which end starts an exchange, error handling. There is no gateware and no
panel firmware for it. The only earlier decision is the kind of link: a UART (RS-485 optional)
to a small MCU on the panel board ([LOKI `docs/HARDWARE.md`](https://github.com/RetroCoreLabs/LOKI/blob/main/docs/HARDWARE.md), "Control panel as a separate
board", 2026-11-27).

What the protocol has to carry when it is designed:

| Direction | Content | Source |
|---|---|---|
| panel -> ODIN | Buttons STOP, LOAD, CONTINUE, RESTART, MCL; key switch (LOCK) | LOKI panel section |
| ODIN -> panel | RUN lamp, PANREQ handshake | LOKI panel section |
| ODIN -> panel | **Display updates**: what the microcode and the programs write to the panel processor | Ronny Hansen, 2026-12-20 |
| both ways | **Clock (RTC) read**, and set, if the clock is to live in the panel | Ronny Hansen, 2026-12-20: "potentially", not decided |

#### How the ND-120 talks to its panel

The CPU has no wires to the display. It talks to a panel processor (MC68705U3, chip 44A on the
3202D, sheet 40) through a byte FIFO in the DGA: it writes bytes with the microcode command
`LDPANC` (from a program: `TRR PANC`) and reads status and one answer byte with `TRA PANS`.
The 68705 drives the display's shift registers, keeps the clock (MM58274 and a software copy)
and samples CPU status pins for the activity bars. The nd-120 core that ODIN runs contains
that FIFO, so the bytes are there inside the Tang; today they end in a clock-only emulation
of the 68705 and the display part is dropped.

Material in the nd-120 repository ([`RetroCoreLabs/nd-120`](https://github.com/RetroCoreLabs/nd-120)):

| What | Where |
|---|---|
| ROM dump of the panel processor | `Code/68705/MC68705U3_35C.BIN` |
| Analysis of that ROM: command table, text protocol, answers, display serialisation, MM58274, CPU status sampling | `Code/68705/U3/U3-COMPLETE.MD` (its section 17 lists what it corrects in the older notes) |
| Ghidra disassembly, draft C code, older notes | `Code/68705/U3/U3-Dissassembly.pdf`, `Code/68705/U3/u3_code/u3.c`, `Code/68705/U3/AI/` |
| Schematic of the panel-processor circuit | `Code/68705/3202D_PANCAL_SHEET40.png` |
| RTC datasheet | `Code/RTC/MM58274C.PDF` |
| Clock emulation in the core, and what it leaves out | `Verilog/docs/panel-clock-68705.md`, `Verilog/CPU-BOARD-3202/circuit/PANCAL_68705_CLOCK.v` |
| Microcode, version L (the one in the EPROMs) | `Code/Microcode/ND-120-DELILAH-L.LISTING.txt` |
| ND-5000 panel processor (MC68705P3), panel ECO | `Code/68705/P3/`, `Code/68705/PANEL-ECO/ECO-ND-100-766.pdf` (neither read for this section) |

#### What the microcode sends to the panel processor

Traced 2026-12-20 in the version L listing: every microinstruction with `COMM,LDPANC`.
Addresses are octal control-store addresses. A command byte with bit 3 set is a display
command; the number of data bytes of each one agrees with the ROM's command table
(U3-COMPLETE section 6).

| Command byte | Routine | Data bytes | Sent when |
|---|---|---|---|
| 010 (0x08) | EXAM1, 002504 | 5: OCTA2, address (2), memory word (2) | display refresh, type 0: memory examine |
| 011 (0x09) | DYTP1, 002542 | 4: register value (2), P (2) | display refresh, types 1-3: register, auxiliary register, internal register examine |
| 012 (0x0A) | DYTP2, 002546 | 2: active levels (ACTLV) | display refresh, type 17: activity, the default; also the self-test error number (002156) |
| 015 (0x0D) | EXM02, 001172 | 1: examine mode | MOPC E command and master clear |
| 016 (0x0E) | LABEL, 002562 | 4: TXT1 (2), TXT2 (2) | label text (four characters) |
| 017 (0x0F) | 002750 | 2: OCTNR | MOPC F command |
| from the program | RPANC, 001045 | A register as 2 bytes | `TRR PANC`, among them the clock read and write (PFUNC 4-7) |

- The refresh is at DISPL (002477): MOPC runs it when the console has no input waiting
  (002427) and jumps through VECT4 (003620) on the display type. MOPC is entered from the
  20 ms clock (002335, `IDBS,MIPANS`, bit 15 = panel present) and from a panel request (PRQ,
  002340). Measured in the nd-120 simulation (`panel-clock-68705.md`): 0x0D at master clear,
  then 0x0A with the ACTLV word every 20 ms.
- Commands 013 (0x0B) and 014 (0x0C) are in the ROM's table but no microinstruction sends
  them; a program could, with `TRR PANC`.
- The other direction: the panel interrupt (000016) reads `IDBS,PANEL` and jumps through PANVC
  (003760-003767), whose eight entries are STOP, MS20, PRQ, SING2, LOAD, CONT, RSTRT and MACL.
- The clock is not read by the microcode. Programs read and set it with `TRR PANC` /
  `TRA PANS`, PFUNC 4-7: seconds in the half-day and half-days since 1979-01-01, one byte per
  exchange (`panel-clock-68705.md`).

#### Open before the protocol can be designed

- [ ] Take the ROM analysis further where the display needs it: what the 68705 shows for
      each command (segment or character layout, the activity bars from PCR, PONI, IONI, LHIT
      and LEV0, the examine modes), so a new panel can show the same. The ROM has been read
      and its command table is documented; whether that is enough to redraw the display is
      not established (Ronny Hansen, 2026-12-20: the ROM code may need more analysis).
- [ ] Check the routine-to-command table above against the ROM handlers byte by byte. The
      byte counts agree; the meaning of each byte comes from the microcode labels and
      comments only.
- [ ] Decide where the 68705's work is done: in the Tang (the link carries finished display
      content) or in the panel MCU (the link carries the FIFO bytes and the `TRA PANS`
      answers, and the panel MCU does what the 68705 did).
- [ ] Decide where the clock lives: in the Tang as now (starts at 1979-01-01 at every
      power-up, no host preset yet) or in the panel with a battery-backed RTC, read over the
      link.
- [ ] The CPU status that the 68705 samples on its own pins (PCR, PONI, IONI, LHIT, LEV0)
      does not pass through the FIFO; the gateware has to send it if the bars are wanted.
- [ ] Buttons and key switch: the link's messages have to end in the same microcode entries
      as the real lines (PANVC above), and LOCK has to gate them (SW1, section 1).

Not checked for this section: the P3 panel code, the panel ECO, the older notes under
`Code/68705/U3/AI/`, and the version K listing.

## 6. Mechanics

Same outline and C-connector position as LOKI (99.8 x 98.46 mm, HCTL right-angle male DIN41612
on the right edge), 4 layers. The Tang plugs into two 1x20 female headers (Kinghelm
KH-2.54FH-1X20P-H8.5, LCSC C2905423). Row spacing **20.32 mm (800 mil)**, taken from nosuz's
`DIP-40_TangNano20K` footprint (github.com/nosuz/kicad-symbols-footprints); the Sipeed
documents give only the pitch and the 54.04 x 22.55 mm board. **Measure it on a real Tang
before ordering.** The Tang lies with its USB connector towards the card's front edge (away
from the C connector), so the cable can be plugged in with the card in the crate.

### Bus-line pull-ups (from the 3202D)

The ND-120 CPU board fits a 1 k pack (RN3, sheet 4 of the 3202D) on LOAD~, RESTART~, CONTINUE~,
STOP~ and BINT11/12/13/15~, and a capacitor (C1) on POWSENSE~. Bifrost terminates the eight
lines (180/390 ohm at both ends, ND sheet 880630), so there they change nothing; in a backplane
that leaves them unterminated they keep ODIN's CMOS status inputs from floating. ODIN uses
10 k (RN1, RN2) to +5V_CARD: against the termination that is negligible. POWSENSE~ is not
terminated on the backplane at all (driven by the supply, on Bifrost ATX PWR_OK through JP1),
so it gets R33 10 k to +5V_CARD and C21 10 nF to GND.

### PCB

`hardware/kicad/rev1/ODIN.kicad_pcb`: 99.8 x 98.46 mm, 4 layers (signals on top and bottom,
In1 = GND plane, In2 = +3V3 plane), JLCPCB rules from LOKI (0.15 mm track and clearance,
0.6/0.3 mm vias). J1 at the same position as on LOKI. The Tang sockets J2/J3 lie along the
front half with the Tang's USB-C at the front edge; the latches, transceivers and MOSFET
drivers sit between the Tang and J1, the panel connector, LEDs and LOCK/AUTO switch toward the
front. Every SMD GND/+3V3 pad has its own via into its plane.

- Routed: 0 unconnected, KiCad DRC 0 errors and 0 warnings (planes filled).
- 912 vias, 8.8 m of track. Supplies: +5V 0.8 mm, +5V_CARD 0.6 mm, +5V_TANG 0.6 mm, +5V_PANEL
  0.4 mm (IPC-2221 estimate for 1 A at 10 degC rise: 0.3 mm). Worst drop +5V_CARD to the panel
  fuse: 125 mOhm, 0.13 V at 1 A.
- Silkscreen: title and revision on top, LED and switch labels (SW1: 1=LOCK, 2=AUTO, ON = closed),
  Tang orientation (outline ends, USB-C outline and arrow at the left edge, "TANG NANO 20K - USB-C
  TO THE LEFT EDGE"); logo and copyright on the back.
- 3D: `hardware/kicad/rev1/3d/ODIN-rev1.step` (whole board), the DIN connector model from LOKI,
  and a stand-in Tang Nano 20K model (`3d/Tang_Nano_20K.step`, source
  `3d/src/Tang_Nano_20K.FCStd`): boxes placed from Sipeed's assembly drawing v3850 - USB-C and
  buttons S1/S2 at one end, HDMI at the other, FPGA, BL616, FPC connector, LEDs, the microSD slot
  underneath and the 2 x 20 header pins; for fit checks only. Part positions are in its Params sheet.

Checked 2026-12-26: the Tang row spacing is 20.32 mm (Sipeed's dimension drawing), and the
tallest parts under the Tang are 1.75 mm against 8.5 mm sockets (TODO.md). The SW1 and J4 land patterns are checked against their datasheets (section 7).

![ODIN rev1 PCB, 3D](images/odin-rev1-3d-iso.png)

## 7. Schematic

`hardware/kicad/rev1/ODIN.kicad_sch` is the root of a 7-page A3 hierarchy (PDF:
`docs/hardware/odin-rev1-schematic.pdf`). Sheets talk through global labels with the signal
names used in this document.

| Page | File | Content |
|---|---|---|
| 1 | `ODIN.kicad_sch` | overview |
| 2 | `conn_power.kicad_sch` | J1 C connector, F1/D1/D3 power entry, power LEDs |
| 3 | `tang.kicad_sch` | J2/J3 Tang sockets, U17/U18 port decoders, pull-ups R13-R24 |
| 4 | `bd_path.kicad_sch` | U1-U3 output latches, U4/U5 74LVT16245B, U6-U8 input latches, U9 XOR |
| 5 | `control.kicad_sch` | U10 control latch, U11/U12 74LVC14A, Q1-Q12 with R1-R12, LED3 |
| 6 | `status_chain.kicad_sch` | U13/U14 status buffers, SW1 LOCK/AUTO, U15 chain heads |
| 7 | `panel_uart.kicad_sch` | J4 panel UART, F2/D2, R28/R29, U16 |

102 parts, 182 nets. ERC: 0 errors; 16 warnings, all the deliberate ties of U5's unused second
half (A8-15, B8-15) to GND. Every part except the test pad TP1 has a footprint and an LCSC number.

![Control sheet](images/odin-rev1-sch-5-control.png)

| Ref | Part | LCSC | Function |
|---|---|---|---|
| J1 | HCTL HC-CZ254-3-32-W-12.89-G0-M | C53054908 | ND-100 C connector |
| J2, J3 | Kinghelm KH-2.54FH-1X20P-H8.5 | C2905423 | Tang Nano 20K sockets (J2 = Tang J5 right, J3 = Tang J6 left) |
| U1-U3, U6-U8, U10 | SN74LVC574ADWR | C2677739 | BD output latches, BD input latches, control latch |
| U4, U5 | 74LVT16245BDGG | C458772 | BD drivers, A->B |
| U9 | SN74LVC1G86DCKR | C52350 | LATCH_CLK = BAPR_IN XOR CAP_STROBE |
| U11, U12 | SN74LVC14ADR | C133541 | fast output gate drive; fast Schmitt inputs |
| U13, U14 | SN74LVC541ADWR | C2652110 | status buffers |
| U15 | SN74AHCT125DR | C155176 | OUTIDENT, OUTGRANT (units 3/4 unused, disabled) |
| U16 | USBLC6-2SC6 | C7519 | panel UART ESD |
| U17, U18 | 74LVC138AD,118 | C6061 | read and write port decoders |
| Q1-Q12 | DMG1012T-7 | C20512 | open-drain bus drivers |
| R1-R12 | 100 k 0603 | C25803 | gate pull-downs |
| R13-R26 | 10 k 0603 | C25804 | pull-ups on strobes/enables (R13-R23), CAP_STROBE pull-down (R24), switch pull-ups (R25, R26) |
| R28-R32 | 1 k 0603 | C21190 | panel UART series (R28, R29), LED resistors (R30-R32) |
| RN1, RN2 | 4 x 10 k 0603 array (4D03WGJ0103T5E) | C29718 | pull-ups to +5V_CARD on LOAD, RESTART, CONTINUE, STOP (RN1) and BINT11, 12, 13, 15 (RN2), as RN3 on the 3202D |
| R33, C21 | 10 k 0603, 10 nF 0603 | C25804, C57112 | POWSENSE~ pull-up and filter, as C1 on the 3202D |
| SW1 | SHOU HAN 2.54-2P TPGT | C6331180 | LOCK / AUTO |
| F1, D3, D1 | 2 A 1812 polyfuse, SMBJ5.0A, SS34 | C2982282, C113974, C8678 | power entry |
| J4, F2, D2 | Megastar ZX-MX1.25-4PWT (PicoBlade-compatible), 500 mA 1206 polyfuse, SS34 | C7430470, C315893, C8678 | panel UART connector and supply |
| LED1, LED2, LED3 | 0805 green, yellow, yellow | C2297, C2296, C2296 | +5V_CARD, 3.3 V, status |
| C1-C20, C40-C42 (C21 above) | 100 nF 0603; 22 uF and 10 uF 0805 | C14663; C45783, C15850 | decoupling and bulk |
| TP1 | 1.5 mm test pad | - | spare Tang ball 31 |

Land patterns checked against the manufacturer drawings (LCSC datasheets):

- SW1, SHOU HAN 2.54-2P TPGT (C6331180): the drawing's land is 1.1 x 2.2 mm pads at 2.54 mm
  pitch, pad centres 8.8 mm apart; the gull-wing feet span 9.4 mm tip to tip. The KiCad
  footprint `Button_Switch_SMD:SW_DIP_SPSTx02_Slide_6.7x6.64mm_W8.61mm_P2.54mm_LowProfile`
  has 2.44 x 1.12 mm pads at 2.54 mm pitch, centres 8.61 mm apart: it covers the feet with
  the same outer edge and 0.2 mm more toe-in. Kept as is. The switch is not polarised; the ON
  side is marked on the part.
- J4, Megastar ZX-MX1.25-4PWT (C7430470): the Molex 53261 pattern it used before does not
  match this part (Molex: 0.8 x 1.6 mm signal pads, 2.1 x 3.0 mm tabs at 8.85 mm, 2.9 mm
  behind the pins). Replaced by `ODIN:Megastar_ZX-MX1.25-4PWT`
  (`hardware/kicad/rev1/footprints/ODIN.pretty`), drawn to the Megastar drawing: four 0.7 x
  1.7 mm signal pads at 1.25 mm pitch; two 1.8 x 2.5 mm retention tabs 2.45 mm outside the end
  pins and 2.5 mm behind the pin row. Outline and 3D model are kept from the Molex footprint
  (same body).

## 8. What the gateware has to do (summary)

- Run the DBUS as a small engine at a few times the CPU clock: set PA, pulse /WR to load an
  output or control latch, pulse /RD to read an input latch or status buffer.
- Present the latched/sampled lines to the nd-120 core's existing bus pins (its sync stages
  stay), drive the five fast strobes and the two chain heads directly.
- Keep /OE_CTL, /BD_OE, /RD and /WR inactive until reset is done; load the control latch with 0
  before enabling /OE_CTL.
- Read SW1 (status 1 bits 6-7) at reset: AUTO replaces EAUTO~, LOCK gates the panel commands.
- The rig gateware (`nd-120/.../rig/`) has the latch model of LOKI's glue; ODIN is the same glue
  seen from the CPU side, plus the decoders, the control latch and the status buffers.
