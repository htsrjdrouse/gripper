# Laboratory Robotic Gripper

A stepper motor-driven robotic gripper designed for 3D printer toolhead mounting, specifically engineered for laboratory automation tasks like handling plates, tubes, and other lab equipment.

## Overview

This gripper system is designed as a precision tool for laboratory automation, capable of being mounted on 3D printer toolheads for automated sample handling. While initially developed as a standalone project, it's intended to eventually integrate with the [Rister Toolchanger](https://github.com/htsrjdrouse/rister-toolchanger) system for multi-tool laboratory automation workflows.

The gripper uses a stepper motor drive system for precise positioning and reliable gripping force, making it suitable for handling delicate laboratory items like petri dishes, test tubes, sample plates, and similar equipment.

## Key Features

- **Stepper Motor Control**: Precise positioning with configurable acceleration and speed
- **Laboratory-Safe Design**: Built specifically for handling lab equipment and samples
- **3D Printer Integration**: Designed to mount on standard 3D printer toolheads
- **Serial Command Interface**: G-code style commands for easy integration
- **Homing Capability**: Automatic calibration with limit switch feedback
- **Modular Design**: Compatible with toolchanger systems for automated tool switching

## Hardware Components

### Mechanical Parts

The gripper consists of several 3D-printed components that work together to create a reliable gripping mechanism:

| Component | STL File | Preview | Description |
| --------- | -------- | ------- | ----------- |
| **Track System** | [`gripper_track_12.8.stl`](stls/gripper_track_12.8.stl) | ![](images/gripper_track_12.8.png) | Linear guide track for gripper arm movement |
| **Gripper Paddles** | [`gripper_paddles.stl`](stls/gripper_paddles.stl) | ![](images/gripper_paddles.png) | Contact surfaces for gripping objects |
| **Gripper Arm** | [`gripperarm.stl`](stls/gripperarm.stl) | ![](images/gripper_arm.png) | Main actuating arm assembly |
| **Pulley System** | [`gripper_pulley_display_prep.stl`](stls/gripper_pulley_display_prep.stl) | ![](images/gripper_pulley_display_prep.png) | Belt-driven actuation mechanism |
| **Motor Mount** | [`gripper_nema_motormount.stl`](stls/gripper_nema_motormount.stl) | ![](images/gripper_nema_motormount.png) | NEMA stepper motor mounting bracket |
| **Pusher Arms** | [`left_gripper_pusher_longer.stl`](stls/left_gripper_pusher_longer.stl)<br/>[`right_gripper_pusher_longer.stl`](stls/right_gripper_pusher_longer.stl) | ![](images/gripper_pusher_longer.png) | Extended reach pusher mechanisms |

### Electronics

The gripper is controlled by an Arduino-compatible microcontroller with a custom PCB design for stepper motor control and sensor interfacing.

![PCB Design](images/gripper_pcb.png)

**Key electronic components:**
- Stepper motor driver (compatible with NEMA motors)
- Limit switch for homing
- Serial communication interface
- Enable/disable control for motor power management

## Assembly Photos

The following images show the assembled gripper in various stages and configurations:

<div align="center">

![Gripper Assembly 1](images/gripper_pic1.png) ![Gripper Assembly 2](images/gripper_pic2.png)

![Gripper Assembly 3](images/gripper_pic3.png) ![Gripper Assembly 4](images/gripper_pic4.png)

![Gripper Assembly 5](images/gripper_pic5.png)

</div>

## Software Control

The gripper uses a G-code style command interface for precise control. The firmware is based on the AccelStepper library and provides the following capabilities:

### Supported Commands

- **G1E[position]S[speed]A[acceleration]**: Move to absolute position with specified speed and acceleration
- **G28E0**: Home the gripper (find zero position using limit switch)
- **M114**: Report current position
- **READINPUT**: Check limit switch status
- **INFO**: Return device identifier

### Key Parameters

```cpp
const float stepsperul = 131.53; // Resolution for 1ml disposable syringes
// const float stepsperul = 272.12; // Alternative: 250ul glass syringe resolution
```

The firmware is calibrated for precise positioning suitable for laboratory applications, with configurable resolution based on the specific application requirements.

## File Downloads

- **Complete Project Files**: ![Gripper Files](gripper_files.zip)
- **Additional Resources**: ![More Files](gripper.zip)

## Future Development

This gripper is designed to integrate with the [Rister Toolchanger](https://github.com/htsrjdrouse/rister-toolchanger) system, enabling:

- **Automated Tool Switching**: Hot-swappable gripper tools for different lab tasks
- **Multi-Sample Workflows**: Coordinated handling of multiple samples and equipment
- **Integration with Lab Automation**: Compatible with existing laboratory robotics workflows

## Getting Started

1. **Print the STL files** using standard 3D printing parameters (PLA/PETG recommended)
2. **Assemble the mechanical components** following the images as reference
3. **Install the electronics** using the PCB design and wiring diagrams
4. **Upload the firmware** to your Arduino-compatible controller
5. **Calibrate the system** using the G28E0 homing command
6. **Test with simple commands** before integrating into larger automation systems

## Contributing

This project is part of a larger laboratory automation ecosystem. Contributions, improvements, and adaptations are welcome, especially those that enhance compatibility with the Rister Toolchanger system or expand laboratory automation capabilities.

---

*This gripper represents a step toward accessible laboratory automation, bringing precision robotics capabilities to standard 3D printing platforms.*
