# Connecting microSD to the FC7300 shield

Analysis of adding a **microSD** slot to the shield (Stage 1) and the proposed connection.

> **Target chip:** Flagchip **FC7300F8MDT2A320T1B** (BGA320) — the variant supported by the SDK (V2.6.0) and documented in `FC7300F8MMDT Pinout_V1.3.xlsx`.

## Conclusion (TL;DR)

| Variant | Feasibility | Speed | Notes |
| :--- | :---: | :---: | :--- |
| **A. microSD in SPI mode on the shield (FCSPI5)** | ✅ Recommended | up to ~2.3 MB/s | 4 signals + 3V3 + GND; all pins free |
| B. Built-in SBC (Sige7) microSD slot | ✅ Already present | SDIO, >100 MB/s | Host side (Armbian/Ubuntu), no modifications |
| C. Soldered Nano SD NAND (MKDN512GCL-ZC) on the shield | ✅ Alternative to A | up to ~2.3 MB/s (SPI) | Non-removable version of the same interface |
| D. Native SDMMC / SDIO / eMMC on FC7300 | ❌ Not available | — | No such controller in the chip (see below) |

**FC7300 has no SD card controller (no SDMMC/SDIO/eMMC).** The only native way to connect an SD card is the **SPI mode of the card** through one of the eight **FCSPI** controllers (1 bit, mode 0, ≤ 25 MHz per the SD specification).

Reference for operating a card in SPI mode: ST application note **AN5595**, «SPC58xEx/SPC58xGx multimedia card via SPI interface» (`hardware/pdf/microsd/an5595-spc58xexspc58xgx-multimedia-card-via-spi-interface-stmicroelectronics.pdf`).

## 1. Why there is no native SD interface

Verified against the official FC7300 documentation set:

| Source | What was checked | Result |
| :--- | :--- | :--- |
| `FC7300 Data Sheet_A4.pdf` | Peripherals, timings, electrical parameters | No SDMMC/SDIO/eMMC; «SD» mentions are ESD only. SPI interfaces: 8× FCSPI + OSPI |
| `FC7300 Reference Manual_V2.2.pdf`, ch. 60 | «MSC» | **MSC = Micro Second Channel** — link to external power switches (FCL/SO/EN[3:0]/SDI[3:0]), not a storage controller |
| `FC7300F8MDT Pinout_V1.3.xlsx` | All 320 balls, MUX tables | MSC0/MSC1 pins are power control; no SD card signals |
| SDK V2.6.0 (`Example/FC7300`) | Drivers, examples | No SDMMC/SDIO drivers; FCSPI driver present (Master DMA/IRQ/Polling, Slave IRQ) |
| Demo boards V1.0/V2.0 schematics | External memory | Only NOR Flash GD25Q32 (SPI) + EEPROM; no microSD slot |

Additional constraints:

- **OSPI** (8-bit SPI for external flash) shares pins with Ethernet: AN0001 requires using either OSPI or ENET. ENET (RGMII) is used on the shield → OSPI is unavailable.
- Internal Program Flash of FC7300 — up to 8 MB; external memory of the shield — NOR GD25Q32 on **FCSPI2**.

## 2. What FCSPI provides (Reference Manual, ch. 55)

- Master/slave; up to 4 PCS; configurable CPOL/CPHA (mode 0 required: CPOL=0, CPHA=0).
- 1-bit full/half-duplex (SD SPI uses 1-bit); 2/4-bit modes are half-duplex.
- TX/RX FIFOs of 8 words each; DMA support (matters for log writes).
- All FCSPI work in Stop mode; **FCSPI0 additionally works in Standby** (with functional clock).

Guaranteed master-mode SCK frequencies, IO supply 3.0–3.6 V (Data Sheet, Table 32):

| Pad type | Max SCK (master) | Theoretical peak throughput (1 bit) |
| :--- | :---: | :---: |
| Normal pad | 15 MHz | 1.875 MB/s |
| HS pad | 18.75 MHz | 2.34 MB/s |
| UHS pad | 25 MHz | 3.1 MB/s |

FC7300 IO domains **VDD_HV_A / VDD_HV_B = 3.0–5.5 V** (on the shield — 3.3 V) are level-compatible with a 3.3 V microSD card.

## 3. Pin selection (free on the current shield pinout)

