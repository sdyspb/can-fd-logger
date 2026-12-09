# Schematics

Descriptions of the project schematics. The project is split into **two stages**:

## Project stages

### Stage 1 — the FC7300 shield

Development of the custom 8-channel CAN FD shield around the
**Flagchip FC7300F8MDT** controller (BGA320). The shield includes:

- 8 × FLEXCAN (1 × Wakeup + 7 × standard)
- 1 × RGMII → 1000Base-T Ethernet
- 1 × UART (debug console)
- 1 × I2C (I2C1, reserved — no on-board EEPROM in this revision)
- 1 × SPI (NOR Flash)
- SWD / JTAG debug connector
- Three regulators: 12 V → 5 V / 3.3 V / 1.6 V
- CAN `VBAT` directly from 12 V (wake-up)

Stage 1 documents:

| File | Contents |
| :--- | :--- |
| [can-fd-logger-sch-rev1.0.pdf](can-fd-logger-sch-rev1.0.pdf) | Full Rev1.0 board schematic (all sheets, PADS Pro export) |
| [can-fd-logger-pcb.edn](can-fd-logger-pcb.edn) | Rev1.0 board netlist (EDIF, PADS Pro export) |
| [`fc7300-hat-fbd.md`](fc7300-hat-fbd.md) | Diagram of all interfaces connected to the FC7300F8MDT (CAN, RGMII, SPI, I2C, UART, SWD/JTAG, RESET/ISP) |
| [`fc7300-hat-pinout.md`](fc7300-hat-pinout.md) | Full BGA320 pinout for the shield: active interfaces, MUX modes, power domains, debug signals; additional 40-pin interfaces for sub-shields (I2C UPS, ADC pair, 5 GPIO with PWM/IRQ) |
| [`power.md`](power.md) | Shield power schematic: 12 V → 5 V / 3.3 V / 1.6 V (three regulators), CAN VBAT, optional LiFePO4 UPS + the «V15 Core Supply Configuration» section (V15_CFG / V15_BASE_DRIVER, three source modes: external / NPN / internal LDO, PMC registers, V15_MCU) |
| [`sd-storage.md`](sd-storage.md) | microSD on the shield: analysis (the FC7300 has no SDMMC/SDIO) and the card wired in SPI mode to FCSPI5 |

### Stage 2 — connecting the shield to the SBC

Connection of the finished FC7300 shield to the SBC — **ArmSom Sige5**
(RK3576, primary) or **ArmSom Sige7** (RK3588, backup). Two transport options:

- **SPI** — the shield acts as an SPI device on the SBC 40-pin GPIO header. On the FC7300 side: **FCSPI0 (ALT4)** (the only FCSPI that works in Standby, PD0 domain); on the SBC side: **Sige5 (primary): SPI4_M0** / **Sige7 (backup): SPI0_M2** (the same 40-pin positions 19/21/23/24)
- **Ethernet (1000Base-T)** — the shield connects to the SBC over RGMII / 1000Base-T
- **I2C (40-pin, pin 3/5)** — reserved for an optional small EEPROM (board serial number + revision) read by the SBC: **Sige5 (primary): I2C4_M3** (GPIO3_B7 SDA / GPIO3_C0 SCL; on the V1.3 schematic the bus is switched «CHOOSE ONE» between the 40-pin and MIPI CSI3) / **Sige7 (backup): I2C7_M3** (GPIO4_B3 SDA / GPIO4_B2 SCL). No on-board EEPROM on the FC7300 shield in this revision

Stage 2 documents:

| File | Contents |
| :--- | :--- |
| [`40-pin-sige5-spi.md`](40-pin-sige5-spi.md) | 40-pin Sige5 header pinout for the SPI interfaces (primary SBC, SPI4) |
| [`40-pin-sige7-spi.md`](40-pin-sige7-spi.md) | 40-pin Sige7 header pinout for the SPI interfaces (backup, SPI0, SPI1, SPI3) |
| [`can-wakeup.md`](can-wakeup.md) | SBC wakeup from the FC7300 shield: FCUART1_TX → 40-pin pin 10 (Sige7: UART2_RX_M0/GPIO0_B6, Sige5: UART0_RX_M0/GPIO0_D5 — both PMUIO), 5–10 ms pulse |
| [`system_controller.md`](system_controller.md) | RP2040 as the always-on system controller: power, ignition, battery, power sequencing |

## All files

| File | Stage | Description |
| :--- | :---: | :--- |
| [`fc7300-hat-fbd.md`](fc7300-hat-fbd.md) | 1 | FC7300F8MDT interface diagram (CAN, RGMII, SPI, I2C, UART, SWD, RESET) |
| [can-fd-logger-sch-rev1.0.pdf](can-fd-logger-sch-rev1.0.pdf) | 1 | Full Rev1.0 board schematic (all sheets, PADS Pro export) |
| [can-fd-logger-pcb.edn](can-fd-logger-pcb.edn) | 1 | Rev1.0 board netlist (EDIF, PADS Pro export) |
| [`fc7300-hat-pinout.md`](fc7300-hat-pinout.md) | 1 | BGA320 pinout for the shield: MUX, domains, debug, additional 40-pin interfaces |
| [`power.md`](power.md) | 1 + 2 | Power: 12 V PD, LiFePO4 UPS, FC7300 shield rails (5 V / 3.3 V / 1.6 V), CAN VBAT + V15 (1.5 V core): V15_CFG / V15_BASE_DRIVER, source modes (external / NPN / LDO), PMC registers, V15_MCU |
| [`sd-storage.md`](sd-storage.md) | 1 | microSD: the card in SPI mode on FCSPI5 (HS pad, 18.75 MHz), CD detect, ESD; alternative — soldered SD NAND |
| [`40-pin-sige7-spi.md`](40-pin-sige7-spi.md) | 2 | 40-pin Sige7 SPI pinout (backup, SPI0 / SPI1 / SPI3) |
| [`40-pin-sige5-spi.md`](40-pin-sige5-spi.md) | 2 | 40-pin Sige5 SPI pinout (primary SBC, SPI4) |
| [`can-wakeup.md`](can-wakeup.md) | 2 | SBC wakeup from the FC7300 shield: FCUART1_TX → 40-pin pin 10 (GPIO0_B6, PMUIO) |
| [`system_controller.md`](system_controller.md) | 2 | RP2040 always-on controller: power sequencing, ignition, battery |
