# What an ODIN rev1 card costs to make

JLCPCB's own quote, read from its order page on 2026-12-26, for **five boards** with JLCPCB fitting
every part in the BOM. All sums are US dollars. **The Tang Nano 20K is not included**: it is bought
separately and plugged into J2/J3. Shipping, customs and tax are not included either.

![JLCPCB quote for ODIN rev1, 5 boards](images/odin-rev1-jlcpcb-quote.png)

| What | 5 boards | Per board |
|---|---|---|
| Bare boards, 99.8 x 98.46 mm, 4 layers, 1.6 mm | 39.70 | 7.94 |
| Assembly and parts, Standard PCBA | 159.09 | 31.82 |
| **Total, without the Tang Nano 20K** | **198.79** | **39.76** |
| Tang Nano 20K, one per card (not in the quote, about 27 each, PLAN.md estimate) | about 135 | about 27 |

## The quote, line by line

Upload: `hardware/kicad/rev1/ODIN-manufacturing/ODIN-gerbers.zip`, `bom-jlcpcb.csv`, `positions.csv`.

| PCB | USD for 5 boards |
|---|---|
| Engineering fee | 25.00 |
| Via covering | 0.00 |
| Solder-mask colour | 8.00 |
| Board | 6.70 |
| **PCB price** | **39.70** |

| Standard PCBA | USD for 5 boards |
|---|---|
| Setup fee | 25.75 |
| Stencil | 8.27 |
| Panel | 0.00 |
| Large size | 0.00 |
| Components (27 items) | 65.78 |
| Feeders loading fee | 38.75 |
| SMT assembly | 5.20 |
| Hand-soldering labour fee | 3.61 |
| Manual assembly (the through-hole J1, J2, J3) | 11.22 |
| Packaging fee | 0.51 |
| **Standard PCBA price** | **159.09** |

Build time in the quote: PCB 3 days, assembly 5-6 days (no extra charge). Faster assembly costs
49.63 (4-5 days) or 99.25 (3-4 days) more.

## Where the money goes

- **Parts, 65.78** (13.16 per board), 101 parts on 27 BOM lines.
- **Fees that do not grow with the number of boards, about 98**: engineering fee 25.00, setup 25.75,
  stencil 8.27 and the feeder fee 38.75 (1.55 for each of the 25 part numbers placed by machine). Ten
  boards would cost much less than twice as much.
- **Solder-mask colour, 8.00**: the colour chosen on the order page costs extra; the default green
  does not.
- **Through-hole parts, 14.83** (manual assembly 11.22 + hand-soldering labour 3.61): the C connector
  J1 and the two Tang sockets J2/J3. Leaving them out of the assembly and soldering them yourself
  saves this.

## Notes

- 4-layer boards are assembled as Standard PCBA only.
- U4/U5, the 74LVT16245B (C458772), had 24 in stock on 2026-12-26; five boards need 10. If the stock
  is gone when ordering, pre-order it in JLCPCB's parts manager. See
  [ODIN-manufacturing/README.md](../hardware/kicad/rev1/ODIN-manufacturing/README.md).
- Prices move. This is JLCPCB's quote on the day, not an invoice: the order page has the last word.
- The earlier planning estimate (all options, before the board existed) is in
  [PLAN.md](PLAN.md#7-cost-estimates-5-boards-jlcpcb-2026-12-17).
