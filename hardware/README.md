# Hardware

Hardware design files, component selection, and assembly references for the CAN Logger.

## Contents

| File / Dir       | Description                                      |
|------------------|--------------------------------------------------|
| `specifications.md` | Specifications: components and modules, selection notes and sources |
| `shield-rev1.0-spec.md` | [CAN-FD Shield Rev1.0](shield-rev1.0-spec.md) — the shield-only solution |
| `sbc-shield-rev1.0-spec.md` | [SBC + Shield Rev1.0 assembly](sbc-shield-rev1.0-spec.md) — the device-level solution |
| `bom/`          | Bill of materials: [can-fd-logger-rev1.0-specification.xlsx](bom/can-fd-logger-rev1.0-specification.xlsx) — [BOM processing guide](bom/README.md) |
| `schematics/`    | Schematics and wiring: [Rev1.0 full schematic (PDF)](schematics/can-fd-logger-sch-rev1.0.pdf), [Rev1.0 netlist (EDIF)](schematics/can-fd-logger-pcb.edn), [FC7300 HAT](schematics/fc7300-hat-fbd.md), [pinout](schematics/fc7300-hat-pinout.md), [power](schematics/power.md), [SBC SPI](schematics/40-pin-sige7-spi.md), [wake-up](schematics/can-wakeup.md), [RP2040 controller](schematics/system_controller.md) — [index](schematics/README.md) |
| `pdf/`           | Reference PDFs (SBC boards, FC7300 demo boards, transceivers) |

## Modules

| Module            | Role                                              |
|-------------------|---------------------------------------------------|
| SBC               | [ArmSom Sige7](https://docs.armsom.org/armsom-sige7) — RK3588, ARM64 (Armbian) |
| CAN HAT           | Custom 8-CH CAN FD HAT around FC7300F8MDT (BGA320), galvanic isolation |
| System controller | RP2040 — always-on power sequencing and battery management |
| Storage           | eMMC + M.2 NVMe / SATA, optional RAID-10          |
| RTC               | On-board / LK8563S, I2C                          |
| GNSS              | Position and time source                          |
| Cellular          | 4G / 5G / LTE modem                               |
| Power             | 12V automotive input, load-dump protection, LiFePO4 UPS |

## Notes

- Reference schematics and board PDFs are stored under `pdf/`.

## Specification format (`bom/`)

- Row 1: a merged full-width title `CAN-FD-LOGGER Rev1.0 Specification`.
- Columns: `Ref Designator`, `QTY`, `Value`, `Part Number`.
- Rows sorted by component type (reference designator prefix: C, CR, D, FB, J, L,
  P, Q, R, SW, U, X) — one type per group, types are not mixed;
  within a type — grouped by package size (extracted from the part number),
  groups ascending; within a size group — sorted by `Value` ascending (numeric).
- DNP parts are listed in a separate `DNP` table at the bottom (same columns);
  the section is kept in the file even when empty.
- Thin borders on all sides, font: GOST type B.
- The FC7300 CAN FD HAT provides 8 channels: 1 wake-up (`FLEXCAN0`) + 7 standard, plus 1000Base-T Ethernet (RGMII).
