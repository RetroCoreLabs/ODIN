# ODIN rev1 - JLCPCB manufacturing files

Made 2026-12-26 with KiCad 9.0.7 from `../ODIN.kicad_pcb`. The zones in the saved board were already
filled from the current layout; KiCad's design rules check with schematic parity reported 0 errors,
0 warnings, 0 unconnected items and 0 schematic/board differences (`design-rules-check.json`).

Remade the same day after a silkscreen update (only `ODIN-F_Silkscreen.gto` changed; the BOM and
the placement file are the same): the Tang Nano 20K now has its outline ends and a USB-C outline
with an arrow at the left board edge, and "TANG NANO 20K - USB-C TO THE LEFT EDGE" above J2;
SW1 has "1=LOCK" and "2=AUTO" level with switches 1 and 2, and "ON = closed" under them.
Upload the zip that is here now.

| File | Upload where |
|---|---|
| `ODIN-gerbers.zip` | "Add gerber file": F.Cu, In1.Cu, In2.Cu, B.Cu, mask, paste, silkscreen, outline and Excellon drill in mm |
| `bom-jlcpcb.csv` | Assembly: BOM. 27 lines, 101 parts, every line has an LCSC number |
| `positions.csv` | Assembly: CPL (pick and place). 101 rows, the same parts as the BOM |
| `bom.csv` | Not uploaded: the same parts with manufacturer and manufacturer's part number |
| `design-rules-check.json` | KiCad's DRC report of the board the files were made from |

Interactive BOM: [docs/hardware/odin-rev1-ibom.html](../../../../docs/hardware/odin-rev1-ibom.html).
Cost: JLCPCB quoted $146.03 for five assembled boards (green mask, Economic PCBA), without the
Tang Nano 20K
([docs/COST.md](../../../../docs/COST.md)).

## Order settings

- **4 layers**, **99.8 x 98.46 mm**, FR-4, 1.6 mm, 1 oz outer copper (inner 0.5 oz is JLCPCB's default
  and enough: In1 is GND, In2 is +3V3). **Green** solder mask: it keeps the order in Economic PCBA ($146.03 for five; another colour
  moves it to Standard PCBA, $198.79). HASL or ENIG.
