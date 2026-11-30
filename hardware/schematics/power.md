# Power Supply

The system is powered from a single **12 V DC source** delivered through the onboard **USB Type-C PD controller** of the ArmSom Sige7. A **backup battery** is provided to keep the CAN FD controllers and the host alive during main power loss.

### Primary Power Input

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Input voltage | **12 V DC** | Via Type-C PD (Power Delivery) negotiation |
| Connector | USB Type-C | Must support PD profile ≥ 12 V |
| PD controller | Onboard Sige7 | Handles voltage/current negotiation |
| Max input current | TBD | Depends on PD source and Sige7 limits |

> **Note:** Ensure the Type-C PD source can supply enough current for the Sige7 plus all four CAN FD shields. A 12 V / 3 A (36 W) PD source is recommended as a minimum.

### USB PD Receiver (CH221K)

USB Type-C PD negotiation is performed by a **WCH CH221K** (USB PD 3.0 protocol receiver, up to 100 W, SOT23-6). Datasheet: `hardware/pdf/chrg-pd/ch224a-C42459160.pdf` (V2.0; covers the CH224Q/A/K/D + CH221K family, replaces the old `ch224.pdf`).

Configuration (owner decision 2026-11-30): **single-resistor (hardware) mode only** — the CH221K (unlike the CH224A) has **no I2C interface** and no DP/DM pins; the requested voltage is fixed by Rset, **no FC7300 pins are required**.

| Item | Value |
| :--- | :--- |
| Requested voltage | **12 V** |
| **Rset** (CFG, pin 6 → GND) | **47 kΩ (1 %)** (CH221K table, DS p. 11: 10 kΩ = 5 V, 20 kΩ = 9 V, **47 kΩ = 12 V**, 100 kΩ = 15 V, 200 kΩ = 20 V) |
| VDD (pin 1) | 1 kΩ series from VBUS + external 1 µF; internal LDO 3.3 V (VLDOK 3.0…3.6 V, ≤ 30 mA) |
| CC1/CC2 (pins 4/5) | Standard 5.1 kΩ Rd to GND (Type-C sink) |
| PG (pin 3) | Power-Good, open-drain active low — optionally to an FC7300 GPIO with a 3.3 V pull-up (PG max 13.5 V); NC if not used |

Absolute maximum (DS §8.1.2): VDD −0.5…5.8 V, CC1/CC2 −0.5…8 V, PG −0.5…13.5 V, CFG ≤ VDD + 0.5 V, −40…105 °C, 250 mW.

> **Note (vs CH224A):** no I2C on the CH221K — the FCIIC0 pads **PTA2/PTA3 are not used and remain free**; FCIIC0 is still brought out on PTE19/PTE20 for the 40-pin UPS I2C (`fc7300-hat-pinout.md` §5.1).

### Primary Input Protection (TPS26602 eFuse)

The main power input (9–18 V automotive range) is protected by a **TI TPS26602** (60 V, 2 A industrial eFuse, auto-retry fault response, fixed 38 V OVP clamp). Datasheet: `hardware/pdf/prot/TPS26600PWPR-C544399.pdf` (SLVSDG2G, TPS2660x family).

Design requirements:

| Parameter | Value |
| :--- | :--- |
| Input voltage range | 9…18 V |
| Current limit | 1.65 A (selected 1.64 A) |
| UVLO setpoint | 8 V (below 9 V minimum) |
| OVP setpoint | 24 V (above 18 V maximum, below the 38 V clamp) |
| Current monitor | FC7300 ADC on **PTA7** (ADC2_SE11), 3.3 V full scale, up to 2 A |
| Voltage monitor | FC7300 ADC on **PTA6** (ADC2_SE13), divider 1/9.55, 5–20 V input → 0.52–2.09 V |

Calculated resistor values (1 % series):

