<div align="center">

# POZS MOBO

**Source-available, non-commercial closed-loop controller board for motorized camera sliders.**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
![Status](https://img.shields.io/badge/status-v0.01%20prototype-orange)
![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro%204.1.140-blue)

[Overview](#overview) · [Features](#features) · [Hardware files](#hardware-files) · [Repository layout](#repository-layout) · [License](#license)

</div>

![POZS MOBO schematic](docs/images/schematic.png)

> [!WARNING]
> **Prototype status.** POZS MOBO is an early **v0.01 prototype**. It has not been validated for production, safety, or regulatory compliance. Build and use it at your own risk.

> [!NOTE]
> **License note.** This is a **non-commercial, source-available hardware** project. Commercial use is not permitted. Because of that restriction it is not an OSI-approved open-source license or an OSHW-certified design. See [License](#license).

## Overview

POZS MOBO is the controller board for a motorized camera slider with three motion channels: **S** (slide), **P** (pan), and **T** (tilt). It combines an ESP32 module, three TMC2209 stepper drivers, and AS5600 magnetic-encoder feedback to provide the hardware platform for closed-loop motion control.

The design was created in **EasyEDA Pro 4.1.140**. The editable source is included in this repository; firmware is not included yet.

```mermaid
flowchart LR
    USB["USB Type-C"] --> CHG["TP4056 charger"] --> BAT["Battery"]
    USB --> UART["CH340E USB-UART"] --> ESP["ESP32-WROOM-32D-N4"]
    USB --> PP["LM73100 power path x2"]
    BAT --> PP --> VS["VS motor rail"]
    VS --> BUCK["XL1509-5.0 buck"] --> R5["+5 V"]
    R5 --> LDO["TLV73333 LDO"] --> R3["+3V3"]
    ESP --> DRV["3x TMC2209"] --> MOT["MOTOR-S / MOTOR-P / MOTOR-T"]
    ENC["AS5600 encoder + ENC ports"] <--> MUX["TCA9546A I2C mux"] <--> ESP
    ESP <--> IMU["ADXL345 accelerometer"]
    SW["SW1-SW3 inputs"] --> ESP
    ESP --> OUT["FAN / LED outputs"]
```

## Features

| Block | Key components | Purpose |
| --- | --- | --- |
| Processing | ESP32-WROOM-32D-N4 | Main controller with Wi-Fi and Bluetooth; 3.3 V logic |
| Motion | 3× TMC2209-LA-T | Three stepper channels (S / P / T) with STEP/DIR/EN control and UART interface |
| Position feedback | AS5600, TCA9546A I²C multiplexer | Onboard magnetic encoder, three I²C encoder ports, and encoder supply-selection headers |
| Sensing | ADXL345BCCZ-RL7 | 3-axis accelerometer for tilt, vibration, or motion sensing |
| USB and debug | USB Type-C, USBLC6-2SC6, CH340E, BOOT and RESET buttons | USB connection, ESD protection, USB-UART bridge, and manual boot/reset control |
| Power | TP4056, 2× LM73100, XL1509-5.0, TLV73333 | Battery charging, dual-input power path, 5 V buck converter, and 3.3 V LDO |
| User I/O | SW1–SW3 inputs, MOSFET-switched FAN and LED outputs | Limit/end-stop switches, cooling fan, and lighting output |
| Expansion | I²C and UART headers | External peripherals and debugging |
| Indicators | VBUS, VBAT, +5V, and +3V3 LEDs | Power-rail presence indication |

The EasyEDA PCB document also contains two compact **motor-breakout boards** alongside the main controller board.

## Interfaces

| Connector / signal | Description |
| --- | --- |
| `MOTOR-S`, `MOTOR-P`, `MOTOR-T` | Stepper motor outputs (A1, A2, B1, B2) |
| `ENC-S`, `ENC-P`, `ENC-T` | I²C encoder ports (SCL, SDA, VCC, GND) |
| `SW1`, `SW2`, `SW3` | Switch / limit input channels |
| `FAN` | MOSFET-switched fan output |
| `LED` | MOSFET-switched LED output |
| `EXT1` | I²C expansion header |
| `UART` | UART expansion header |
| `VBUS`, `VBAT` | USB and battery supply terminals |
| USB Type-C | USB connection with ESD protection and CH340E USB-UART bridge |

Connector references, pin numbering, and jumper settings are defined in the [schematic](docs/images/schematic.png) and in the EasyEDA source.

## Hardware files

| Deliverable | Status |
| --- | --- |
| EasyEDA Pro source (`hardware/easyeda/pozs_mobo.epro2`) | ✅ Included |
| Schematic preview (`docs/images/schematic.png`) | ✅ Included |
| PCB preview (`docs/images/pcb.png`) | ✅ Included |
| Schematic PDF | ⏳ Not yet exported |
| Gerber and drill files | ⏳ Not yet exported |
| BOM (CSV) | ⏳ Not yet exported |
| Pick-and-place / CPL | ⏳ Not yet exported |
| Firmware | ❌ Not included |

The source archive contains the schematic and PCB. **Before ordering boards, export and review the fabrication files from EasyEDA Pro.** See [`hardware/README.md`](hardware/README.md) for details.

To open the design, use **EasyEDA Pro 4.1.140 or newer** and open or import [`hardware/easyeda/pozs_mobo.epro2`](hardware/easyeda/pozs_mobo.epro2).

![POZS MOBO PCB preview](docs/images/pcb.png)

*PCB preview from the EasyEDA project: main controller board on the left and two motor-breakout boards on the right.*

## Repository layout

```text
pozs-mobo/
├── README.md                         # Project overview, status, and license summary
├── LICENSE                           # CC BY-NC-SA 4.0 legal code
├── CHANGELOG.md                      # Revision history
├── .gitignore                        # OS and EasyEDA temporary files
├── hardware/
│   ├── README.md                     # Source and export notes
│   ├── easyeda/
│   │   └── pozs_mobo.epro2           # EasyEDA Pro project archive
│   └── exports/
│       └── README.md                 # Expected fabrication exports (not yet included)
└── docs/
    └── images/
        ├── schematic.png             # Schematic preview
        └── pcb.png                   # PCB preview
```

## Status and roadmap

- [x] Schematic and PCB source in EasyEDA Pro
- [x] Repository documentation and non-commercial license
- [ ] Schematic PDF export
- [ ] Gerber and drill export
- [ ] BOM and pick-and-place export
- [ ] Hardware bring-up and validation
- [ ] Firmware
- [ ] Photos of the assembled prototype

Firmware, manufacturing validation, and fabrication exports are **not** part of this initial release.

## Contributing

Issues and suggestions are welcome once the GitHub repository is published. Please keep contributions consistent with the non-commercial license below. By submitting a contribution, you agree that it is licensed under **CC BY-NC-SA 4.0**.

## License

**Copyright © 2026 POLE Engineering.**

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** license (**CC BY-NC-SA 4.0**). The full legal code is in [`LICENSE`](LICENSE).

You are free to:

- **Share** — copy and redistribute the material in any medium or format.
- **Adapt** — remix, transform, and build upon the material.

Under the following terms:

- **Attribution** — Give appropriate credit to **POLE Engineering**, provide a link to the license, and indicate if changes were made.
- **NonCommercial** — You may not use the material for commercial purposes.
- **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license.

**Commercial use:** Commercial use, manufacturing for sale, or redistribution as part of a commercial product is **not permitted** under this license. For a separate commercial license, contact the maintainer through GitHub Issues.

**Open-source / open-hardware note:** This project is *source-available* and *non-commercial*. It does not meet the OSI Open Source Definition or the Open Source Hardware Definition, both of which allow commercial use. CC licenses are also not patent licenses and were not drafted specifically for hardware design files; seek legal advice if you need certainty for a particular use.

**No warranty:** The design, documentation, and source files are provided “as is”, without warranty of any kind. POLE Engineering is not liable for any damage, injury, or loss arising from their use. Lithium battery circuits and motor power stages can be hazardous; verify the design independently before building or using it.

## Acknowledgements

Designed by **POLE Engineering** (Türkiye, 2026). EasyEDA and EasyEDA Pro are products of their respective owners. All other trademarks are the property of their respective owners.
