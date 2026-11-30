# PTA7 for TPS26602 IMON current monitoring — pin analysis

Date: 2026-11-30
Status: analysis complete, awaiting owner confirmation of the PTA7 assignment.

## Context

Primary power input protection is a TI TPS26602 eFuse (9–18 V, 1.65 A limit,
auto-retry). Design with resistor values is documented in
`hardware/schematics/power.md` (commits `fc99767`, `d00cb0b`, 2026-11-30).
Output current is monitored through **R_IMON = 18 kΩ** (IMON → RTN) into an
ADC: `V_IMON = I_OUT × GAIN_IMON × R_IMON`.

Owner question (session 2026-11-30): "Is PTA7 suitable for measuring the IMON
pin voltage with the parallel 18 kΩ? If not, propose an alternative."

**Incident note:** that session ran on a local LLM (Qwen3.8-27B Q5_K_M via
local-llama). The analysis was fully completed inside the session (final
thinking block, 16:08 UTC) but the model degenerated into garbled output
before delivering the final answer. This report restores the context; all key
facts were re-verified against the sources below.

## Findings

### PTA7 pin (verified in `hardware/pinout/FC7300F8MDT Pinout_V1.3.xlsx`)

| Field | Value |
|---|---|
| Pin name | PTA7 |
| BGA320 / LQFP176-EP | M20 / 103 |
| DEFAULT | **ADC2_SE11** |
| ALT0 | ADC2_SE11 |
| ALT1 | GPIO (PTA7) |
| ALT2 | FTU7_CH6 |
| ALT3 | FTU_FLT12 |
| ALT4 | FCUART1_RTS |
| ALT5 | FCSPI4_SIN |

- No power-domain / pad-type entry for PTA7 in the xlsx.
- **PTA7 is not assigned anywhere in the FBD**
  (`hardware/schematics/fc7300-hat-fbd.md`) → free.

### FC7300 ADC (Data Sheet A4, Reference Manual V2.2)

- Input range: `VADIN = VREFL … VREFH`; VDDA = 3…5.5 V; VREFH ≤ VDDA; VREFL = 0.
- ENOB ≈ 10 bits when VDDA < 4.5 V.
- Specified conditions assume source impedance ≈ 100 Ω with a 100 nF input
  filter capacitor (DS note 1).
- All VDDA/VSSA/VREFL/VREFH pins must be shorted on the PCB; VDDA recommended
  from the same source as VDD_HV_A (difference < 0.25 V).
- With the 3.3 V rail: ADC full scale = 3.3 V.

### Voltage range check (R_IMON = 18 kΩ, GAIN = 72/78.28 typ/85 µA/A)

| Case | V_IMON typ | V_IMON max | vs 3.3 V full scale |
|---|---|---|---|
| I_LIM = 1.65 A | 2.38 V | 2.52 V | OK |
| 2 A (fault, beyond limit) | 2.82 V | 3.06 V | OK (0.24 V margin) |

IMON linear range limit `min(V_IN − 1.5, 4 V)` = 4 V at 9 V input > 3.06 V —
already checked in power.md. Note: DS note 3 mentions a dead zone near VREFH;
normal operation stays ≤ ~2.5 V, so the margin is comfortable.

### Input network

- Keep the **100 kΩ series resistor** between IMON and the ADC input
  (TI DS §9.3.5.4, already in power.md — limits current through the ADC ESD
  structures under reverse-polarity fault).
- Add a **100 nF capacitor to GND at the ADC input (PTA7)** (10 nF for faster
  response):
  - creates a low-impedance node for sampling (DS note 1 conditions);
  - the cap sits on the PTA7 side of the series resistor, not directly at the
    IMON pin → does **not** violate the "no bypass capacitor on IMON"
    requirement (TI DS §9.3.5.4);
  - RC ≈ 18 kΩ × 100 nF ≈ 1.8 ms (10 nF: ≈ 180 µs) — acceptable for eFuse
    current monitoring (millisecond-scale faults).
- Reference: TPS26602 RTN = shield GND = VSSA (common ground) — OK.

### Analog power (prerequisite for any FC7300 ADC use)

VDDA/VREFH/VSSA/VREFL must be powered (pins H9/H8/J8/K8, N11/N12/N13/M13) from
the 3.3 V rail; all analog supplies shorted on the PCB.

## Conclusion

**Yes, PTA7 is suitable.** It is ADC2_SE11 (DEFAULT/ALT0), free in the FBD,
and the IMON voltage (≤ 3.06 V at 2 A) fits the 3.3 V ADC full scale.
Configuration: PORT_PCR MUX = DEFAULT (ADC2_SE11); 100 kΩ series + 100 nF at
the ADC input; VDDA/VREFH from the 3.3 V rail.

## Alternatives (if PTA7 is not chosen)

Free ADC2_SE pads (checked against the FBD):

| Pad | BGA | ADC channel |
|---|---|---|
| PTA7 | M20 | ADC2_SE11 |
| PTC9 | M15 | ADC2_SE8 |
| PTC29 | M16 | ADC2_SE10 |
| PTC30 | L20 | ADC2_SE12 |
| PTA6 | L18 | ADC2_SE13 |
| PTC31 | L19 | ADC2_SE14 |
| PTE7 | L15 | ADC2_SE15* |
| PTD18 | L16 | ADC2_SE16* |
| PTD19 | K20 | ADC2_SE17* |
| PTF15 | K19 | ADC2_SE18* |
| PTA17 | K18 | ADC2_SE19 |
| PTH12 / PTH13 / PTH14, PTI12 | J20/J19/H20/J18 | ADC2_SE21…24 |

(\* channel numbers as listed in the pinout xlsx.)
**PTB17 (K16, ADC2_SE20) is NOT free** — used by CAN4FD in the FBD.
Free ADC0/ADC1 pads are also available (e.g. PTA8/PTA9/PTF0/PTF1, PTA15,
PTA20, PTE16, PTE18…PTE20, PTE25, PTH0…PTH2, PTH19/PTH20, PTI0, PTC7, PTD31,
and the ADC0 group: PTG1/PTG2, PTA21/PTA22, PTE5/PTD0, PTE12/PTD1, PTA23/PTA24/
PTA27/PTA28, PTF3/PTI2) — re-check against the FBD before assigning.

## References

- `hardware/schematics/power.md` — TPS26602 eFuse section (2026-11-30)
- `hardware/pinout/FC7300F8MDT Pinout_V1.3.xlsx` (sheet Pinout_FC7300F8MDT)
- `hardware/schematics/fc7300-hat-fbd.md` (FBD pin allocation)
- FC7300 Data Sheet A4 / Reference Manual V2.2 (`Y:/Flagchip/FC7300/`)
- TPS2660x datasheet SLVSDG2G: `hardware/pdf/prot/TPS26600PWPR-C544399.pdf`
- Session transcript:
  `C:\Users\Cougar-SDY\.pi\agent\sessions\--D--work-!myprojects-canfd-logger-fc7300--\2026-11-30T15-22-03-231Z_01a22d0c-7e5e-7681-a885-fdc2f77e648b.jsonl`

## Next steps

1. Owner: confirm PTA7 (or pick an alternative).
2. Record the assignment in `hardware/schematics/power.md`: IMON → PTA7
   (ADC2_SE11, MUX = DEFAULT), 100 kΩ series + 100 nF at the ADC input.