| Resistor | Connection | Value | Result |
| :--- | :--- | :--- | :--- |
| **R1** | IN → UVLO | **511 kΩ** | V_UV ≈ 7.9 V (worst case 8.15 V < 9 V) |
| **R2** | UVLO → OVP | **60.4 kΩ** | — |
| **R3** | OVP → RTN | **30.1 kΩ** | V_OV ≈ 23.8 V (worst case 23.4 V > 18 V) |
| **R_ILIM** | ILIM → RTN | **7.31 kΩ** | I_LIM = 12 kΩ / 7.31 kΩ = 1.64 A (spec ±5 %: 1.56…1.72 A) |
| **R_IMON** | IMON → RTN (to ADC) | **18 kΩ** | at 2 A: 2.82 V typ / 3.06 V (max gain) ≤ 3.3 V |

Formulas (datasheet eq. 9–13):

- `R_ILIM = 12 kΩ / I_LIM`
- `V_UV = V_UVLOR · (R2+R3)/(R1+R2+R3)`; `V_OV = V_OVPR · (R1+R2+R3)/R3`; pin thresholds `V_UVLOR = V_OVPR = 1.19 V` (min 1.175 / 1.17, max 1.225 / 1.225)
- `V_IMON = I_OUT · GAIN_IMON · R_IMON`; GAIN = 72 / 78.28 (typ) / 85 µA/A over 0.1…2 A
- Power-fail detection: `V_PFAIL = 0.925 · V_UV`

ADC conversion: `I = V_ADC / (78.28 µA/A × 18 kΩ) ≈ 0.71 · V_ADC [A]`; full 3.3 V ≈ 2.34 A (typ gain). Offset at I < 50 mA ≈ 36 mV (2 µA × 18 kΩ).

Checks:

- Divider string current at 9 V: ≈ 15 µA ≥ 4 µA (20× the 100 nA UVLO/OVP pin leakage)
- R_ILIM = 7.31 kΩ ≥ 5.36 kΩ (the 2.35 A maximum-current limit) — OK
- IMON linear range: min(V_IN − 1.5, 4 V) = 4 V > 3.06 V at 9 V input — OK

Supporting components (TI typical application, fig. 50):

- R_FLT (FLT → RTN) = 100 kΩ, C_IN = 1 µF, C_dVdT = 2.2 µF, C_OUT = 2.2 mF
- MODE → RTN (TPS26602: circuit-breaker with auto-retry)
- IMON: **no bypass capacitor** (keeps monitoring delay low); add a series **100 kΩ** between IMON and the ADC input (limits current through the ADC ESD structures under reverse-polarity fault)

**IMON to FC7300 ADC — pin and input network (2026-11-30, owner-confirmed):**

- **PTA7** (BGA M20 / LQFP 103), DEFAULT function = **ADC2_SE11**; `PORT_PCR` MUX = DEFAULT. Pin allocation recorded in the common table `fc7300-hat-pinout.md` §1 (since 2026-11-30). Alternatives (not selected): PTC30 (L20), PTC29 (M16), PTC9 (M15), PTA17 (K18) — free ADC2_SE pads; PTA6 (L18) has been assigned to the 5 V converter input monitor (VIN_ADC, below).
- Input network at PTA7: **100 kΩ series** (IMON side, per TI DS §9.3.5.4) + **100 nF to GND at the ADC input** (10 nF for a faster response). The cap sits on the PTA7 side of the series resistor, not at the IMON pin → the "no bypass capacitor on IMON" requirement is preserved. RC ≈ 18 kΩ × 100 nF ≈ 1.8 ms (10 nF ≈ 180 µs) — acceptable for eFuse current monitoring. The cap also provides the low-impedance sampling node assumed by the FC7300 ADC spec (source ≈ 100 Ω + 100 nF, DS note 1).
- Analog power (prerequisite for any FC7300 ADC use): VDDA / VREFH / VSSA / VREFL (pins H9/H8/J8/K8, N11/N12/N13/M13) from the **3.3 V rail**; all analog supplies shorted on the PCB (DS notes 3/4); VREFH = VDDA = 3.3 V → full scale 3.3 V. At I_LIM = 1.65 A: V_IMON ≈ 2.38 V typ / 2.52 V max (≤ 3.3 V, comfortable margin; the DS note-3 dead zone near VREFH is not reached in normal operation).
- Reference: TPS26602 **RTN = shield GND = VSSA** (common ground).
- Full analysis: `02-analysis/2026-11-30-pta7-imon-adc.md`.
- **RTN must not be shorted to GND** — this disables the internal reverse-polarity protection and permanently damages the device on a reverse-input event