Occupied on the shield (see [`fc7300-hat-pinout.md`](fc7300-fbd-pinout.md)): RGMII + SMI, 8× FLEXCAN, UART1, I2C1, **FCSPI2 (NOR Flash)**, SWD/JTAG, RESET_b, ISP_EN_B.

Free FCSPI instances and their suitability:

| Instance | Free pin sets | Note |
| :--- | :--- | :--- |
| **FCSPI5 (ALT2, HS pad)** | **PCS0=C16/PTH16, SCK=E15/PTH17, SIN=E14/PTI15, SOUT=B16/PTI16** | ✅ Recommended: all 4 pins free, all HS pads → 18.75 MHz, compact cluster |
| **FCSPI0 (ALT4, HS pad)** | **PCS0=B1/PTG21, SCK=F5/PTG23, SIN=C2/PTG22, SOUT=A2/PTF23** | Alternative; all HS pads. Only FCSPI working in Standby (RM §55.4) |
| FCSPI6 (ALT4 / DEFAULT) | PCS0=F2/PTI1 (or U3/PTI4), SCK=H1/PTF4 (or V1/PTH5), SIN=H2/PTF3 (or P6/PTH4), SOUT=J3/PTF5 (or R5/PTI3) | Fallback: Normal pad → 15 MHz |
| FCSPI4 (ALT2) | PCS0=B13/PTG18, SCK=F13/PTG19, SIN=E12/PTG20, SOUT=C12/PTH18 | Free but scattered across columns B/C/E/F |
| FCSPI1 | PCS0/SCK/SIN/SOUT free, but **PCS3 occupied** (PTD16/PTB17 — FLEXCAN2/4) | Works if only PCS0 is needed |
| FCSPI2 | — | Occupied by NOR Flash GD25Q32 |
| FCSPI3 | PCS1 has a single ball W9/PTC0 — used by RGMII (ENET_RXD1) | ❌ Not applicable |

### Recommended routing — FCSPI5 (ALT2, HS pad)

| Card signal | FCSPI5 function | Ball BGA320 | Pad | MUX |
| :--- | :--- | :---: | :--- | :--- |
| CS — contact 2 (DAT3) | FCSPI5_PCS0 | **C16** | PTH16 | ALT2 |
| SCK — contact 5 (CLK) | FCSPI5_SCK | **E15** | PTH17 | ALT2 |
| MOSI/DI — contact 3 (CMD) | FCSPI5 SOUT | **B16** | PTI16 | ALT2 |
| MISO/DO — contact 7 (DAT0) | FCSPI_SIN | **E14** | PTI15 | ALT2 |
| VDD — contact 4 | 3.3 V rail | — | — | — |
| VSS — contact 6 | GND | — | — |
| Card detection | Mechanical slot switch to GPIO PTE24 (ball A6) | A6 | — | GPIO |

## 4. Slot contact connection (variant A)

microSD contacts in SPI mode (contact map per the MoarConn guide, linked in Sources):

| Contact No. | Signal Name | Native SD Mode | SPI Mode | Connection (FCSPI5) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | DAT2 | Data line 2 | Not used for standard SPI data transfer | NC |
| 2 | DAT3 / CS | Data line 3 | Chip Select (CS) | FCSPI5_PCS0 — C16 (PTH16) |
| 3 | CMD | Command line | MOSI / DI | FCSPI5 SOUT — B16 (PTI16) |
| 4 | VDD | Power supply | Power supply | 3V3 |
| 5 | CLK | Clock | SCK | FCSPI5_SCK — E15 (PTH17) |
| 6 | VSS | Ground | Ground | GND |
| 7 | DAT0 | Data line 0 | MISO / DO | FCSPI_SIN — E14 (PTI15) |
| 8 | DAT1 | Data line 1 | Not used for standard SPI data transfer | NC |

## 5. Expected performance

| Configuration | SCK clock | Peak (theory) | Realistic sustained |
| :--- | :---: | :---: | :---: |
| FCSPI5, HS pad (ALT2) | 18.75 MHz | 2.34 MB/s | ~2.0–2.3 MB/s |
| FCSPI6 / Normal pad | 15 MHz | 1.875 MB/s | ~1.6–1.8 MB/s |

Logger load estimate: 8× CAN FD × 8 Mbit/s = 8 MB/s peak (real automotive bus utilization is an order of magnitude lower). ~2 MB/s covers OTA images and local buffered logging on the FC7300 side.

**Primary logger storage is eMMC/NVMe of the SBC (Sige7), not the shield SD.**

