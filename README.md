# IoT-Based Water Quality Monitoring System

## Project Overview
A prototype water-quality monitoring system implemented with an ESP32 and connected sensors. It displays sensor readings on a web dashboard that can be opened from a smartphone browser over the ESP32's Wi-Fi connection.

## Hardware Components
- ESP32 development board
- pH sensing module
- TDS sensor
- Waterproof metal-probe temperature sensor
- Buzzer
- Breadboard and jumper wires

## Features
- Monitors pH-related, TDS and temperature readings
- Uses the ESP32's built-in Wi-Fi capability
- Provides a browser-based dashboard for smartphone access
- Was tested at different locations around the college campus

## How It Was Used
1. Power the ESP32 and sensor setup.
2. Connect a smartphone to the Wi-Fi network provided by the ESP32.
3. Open the local web address in the phone's browser.
4. View the readings shown on the dashboard.

## Implementation Notes
The hardware was assembled and tested as a working prototype. The software was implemented with the help of reference code and adapted for the project. The source code is not currently included in this repository.

## Hardware Demonstration
![Water quality monitoring hardware setup](images/water-quality-monitoring-setup.webp)

## Example Dashboard Snapshot
The shared demonstration photograph shows one reading snapshot:
- TDS: 164 ppm
- Estimated pH: 7.37
- Temperature: 28.4 °C

These are example displayed readings from the photographed test, not certified water-quality results. Sensor calibration and testing against reference instruments are required before drawing conclusions about water safety.

## Project Status
Hardware implementation and practical campus testing completed. Source-code reconstruction and verification are pending.
