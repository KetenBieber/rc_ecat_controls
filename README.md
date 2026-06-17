# rc_ecat_controls

> ROS + EtherCAT real-time robot control system for Robocon competition

[中文文档](./README_CN.md)

## Overview

`rc_ecat_controls` is a collection of ROS-based robot controllers that perform real-time actuator control via EtherCAT bus. Built with `catkin build`, all controllers are registered as ROS controller plugins, supporting hot-loading and flexible configuration.

## Architecture

```
rc_ecat_controls/
├── ctrl_common/                  # Common control algorithms
│   ├── PID/                      # Incremental & Position PID
│   ├── MoveBase/                 # S-curve planner / Yaw adjustment
│   └── LM.h                      # Levenberg-Marquardt algorithm
│
└── ecat_controllers/             # EtherCAT controller collection
    ├── chassis_controller/       # Chassis (omni / swerve)
    ├── defense_controller/       # Defense pendulum
    ├── dribble_controller/       # Dribble wheel
    ├── launch_controller/        # Ball launcher
    ├── ops9_controller/          # OPS9 pneumatic
    ├── led_controller/           # LED effects
    └── upperboard_controller/    # Upper-board communication
```

## Controllers

| Controller | Function | Config |
|------------|----------|--------|
| **chassis_controller** | Omni / Swerve chassis motion | `omni_config.yaml` / `swerve_config.yaml` |
| **defense_controller** | Defense pendulum angle control | `defense_controller.yaml` |
| **dribble_controller** | Dribble wheel speed control | `dribble.yaml` |
| **launch_controller** | Ball launch mechanism | `launch_config.yaml` |
| **ops9_controller** | OPS9 pneumatic / solenoid | `template_ops9.yaml` |
| **led_controller** | Chassis LED effects | `led_controller_template.yaml` |
| **upperboard_controller** | Upper-board data exchange | `upperboard_template.yaml` |

## Key Features

- **EtherCAT real-time communication**: 1 kHz control cycle via `soem_interface_rsl`
- **S-curve trajectory planning**: Smooth acceleration/deceleration to avoid mechanical shock
- **Dual chassis mode**: Omni and Swerve supported within the same framework
- **Plugin architecture**: Each controller loads independently via ROS controller manager

## Dependencies

- ROS (catkin build)
- `any_node`
- `soem_interface_rsl`
- `message_logger`

## Quick Start

```shell
# Build
catkin build rc_ecat_controls

# Run (see launch scripts under rc_ecat_master)
source devel/setup.bash
roslaunch rc_ecat_master <script>.launch
```

## Related Repos

- [gdut_rc_embedded_fw](https://github.com/KetenBieber/gdut_rc_embedded_fw) — Embedded firmware (formerly General_Framework)
- [easy_ecatslave_hw](https://github.com/KetenBieber/easy_ecatslave_hw) — EtherCAT slave hardware
- [rc25_path](https://github.com/KetenBieber/rc25_path) — Path planning & simulation
