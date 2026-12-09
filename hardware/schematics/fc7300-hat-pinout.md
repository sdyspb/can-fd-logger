# FC7300F8MDT Controller Pinout (BGA320) for the Shield

The pin allocation was developed based on the original `FC7300F8MDT Pinout` (Rev. 1.3) multiplexing table and the new shield requirements. The `FLEXCAN0` hardware module is assigned as the wakeup-capable channel, as its pins are bound to the always-on `PD0` power domain. The high-speed RGMII lines are routed strictly to the dedicated `UHS pad` and `HS pad` pins to ensure signal integrity at 125 MHz.

The full list of hardware interfaces included in the architecture of the board under development:

- **1 × RGMII** (Gigabit Ethernet high-speed interface)
- **1 × FLEXCAN** with wakeup support (Wakeup CANFD)
- **7 × FLEXCAN** standard (plain CANFD channels)
- **1 × UART** (dedicated debug console on the FCUART1 module; the TX line is also the SBC wakeup line via the 40-pin header, see `can-wakeup.md`)
- **1 × I2C** (I2C1) — SDA (V4/PTB5) free, SCL pad not available in this revision (V5 = PHY interrupt); no on-board EEPROM
- **1 × USB PD receiver (CH221K)** — hardware configuration only (Rset = 47 kΩ = 12 V), **no I2C, no FC7300 pins**
- **2 × ADC**: PTA7 = ADC2_SE11 — TPS26600 IMON current monitor; PTA6 = ADC2_SE13 — 5 V buck input voltage monitor, 5–20 V through a 1/9.55 divider
- **4 × SPI**: FCSPI2 — external NOR Flash (ALT5); FCSPI5 — microSD slot (ALT2, SPI mode); FCSPI6 — Nano SD NAND (ALT4, SPI mode); FCSPI0 — Stage-2 SBC transport (ALT4, 40-pin 19/21/23/24)
- **1 × NMI_b** (non-maskable interrupt input, PTA11)
- **On-board storage control**: microSD card detect (PTE24), microSD 3.3 V load switch (PTE25), SD NAND CS (10 kΩ → GND)
- **User I/O**: user button (PTD20), user LED (PTA27), heart-beat LED (PTA26); NOR Flash service: WPn (PTA24), HOLDn (PTA23)
- **Crystals**: 24 MHz main (PTB7/PTB6), 32.768 kHz RTC (PTE14/PTE3)
- **V15 core supply config**: V15_CFG (J5, external V15 mode), V15_BASE_DRIVER (K5, unused)
- **CAN transceiver control** — CAN0 (TJA1043): EN (PTA30), STBN (PTB20), WAKE (PTB19) from the FC7300, INH status monitor on PTE26 (PD0); CAN1–7 (TJA1042): STB = 10 kΩ → GND (fail-safe, Normal mode) + per-channel GPIO control A10–A16 — see §5.1
- **Ethernet PHY service**: RTL8211FI RSTn (PTE5), INTB (V5, see RGMII block)

> ⚠️ **Warning:** This interface set fully covers the technical requirements. All other on-chip blocks (the remaining ADC channels, comparators, FTU/eFTU/TPU timers, and the LIN, SENT, MSC and SDDF interfaces) are not brought out to the shield connectors and are clock-gated to minimize power consumption. Exception: two ADC pads (PTA7 — IMON monitor, PTA6 — input voltage monitor).

## 1. Active Interface Specification of the New Shield

