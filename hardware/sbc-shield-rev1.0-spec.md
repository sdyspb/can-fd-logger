# CAN-FD Logger Rev1.0 — SBC + Shield Assembly Specification

Device-level specification of the **SBC + CAN-FD Shield Rev1.0** assembly.

The shield's own features (8× CAN FD, 1000Base-T1, on-board storage, input
protection, power tree, debug) are specified in
[`shield-rev1.0-spec.md`](shield-rev1.0-spec.md) and are **not repeated here** —
this document covers only what the SBC and the assembly add.

- Assembly model (SolidWorks): [release rev1.0](https://github.com/sdyspb/can-fd-logger/releases/download/rev1.0/can-fd-logger-multilock.SLDASM)
- SBC selection: [`schematics/40-pin-sige5-spi.md`](schematics/40-pin-sige5-spi.md) (primary), [`schematics/40-pin-sige7-spi.md`](schematics/40-pin-sige7-spi.md) (backup)

## Composition

| Element | Role | Status |
| :--- | :--- | :--- |
| SBC (primary: **ArmSom Sige5** RK3576; backup: **ArmSom Sige7** RK3588) | Compute, OS, main storage, host interfaces | selected |
| CAN-FD Shield Rev1.0 | 8-channel CAN FD interface | Rev1.0 (see the shield specification) |
| System controller (**RP2040**, always-on) | Ignition monitoring, power sequencing, UPS management | planned — [`schematics/system_controller.md`](schematics/system_controller.md) |
| UPS (**LiFePO4** 3.2 V / 10 Ah) | Backup power on main power loss | planned — [`schematics/power.md`](schematics/power.md) |

## Features added by the SBC

### Compute and OS
- SoC RK3576 (Sige5, primary) / RK3588 (Sige7, backup), LPDDR4x RAM, **Armbian (Linux)**
- The logger's main engine: frame processing, timestamping, storage management
- The SBC is powered from the device's combined 12 V rail (device power tree)

### Main storage
- SBC **eMMC** + **M.2 NVMe/SATA** (RAID-10 option) — the logger's main storage
- The shield storage (microSD + 64 GB SD NAND) is the autonomous buffer and OTA image storage while the SBC is off (see the shield specification)

### Host interfaces and options
- Ethernet: SBC onboard ports in addition to the shield's 1000Base-T (RJ45) / 1000Base-T1
- Display output (HDMI / MIPI-DSI), USB, WiFi/BT
- **GNSS** (UART/USB) — position + time source
- **4G/5G modem** (M.2/USB) — remote upload
- Time: the SBC hosts the RTC function (SBC on-board RTC or the shield's FC7300 RTC as the low-power timebase); GNSS for synchronization

### Power management
- SBC power-on/off sequencing — **RP2040**: PWRON pulse for start, graceful `shutdown` via UART for stop, PWRON hold 6 s for emergency
- Wakeup of the SBC from the CAN bus: shield FC7300 → 40-pin pin 10 (PMUIO, deep-sleep wake-capable) — [`schematics/can-wakeup.md`](schematics/can-wakeup.md)
- Backup: on main power loss the SBC and the shield keep running from the UPS rail (LiFePO4 → SGM2576 boost on the shield → ORing to the combined rail)

## SBC ↔ shield connection (40-pin header J7)

New assembly-level functions on the 40-pin interface (pin functions on the
shield side — see the shield specification):

| 40-pin | Function | Sige5 (primary) | Sige7 (backup) |
| :---: | :--- | :--- | :--- |
| 19/21/23/24 | **Stage-2 transport** (SBC SPI ↔ shield FCSPI0) | SPI4_M0 | SPI0_M2 |
| 10 | **SBC wakeup line** (FCUART1_TX, 5–10 ms pulse) | UART0_RX_M0 / GPIO0_D5 (PMUIO) | UART2_RX_M0 / GPIO0_B6 (PMUIO) |
| 16/18 | **UPS I2C** (FCIIC0, shared) | I2C8_M2 | plain GPIO (SBC gets UPS data via the SPI transport) |
| 22 | **MON_V** — shared voltage sense: FC7300 ADC1_SE14 **and** the SBC dedicated ADC | SARADC_VIN4 | SARADC_IN4 |
| 27 | **MON_I** — shared current sense (FC7300 ADC1_SE15) | GPIO3_B0 | GPIO4_C6 |
| 28/29/31/33 | **EXP_GPIO 1–4** — PWM outputs (FTU channels) | PWM2_CH6 / PWM2_CH7 / … | PWM6_M2 / PWM15_IR_M3 / … |
| 35 | **EXP_GPIO5** — interrupt input; also a SBC deep-sleep wakeup source | GPIO0_C4 (PMUIO) | GPIO3_B6 |
| 3/5 | **SBC I2C** — optional external EEPROM (serial number / revision) | I2C4_M3 | I2C7_M3 |

Full allocation: [`schematics/fc7300-hat-pinout.md`](schematics/fc7300-hat-pinout.md) §5.

## System controller (RP2040, always-on)

- Powered from the UPS rail; < 1 mA in sleep
- Monitors ignition (KL15) and main power presence (dividers + TVS against ISO 7637-2 transients)
- Manages the LiFePO4 charger and battery monitoring (voltage/current, BMS alerts)
- Sequences the SBC (PWRON / VDC) and peripheral power; energy-saving policies; emergency shutdown
- State machine: SLEEP → MONITOR → STARTUP → RUN → SHUTDOWN / EMERGENCY
- Details: [`schematics/system_controller.md`](schematics/system_controller.md)

## UPS (backup power)

- LiFePO4 cell 3.2 V / 10 Ah (32 Wh) + CC/CV charger + BMS
- Boost (SGM2576, on the shield) + ideal-diode ORing to the combined rail
- On main power loss the 8 CAN FD channels and the SBC keep running from the battery rail
- Details: [`schematics/power.md`](schematics/power.md)
