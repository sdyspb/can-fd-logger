# CAN / CAN FD Automotive Logger

Automotive CAN / CAN FD logger built on a single-board computer running Armbian.

![CAN FD logger — multi-lock PD enclosure](images/can-fd-logger-multilock-pd-2026-12-08.png)

## Overview

A standalone in-vehicle device that records raw CAN and CAN FD frames
with hardware timestamps to internal storage for diagnostics,
debugging, and reverse engineering.

## Hardware

- Compute (SBC): **ArmSom Sige5** (RK3576) — primary; **ArmSom Sige7** (RK3588) — backup; Armbian (Linux)
- CAN interface: custom **FC7300 CAN-FD Shield Rev1.0** around the Flagchip **FC7300F8MDT** (BGA320) — 8 CAN FD channels (1 wake-up + 7 standard), 1000Base-T1 Ethernet, TE Multilock connectors
- System controller: always-on **RP2040** MCU — ignition monitoring, power sequencing, battery management (planned)
- Storage: SBC eMMC + M.2 NVMe/SATA (RAID-10 option) as the main storage; shield buffer — microSD slot + 64 GB SD NAND (autonomous logging while the SBC is off)
- Power: 12 V automotive input — eFuse protection (TPS26600, 38 V OVP, auto-retry) + USB-C PD 12 V (CH221K), ORing to the combined rail; LiFePO4 backup battery (UPS, planned)
- Options: GNSS, 4G/5G modem, display

> Hardware details, schematics and the specifications live in [`hardware/`](hardware/README.md).
> Solutions: [CAN-FD Shield Rev1.0](hardware/shield-rev1.0-spec.md) · [SBC + Shield assembly](hardware/sbc-shield-rev1.0-spec.md) · [BOM](hardware/bom/can-fd-logger-rev1.0-specification.xlsx)

## CANFD Shield PCB structure

![CANFD Shield PCB structure](hardware/schematics/can-fd-logger-rev1.0.svg)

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
│   └── schematics/            # FC7300 HAT (block diagram SVG), power, SBC SPI, wake-up, storage, RP2040
│
├── images/                    # enclosure renders
│
└── mechanical/                # 3D models: file table with links to GitHub Releases (the models live in releases)
```

## Status

Work in progress.
