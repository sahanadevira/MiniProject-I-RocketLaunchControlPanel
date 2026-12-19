# Rocket Launch Control Panel

A hardware-based rocket launch control panel designed to demonstrate countdown sequencing, launch authorization, safety interlocks and abort operations using digital electronics.

## Project Overview

The Rocket Launch Control Panel is an electronics-based prototype that simulates the control operations involved in a rocket launch sequence.

The system integrates timer circuits, digital counters, logic gates, display units, LEDs and a servo motor to demonstrate different stages of the launch-control process.

The project was designed and implemented using individual electronic components and ICs on a breadboard.

## Project Features

- Automated countdown sequence.
- Seven-segment display for countdown indication.
- Launch authorization mechanism.
- Abort operation for interrupting the launch sequence.
- LED-based status indications.
- Servo motor activation.
- Hardware-based digital logic control.

## Hardware Components

| Component | Function |
|---|---|
| NE555 Timer IC | Clock and PWM signal generation |
| 74LS192 | Up/down decade counter |
| 74LS47 | BCD-to-seven-segment decoder |
| 74LS08 | AND logic operations |
| 74LS32 | OR logic operations |
| 74LS04 | NOT logic operations |
| Seven-Segment Display | Countdown indication |
| LEDs | Status indication |
| SG90 Servo Motor | Mechanical actuation |

## Circuit Design and Implementation

The project was designed by integrating individual timer circuits, counter circuits and logic-gate configurations to achieve the required launch-control sequence.

The complete hardware implementation was assembled and tested on a breadboard.

## Working Principle

The system uses timer-generated signals to control the countdown sequence. The digital counter processes the clock pulses, while the decoder drives the seven-segment display to indicate the countdown values.

Logic gates are used to implement the required control conditions and safety-related operations. The system also incorporates LED indicators and a servo motor to demonstrate launch authorization and mechanical actuation.

## Project Outcomes

The completed prototype demonstrates the integration of timing circuits, digital logic, counting mechanisms, display interfacing and electromechanical actuation in a hardware-based launch control system.

## Future Improvements

- PCB-based implementation.
- Improved hardware integration.
- Enhanced monitoring and control mechanisms.

## Demo
![Project Demo](github_demo.gif)
---

Project Domain: Electronics and Communication Engineering

Implementation: Hardware / Digital Electronics
