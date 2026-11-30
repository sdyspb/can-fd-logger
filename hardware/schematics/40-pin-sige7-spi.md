# 40-pin Sige7 SPI interfaces

<img width="2653" height="1059" alt="image" src="https://github.com/user-attachments/assets/1ee9fb85-f34e-448c-a4c9-8f7e9db84f06" />

## Selected FC7300 Stage-2 transport: **SPI0 (M2)**

The FC7300 shield (Stage 2) is wired to **SPI0_M2** on the 40-pin header — the
complete signal set (MISO / MOSI / CLK / CS0 / CS1). The shield-side controller
is **FCSPI0 (ALT4)** — the only FCSPI instance working in Standby (PD0 domain):

| 40-pin | GPIO | Signal | FC7300 (FCSPI0, ALT4) | BGA / Pad |
| :---: | :---: | :--- | :--- | :--- |
| 19 | 1_B2 | SPI0_MOSI_M2 | FCSPI0_SOUT | A2 / PTF23 |
| 21 | 1_B1 | SPI0_MISO_M2 | FCSPI0_SIN | C2 / PTG22 |
| 23 | 1_B3 | SPI0_CLK_M2 | FCSPI0_SCK | F5 / PTG23 |
| 24 | 1_B4 | SPI0_CS0_M2 | FCSPI0_PCS0 | B1 / PTG21 |
| 26 | 1_B5 | SPI0_CS1_M2 | — (spare CS) | — |

Fixed 2026-11-29 (owner decision).

### SPI0
| Pin | GPIO | Name     |
|-----|------|------------|
| 19  |  1_B2   | SPI0_MOSI_M2   |
| 21  | 1_B1    | SPI0_MISO_M2   |
| 23  |  1_B3   | SPI0_CLK_M2   |
| 24  |  1_B4   | SPI0_CS0_M2   |
| 26  |  1_B5   | SPI0_CS1_M2   |

### SPI1

| Pin | GPIO | Name       |
|-----|------|--------------|
| 11  | 3-C1 | SPI1_CLK_M1  |
| 13  | 3-C0 | SPI1_MOSI_M1         |
| 15  | 3-B7 | SPI1_MISO_M1         |
| 32  | 3-C2 | SPI1_CS0_M1     |
| 7  | 3-C3 | SPI1_CS1_M1     |

### SPI3

| Pin | GPIO | Name       |
|-----|------|--------------|
| 18  | 4-C4 | SPI3_MISO    |
| 16  | 3-A4 | SPI4_CS1     |
| 27  | 4-C6 | SPI3_CLK_M0  |
| 28  | 4-C5 | SPI3_MOSI    |

## I2C — reserved (optional EEPROM)

40-pin positions 3/5 carry a complete I2C bus — **I2C7_M3**
(GPIO4_B3 SDA / GPIO4_B2 SCL). Reserved for an optional small EEPROM holding
the board serial number and revision, to be read by the SBC when needed.
The FC7300 shield carries **no** on-board EEPROM in this revision
(owner decision 2026-11-30).

| 40-pin | GPIO | Signal       |
| :---: | :---: | :--- |
| 3 | 4_B3 | I2C7_SDA_M3 |
| 5 | 4_B2 | I2C7_SCL_M3 |
