# 40-pin Sige5 SPI interfaces

<img width="1434" height="719" alt="image" src="https://github.com/user-attachments/assets/ca39d058-0bdc-4a0b-8b8d-bd94b41f5e81" />

## Selected FC7300 Stage-2 transport (reference SBC): **SPI4 (M0)**

The Sige5 is the reference SBC (see `README.md`, Stage 2). For the FC7300
shield the transport is the same **40-pin positions 19/21/23/24** as on the
Sige7 SPI0_M2 — on the Sige5 these positions are the **SPI4_M0** instance.
The shield-side controller is **FCSPI0 (ALT4)** (the only FCSPI working in
Standby, PD0 domain):

| 40-pin | GPIO | Signal | FC7300 (FCSPI0, ALT4) | BGA / Pad |
| :---: | :---: | :--- | :--- | :--- |
| 19 | 1_B2 | SPI4_MOSI_M0 | FCSPI0_SOUT | A2 / PTF23 |
| 21 | 1_B1 | SPI4_MISO_M0 | FCSPI0_SIN | C2 / PTG22 |
| 23 | 1_B3 | SPI4_CLK_M0 | FCSPI0_SCK | F5 / PTG23 |
| 24 | 1_B4 | SPI4_CSN0_M0 | FCSPI0_PCS0 | B1 / PTG21 |

Fixed 2026-11-29 (owner decision).

### SPI4
| Pin | GPIO | Name     |
|-----|------|------------|
| 19  |  1_B2   | SPI4_MOSI_M0   |
| 21  | 1_B1    | SPI4_MISO_M0   |
| 23  |  1_B3   | SPI4_CLK_M0   |
| 24  |  1_B4   | SPI4_CSN0_M0   |

## I2C — reserved (optional EEPROM)

40-pin positions 3/5 carry a complete I2C bus — **I2C5_M0**
(GPIO3_B4 SDA / GPIO3_B3 SCL). Reserved for an optional small EEPROM holding
the board serial number and revision, to be read by the SBC when needed
(same 40-pin positions as on the Sige7).

| 40-pin | GPIO | Signal       |
| :---: | :---: | :--- |
| 3 | 3_B4 | I2C5_SDA_M0 |
| 5 | 3_B3 | I2C5_SCL_M0 |
