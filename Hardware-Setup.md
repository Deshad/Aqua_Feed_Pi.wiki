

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


## 🖨️ 3D Printed Parts
All STL files are available in the [`3D_Files`](https://github.com/Deshad/Aqua_Feed_Pi/tree/main/3D_Files) directory.


**Printing Recommendations:**
- Use Bambu Lab X1 Carbon or P1S printer
- Slice with [Bambu Studio](https://bambulab.com/en-gb/download)
- Default 0.2mm layer height
- 20% infill for structural parts

## 🔧 Assembly Instructions

## 🏗️ Building the Case

### Printing the Components
- **Print in sections** due to 3D printer size limitations:
  - Base plate (256mm × 256mm maximum)
  - Side panels (print vertically for strength)
  - Top cover with feeding mechanism mount
- **Recommended settings**:
  - Layer height: 0.2mm
  - Wall thickness: 1.2mm
  - Infill density: 30% (rectangular pattern)

### Assembly Process
- **Use marine-grade epoxy** for joining parts:
  1. Apply epoxy to mating surfaces
  2. Clamp parts together for 24 hours
  3. Wipe excess epoxy with isopropyl alcohol
- **Waterproofing**:(If Possible)
  - Apply silicone sealant to all internal seams
  - Consider clear coat spray for exterior protection

## ⚙️ Motor Installation

### Spiral Auger Assembly
1. **Attach spiral to motor shaft**:
   - Use epoxy/glue to secure spiral
   - Apply thread locker (Loctite 243 recommended)
2. **Align feeder tube**:
   - Maintain 1-2mm clearance around spiral
   - Secure with M3 screws through mounting brackets
3. **Test rotation**:
   - Verify smooth movement without vibration
   - Check for binding at different speeds

### Mounting the Motor
- **Installation steps**:
  1. Position motor in 3D-printed mount
  2. Align output shaft with feeder tube centerline
  
- **Vibration isolation**:
  - Add rubber washers under mounting points
  - Consider vibration-damping feet

## 🖥️ Raspberry Pi Installation

### Mounting Procedure
1. **Position the Pi**:
   - Align with pre-printed mounting holes
   - Ensure GPIO pins face outward for easy access
2. **Secure with screws**:
   - Use 4x M2.5 screws (included with Pi case)
   - Add nylon washers to prevent over-tightening
3. **Cable management**:
   - Route cables through designated channels
   - Use zip ties to bundle wires neatly

### Thermal Considerations
- **Active cooling**:
  - Install heatsink on SoC
  - Add 5V fan if enclosure is sealed
- **Ventilation**:
  - Included vent holes near processor and all around the case
  - Avoid blocking airflow with cables

## 📷 Camera & Sensors Installation

### Component Placement
- **Under-feeder mounting**:
  - Pi Camera: Center-aligned with feeding tube (location-at the end of the tube)
  - PIR Sensor: Will be placed behind the camera
  - pH Sensor: wire runs through the designed hole 
- **Wiring channels**:
  - Dedicated tunnels below feeder tube
  - Strain relief at all entry points

### Waterproofing Measures(Additional)
- **Camera**:
  - Use waterproof case with glass lens
  - Apply dielectric grease to connector
- **pH Sensor**:
  - Seal cable entry point with silicone
  - Keep electronics above water line
- **General**:
  - Conformal coating for all PCBs(or epoxy)
  - Waterproof grommets for wire passthroughs

## 🔧 Final Checks
1. **Functional tests**:
   - Verify all components power on
   - Check camera field of view
   - Test feeding mechanism with empty tube first
2. **Safety inspection**:
   - No exposed high-voltage contacts
   - All moving parts properly guarded

### Step 2: Electronic Connections
```cpp
// Wiring Guide (simplified)
// PIR Sensor: VCC → 5V, OUT → GPIO17, GND → GND
// pH Sensor: V+ → 3.3V, GND → GND, OUT → ADS1115 A0
// Motor: Positive → MOSFET Drain, Negative → GND
// ADS1115: SDA → GPIO2, SCL → GPIO3