## 6. Software part

1. **FCSPI driver** — SDK: `Template/Driver/Source/module_driver_fcspi.c` + HwA (`HwA_fcspi.h`); examples under `Example/FC7300/FCSPI/FCSPI_Master_DMA|Interrupt|Polling`.
2. **Card init in SPI mode** (per AN5595): after power-on reset the card stays in native MMC mode; it enters SPI mode when CS is low while it receives CMD0, answering with an R1 response. The only way back to native mode is a power cycle. Sequence: ≥ 74 idle clocks → CMD0 (byte 0x40) → CMD8 (arg 0x1AA0) → ACMD41 until ready → CMD58 (OCR) → read CSD/CID. RT-Thread stack from the SDK provides this off-the-shelf: `components/drivers/spi/spi_dev.c` (SPI bus) + `spi_msd.c` (block device `/dev/msd0`).
3. FCSPI5 configuration: master, WIDTH=1 (1-bit), SCK_PHA=0/SCK_POL=0 (mode 0), prescaler so that SCK ≤ 18.75 MHz, PCS0 active low.
4. **Standby:** FCSPI5 does not work in Standby (only FCSPI0); card access is available in RUN mode.

## 7. Alternative C: soldered Nano SD NAND (MKDN51ZC-ZC)

If removable cards are not needed, a fixed **MKDN512GC-LZC** can be soldered instead of a slot (Nano SD NAND, 512 Gbit ≈ 64 GB, TLC, LGA-16 9×13 mm; datasheet — `hardware/pdf/nand/MKDN51ZC-2-C5398.pdf`). It uses the same FCSPI5 SPI interface. Full analysis: [`sdcard-nand.md`](sdcard-nand.md).

## 8. Built-in SBC microSD slot (variant B — already present)

ArmSoM Sige7 has its own microSD slot with the full RK3588 SDMMC interface (see `../bom.md`, SBC section). That is sufficient for the host OS and user data without modifications; the shield slot (variant A) exists only for storage owned by **FC7300 itself** (OTA / local buffer / autonomous log).

## 9. Final recommendations

1. Add an SMT microSD slot on the shield, connected to **FCSPI5 (ALT2, HS pad)**: contact 2→C16 (PTH16), 3→B16 (PTI16), 5→E15 (PTH17), 7→E14 (PTI15), plus 3V3/GND. All pins free, no conflict with the current pinout.
2. Keep FCSPI0 (HS pads: B1/F5/C2/A2) reserved for the Stage-2 transport (FC7300 ↔ SBC) — the only instance working in Standby.
3. Operating mode: **SPI 1-bit, mode 0, ≤ 18.75 MHz** (~2.3 MB/s). Main log writes go through the SBC eMMC/NVMe.
4. Consider **MKDN512GCL-ZC** (same FCSPI) as fixed 64 GB storage instead of a slot.
5. Out of scope for FC7300: native SDMMC/SDIO/eMMC (no controller), UHS modes (require a 1.8 V host — absent).

## Sources

- ST AN5595 «SPC58xEx/SPC58xGx multimedia card via SPI interface» — `hardware/pdf/microsd/an559-spc58xexspc58xgx-multimedia-card-via-spi-interface-stmicroelectronics.pdf`.
- `FC7300 Data Sheet_A4.pdf` — ch. 3 (IO supply), ch. 8.1 (FCSPI timing, Tables 32/33).
- `FC730 Reference Manual_V2.2.pdf` — ch. 55 (FCSPI), ch. 60 (MSC — Micro Second Channel).
- `FC730 AN0001 Hardware Design Guideline_V0.7.pdf` — §5.2/5.3 (PD0/PD1 power domains), OSPI/ENET exclusivity.
- `FC73F8MDT Pinout_V1.X.xlsx` — MUX tables (FCSPI0–7, MSC0/1, ball coordinates).
- SDK V2.6.0 — FCSPI driver/examples, RT-Thread `spi_msd.c`.
- FC730 demo board schematics V1.0/V2.0 — no external microSD.
- MKDN512GC-LZC datasheet — `hardware/pdf/nand/MKDN51ZC-2-C5398.pdf` (SD + SPI modes).
- microSD SPI-mode contact map: [MoarConn guide](https://www.moarconn.com/blog/Micro-SD-Card-Connectors-A-Complete-Guide-to-Pins-SPI-Wiring-and-PCB-Design_b37822).
