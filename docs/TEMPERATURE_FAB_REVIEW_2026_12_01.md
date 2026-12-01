# Pisa temperature card fabrication review

December 1, 2026. **TEMP-FAB1 passes the checked CAD rules. Fabrication release is pending confirmation of the mating-edge process and fit.** The published TEMP-LAYOUT-1 source was verified at GitHub commit `72f7304704bcf4f3080f133bdf89dd9bc63b3833`. This revision is on local branch `codex/temperature-fabrication-corrections`, based on the corrected backplane at `93677df2ac7b3de30006693dbde2ca89e6ff058b`. The original Pisa archive and the November 17 production exports are retained.

## Corrections and manufacturing data

- Removed paste from both faces of the 34 printed U7 contacts in the board and connector library. U7 remains a printed feature excluded from BOM and placement.
- Removed the 12 paste apertures on R3, R5, R10, R11, R17 and R19 using a local no-paste resistor footprint. Keep those resistors and J1–J8 DNP. R3 could put the 48 V rail on the converter's control input. Installing R3 and R5 together could short the input. R10 could ground DAC DOUT. Populate the bus-2 strap set R12/R18/R20 only. [Mean Well remote-input limits and fuse guidance](https://www.meanwellaustralia.com.au/sites/default/files/2025-01/MEAN%20WELL%20SPAN02%20DPAN02%20Data%20Sheet.pdf)
- Pulled both copper pours back from the T1 contact sweep using an edge-only keepout. Within the candidate CAM mask window the independently checked copper geometry consists of the 17 fingers per face. The calculated adjacent finger gap is **0.890 mm**. The straight edge has **1.532 mm minimum copper setback**, up from 1.440 mm where the old pours extended past the contact ends. The pad positions and outline are unchanged. The individual mask apertures remain in the Gerbers. The requested full window is called out for CAM review. The layout needs no solder-mask DRC waiver. [JLC card-edge process](https://jlcpcb.com/help/article/jlcpcb-gold-fingers)
- Moved U1/U8 reference text away from the component outline and marked the board TEMP FAB1. Both silk spacing findings closed in the supplemental process screen.
- Regenerated the Gerber and drill files, front paste, SMT BOM and matching placement data. The MPN and catalog code at each of the 34 fitted positions match the selected November 17 BOM. The 32 SMT place positions, rotations and sides match the prior CAD. C2 and U3 are in the separate hand-fit list. Confirm live availability and pin 1 in the assembler preview. C2 is 16.1 mm tall at maximum seated case height by the manufacturer dimensions, so check clearance with the actual rack. [KEMET R75H dimensions](https://content.kemet.com/datasheets/KEM_F3121_R75H.pdf) · [Mean Well mechanical outline](https://www.meanwellaustralia.com.au/sites/default/files/2025-01/MEAN%20WELL%20SPAN02%20DPAN02%20Data%20Sheet.pdf)

[CAM notes and review files](../hardware/pisa/TEMP_V0/temp_board_v0/fabrication/TEMP-FAB1/CAM_NOTES.md). The Gerber ZIP contains board layers and drill files. The stencil and assembly files are supplied separately in the same folder.

## Verification

| Check | Result |
|---|---|
| Native KiCad 10.0.6 ERC | 0 errors, 235 inherited off-grid findings |
| Saved-board DRC and schematic parity | 0 errors, 0 unrouted, 0 parity issues, 53 inherited library advisories |
| Supplemental two-layer JLC process screen | 0 errors, 53 inherited library advisories, 4 missing courtyards on board-only artwork or U7 printed edge, 0 silk spacing warnings |
| Independent schematic/PCB pin group comparison | 215 connected positions agree. All component positions, routed tracks, via locations, plated component holes, pad copper, outline and rated components match the published source |
| Independent Gerber/Excellon inspection | All 159 drill hits agree in position, plating and diameter. Maximum observed absolute coordinate difference 0.00008 mm. Two copper layers plot. 46 removed paste apertures, front-only paste on the 32 SMT placements |
| Repository temperature and backplane regression | All eight DAC-to-ADC paths and matching T1→J14/J15 outputs pass. The checked T1→M1 mappings include SCLK 38, MOSI 36, temperature MISO 34, ADC CS 45, DAC CS 47, EOC 43, host power/return 39/40 and input power/return 1/2 |

No error rules were disabled and no checks were newly waived. The supplemental screen models JLC's published feature limits. Supplier process and fit acceptance require JLC's reply and an actual mating pair. The remaining findings and checked dimensions are recorded in the [check evidence](verification/temperature_fab1_2026_12_01/verification.json). [JLC fabrication capability](https://jlcpcb.com/capabilities/pcb-capabilities)

## Release and first-article checks

1. Confirm the actual TE 5-5530843-3 mating drawing, received socket and rack clearances. Obtain JLC CAM acceptance for the 1.60 mm mating thickness, gold finish, 30° bevel, mask window and preserved copper. Verify mechanical fit with power off. The backplane's own T1 finished-hole quote remains governed by its fabrication notes. [TE part](https://www.te.com/en/product-5-5530843-3.html) · [Backplane process notes](PISA_FAB1_PROCESS.md)
2. Check C2 and U3 lead fit and polarity/orientation. Confirm separate host return, 48 V input return and analog output return. Use a current-limited temperature-only setup with the converter's recommended **250 mA time-delay input fuse** and a holder with a suitable DC rating. A shared multi-card backplane feed needs separate branch protection where applicable. Verify no undervoltage restart or 5 V overshoot during power-up before connecting the outputs. [Mean Well SPAN02](https://www.meanwellaustralia.com.au/sites/default/files/2025-01/MEAN%20WELL%20SPAN02%20DPAN02%20Data%20Sheet.pdf)
3. Integrate the Arty temperature SPI path on bus 2. Keep the two temperature MISO lines separate for a two-backplane run and separate from CVE MISO. With both selects inactive, change the SPI edge mode as required between the TLV2548 ADC and DAC128S085 DAC. Use the external ADC reference, follow TI startup and channel sequencing, and measure real settling, acquisition and CS timing. The previously modeled guards remain commissioning targets. [ADC datasheet](https://www.ti.com/lit/ds/symlink/tlv2548.pdf) · [DAC datasheet](https://www.ti.com/lit/ds/symlink/dac128s085.pdf)
4. Measure all eight output voltages with an independently referenced meter through the planned range and representative load. The card emulates voltages. Its channels share a return. For the physical CMU, verify the two NTC channels' measured bias, protected returns, allowed voltage/headroom and startup behavior before connecting a selected output. Check settling and temperature/error conversion before considering more cards. [Temperature schematic review](TEMPERATURE_SCHEMATIC_REVIEW_2026_11_17.md)

No manufacturer submission, order or hardware work was performed.