| Interface / Signal | BGA320 Pin | Pad Name | MUX Mode | Power Domain / Pad Type | Description and Recommendations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DEBUG CONSOLE (UART1)** | | | | | **Carried over from Rev1** |
| FCUART1_TX | **D2** | PTA18 | ALT3 (0x3) | PD1 / Normal | Debug console TX line; on the SBC 40-pin — the wakeup line (pin 10; Sige7: GPIO0_B6, Sige5: GPIO0_D5), see [`can-wakeup.md`](can-wakeup.md). |
| FCUART1_RX | **D3** | PTA19 | ALT3 (0x3) | PD1 / Normal | Debug console RX line. |
| **I2C1 — RESERVED** | | | | | **No on-board EEPROM in this revision; SCL pad not available (V5 = PHY interrupt)** |
| FCIIC1_SDA | **V4** | PTB5 | ALT3 (0x3) | VDD_HV_B / Normal | I2C data line. Not connected in this revision; external pull-up required when used. No SCL pad in this revision — the V5 ball is assigned to the PHY interrupt (see RGMII section). |
| **POWER MONITORING (IMON ADC)** | | | | | **TPS26600 eFuse current monitor** |
| IMON_ADC | **M20** | PTA7 | DEFAULT (0x0) | not listed in Pinout_V1.3 / Normal | ADC2_SE11. TPS26600 IMON (R_IMON = 18 kΩ) → PTA7 with a 100 kΩ series resistor + 10 nF to GND at the ADC input (no direct bypass cap on the IMON pin). VDDA/VREFH from the 3.3 V rail (full scale 3.3 V). Details: `power.md` (§Primary Input Protection).
| VIN_ADC | **L18** | PTA6 | DEFAULT (0x0) | not listed in Pinout_V1.3 / Normal | ADC2_SE13. 5 V buck input (after eFuse, 5–20 V) → divider 432 kΩ / 147 kΩ ∥ 5 V ESD (ESDA05CP) + 100 kΩ series / 147 kΩ (K ≈ 1/9.55) → 0.52–2.09 V at the ADC input, clamped at ≈ 3.0 V at a 38 V fault; 10 nF at the ADC input. VDDA/VREFH from the 3.3 V rail (full scale 3.3 V). Details: `power.md` (§Primary Input Protection).
| **NOR FLASH MEMORY (SPI2)** | | | | | **Carried over from Rev1** |
| FCSPI2_PCS0 (CS) | **L3** | PTE11 | ALT5 (0x5) | PD0 / Normal | Chip select. |
| FCSPI2_SIN (MISO) | **L2** | PTE10 | ALT5 (0x5) | PD0 / Normal | SPI data input. |
| FCSPI2_SCK (CLK) | **M1** | PTE13 | ALT5 (0x5) | PD0 / Normal | SPI bus clock. |
| FCSPI2_SOUT (MOSI) | **M2** | PTA25 | ALT5 (0x5) | PD0 / Normal | SPI data output. |
| **RGMII NETWORK INTERFACE** | | | | | **High-speed network domain** |
| ENET_TXD0 | **Y5** | PTC2 | ALT5 (0x5) | VDD_HV_B / UHS pad | Transmit data line 0. |
| ENET_TXD1 | **Y6** | PTD7 | ALT5 (0x5) | VDD_HV_B / UHS pad | Transmit data line 1. |
| ENET_TXD2 | **V6** | PTD6 | ALT5 (0x5) | VDD_HV_B / UHS pad | Transmit data line 2. |
| ENET_TXD3 | **W6** | PTD5 | ALT5 (0x5) | VDD_HV_B / UHS pad | Transmit data line 3. |
| ENET_TX_EN_CTL | **W7** | PTD12 | ALT5 (0x5) | VDD_HV_B / UHS pad | Transmit control (TX Enable). |
| ENET_TX_CLK | **V7** | PTD11 | ALT5 (0x5) | VDD_HV_B / UHS pad | RGMII transmitter clock. |
| ENET_RXD0 | **V9** | PTC1 | ALT4 (0x4) | VDD_HV_B / UHS pad | Receive data line 0. |
| ENET_RXD1 | **W9** | PTC0 | ALT4 (0x4) | VDD_HV_B / UHS pad | Receive data line 1. |
| ENET_RXD2 | **Y9** | PTD9 | ALT4 (0x4) | VDD_HV_B / UHS pad | Receive data line 2. |
| ENET_RXD3 | **Y8** | PTC15 | ALT5 (0x5) | VDD_HV_B / UHS pad | Receive data line 3. |
| ENET_RX_DV_CTL | **V10** | PTD8 | ALT5 (0x5) | VDD_HV_B / HS pad | Receive control (RX DV). |
| ENET_RX_CLK | **Y7** | PTD10 | ALT4 (0x4) | VDD_HV_B / HS pad | RGMII receiver clock. |
| ENET_MDC | **T6** | PTE8 | ALT5 (0x5) | VDD_HV_B / Normal | PHY management interface (MDC clock). |
| ENET_MDIO | **W4** | PTB4 | ALT5 (0x5) | VDD_HV_B / Normal | PHY management data line (MDIO). |
| ENET_INTB (PHY interrupt) | **V5** | PTB30 | GPIO | VDD_HV_B / Normal | RTL8211FI (U12) pin 31 `INTB/PMEB` interrupt input; 4.75 kΩ pull-up to 3.3 V. |
| ENET_RSTn_L (PHY reset) | **M6** | PTE5 | GPIO | default domain / Normal pad | Drives RTL8211FI (U12) `RSTn` through a PDTC124ET low-side NPN switch (active-Low reset, integrated base resistor). |
| **8 CANFD INTERFACES** | | | | | **7 plain + 1 with wakeup** |
| FLEXCAN0_TX (WAKE) | **B8** | PTE21 | ALT4 (0x4) | PD0 / Normal | **Wakeup interface:** the `PD0` domain stays active in deep-sleep modes. |
| FLEXCAN0_RX (WAKE) | **F10** | PTE22 | ALT4 (0x4) | PD0 / Normal | Bus receiver with wakeup-event support. |
| FLEXCAN1_TX | **F11** | PTE6 | ALT5 (0x5) | PD1 / Normal | Plain CANFD 1. Transmitter. |
| FLEXCAN1_RX | **B9** | PTE2 | ALT5 (0x5) | PD1 / Normal | Plain CANFD 1. Receiver. |
| FLEXCAN2_TX | **T2** | PTD16 | ALT3 (0x3) | VDD_HV_A / Normal | Plain CANFD 2. Transmitter. |
| FLEXCAN2_RX | **U1** | PTD15 | ALT3 (0x3) | VDD_HV_A / Normal | Plain CANFD 2. Receiver. |
| FLEXCAN3_TX | **R7** | PTA31 | ALT5 (0x5) | VDD_HV_A / Normal | Plain CANFD 3. Transmitter. |
| FLEXCAN3_RX | **V2** | PTB18 | ALT5 (0x5) | VDD_HV_A / Normal | Plain CANFD 3. Receiver. |
| FLEXCAN4_TX | **M18** | PTC8 | ALT4 (0x4) | VDD_HV_A / Normal | Plain CANFD 4. Transmitter. |
| FLEXCAN4_RX | K16 | PTB17 | ALT5 (0x5) | VDD_HV_A / Normal | Plain CANFD 4. Receiver. |
| FLEXCAN5_TX | **V15** | PTC13 | ALT5 (0x5) | VDD_HV_A / Normal | Plain CANFD 5. Transmitter. |
| FLEXCAN5_RX | **R13** | PTC12 | ALT5 (0x5) | VDD_HV_A / HS pad | Plain CANFD 5. Receiver. |
| FLEXCAN6_TX | **Y16** | PTC19 | ALT3 (0x3) | VDD_HV_A / HS pad | Plain CANFD 6. Transmitter. |
| FLEXCAN6_RX | **U18** | PTC24 | ALT3 (0x3) | VDD_HV_A / Normal | Plain CANFD 6. Receiver. |
| FLEXCAN7_TX | **E18** | PTD25 | ALT5 (0x5) | VDD_HV_A / Normal | Plain CANFD 7. Transmitter. |
| FLEXCAN7_RX | **D19** | PTB10 | ALT4 (0x4) | VDD_HV_A / Normal | Plain CANFD 7. Receiver. |
| **CAN1–7 STB CONTROL** | | | | | **Per-channel transceiver enable (TJA1042 U3–U9)** |
| CAN1_STB | **A10** | PTH19 | GPIO | default domain / Normal pad | TJA1042 (U3) `STB`: 10 kΩ pull-down (fail-safe → Normal mode when undriven); drive High for Standby. |
| CAN2_STB | **A11** | PTC26 | GPIO | default domain / Normal pad | TJA1042 (U4) `STB`; 10 kΩ pull-down; High = Standby. |
| CAN3_STB | **A12** | PTH23 | GPIO | default domain / Normal pad | TJA1042 (U5) `STB`; 10 kΩ pull-down; High = Standby. |
| CAN4_STB | **A13** | PTC6 | GPIO | default domain / Normal pad | TJA1042 (U6) `STB`; 10 kΩ pull-down; High = Standby. |
| CAN5_STB | **A14** | PTC7 | GPIO | default domain / Normal pad | TJA1042 (U7) `STB`; 10 kΩ pull-down; High = Standby. |
| CAN6_STB | **A15** | PTD30 | GPIO | default domain / Normal pad | TJA1042 (U8) `STB`; 10 kΩ pull-down; High = Standby. |
| CAN7_STB | **A16** | PTD29 | GPIO | default domain / Normal pad | TJA1042 (U9) `STB`; 10 kΩ pull-down; High = Standby. |
| **ON-BOARD STORAGE** | | | | | **microSD + Nano SD NAND, both in SPI mode (`sd-storage.md`)** |
| SDMMC0_CMD (FCSPI5_SOUT) | **B16** | PTI16 | ALT2 (0x2) | PD1 / HS pad | microSD slot (5031821852) command line; 22 Ω series + ESDA05CP. |
| SDMMC0_D0 (FCSPI5_SIN) | **E14** | PTI15 | ALT2 (0x2) | PD1 / HS pad | microSD data 0; 22 Ω series + ESDA05CP. |
| SDMMC0_CLK (FCSPI5_SCK) | **E15** | PTH17 | ALT2 (0x2) | PD1 / HS pad | microSD clock (18.75 MHz ceiling); 22 Ω series + ESDA05CP. |
| SDMMC0_D3 (FCSPI5_PCS0) | **C16** | PTH16 | ALT2 (0x2) | PD1 / HS pad | microSD chip select; 22 Ω series + ESDA05CP. |
| SDMMC_DET_L | **A6** | PTE24 | GPIO | PD0 / Normal | microSD card-detect switch (active Low); 10 kΩ pull-up to 3.3 V + ESDA05CP. |
| SDMMC_PWREN | **E9** | PTE25 | GPIO | PD0 / Normal | microSD 3.3 V rail load switch: 10 kΩ → SY6280AAC `EN` (rail `VCC3V3_SD_S0`; 100 kΩ pull-down on `EN`, off by default). |
| SDNAND_CS (FCSPI6_PCS0) | **F2** | PTI1 | ALT4 (0x4) | PD1 / Normal pad | Nano SD NAND (2× MKDN512GCL-ZC, 64 GB) chip select; 10 kΩ pull-DOWN to GND (device permanently selected). |
| SDNAND_MISO (FCSPI6_SIN) | **H2** | PTF3 | ALT4 (0x4) | PD1 / Normal pad | SD NAND data out; 10 kΩ pull-up to 3.3 V. |
| SDNAND_CLK (FCSPI6_SCK) | **H1** | PTF4 | ALT4 (0x4) | PD1 / Normal pad | SD NAND clock (15 MHz ceiling). |
| SDNAND_MOSI (FCSPI6_SOUT) | **J3** | PTF5 | ALT4 (0x4) | PD1 / Normal pad | SD NAND data in; 100 kΩ pull-up to 3.3 V. |
| **STAGE-2 SBC TRANSPORT (FCSPI0, ALT4)** | | | | | **Primary board-to-SBC link, 40-pin header** |
| SPI_SBC_MOSI (FCSPI0_SOUT) | **A2** | PTF23 | ALT4 (0x4) | PD0 / HS pad | SBC SPI MOSI — 40-pin 19. |
| SPI_SBC_MISO (FCSPI0_SIN) | **C2** | PTG22 | ALT4 (0x4) | PD0 / HS pad | SBC SPI MISO — 40-pin 21. |
| SPI_SBC_CLK (FCSPI0_SCK) | **F5** | PTG23 | ALT4 (0x4) | PD0 / HS pad | SBC SPI clock — 40-pin 23. |
| SPI_SBC_CS (FCSPI0_PCS0) | **B1** | PTG21 | ALT4 (0x4) | PD0 / HS pad | SBC SPI chip select — 40-pin 24. |
| **USER I/O / NOR FLASH SERVICE** | | | | | **Buttons, LEDs, flash control** |
| USER_KEYn | **F19** | PTD20 | GPIO | default domain / Normal pad | User button (active Low): 2× TS-1186F-C-A → GND, 10 kΩ pull-up to 3.3 V + ESDA05CP. |
| USER_LED | **N5** | PTA27 | GPIO | default domain / Normal pad | User LED (LTST-S220KGKT) through 1 kΩ. |
| HEART_BEAT_LED | **L5** | PTA26 | GPIO | default domain / Normal pad | Heart-beat LED (LTST-S220KGKT) through 1 kΩ. |
| SPI_FLASH_WPn | **N1** | PTA24 | GPIO | default domain / Normal pad | NOR Flash (GD25Q32ESIGR) `WP#`; 4.75 kΩ pull-up (write-protect disabled). |
| SPI_FLASH_HOLDn | **N6** | PTA23 | GPIO | default domain / Normal pad | NOR Flash `HOLD#/SCLK#`; 4.75 kΩ pull-up. |
| **CRYSTALS / OSCILLATORS** | | | | | **System timing** |
| XTAL_24M | **J1** | PTB7 | EXTAL | default domain / Normal pad | 24 MHz crystal (TSX-3225), 18 pF load capacitor. |
| XTAL_24M_FB | **K1** | PTB6 | XTAL | default domain / Normal pad | 24 MHz feedback pin, 22 Ω series + 18 pF load capacitor. |
| RTC_32K | **E1** | PTE14 | OSC32K_XTAL | default domain / Input Only pad | 32.768 kHz RTC crystal (FC-135R), 12 pF load capacitor. |
| RTC_32K_EXT | **F1** | PTE3 | OSC32K_EXTAL | default domain / Input Only pad | 32.768 kHz RTC crystal, 12 pF load capacitor. |
| **V15 CORE SUPPLY CONFIG** | | | | | **External V15 mode (AN0001, `power.md`)** |
| V15_CFG | **J5** | V15_CFG | fixed (strapping input) | — | V15 source select, sampled at power-up: 10 kΩ pull-up to VDD_HV_A (external V15 mode) + 4.75 kΩ to a power-control gate net. |
| V15_BASE_DRIVER | **K5** | V15_BASE_DRIVER | fixed | — | NPN-mode base-driver pin; not used in this revision (routed to a TP-DRAW test point). Must not be used as a regular GPIO. |

