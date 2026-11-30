# SBC wakeup via the 40-pin UART2 line (FC7300 FCUART1)

Waking the RK3588 (ArmSoM Sige7) out of deep sleep on an event (e.g. a CAN message
received by the FC7300) is implemented from the FC7300 side: the **FCUART1_TX**
line is wired to the SBC **UART2_RX_M0** (40-pin **pin 10**, **GPIO0_B6**, PMUIO).
GPIO0 (PMUIO) is the only GPIO bank of the RK3588 that can wake the SoC from deep
sleep; UART2_M0 is the only UART on the 40-pin header whose RX pin sits in this
bank, so it is the only serial interface capable of waking the SBC.

## Hardware

### Wiring

| Signal | 40-pin | SBC Sige7 (RK3588) | SBC Sige5 (RK3576, primary) | FC7300 |
| :--- | :---: | :--- | :--- | :--- |
| **Wakeup line** | 10 | `UART2_RX_M0` / **GPIO0_B6** (PMUIO) | `UART0_RX_M0` / **GPIO0_D5** (PMUIO) | `FCUART1_TX` — **PTA18** (D2), MUX **ALT3** |
| SBC → FC7300 (optional) | 8 | `UART2_TX_M0` / GPIO0_B5 (PMUIO) | `UART0_TX_M0` / GPIO0_D4 (PMUIO) | `FCUART1_RX` — **PTA19** (D3), MUX **ALT3** |

The wakeup design is **portable**: the same physical position (pin 10) sits in
bank 0 (PMUIO) on both boards, so it can wake the SoC from deep sleep either
way (Sige5: the whole GPIO0 bank of the RK3576 is PMUIO, V1.3 schematic sheet
`RK3576-OSC/PLL/PMUIO/SARADC`). Differences are SBC-side only:

- **Sige7:** UART2_M0 in debug mode, GPIO0_B6 (gpiochip0 offset 54).
- **Sige5:** UART0_M0 in debug mode (`&uart0`, `uart0m0_xfer`), GPIO0_D5
  (gpiochip0 offset 29 — verify with `gpioinfo`).

Wakeup direction: the FC7300 drives pin 10 **low**. Pin 8 is optional (commands
from the SBC: time sync, graceful shutdown). No hardware jumper is needed — the
mode (real UART vs. wakeup) is switched in software (overlays below).

40-pin expansion header:

<img width="811" height="351" alt="image" src="https://github.com/user-attachments/assets/7838e563-fd78-4bc8-8d23-e993070c310e" />

The processor's PMUIO2 (GPIO0):

<img width="1682" height="237" alt="image" src="https://github.com/user-attachments/assets/2cebc46e-e6da-4290-9df1-469c945c9b31" />

### Wakeup pulse — requirements

The PMUIO edge detector is clocked by the 32.768 kHz AON clock (sampling period
≈ 30 µs). Therefore:

- The wakeup pulse must be **≥ 100 µs**; safe margin — **≥ 1 ms**.
- **Recommended:** the FC7300 firmware sends a dedicated low pulse of
  **5–10 ms** — independent of any UART baud rate.
- If a UART frame is used instead, the baud rate must be **≤ 9600**
  (start bit ≥ 104 µs); 115200 (start bit 8.7 µs) is too short and will be
  missed.
- FC7300 side: PTA18/PTA19 belong to the **PD1** domain (RM V2.3, Table 46 —
  Port A PD0 pins are only 4, 8–14). The pulse can therefore be sent in
  **RUN and STOP** modes, but **not in STANDBY** (PD1 is off).

## Software (SBC side)

### Overlay 1: debug mode (real UART2)

**`rk3588-armsom-uart2-m0.dts`:**

```dts
/dts-v1/;
/plugin/;

&uart2 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&uart2m0_xfer>;
};
```

### Overlay 2: working mode (GPIO wakeup)

**`rk3588-armsom-fc7300-wakeup.dts`:**

```dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target = <&uart2>;
        __overlay__ { status = "disabled"; };
    };

    fragment@1 {
        target = <&pinctrl>;
        __overlay__ {
            fc7300_wk: fc7300-wakeup {
                rockchip,pins = <0 RK_PB6 RK_FUNC_GPIO &pcfg_pull_up>;
            };
        };
    };

    fragment@2 {
        target = <&rockchip_suspend>;
        __overlay__ {
            rockchip,wakeup-config = <(0 | RKPM_GPIO_WKUP_EN)>;
        };
    };
};
```

### Wakeup registration (service)

A small oneshot service registers the line as a wakeup source (sysfs,
GPIO0_B6 = gpiochip0 offset 54 — verify with `gpioinfo`):

```ini
[Unit]
Description=FC7300 wakeup line (GPIO0_B6) registration

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -c '[ -e /sys/class/gpio/gpio54 ] || echo 54 > /sys/class/gpio/export; echo falling > /sys/class/gpio/gpio54/edge; echo 1 > /sys/class/gpio/gpio54/wakeup'

[Install]
WantedBy=multi-user.target
```

### Key points

1. `status = "disabled"` for `&uart2` — frees the pins.
2. `rockchip,pins = <0 RK_PB6 RK_FUNC_GPIO ...>` — GPIO0_B6 as input with
   pull-up (the line is idle high).
3. `rockchip,wakeup-config` — enables PMU wakeup from GPIO0 (PMUIO).
4. Edge trigger **falling** — the short 5–10 ms pulse from the FC7300 is
   reliably detected.
5. The line is shared with the FC7300 debug console (FCUART1) — in debug mode
   the same wire works as a real UART.

### Switching modes

In `/boot/uEnv/uEnv.txt`:

```ini
# For debug (console via the SBC):
overlays=rk3588-armsom-uart2-m0

# For working mode (wakeup):
overlays=rk3588-armsom-fc7300-wakeup
```

After changing the overlay: `sync && reboot`.
