# CAN / CAN FD Automotive Logger

Automotive CAN / CAN FD logger built on a single-board computer running Armbian.

![CAN FD logger — Sige assembly (black & white render)](images/can-fd-logger-sige-bw-2026-12-09.png)

## Overview

A standalone in-vehicle device that records raw CAN and CAN FD frames
with hardware timestamps to internal storage for diagnostics,
debugging, and reverse engineering.

## Hardware

The logger combines a custom **CAN-FD Shield Rev1.0** (Flagchip FC7300 — 8× CAN FD, 1000Base-T Ethernet,
on-board buffering) with an **ArmSoM SBC** running Armbian (Linux): the shield provides the CAN
interface and autonomous logging, the SBC provides compute, main storage and host connectivity.

### Key features

- **8× CAN FD** — 1× wake-up (CAN0) + 7× standard, TJA1043/TJA1042 transceivers, 2× TE Multilock connectors, ESD-protected lines
- **Ethernet** — 1000Base-T (standard, RJ45) on the shield; 1000Base-T1 (single pair) — option via PHY replacement
- **Autonomous buffering** — 64 GB SD NAND + microSD slot on the shield: logging continues while the SBC is off; NOR Flash (firmware) + I2C EEPROM (serial number / revision)
- **12 V automotive power** — eFuse input protection (38 V OVP, auto-retry) + USB-C PD 12 V sink, ORing; 40-pin 5 V/3.3 V protection (overload & reverse current); LiFePO4 UPS (planned)
- **SBC** — ArmSoM Sige5 (RK3576, primary) / Sige7 (RK3588, backup); eMMC + M.2 NVMe/SATA main storage (RAID-10 option)
- **SBC ↔ shield link** — 40-pin header: SPI transport, CAN-bus wake-up from deep sleep, voltage/current monitoring, 5× PWM/IRQ
- **On-board controls** — 4 user buttons (reset / ISP / NMI / user), 3 status LEDs, JTAG/SWD debug
- **Options** — GNSS, 4G/5G modem, display; always-on RP2040 system controller (planned)

### Quick specs

| | CAN-FD Shield Rev1.0 | Logger device (SBC + shield) |
| :--- | :--- | :--- |
| Controller / SoC | Flagchip FC7300F8MDT (BGA320) | ArmSoM Sige5 (RK3576) primary / Sige7 (RK3588) backup — Armbian (Linux) |
| CAN FD | 8× channels (1× wake-up + 7× standard) | via the shield |
| Ethernet | 1000Base-T (RJ45); T1 (single pair) — option via PHY replacement | + SBC onboard Ethernet |
| Storage | 64 GB SD NAND + microSD + NOR Flash + EEPROM | eMMC + M.2 NVMe/SATA (RAID-10 option) |
| Power | 12 V: eFuse + USB-C PD 12 V, ORing; 40-pin 5 V/3.3 V protection; UPS (planned) | 12 V automotive input + LiFePO4 UPS (planned) |
| Controls / extras | 4 user buttons, 3 status LEDs, JTAG/SWD | GNSS, 4G/5G modem, display (options) |

> Full documentation: [shield specification](hardware/shield-rev1.0-spec.md) · [SBC + shield assembly](hardware/sbc-shield-rev1.0-spec.md) · [BOM](hardware/bom/can-fd-logger-rev1.0-specification.xlsx) — details and schematics in [`hardware/`](hardware/README.md).

## CANFD Shield PCB structure

![CANFD Shield PCB structure](hardware/schematics/can-fd-logger-rev1.0.svg)

Full Rev1.0 board files: [schematic (PDF)](hardware/schematics/can-fd-logger-sch-rev1.0.pdf) · [netlist (EDIF)](hardware/schematics/can-fd-logger-pcb.edn)

## Repository layout

```structure
can-fd-logger/
├── README.md
├── LICENSE
│
├── hardware/
│   ├── README.md              # hardware index
│   ├── specifications.md      # components and modules (selection notes, sources)
│   ├── shield-rev1.0-spec.md  # CAN-FD Shield Rev1.0 specification
│   ├── sbc-shield-rev1.0-spec.md  # SBC + shield assembly specification
│   ├── bom/                   # bill of materials (xlsx specification, GOST format)
│   ├── pdf/                   # reference PDFs (SBC boards, FC7300 demo boards, components)
│   └── schematics/            # Rev1.0 schematic (PDF) + netlist (EDIF), FC7300 HAT (block diagram SVG), power, SBC SPI, wake-up, storage, RP2040
│
├── images/                    # enclosure renders
│
└── mechanical/                # 3D models: file table with links to GitHub Releases (the models live in releases)
```

## Status

Work in progress.