> ⚠️ **Warning:** For all pins assigned to `FLEXCANX_RX` signals, the internal pull-up must be enabled in software (bits `PE=1`, `PS=1`) when programming the `PORT_PCRn` registers manually, to avoid false controller interrupts caused by a floating potential before the transceiver is initialized.

> **Serial number and board revision:** no system EEPROM on the FC7300 shield in this revision (the I2C1 bus is reserved). The serial number and revision go to an optional small I2C EEPROM connected to the SBC 40-pin header I2C (pins 3/5: **Sige5 (primary): I2C4_M3** — GPIO3_B7/3_C0; **Sige7 (backup): I2C7_M3** — GPIO4_B3/4_B2); read by the SBC when needed.

## 2. Free (Unused) Controller Resources

All of the following on-chip resources are completely free on the new shield, do not conflict by pin with the active interfaces, and may be left unconnected or routed to test points.

- **Free GPIOs:** 158 pins (of the 248 BIDIR balls of the BGA320: 90 are connected in the Rev1.0 netlist — §1 active interfaces + §4 debug + §5 EXP_GPIO + CAN0 control + CAN1–7 STB; the remaining 72 balls are power/GND, not GPIO-capable). PTA12 (A5) = EXP_GPIO4 (§5.1), PTA11 = NMI_b, PTA7 = IMON_ADC, PTA6 = VIN_ADC (§1).
- **Free CANFD channels:** 6 modules (`FLEXCAN8` – `FLEXCAN13`, each with its own message RAM area).
- **Analog modules:** 6 ADC blocks (`ADC0` – `ADC5`, 12-bit, up to 32 external channels each) and 1 fast comparator (`CMP`). Two ADC pads are used: PTA7 = ADC2_SE11 (IMON current monitor) and PTA6 = ADC2_SE13 (5 V buck input voltage monitor), §1; all other ADC pads are free.
- **UART/LIN interfaces:** 13 hardware channels (`FCUART0` and the `FCUART2` – `FCUART13` group).
- **SPI interfaces:** 8 independent controllers (`FCSPI0` – `FCSPI7`): FCSPI2 = NOR Flash (ALT5); FCSPI5 = microSD slot (ALT2, HS pads); FCSPI6 = Nano SD NAND (ALT4, Normal pads); FCSPI0 = Stage-2 SBC transport (ALT4, PD0/HS pads — the only instance that additionally works in STANDBY; details: `sd-storage.md`). **Free: FCSPI1, FCSPI3, FCSPI4, FCSPI7** (any of ALT1–ALT4).
- **I2C buses:** `FCIIC0` — 40-pin UPS I2C (§5.1); `FCIIC1` — reserved, no device in this revision.
- **Dedicated timers:** 8 flexible timer blocks (`FTU`, EPWM/CPWM capable), 3 extended timers (`eFTU`) and the time-signal processor (`TPU`).
- **Automotive peripheral:** All channels of the `SENT`, `SDDF` and microsecond communication (`MSC`) interfaces.

