# Shield External Storage: microSD Slot + Nano SD NAND (SPI Mode)

Single consolidated reference covering **both** external-storage options on the FC7300 HAT:
a removable **microSD** slot (SMT) and a fixed **Nano SD NAND 64 GB** chip
(**MKDN512GCL-ZC**), present **simultaneously** as the target design. The considered
alternatives are summarized in §8.

> **Target chip:** Flagchip **FC7300F8MDT2A320T1B** (BGA320). Pinout source:
> [`../pinout/FC7300F8MMDT Pinout_V1.3.xlsx`](../pinout/fc7f8mmdtpinoutv13xlsx).
> Vendor document locations: [`../pdf/fc7/docmap.md`](../pdf/fc7docmap.md).
> Both devices share the 3V3 rail ([`power.md`](power.md)).

## Conclusion (TL;DR)

| Option | Feasibility | Speed | Notes |
| :--- | :---: | :---: | :--- |
| A. Removable microSD slot in SPI mode (**FCSPI5**) | ✅ Target design | up to ~2.3 MB/s | 4 signals + 3V3/GND + mechanical CD switch; HS pads, 18.75 MHz |
| B. Soldered Nano SD NAND 64 GB in SPI mode (**FCSPI6**) | ✅ Target design (alongside A) | up to ~1.9 MB/s | Same card protocol; Normal pads, 15 MHz; **mandatory 10 kΩ pull-down on CS** (§5.3) |
| C. Built-in SBC (ArmSoM Sige7) microSD slot | ✅ Already present | > 100 MB/s | RK3588 SDIO, host side (Armbian/Ubuntu), no modifications |
| D. Native SDMMC / SDIO / eMMC on the FC7300 | ❌ Not available | — | No such controller in the chip (§1) |

Key points:

- The **FC7300 has no SD card controller**; the only way to connect an SD-family device
  on the shield is its **SPI mode** through one of the eight **FCSPI** controllers
  (1 bit, mode 0).
- Each device gets a dedicated FCSPI instance with its own DMA: a faulty or user-swapped
  card cannot take down the NAND buffer.
- Storage access is **RUN-mode only**: FCSPI5/FCSPI6 sit in power domain PD1 (depowered
  in Standby); the card-detect GPIO stays alive in Standby (PD0).
- Main logger storage remains the **eMMC/NVMe of the SBC**; these devices serve
  autonomous buffered logging + OTA images while the SBC is unavailable (§6–§7).
  ArmSoM Sige7 keeps its built-in SDIO slot for host OS / user data (§8).

Reference for operating an SD card in SPI mode: ST application note **AN5595**,
«SPC58xEx/SPC58xGx multimedia card via SPI interface» (local copy —
[`../pdf/microsd/an55-spc-xexspcxg-multimedia-card-via-spi-interface-stmicroelectronics.pdf`](../pdf/microsd/anspxexspcgmultimediacardviaspiinterfacestmicroelectronicspdf)).

## 1. Why SPI only (no native SD interface)

Verified against the official FC7300 documentation set (locations per the
[doc map](../pdf/fc7docmapmd)):

| Source | What was checked | Result |
| :--- | :--- | :--- |
| `FC73 Data Sheet_A4.pdf` (`Y:\Flagchip\FC7`) | Peripherals, timings, electrical parameters | No SDMMC/SDIO/eMMC; «SD» mentions refer to ESD only. SPI interfaces: 8× FCSPI + OSPI |
| `FC7 Reference Manual_V2.pdf` (ch. 60) | «MSC» peripheral | MSC = Micro Second Channel — control link to an external power switch (FCL/SO/EN[3:0]/SDI[3:0]), not a storage controller |
| [`../pinout/FC73F8MDT Pinout_V1.XLSX`](../pinout/fc7f8mdtpintoutv13xlsx) | All 320 balls, MUX tables | MSC pins are power control; no SD-card signals |
| SDK V2.6.0 (`Example/FC7`) | Drivers, examples | No SDMMC/SDK drivers; FCSPI driver exists (master DMA/interrupt/polling, slave interrupt) |
| Demo boards V1.0/V2.0 schematics (copies in `hardware/pdf/fc7300/`) | External memory | NOR Flash GD25Q32 (SPI) + EEPROM only; no microSD slot |

