# What an ODIN rev1 card costs to make

JLCPCB's own quote, read from its order page on 2026-12-26, for **five boards** with JLCPCB fitting
every part in the BOM: **$146.03**, green solder mask, Economic PCBA. All sums are US dollars.
**The Tang Nano 20K is not included**: it is bought separately and plugged into J2/J3. Shipping,
customs and tax are not included either.

![JLCPCB quote for ODIN rev1, 5 boards, green, Economic PCBA](images/odin-rev1-jlcpcb-quote.png)

| What | 5 boards | Per board |
|---|---|---|
| Bare boards, 99.8 x 98.46 mm, 4 layers, 1.6 mm, green | 8.00 | 1.60 |
| Assembly and parts, Economic PCBA | 138.03 | 27.61 |
| **Total, without the Tang Nano 20K** | **146.03** | **29.21** |
| Tang Nano 20K, one per card (not in the quote, about 27 each, PLAN.md estimate) | about 135 | about 27 |

**Order with a green solder mask.** With another colour JLCPCB moves the 4-layer board to Standard
PCBA and the same five boards cost $198.79 (below).

## The quote, line by line

Upload: `hardware/kicad/rev1/ODIN-manufacturing/ODIN-gerbers.zip`, `bom-jlcpcb.csv`, `positions.csv`.

| PCB | USD for 5 boards |
|---|---|
| Via covering | 0.00 |
| Special offer (green, 4 layers) | 8.00 |
| **PCB price** | **8.00** |

| Economic PCBA | USD for 5 boards |
|---|---|
| Setup fee | 8.24 |
| Stencil | 1.55 |
| Panel | 0.00 |
| Large size | 0.00 |
| Components (27 items) | 64.44 |
| Extended components fee (16 extended part numbers) | 43.26 |
| SMT assembly | 4.80 |
| Hand-soldering labour fee | 3.61 |
| Manual assembly (the through-hole J1, J2, J3) | 11.22 |
| Nitrogen reflow soldering | 0.91 |
| **Economic PCBA price** | **138.03** |

Build time in the quote: PCB 3 days, assembly 3-4 days, no extra charge.

## Where the money goes

- **Parts, 64.44** (12.89 per board), 101 parts on 27 BOM lines.
- **Extended-part fees, 43.26**: 16 of the 27 BOM lines are extended parts (the logic chips, MOSFETs,
  connectors, D3, F1, F2, SW1). This fee is per part number and order, not per board, so it is the
  same for 5 or 50 boards.
- **Through-hole parts, 14.83** (manual assembly 11.22 + hand-soldering labour 3.61): the C connector
  J1 and the two Tang sockets J2/J3. Leaving them out of the assembly and soldering them yourself
  saves this.
- **Setup and stencil, 9.79.**

## The same order with Standard PCBA (other solder-mask colour)

The first quote, with a non-green mask, came out at **$198.79**: PCB 39.70 (engineering fee 25.00,
colour 8.00, board 6.70) and Standard PCBA 159.09 (setup 25.75, stencil 8.27, components 65.78,
feeder loading 38.75, SMT 5.20, hand-soldering 3.61, manual assembly 11.22, packaging 0.51).
Screenshot: [images/odin-rev1-jlcpcb-quote-standard-pcba.png](images/odin-rev1-jlcpcb-quote-standard-pcba.png).

## Notes

- U4/U5, the 74LVT16245B (C458772), had 24 in stock on 2026-12-26; five boards need 10. If the stock
  is gone when ordering, pre-order it in JLCPCB's parts manager. See
  [ODIN-manufacturing/README.md](../hardware/kicad/rev1/ODIN-manufacturing/README.md).
- Prices move. This is JLCPCB's quote on the day, not an invoice: the order page has the last word.
- The earlier planning estimate (all options, before the board existed) is in
  [PLAN.md](PLAN.md#7-cost-estimates-5-boards-jlcpcb-2026-12-17).