## 3. MUX Register Initialization Template (Bare-metal)

Example of hand-written C code for manual port initialization (without the Chinese FC IDE environment):

```c
#include "FC7300.h"

void Board_Pins_Init(void) {
    /* 1. Enable port clocks in the PCC module */
    PCC->PCC_PORTA |= PCC_PCC_PORTA_CGC_MASK;
    PCC->PCC_PORTB |= PCC_PCC_PORTB_CGC_MASK;
    PCC->PCC_PORTC |= PCC_PCC_PORTC_CGC_MASK;
    PCC->PCC_PTD   |= PCC_PCC_PTD_CGC_MASK;
    PCC->PCC_PORTE |= PCC_PCC_PORTE_CGC_MASK;

    /* 2. Debug console UART1 (ALT3) */
    PORTA->PCR[18] = (3 << PORT_PCR_MUX_SHIFT); /* FCUART1_TX */
    PORTA->PCR[19] = (3 << PORT_PCR_MUX_SHIFT) | PORT_PCR_PE_MASK | PORT_PCR_PS_MASK; /* FCUART1_RX + PullUp */

    /* 3. CAN0 with Wakeup support (ALT4) */
    PORTE->PCR[21] = (4 << PORT_PCR_MUX_SHIFT); /* FLEXCAN0_TX */
    PORTE->PCR[22] = (4 << PORT_PCR_MUX_SHIFT) | PORT_PCR_PE_MASK | PORT_PCR_PS_MASK; /* FLEXCAN0_RX */

    /* 4. CAN1 configuration (ALT5) */
    PORTE->PCR[6] = (5 << PORT_PCR_MUX_SHIFT); /* FLEXCAN1_TX */
    PORTE->PCR[2] = (5 << PORT_PCR_MUX_SHIFT) | PORT_PCR_PE_MASK | PORT_PCR_PS_MASK; /* FLEXCAN1_RX + PullUp */

    /* 5. NMI_b (PTA11, ALT7): select the GPIO function first, then NMI_b (RM ch. 14.1);
       additionally the NMI function must be enabled via the NMIDIS bit in SEC_BRC0
       (boot configuration register) — internal pull-up is enabled by default */
    PORTA->PCR[11] = (1 << PORT_PCR_MUX_SHIFT); /* GPIO first */
    PORTA->PCR[11] = (7 << PORT_PCR_MUX_SHIFT); /* NMI_b */
}
```

