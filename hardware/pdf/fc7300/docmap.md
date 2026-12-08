# FC7300 Documentation Map

An index of the **Flagchip FC7300** controller documentation for typical
lookups. Medium detail: what is where and what to look at, without diving
into the content.

**Main source:** the network directory `Y:\Flagchip\FC7300` (the full vendor
documentation set). **Local copies** — in `hardware\pdf\fc7300\` (demo board
schematics) and `hardware\pinout\` (pinout).

## Key documents (current versions)

| Document | Path | Purpose |
| :--- | :--- | :--- |
| **FC7300 Data Sheet A4** | `Y:\Flagchip\FC7300\FC7300 Data Sheet_A4.pdf` | Chip electrical specifications: abs. max / operating ranges, LDO V25/V15/V11 (Tables 10–12), LVD/HVD, ESD, I/O DC, pin table |
| **FC7300 Reference Manual V2.3** | `Y:\Flagchip\FC7300\FC7300F8MDQ\FC7300 Reference Manual_V2.3.pdf` (V2.2 — in the root) | Module architecture and registers: power/PMC (ch. 18), FLEXCAN, Ethernet, SPI, I2C, UART, ADC, clocking, boot |
| **FC7300F8MDT Pinout V1.3** | `Y:\Flagchip\FC7300\FC7300F8MDT Pinout_V1.3.xlsx` + locally in `hardware\pinout\` | BGA320 ball assignments, MUX functions (DEFAULT/ALT0–7), power domains, BGA_mapping |
| **AN0001 Hardware Design Guideline V0.7** | `Y:\Flagchip\FC7300\Application Note\` | Hardware design recommendations: power (incl. V15 NPN mode), peripheral components, strapping pins, layout |
| **AN0002 SBC适配分析 V0.3** | `Y:\Flagchip\FC7300\Application Note\` (copy in `SCH_PCB_Lib\`) | Analysis of the FC7300 connection to an SBC |
| **AN0003 LBIST MISR V0.1** | `Y:\Flagchip\FC7300\Application Note\` | LBIST/MISR configuration |
| **FC7300 Errata Sheet V4.5-1** | `Y:\Flagchip\FC7300\` (V2.0–V3.4 archives — in `Errata\`) | Known silicon errata |
| **FC7300 Clocking Diagram V1.3** | `Y:\Flagchip\FC7300\` | Clock generation (PLL/oscillators) diagram |
| **FC7300 Security User Guide V1.0** | `Y:\Flagchip\FC7300\` | Security (secure boot, etc.) |
| **SDK V2.6.0 + Bootloader v3.0.3** | `Y:\Flagchip\FC7300\FC7300 SDK + Bootloader\` | Firmware: drivers, examples, IAR project; bootloader (flashing) |
| **SDK Quick Start / SDK User Guide V0.2 / IDE Guide V2.0** | `…\SDK_V2_6_0\`, `FC7300 SDK User Guide and IDE Guide\` | SDK onboarding, build, IDE (FCIAR) |
| **EVB / demo boards** | `Y:\Flagchip\FC7300\EVB\` + locally in `hardware\pdf\fc7300\` | Schematics (JL V2.0, YT V1.0), layout, 3D, User Manual, Hardware Design Guideline V0.3 |
| **FC7300 rev. C (F4MDD/F4MDS T1C)** | `Y:\Flagchip\FC7300\FC7300 rev. C\` | F4MDD/F4MDS (T1C) variants: datasheets, RM V0.3, comparisons with Infineon TC2x/TC3x |
| **FC7300F8MDQ** | `Y:\Flagchip\FC7300\FC7300F8MDQ\` | F8MDQ variant: datasheet V0.3, RM V0.4, errata V0.2.2 |
| **SafetyDemo** | `Y:\Flagchip\FC7300\SafetyDemo\` | Safety Manual V0.4.4 + safety libraries |
| **SCH_PCB_Lib** | `Y:\Flagchip\FC7300\SCH_PCB_Lib\` | CAD libraries: BGA320 footprint, symbols (Altium/Cadence), minimum system |
| **eFTU -_ GMT** | `Y:\Flagchip\FC7300\eFTU -_ GMT\` | EFTU presentation (EN/CN) |

## Typical lookups → where to look

| Lookup | Document / location |
| :--- | :--- |
| Function of pin X / BGA ball / MUX modes | `Pinout_V1.3.xlsx` (sheets `Pinout_FC7300F8MDT`, `BGA_mapping`) |
| Power V15/V25/V11, **V15_CFG**, **V15_BASE_DRIVER**, NPN mode, **V15_MCU** | AN0001 V0.7 p3/p14 · RM V2.3 p189, p329–330 · DS A4 §3.8 · locally: [`power.md`](../schematics/power.md), section «V15 Core Supply Configuration» |
| Abs. max / operating ranges, LVD/HVD, IDD currents | DS A4, Tables 2–9 |
| Clocking, PLL, 24/32 MHz crystals | `FC7300 Clocking Diagram_V1.3.pdf` + RM (Clocking chapter) |
| FLEXCAN / CAN FD / base driver / wake-up | RM (FLEXCAN chapter) + demo schematics (transceivers) |
| 1000Base-T1 / Ethernet MAC / RGMII | RM (ETH chapter) + demo schematics (T1 PHY sheets) |
| Boot / bootloader / flashing / ISP | `FC7300_BootLoader` + RM (Boot chapter); ISP — pin PTD21 (AN0001 p14) |
| SDK / drivers / examples / IAR build | `FC7300 SDK V2.6.0` + Quick Start + SDK User Guide |
| Errata / known issues | `FC7300 Errata Sheet_V4.5-1.pdf` |
| Demo board schematic / EVB power / V15_MCU | `EVB\` (local copies — `hardware\pdf\fc7300\`), sheet `02A_FC7300_PWR` |
| Connection to an SBC (ArmSoM, etc.) | `AN0002 SBC适配分析` + locally: `hardware\schematics\` (40-pin-*, spi-wiring-*) |
| BGA320 footprint / symbols / minimum system | `SCH_PCB_Lib\` |
| Security / safety | `Security User Guide`, `SafetyDemo\` |
| Variant comparison (F4MDD/F4MDS/F8MDQ vs TC2x/TC3x) | `FC7300 rev. C\` (xlsx comparisons), `FC7300F8MDQ\` |

## Local copies in the repository

| File | Source |
| :--- | :--- |
| `FC7300_Demo_Schematic_JL_V2.0.pdf`, `FC7300_Demo_V1.0_Schematic_YT.pdf`, `FC7300_Demo_Board_3D_Top.jpg` | `EVB\` (demo board schematics) |
| `..\pinout\FC7300F8MDT Pinout_V1.3.xlsx` | `Y:\Flagchip\FC7300` (root) |
| `..\pinout\fc7300-320-pin-a1.xlsx` | local pinout extraction for the shield (see `pinout-rules-xls.md`) |
| `..\schematics\fc7300-hat-pinout.md`, `power.md` (V15 section) | analyses based on the pinout/documentation |

> ⚠️ Versions: for a specific task, always use the **newest** version of the
> document from the list above (e.g. RM V2.3 > V2.2; AN0001 V0.7 > EVB V0.3;
> Errata V4.5-1 > V3.4).
