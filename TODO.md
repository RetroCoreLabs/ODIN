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
      nd-120 may have to go further first. See `docs/BUS-INTERFACE.md` section 5, "Panel
      protocol: future extension".