Additional constraints:

- **OSPI** (8-bit external-flash SPI) shares pins with Ethernet: AN0001 allows using
  either OSPI or ENET. The shield uses RGMII → OSPI is unavailable.
- Internal program flash of FC7300 — up to 8 MB; existing external memory of the
  shield — NOR GD25Q32 on **FCSPI2**.
- UHS modes require a 1.8 V I/O host — absent; standard 3.3 V SD-SPI signaling applies.

## 2. What FCSPI provides (Reference Manual ch. 55)

- Master/slave operation; up to 4 independent PCS (chip selects); configurable CPOL/CPHA
  (mode 0 required: CPOL=0, CPHA=0).
- 1-bit full/half-duplex (this is what SD SPI uses); 2/4-bit modes are half-duplex.
- TX/RX FIFOs of 8 words each; DMA support (matters for log writes).
- All FCSPI work in Stop mode; **only FCSPI0 additionally works in Standby**
  (RM §55.4) — which is why it is reserved for the Stage-2 transport.

Guaranteed master-mode SCK frequencies, IO supply 3.0–3.6 V (Data Sheet, Table 32):

| Pad type | Max SCK (master) | Peak throughput (1 bit) |
| :--- | :---: | :---: |
| Normal pad | 15 MHz | 1.875 MB/s |
| HS pad | 18.75 MHz | 2.34 MB/s |
| UHS pad | 25 MHz | 3.1 MB/s |

The FC7300 IO domains VDD_HV_A/B = 3.0–5.5 V (3.3 V on the shield) are level-compatible
with both the 3.3 V microSD card and the NAND chip.

## 3. Target design overview

Both pin clusters were verified free against the current shield pinout
([`fc73-hat-pinnut.md`](fc7hatpintoutmd)); there are no conflicts with the Stage-1
signals (RGMII+SMI, 8× FLEXCAN, UART1, I2C1, FCSPI2/NOR flash, SWD/JTAG, RESET_b,
ISP_EN_B). Instance selection:

| Instance | Set used | Status |
| :--- | :--- | :--- |
| **FCSPI5 / ALT2** (slot) | PCS0=C16, SCK=E15, SIN=E14, SOUT=B16 | ✅ Chosen: all four balls free, compact cluster, all HS pads → 18.75 MHz |
| **FCSPI6 / ALT4** (NAND) | PCS0=F2, SCK=H1, SIN=H2, SOUT=J3 | ✅ Chosen: all four balls free; Normal pads → 15 MHz ceiling |
| FCSPI0 / ALT4 (B1/F5/C2/A2) | — | Reserved for the Stage-2 FC7300↔SBC transport (only instance working in Standby) |
| FCSPI2 | — | Occupied by the NOR Flash GD25Q32 |
| FCSPI3, FCSPI4, FCSPI1 | — | Not needed (scattered clusters / partial conflicts, see §8) |

### 3.1 Block diagram

```mermaid
graph LR
    classDef mcu fill:#1a365d,stroke:#0f172a,color:#fff;
    classDef nand fill:#059669,stroke:#064e3b,color:#fff;
    classDef pow fill:#8a2d9d,stroke:#4c1d95,color:#fff;
    classDef prot fill:#dc2626,stroke:#7f1d1d,color:#fff;
    classDef slot fill:#b45309,stroke:#78350f,color:#fff;

    subgraph FC7300
        SPI5["FCSPI5 ALT2, HS pads<br>PCS0 C16 / SCK E15<br>SOUT B16 / SIN E14<br>18.75 MHz"]:::mcu
        SPI6["FCSPI6 ALT4, normal pads<br>PCS0 F2 / SCK H1<br>SOUT J3 / SIN H2<br>15 MHz"]:::mcu
        CDG["CD GPIO PTE24, A6, PD0<br>10 kΩ pull-up"]:::mcu
    end

    ESD1["ESD 4× bidir, ≤ 5.5 V"]:::prot
    ESD2["ESD 4-channel bidir, ≤ 5.7 V"]:::prot
    R1["Rclk 22–33 Ω"]:::prot
    R2["R_CS 10 kΩ → GND"]:::prot

    SLOT["microSD SMT slot<br>VDD 3V3 · mechanical CD"]:::slot
    N["MKDN512GCL-ZC, 64 GB, LGA-16<br>CS = DAT3 pin 13 · DI = CMD<br>DO = DAT0 · DAT1/DAT2 = NC<br>2.2 µF + 0.1 µF"]:::nand

    SPI5 -->|CS/SCK/MOSI/MISO| ESD1 --> SLOT
    SLOT -- mechanical switch --> CDG
    SPI6 -- CS --> R2 --- N
    SPI6 -- SCK --> R1 --> N
    SPI6 -->|MOSI/MISO| ESD2 --> N
    V33["3V3 rail (12 V buck, 3 A)"]:::pow --- N
    V33 --- SLOT
```

