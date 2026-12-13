# nmWave Interferometer: Parts to Buy

This list is pulled from the KiCad schematics in `electronics/` (control_board_v2.0, photodiode_board_v3, LaserDiodeBoard_v2), the firmware, the README and the FreeCAD models.
3D-printed and CNC parts (case, base plate, laser mounts, CCR mounts, jigs) are **left out**, as you asked.

Notes:
- **Qty** = the number on the board. **Buy** = what I'd order, with spares for tiny parts you will lose.
- Passives: the control board uses 0603 for nearly everything. The photodiode and laser boards use the 0603/0805 "HandSolder" footprints, which take the same parts.
- Capacitors: X7R or X5R ceramic. Use ≥16 V for anything on the 12 V / 10 V rails and ≥25 V on the 12 V input (C1, C2).
- Resistors: 1 % thick film. R4/R5/R8/R9 (380 k) set TIA gain; 1 % parts are fine there.
- Items marked **(inferred)** don't appear in the repo as a part number. I worked out the requirement from the CAD or circuit, so check it before you buy.

---

## 0. Before anything else: safety

| Item | Qty | Notes |
|---|---|---|
| Laser safety goggles, OD ≥ 3 at 510–530 nm | 1 | The PLT5 516FA is a 30 mW Class 3B laser. Buy goggles rated for the band, not generic "green" ones. |

---

## 1. Optics and laser

| Item | Qty | Buy | Notes |
|---|---|---|---|
| **Osram PLT5 516FA** laser diode (516 nm, 30 mW, TO-56 3.8 mm) | 1 | 2 | The README's current pick (~$12). A spare helps because one ESD hit kills it. Alternative: PLT520B (coherence > 4 m, but 225 mA nominal). |
| Aspheric collimating lens, ~6 mm diameter, f ≈ 4–5 mm, AR-coated for visible | 1 | 2 | **(inferred)** LaserMountC has a machined lens bore (~6 mm) and a 5 mm thread-mill operation. Check the bore in `construction/LaserMountC.FCStd` before you order. |
| Solid-glass corner-cube retroreflector | 2 | 2 | **(inferred size)** The CAD part `CornerCubeReflector` is a cut-down cube about 20 mm across. Buy two the same size, with uncoated or silver-backed TIR faces. Cheap ones from AliExpress/eBay work. |
| 6 mm clear float glass offcut (a few cm²) | 1 | 1 piece | The beam splitter is ground from this to 22 × 13 × 6 mm. No coating is needed; it uses the bare-glass Fresnel reflection. |
| Small first-surface (front-silvered) mirror, 12 × 8 × 2 mm | 1 | 2–3 | `Mirror.FCStd` = 12 × 8 × 2 mm. Cut it from a larger first-surface mirror. **Do not use a back-silvered bathroom mirror**: it creates ghost beams. |
| **SFH229** Si PIN photodiode (3 mm LED package) | 4 | 6–8 | You grind the lens off with sandpaper and a jig, so expect to ruin a couple. |

---

## 2. PCB fabrication

| Board | Layers | Qty | Notes |
|---|---|---|---|
| control_board_v2.0 | **4-layer** (F.Cu, In1, In2, B.Cu) | 1 (fabs make 5) | Export Gerbers from KiCad. |
| photodiode_board_v3 | 2-layer | 1 (fabs make 5) | Ready-made JLCPCB Gerbers are in `electronics/photodiode_board_v3/production_jlcpcb/`. |
| LaserDiodeBoard_v2 | 2-layer | 1 | Optional, see section 6. |
| SMD stencils | – | 1 per board | Strongly recommended for the LQFP-64 and SOIC parts. |

Order the PCBs **on day 1**. Fab plus shipping is usually 5–8 days, which uses up most of your 8-day window.

---

## 3. Control board (control_board_v2.0)

### ICs and active parts
| Ref | Part | Package | Qty | Role |
|---|---|---|---|---|
| U6 | **STM32G431RBT6** | LQFP-64 | 1 | MCU (dual ADC, DAC, USB) |
| U5 | **MCP3426A0-E/SN** | SOIC-8 | 1 | 16-bit ΔΣ ADC for the two NTCs (I²C address 0x68) |
| U4 | **MCP1825S-3302E/DB** | SOT-223-3 | 1 | 5 V → 3.3 V digital LDO |
| U1 | **MCP1700T-3002E/TT** | SOT-23 | 1 | 5 V → 3.0 V clean analog supply (VDDA / VREF+) |
| U3 | **LMV321ILT** | SOT-23-5 | 1 | Laser current-source op-amp. **Not** LMV321RILT, which has a different pinout (schematic note). |
| U2 | DC-DC buck module, 17 × 12 mm (Mini-360 style, IN+/IN−/OUT+/OUT− pads) | module | 1 | 12 V → ~5.3 V. The schematic labels it "DCDC_3.3V", but its output feeds the **+5 V** rail through D1 into a 3.3 V LDO. Set the trimmer to **≈5.3 V** before you solder it in. **(inferred module type)** |
| Q1 | **BCX56** (NPN, 1 A) | SOT-89 | 1 | Laser current-sink pass transistor |
| Q2 | **IRLML6244** (N-MOSFET, logic level) | SOT-23 | 1 | Heater PWM switch |
| D1, D2, D3, D8 | **PMEG4010CEJ** Schottky | SOD-323F | 4 | Power OR-ing, flyback, clamp |
| D5, D9, D10, D11 | **PRTR5V0U2X** ESD array | SOT-143 | 4 | ESD on USB, UART, reset/boot, phase lines |
| Y1 | 12.000 MHz crystal (MJ-12.000-33412 or any 12 MHz, CL ≈ 8–10 pF) | SMD 5032 4-pin | 1 | HSE clock (firmware assumes 12 MHz) |
| D4, D6, D7 | LED | 0603 | 3 | PWR, LED1, LED2 |
| FB1–FB4 | Ferrite bead (e.g. 600 Ω @ 100 MHz) | 0603 | 4 | Supply/sensor filtering |

