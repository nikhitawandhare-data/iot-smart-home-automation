# IoT-Based Smart Home Automation System

## Project Overview
This project focuses on developing an IoT-based smart home automation system using the ESP32 microcontroller. The proposed system aims to provide convenient appliance control, monitor electrical power consumption, and detect LPG gas leakage to improve household safety.
## System Block Diagram

The system uses the ESP32 as its main controller. It receives inputs from the gesture and gas sensors, monitors electrical parameters, controls connected loads, and communicates with the Blynk IoT dashboard through Wi-Fi.

![System Block Diagram](documentation/system-block-diagram.jpeg)

## Problem Statement
Traditional home automation systems often provide limited control and monitoring capabilities. This project aims to integrate appliance control, power monitoring, and gas leakage detection into a single IoT-based system.

## Key Features
- **Multi-Mode Appliance Control:** Control home appliances through multiple operating modes.
- **Power Monitoring:** Monitor electrical power consumption.
- **LPG Leakage Detection:** Detect potential LPG gas leakage.
- **Alert Mechanism:** Generate alerts when gas leakage is detected.
- **ESP32-Based System:** Use an ESP32 microcontroller as the main control unit.

## Proposed Technologies
- ESP32 Microcontroller
- IoT Communication
- Sensors and Electronic Components
- Embedded C / Arduino IDE
## Hardware Components

The proposed system uses the following hardware components:

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| PAJ7620U2 | Contactless gesture recognition |
| INA219 | DC voltage and current monitoring |
| MQ-6 | LPG gas detection |
| 4-Channel Relay Module | Appliance switching |
| Buzzer | Audible gas leakage alert |
| LED and Resistor | Visual warning indicator |
| Regulated DC Supply | Power supply |
| DC Demonstration Loads | Demonstration of appliance control |
| Connecting Wires and Enclosure | Circuit connections and assembly |


## Project Objectives
1. Develop a smart home appliance control system.
2. Integrate power monitoring functionality.
3. Implement LPG leakage detection.
4. Provide alerts for improved household safety.
5. Explore IoT-based home automation.
## Simulation and Results

The proposed system was simulated using the Wokwi ESP32 simulator and integrated with the Blynk IoT platform.

### Simulation Results

- **Load Control:** Successfully demonstrated independent ON/OFF control of four simulated loads using push buttons and LEDs.
- **Gas Leakage Alert:** The threshold-based gas-alert logic passed 20 out of 20 simulated checks.
- **Power Monitoring:** Simulated voltage, current and power calculations were verified using variable input values.
- **Energy Monitoring:** Accumulated energy increased with simulated power consumption.
- **IoT Communication:** ESP32 successfully connected to Blynk Cloud.
- **Remote Monitoring:** Load states and simulated electrical and gas readings were displayed on the Blynk dashboard.

### Simulation Tools

- Wokwi ESP32 Simulator
- Arduino Framework
- Blynk IoT Cloud

**Note:** These results are based on software simulation. Physical sensor accuracy, hardware performance and real-world testing are planned for Phase II.

## Project Status
**Currently in Progress – Major Project Phase I**

The project is under development. Hardware integration, programming, testing, and system implementation will be updated as development progresses.

## Applications
- Residential home automation
- Smart appliance management
- Household energy monitoring
- LPG leakage warning systems

## Contributors
Final-Year Electronics and Telecommunication Engineering Students  
Government College of Engineering, Chandrapur