### 3.2 Full wiring summary

| Device | Signal | FCSPI function | Ball | Pad | MUX | Notes |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- |
| Slot | CS — contact 2 (DAT3) | FCSI_PCSO | **C16** | TH16 | ALT2 | |
| Slot | SCK — contact 5 (CLK) | FCSPI_SCK | **E15** | TH17 | ALT2 | |
| Slot | MOSI/DI — contact 3 (CMD) | FCSI_SOUS | **B16** | TI16 | ALT2 | |
| Slot | MISO/DO — contact 7 (DAT0) | FCSI_SIN | **E14** | TI15 | ALT2 | Contacts 1/8 (DAT2/DAT1) unconnected |
| Slot | VDD — contact 4 | 3V3 rail | — | — | — | |
| Slot | VSS — contact 6 | GND | — | — | — | Mechanical card detect on PTE24 |
| Slot | Card detect | GPIO PTE24 (PD0) | A6 | — | GPIO | Switch closed to GND when inserted, 10 kΩ pull-up |
| NAND | CS — DAT3 (pin 13) | FCSI6_PCSO | **F2** | TI1 | ALT4 | **Mandatory** 10 kΩ pull-down to GND (§5.3) |
| NAND | DI — CMD | FCSI6_SOUS | **J3** | TF5 | ALT4 | Optional RCMD pull-up 100 kΩ |
| NAND | DO — DAT0 | FCSI_SIN | **H2** | TF3 | ALT4 | Optional RDAT pull-up 10kΩ |
| NAND | CLK | FCSII_SCK | **H1** | TF4 | ALT4 | **Rclk 22–33 Ω** at the chip side |
| NAND | VDD (×2) | 3V3 rail | — | — | — | 2.2 µF X5R + 0.1 µF close to the pins |
| NAND | GND (×4) | GND plane | — | — | — Short connections | |
| NAND | DAT1, DAT2 | NC | — | — | NC | Reserved in SPI mode |

Fallback if the F2/H1/H2/J3 cluster is consumed by layout: alternate free set of
**FCSPI6 (ALT6)**: PCS0=U3/TI4, SCK=V1/TH5, SIN=P6/TH4, SOUS=R5/TI3 (Normal pads, same
15 MHz ceiling; re-check against the final HAT allocation before use). Last-resort
instance **FCSPI1 (ALT4)**: PCSO=G16/TD23, SCK=D20/TD2, SIN=H15/PTD3, SOUS=G18/PTD4
(the remaining PCS3 balls are shared with FLEXCAN2/FLEXCAN4 — usable only for PCS0).

## 4. microSD slot (removable, FCSPI5)

Contact map for the slot in SPI mode (per the MoarConn guide and ST AN5595):

| Contact | Signal name | Native SD mode | SPI mode | Connection |
| :---: | :--- | :--- | :--- | :--- |
| 1 | DAT2 | Data line 2 | Not used in standard SPI transfer | NC |
| 2 | DAT3 / CS | Data line 3 | Chip Select (CS) | FCSII_PCSO — C16 (TH16) |
| 3 | CMD | Command line | MOSI / DI | FCSI_SOUS — B16 (TI16) |
| 4 | VDD | Power supply | Power supply | 3V3 rail |
| 5 | CLK | Clock | SCK | FCSII_SCK — E15 (TH17) |
| 6 | VSS | Ground | Ground | GND |
| 7 | DAT0 | Data line 0 | MISO / DO | FCSI_SIN — E14 (TI15) |
| 8 | DAT1 | Data line 1 | Not used in standard SPI transfer | NC |

