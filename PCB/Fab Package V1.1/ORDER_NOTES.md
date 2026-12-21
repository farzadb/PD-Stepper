# PD-Stepper V1.1 – fab & assembly package

Built from github.com/joshr120/PD-Stepper (commit 3c40073: `PD Stepper V1.PcbDoc` + `PD Stepper V1.1 GERBERS.zip`) and your `PD_Stepper_BOM.xlsx`.

## What's in here

| Path | Use it for |
|---|---|
| `Gerbers/PD-Stepper_V1.1_Gerbers.zip` | Bare-board fabrication at either fab |
| `JLCPCB/PD-Stepper_JLCPCB_BOM.xlsx` + `PD-Stepper_JLCPCB_CPL.csv` | JLCPCB **Standard** PCBA, top side (63 parts) |
| `JLCPCB/*_both-sides.*` | JLCPCB **Standard** PCBA, both sides (64 parts, adds IC1 on the bottom) |
| `JLCPCB/current-cart/` | The exact files in your 26 Nov 2026 cart: top side, 61 parts, U3 and P1 left out to hand-solder |
| `PCBWay/PD-Stepper_PCBWay_BOM.xlsx` + `PD-Stepper_PCBWay_Centroid.csv` | PCBWay turnkey assembly, both sides, designer's exact part numbers |
| `placement_check_top.png`, `placement_check_bottom.png` | Reference for checking the fab's placement preview |

**Gerbers:** the designer's V1.1 files, byte-for-byte. Only non-fabrication files were dropped (Altium reports, drill drawing `.GD1`, drill guide `.GG1`) plus the duplicate "Profile" outline `.GM`; the board outline is `.GM2`. Layer stack: `.GTL` top, `.GP1` inner 1 (GND plane), `.GP2` inner 2 (PWR plane), `.GBL` bottom. The two inner layers are Altium negative planes, which both fabs handle.

## PCB order settings (both fabs)

- Layers 4, thickness 1.6 mm, size 42.3 x 42.3 mm (the fab reads this from the outline)
- Minimum track 0.15 mm, clearance rule 0.2 mm, smallest via 0.3 mm drill / 0.55 mm pad: all standard options, no surcharge
- Copper 1 oz outer (inner default)
- Surface finish: ENIG recommended because the LGA module, QFN and ESP32 module need flat pads. Lead-free HASL also works.
- Via covering: leave at the default. U1, U3 and U4 have thermal vias inside their exposed pads; that's the original design.
- The USB-C shell uses 4 plated slots and there are 2 non-plated 0.6 mm holes. Both are in the drill files.

## Placement data

- Origin is the board centre, the same origin the gerbers use. Units are mm. Rotation follows the Altium convention (counter-clockwise, viewed from the top).
- PCBWay centroid: the centre point is the part-body centre, taken from the courtyard. It differs from the pad-pattern centre only for U2 (2.53 mm toward the antenna), J4 (0.88 mm) and SW1–SW3 (0.33 mm).
- JLCPCB CPL: those five parts use the pad-pattern centre instead, because JLCPCB's models are centred on their pads. U1 and U4 are set to 270° because JLCPCB's models for them put pin 1 a quarter-turn away from the Altium footprint. Both corrections were checked in JLCPCB's placement preview.
- Checked: all 290 solder-paste openings in the gerbers line up with a footprint pad, to 0.000 mm.

## Do not place

R5 is the pads for an optional 10k NTC on the bottom; fit it by hand if you want motor-temperature sensing. R18 is the optional fixed PD-voltage resistor. J1–J3 are 3-way solder jumpers, not components.

## JLCPCB notes

Updated after the 26 Nov 2026 order walkthrough.

1. **Use Standard PCBA.** JLCPCB lists U2 (the ESP32-S3-MINI-1 module) as Standard-only, so Economic isn't possible. Standard pads this 42 mm board out to 70.3 x 70.3 mm with edge rails. Use the top-side files and hand-solder IC1 (AS5600, SOIC-8) on the bottom, or use the both-sides files and pay the double-sided fees.
2. **In-stock picks now in the BOM:**
   - U4 → C26646246 (JLCPCB now stocks it)
   - R14 → C25885 (UNI-ROYAL 0402WGF2701TCE, 2.7 kΩ 1 %)
   - R6, R7 → C5127781 (HoLRT1206-1W-100mR-1 %, 1 W current sense)
   - C16, C18 → C6119901 (22 µF 35 V X5R 0805)