## 4. Debug and Programming Interface Pins

To enable in-circuit programming, flashing and hardware debugging (JTAG/SWD) of the FC7300F8MDT microcontroller on the shield board, the following physical pins must be routed.

### 1. Debug Interface Signal Specification

| Interface Signal | BGA320 Pin | Pad Name | MUX Mode | Pad Type / Hardware State at Reset | Pin Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SWD_CLK** / JTAG_TCLK | **E7** | PTC4 | ALT0 (0x0) | PD0 / Pull-down (internal) | Clock for SWD or JTAG (input). |
| **SWD_DIO** / JTAG_TMS | **B4** | PTA4 | ALT0 (0x0) | PD0 / Pull-up (internal) | Data line for SWD or JTAG mode select (in/out). |
| JTAG_TDI | **C6** | PTC5 | ALT0 (0x0) | PD0 / Pull-up (internal) | JTAG serial data input. |
| JTAG_TDO | **F8** | PTA10 | ALT0 (0x0) | PD0 / Output | JTAG serial data output. |
| **RESET_b** | **B5** | RESET_b | Fixed | Dedicated / Pull-up (internal) | Hardware system reset line (active low). |
| **ISP_EN_B** | **H16** | PTD21 | ALT0 (0x0) | VDD_HV_A / Pull-up (internal) | In-system bootloader (Bootloader) activation input. |
| **NMI_b** | **B6** | PTA11 | ALT7 (0x7) | PD0 / Pull-up (internal, enabled together with the function) | Non-maskable interrupt input (active low). The only NMI pin of the FC7300; allowed source for exit from Stop/Standby. The function is disabled by default: the `NMIDIS` bit (register `SEC_BRC0`, boot configuration) is required; setup order — GPIO first (ALT1), then NMI_b (ALT7). |