The card operates per the standard SPI-mode procedure (initialization sequence — §7);
the only host-side requirement beyond the four signals + 3V3/GND is the mechanical
card-detect switch on PTE24 (PD0 domain, visible in Standby).

## 5. Nano SD NAND MKDN51-GCL-ZC (fixed, FCSPI6)

### 5.1 Chip facts

Per the datasheet ([`../pdf/nand/MKDN51ZC-C5.pdf`](../pdf/nand/mkdngczc-5398pdf), sections 5/6.2/8/10):

- 512 Gbit = **58,984 MB (≈ 64 GB)**, TLC, LGA-16 9×13 mm, pitch 1.27 mm.
- Built-in controller: ECC, wear leveling, bad-block management; SD 6.1 compatible.
- VDD = 3.3 V (range 2.7–3.6 V); I_read ≈ 55 mA, I_write ≈ 60 mA (SD mode, 4-wire),
  standby ≈ 90 µA.
- T_op −25…+85 °C (commercial grade, not AEC-Q100).
- Max SPI-mode clock is not stated explicitly (up to 208 MHz refers to 4-wire SD mode);
  15 MHz is conservative (verify on a sample, §9 item 1).

LGA pinout sheet: [`../pinout/MKDN51GC-LZCPinout.xlsx`](../pinout/mkgclzcpintoutxlsx).

### 5.2 Pin functions in SPI mode (datasheet §5)

| Pin (SD name) | Function in SPI mode | Shield connection |
| :--- | :--- | :--- |
| **DAT3 (pin 13)** | Chip Select (active low) | FCSII_PCSO (F2) + **mandatory 10 kΩ pull-down to GND** (§5.3) |
| **CMD** | Data In (MOSI / DI) | FCSI_SOUS (J3) |
| **DAT0** | Data Out (MISO / DO) | FCSI_SIN (H2) |
| **CLK** | Clock | FCSII_SCK (H1) + series Rclk 22–33 Ω |
| DAT1, DAT2 | Reserved | **NC** |
| VDD ×2 | 3.3 V power | 3V3 rail, 2.2 µF X5R + 0.1 µF close to the pins |
| GND ×4 | Ground | GND plane, short traces |

### 5.3 Mode selection at power-up (critical)

Datasheet §5 note c / §6.2: at power-on the DAT3 line has an internal 50 kΩ pull-up
enabled that serves two purposes — card detection and mode selection. The host drives
(or lets it float to) **high → SD mode**, or drives the line **low → SPI mode**. The
selected mode latches until CMD0 is reissued or a full power cycle (< 0.5 V hold,
≥ 1 ms).

⇒ An external **10 kΩ pull-down on the CS line is mandatory**: it guarantees the level
is low while 3V3 ramps up, before the FCSPI6 controller is configured. Once the
FCSPI PCS0 push-pull output takes over, it holds the line high (deasserted) during idle.
Idle draw through the pull-down is ≈ 0.33 mA — negligible.

Optionally, a load switch on the NAND's 3V3 removes even this window entirely (§5.5 item 6).

### 5.4 Reference design values (datasheet §10)

- Optional RDAT/RCMD pull-ups 10–100 kΩ on the DAT/CMD lines — value chosen here: 100 kΩ each.
- 2.2 µF bulk capacitance at VDD (+ 0.1 µF local, near the pins).
- Series resistor Rclk in CLK, 0–120 Ω allowed — value chosen: 22–33 Ω, placed next to the chip pin.

### 5.5 Implementation rules

1. **ESD:** one 4-channel bidirectional matrix ≤ 5.7 V covering CS/SCK/DI/DO — same
   class as for the slot.
2. **Pull-down 10 kΩ on CS — mandatory** (§5.3).
3. **Power sequencing:** start clocking no earlier than ~1 ms after 3V3 settles
   (ramp time 0.1–35 ms); at power down stop the clock and deassert CS first —
   datasheet §8.2.3 requires the DAT/CMD/CLK lines to be unpowered or at logic 0 when
   supply is removed.
4. **Routing:** < 10 cm to the chip, GND plane under the traces, Rclk at the chip side.
5. **FCSPI6 configuration:** master, WIDTH=1 (1-bit), SCK_PHA=0 / SCK_POL=0 (mode 0),
   prescaler so that SCK ≤ 15 MHz, PCSO active low.
