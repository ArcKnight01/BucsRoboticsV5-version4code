<h1 align="center">BucsRobotics2621A-V4-Code</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://www.vexrobotics.com/v5"><img src="https://img.shields.io/badge/platform-VEX%20V5-C8102E" alt="VEX V5" /></a>
</p>

**Key Dependencies:** [VEXcode V5](https://www.vexrobotics.com/vexcode)

**Repository:** [github.com/ArcKnight01/BucsRoboticsV5-version4code](https://github.com/ArcKnight01/BucsRoboticsV5-version4code)

## Table of Contents

- [Installation](#installation)
- [Build](#build)
- [Configuration](#configuration)
- [Dependencies](#dependencies)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [Authors and Contributors](#authors-and-contributors)

C++ code for Phoebe, our Bucs Robotics VEX V5 competition robot (Team 2621A).

From my four years on the team, ending as captain.

## Installation

- [VEXcode V5](https://www.vexrobotics.com/vexcode) (or the VEX extension for VS Code)

```bash
git clone git@github.com:ArcKnight01/BucsRoboticsV5-version4code.git
```

## Build

Open the `.v5code` project in VEXcode V5, then build and download it to the V5 Brain.

## Configuration

Devices from the VEXcode configuration in [`src/main.cpp`](src/main.cpp): `Controller1`, `Controller2`; drive motors on ports 13, 12, 14, 11; `IntakeMotor` 17; `ArmMotors` 15, 16; `ClawMotor` 20; `WristMotor` 9; `Inertial` 18.

## Dependencies

- [VEXcode V5](https://www.vexrobotics.com/vexcode)

## File Structure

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

## Key Files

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

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
