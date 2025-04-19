

# Aqua Feed Pi - Complete Hardware Setup Guide

![System Assembly Diagram](https://github.com/Deshad/Aqua_Feed_Pi/blob/main/images/Project%20Image.jpg)

## 📋 Table of Contents
- [Component List](#-component-list)
- [3D Printed Parts](#-3d-printed-parts)
- [Assembly Instructions](#-assembly-instructions)
- [Wiring Diagram](#-wiring-diagram)
- [Power Requirements](#-power-requirements)
- [Troubleshooting](#-troubleshooting)
- [Where to Buy](#-where-to-buy)

## 🛒 Component List

### Core Electronics
| Component | Price | Link | Specifications | Notes |
|-----------|-------|------|----------------|-------|
| **Raspberry Pi 5** | £79 | [RPi Official Store](https://www.raspberrypi.com/products/raspberry-pi-5/) | 4GB RAM, Broadcom BCM2712 | Active cooling recommended |
| **PIR Motion Sensor** | £3.50 | [The Pi Hut](https://thepihut.com/products/breadboard-friendly-mini-pir-motion-sensor-with-3-pin-header) | HC-SR505, 3.3V-5V | Adjustable sensitivity |
| **Analog pH Sensor Kit** | £31.05 | [Farnell UK](https://uk.farnell.com/dfrobot/sen0161-v2/analogue-ph-sensor-meter-kit-v2/dp/3769978) | Range: 0-14pH, ±0.1pH accuracy | Includes probe and BNC connector |
| **Raspberry Pi Camera** | £25 | [The Pi Hut](https://thepihut.com/products/raspberry-pi-noir-camera-module) | 8MP, 1080p30 | Waterproof case recommended |
| **Camera Cable** | £2.70 | [The Pi Hut](https://thepihut.com/products/camera-adapter-cable-for-raspberry-pi-5) | 1m length | Pi 5 compatible |
| **DC Motor** | £6.99 | [Switch Electronics](https://www.switchelectronics.co.uk/products/medium-torque-round-dc-motor-1-5v-to-4-5v-6600rpm) | 4.5V, 6600RPM | Requires MOSFET control |
| **ADS1115 ADC** | £8.99 | [Amazon UK](https://www.amazon.co.uk/Digital-ADS1115-4-Channel-Development-Converter/dp/B07QQTGC3W) | 16-bit, 4-channel | I2C interface |

### Additional Requirements
- **Power Supply**: 5V 3A USB-C for Raspberry Pi 5
- **Breadboard & Jumper Wires**: Standard 400-point breadboard
- **MOSFET Module**: For motor control (e.g., IRLB8721PbF)
- **Waterproof Enclosure**: For pH sensor electronics

## 🖨️ 3D Printed Parts
All STL files are available in the [`3D_Files`](https://github.com/YourUsername/Aqua_Feed_Pi/tree/main/3D_Files) directory.

| Part Name | Filament Type | Print Time | Supports Needed |
|-----------|--------------|------------|-----------------|
| Feed_Hopper.stl | PETG | 2h15m | No |
| Motor_Bracket.stl | PLA+ | 45m | Yes |
| Camera_Housing.stl | ASA | 3h30m | Yes |
| Sensor_Mount.stl | PETG | 1h10m | No |

**Printing Recommendations:**
- Use Bambu Lab X1 Carbon or P1S printer
- Slice with [Bambu Studio](https://bambulab.com/en-gb/download)
- Default 0.2mm layer height
- 20% infill for structural parts

## 🔧 Assembly Instructions

### Step 1: Mechanical Assembly
1. **Mount the Motor**:
   - Secure the DC motor to the 3D printed bracket using M3 screws
   - Attach the auger screw to the motor shaft
   - Position the feed hopper above the motor

2. **Camera Installation**:
   - Place the Pi Camera in the waterproof housing
   - Position at a 30° angle facing the feeding area
   - Secure with the included mounting clips

### Step 2: Electronic Connections
```cpp
// Wiring Guide (simplified)
// PIR Sensor: VCC → 5V, OUT → GPIO17, GND → GND
// pH Sensor: V+ → 3.3V, GND → GND, OUT → ADS1115 A0
// Motor: Positive → MOSFET Drain, Negative → GND
// ADS1115: SDA → GPIO2, SCL → GPIO3