### Passives
| Value | Package | Qty | Refs |
|---|---|---|---|
| 0.1 µF | 0603 | 15 | C4, C7, C10, C14–C17, C19, C22, C24, C26, C28, C31, C34, C35 |
| 1 µF | 0603 | 4 | C20, C21, C23, C25 |
| 10 µF | 0603 | 8 | C3, C5, C6, C8, C11, C12, C13, C18 |
| 10 µF, ≥16 V (25 V better) | 0805 | 2 | C1, C2 |
| 100 pF (C0G) | 0603 | 4 | C9, C27, C32, C33 |
| 15 pF (C0G) | 0603 | 2 | C29, C30 (crystal load) |
| 0 Ω | 0603 | 1 | R16 |
| 10 Ω, **MiniMELF 0204** (1 %, low TC, ≥0.25 W) | MiniMELF | 1 | R5: laser current-sense resistor. Its tolerance and tempco set the laser current directly. |
| 1 k | 0603 | 1 | R3 |
| 1.5 k | 0603 | 3 | R20 (**do not populate**, per the schematic note), R21, R22 |
| 3.3 k | 0603 | 1 | R6 |
| 4.7 k | 0603 | 4 | R8, R9, R14, R15 (I²C pull-ups) |
| 10 k | 0603 | 6 | R1, R4, R7, R11, R17, R18 |
| 82 k (1 %) | 0603 | 2 | R12, R19 (NTC pull-ups) |
| 100 k | 0603 | 3 | R2, R10, R13 |
| 2 k trimmer, **Bourns 3266X** (single-turn, side adjust) | 3266X | 1 | RV1: sets the laser DC current |

### Connectors and mechanics
| Ref | Part | Qty |
|---|---|---|
| J1 | **AMASS XT30U-F** (female, vertical PCB) + matching **XT30 male** on your power lead | 1 + 1 |
| J5 | **Molex PicoBlade 53261-1271** (12-pin, 1.25 mm, right-angle SMD) | 1 |
| J3, J8 | **U.FL / MHF1** jack (Linx CONMHF1-SMD-T or Hirose U.FL-R-SMT-1) | 2 |
| J6 | Micro-USB B, **Amphenol 10118194-0001LF** | 1 |
| J4 | **JST PH B4B-PH-K** (4-pin, 2.0 mm), UART | 1 |
| J2 | 1×4 pin header, 2.54 mm (display) | 1 |
| J7 | 2×4 pin header, 2.54 mm (SWD/GPIO) | 1 |
| SW1, SW2 | **Alps SKQG** tactile switch (without stem), Reset + Boot | 2 |
| H1–H4 | M2.5 screws + standoffs | 4 |

---

## 4. Photodiode board (photodiode_board_v3)

### Active parts
| Ref | Part | Package | Qty | Role |
|---|---|---|---|---|
| U2, U3 | **OPA2375** (dual op-amp) | SOIC-8 | 2 | Transimpedance amplifiers, 4 channels |
| U1 | **MCP1703AT-3302E/CB** | SOT-23 | 1 | 12 V → 3.3 V LDO (the MCP1703 takes up to 16 V; the MCP1700 does not) |
| U4 | **TL431** (TL431QDBZR) | SOT-23 | 1 | Makes the +10.2 V photodiode bias |
| D2–D5 | **SFH229** (already in section 1) | 3 mm | 4 | Photodiodes |
| D6 | **PMEG4010EJ** Schottky | SOD-323F | 1 | 12 V input diode |
| D1 | LED | 0603 | 1 | Power indicator |
| FB1–FB4 | Ferrite bead | 0603 | 4 | |

