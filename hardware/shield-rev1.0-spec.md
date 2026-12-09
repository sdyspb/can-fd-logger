# CAN-FD Shield Rev1.0 — Specification

Custom 8-channel CAN FD shield around the **Flagchip FC7300F8MDT** (order code
`FC7300F8MDT2A320T1B`, BGA320). The shield is a self-contained CAN FD
interface: CAN transceivers, 1000Base-T Ethernet, on-board storage, input
protection and the power tree, connected to the SBC through the 40-pin header.

- Block diagram: [`schematics/can-fd-logger-rev1.0.svg`](schematics/can-fd-logger-rev1.0.svg)
- BOM: [`bom/can-fd-logger-rev1.0-specification.xlsx`](bom/can-fd-logger-rev1.0-specification.xlsx)
- PCB model (STEP): [release rev1.0](https://github.com/sdyspb/can-fd-logger/releases/download/rev1.0/can-fd-logger-pcb.step)

## Interfaces

### CAN FD (8 channels)

| Channel | FC7300 pins | Transceiver | Notes |
| :--- | :--- | :--- | :--- |
| **CAN0 (wakeup)** | PTE21 / PTE22 (FLEXCAN0, PD0) | TJA1043T-1J | Wakeup-capable: the PD0 domain stays active in deep sleep; EN/STBN/WAKE controlled from the FC7300, INH status monitor on PTE26 (PD0) |
| **CAN1–CAN7** | PTE6/PTE2, PTD16/PTD15, PTA31/PTB18, PTC8/PTB17, PTC13/PTC12, PTC19/PTC24, PTD25/PTB10 | TJA1042T-3-1J | STB = 10 kΩ → GND (Normal mode, fail-safe) + per-channel control from FC7300 GPIOs A10–A16 (`CAN1_STB`–`CAN7_STB`; STB High = Standby) |

- Connectors: 2× **TE Multilock 174049-2** — Multilock 1 (CAN0–CAN3), Multilock 2 (CAN4–CAN7)
- Transceiver `VBAT` is wired **directly to the 12 V rail** — CAN bus wakeup stays available in any sleep state
- CAN line protection: SM24CANB-02HTG-L (×8), ESDA05CP (×12), BAT54, SMBJ20A, SMCJ18CA

### Ethernet — 1000Base-T

- **1000Base-T (standard):** RTL8211FI-CG PHY — RJ45 interface
- Interface to the FC7300: RGMII + SMI (MDC/MDIO)
- **Option:** 1000Base-T1 (single pair) — via PHY replacement

### SBC interface (40-pin header J7, DS1023-2X20)

- **Stage-2 transport:** FCSPI0 (ALT4) — CS/SCK/MISO/MOSI on 40-pin 19/21/23/24 (SBC side: Sige5 SPI4_M0 / Sige7 SPI0_M2)
- **UART1 debug console** (FCUART1_TX/RX, level-shifted RS0102YH8) — the TX line doubles as the SBC wakeup line (40-pin 10)
- **UPS I2C** (FCIIC0, 40-pin 16/18) — shared with the SBC
- **MON_V / MON_I** (40-pin 22/27) — voltage/current sense, shared with the SBC ADC
- **EXP_GPIO 1–5** (40-pin 28/29/31/33/35) — PWM outputs + interrupt input
- **I2C** (40-pin 3/5) — SBC-side bus (optional external EEPROM)
- Full pin allocation: [`schematics/fc7300-hat-pinout.md`](fc7300-hat-pinout.md) §5

### On-board storage

| Device | FC7300 interface | Part | Purpose |
| :--- | :--- | :--- | :--- |
| NOR Flash | FCSPI2 | GD25Q32ESIGR (32 Mbit) | Firmware / configuration |
| microSD slot | FCSPI5 (SPI mode) | 5031821852 | Removable buffered logging |
| Nano SD NAND | FCSPI6 (SPI mode) | MKDN512GCL-ZC (64 GB) | Fixed buffer / OTA images |
| I2C EEPROM | 40-pin SBC I2C (pins 3/5) | BL24C32F-RRRC (32 Kbit) | Board serial number / revision |

Details: [`schematics/sd-storage.md`](schematics/sd-storage.md)

### Debug and user control

- **JTAG/SWD:** 10-pin Cortex header (DS1021-2x5SF11-B) — SWD_CLK/SWD_DIO/TDI/TDO, RESET_b, Vref/GND
- **Control lines:** RESET_b, ISP_EN_B, NMI_b — from the user buttons and the debug header
- **User buttons (×4, TS-1186F-C-A):** MCU Reset, ISP Enable, NMI, User
- **Status LEDs (×3, LTST-S220):** Power Good (12 V rail), Heart Beat (MCU alive), User
- **RTC:** FC7300 built-in RTC, 32.768 kHz crystal on board (FC-135R-32.768kHz-12.5); oscillators: 24 MHz main, 25 MHz, 32.768 kHz

## Power

- **Inputs (OR-ed to the combined 12 V rail):**
  - 12 V automotive via **Multilock 3 (174049-2)** — through the **TPS26600 eFuse** (TPS2660x family, 60 V, 38 V OVP clamp, auto-retry)
  - **USB Type-C PD, power only** — **CH221K** 12 V sink (Rset 47 kΩ, hardware configuration, no I2C)
- **Monitoring:** input voltage (PTA6 / ADC2_SE13, 1/9.55 divider) and eFuse current (PTA7 / ADC2_SE11, IMON) — sampled by the FC7300 ADC
- **Rails:** 5 V / 3.3 V / 1.6 V — SY8388A synchronous bucks; the 1.6 V (V15 core, external V15 mode) is cascaded from 3.3 V
- **40-pin protection:** the 5 V and 3.3 V voltages on the SBC 40-pin header are protected from overload and reverse current — 2× **SGM2576**
- **UPS boost:** SGM2576 (LiFePO4 3.2 V → 5 V) for the backup power path; UPS (LiFePO4) — planned
- Details: [`schematics/power.md`](schematics/power.md)

## Controller resources (summary)

8× FLEXCAN · 1× RGMII · 1× UART console · 1× I2C (EEPROM) + 1× I2C (40-pin UPS) ·
4× FCSPI (NOR Flash / microSD / SD NAND / SBC transport) · 4× ADC (power monitoring
PTA6/PTA7 + 40-pin MON_V/MON_I) · 5× EXP_GPIO (PWM/IRQ) · 1× NMI_b · SWD/JTAG.

Full pinout: [`schematics/fc7300-hat-pinout.md`](fc7300-hat-pinout.md)
