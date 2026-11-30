# 40-pin Sige5 SPI interfaces

<img width="1434" height="719" alt="image" src="https://github.com/user-attachments/assets/ca39d058-0bdc-4a0b-8b8d-bd94b41f5e81" />

> **Sige5 = RK3576** (the Sige7 is an RK3588 — different SoC, different 40-pin wiring).
> **Primary SBC: Sige5; Sige7 — backup** (owner decision 2026-11-30).
> 40-pin map verified against the V1.3 schematic
> (`hardware/pdf/sbc/armsom-sige5-1v3_Sch.pdf`) and the ArmSoM documentation.
> 40-pin positions 11/13/15/26/32 are **NC** on the Sige5.

## Selected FC7300 Stage-2 transport: **SPI4 (M0)**

For the FC7300 shield the transport uses the same **40-pin positions 19/21/23/24**
as on the Sige7 SPI0_M2 — on the Sige5 these positions are the **SPI4_M0**
instance. The shield-side controller is **FCSPI0 (ALT4)** (the only FCSPI
working in Standby, PD0 domain):

| 40-pin | GPIO | Signal | FC7300 (FCSPI0, ALT4) | BGA / Pad |
| :---: | :---: | :--- | :--- | :--- |
| 19 | 4_C5 | SPI4_MOSI_M0 | FCSPI0_SOUT | A2 / PTF23 |
| 21 | 4_C6 | SPI4_MISO_M0 | FCSPI0_SIN | C2 / PTG22 |
| 23 | 4_C7 | SPI4_CLK_M0 | FCSPI0_SCK | F5 / PTG23 |
| 24 | 4_C4 | SPI4_CSN0_M0 | FCSPI0_PCS0 | B1 / PTG21 |

Fixed 2026-11-29 (owner decision). GPIO labels corrected 2026-11-30 per the
V1.3 schematic (previously copied from the Sige7: 1_B2/1_B1/1_B3/1_B4 — wrong
for the RK3576; the 40-pin positions and the SPI4_M0 signals were always
correct, so the transport decision is unchanged).

### SPI4
| Pin | GPIO | Name     |
|-----|------|------------|
| 19  |  4_C5   | SPI4_MOSI_M0   |
| 21  |  4_C6   | SPI4_MISO_M0   |
| 23  |  4_C7   | SPI4_CLK_M0   |
| 24  |  4_C4   | SPI4_CSN0_M0   |

## I2C — reserved (optional EEPROM)

40-pin positions 3/5 carry a complete I2C bus — **I2C4_M3**
(GPIO3_B7 SDA / GPIO3_C0 SCL). Reserved for an optional small EEPROM holding
the board serial number and revision, to be read by the SBC when needed
(same 40-pin positions as on the Sige7, where the bus is I2C7_M3).

> **Note (V1.3 schematic, sheet `Audio_40PIN`):** the I2C4_M3 lines are routed
> to the 40-pin header **or** the MIPI CSI3 camera connector ("CHOOSE ONE") —
> the optional EEPROM on 3/5 requires the 40-pin routing option.

| 40-pin | GPIO | Signal       |
| :---: | :---: | :--- |
| 3 | 3_B7 | I2C4_SDA_M3 |
| 5 | 3_C0 | I2C4_SCL_M3 |

## Wakeup line (SBC side, for reference)

40-pin pin 10 = **GPIO0_D5 / UART0_RX_M0** — PMUIO domain (the whole GPIO0
bank of the RK3576 is PMUIO, deep-sleep wake-capable). The same physical
position as on the Sige7 (there: GPIO0_B6 / UART2_RX_M0). Details in
[`can-wakeup.md`](can-wakeup.md).
