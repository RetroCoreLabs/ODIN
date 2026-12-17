# ODIN rev1 - bus interface specification (Tang Nano 20K carrier)

Status: specification for the rev1 schematic, 2026-12-17.

ODIN rev1 is a carrier for a **Sipeed Tang Nano 20K** that turns it into an ND-120 CPU card for
slot 1 of an ND-100 bus (Bifrost or a real crate, C connector only). The Tang runs the nd-120
core (SINTRAN boots on it at 20.25 MHz today). The board carries the bus drivers and receivers;
everything else - the CPU, its on-board memory (the Tang's SDRAM), storage (the Tang's microSD)
and the console (the Tang's USB-UART) - stays on the Tang.

The 40 MHz target of [PLAN.md](PLAN.md) is not reachable on the Tang (Fmax about 23 MHz). rev1 is
the bring-up board for the bus interface; the electrical design carries over to a later board
with an Artix-7 on it.

## 1. The pin problem and how it is solved

The Tang's two 20-pin headers expose **34 FPGA pins** (Sipeed datasheet: "2x20P 2.54 mm DIP pin
headers with 34 free IOs"). A CPU card needs about 60 bus signals (PLAN.md section 1). ODIN uses
the architecture LOKI already proved: an 8-bit internal bus **DBUS0-7** with latches and buffers
hanging off it, plus direct pins only for the strobes that must react within one bus tick.

| Path | Parts | Tang pins |
|---|---|---|
| BD0-23 out: CPU address and write data onto the bus | 3 x 74LVC574 (output latches, loaded from DBUS) -> 2 x 74LVT16245B | 8 DBUS + 3 LE_OUT + 1 /BD_OE |
| BD0-23 in: read data, DMA address and DMA write data | 3 x 74LVC574 (input latches on the bus lines) -> DBUS | 3 /OE_IN + 1 CAP_STROBE |
| Input latch clock | 74LVC1G86: LATCH_CLK = BAPR_IN XOR CAP_STROBE (as LOKI) | - |
| Slow open-drain outputs: BINPUT, BMEM, SEMRQ, BREF, BERROR, BMCL, RUN | 74LVC574 control latch -> 7 x DMG1012T | LE_CTL + /OE_CTL |
| Fast open-drain outputs: BAPR, BDAP, BIOXE, BDRY, BINACK | 74LVC14A -> 5 x DMG1012T | 5 |
| Fast inputs: BAPR, BREQ, BDAP, BDRY, BINPUT | 74LVC14A (Schmitt, inverting) | 5 |
| Slow inputs: BINT10-13, BINT15, SEMRQ, BPARERR, BMEM; LOAD, CONTINUE, STOP, RESTART, POWSENSE, BIOXE, BINACK, BREF | 2 x 74LVC541 status buffers -> DBUS | /OE_ST0, /OE_ST1 |
| Daisy chain heads: OUTIDENT, OUTGRANT | 74AHCT125 on +5 V | 2 |
| Control-panel UART (RCL CYD P1 pinout) | 1 k series resistors, TVS | 2 |
| **Total** | | **34 of 34** |

Why the fast set is what it is: the address must be captured at the BAPR edge (hardware does it
through the XOR), and the CPU's own cycle waits on BDRY and answers DMA on BDAP. BINPUT is read
directly so the on-board memory knows the direction of a DMA cycle at once. Everything in the
slow set is a level that is held for a whole cycle or longer, so one DBUS transfer (a few tens of
ns at the FPGA's I/O clock) is fast enough.

## 2. Tang Nano 20K pin map

Header positions from the rig wiring (`nd-120/Verilog/fpga/tang-nano-20k/rig/wiredef.json`),
balls from the Sipeed pin sheet. Left header = J6 on the Tang, right header = J5, USB at the top.
"Low = assert" means the Tang pin is driven low to assert the bus line; during configuration
the Tang's pins float high (weak pull-up), so every output is inactive until the design runs.

### Left header (Tang J6) -> ODIN J3

| Pin | Ball | ODIN signal | Dir (Tang view) | Level |
|---|---|---|---|---|
| 1 | 73 | /OE_IN0 | out | low = input latch 0 (BD0-7) drives DBUS |
| 2 | 74 | /OE_IN1 | out | low = input latch 1 (BD8-15) drives DBUS |
| 3 | 75 | /OE_IN2 | out | low = input latch 2 (BD16-23) drives DBUS |
| 4 | 85 | PANEL_RX | in | UART from the panel connector (microSD DAT1, unused in 1-bit SD mode) |
| 5 | 77 | LE_OUT0 | out | rising edge loads output latch 0 (BD0-7) |
| 6 | 15 | BAPR_IN | in | 1 = BAPR~ asserted (Tang LED0 lights when 0) |
| 7 | 16 | BREQ_IN | in | 1 = BREQ~ asserted |
| 8 | 27 | LE_OUT1 | out | rising edge loads output latch 1 (BD8-15) |
| 9 | 28 | LE_OUT2 | out | rising edge loads output latch 2 (BD16-23) |
| 10 | 25 | /BD_OE | out | low = 74LVT16245B drive BD0-23 |
| 11 | 26 | LE_CTL | out | rising edge loads the control latch |
| 12 | 29 | /OE_ST0 | out | low = status buffer 0 drives DBUS |
| 13 | 30 | CAP_STROBE | out | toggles the input latch clock (XOR with BAPR_IN) |
| 14 | 31 | /OE_ST1 | out | low = status buffer 1 drives DBUS |
| 15 | 17 | BINPUT_IN | in | 1 = BINPUT~ asserted |
| 16 | 20 | /OUTGRANT | out | low = assert OUTGRANT~ |
| 17 | 19 | /OUTIDENT | out | low = assert OUTIDENT~ |
| 18 | 18 | /BINACK_OUT | out | low = assert BINACK~ |
| 19 | - | 3V3 | power | Tang 3.3 V out, feeds ODIN's logic |
| 20 | - | GND | | |

### Right header (Tang J5) -> ODIN J2

| Pin | Ball | ODIN signal | Dir (Tang view) | Level |
|---|---|---|---|---|
| 1 | - | 5V | power | from the bus +5 V through F1 and D1 |
| 2 | - | GND | | |
| 3 | 76 | BDAP_IN | in | 1 = BDAP~ asserted |
| 4 | 80 | /OE_CTL | out | low = control latch drives the MOSFETs (Tang 10 k pull-up keeps it off) |
| 5-12 | 42, 41, 56, 54, 51, 48, 55, 49 | DBUS0-7 | bidir | internal data bus |
| 13 | 86 | BDRY_IN | in | 1 = BDRY~ asserted |
| 14 | 79 | PANEL_TX | out | UART to the panel connector (also drives the Tang's WS2812, which flickers) |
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
| BD0-23 | c3/a3 ... b10 (BD0 c3, BD1 a3, ..., BD16-23 b3-b10) | U4/U5 74LVT16245B (out), U6-U8 74LVC574 (in) |
| BAPR~ | a20 | U11 '14 -> Q8 out; U12 '14 in |
| BDAP~ | c18 | U11 -> Q9 out; U12 in |
| BIOXE~ | c19 | U11 -> Q10 out; status 1 |
| BDRY~ | a19 | U11 -> Q11 out; U12 in |
| BINACK~ | b19 | U11 -> Q12 out; status 1 |
| BINPUT~ | a18 | control latch -> Q1 out; U12 in |
| BMEM~ | c20 | control latch -> Q2 out; status 0 |
| SEMRQ~ | a17 | control latch -> Q3 out; status 0 |
| BREF~ | a12 | control latch -> Q4 out; status 1 |
| BERROR~ | b21 | control latch -> Q5 out |
| BMCL~ | b20 | control latch -> Q6 out |
| RUN~ | b14 | control latch -> Q7 out |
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

Note: `nd-120/Verilog/docs/nd-bus-interface-3202d.md` gives BMEM~ as C28; Bifrost, LOKI and the
ND pin lists put BMEM~ on c20 (c28 is +12 V). ODIN follows c20.

### Drive and receive (unchanged from LOKI's drive review)

- Holding a terminated line low takes about 49 mA (control lines) or 39 mA (BD) at 0.4 V.
  74LVT16245B sinks 64 mA; each DMG1012T sinks far more than 49 mA.
- **Open drain everywhere**, including BIOXE, BINACK and BERROR (3-state on the 3202D but only
  ever pulled low against the termination).
- MOSFET gates: fast outputs from a 74LVC14A (Tang pin high, also during configuration = MOSFET
  off); latched outputs from the control latch with a 100 k pull-down on each gate, and /OE_CTL
  held high by the Tang's 10 k pull-up on ball 80 until the design enables it.
- 74LVT16245B: DIR fixed A to B (latch to bus), /OE from /BD_OE with a 10 k pull-up. Ioff: an
  unpowered ODIN does not load the bus.
- Input latches and status buffers read the 5 V bus lines directly (LVC inputs tolerate 5.5 V).
  The five fast inputs go through 74LVC14A Schmitt inverters, as ND recommends hysteresis.
- No termination or pull-ups on the card: Bifrost terminates every line at both ends.

## 4. Power

- **+5 V from the bus** (a2-c2, a31-c31) -> F1 (2 A polyfuse) -> +5V_CARD, with an SMBJ5.0A TVS.
- **Tang 5 V pin** <- D1 (SS34) <- +5V_CARD. The Tang's own USB VBUS reaches its 5 V net through
  a 2 A fuse with no diode (Tang schematic, sheet 7), so the Schottky keeps the bus from feeding
  the PC; with USB and bus both present the higher one supplies the Tang.
- **3.3 V logic** (all LVC/LVT parts) from the Tang's 3V3 pins: one domain with the Tang's I/O, so
  no part is driven while unpowered on the Tang side. The bus side of the LVT16245B has Ioff.
- **74AHCT125** on +5V_CARD (it drives 5 V chain levels).
- LEDs: +5V_CARD (green), 3.3 V (yellow), and a status LED on control latch Q7.

## 5. Control-panel UART

RCL connector convention (LOKI `docs/HARDWARE.md`, "UART / console - CYD P1 pinout"): 4-pin
1.25 mm PicoBlade, pin 1 5 V out (500 mA polyfuse + Schottky), pin 2 TX, pin 3 RX, pin 4 GND,
1 k in series on TX and RX, USBLC6-2SC6 TVS. ODIN is the host card and swaps TX/RX in RTL if
needed.

## 6. Mechanics

Same outline and C-connector position as LOKI (99.8 x 98.46 mm, HCTL right-angle male DIN41612
on the right edge), 4 layers. The Tang plugs into two 1x20 female headers (Kinghelm
KH-2.54FH-1X20P-H8.5, LCSC C2905423). Row spacing **20.32 mm (800 mil)**, taken from nosuz's
`DIP-40_TangNano20K` footprint (github.com/nosuz/kicad-symbols-footprints); the Sipeed
documents give only the pitch and the 54.04 x 22.55 mm board. **Measure it on a real Tang
before ordering.** The Tang lies with its USB connector towards the card's front edge (away
from the C connector), so the cable can be plugged in with the card in the crate.

## 7. Schematic

`hardware/kicad/rev1/ODIN.kicad_sch` (one A2 sheet, PDF in `docs/hardware/odin-rev1-schematic.pdf`).
92 parts, 164 nets. ERC: 0 errors; 16 warnings, all the deliberate ties of U5's unused second
half (A8-15, B8-15) to GND.

| Ref | Part | Function |
|---|---|---|
| J1 | HCTL HC-CZ254-3-32-W-12.89-G0-M | ND-100 C connector |
| J2, J3 | 1x20 female header | Tang Nano 20K sockets (J2 = Tang J5 right, J3 = Tang J6 left) |
| U1-U3 | 74LVC574A | BD output latches (LE_OUT0-2) |
| U4, U5 | 74LVT16245B | BD drivers, A->B |
| U6-U8 | 74LVC574A | BD input latches (LATCH_CLK, /OE_IN0-2) |
| U9 | 74LVC1G86 | LATCH_CLK = BAPR_IN XOR CAP_STROBE |
| U10 | 74LVC574A | control latch (BINPUT, BMEM, SEMRQ, BREF, BERROR, BMCL, RUN, status LED) |
| U11 | 74LVC14A | fast output gate drive (BAPR, BDAP, BIOXE, BDRY, BINACK) |
| U12 | 74LVC14A | fast inputs (BAPR, BREQ, BDAP, BDRY, BINPUT) |
| U13, U14 | 74LVC541A | status buffers |
| U15 | 74AHCT125 | OUTIDENT, OUTGRANT |
| U16 | USBLC6-2SC6 | panel UART ESD |
| Q1-Q12 | DMG1012T | open-drain bus drivers, R1-R12 100 k gate pull-downs |
| R13-R26, R27 | 10 k | pull-ups on every strobe/enable; pull-down on CAP_STROBE |
| F1, D3, D1 | 2 A polyfuse, SMBJ5.0A, SS34 | power entry |
| J4, F2, D2, R28, R29 | PicoBlade, 500 mA polyfuse, SS34, 1 k | panel UART |
| LED1-3 | 0805 | +5V_CARD, 3.3 V, status |


## 8. What the gateware has to do (summary)

- Run the DBUS as a small engine at a few times the CPU clock: load output latches, toggle
  LE/OE strobes, read the input latches and status buffers.
- Present the latched/sampled lines to the nd-120 core's existing bus pins (its sync stages
  stay), drive the five fast strobes directly.
- Keep /OE_CTL, /BD_OE and /OE_STx inactive until reset is done.
- The rig gateware (`nd-120/.../rig/`) has the latch model of LOKI's glue; ODIN is the same glue
  seen from the CPU side, plus the control latch and status buffers.
