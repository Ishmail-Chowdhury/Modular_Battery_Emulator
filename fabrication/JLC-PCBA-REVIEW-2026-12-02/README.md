# Pisa first-article JLCPCB review

December 2, 2026. The source revision is `9f73e24a5a4f92c461cbceb467a1a7ed61d5142f`, based on CVE and backplane release-review commits `64f20dbb83c0954b80f2732752400401534799b4` and `93677df2ac7b3de30006693dbde2ca89e6ff058b`. The packages cover one board of each design. Each ZIP contains the matching KiCad source, CAM archive, front stencil Gerber, BOM, CPL, hand-fit BOM, December 2 JLC catalog snapshot, raw KiCad reports and hashes. Open the project in KiCad 10.0.6.

| Board | Build changes and review notes | Fitted / SMT / hand-fit |
|---|---|---|
| [Single CVE](Single-CVE-JLC-review.zip) | [D1 replacement, C19 purchasing and CAM notes](Single-CVE-READ_FIRST.md) | 84 / 73 / 11 |
| [CVE backplane](CVE-Backplane-JLC-review.zip) | [U8 catalog code, TE sockets and terminal blocks](CVE-Backplane-READ_FIRST.md) | 49 / 24 / 25 |
| [Temperature card](Temperature-Card-JLC-review.zip) | [Low stock and first-article checks](Temperature-Card-READ_FIRST.md) | 34 / 32 / 2 |

The CVE's PCB and schematic use the same stocked D1. The backplane schematic and PCB carry the exact U8 catalog match. The temperature design retains the selected parts and adds the existing TE mating socket model to the standalone project. The selected board circuit and the manufactured geometry match the previous FAB1 exports in all three packages. Fitted references, placement coordinates, rotations and sides agree with the previous release-review output. Plots compare byte-for-byte after removing export timestamps. The temperature card's fresh back paste plot contains zero flashes.

| Check | CVE | Backplane | Temperature |
|---|---:|---:|---:|
| ERC errors | 0 | 0 | 0 |
| Native DRC errors | 0 | 0 | 0 |
| Unrouted connections | 0 | 0 | 0 |
| Independently matched connected pins | 360 | 538 | 215 |
| Two-layer JLC process screen errors | 0 | 0 | 0 |
| ERC warnings | 679 | 351 | 235 |
| Native DRC warnings | 129 | 126 | 53 |
| Native schematic parity warnings | 92 | 0 | 0 |
| Two-layer process screen warnings | 194 | 154 | 57 |

The CVE's 92 schematic parity warnings are inherited net-name discrepancies. Independent pad-to-schematic membership checking found zero missing, extra or misgrouped connected pins. The native warning sets include inherited schematic grid, symbol and footprint library, and silkscreen advisories. Review the raw reports when changing any affected placement or CAD rule. [Archive validation and hashes](validation.json)

Catalog inventory and Global Sourcing listings are spot checks. Confirm the JLCPCB build site, assembly allocation, supplier minimums and attrition in the actual quote. Through-hole parts use the hand-fit list. These files remain at review status pending the board-specific sourcing and CAM conditions. Bench testing and vendor qualification are recorded in the linked FAB1 notes.
