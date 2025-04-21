

# Aqua Feed Pi - Complete Hardware Setup Guide

![System Assembly Diagram](https://github.com/Deshad/Aqua_Feed_Pi/blob/main/images/Project%20Image.jpg)

## 📋 Table of Contents
- [3D Printed Parts](#-3d-printed-parts)
- [Assembly Instructions](#-assembly-instructions)
- [Wiring Diagram](#-wiring-diagram)
- [Power Requirements](#-power-requirements)
- [Troubleshooting](#-troubleshooting)




## 🖨️ 3D Printed Parts
All STL files are available in the [`3D_Files`](https://github.com/Deshad/Aqua_Feed_Pi/tree/Design3D/Bambu) directory.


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

### Software Installation
1. **Download the official OS installation tool**:
   - https://www.raspberrypi.com/software/
2. **Choose the Raspberry Pi Device**:
   - (To be selected based on your device setup)
3. **Choose OS**:
   - Raspberry Pi OS (64-bit)
4. **Storage selection**:
   - Choose and flash the OS into a new SD card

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
![Schematic Diagram](https://github.com/Deshad/Aqua_Feed_Pi/blob/main/Project%20Details/Schematic_Diagram.png)
```cpp
// Wiring Guide (simplified)
// PIR Sensor: VCC → 3.3V, OUT → GPIO17, GND → GND
// Motor: Positive → 5V, Negative → Transistor Collector, Base → GPIO4, Emitter → GND
// ADS1115: VCC → 3.3V, SDA → GPIO2, SCL → GPIO3, GND → GND
// pH Sensor: V+ → 3.3V, GND → GND, OUT → ADS1115 A0
