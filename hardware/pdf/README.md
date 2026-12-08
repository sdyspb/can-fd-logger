# Reference Documentation

This directory stores reference documentation (PDF/JPG) for the key system components.

## File map

| File | Component | Description | Datasheet / link |
|---|---|---|---|
| [`sbc/ArmSoM-Sige7_1V1_20231218 Sch.pdf`](sbc/ArmSoM-Sige7_1V1_20231218%20Sch.pdf) | ArmSoM **Sige7** (RK3588) | SBC board schematic v1.1 | [ArmSoM Sige7 — docs](https://docs.armsom.org/armsom-sige7) |
| [`sbc/armsom-sige5-1v3_Sch.pdf`](sbc/armsom-sige5-1v3_Sch.pdf) | ArmSoM **Sige5** (RK3576) | SBC board schematic v1.3 (primary SBC) | [ArmSoM Sige5 — docs](https://docs.armsom.org/armsom-sige5) |
| [`fc7300/FC7300_Demo_V1.0_Schematic_YT.pdf`](fc7300/FC7300_Demo_V1.0_Schematic_YT.pdf) | FC7300 Demo Board V1.0 | Demo board schematic with YT8011A / RTL9010AA 1000Base-T1 PHY | [Flagchip (旗芯微)](https://www.flagchip.com.cn/en/) — FC7300 datasheet available on request |
| [`fc7300/FC7300_Demo_Schematic_JL_V2.0.pdf`](fc7300/FC7300_Demo_Schematic_JL_V2.0.pdf) | FC7300 Demo Board V2.0 | Demo board schematic with JL3113A 1000Base-T1 PHY + U3800 TD6810 | [Flagchip (旗芯微)](https://www.flagchip.com.cn/en/) |
| [`fc7300/FC7300_Demo_Board_3D_Top.jpg`](fc7300/FC7300_Demo_Board_3D_Top.jpg) | FC7300 Demo Board | Demo board 3D render (top view) | — |
| [`fc7300/docmap.md`](fc7300/docmap.md) | FC7300 (documentation) | FC7300 documentation map (`Y:\Flagchip\FC7300` + local copies) and an index for typical lookups | — |
| [`can/TJA1043-C140826.pdf`](can/TJA1043-C140826.pdf) | NXP **TJA1043** | CAN FD transceiver (CAN2, U4400 on the demo board) | [NXP TJA1043 datasheet](https://www.nxp.com/docs/en/data-sheet/TJA1043.pdf) · [product page](https://www.nxp.com/products/automotive-and-industrial-interfaces/can-interfaces/can-transceivers/high-speed-can-transceivers/tja1043) · LCSC C140826 |
| [`can/TJA1042-C132227.pdf`](can/TJA1042-C132227.pdf) | NXP **TJA1042** | High-speed CAN transceiver with Standby mode (Rev. 11): ISO 11898-2:2016, SAE J2284, CAN FD fast phase up to 5 Mbit/s, bus wake-up, V_IO 3.3–5 V; reference for the AZKN9125P (compatible with TJA1042T/3; CAN1/CAN4/CAN6 on the demo board) | [NXP TJA1042 datasheet](https://www.nxp.com/docs/en/data-sheet/TJA1042.pdf) · LCSC C132227 |
| [`eth/yt8011-1gbe-t1.pdf`](eth/yt8011-1gbe-t1.pdf) | NXP/Yutai **YT8011A** | 1000Base-T1 automotive PHY (U3100 on the V1.0 demo board) | [NXP YT8011A datasheet](https://www.nxp.com/docs/en/data-sheet/YT8011A.pdf) |
| [`lin/TJA1021.pdf`](lin/TJA1021.pdf) | NXP **TJA1021** | ISO 17987 / LIN 2.x / SAE J2602 transceiver (Rev. 9): up to 20 kBd (LIN 2.2/2.2A), pin-to-pin with TJA1020/MC33662(B), SO8/HVSON8; reference for the TJA1021T/20 on the demo board (LIN1–LIN4) | [NXP TJA1021 datasheet](https://www.nxp.com/docs/en/data-sheet/TJA1021.pdf) |
| [`chrg-pd/ch224a-C42459160.pdf`](chrg-pd/ch224a-C42459160.pdf) | WCH **CH224Q/CH224A/CH224K/CH224D/CH221K** (V2.0) | USB PD protocol receivers: CH224Q/A — PD 3.2 (EPR 140 W) with I2C (address 0x22/0x23); CH221K — PD 3.0 (100 W), SOT23-6, single-resistor / I/O configuration only, **no I2C** (Rset: 47 kΩ = 12 V); replaces the old `ch224.pdf` (**CH221K** is used, hardware configuration) | [WCH](https://wch-ic.com) · LCSC C42459160 |
| [`rtc/PCF8563.pdf`](rtc/PCF8563.pdf) | NXP **PCF8563** | RTC/Calendar, I²C-bus | [NXP PCF8563 datasheet](https://www.nxp.com/docs/en/data-sheet/PCF8563.pdf) |
| [`hat/2-CH-CAN-FD-HAT-Rev2.1-Schematic.pdf`](hat/2-CH-CAN-FD-HAT-Rev2.1-Schematic.pdf) | Waveshare **2-CH CAN FD HAT** Rev2.1 | Isolated 2-channel CAN FD HAT schematic (MCP2518FD + TJA1043/TJA1057) | [Waveshare product page](https://www.waveshare.com/2-ch-can-fd-hat.htm) |
| [`conn/WJ15EDGRC-3.5.pdf`](conn/WJ15EDGRC-3.5.pdf) | Cixi Wanjie (慈溪市万捷电子) **WJ15EDGRC-3.5/3.81** | Plug-in terminal block (PCB connector): 8 A / 300 V (UL), 7 A / 160 V (IEC), 3.5 / 3.81 mm pitch, 2–24 positions, wave soldering, PA66 UL94V-0, −40…+105 °C | — |
| [`conn/DS1023-2X20S21.pdf`](conn/DS1023-2X20S21.pdf) | CONNFLY (晨翔电子) **DS1023-2X20S21** | Female pin connector 2×20 (40 pins), 2.54 mm pitch, straight, plating 2 (Ni + gold flash), profile height 8.5 mm; 500 V AC, 20 mΩ, −40…+105 °C (drawing C-DS1023-XXX1-B) | — |
| [`conn/pld/ds1021-series.pdf`](conn/pld/ds1021-series.pdf) | CONNFLY (晨翔电子) **DS1021 series** | Female pin connectors, 2.54 mm: single-row 1x1–1x40, dual-row 2x1–2x40, triple-row 3x1–3x40; 3 A / 250 V AC, 600 V AC, gold flash, PBT UL94V-0, −40…+105 °C | — |
| [`prot/sm24canb-02htg-l-C41376477.pdf`](prot/sm24canb-02htg-l-C41376477.pdf) | Shenzhen Pielenst (TECHPUBLIC) **SM24CANB-02HTG-L** | ESD protection diode array for CAN lines (2 diodes, SOT23): V_RWM 24 V, bidirectional, 280 W / 6 A peak pulse (8/20 µs), IEC 61000-4-2 ±30 kV, EFT 40 A, lightning 6 A, V_C 55 V, −55…+125 °C | [szpielenst.com](https://www.szpielenst.com) · LCSC C41376477 |
| [`prot/12v-battery-prot-design.pdf`](prot/12v-battery-prot-design.pdf) | TI **TIDA-01167** (TIDUC41A, rev. 2017) | Reference design for 12/24 V automotive input protection: OVP/UVLO, reverse polarity, overcurrent, jump-start, unsuppressed load-dump pulses; based on LM5060-Q1 + TPS7A1650 + LM2903-Q1 (reference for the logger 12 V input) | [TI Design TIDA-01167](https://www.ti.com/tool/TIDA-01167) |
| [`prot/lm5060.pdf`](prot/lm5060.pdf) | TI **LM5060** | High-side protection controller for an external N-MOSFET: 5.5–65 V input, OVP, UVLO with hysteresis, inrush current limiting, charge-pump gate driver, Iq < 15 µA, AEC-Q100 (SNVS628G, rev. 2016) | [TI LM5060](https://www.ti.com/product/LM5060) |
| [`power-switch/sgm2576.pdf`](power-switch/sgm2576.pdf) | SG Micro **SGM2576 / SGM2576B** | Single-channel power distribution switch: V_IN 2.5–5.5 V, integrated N-MOSFET 100 mΩ (typ), programmable current limit 0.1–2.5 A via R_ILIM, soft-start, UVLO, thermal shutdown, no reverse leakage current; SOT-23-5, −40…+85 °C; reference for the 40-pin 5 V/3.3 V overload / reverse-current protection (2× on the shield) | [SG Micro](https://www.sg-micro.com) |
| [`nand/MKDN512GCL-ZC-C52753986.pdf`](nand/MKDN512GCL-ZC-C52753986.pdf) | MK Founder **MKDN512GCL-ZC** | Nano SD NAND 512 Gbit (≈64 GB), TLC, 80/29 MB/s (read/write), up to 208 MHz, SD and SPI modes, built-in HW ECC, wear leveling; LGA-16 9×13 mm, −25…+85 °C | [MK Founder](https://www.mkfounder.com) · LCSC C52753986 |

> Note: the local PDFs duplicate the official datasheets (except board
> schematics and vendor drawings/datasheets for connectors and protection parts,
> which are published by the manufacturers only — ArmSoM, Flagchip, Waveshare,
> CONNFLY, Cixi Wanjie, Shenzhen Pielenst, MK Founder).
> When a component revision changes, update both places: the local file and the link in the table.
> The LCSC distributor code (C…) is added to the file names of new components (e.g. `TJA1043-C140826.pdf` = LCSC C140826).

## FC7300 demo boards

### Main differences: FC7300 Demo V1.0 (YT) → V2.0 (JL)

| Block | V1.0 YT | V2.0 JL | Main difference |
|---|---|---|---|
| 1000Base-T1 Ethernet PHY | U3100: RTL9010AA / YT8011A | U3700: JL3113A | T1 PHY replaced, designator changed |
| T1 PHY power | RTL/YT supply: VDD_REG, LX_OUT, AVDDH/L, DVDDL, SVDDL, VDDIO | New JL rails: AVDD1V8, AVDD3V3, DVDDIO, DVDD0V9; added U3800: TD6810 | JL3113A needs a separate external DC-DC and the low-voltage rails |
| PHY control / strapping | RXD2/MII_SEL, RXD3/MS_SEL, LED/PTP_GPIO/WAKE_O, DIS_N, WAKE, INH | RXD2/M_SEL0, RXD3/M_SEL1, TX_ENABLE/GPIO, WAKE_IN, INH, INT_N, RST_N | PHY configuration logic and service pins changed |
| T1 differential lines | TRP/TRN, TEST_P/TEST_N | MDI_P/MDI_N, TSTCLK_P/TSTCLK_N, SI_P/SI_N, SO_P/SO_N | Set of Ethernet/T1 and test pairs changed |
| 1000Base-T RJ45 path | U3200: RTL8211FS-CG + J3200: HR911130A | Unchanged | RJ45/GbE side preserved |
| Ethernet MDIO/RGMII switching | BL1530TQFN / ETH_SW_SEL between 1000Tx and 1000T1 | BL1530TQFN / ETH_SW_SEL preserved | MDIO selection architecture unchanged |
| Main power / peripherals | MC33FS8530A1ESV, LN10543Q1, CH340C, CAN/LIN transceivers, EEPROM, NOR Flash | Unchanged | Key ICs outside the Ethernet T1 path unchanged |

> ⚠️ **Warning:** the main difference is not the passive components, but the replacement of the 1000Base-T1 PHY with the JL3113A, the addition of U3800 TD6810, and the reworked PHY power/control.

### FC7300 demo board 3D model (top view)

![FC7300 Demo Board — 3D, top view](FC7300_Demo_Board_3D_Top.jpg)

- File: `FC7300_Demo_Board_3D_Top.jpg`
- View: top (Top), 3D render of the FC7300 demo board.
- Main blocks visible on the render: FC7300 controller (U2000), Ethernet PHY (U3100/U3200, U3700), CAN transceivers (U4300–U4550), connectors J1/J2 and the power supply block (U7100–U7300).

### Main components, V1.0 (ICs and modules only)

#### 1. Processor
- FC7300, BGA320 — positions: U2000A / U2000C

#### 2. Ethernet
- 1000Base-T1 PHY: RTL9010AA / YT8011A — position: U3100
- 1000Base-T PHY: RTL8211FS-CG — position: U3200
- RJ45 module with integrated magnetics: HR911130A — position: J3200

#### 3. Power management / SBC controller
- MC33FS8530A1ESV — position: U1500

#### 4. DC-DC converters
- LN10543Q1 — positions: U7100, U7200, U7300; quantity: 3

#### 5. USB-UART bridge
- CH340C — position: U1400

#### 6. CAN transceivers
- TJA1043T — position: U4400; function: CAN2
- AZKN9125P — positions: U4300, U4350, U4380; quantity: 3; function: CAN1 / CAN4 / CAN6
- AZKN9145P / TJA1051T/3 — positions: U4500, U4550; quantity: 2; function: CAN3 / CAN5

#### 7. LIN transceivers
- TJA1021T/20 — positions: U4100, U4150, U4200, U4250; quantity: 4; function: LIN1–LIN4

#### 8. Memory

### Selected CAN transceivers — comparison

#### Comparison table

| Criterion | TJA1043T | AZKN9125P | AZKN9145P / TJA1051T/3 |
|---|---|---|---|
| Schematic positions | U4400 | U4300, U4350, U4380 | U4500, U4550 |
| Quantity | 1 | 3 | 2 |
| Function | CAN2 | CAN1 / CAN4 / CAN6 | CAN3 / CAN5 |
| Equivalent / compatibility | NXP TJA1043T | Compatible with TJA1042T/3 | Compatible with TJA1051T/3 |
| IC class | Feature-rich CAN transceiver | Basic high-speed CAN transceiver | High-speed CAN transceiver with Silent mode |
| Main signal pins | TXD, RXD, CANH, CANL | TXD, RXD, CANH, CANL | TXD, RXD, CANH, CANL |
| Additional control pins | EN, STB_N, WAKE, INH, ERR_N, VBAT, SPLIT | STB | Silent |
| CAN FD support | Explicitly marked in the schematic: HSCAN / CANFD / sleep | Not explicitly marked in the schematic | Not explicitly marked in the schematic |
| Sleep/wake-up control | Separate WAKE, EN, STB_N, INH | STB pin | No separate WAKE / STB_N / INH in this pinout |
| Diagnostics | ERR_N present | No separate diagnostic pin in the pinout | No separate diagnostic pin in the pinout |
| Termination / split | SPLIT present | No SPLIT | No SPLIT |
| Role on the board | Most feature-rich CAN channel, tied to the common ETH_CAN_LIN_INH / wake logic | Plain CAN channels for the main traffic | CAN channels emphasizing Silent mode |
| Key difference | Full set of service functions: wake, inhibit, error, split, CAN FD | Minimal functionality: main CAN + STB | Differs from AZKN9125P — a Silent pin instead of STB |

#### Summary

- **TJA1043T (U4400, CAN2)** — the most feature-rich transceiver in this group: supports **CAN FD** and has **WAKE / EN / STB_N / INH / ERR_N / SPLIT**.
- **AZKN9125P (U4300 / U4350 / U4380, CAN1 / CAN4 / CAN6)** — simpler CAN transceivers, compatible with **TJA1042T/3**, with the main control via **STB**.
- **AZKN9145P / TJA1051T/3 (U4500 / U4550, CAN3 / CAN5)** — transceivers compatible with **TJA1051T/3**; the key difference is the **Silent** pin instead of the extended wake/inhibit/diagnostic functions.
- FM24C256EA1SO — EEPROM; position: U4600
- GD25Q32 — NOR Flash; position: U4700; variants: GD25Q32CSIGR / GD25Q32ESIGR

### Ethernet PHY comparison: V1.0 (YT) vs V2.0 (JL)

| Parameter | V1.0 YT | V2.0 JL | Main difference |
|---|---|---|---|
| 1000Base-T1 PHY | RTL9010AA / YT8011A | JL3113 | T1 PHY replaced with a Jinglue Semiconductor part |
| 1000Base-T PHY | RTL8211FS-CG | RTL8211FS-CG | Unchanged |
| RJ45 module | HR911130A | HR911130A | Unchanged |
| Interface to MCU | RGMII + MDIO | RGMII + MDIO | Interface type preserved |
| T1 PHY control | MII_SEL, MS_SEL, LED/PTP_GPIO/WAKE_O, DIS_N, WAKE, INH | M_SEL0, M_SEL1, TX_ENABLE/GPIO, WAKE_IN, INH, INT_N, RST_N | Strapping and service pins changed |
| T1 PHY power | Rails for RTL/YT: AVDDH/L, DVDDL, SVDDL, VDDIO | Rails for JL3113: AVDD1V8, AVDD3V3, DVDDIO, DVDD0V9 | T1 PHY supply reworked |
| T1 test / differential lines | TRP/TRN, TEST_P/TEST_N | MDI_P/MDI_N, TSTCLK_P/TSTCLK_N, SI_P/SI_N, SO_P/SO_N | Set of pairs and test signals changed |
| MDIO switching 1000Tx / 1000T1 | ETH_SW_SEL | ETH_SW_SEL | Selection architecture preserved |

Article reference: https://en.eeworld.com.cn/news/qcdz/eic670259.html

### PHY comparison table from the article

| Part number / family | Manufacturer | Standard / speed | MAC–PHY interface | PHY features | Automotive features / requirements | Note |
|---|---|---|---|---|---|---|
| **YT8010A** | Yutai Micro | **100BASE-T1**, IEEE 802.3bw, 100 Mbit/s | Not detailed in the article | DSP, adaptive equalizer, echo cancellation, single twisted-pair transmission | AEC-Q100 Grade 1 | 100 Mbit/s automotive Ethernet PHY, in production |
| **YT8011A / YT8011A series** | Yutai Micro | **100BASE-T1 + 1000BASE-T1**, IEEE 802.3bw / 802.3bp, 100 Mbit/s / 1 Gbit/s | **RGMII** or **SGMII** | AFE, polarity detection and correction, adaptive equalization, echo cancellation, synchronization recovery, error correction, crosstalk suppression | EEE, IEEE 1588, IEEE 802.1AS, SLEEP / WAKE, improved ESD and EMC robustness | Gigabit automotive Ethernet PHY, in production |
| **JL3xx1 / Cheetah series** | Jinglue Semiconductor | **100BASE-T1 + 1000BASE-T1**, IEEE 802.3bw / 802.3bp, 100 Mbit/s / 1 Gbit/s | Not specified in the article | Single-wire Gigabit Ethernet, long-reach over twisted pair | AEC-Q100, −40…+105 °C, low power consumption, EMC / EMI / ESD | **JL3113** is used in the V2.0 demo board |
