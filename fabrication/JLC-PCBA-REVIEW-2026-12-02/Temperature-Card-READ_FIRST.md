# Temperature card JLCPCB first-article review

December 2, 2026. Quote basis is one temperature card. Open `KiCad/temp_board_v0.kicad_pro`. The regenerated SMT BOM and CPL match 32 SMT placements. C2 and U3 are listed for hand fit. The original TEMP-FAB1 part numbers are the correct order basis.

The public snapshot showed 3 TI TLV2548CPWR ADCs (U1, C2670506), 4 Würth 865060640001 capacitors (C1, C2163595), and 26 TI DAC128S085CIMT/NOPB DACs (U8, C1554478). Confirm assembly allocation and feeder attrition for U1 and C1 before committing. A TI TLV2548CPW tube source appeared through JLC Global Sourcing. Any packaging change requires an exact assembly match and a quote. The exact C1 was also found in Global Sourcing. [JLCPCB sourcing](https://jlcpcb.com/help/article/pcba-parts-sourcing-instruction) · [TI TLV2548](https://www.ti.com/lit/ds/symlink/tlv2548.pdf) · [Würth C1](https://www.we-online.com/components/products/datasheet/865060640001.pdf)

The CAM archive includes TEMP-FAB1 process notes, the card-edge drawing and drill data. Confirm 1.60 mm mating thickness, gold finish, mask window, 30° bevel and mating fit with backplane T1. Confirm the 100 µm front stencil. Check all eight temperature paths, SPI mode changes, ADC acquisition/settling and CS timing on the first article.
