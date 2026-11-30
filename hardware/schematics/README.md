# Schematics

Описание существующих схем проекта. Проект делится на **два этапа**:

## Этапы проекта

### Этап 1 — Шилд на FC7300 (Stage 1)

Разработка собственного 8-канального CAN FD шилда вокруг контроллера **Flagchip FC7300F8MDT**
(BGA320). Шилд содержит:

- 8 × FLEXCAN (1 × Wakeup + 7 × standard)
- 1 × RGMII → 1000Base-T1 Ethernet
- 1 × UART (debug console)
- 1 × I2C (I2C1, зарезервирована — без встроенной EEPROM в этой ревизии)
- 1 × SPI (NOR Flash)
- SWD / JTAG debug connector
- Три регулятора: 12 V → 5 V / 3.3 V / 1.6 V
- CAN `VBAT` напрямую от 12 V (wake-up)

Схемы этапа 1:

| Файл | Содержание |
| :--- | :--- |
| [`fc7300-hat-fbd.md`](fc7300-hat-fbd.md) | Диаграмма подключения всех интерфейсов к FC7300F8MDT (CAN, RGMII, SPI, I2C, UART, SWD/JTAG, RESET/ISP) |
| [`fc7300-hat-pinout.md`](fc7300-hat-pinout.md) | Полный пинаут BGA320 под шилд (англ.): активные интерфейсы, MUX-режимы, домены питания, отладочные сигналы; доп. интерфейсы 40-pin для суб-шилдов (I2C UPS, пара ADC, 5 GPIO с PWM/IRQ) |
| [`power.md`](power.md) | Схема питания шилда: 12 V → 5 V / 3.3 V / 1.6 V (три регулятора), CAN VBAT, опция UPS от LiFePO4 + секция «V15 Core Supply Configuration» (V15_CFG / V15_BASE_DRIVER, три режима источника: внешний / NPN / внутр. LDO, PMC-регистры, V15_MCU; включена в `power.md` с 2026-11-29) |
| [`sd-storage.md`](sd-storage.md) | microSD на шилде: анализ (SDMMC/SDIO в FC7300 нет) и подключение карты в SPI-режиме к FCSPI5 |

### Этап 2 — Подключение шилда к одноплатнику (Stage 2)

Подключение готового шилда FC7300 к SBC **ArmSom Sige7** (RK3588). Два варианта транспорта:

- **SPI** — шилд выступает как SPI-устройство на 40-pin GPIO заголовке SBC. **Зафиксирован (2026-11-29):** со стороны FC7300 — **FCSPI0 (ALT4)** (единственный FCSPI, работающий в Standby, домен PD0), со стороны SBC — **Sige5 (основной): SPI4_M0** / **Sige7 (резерв): SPI0_M2** (те же 40-pin позиции 19/21/23/24)
- **Ethernet (1000Base-T1)** — шилд подключается по RGMII / 1000Base-T1 к SBC
- **I2C (40-pin, пин 3/5)** — зарезервирована под опциональную небольшую EEPROM (серийный номер + номер ревизии платы), читаемую SBC: **Sige5 (основной): I2C4_M3** (GPIO3_B7 SDA / GPIO3_C0 SCL; на схеме V1.3 шина переключается «CHOOSE ONE» между 40-pin и MIPI CSI3) / **Sige7 (резерв): I2C7_M3** (GPIO4_B3 SDA / GPIO4_B2 SCL). Встроенной EEPROM на шилде FC7300 в этой ревизии нет (решение владельца 2026-11-30)

Схемы этапа 2:

| Файл | Содержание |
| :--- | :--- |
| [`40-pin-sige5-spi.md`](40-pin-sige5-spi.md) | Распиновка 40-pin заголовка Sige5 под SPI-интерфейсы (основной SBC, SPI4) |
| [`40-pin-sige7-spi.md`](40-pin-sige7-spi.md) | Распиновка 40-pin заголовка Sige7 под SPI-интерфейсы (резерв, SPI0, SPI1, SPI3) |
| [`spi-wiring-40pin-sige7.md`](spi-wiring-40pin-sige7.md) | Адаптерная плата для подключения 4 × CAN FD шилдов (MCP251xFD) к Sige7 по SPI: pin mapping, Device Tree, jumper config |
| [`can-wakeup.md`](can-wakeup.md) | Пробуждение SBC от шилда FC7300: FCUART1_TX → 40-pin пин 10 (Sige7: UART2_RX_M0/GPIO0_B6, Sige5: UART0_RX_M0/GPIO0_D5 — оба PMUIO), импульс 5–10 мс |
| [`system_controller.md`](system_controller.md) | RP2040 как always-on системный контроллер: питание, ignition, battery, power sequencing |

> **Примечание:** файлы `40-pin-sige7-spi.md`, `spi-wiring-40pin-sige7.md`
> и `40-pin-sige5-spi.md` описывают подключение **Waveshare 2-CH CAN FD HAT** (MCP2518FD) —
> это промежуточное решение до готовности собственного шилда FC7300.
> После завершения этапа 1 эти схемы будут заменены на подключение шилда FC7300
> по SPI или Ethernet.

## Все файлы

| Файл | Этап | Описание |
| :--- | :---: | :--- |
| [`fc7300-hat-fbd.md`](fc7300-hat-fbd.md) | 1 | Диаграмма интерфейсов FC7300F8MDT (CAN, RGMII, SPI, I2C, UART, SWD, RESET) |
| [`fc7300-hat-pinout.md`](fc7300-hat-pinout.md) | 1 | Пинаут BGA320 для шилда (англ.): MUX, домены, отладка, доп. интерфейсы 40-pin |
| [`power.md`](power.md) | 1 + 2 | Питание: 12 V PD, LiFePO4 UPS, FC7300 shield rails (5 V / 3.3 V / 1.6 V), CAN VBAT + V15 (1.5 V core): V15_CFG / V15_BASE_DRIVER, режимы источника (внешний / NPN / LDO), PMC-регистры, V15_MCU |
| [`sd-storage.md`](sd-storage.md) | 1 | microSD: SPI-режим карты на FCSPI5 (HS pad, 18.75 МГц), CD-детект, ESD; альтернатива — паянная SD NAND |
| [`40-pin-sige7-spi.md`](40-pin-sige7-spi.md) | 2 | 40-pin Sige7 SPI pinout (резерв, SPI0 / SPI1 / SPI3) |
| [`spi-wiring-40pin-sige7.md`](spi-wiring-40pin-sige7.md) | 2 | Адаптер 4 × MCP251xFD shields → Sige7 40-pin (pin map, DT, jumpers) |
| [`40-pin-sige5-spi.md`](40-pin-sige5-spi.md) | 2 | 40-pin Sige5 SPI pinout (основной SBC, SPI4) |
| [`can-wakeup.md`](can-wakeup.md) | 2 | Пробуждение SBC от шилда FC7300: FCUART1_TX → 40-pin пин 10 (GPIO0_B6, PMUIO) |
| [`system_controller.md`](system_controller.md) | 2 | RP2040 always-on controller: power sequencing, ignition, battery |