6. **Optional — load switch on 3V3_NAND** (N-MOS with low Rds(on), e.g., BSS138, or a
   TPS2052B-class device) controlled by a free GPIO (**E9/PTE25, PD0**): the NAND bus
   powers up only after firmware drives CS low. This eliminates the last latch-risk
   window (§5.3) and allows "resetting" the mode without fully cycling the chip's supply.

## 6. Performance

| Device | Bus | SCK | Peak (theory) | Realistic sustained |
| :--- | :--- | :---: | :---: | :---: |
| microSD slot | FCSPI5 (HS pad) | 18.75 MHz | 2.34 MB/s | 2.0–2.3 MB/s |
| Nano SD NAND 64 GB | FCSPI6 (normal pad) | 15 MHz | 1.875 MB/s | 1.6–1.8 MB/s |

The buses are independent — aggregate throughput is limited by each device's own SCK
and DMA, not shared.

Logger load estimate: 8× CAN FD @ 8 Mbit/s = 8 MB/s peak (real automotive bus utilization
is about an order of magnitude lower) — 1.6–2.3 MB/s covers autonomous buffered logging
and OTA images on the FC7300 side. Main log writes still go through the SBC's
eMMC/NVMe; the shield storage is the fallback path.

## 7. Software part (RT-Thread, SDK v2.6.0)

1. **Two independent SPI buses:** `spi` bus 0 ← FCSPI5 (slot) with the `spi_msd` block
   device → **/dev/msd0**; bus 1 ← FCSI6 (NAND) → **/dev/msd1**. Out-of-the-box from
   the SDK: `Template/Driver/Source/module_driver_fcspi.c` + `HwA/HwA_fcspi.h`,
   RT-Thread `components/drivers/spi/spi_dev.c` (bus) + `spi_msd.c` (block device).
2. **Both devices speak the standard SD-card SPI-mode protocol** (the NAND is SD 6.1
   compliant) — one driver, no custom code. Initialization per AN5595: ≥ 74 idle clocks
   with CS deasserted → CMD0 (byte 0x40) → CMD8 (arg 0x1AA) → ACMD41 (poll until the
   busy bit clears) → CMD58 (OCR) → CSD (CMD9) / CID (CMD10). The removable card stays
   in native MMC mode after power-on reset and enters SPI mode when it receives CMD0
   while CS is low; the only way back to native mode is a power cycle. For the NAND the
   mode is already selected hardware-side (CS pull-down at power-up, §5.3) — nothing
   extra is needed command-wise.
3. **Controller configurations:** FCSII — master, WIDTH=1, SCK_PHA=0/SCK_POL=0
   (mode 0), prescaler so that SCK ≤ 18.75 MHz, PCSO active low. FCSII6 — identical,
   but SCK ≤ 15 MHz.
4. **Boot sequence (when the optional load switch is used):** firmware asserts CS low
   via GPIO init / enables the load switch on E9/PTE25 → 3V3_NAND ramps up
   (0.1–35 ms) → wait ≥ 1 ms → ≥ 74 idle clocks → initialization sequence. The slot is
   powered straight from the always-on 3V3 rail.
5. **Intended uses:** (a) fallback buffer for logs when the SBC is unavailable;
   (b) OTA images for the FC7300 (internal flash holds only 8 MB); (c) littlefs volume
   for firmware data. Host-visible size of the NAND: 58,984 MB block device (ECC and
   wear leveling handled inside the chip).
6. **Standby:** neither FCSPI5 nor FCSPI6 works in Standby (only FCSI does) — storage
   access is RUN-mode only; card detect remains available through CD-GPIO PTE24 (PD0
   domain).

## 8. Alternatives considered

- **Shared FCSPI5 data lines + software CS** (compact fallback): the NAND shares
  SCK/MOSI/MISO of FCSPI5, its own CS being the free GPIO E9/PTE25 (PD0) with the same
  mandatory 10 kΩ pull-down mechanism (§5.3); both devices could then run at 18.75 MHz.
  Downsides: no isolation — a short or defective card drags MISO/MOSI/SCK and the NAND
  with it; a cs-gpio can stay asserted after an aborted DMA transaction without a
  watchdog reset; one shared SCK pinned to the weakest requirement. Saves three BGA
  balls at real cost.
