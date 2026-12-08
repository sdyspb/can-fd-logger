# CAN / CAN FD Automotive Logger

Automotive CAN / CAN FD logger built on a single-board computer running Armbian.

![CAN FD logger — multi-lock PD enclosure](images/can-fd-logger-multilock-pd-2026-12-08.png)

## Overview

A standalone in-vehicle device that records raw CAN and CAN FD frames
with hardware timestamps to internal storage for diagnostics,
debugging, and reverse engineering.

## Hardware

- Compute (SBC): [ArmSom Sige7](https://docs.armsom.org/armsom-sige7) — Rockchip RK3588 (ARM64), 8 GB RAM, 2× 2.5 GbE, 40-pin expansion header
- CAN interface: custom **FC7300 CAN FD HAT** around the Flagchip **FC7300F8MDT** (BGA320) — 8 CAN FD channels (1 wake-up + 7 standard), 1000Base-T1 Ethernet, galvanic isolation
- System controller: always-on **RP2040** MCU for power sequencing, ignition monitoring and battery management
- Storage: eMMC and single M.2 NVME / M.2 SATA or RAID-10 array for data reliability
- RTC
- GNSS
- 4G / 5G / LTE modem
- Display
- Power: 12 V automotive input with load-dump protection and a LiFePO4 backup battery (UPS, internal or external)

> Hardware details, schematics and the specifications live in [`hardware/`](hardware/README.md).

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
