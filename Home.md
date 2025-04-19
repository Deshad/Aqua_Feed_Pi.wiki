Aqua Feed Pi Wiki

Home

Welcome to Aqua Feed Pi! 🐠

For the people who love their goldies but can’t always be there—Aqua Feed Pi ensures your fish are fed, happy, and thriving, even when you're away!

This project automates fish feeding using a PIR sensor and camera to detect fish activity. Built on Raspberry Pi, it provides an intelligent feeding solution to keep your aquarium ecosystem balanced and healthy.
![3D Representation of AquaMatic ](https://github.com/Deshad/Aqua_Feed_Pi/blob/main/images/povAqua.jpeg)

Project Inspiration
The idea for this project originated when one of our team members observed a staff member at a hotel restaurant meticulously maintaining a large aquarium. Upon inquiring, we learned that approximately 20% of the staff’s shift was dedicated solely to feeding the fish and monitoring tank conditions. Given the size of the aquarium, this repetitive task consumed significant time and effort. Recognizing an opportunity for automation, we developed a Raspberry Pi-based smart aquarium feeding and monitoring system to streamline the process.

System Overview
Our solution integrates computer vision, sensor feedback, and IoT automation to achieve the following:

Automated Fish Detection & Feeding

An IR sensor triggers the system when motion is detected near the feeding area.

A Pi Camera then uses computer vision to confirm the presence of fish.

If fish are detected, the system activates a high-torque motor at 100% power for 3 seconds, dispensing food via an auger screw mechanism.

Each feeding event is logged with a timestamped image of the fish (saved in an archive/ folder for review).

Water Quality Monitoring (pH Levels)

A pH sensor provides real-time water quality data to the Raspberry Pi.

The system alerts users when pH levels indicate pollution (e.g., due to fish waste), signaling the need for a water change.

User Control Dashboard

Web Interface Features:

Automatic Mode: Enables/disables fish detection-based feeding.

Manual Feed Button: Overrides automation to dispense food on demand.

Feeding Log: Displays timestamps of the last automated/manual feeding events.

pH Monitoring: Shows real-time pH values and a 10-minute trend graph for proactive maintenance.

Technical Workflow
Trigger Phase: IR sensor detects motion → Pi Camera captures images.

Detection Phase: OpenCV-based algorithm verifies fish presence.

Action Phase:

If fish are confirmed, the motor dispenses food.

If pH exceeds safe thresholds, the system notifies the user.

Data Logging: All events (feedings, pH readings) are timestamped and archived.

Key Innovations
Energy Efficiency: IR sensor reduces unnecessary camera activation.

Fail-Safe Design: Manual mode ensures feeding during edge cases (e.g., false negatives in detection).

Scalability: Modular design adapts to tanks of varying sizes.

