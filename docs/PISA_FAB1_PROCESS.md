# Pisa CVE and backplane FAB1

November 30, 2026. The first article is one CVE and one backplane. The source design is Pisa commit `72f7304704bcf4f3080f133bdf89dd9bc63b3833` in the team fork. Open `hardware/pisa/Cella_V2/board/CellBoard_v2_10x10.kicad_pro` and `hardware/pisa/board_V2/board.kicad_pro` in KiCad 10. Use the refreshed assembly tables and Gerber/Excellon files from the controller repository's FAB1 review.

## Single CVE

- U5.19 and U9.19 clear the saved GND fill by 0.2005 mm. The footprint clearance is 0.20 mm and the footprint mask expansion is zero. Both locations pass the stricter copper and mask screen.
- U3 comprises 26 printed fingers. Fit no U3 component and apply no solder paste to either face. Use a 1.60 mm finished-card target, ENIG board finish and quote hard gold over nickel on the fingers with a 30° insertion bevel. Verify the manufactured mated thickness and wipe against TE 1761426-3. Agree a fully opened mating strip and bevel cross-section with CAM. Check the actual copper setback on both faces before accepting a finish/mask/bevel edit. Maintain the pad lengths and card profile. [JLC mating-edge fabrication guidance](https://jlcpcb.com/help/article/jlcpcb-gold-fingers) · [TE 1761426-3](https://www.te.com/en/product-1761426-3.html) · [TE 114-13018 §3.7](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=English&DocNm=114-13018&DocType=Specification+Or+Standard&PartCntxt=1761426-3)
- R4 is DNP. Fit R17 as UNI-ROYAL 0805W8F0000T5E, 0 Ω, C17477. Fit R16 CRF2512-FZ-R005ELF, C2089602, and U8 LM4041CIDCKR, C2156783. Use the bus-1 straps R40/R42/R44. Leave R41/R43/R45 and J2/J3/J4 jumpers open. Install J2/J3/J4 header bodies per BOM. Probe the TP holes directly for the first article. Hand-fit C4/C5, J1–J7, RB1 and U1. Check C4/C5 polarity and U1 orientation.
- U5/U9 each use 24 plated 0.33 mm vias under the exposed pad, on a 0.65 × 0.60 mm grid, and four outer holes. They connect to the floating analog GND on both layers. Fill and cap the 48 under-pad vias only using the FAB1 coordinate map. Keep the four outer holes per IC covered. Use the supplied F.Paste with the four existing PowerPAD paste apertures per part and a 100 µm first-article stencil. Review paste transfer and inspect PowerPAD wetting/voiding by X-ray. The count and drill meet the TI example's small-via guidance. The existing two-layer copper spread and 0.55 mm via pads differ from TI's illustrated board. [TI OPA569 thermal layout, pp. 18–19](https://www.ti.com/lit/ds/symlink/opa569.pdf)
- Fit RB1 as 22 Ω, 3 W, in the axial land with its body 2–3 mm above the PCB. At 5.0 V it dissipates 1.136 W. At 5.1 V and −5% resistance it dissipates 1.245 W. Keep the body clear of the board and adjacent parts. Record the converter, both amplifiers, underside copper and RB1 temperatures through steady state. Start unloaded and add a bounded resistive load, then the representative CMU and cable load. Measure output settling, overshoot, ringing, current sharing, thermal flags and both source/sink directions covered by the intended demonstration. Any oscillation, limit cycling, thermal flag or component derating violation blocks operation at that test point. The 2 A amplifier headline is outside the qualified envelope. The one-card test must pass before scaling. See the [electrical review](CVE_SCHEMATIC_REVIEW_2026_11_10.md).

## Backplane fabrication and fit

Use 1.60 mm two-layer FR-4, 1 oz copper, ENIG. Quote the finished diameters below separately. Nominal hole sizes in Excellon do not convey the requested tolerance.

| References | Qty holes | Nominal and acceptance range | Basis |
|---|---:|---|---|
| M1, T1 | 80 + 34 | 1.016 ± 0.050 mm, 0.966–1.066 mm | Inside TE drawing 5530843 finished range 0.940–1.092 mm. The 1.65 mm lands give 0.292 mm minimum nominal-edge annulus at the upper diameter before drill-position error. |
| J1–J4, J6/J7, J9–J12 | 20 | 1.25 ± 0.05 mm, 1.20–1.30 mm | Centers the KEFA drawing hole range. |
| C1–C8 | 304 | 1.10 mm inherited CAD | Drawing-dependent. Obtain a readable copy of TE drawing 1761426 B1, confirm the solder-tail/retention hole requirements and gauge a mating sample before release. The SEC II family figure lists 1.02 ± 0.08 mm for typical solder contacts. It does not establish this mixed-signal/power connector's specific retention dimensions. |
| J5/J8/J13–J15 | 80 holes in 40 land pairs | 1.20 mm CAD, request 1.15–1.25 mm | Engineering tolerance for XY308-2.54-8P. Fit the y = 5.08 mm local row only. Verify tail fit and solder fill. |

The specified ±0.05 mm soldered holes exceed JLC's published standard tolerance capability. Require a written quote covering these dimensions or use a process that can meet them. JLC's listed ±0.05 mm press-fit option has layer/finish restrictions. [JLC finished-hole tolerances](https://jlcpcb.com/capabilities/Capab) · [TE drawing 5530843](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=English&DocNm=5530843&DocType=Customer+Drawing&PartCntxt=2-5530843-0) · [Connector references and drawings](BACKPLANE_SCHEMATIC_REVIEW_2026_11_10.md)

Install all eight CVE sockets for the slot checkout. I1 and Aux1–Aux22 are DNP. Fit R1–R7 for the chosen backplane. U5/U6/U7 and H1–H12 are board features. Fit M1 and T1 per BOM. Leave T1, J5/J8 and J12–J15 disconnected for the one-card bring-up.

## First-article harness

The harness below is for the existing Arty Z7-20 and slot 1. Use a keyed 80-contact mating **edge-card adapter** for TE 2-5530843-0, with mechanical polarization, pin-1 marking, a shrouded labeled logic connector and strain relief. Its detailed carrier artwork is separate from the two PCBs. Pin numbers are socket designations. Check continuity on the fully mated hardware before energizing.

| Signal | Backplane termination | Other end |
|---|---|---|
| +48 V / power return | J1.1 / J1.2 | Current-limited isolated 48 V source, red/black 22 AWG pair, ≤0.5 m. Put a Littelfuse 0477001.MXP 1 A time-delay fuse at the positive source in a finger-safe 5 × 20 mm holder rated at least 60 VDC. Verify the fuse interrupt rating against the available source fault current. [477 family datasheet](https://www.littelfuse.com/assetdocs/littelfuse_fuse_477_datasheet.pdf?assetguid=624ac410-146d-47dc-9971-cdaaa78f2c78) Confirm inrush and fuse clearing for the specific supply. |
| Host +3.3 V / GNDS | M1.39 / M1.40 | Regulated, current-limited 3.3 V source with return bonded to Arty signal ground. Use 24 AWG power/return. Tie the signal harness returns to GNDS at the adapter. |
| MOSI, clock, MISO | M1.35 / .37 / .33 | Arty CK_IO2 / CK_IO3 / CK_IO4 |
| ADC and DAC selects | M1.46 / .44 | Arty CK_IO5 / CK_IO6 |
| Mux address A0/A1/A2 | M1.26 / .28 / .30 | Arty CK_IO7 / CK_IO8 / CK_IO9 |
| Floating cell − / + | J2.1 / J2.2 | Independent floating DMM/load for slot 1. Leave open at first power-up. |

Use ≤0.25 m 26 AWG for logic and route clock adjacent to a GNDS return. Leave M1.1 and M1.2 entirely unconnected in the logic adapter. Keep 48 V return, GNDS and floating cell return separate. Use compatible insulated terminations for the selected terminal block. Keep all relay controls open, since their LED drive requires external current limiting. Avoid USB or instrument ground bonds across the isolated domains.

Power off both supplies before inserting the CVE or moving it to another slot. Verify power polarity, isolation and all 10 M1 connections with the card and adapter seated. With output unloaded, bring up the host side with both chip selects inactive, then apply current-limited 48 V and verify the card rails before SPI. Move the select pair and match the mux address for each subsequent slot using the [eight-slot pin map](PISA_ONBOARD_READBACK.md#fpga-interface-at-m1). Qualify CS timing and MISO at the farthest slot before increasing clock speed. The second-backplane, CMU stack and temperature interfaces require their own assembled checkout. [16S tap harness](Pisa_16S_CMU_harness.csv)
