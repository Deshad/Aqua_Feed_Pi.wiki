Aqua Feed Pi Wiki

Home

Welcome to Aqua Feed Pi! 🐠

For the people who love their goldies but can’t always be there—Aqua Feed Pi ensures your fish are fed, happy, and thriving, even when you're away!

This project automates fish feeding using a PIR sensor and camera to detect fish activity. Built on Raspberry Pi, it provides an intelligent feeding solution to keep your aquarium ecosystem balanced and healthy.
![3D Representation of AquaMatic ](https://github.com/Deshad/Aqua_Feed_Pi/blob/main/images/Front_Left.jpg)

## 📖 Project Inspiration  
Observing aquarium maintenance challenges at a hotel restaurant, where **20% of staff time was spent manually feeding fish**, we developed this IoT system to automate:  
- 🐟 Scheduled and detection-based feeding  
- 📊 Real-time water pH monitoring  
- 📝 Activity logging with computer vision  

## 🖥️ Raspberry Pi Installation
- [OS installation](https://github.com/Deshad/Aqua_Feed_Pi/wiki/Hardware-Setup#%EF%B8%8F-raspberry-pi-installation)
## 🛠️ Hardware Components  
| Component | Purpose |  
|-----------|---------|  
| Raspberry Pi  | Central controller |  
| Pi Camera | Fish detection via OpenCV |  
| PIR Sensor | Motion trigger for energy efficiency |  
| DC Motor + Auger Screw | Food dispensing mechanism |  
| pH Sensor | Water quality monitoring |  

## 🌟 Key Features  
### 🖥️ Web Dashboard Interface  
- **Automatic Mode**  
  - Computer vision verifies fish presence before feeding  
  - Motor activates for 3 seconds when triggered  
- **Manual Override**  
  - Instant feeding button bypasses detection  
- **Data Visualisation**  
  - Real-time pH graph (10-minute history)  
  - Last feeding timestamp (both auto/manual)  

### 📂 Data Archiving  
- Timestamped images of detected fish (`/archive`)  
- CSV logs of pH readings and feeding events  