<h1 align="center">BucsRobotics2621A-V4-Code</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://www.vexrobotics.com/v5"><img src="https://img.shields.io/badge/platform-VEX%20V5-C8102E" alt="VEX V5" /></a>
</p>

**Key Dependencies:** [VEXcode V5](https://www.vexrobotics.com/vexcode)

**Repository:** [github.com/ArcKnight01/BucsRoboticsV5-version4code](https://github.com/ArcKnight01/BucsRoboticsV5-version4code)

**Documentation:** [Project portfolio](https://www.aidanrc.com/vex-robotics/) · [Project photographs](docs/images/)

VEX V5 competition robot software for Team 2621A, written in C++.

## Table of Contents

- [Description](#description)
- [Hardware Architecture](#hardware-architecture)
- [Wiring](#wiring)
- [Hardware Setup](#hardware-setup)
- [Software Architecture](#software-architecture)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Configuration](#configuration)
- [Authors and Contributors](#authors-and-contributors)
- [References](#references)
- [License](#license)

## Description

C++ code for Phoebe, our Bucs Robotics VEX V5 competition robot (Team 2621A).

From my four years on the team, ending as captain.

![Phoebe competition robot](docs/images/maker-phoebe-robot.webp)

*Phoebe, our VEX Tipping Point competition robot.*

![Phoebe front intake](docs/images/maker-phoebe-intake.webp)

*Phoebe’s intake mechanism. Photographs from the [project portfolio](https://www.aidanrc.com/vex-robotics/).*

## Hardware Architecture

| Subsystem | Description | Interface |
|---|---|---|
| V5 Brain | Robot controller | VEX V5 |
| Drive motors | Four drive actuators | V5 Smart Ports |
| Intake, arm, claw, wrist | Competition mechanisms | V5 Smart Ports |
| Inertial sensor | Orientation sensing | V5 Smart Port |
| Two controllers | Operator input | VEX controller interface |

## Wiring

### Pinout Summary

The archived VEXcode device configuration identifies the following V5 Brain Smart Ports.

| Peripheral | Port(s) | Notes |
|---|---|---|
| Drive motors | 13, 12, 14, 11 | Four drive motors |
| `IntakeMotor` | 17 | Intake |
| `ArmMotors` | 15, 16 | Motor group |
| `ClawMotor` | 20 | Claw |
| `WristMotor` | 9 | Wrist |
| `Inertial` | 18 | Inertial sensor |

The project configuration is recorded in [src/main.cpp](src/main.cpp).

## Hardware Setup

This is the archived VEX competition configuration. The project contains the software device configuration but no separate verified physical wiring diagram, calibration procedure or current hardware setup instructions.

## Software Architecture

- **Language:** C++.
- **Key Libraries:** VEXcode V5.
- **Runtime Orchestration:** [src/main.cpp](src/main.cpp) defines the competition callbacks and main entry point.

### Key Modules

- [`BucsRobotics2621A-V4-Code.v5code`](BucsRobotics2621A-V4-Code.v5code): VEXcode V5 project file.
- [`include/arms.h`](include/arms.h): Declarations for `arms`.
- [`include/autonomousController.h`](include/autonomousController.h): Declarations for `autonomousController`.
- [`include/claw.h`](include/claw.h): Declarations for `claw`.
- [`include/controller-updater.h`](include/controller-updater.h): Declarations for `controller-updater`.
- [`include/inertial.h`](include/inertial.h): Declarations for `inertial`.
- [`include/intake.h`](include/intake.h): Declarations for `intake`.
- [`include/robot-config.h`](include/robot-config.h): Declarations for `robot-config`.
- [`include/setter-functions.h`](include/setter-functions.h): Declarations for `setter-functions`.
- [`include/vector2.h`](include/vector2.h): Declarations for `vector2`.
- [`include/vex.h`](include/vex.h): VEXcode standard includes.
- [`makefile`](makefile): VEX V5 build makefile.
- [`src/arms.cpp`](src/arms.cpp): Implementation of `arms`.
- [`src/claw.cpp`](src/claw.cpp): Implementation of `claw`.

### File Structure

<details>
<summary>Repository file structure</summary>

```text
BucsRobotics2621A-V4-Code/
├── include/
│   ├── arms.h
│   ├── autonomousController.h
│   ├── claw.h
│   ├── controller-updater.h
│   ├── inertial.h
│   ├── intake.h
│   ├── robot-config.h
│   ├── setter-functions.h
│   ├── vector2.h
│   └── vex.h
├── src/
│   ├── arms.cpp
│   ├── claw.cpp
│   ├── controller-updater.cpp
│   ├── inertial.cpp
│   ├── intake.cpp
│   ├── main.cpp
│   └── robot-config.cpp
├── vex/
│   ├── mkenv.mk
│   └── mkrules.mk
├── BucsRobotics2621A-V4-Code.v5code
├── compile_commands.json
├── makefile
└── README.md
```

</details>

## Dependencies

- [VEXcode V5](https://www.vexrobotics.com/vexcode)

## Installation

### 1. Install the toolchain

- [VEXcode V5](https://www.vexrobotics.com/vexcode) (or the VEX extension for VS Code)

### 2. Clone the repository

```bash
git clone git@github.com:ArcKnight01/BucsRoboticsV5-version4code.git
cd BucsRoboticsV5-version4code
```

## Build

Open the `.v5code` project in VEXcode V5, then build and download it to the V5 Brain.

## Usage

### `BucsRobotics2621A-V4-Code.v5code` — competition project

The archived VEXcode project contains competition-mode callbacks in [src/main.cpp](src/main.cpp). Use VEXcode to inspect the source and configuration. Current hardware operation and compatibility have not been verified.

## Configuration

Devices from the VEXcode configuration in [`src/main.cpp`](src/main.cpp): `Controller1`, `Controller2`; drive motors on ports 13, 12, 14, 11; `IntakeMotor` 17; `ArmMotors` 15, 16; `ClawMotor` 20; `WristMotor` 9; `Inertial` 18.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## References

- [VEXcode V5](https://www.vexrobotics.com/vexcode)
- [VEX V5](https://www.vexrobotics.com/v5)
- [VEX Robotics project portfolio](https://www.aidanrc.com/vex-robotics/)

## License

No project-level license is specified in this repository.