**5 V converter input voltage monitor (PTA6) (owner decision 2026-12-01):**

Measured point: input of the 5 V buck (12 V → 5 V), **after the TPS26602 eFuse** (automotive 9–18 V, range up to 20 V).

- **PTA6** (BGA L18), DEFAULT function = **ADC2_SE13**; `PORT_PCR` MUX = DEFAULT. Free in the FBD; same ADC2 block as PTA7 (IMON). VDDA/VREFH from the 3.3 V rail (full scale 3.3 V) — already provided for IMON. The ADC works in WAIT/STOP (not STANDBY) — monitoring continues in the logger's sleep state.
- Input divider (1 % resistors), total attenuation **K ≈ 0.1046 (1/9.55)**:

| Component | Connection | Value |
| :--- | :--- | :--- |
| **R_V1** | 5 V converter input → node A | **432 kΩ** |
| **R_V2** | Node A → GND | **147 kΩ** |
| **Z1** (zener) | Node A → GND (∥ R_V2) | **5.1 V** (e.g. BZX84C5V1) |
| **R_V3** | Node A → ADC input (series) | **100 kΩ** |
| **R_V4** | ADC input → GND | **147 kΩ** |
| **C_V** | ADC input → GND | **10 nF** |

- The zener is **off in the normal range**: node A reaches 5.0 V only at ≈ 28.4 V input (at 20 V: node A ≈ 3.52 V) — the 5–20 V range is fully linear.
- Overvoltage: Z1 clamps node A at ≈ 5.1 V → ADC input ≈ 3.04 V ≤ 3.3 V ✓. The 100 kΩ/147 kΩ second stage is mandatory — without it the 5.1 V clamp at node A would reach the ADC directly (out of range). Z1 is the **second barrier**; the first one is the eFuse OVP at 24 V.
- Z1 conducts only above ≈ 28.4 V input (≈ 30 µA at a 38 V eFuse hard clamp). A zener conducts below its nominal voltage at microampere currents, so the clamp value is conservative (node A ≤ ~5.1 V → ADC ≤ 3.04 V). A **zener (not a TVS)** is preferred: TVS clamp levels are less predictable at µA currents.
- R_V3 (100 kΩ series) limits the current through the ADC ESD structures under fault (same rationale as the IMON 100 kΩ). The 10 nF cap provides the low-impedance sampling node assumed by the FC7300 ADC spec.
- ADC-input RC ≈ 86 kΩ (Thévenin) × 10 nF ≈ 0.86 ms — acceptable for supply monitoring. Bus load ≈ 524 kΩ (≈ 38 µA at 20 V).
- ADC input voltage: 5 V → **0.52 V**; 12 V → **1.26 V**; 20 V → **2.09 V**; 24 V (eFuse OVP) → **2.51 V**; 38 V (clamped) → ≈ **3.04 V**. 12-bit resolution ≈ 7.7 mV at the input.
- Full analysis: `02-analysis/2026-12-01-pta6-vin-adc.md`.

### Backup Battery

<img width="1410" height="536" alt="image" src="https://github.com/user-attachments/assets/a9b7cd65-26f3-442c-b7eb-eccedd8e6975" />

A **LiFePO4** cell is used as the backup energy storage. LiFePO4 chemistry was chosen for its high cycle life (>3000 cycles), stable discharge voltage, and inherent safety compared to standard Li-ion.