- Assembly: **Economic PCBA**, top side only (every part is on the top).
- Through-hole parts JLCPCB will charge extra for: J1 (ND-100 C connector, DIN 41612 3x32) and
  J2/J3 (the Tang's two 1x20 sockets). Leaving them out and soldering them yourself is cheaper.
- The Tang Nano 20K itself is not in the BOM: buy it and plug it into J2/J3.
- TP1 (test point) is not in the BOM on purpose.

## Against JLCPCB's limits

Compared with jlcpcb.com/capabilities/pcb-capabilities (multilayer, 1 oz), read 2026-12-26:

| | ODIN | JLCPCB minimum |
|---|---|---|
| Track width | 0.15 mm | 0.09 mm |
| Gap | 0.154 mm | 0.09 mm |
| Via drill / pad | 0.3 / 0.6 mm (ring 0.15) | 0.15 / 0.25 mm (PTH ring 0.15 absolute, 0.20 recommended) |
| Via hole to hole | 0.335 mm | 0.2 mm |
| Copper to board edge | 0.2 mm (the In1/In2 planes) | 0.2 mm |

Every figure is at or above the minimum. The inner planes sit exactly at JLCPCB's 0.2 mm edge limit.

## Stock (jlcsearch, 2026-12-26)

Every part is in stock. Watch these:

| Part | LCSC | Stock | Needed for 5 boards |
|---|---|---|---|
| **U4, U5 74LVT16245BDGG** | C458772 | **24** (was 14,028 when the parts were chosen) | 10 |
| J1 ND-100 C connector | C53054908 | 670 | 5 |
| F2 500 mA PTC | C315893 | 2,095 | 5 |
| U17, U18 74LVC138A | C6061 | 2,433 | 10 |
| U1-U3, U6-U8, U10 74LVC574A | C2677739 | 2,709 | 35 |

U4/U5 must be LVT: the BD drivers sink 64 mA and have Ioff (docs/BUS-INTERFACE.md). A 74LVC16245A
(C7824, C548160, plenty in stock) has the same pins but only 24 mA drive and is **not** a drop-in
replacement. Order soon, or pre-order C458772 in JLCPCB's parts manager.

16 of the 27 lines are extended parts (one extended-part fee each): D3, F1, F2, J1, J2/J3, J4, Q1-Q12,
SW1, U1-U3/U6-U8/U10, U4/U5, U9, U11/U12, U13/U14, U15, U16, U17/U18. The other 11 lines are basic parts.

## Placement check against JLCPCB's footprints (2026-12-26)

`positions.csv` was checked with
[`jlcpcb_placement_check.py`](https://github.com/RetroCoreLabs/TDV2USB/blob/master/hardware/kicad/tools/jlcpcb_placement_check.py)
(see TDV2USB's `docs/JLCPCB-PLACEMENT.md`). It lays JLCPCB's own footprint for each LCSC number on the
board as each row places it, and checks that every pad, and pin 1, lands on the board's. With KiCad's
own rotations 37 parts sat off their pads. The file now carries these corrections, added to KiCad's
rotation; the check then exits 0 with every part on its pads:

| Parts | LCSC | JLCPCB footprint | Correction |
|---|---|---|---|
| U1-U3, U6-U8, U10 74LVC574A | C2677739 | SOIC-20 | +270 |
| U13, U14 74LVC541A | C2652110 | SOIC-20 | +270 |
| U4, U5 74LVT16245B | C458772 | TSSOP-48 | +270 |
| U11, U12 74LVC14A | C133541 | SOIC-14 | +270 |
| U15 74AHCT125 | C155176 | SOIC-14 | +270 |
| U17, U18 74LVC138A | C6061 | SOIC-16 | +270 |
| U16 USBLC6-2SC6 | C7519 | SOT-23-6 | +270 |
| U9 74LVC1G86 | C52350 | SC-70-5 | +180 |
| Q1-Q12 DMG1012T | C20512 | SOT-523 | +180 |
| RN1, RN2 4x10k | C29718 | 0603 x4 array | +270 |
| SW1 | C6331180 | SW-SMD 2P | +270 |
| J1 ND-100 C connector | C53054908 | DIN 41612 3x32 | +180, placed by its pad centre |
| J2, J3 Tang sockets | C2905423 | 1x20 female header | +270, placed by their pad centre |
| J4 panel UART | C7430470 | MX1.25 4P | placed by its pad centre |

Already right: every resistor and capacitor, D1-D3, F1, F2.

The check cannot settle **LED1 (C2297), LED2 and LED3 (C2296)**: they sit on their pads, but JLCPCB's
pin 1 lands on the board's pin 2. JLCPCB's footprint for both is `LED0805-R-RD`, which numbers its
pads the other way round: its pad 2 is the cathode (the chamfered end of its outline). On ODIN pad 1 is
the cathode, on GND, so the cathode lands right. [TDV2USB](https://github.com/RetroCoreLabs/TDV2USB) and [Bifrost](https://github.com/RetroCoreLabs/Bifrost) use the same two LEDs.

## Check in JLCPCB's placement preview before paying

The check above uses JLCPCB's EasyEDA footprints; the preview has the last word. Look at:

| Part | Look for |
|---|---|
| Every IC (U1-U18) | Pin 1 mark on the silkscreen pin 1 dot |
| Q1-Q12 (SOT-523) | Single pin (drain) on the side the silkscreen outline shows; all twelve the same way |
| LED1-LED3 | Cathode mark on the GND pad (pad 1) |
| D1, D2 (SS34, SMA), D3 (SMBJ5.0A, SMB) | Cathode band on pad 1: D1 at +5V_TANG, D2 at +5V_PANEL, D3 at +5V_CARD |
| J1 | The model covers the whole 3x32 pad field, pin a1 where the silkscreen marks it |
| J2, J3 | Each 1x20 socket on its own row, 20.32 mm apart. When fitting the Tang by hand: USB-C to the left edge (the end away from J1), as the silkscreen shows |
| J4 | Mouth toward the board edge |

## Regenerating

Gerbers for the four copper layers, F/B mask, paste and silkscreen, Edge.Cuts (soldermask subtracted
from silkscreen), the Excellon drill file in mm, KiCad's position export rewritten in JLCPCB's CPL
columns with the corrections above (through-hole parts and J4 at their pad centre), and the BOM grouped
by LCSC number. Never edit `positions.csv` by hand: regenerate it from the board with the corrections,
then run the placement check again.
