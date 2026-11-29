# V15 (1.5 V) — FC7300F8MDT core supply configuration

Function of the **V15_CFG** and **V15_BASE_DRIVER** pins and the options for
configuring the core power supply **V15** (the **V15_MCU** rail on the FC7300
demo boards).

> **Target chip:** Flagchip **FC7300F8MDT** (BGA320). V15 is the internal core
> domain voltage: **1.425…1.89 V** (abs. max −0.3…2.5 V). V11 (0.99…1.21 V) for
> the core is derived from the V15 domain by an internal LDO.

## TL;DR

The V15 source is selected by the **V15_CFG strapping pin at power-up** +
software (PMC register):

| Mode | V15_CFG | V15 source | When to use |
| :--- | :---: | :--- | :--- |
| **1. External** (PMIC / DC-DC / LDO on the board) | **1** (pull-up to VDD_HV_A) | External regulator feeds V15 directly | Main option for our shield (1.6 V rail from `power.md`) |
| **2. NPN mode** | **0** (pull-down to GND) | External NPN transistor, driven by the chip via **V15_BASE_DRIVER** (external LDO) | When only one external rail 3.3 V / 5 V is available (single-supply) |
| **3. Internal LDO** | **0** + `V15_CTRL_EN` | Built-in PMC LDO from VDD_HV_A (3…5.5 V) | Startup only; V15 runs in FPM, the internal LDO is disabled once the external mode is selected |

Check the active source: bit **V15_STATUS** (PMC LVSCR, bit 30):
`00b` — internal LDO; `01b` — internal controller + NPN; `10b` — external
driver (V15_CFG = 1); `11b` — reserved.

## Pins

| Pin | BGA | LQFP | Function |
| :--- | :---: | :---: | :--- |
| **V15_CFG** | J5 | 15 | V15 source strapping. Sampled at power-up. `1` (pull-up via **1 kΩ** to VDD_HV_A) — external source; `0` (to GND) — internal (NPN mode / LDO) |
| **V15_BASE_DRIVER** | K5 | 16 | NPN mode only: base current source of the external NPN transistor (together with the NPN it forms an LDO). DEFAULT = DISABLED, ALT0 = V15_BASE_DRIVER. **Must not be used as a regular GPIO** (AN0001 V0.7, p.14) |
| **V15_0…V15_3** | K6, R11, K13, H11 | 18, 73, 111, 152 | V15 domain power pins (core supply). Mandatory external capacitor on each pin |

## Mode 1 — external source (V15_CFG = 1)

- External DC-DC / LDO / PMIC feeds the V15_0…3 rails (1.425…1.89 V).
- **Sequencing:** V15 must be turned on **after** VDD_HV_A reaches **2.3 V**
  (RM V2.3, p189). Additional constraint from the RM (PMC chapter): with
  V15_CFG = 1, V15 may be generated only after V5 > 1.5 V.
- The internal V15 LDO is **disabled** (datasheet §3.8).
- For the FC7300 shield (our project): rail **1.6 V / 3 A** (3.3 V → 1.6 V, see
  [`power.md`](power.md)) = external V15. Wiring: `V15_CFG` — 1 kΩ pull-up to
  VDD_HV_A; V15_BASE_DRIVER not used (do not connect it as a GPIO).
- Current: per the demo-board layout hints the V15 rail is sized for **≥ 2 A**.

## Mode 2 — NPN mode (V15_CFG = 0)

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

## Mode 3 — internal V15 LDO

| Parameter | Value (datasheet, Table 11) |
| :--- | :--- |
| Input | VDD_HV_A, 3…5.5 V |
| Output | 1.42…1.89 V |
| External capacitor | 3.8…5.6 µF (typ. 4.7 µF) on the V15 pins |

## Software control / status (PMC)

| Resource | Function |
| :--- | :--- |
| `V15_CFG` (PAD) | Strapping: external (1) / internal (0). Set **before** power-up |
| `V15_CTRL_EN` (PMC CONFIG reg.) | Switch between the internal regulator (LDO) and the internal controller (NPN) when V15_CFG = 0 |
| `V15_STATUS` (PMC LVSCR, bit 30) | Current source: 00b — LDO; 01b — controller + NPN; 10b — external; 11b — res. |

## V15 electrical specs (datasheet A4)

| Parameter | Value |
| :--- | :--- |
| Operating range | 1.425…1.89 V |
| Abs. maximum | −0.3…2.5 V |
| LVD (low-voltage reset) | 1.34…1.42 V |
| HVD (high-voltage detect) | 1.94…2.06 V |
| Modes | **FPM** (Full Performance) only; V15 is not supported in RPM |
| Dependent domains | V11 (internal LDO from V15, input 1.47…2.0 V typ. 1.55); V25 — from VDD_HV_A |

## V15_MCU on the FC7300 demo boards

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

## Sources

| Document | Location | Section |
| :--- | :--- | :--- |
| FC7300 Data Sheet A4 | `Y:\Flagchip\FC7300\` | §3.8 PMC Internal LDO (Tables 10–12), Tables 2–3 (abs. max / operating), §3.5 (LVD/HVD V15), pin table (p63) |
| FC7300 Reference Manual V2.3 | `Y:\Flagchip\FC7300\FC7300F8MDQ\` (V2.2 — at the root) | p189 — NPN/PMIC selection for V15; p329–330 — PMC: V15_CFG / V15_CTRL_EN / V15_STATUS, LVSCR register |
| AN0001 Hardware Design Guideline V0.7 | `Y:\Flagchip\FC7300\Application Note\` | p3 — NPN mode topology, Rbase, NPN; p14 — notes on V15_CFG / V15_BASE_DRIVER |
| FC7300F8MDT Pinout_V1.3.xlsx | `hardware\pinout\` (copy in `Y:\Flagchip\FC7300\`) | sheets `Pinout_FC7300F8MDT`, `BGA_mapping` — ball coordinates |
| Demo schematics JL V2.0 / YT V1.0 | `hardware\pdf\fc7300\` | sheet `02A_FC7300_PWR` — V15_MCU rail, buck 1.65 V |
| [`power.md`](power.md) | `hardware\schematics\` | Shield 1.6 V / 3 A rail = external V15 |
