# ODIN rev1 - open items

State 2026-12-26: manufacturing files made and checked; only JLCPCB's preview is left before
ordering. Schematic (7 sheets) and 4-layer PCB done, ERC 0 errors (16 known
pin_to_pin warnings), DRC 0 violations / 0 unconnected / schematic parity clean.
SW1 and J4 land patterns checked against their datasheets (J4 has its own footprint in
`hardware/kicad/rev1/footprints/ODIN.pretty`).

## Before ordering

- [x] Tang Nano 20K header row spacing: 20.32 mm centre to centre, from Sipeed's dimension drawing
      (Tang_Nano_20K_3921_Demension.pdf, dl.sipeed.com). J2/J3 match.
- [x] Clearance under the Tang: J2/J3 are 8.5 mm sockets (C2905423), and the tallest parts under the
      Tang are U17/U18 (SOIC-16, 1.75 mm max), so at least 6.7 mm is free, more with the Tang's own
      header plastic. Not looked at with a real Tang on the board.
- [x] Manufacturing files: `hardware/kicad/rev1/ODIN-manufacturing/` (gerbers, drill, BOM with LCSC
      numbers, CPL) and the iBOM `docs/hardware/odin-rev1-ibom.html` (2026-12-26).
- [x] JLCPCB stock / basic-vs-extended: all in stock, 16 extended lines. **U4/U5 74LVT16245B (C458772)
      down to 24 in stock**: order soon or pre-order. See the manufacturing README.
- [x] Placement file checked against JLCPCB's footprints: 37 parts corrected, check exits 0.
- [ ] Pin 1 and polarity in JLCPCB's placement preview before paying (list in the manufacturing README).

## Gateware

- [ ] Bus interface in the Tang (see `docs/BUS-INTERFACE.md` section 8).
- [ ] ND-120 core at ~40 MHz on the GW2AR-18; on-board RAM plan (2-8 MB).

## Later

- [ ] CPU A-plug (console DB25, panel buttons, key switch) - needed for a real console and
      for start/stop with a real ND CPU card.
- [ ] Panel protocol on J4 (TX/RX): not designed, a future extension. It has to carry the
      buttons and key switch, the RUN lamp, the panel display updates that the microcode sends
      to the panel processor, and possibly the clock (RTC) read. The MC68705 ROM analysis in
      [nd-120](https://github.com/RetroCoreLabs/nd-120) may have to go further first. See `docs/BUS-INTERFACE.md` section 5, "Panel
      protocol: future extension".

## Rev 2

- [ ] **Cable from J4 (panel UART) to the CYD's P1.** Not a board change; buy or make it, and
      describe it in `docs/BUS-INTERFACE.md` section 5.
  - Both ends: 4-pin 1.25 mm housing, MX1.25 / PicoBlade-compatible (fits J4, Megastar
    ZX-MX1.25-4PWT, and the CYD's P1). Search "MX1.25 4 pin double-ended cable 30cm"; "JST 1.25
    4P" listings are usually the same connector.
  - **Straight, pin 1 to pin 1**: 1 VIN 5 V, 2 TX, 3 RX, 4 GND on both ends (RCL CYD P1
    convention, [LOKI `docs/HARDWARE.md`](https://github.com/RetroCoreLabs/LOKI/blob/main/docs/HARDWARE.md)). TX meets TX; ODIN swaps TX/RX in the gateware, the CYD
    does not. No crossover in the cable.
  - **Check with a meter before plugging in**: 1-1, 2-2, 3-3, 4-4. Shops sell "same direction"
    and "reverse direction" versions and do not use the words consistently. A reversed cable
    (1 to 4) puts ODIN's 5 V on the CYD's GND. Molex 15134 ready-made PicoBlade cables are
    mirrored (1 to 4) and are not suitable.
  - Length **25-30 cm preferred** (standard ready-made length). 28 AWG, 0.6 m loop: about
    0.13 ohm, 0.03 V at the CYD's estimated 250 mA; with ODIN's Schottky and polyfuse (about
    0.4 V) the CYD gets about 4.5 V. Up to 1 m works for the 115200 baud link but drops the
    CYD's supply to about 4.4 V (marginal for its 3.3 V regulator): use 26 AWG for long cables,
    or power the CYD from its own USB and leave pin 1 open (its USB then shares the RX line, see
    [nd-120 `Code/68705/CYD/README.md`](https://github.com/RetroCoreLabs/nd-120/blob/main/Code/68705/CYD/README.md)).
  - Sure way to get 1-to-1: two single-ended MX1.25 4-pin pigtails spliced wire for wire.