| Parameter | Value |
| :--- | :--- |
| Chemistry | **LiFePO4** (Lithium Iron Phosphate) |
| Model | `LFP12x66x131-10A` |
| Nominal voltage | **3.2 V** |
| Capacity | **10 Ah (10000 mAh)** |
| Energy | **32 Wh** (exceeds the 20 Wh minimum) |
| Discharge current | 5 A continuous / 10 A peak |
| Cell form factor | Pouch |
| Dimensions | 12 × 66 × 131 mm |
| Weight | 0.19 kg |
| Cycle life | > 3000 cycles |
| Product link | [neter.pro — Art. 120636](https://neter.pro/product-120636) |

> **Why this cell?**  
> The single 3.2 V / 10 Ah LiFePO4 cell provides **32 Wh** of usable energy — comfortably above the 20 Wh requirement — while maintaining a very flat discharge curve (~3.2 V nominal). This makes it suitable for powering a boost converter that generates a stable rail for the Sige7 and the CAN FD shields during brownouts or main power loss.

### Backup Power Path (Conceptual)

```mermaid
flowchart LR
    PD["USB Type-C PD Source<br/>12 V DC"] --> ID1["Ideal Diode"]
    ID1 --> NODE((" "))

    PD --> CHG["LiFePO4 Charger<br/>(CC/CV, 3.65 V max)"]
    CHG --> BATT["LiFePO4 Cell<br/>3.2 V / 10 Ah / 32 Wh"]
    BATT --> BOOST["Boost Converter<br/>3.2 V → 5 V / 12 V"]
    BOOST --> ID2["Ideal Diode"]
    ID2 --> NODE
    NODE --> SBC["ArmSom Sige7<br/>(PD Controller)"]
    NODE --> SHIELDS["CAN FD Shields<br/>(VCC_3V3 / VCC_5V)"]

    classDef source fill:#1f6feb,stroke:#0d419d,color:#fff
    classDef storage fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef conv fill:#8957e5,stroke:#6e40c9,color:#fff
    classDef load fill:#bf8700,stroke:#9a6700,color:#fff
    classDef node fill:#24292f,stroke:#24292f,color:#fff
    classDef diode fill:#d73a49,stroke:#a40e26,color:#fff

    class PD source
    class BATT storage
    class CHG,BOOST conv
    class SBC,SHIELDS load
    class NODE node
    class ID1,ID2 diode
```

### FC7300 Shield Power Path

The FC7300 CAN FD shield (8-CH) is powered by three on-board regulators fed directly from the
12 V automotive source (KL30 / KL15). 12 V is also routed **directly** to the CAN transceivers
`VBAT` (no regulator in between — keeps wake-up alive in any SBC sleep state).

> **UPS option:** when main power is lost, the shield's 12 V input can be fed from the **backup
> power path** above (LiFePO4 boost output). In that mode the three shield regulators and the
> CAN `VBAT` stay alive from the battery rail, so the 8 CAN FD channels remain functional during
> a brownout.

| Rail | Regulator | Load on shield |
| :--- | :--- | :--- |
| **5 V / 3 A** | Buck (12 V → 5 V) | CAN transceivers (IO), RGB LED |
| **3.3 V / 3 A** | Buck (12 V → 3.3 V) | 1000Base-T1 Ethernet PHY, NOR Flash and remaining peripheral, **input of the 1.6 V regulator** |
| **1.6 V / 3 A** | Low-noise LDO / Buck (3.3 V → 1.6 V) | FC7300F8MDT core (`uC`) |

```mermaid
flowchart LR
    MAIN["12 V (KL30 / KL15)"] --> REG5["Buck 12V → 5V / 3A"]
    MAIN --> REG33["Buck 12V → 3.3V / 3A"]

    REG5 --> CAN["CAN transceivers<br/>(IO)"]
    REG5 --> RGB["RGB LED"]

    REG33 --> ETH["1000Base-T1<br/>Ethernet PHY"]
    REG33 --> FLASH["NOR Flash"]
    REG33 --> PERI["Other<br/>peripheral"]
    REG33 --> REGLDO["Buck/LDO 3.3V → 1.6V / 3A"]

    REGLDO --> UC["FC7300F8MDT<br/>(uC core)"]

    MAIN -.->|direct, no regulator| VBAT["CAN VBAT<br/>(wake-up)"]

    classDef source fill:#1f6feb,stroke:#0d419d,color:#fff
    classDef conv fill:#8957e5,stroke:#6e40c9,color:#fff
    classDef load fill:#bf8700,stroke:#9a6700,color:#fff
    classDef vbat fill:#2da44e,stroke:#1a7f37,color:#fff

    class MAIN source
    class REG5,REG33,REGLDO conv
    class CAN,RGB,ETH,FLASH,PERI,UC load
    class VBAT vbat
```

> **Notes**
> - The 1.6 V rail is the **V15 core supply** of FC7300F8MDT (pins V15_0…V15_3 on the BGA320),
>   i.e. the **external V15 mode**: `V15_CFG` must be pulled up to VDD_HV_A, and V15 is powered up
>   only after VDD_HV_A reaches 2.3 V (see the **V15 Core Supply Configuration**
>   section below).
>   It is derived from the 3.3 V rail (cascaded regulator) to keep the noise floor low; route the
>   sense lines directly to the uC pins.
> - The 5 V rail powers only the **I/O side** of the CAN transceivers (and the RGB LED); the
>   transceivers' VBAT pin is wired to 12 V so that wake-up on the CAN bus remains available
>   even when the uC is in deep sleep.
> - The 3.3 V regulator must supply the peripheral loads **plus** the 1.6 V regulator input
>   current (≈ 1.6 V · 3 A / η ≈ 1.5 A at η ≈ 90 %). Budget the 3.3 V rail accordingly.
> - The two primary regulators (5 V and 3.3 V) are independent — a fault on one rail does not
>   pull the other down. The 1.6 V rail follows the 3.3 V rail (cascaded).

## V15 Core Supply Configuration (FC7300F8MDT)

> Merged from `v15_mcu-config.md` (2026-11-29; original file deleted).

Function of the **V15_CFG** and **V15_BASE_DRIVER** pins and the options for
configuring the core power supply **V15** (the **V15_MCU** rail on the FC7300
demo boards).

> **Target chip:** Flagchip **FC7300F8MDT** (BGA320). V15 is the internal core
> domain voltage: **1.425…1.89 V** (abs. max −0.3…2.5 V). V11 (0.99…1.21 V) for
> the core is derived from the V15 domain by an internal LDO.

### V15: TL;DR

The V15 source is selected by the **V15_CFG strapping pin at power-up** +
software (PMC register):

| Mode | V15_CFG | V15 source | When to use |
| :--- | :---: | :--- | :--- |
| **1. External** (PMIC / DC-DC / LDO on the board) | **1** (pull-up to VDD_HV_A) | External regulator feeds V15 directly | Main option for our shield (1.6 V rail, Shield Power Path section above) |
| **2. NPN mode** | **0** (pull-down to GND) | External NPN transistor, driven by the chip via **V15_BASE_DRIVER** (external LDO) | When only one external rail 3.3 V / 5 V is available (single-supply) |
| **3. Internal LDO** | **0** + `V15_CTRL_EN` | Built-in PMC LDO from VDD_HV_A (3…5.5 V) | Startup only; V15 runs in FPM, the internal LDO is disabled once the external mode is selected |

Check the active source: bit **V15_STATUS** (PMC LVSCR, bit 30):
`00b` — internal LDO; `01b` — internal controller + NPN; `10b` — external
driver (V15_CFG = 1); `11b` — reserved.

### V15: Pins

| Pin | BGA | LQFP | Function |
| :--- | :---: | :---: | :--- |
| **V15_CFG** | J5 | 15 | V15 source strapping. Sampled at power-up. `1` (pull-up via **1 kΩ** to VDD_HV_A) — external source; `0` (to GND) — internal (NPN mode / LDO) |
| **V15_BASE_DRIVER** | K5 | 16 | NPN mode only: base current source of the external NPN transistor (together with the NPN it forms an LDO). DEFAULT = DISABLED, ALT0 = V15_BASE_DRIVER. **Must not be used as a regular GPIO** (AN0001 V0.7, p.14) |
| **V15_0…V15_3** | K6, R11, K13, H11 | 18, 73, 111, 152 | V15 domain power pins (core supply). Mandatory external capacitor on each pin |

### V15: Mode 1 — external source (V15_CFG = 1)

- External DC-DC / LDO / PMIC feeds the V15_0…3 rails (1.425…1.89 V).
- **Sequencing:** V15 must be turned on **after** VDD_HV_A reaches **2.3 V**
  (RM V2.3, p189). Additional constraint from the RM (PMC chapter): with
  V15_CFG = 1, V15 may be generated only after V5 > 1.5 V.
- The internal V15 LDO is **disabled** (datasheet §3.8).
- For the FC7300 shield (our project): rail **1.6 V / 3 A** (3.3 V → 1.6 V,
  Shield Power Path section above) = external V15. Wiring: `V15_CFG` — 1 kΩ
  pull-up to VDD_HV_A; V15_BASE_DRIVER not used (do not connect it as a GPIO).
- Current: per the demo-board layout hints the V15 rail is sized for **≥ 2 A**.

### V15: Mode 2 — NPN mode (V15_CFG = 0)

Topology (AN0001 V0.7, p3): the chip drives an external NPN transistor through
**V15_BASE_DRIVER**; the NPN forms a linear regulator (LDO):

```
VDD_HV_A (3.3/5 V) ──► NPN collector ──► NPN emitter ──► [100 mΩ] ──► V15 (1.5 V)
                                                                    │
V15_BASE_DRIVER ──[Rbase]──► NPN base                   [4.7 µF] ┴──► GND
```

| Parameter | Value |
| :--- | :--- |
| Rbase (V15_BASE_DRIVER → base) | **100 R** at VDD_HV_A = 5 V; **22 R** at VDD_HV_A = 3.3 V |
| LDO input (collector) | Do not raise — NPN power dissipation; 3.3 V is enough (IO rail 3.3 V → single-supply system) |
| LDO output (emitter) | 100 mΩ + 4.7 µF to GND (stability) |
| Recommended NPN | MJD44H11A, MJD148Q, MJD2873Q (RM); also MJD31CHQ, NJD2873T4 (AN0001) |

When NPN mode is selected, at startup the **internal V15 LDO is active only
during startup**, then the external NPN-LDO takes over (datasheet §3.8).

### V15: Mode 3 — internal V15 LDO

| Parameter | Value (datasheet, Table 11) |
| :--- | :--- |
| Input | VDD_HV_A, 3…5.5 V |
| Output | 1.42…1.89 V |
| External capacitor | 3.8…5.6 µF (typ. 4.7 µF) on the V15 pins |

### V15: Software control / status (PMC)

| Resource | Function |
| :--- | :--- |
| `V15_CFG` (PAD) | Strapping: external (1) / internal (0). Set **before** power-up |
| `V15_CTRL_EN` (PMC CONFIG reg.) | Switch between the internal regulator (LDO) and the internal controller (NPN) when V15_CFG = 0 |
| `V15_STATUS` (PMC LVSCR, bit 30) | Current source: 00b — LDO; 01b — controller + NPN; 10b — external; 11b — res. |

### V15: electrical specs (datasheet A4)

| Parameter | Value |
| :--- | :--- |
| Operating range | 1.425…1.89 V |
| Abs. maximum | −0.3…2.5 V |
| LVD (low-voltage reset) | 1.34…1.42 V |
| HVD (high-voltage detect) | 1.94…2.06 V |
| Modes | **FPM** (Full Performance) only; V15 is not supported in RPM |
| Dependent domains | V11 (internal LDO from V15, input 1.47…2.0 V typ. 1.55); V25 — from VDD_HV_A |

### V15_MCU on the FC7300 demo boards

Schematics `FC7300_Demo_Schematic_JL_V2.0` / `FC7300_Demo_V1.0_Schematic_YT`
(sheet `02A_FC7300_PWR`):

- **V15_MCU** — name of the 1.5/1.6 V rail feeding the core V15_0…3 (K6/R11/K13/H11).
- Board source: buck **1.65 V** (rails `1v6_en / 1v6_sw / 1v6_fb / 1v6_bst /
  1v6_buck_vcc`, enable `v16_en_g1/g2`) — **NPN or Buck — optional mount**
  (selected via V15_CFG).
- Schematic note: `V15_CFG=high, V15 from external Power, power up after
  Vdd_hv_A reach 2.3V!! V15_CFG=low, V15 from NPN LDO.`
- Layout hints: V15 ≥ 2 A; VDD_HV_A ≤ 1 A; VDD_HV_B ≤ 500 mA; VDD_HV_B ≤
  VDD_HV_A; for Ethernet VDD_HV_B = 3.3 V.

### V15: Sources

| Document | Location | Section |
| :--- | :--- | :--- |
| FC7300 Data Sheet A4 | `Y:\Flagchip\FC7300\` | §3.8 PMC Internal LDO (Tables 10–12), Tables 2–3 (abs. max / operating), §3.5 (LVD/HVD V15), pin table (p63) |
| FC7300 Reference Manual V2.3 | `Y:\Flagchip\FC7300\FC7300F8MDQ\` (V2.2 — at the root) | p189 — NPN/PMIC selection for V15; p329–330 — PMC: V15_CFG / V15_CTRL_EN / V15_STATUS, LVSCR register |
| AN0001 Hardware Design Guideline V0.7 | `Y:\Flagchip\FC7300\Application Note\` | p3 — NPN mode topology, Rbase, NPN; p14 — notes on V15_CFG / V15_BASE_DRIVER |
| FC7300F8MDT Pinout_V1.3.xlsx | `hardware\pinout\` (copy in `Y:\Flagchip\FC7300\`) | sheets `Pinout_FC7300F8MDT`, `BGA_mapping` — ball coordinates |
| Demo schematics JL V2.0 / YT V1.0 | `hardware\pdf\fc7300\` | sheet `02A_FC7300_PWR` — V15_MCU rail, buck 1.65 V |

### Design Considerations

1. **Charging the LiFePO4 cell**
   - Requires a dedicated **LiFePO4 charger** (CC/CV, max 3.65 V per cell). Do **not** use a standard Li-ion 4.2 V charger.
   - Recommended charge current: **0.5C – 1C** (5 A – 10 A) for fast charging, or lower for extended cell life.
   - A proper **BMS** (Battery Management System) is mandatory for overcharge, over-discharge, overcurrent, and short-circuit protection.

2. **Boost converter**
   - The 3.2 V nominal output of the cell must be stepped up to the rails required by the Sige7 and the shields (typically **5 V** for the shields and **5 V / 12 V** for the SBC, depending on the PD path used).
   - Choose a boost converter rated for at least **1.5× the expected continuous load** to avoid thermal issues.
   - Consider a **buck-boost** topology if the SBC is sensitive to voltage sags below 3.2 V.

3. **Power path / failover**
   - Use an **ideal diode** or **PowerPath** controller to automatically switch between the PD source and the backup battery when the main supply is lost.
   - Avoid back-feeding the PD source when running from battery.

4. **Thermal management**
   - LiFePO4 is thermally stable, but the boost converter and charger should still have adequate copper area or heatsinking.
   - Keep the cell away from heat sources (regulators, SBC) to maximize cycle life.

5. **Fusing and protection**
   - Add a **resettable fuse (PTC)** or a standard fuse on the battery output.
   - Add reverse-polarity protection on the input side.

### Summary

| Rail | Source | Notes |
| :--- | :--- | :--- |
| **12 V (main)** | USB Type-C PD | Primary power for the Sige7 |
| **3.2 V (battery)** | LiFePO4 cell (10 Ah / 32 Wh) | Backup energy storage |
| **5 V (system)** | Buck-boost from battery or PD | Feeds the shields and SBC logic |
| **3.3 V (logic)** | Onboard SBC regulator | Feeds CAN FD shield logic |

The combination of a **12 V PD input** and a **32 Wh LiFePO4 backup cell** provides a robust, safe, and long-life power architecture for a 4-shield / 8-channel CAN FD system.
