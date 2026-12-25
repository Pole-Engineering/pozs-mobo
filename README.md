<div align="center">

# POZS MOBO

**Source-available, non-commercial closed-loop controller board for motorized camera sliders.**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
![Status](https://img.shields.io/badge/status-abandoned%20%2F%20unmaintained-red)
![Prototype](https://img.shields.io/badge/revision-v0.01%20prototype-orange)
![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro%204.1.140-blue)

[Overview](#overview) · [Features](#features) · [Hardware files](#hardware-files) · [Project status](#project-status) · [License](#license)

</div>

![POZS MOBO schematic](docs/images/schematic.png)

> [!CAUTION]
> **Abandoned / unmaintained project.** POZS MOBO is **no longer developed, tested, or supported**. It is published as-is for reference only. Some parts of the design may be wrong, unfinished, or inconsistent, and the schematic and PCB may contain mistakes or unclear sections. Do not treat this repository as a validated reference design. Review, verify, and correct everything independently before using or fabricating it.

## Overview

POZS MOBO is the controller board for a motorized camera slider with three motion channels: **S** (slide), **P** (pan), and **T** (tilt). It combines an ESP32 module, three TMC2209 stepper drivers, and AS5600 magnetic-encoder feedback to provide the hardware platform for closed-loop motion control.

The design was created in **EasyEDA Pro 4.1.140**. The editable source and an exported schematic PDF are included in this repository. Firmware, Gerber/drill files, BOM, pick-and-place data, and manufacturing validation are not included.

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

Connector references, pin numbering, and jumper settings are shown in the [schematic PDF](hardware/exports/schematic/pozs_mobo-schematic.pdf) and the EasyEDA source. Because the project is unmaintained, the schematic may contain errors or unclear sections; verify it against the PCB and your own review.

## Hardware files

| Deliverable | Status |
| --- | --- |
| EasyEDA Pro source (`hardware/easyeda/pozs_mobo.epro2`) | ✅ Included |
| Schematic PDF (`hardware/exports/schematic/pozs_mobo-schematic.pdf`) | ✅ Included |
| Schematic preview (`docs/images/schematic.png`) | ✅ Included |
| PCB preview (`docs/images/pcb.png`) | ✅ Included |
| Gerber and drill files | ❌ Not included |
| BOM (CSV) | ❌ Not included |
| Pick-and-place / CPL | ❌ Not included |
| Firmware | ❌ Not included |

The schematic PDF is exported from the EasyEDA project. If you intend to fabricate the board, generate and review the remaining fabrication files (Gerber, drill, BOM, and pick-and-place) yourself in EasyEDA Pro, and verify the design independently. See [`hardware/README.md`](hardware/README.md) for details.

To open the design, use **EasyEDA Pro 4.1.140 or newer** and open or import [`hardware/easyeda/pozs_mobo.epro2`](hardware/easyeda/pozs_mobo.epro2).

![POZS MOBO PCB preview](docs/images/pcb.png)

*PCB preview from the EasyEDA project: main controller board on the left and two motor-breakout boards on the right.*

## Repository layout

```text
pozs-mobo/
├── README.md                         # Project overview, warnings, status, and license
├── LICENSE                           # CC BY-NC-SA 4.0 legal code
├── CHANGELOG.md                      # Revision history
├── .gitignore                        # OS and EasyEDA temporary files
├── hardware/
│   ├── README.md                     # Source, export status, and review notes
│   ├── easyeda/
│   │   └── pozs_mobo.epro2           # EasyEDA Pro project archive
│   └── exports/
│       ├── README.md                 # Export status and remaining deliverables
│       └── schematic/
│           └── pozs_mobo-schematic.pdf
└── docs/
    └── images/
        ├── schematic.png             # Schematic preview
        └── pcb.png                   # PCB preview
```

## Project status

**Abandoned / unmaintained.** POLE Engineering is no longer developing, testing, or supporting this project. There is no roadmap, no planned maintenance, and no guaranteed response to issues or pull requests.

**Included in this snapshot:**

- Schematic and PCB source in EasyEDA Pro
- Exported schematic PDF
- Schematic and PCB preview images
- Project documentation and non-commercial license

**Known gaps and cautions:**

- The design is an early v0.01 prototype and may contain errors, unfinished areas, or incorrect component values or connections.
- The schematic and PCB may be inconsistent, incomplete, or unclear in places. Do not assume that either one is the authoritative, error-free version.
- No validation results, test reports, assembled-prototype documentation, or production documentation are included.
- Gerber/drill files, BOM, pick-and-place data, and firmware are not included.
- If you fork or reuse the design, treat it as unverified reference material and check everything independently.

## Contributions

This project is unmaintained. Issues and pull requests are not actively monitored and may not receive a response. You are welcome to fork and adapt the design for non-commercial use under the license below, at your own risk.

## License

**Copyright © 2026 POLE Engineering.**

This project is licensed under **CC BY-NC-SA 4.0** (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International). See [`LICENSE`](LICENSE) for the full legal code.

Commercial use is not permitted. For commercial licensing inquiries, contact POLE Engineering through GitHub Issues; responses are not guaranteed because the project is unmaintained.

## Disclaimer

**No warranty and no support:** This is an abandoned, unmaintained project. The design, documentation, and source files may contain errors or omissions and are provided “as is”, without warranty of any kind. POLE Engineering does not provide support, updates, or corrections, and is not liable for any damage, injury, or loss arising from use of the material. Lithium battery circuits and motor power stages can be hazardous; you are solely responsible for reviewing, verifying, correcting, and testing the design before building or using it.

## Acknowledgements

Designed by **POLE Engineering** (Türkiye, 2026). EasyEDA and EasyEDA Pro are products of their respective owners. All other trademarks are the property of their respective owners.
