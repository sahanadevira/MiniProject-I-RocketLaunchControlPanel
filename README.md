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

## System Architecture

![System Block Diagram](05_Assets/Images/system_block_diagram.png)

## Circuit Design and Implementation

The project was designed by integrating individual timer circuits, counter circuits and logic-gate configurations to achieve the required launch-control sequence.

The complete hardware implementation was assembled and tested on a breadboard.

![Breadboard Implementation](05_Assets/Images/breadboard_model.jpg)

## Working Demonstrations

### Countdown Operation

![Countdown Demonstration](05_Assets/GIFs/countdown.gif)

### Launch Authorization

![Launch Authorization](05_Assets/GIFs/authorization.gif)

### Abort Operation

![Abort Demonstration](05_Assets/GIFs/abort_operation.gif)

### Servo Activation

![Servo Demonstration](05_Assets/GIFs/servo_activation.gif)

## Component Documentation

Detailed explanations of the individual ICs and electronic components are available in the following sections:

- [Component Documentation](01_Components/)
- [Circuit Design](02_Circuit_Design/)
- [Circuit Implementation](03_Circuit_Implementation/)
- [Working Demonstrations](04_Working_Demonstrations/)

## Project Outcomes

The completed prototype demonstrates the integration of timing circuits, digital logic, counting mechanisms and electromechanical actuation in a hardware-based launch control system.

## Future Improvements

- PCB-based implementation.
- Improved hardware integration.
- Enhanced monitoring and control mechanisms.

---

**Project Domain:** Electronics and Communication Engineering

**Implementation:** Hardware / Digital Electronics