> ⚠️ **Warning:** The `PTD21 (ISP_EN_B)` pin has critically important operating logic. If a low logic level is held on `PTD21` while the hardware reset is applied (`RESET_b` pulled to ground), the microcontroller is forced to start not from the application flash memory but enters factory in-system programming mode (ISP Mode) for firmware recovery via UART/CAN. This pin must not be used for any other purpose on the shield if the ISP function is enabled in the chip's NVR configuration.

### 2. Debug Connector Routing and Schematic Recommendations

1. **Line length:** Traces from the processor to the debug connector (recommended: the standard 10-pin Cortex Debug Connector with a 1.27 mm pitch, or a 20-pin J-Link connector) must be as short as possible (no more than 50 mm) to avoid clock-edge distortion of `SWD_CLK` at high debugger frequencies (up to 25–50 MHz).
2. **External pull-ups:** Despite the on-chip pull resistors, external 10 kΩ pull-up resistors are strongly recommended for operation under industrial interference conditions on the CANFD lines: to the `VDD_HV_A` rail for the `SWD_DIO`, `JTAG_TDI`, `RESET_b` and `ISP_EN_B` lines, and to `GND` for the `SWD_CLK` line.

## 5. Additional Interfaces on the 40-Pin Header (Sub-Shields)

The shield occupies the SBC 40-pin header. Besides the Stage-2 transport (40-pin 19/21/23/24, FCSPI0 ↔ SBC SPI4_M0/SPI0_M2) and the wakeup line (40-pin 10), the free 40-pin positions are allocated to **additional interfaces for connecting separate sub-shields**: an I2C UPS module, analog voltage/current monitoring of external devices, and general-purpose GPIO with PWM and interrupt input.