3. **Same-spec substitutes**, used because the designer's part isn't on LCSC:
   - C2, C4, C14 → C1518208 (Murata GRM155R61H105KE05D, 1 µF 50 V X5R 0402)
   - LED1 → C2288 (KT-0603B blue)
   - LED3, LED4 → C12624 (KT-0603G green)
4. **Out of stock on 26 Nov 2026** at both JLCPCB and LCSC: U3 (CH224K, C970725) and P1 (JST S4B-PH-SM4-TB, C265102). The `current-cart` files leave them out so you can hand-solder them; U3 needs hot air because of its ground pad. Don't substitute the CH224A for U3. Its configuration pins map 15 V → 20 V and 20 V → 28 V, and U4 is only rated to 22 V. If you add U3 or P1 back, check them in the preview, since neither has been verified there: U3's pin 1 should be at the upper-left and P1's opening should face the left edge.
5. **Stock moves quickly.** C16/C18 ran out between parts matching and pricing, which made the quote fail with "fee item calculate failed". Re-check the BOM page each time.
6. **Fallbacks** if a part shows no stock:
   - LED2 → C2286 (KT-0603R red, a Basic part)
   - D1, D2 → C5199850 (UMW LESD5D5.0CT1G)
   - U1 → C465949 (TMC2209-LA; C2150710 is the same chip on tape and reel)
7. IC1's orientation in the both-sides file hasn't been checked in JLCPCB's preview.
8. **Approve placement before production.** Set "Confirm Parts Placement" to Yes (Standard only) and tick "Do not confirm automatically". Then check the DFM placement file in Order History, 4–6 hours after ordering. In JLCPCB's preview a pink dot marks pin 1. Check the polarised and asymmetric parts against this table (top-view coordinates):

| Ref | Mark | Location (mm) | Side of part |
|---|---|---|---|
| U1 | TMC2209 pin 1 | (-9.18, -10.06) | upper-left |
| U2 | ESP32-S3 pin 1 | (-7.00, 14.32) | upper-left |
| U3 | CH224K pin 1 | (8.38, -7.24) | upper-left |
| U4 | MPM3612 pin 1 | (6.31, -2.01) | upper-left |
| IC1 | AS5600 pin 1 (bottom, seen from the top) | (2.65, 1.91) | upper-right |
| J4 | USB-C A1/B12; the opening faces the right board edge | (14.30, -3.20) | lower-left |
| J5 | pin 1 (GND); the opening faces the left edge | (-16.13, 10.16) | upper-right |
| J6 | pin 1 (GND); the opening faces the right edge | (16.06, 7.90) | lower-left |
| P1 | pin 1 (A1); the opening faces the left edge | (-13.46, 1.22) | upper-right |
| C8 | + terminal | (2.54, -10.20) | upper |
| LED1 / LED2 | cathode | (-11.16, 18.29) / (9.66, 18.29) | left |
| LED3 / LED4 | cathode | (18.15, -7.24) / (1.13, -4.32) | right |
| SW1–SW3 | actuators face the bottom board edge | | |

## Parts you solder yourself (JLCPCB cart as of 26 Nov 2026)

One of each per board, so 5 of each for 5 boards, plus a couple of spares:

| Ref | Part | How |
|---|---|---|
| U3 | WCH CH224K, ESSOP-10 (out of stock at LCSC on 26 Nov) | Hot air, not the hotplate. Add flux; the pads may arrive pre-tinned. |
| P1 | JST S4B-PH-SM4-TB(LF)(SN), right-angle SMD | Iron. The opening faces the left board edge. |
| IC1 | ams OSRAM AS5600-ASOT, SOIC-8, **bottom side** | Iron. Pin 1 is at (2.65, 1.91) seen from the top, next to the board's pin-1 mark. |

## PCBWay notes

Order turnkey. PCBWay buys the designer's exact part numbers and assembles both sides. The BOM has a "Do Not Place" sheet. The centroid file also includes the Altium reference point (Ref-X/Y) and the pin-1 location (Pad-X/Y), so their engineers can confirm orientation.