- **FCSPI0 ALT4 with two hardware PCS**: SCK=F5/PTG23, SIN=C2/PTG22, SOUS=A2/PTF23;
  slot CS = PCS0 (B1/PTG21), NAND CS = PCS1 (A6/PTE24). Both devices at 18.75 MHz and
  functional even in Standby — but this directly conflicts with reserving FCSPI0 for
  the Stage-2 FC7300↔SBC transport and reuses A6/PTE24 already assigned to the slot's
  CD-GPIO. Only viable if Stage-2 gives up FCSPI0.
- **Built-in ArmSoM Sige7 microSD slot** (RK3588 SDIO, > 100 MB/s; see
  [`../bo.md`](../bodmd), SBC section): left untouched — serves the host OS and user
  data; the shield storage exists separately for what belongs to the FC7300 itself
  (OTA / local buffer / autonomous log).
- **Native SDMMC / SDIO / eMMC on the FC7300**: not possible — there is no such
  controller (§1); UHS modes additionally require a 1.8 V host I/O, which is absent.

## 9. Risks / verify on samples

1. Max SPI-mode clock of the NAND is not stated explicitly in the datasheet
   (up to 208 MHz refers to 4-wire SD mode). 15 MHz is conservative — stress-test at
   15 MHz and raise the frequency if stable.
2. Temperature class −25…+85 °C (commercial grade, not AEC-Q100): fine for
   under-dash/cabin mounting, not for engine bay.
3. Mode-latch failure mode: if CS happens to be high at power-up (e.g., missing
   pull-down), the chip starts in SD mode and will not answer SPI. Cure — full power
   cycle (< 0.5 V hold, ≥ 1 ms); the optional load switch (§5.5 item 6) removes this
   window entirely.
4. TLC endurance is limited (built-in wear leveling); at logger rates (1–2 MB/s
   sustained) the resource far exceeds expected service life.
5. Both buses sit in PD1 (depowered in Standby) — an accepted trade-off: autonomous
   logging is a RUN-mode use case by definition, while card detection stays available
   in Standby.

## Sources

- ST AN5595 «SPC58xEx/SPC58xGx multimedia card via SPI interface» —
  [`hardware/pdf/microsd/an55-spc-xexspcxg-multimedia-card-via-spi-interface-stmicroelectronics.pdf`](../pdf/microsd/anspxexspcgmultimediacardviaspiinterfacestmicroelectronicspdf).
- MKDN51ZC-C5.pdf datasheet — sections 5 (SD/SPI pin table + note c: mode selection),
  6.2 (initialization), 8 (power scheme), 10 (reference design: RDAT/RCMD/Rclk/2.2 µF);
  LGA pinout sheet — `hardware/pint/MKDN51GC-LZCPinout.xlsx`.
- Vendor documentation (network directory `Y:\Flagchip\FC7`, map — [`docmap.md`](../pdf/fc7docmapmd)):
  - `FB7 Data Sheet_A4.pdf` — ch. 3 (IO supply), Table 32 (max SCK per pad type).
  - `FC Reference Manual_V2.PDF` — ch. 55 (FCSI: master/slave, PCS, modes, DMA), ch. 60 (MSC — Micro Second Channel).
  - `FA0 Hardware Design Guideline_v0.PDF` — §5.2/5.3 (PD0/PD1 power domains), OSPI vs ENET exclusivity.
- Local pinout: [`hardware/pint/FB73F8MDTPINOUTV1XLSX`](../pinout/fb7f8mdtpintoutv1xlsx) — FCSPI MUX tables, ball coordinates, pad types, power domains.
- SDK v2.6.0 — FCSPI driver/examples (`module_driver_fcspi.c`, `HwA_fcspi.h`), RT-Thread `components/drivers/spi/{spi_dev.c, spi_msd.c}`.
- [MoarConn guide](https://www.moarconn.com/blog/Micro-SD-Card-Connectors-A-Complete-Guide-to-Pins-SPI-Wiring-and-PCB-Design_b37822) — contact map for connecting a microSD connector in SPI mode.
- Project pages: [`power.md`](power.md) (3V3 rail: 12 V → 3.3 V buck, 3 A), [`fc73-hat-pinnut.md`](fc7hatpintoutmd), [`../bo.md`](../bodmd).
