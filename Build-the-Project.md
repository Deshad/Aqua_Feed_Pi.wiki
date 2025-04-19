## 🔧 Installation  
```bash
# Clone repository
git clone https://github.com/YourUsername/Aqua_Feed_Pi.git

# Install dependencies
pip install -r requirements.txt  # Includes OpenCV, RPi.GPIO, Flask

# pH Sensor Calibration Guide

![pH Sensor Diagram]()

## 🔧 Hardware Setup
```cpp
// Connection Diagram (ADS1115)
// VDD -> 3.3V
// GND -> GND
// SDA -> GPIO 2 (Pin 3)
// SCL -> GPIO 3 (Pin 5)
[STATUS] Calibrating with pH 7.0...
[READING] ADC: 24576 → Voltage: 1.536V → pH: 7.01
[SUCCESS] New offset: 12.42 (Δ +0.08)
flowchart TD
    A[Start Calibration] --> B{Probe in Solution?}
    B -->|Yes| C[Take 10 ADC Samples]
    B -->|No| D[Alert: Insert Probe]
    C --> E[Calculate Average]
    E --> F{Solution pH}
    F -->|4.0| G[Adjust Slope]
    F -->|7.0| H[Adjust Offset]
    F -->|10.0| I[Verify Linearity]
    G & H & I --> J[Save to Config]
    J --> K[Display Results]

// Before Calibration
static const float SLOPE = -12.5;  
static const float OFFSET = 12.5;

// After Calibration (example)
static const float SLOPE = -12.38;
static const float OFFSET = 12.42;