**Design principle:** the FC7300 provides these interfaces — it is the always-on element of the system (PD0 domain, CAN VBAT directly from 12 V). Monitoring and UPS status stay available while the SBC is asleep; on events the FC7300 wakes the SBC through the pin 10 line (see `can-wakeup.md`). Where the SBC has a matching mux function on the same 40-pin positions it can share the net (I2C — multi-master, built-in arbitration; ADC — high-impedance inputs, the same analog net can be sampled by both ADCs).

Primary SBC: **Sige5 (RK3576)**; backup: **Sige7 (RK3588)**.

### 5.1 Allocation

| 40-pin | Function | FC7300 pin (BGA, domain) | FC7300 function | SBC Sige5 (RK3576) | SBC Sige7 (RK3588) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 16 | UPS_I2C_SDA | PTE20 (A8, PD0) | **FCIIC0_SDA** | GPIO2_B7 / I2C8_SDA_M2 | GPIO3_A4 (no I2C mux) |
| 18 | UPS_I2C_SCL | PTE19 (C9, PD0) | **FCIIC0_SCL** | GPIO2_B6 / I2C8_SCL_M2 | GPIO4_C4 (no I2C mux) |
| 22 | MON_V (voltage sense) | PTA8 (A3, PD0) | **ADC1_SE14** | SARADC_VIN4 (dedicated, shared) | SARADC_IN4 (dedicated, shared) |
| 27 | MON_I (current sense) | PTA9 (C5, PD0) | **ADC1_SE15** | GPIO3_B0 / PWM0_CH0_M3 | GPIO4_C6 / SPI3_CLK_M0 |
| 28 | EXP_GPIO1 (PWM) | PTE23 (B7, PD0) | **FTU0_CH4** | GPIO2_D6 / PWM2_CH6_M2 | GPIO4_C5 / PWM6_M2 |
| 29 | EXP_GPIO2 (PWM) | PTA14 (E10, PD0) | **FTU_FLT17 / GPIO + PWM via FTU** | GPIO3_C7 | GPIO1_D7 / PWM15_IR_M3 |
| 31 | EXP_GPIO3 (PWM) | PTE27 (F7, PD0) | **FTU3_CH5** | GPIO3_D4 / I2C3_SCL_M2 | GPIO1_B7 / PWM13_M2 |
| 33 | EXP_GPIO4 (PWM) | PTA12 (A5, PD0) | **FTU0_CH7** | GPIO2_D7 / PWM2_CH7_M2 | GPIO3_A7 / PWM8_M0 |
| 35 | EXP_GPIO5 (interrupt input) | PTA13 (A7, PD0) | **FTU0_CH3 + GPIO IRQ** | GPIO0_C4 / PWM0_CH0_M0 (PMUIO) | GPIO3_B6 / PWM13_M0 |

Notes on the allocation:

