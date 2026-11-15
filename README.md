# STM32-Based Quadcopter

**Independent Project | 2026 – Present | Ongoing**

## Overview

Design and development of a quadcopter with a custom STM32-based flight controller from scratch.

The project combines mechanical design, embedded programming, sensor integration and control systems, with the long-term goal of implementing stable and autonomous flight.

The quadcopter is being developed c[Drone_Hardware.pdf](https://github.com/user-attachments/files/34878417/Drone_Hardware.pdf)
ollaboratively, with mechanical design in Onshape and embedded system development using STM32 microcontrollers.

## System Architecture

The planned flight control system consists of:

- **Microcontroller:** STM32-based flight controller
- **Sensors:**
  - Inertial Measurement Unit (IMU) for attitude estimation
  - Barometric pressure sensor for altitude estimation
  - Laser distance sensor for ground distance measurement
- **Remote Control:** ExpressLRS (ELRS) receiver
- **Motor Control:** Electronic Speed Controllers (ESCs) and brushless motors
- **Power System:** LiPo battery and power distribution


## Development

### Mechanical Design
<img width="1706" height="1024" alt="cadv1" src="https://github.com/user-attachments/assets/f09b55d0-3d6b-48f4-bb53-9b77c2b39c9f" />

Collaborative development of the quadcopter's mechanical structure using Onshape, including component placement, assembly and integration of the propulsion and electronic systems.

### Embedded Systems & Electronics

Development of an STM32-based flight controller, including microcontroller configuration, sensor interfaces and communication with the electronic components.

Electrical schematics are being developed using KiCad.
[Drone_Hardware.pdf](https://github.com/user-attachments/files/34878422/Drone_Hardware.pdf)
<img width="1374" height="956" alt="image" src="https://github.com/user-attachments/assets/5c80e064-655e-4ab6-b449-d4953f05abb1" />


### Flight Control

The flight control system uses IMU measurements for attitude estimation and closed-loop flight stabilization.

## Project Status

**Ongoing development**

Current focus:
- Mechanical design and assembly
- Electronics and wiring
- STM32 configuration and embedded programming
- Sensor and actuator integration

Planned next steps:
- Sensor calibration and attitude estimation
- Implementation and tuning of flight controllers
- Flight testing and stabilization
- Exploration of autonomous flight capabilities

## Technologies

- **Embedded Systems:** STM32, STM32CubeMX, C/C++
- **Sensors & Communication:** IMU, ExpressLRS, Barometric pressure sensor, laser distance sensor
- **Actuation:** Brushless motors, ESCs
- **Mechanical Design:** Onshape
- **Electronics:** KiCad
- **Control:** Feedback control, PID

## Project Context

Independent engineering project developed outside university coursework, with a focus on practical robotics, embedded systems and flight control.
