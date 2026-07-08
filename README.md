# 🕹️ ESP32 Retro Tetris Console Engine

[![Platform: Wokwi](https://img.shields.io/badge/Simulation-Wokwi-blueviolet?style=flat-square)](https://wokwi.com)
[![Hardware: ESP32](https://img.shields.io/badge/Hardware-ESP32-blue?style=flat-square)](https://www.espressif.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

A high-performance embedded systems implementation of the classic Tetris game engine written in C++ for the ESP32 microcontroller platform. This project features real-time piece transformations, grid boundary calculation, and smooth frame rendering options using physical micro-displays and addressable LED matrices.

## 📂 Repository Structure
```text
├── .github/               # GitHub actions & workflows
├── src/                   # Source firmware code (.ino / .cpp)
├── docs/                  # Detailed engineering schematics
│   ├── HARDWARE_SETUP.md  # Detailed pinouts & wiring matrix
│   └── ARCHITECTURE.md    # Software architecture & game loop details
├── diagram.json           # Wokwi simulation hardware config
└── README.md              # Main project landing page---

### File 2: `docs/HARDWARE_SETUP.md`
*Place this file inside a subfolder named `docs/` to keep your repo organized.*

```markdown
# 🔌 Hardware Reference Manual

This document details the hardware configurations, pin definitions, and wiring constraints required to deploy the Tetris Engine natively onto an ESP32 micro-controller board linked to an ILI9341 2.8" color display.

## System Bus Configuration Matrix

| ESP32 Development Pin | ILI9341 Color TFT Pin | Analog Joystick Breakout Pin | System Wire Functional Purpose |
| :---: | :---: | :---: | :--- |
| `3V3` | `VCC` | `VCC` | Dedicated 3.3V System Rails |
| `GND` | `GND` | `GND` | Common Reference Ground Link |
| `GPIO 15` | `CS` | — | Active-Low SPI Peripheral Select Line |
| `GPIO 2` | `DC` | — | Instruction/Data Boundary Bus Splitter |
| `GPIO 18` | `SCK` | — | Master Hardware SPI Synchronization Clock |
| `GPIO 23` | `SDI (MOSI)` | — | Master Out Slave In Serial Command Stream |
| `GPIO 34` | — | `VERT` | ADC Input Channel tracking vertical shifts |
| `GPIO 35` | — | `HORZ` | ADC Input Channel tracking horizontal shifts |

## ⚠️ Key Considerations
* **Hardware SPI Perks:** By locking the display lines explicitly into `GPIO 18` and `GPIO 23`, the microcontroller forces native silicon acceleration instead of slow software bit-banging, enabling high visual frame rates.
* **Power Constraints:** When building this in the physical world, ensure your 3.3V rail can supply up to 150mA for the display backlight without causing brown-out reboots on the ESP32.