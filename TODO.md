# ODIN rev1 - open items

State 2026-12-17: schematic (7 sheets) and 4-layer PCB done, ERC 0 errors (16 known
pin_to_pin warnings), DRC 0 violations / 0 unconnected / schematic parity clean.
SW1 and J4 land patterns checked against their datasheets (J4 has its own footprint in
`hardware/kicad/rev1/footprints/ODIN.pretty`).

## Before ordering

- [ ] Measure the Tang Nano 20K header row spacing (20.32 mm is assumed for J2/J3).
- [ ] Check the Tang's underside against the parts under it (about 11 mm clearance above
      ODIN's top side). The 3D stand-in (`hardware/kicad/rev1/3d/Tang_Nano_20K.step`) is boxes only.
- [ ] Manufacturing files: gerbers, drill, BOM with LCSC numbers, CPL, iBOM (as LOKI and Bifrost).
- [ ] JLCPCB stock / basic-vs-extended check on every part.
- [ ] Pin 1 and polarity review of the placement file before paying for assembly.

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