### Passives
| Value | Package | Qty | Refs |
|---|---|---|---|
| 100 pF (C0G) | 0603 | 7 | C3, C6, C9, C14, C16, C17, C24 (C9, C17 = fast TIA feedback) |
| 10 nF (C0G/X7R) | 0603 | 2 | C10, C18 (slow TIA feedback) |
| 0.1 µF | 0603 | 1 | C23 |
| 1 µF (≥16 V) | 0603 | 11 | C1, C2, C4, C5, C7, C8, C12, C13, C15, C22, C25 |
| 10 µF (≥16 V) | 0805 | 4 | C11, C19, C20, C21 |
| 50 Ω (49.9 Ω) | 0603 | 2 | R7, R10 (coax back-termination) |
| 1 k | 0603 | 1 | R2 |
| 2.2 k (1 %) | 0603 | 1 | R6 (TL431 divider) |
| 6.8 k (1 %) | 0603 | 1 | R3 (TL431 divider) |
| 10 k | 0603 | 1 | R1 |
| 380 k (1 %; 383 k E96 is fine) | 0603 | 4 | R4, R5, R8, R9 (TIA gain) |

### Connectors
| Ref | Part | Qty |
|---|---|---|
| J5 | **Molex PicoBlade 53261-1271** | 1 |
| J1, J2 | U.FL / MHF1 jack | 2 |
| J4 | **JST ZH B8B-ZR** (8-pin, 1.5 mm, vertical) | 1 |
| J3 | 1×3 header 2.54 mm | 1 |
| J6 | 1×2 header 2.54 mm (NTC2, ambient sensor) | 1 |
| H1–H8 | M2.5 screws | 8 |

---

## 5. Cables, sensors and power

| Item | Qty | Notes |
|---|---|---|
| **PicoBlade 1.25 mm 12-pin cable, both ends, reversed/"opposite-side"** (Molex 15134-1200 style) | 1 | The boards are wired so that pin *n* on one end meets pin **13 − n** on the other (checked from the netlists). Get the reversed type, or crimp your own. |
| **U.FL ↔ U.FL coax jumper** (1.13 mm or RG178), ~10–15 cm | 2 | Phase A and Phase B from the photodiode board to the control board. |
| **JST ZH 1.5 mm 8-pin** cable/housing + crimps | 1 | Photodiode board ↔ laser mount (LD+, LD−, heater±, NTC1, 12 V, GND). |
| **NTC thermistor 100 kΩ, B = 3950** (small glass bead/epoxy) | 2 | NTC1 on the laser mount and NTC2 for air temperature. Both values are hard-coded in the firmware (R0 = 100 k, B = 3950). |
| Heater for the laser mount | 1 | Either the resistors on LaserDiodeBoard_v2 (see section 6) or a small power resistor glued to the mount, e.g. **47–100 Ω, 2–3 W**. At 12 V: 100 Ω gives 1.4 W at 100 % duty. **(inferred sizing)** |
| **12 V DC power supply, ≥1 A**, with a lead terminated in an XT30 male | 1 | |
| Micro-USB data cable | 1 | Firmware flashes over USB DFU (`upload_protocol = dfu`) and logs over USB-CDC. |
| 0.96" SSD1306 I²C OLED (GND/VCC/SCL/SDA order) | 1 | **Optional.** There's a header for it, but the firmware doesn't use it yet. Check the pin order against J2: GND, 3.3 V, SCK, SDA. |
| USB-UART adapter, 3.3 V | 1 | **Optional**, for UART4 (J4). |
| ST-Link V2 (clone OK) | 1 | **Optional.** Only needed if USB-DFU fails (SWD is on J7). |

---

## 6. Laser diode board (LaserDiodeBoard_v2): optional

This board is from an earlier generation. It uses a **DS18B20** temperature sensor and its **own heater MOSFET**, while the current control board expects an **NTC** and switches the heater itself. For the current stack you can skip it and put the NTC and heater on the laser mount directly. If you do build it:

| Ref | Part | Qty |
|---|---|---|
| Q1 | NDS355AN or 2N7002K (logic-level, Id > 300 mA) SOT-23 | 1 |
| T1 | DS18B20 (TO-92) | 1 |
| R1–R4 | Heater resistors, 0805, value not given in the schematic. Suggest **4 × 100 Ω** (0.09 W each at 12 V, inside the 0805 rating) | 4 |
| R5 | Gate resistor, 0603, ~100 Ω (value not given) | 1 |
| C3, C5, C7 | 0603, 100 nF (value not given) | 3 |

---

## 7. Consumables and tools (not components, but you'll need them)

- Diamond whetstone (~400 and ~1000 grit) for grinding the beam splitter, plus a glass cutter (the scoring jig is in `tools_3dprinted/`)
- 400–1000 grit wet sandpaper (for flattening the SFH229 lens)
- UV-curing optical adhesive or 2-part epoxy (fixing the optics), and thermally conductive epoxy (NTC and heater to the laser mount)
- Solder paste, flux, hot-air station or hot plate, fine-tip iron, and a microscope or loupe for the LQFP-64
- Isopropyl alcohol and lens tissue
- Multimeter, plus a 10 Ω resistor and a red LED to test the current source **before** you connect the laser diode
- ESD wrist strap (laser diodes are very ESD-sensitive)
