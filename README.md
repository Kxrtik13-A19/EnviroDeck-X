============================================================
      ______           _           _____             _
     |  ____|         (_)         |  __ \           | |
     | |__   _ ____   _ _ __ ___  | |  | | ___  ___| | __
     |  __| | '_ \ \ / | '__/ _ \ | |  | |/ _ \/ __| |/ /
     | |____| | | \ V /| | | (_) || |__| |  __/ (__|   <
     |______|_| |_|\_/ |_|  \___/ |_____/ \___|\___|_|\_\
============================================================
              // C E N T R A L  C O M M A N D //
                   [ P E R I M E T E R: ARMED ]

# 🌍 EnviroDeck X: The Cybernetic Control Hub

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![Hardware](https://img.shields.io/badge/Hardware-X--Tier-blue) ![License](https://img.shields.io/badge/License-MIT-purple)

**EnviroDeck X** is an advanced, fully custom hardware command center designed for the Stardance X-Tier track. Bridging the gap between software macro execution and physical environment automation, this device acts as a low-level bridge for triggering digital commands, polling environmental sensors, and actuating physical security mechanisms. 

---

## 📑 Table of Contents
1. [System Architecture](#-system-architecture)
2. [Key Features](#-key-features)
3. [Exhaustive Bill of Materials (BOM)](#-exhaustive-bill-of-materials-bom)
4. [Hardware Design & Assembly](#-hardware-design--assembly)
5. [Firmware Configuration](#-firmware-configuration)
6. [Pinout & I/O Mapping](#-pinout--io-mapping)
7. [Future Roadmap](#-future-roadmap)

---

## 🏗️ System Architecture

The EnviroDeck X is built around a central microcontroller (RP2040) utilizing a custom PCB designed in KiCad. The architecture is split into three primary subsystems:
*   **Input Matrix System:** A diode-protected multiplexed grid handling debounced mechanical switch interrupts.
*   **Environmental Polling System:** An I2C and Analog/Digital hybrid bus that asynchronously polls temperature, humidity, and photoresistor states.
*   **Actuation & Output System:** A PWM-driven output channel for micro-servos and an I2C-driven 16x2 LCD for real-time human-readable telemetry.

---

## ✨ Key Features

### ⌨️ Mechanical Input & Control
*   **6-Key Custom Matrix:** Fully programmable Cherry MX-style switches mapped for OS shortcuts, IDE macros, and media control.
*   **Anti-Ghosting Integration:** Hardware-level 1N4148 diode protection on every switch to prevent matrix ghosting during simultaneous keypresses.
*   **Precision Rotary Input:** An integrated rotary encoder configured for high-resolution scrolling, volume adjustment, or real-time servo angle manipulation.

### 🌐 Environmental & Security Automation
*   **Live Telemetry Dashboard:** A top-mounted 16x2 I2C LCD screen rendering real-time data from all connected sensors.
*   **Laser Tripwire Integration:** Dedicated logic to monitor an LDR (Photoresistor) paired with a laser diode, acting as a physical perimeter security loop.
*   **Climate Tracking:** Integration with DHT-series sensors to track room temperature and ambient humidity.
*   **Physical Actuation:** PWM signal generation to drive external SG90 servo motors, allowing the deck to physically trigger latches, flags, or locks.

### 🛠️ Custom PCB & Enclosure
*   **External I/O Breakouts:** The PCB is routed with dedicated female headers on the flanks, allowing sensors to be plugged in dynamically without opening the chassis.
*   **Ergonomic Bezel Design:** The 3D-printed enclosure features a precise 15-degree tilt for typing comfort and a specialized mounting bracket for the LCD screen.

---

## 🛒 Exhaustive Bill of Materials (BOM)

To manufacture the custom PCB and assemble the physical unit, the following components are requested for Stardance funding:

| Component Category | Specific Item | Qty | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **Processing** | Raspberry Pi Pico (RP2040) | 1 | Dual-core ARM Cortex-M0+ for parallel matrix scanning and sensor polling. |
| **Switches** | Gateron / Cherry MX Switches | 6 | Tactile/Linear mechanical inputs. |
| **Keycaps** | 1U Blank PBT Keycaps | 6 | Durable caps for the macro keys. |
| **Passive Logic** | 1N4148 Diodes | 6 | Essential for N-key rollover / anti-ghosting. |
| **Rotary Control** | EC11 Rotary Encoder + Knob | 1 | Endless rotary input with a push-button switch. |
| **Display** | 16x2 LCD + I2C Backpack | 1 | Low-pin-count visual data output. |
| **Climate Sensor** | DHT11 / DHT22 Module | 1 | Ambient room data collection. |
| **Security Loop** | LDR (Photoresistor) | 1 | Detects the interruption of the laser perimeter. |
| **Security Loop** | Laser Diode / Emitter | 1 | Provides the focused beam for the LDR. |
| **Actuator** | SG90 Micro Servo | 1 | Physical response mechanism. |
| **Manufacturing** | Custom PCB (JLCPCB) | 5 | 1.6mm FR4, custom routed board. |
| **Hardware** | M3 Screws & Brass Inserts | 1 | Enclosure assembly hardware. |
| **Filament** | 1kg Spool (PLA/PETG) | 1 | Material for the 3D printed housing. |

---

## 📐 Hardware Design & Assembly

### 1. PCB Routing (KiCad)
The PCB is the backbone of the EnviroDeck. It is a 2-layer board. The top layer handles the mechanical switch footprints and the rotary encoder. The bottom layer handles the RP2040 footprint and the intricate I2C/GPIO routing to the external headers.
*   *Gerber files can be found in the `/Production` folder.*

### 2. 3D Printed Enclosure
The case is designed using a "sandwich" mounting style. 
*   **Top Plate:** 1.5mm thick with precision 14x14mm square cutouts spaced 19.05mm apart to securely clip the mechanical switches.
*   **Bottom Chassis:** Houses the brass threaded inserts and features strategic cutouts for the external sensor header pins.
*   *STEP and STL files can be found in the `/CAD` folder.*

---

## 💻 Firmware Configuration

The firmware is written directly for the RP2040, prioritizing low latency. 

### Development Environment Setup
1. Clone this repository.
2. Open the `/Firmware` directory in VS Code.
3. Install the recommended C++ / MicroPython toolchain for the RP2040.
4. Modify the `matrix_config.h` (or `.py` equivalent) to map your specific keystrokes.

### Flashing the Device
1. Hold the `BOOTSEL` button on the Raspberry Pi Pico while plugging it into your computer via USB.
2. The Pico will mount as a mass storage device.
3. Drag and drop the compiled `.uf2` file into the drive. The device will automatically reboot and begin executing the EnviroDeck logic.

---

## 🔌 Pinout & I/O Mapping

| RP2040 Pin | Component / Function | Protocol |
| :--- | :--- | :--- |
| `GP0` | I2C SDA (LCD) | I2C |
| `GP1` | I2C SCL (LCD) | I2C |
| `GP2 - GP4` | Matrix Columns (1-3) | Digital Out |
| `GP5 - GP6` | Matrix Rows (1-2) | Digital In (Pull-up) |
| `GP10` | Rotary Encoder Pin A | Interrupt |
| `GP11` | Rotary Encoder Pin B | Interrupt |
| `GP15` | SG90 Servo PWM Signal | PWM |
| `GP26` | LDR (Laser Tripwire) | Analog In (ADC) |
| `GP27` | DHT11 Sensor Data | Digital One-Wire |

---

## 🚀 Future Roadmap

While the current X-Tier iteration focuses on localized environmental monitoring and automation, future firmware and hardware revisions will target:
- [ ] **WiFi Implementation:** Swapping the RP2040 for an ESP32 to push telemetry data to a local server.
- [ ] **Dynamic Keymaps:** Adding an EEPROM module to allow changing macro profiles on the fly without reflashing the device.
- [ ] **Expanded Matrix:** Designing a V2 PCB to accommodate a 12-key setup.

---
