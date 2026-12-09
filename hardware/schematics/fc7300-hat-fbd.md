# FC7300 Shield — Interface Connection Diagram (FC7300F8MDT)

The diagram below shows the **current FC7300 shield (FBD) schematic**: the
interfaces carried out on the shield and how they are connected to the
**Flagchip FC7300F8MDT** controller (BGA320):

- **8 × CAN FD** — CAN0 (PTE21/PTE22) is the wakeup-capable channel; CAN1–CAN7 are standard channels;
- **1 × RGMII** — 1000Base-T Ethernet, with SMI (MDC/MDIO) PHY management;
- **NOR Flash on FCSPI2** — CS / MISO / CLK / MOSI;
- **I2C1** — SDA (V4/PTB5) free, SCL pad not available in this revision (V5 = PHY interrupt), no on-board device;
- **UART1** — debug console (TX/RX);
- **FCSPI0 (ALT4)** — Stage-2 SBC transport (CS / SCK / MISO / MOSI);
- **JTAG/SWD** — debug port (CLK / DIO / TDI / TDO);
- **System control lines** — RESET_b, ISP_EN_B, NMI_b.

```mermaid
graph LR
    %% Component styling
    classDef mcu fill:#1a365d,stroke:#0f172a,stroke-width:3px,color:#ffffff;
    classDef can fill:#d97706,stroke:#7c2d12,stroke-width:1px,color:#ffffff;
    classDef eth fill:#059669,stroke:#064e3b,stroke-width:1px,color:#ffffff;
    classDef debug fill:#dc2626,stroke:#7f1d1d,stroke-width:1px,color:#ffffff;
    classDef peri fill:#4f46e5,stroke:#1e1b4b,stroke-width:1px,color:#ffffff;

    %% -------------------------------------------------------------
    %% CANFD INTERFACES
    %% -------------------------------------------------------------
    subgraph CANFD_Stack [CANFD stack]
        CAN_W[CAN0 Wakeup<br>PTE21 / PTE22]:::can
        CAN1[CAN1FD<br>PTE6 / PTE2]:::can
        CAN2[CAN2FD<br>PTD16 / PTD15]:::can
        CAN3[CAN3FD<br>PTA31 / PTB18]:::can
        CAN4[CAN4FD<br>PTC8 / PTB17]:::can
        CAN5[CAN5FD<br>PTC13 / PTC12]:::can
        CAN6[CAN6FD<br>PTC19 / PTC24]:::can
        CAN7[CAN7FD<br>PTD25 / PTB10]:::can
    end

    %% -------------------------------------------------------------
    %% ETHERNET INTERFACE
    %% -------------------------------------------------------------
    subgraph ETH_Stack [RGMII Ethernet]
        RGMII_TX[RGMII TX lines<br>PTC2, PTD7, PTD6, PTD5<br>TX_EN: PTD12, TX_CLK: PTD11]:::eth
        SMI_MGMT[SMI PHY control<br>MDC: PTE8, MDIO: PTB4]:::eth
        RGMII_RX[RGMII RX lines<br>PTC1, PTC0, PTD9, PTC15<br>RX_DV: PTD8, RX_CLK: PTD10]:::eth
    end

    %% -------------------------------------------------------------
    %% MAIN CONTROLLER
    %% -------------------------------------------------------------
    MCU[Flagchip Semiconductor<br>FC7300F8MDT<br>BGA320 package]:::mcu

    %% -------------------------------------------------------------
    %% BOARD PERIPHERALS
    %% -------------------------------------------------------------
    subgraph PERI_Stack [Board peripherals]
        SPI_FLASH[NOR Flash SPI2<br>L3: PTE11 CS / L2: PTE10 MISO<br>M1: PTE13 CLK / M2: PTA25 MOSI]:::peri
        I2C1_RSV["I2C1 — reserved, no on-board EEPROM in this revision<br>V4: PTB5 SDA (free) / V5: PTB30 → PHY INTB"]:::peri
        UART_CONS[UART1 console<br>D2: PTA18 TX / D3: PTA19 RX]:::peri
        SBC_SPI["SBC transport (Stage 2) FCSPI0 ALT4<br>B1: PTG21 CS / F5: PTG23 SCK<br>C2: PTG22 MISO / A2: PTF23 MOSI"]:::peri
    end

    %% -------------------------------------------------------------
    %% DEBUG, PROGRAMMING AND CONTROL
    %% -------------------------------------------------------------
    subgraph DEBUG_Stack [Debug and system control]
        DEBUG_PORT[JTAG / SWD port<br>E7: PTC4 CLK / B4: PTA4 DIO<br>C6: PTC5 TDI / F8: PTA10 TDO]:::debug
        SYS_CTRL[Control lines<br>B5: RESET_b / H16: PTD21 ISP_EN_B<br>B6: PTA11 NMI_b]:::debug
    end

    %% -------------------------------------------------------------
    %% UNDIRECTED EDGES FOR LAYOUT
    %% -------------------------------------------------------------
    ETH_Stack --- MCU
    MCU --- PERI_Stack

    CAN_W --- MCU
    CAN1 --- MCU
    CAN2 --- MCU
    CAN3 --- MCU
    CAN4 --- MCU
    CAN5 --- MCU
    CAN6 --- MCU
    CAN7 --- MCU

    MCU --- DEBUG_PORT
    MCU --- SYS_CTRL
```