- **UPS I2C bus (16/18):** FCIIC0 is part of the FC7300 standby domain (RM V2.3 ch. 11.3), so the UPS module is readable even in STANDBY. The bus is shared with the SBC: on the Sige5 the same positions are I2C8_M2, on the Sige7 — plain GPIO (the FC7300 remains the sole master, the SBC gets UPS data via the SPI transport). The pending on-board RTC (candidate bus: FCIIC0 on PTE19/PTE20) can join the same bus (different I2C address).
- **MON_V (22):** both the FC7300 (ADC1_SE14) and the SBC (dedicated SARADC_VIN4 on the Sige5 / SARADC_IN4 on the Sige7) sample the same net — two 12-bit ADCs on one sense line.
- **MON_I (27):** current sense (shunt) — FC7300 ADC1_SE15 only.
- **EXP_GPIO1–4 (28/29/31/33):** FTU channels in EPWM/CPWM mode (RM ch. 48) — PWM outputs; all can also be plain GPIO. **PTE24 (A6) and PTE25 (E9) are used by the storage design** (both PD0): microSD card detect (PTE24, active Low) and the microSD 3.3 V rail load switch (PTE25 → SY6280AAC `EN`, rail `VCC3V3_SD_S0`), see `sd-storage.md`.
- **CAN transceiver control:** the CAN0 (TJA1043, U2) transceiver is controlled from the FC7300 — **EN (PTA30/T3)**, **STBN (PTB20/W13)**, **WAKE (PTB19/W1**, via a PDTC124ET transistor with integrated base resistor**)**; **PTE26 (A4, PD0) reads the TJA1043 INH output** — inverted status monitor (1 kΩ + transistor, 31.6 kΩ pull-up), PD0 domain, readable in STANDBY. CAN1–7 (TJA1042, U3–U9): each **STB is pulled Low (10 kΩ to GND) — Normal mode, transceivers always enabled** (TJA1042 Table 4: STB Low = Normal, STB High = Standby; the TJA1042 also has an internal STB pull-up to VIO). Per-channel STB control from the FC7300 is **implemented in the current netlist** — 7 × GPIO A10/PTH19, A11/PTC26, A12/PTH23, A13/PTC6, A14/PTC7, A15/PTD30, A16/PTD29 on nets `CAN1_STB`–`CAN7_STB` (drive High for Standby; the 10 kΩ pull-downs are retained as a fail-safe for Normal mode).
- **EXP_GPIO5 (35):** the "interrupt input" — GPIO with a pin interrupt; on the Sige5 the same position is GPIO0_C4 (PMUIO), so the SBC can use it as a deep-sleep wakeup source as well (input-only sharing is safe).
- All 5 EXP_GPIOs support **asynchronous wakeup** of the FC7300 in low-power modes (RM ch. 42.3); the FC7300 forwards the event to the SBC via pin 10.
- **PTE8 (T6) must not be used for INH:** it is already assigned to ENET_MDC (RGMII/SMI) and sits in the VDD_HV_B (PD1) domain — isolated in STANDBY.

### 5.2 Low-Power / Power-Domain Constraints

- All selected FC7300 pins are in the **PD0 domain** (Pinout_V1.3) — active in STOP and STANDBY as GPIOs (RM ch. 11.3).
- **FCIIC0** works in STANDBY (RM ch. 11.3: standby domain contains `FCUART0/FCSPI0/FCIIC0` and all GPIOs).
- **ADC** works in WAIT/STOP, **not** in STANDBY (RM ch. 45, Table 88: "Standby Mode: No") — voltage/current monitoring continues in STOP (the logger's normal sleep state), stops only in STANDBY.
- I2C pull-ups: external on the shield, 4.7 kΩ to 3.3 V (FCIIC0 pins require external pull-ups per the pinout table).
- MON_V/MON_I front end (dividers for voltage rails, shunt amplifiers for currents) lives on the sub-shield; FC7300 ADC input range is VSSA…VDDA (0…3.3 V).

### 5.3 Remarks

- 40-pin positions **3/5** (reserved SBC I2C for the optional EEPROM: Sige5 I2C4_M3 / Sige7 I2C7_M3), **8** (optional SBC→FC7300 command line), **10** (wakeup) and **19/21/23/24** (Stage-2 SPI transport) are **not** part of the additional set.
- **Sige5 (RK3576):** 40-pin positions 11/13/15/26/32 are **NC** on the board — not usable for any sub-shield.
- Sub-shields connect through a **secondary 40-pin header on the FC7300 shield** (stacked "hat-on-hat"); the positions above are passed to that header and routed to the FC7300 pins listed.
