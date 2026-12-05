# ESP32-Based Wi-Fi Home Automation System

## Overview

The ESP32-Based Home Automation System is designed to enable wireless control of household electrical appliances using an ESP32-WROOM-32 microcontroller. The proposed system uses two independent 30A relay channels to control an air conditioner and a room heater.

The project focuses on hardware development, particularly custom PCB design using KiCad. The PCB integrates relay driver circuits, optocouplers, power regulation, and the ESP32 module to provide a dedicated hardware platform for home automation.

## Project Objectives

- Design a custom PCB for an ESP32-based home automation system.
- Implement two independent relay switching channels for controlling electrical appliances.
- Integrate optocouplers and transistor-based relay driver circuits.
- Design an onboard power supply and 3.3V voltage regulation circuit.
- Develop a compact PCB layout suitable for the proposed home automation application.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main microcontroller |
| 2 × 30A Relays | Appliance switching |
| PC817 Optocouplers | Signal isolation |
| S8050 Transistors | Relay driver circuits |
| 1N4148 Diodes | Circuit protection |
| AMS1117-3.3V | Voltage regulation |
| HLK-PM01 | AC-to-DC power supply module |
| Custom PCB | Hardware integration |

## System Architecture

The proposed system consists of two independent relay channels controlled by the ESP32.

- **Relay Channel 1:** Intended for air conditioner control.
- **Relay Channel 2:** Intended for room heater control.

The planned communication interface uses Wi-Fi connectivity, with the Blynk mobile application providing separate ON/OFF controls for each appliance.

## PCB Design

The PCB was designed using **KiCad**, covering the following activities:

- Schematic capture and circuit design.
- Component selection and footprint assignment.
- PCB component placement.
- Track routing and PCB layout development.
- Integration of power supply, microcontroller, and relay driver sections.
- 3D PCB visualization and design inspection.

## PCB Design Images

The repository includes the following design references:

- PCB schematic diagram.
- PCB layout and routing.
- 3D front-side PCB rendering.
- 3D back-side PCB rendering.

## Software and Tools

- **PCB Design:** KiCad
- **Microcontroller:** ESP32-WROOM-32
- **Planned Mobile Interface:** Blynk IoT
- **Communication:** Wi-Fi

## Project Status

**Current Stage: PCB Design and Assembly Work**

The custom PCB schematic and layout have been developed in KiCad. Firmware development, Blynk integration, and complete hardware validation remain future implementation activities.

## Future Improvements

- Develop ESP32 firmware for relay control.
- Integrate the Blynk mobile application.
- Implement independent wireless appliance switching.
- Manufacture and test the custom PCB.
- Perform electrical safety and load testing.

## Author

**Ujjwal Ojha**

Electronics and Communication Engineering

