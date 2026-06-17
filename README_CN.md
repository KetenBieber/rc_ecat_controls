# rc_ecat_controls

[English](./README.md)

> 基于 ROS + EtherCAT 的机器人实时控制系统，面向 Robocon 竞赛场景

## 项目简介

`rc_ecat_controls` 是一套运行在 ROS 环境下的机器人控制器集合，通过 EtherCAT 总线实现对各类执行器的实时控制。项目采用 `catkin build` 构建，控制器以 plugin 形式注册到 ROS controller manager，支持灵活配置与热加载。

## 架构总览

```
rc_ecat_controls/
├── ctrl_common/                  # 通用控制算法库
│   ├── PID/                      # 增量式PID / 位置式PID
│   ├── MoveBase/                 # S曲线规划器 / 偏航调整
│   └── LM.h                      # Levenberg-Marquardt 算法
│
└── ecat_controllers/             # EtherCAT 控制器集合
    ├── chassis_controller/       # 底盘控制器（全向轮/舵轮）
    ├── defense_controller/       # 防御/摆锤控制器
    ├── dribble_controller/       # 摩擦轮控制器
    ├── launch_controller/        # 发射机构控制器
    ├── ops9_controller/          # OPS9 气动控制器
    ├── led_controller/           # LED 灯效控制器
    └── upperboard_controller/    # 上板通信控制器
```

## 控制器说明

| 控制器 | 功能 | 支持配置 |
|--------|------|----------|
| **chassis_controller** | 全向轮 / 舵轮底盘运动控制 | `omni_config.yaml` / `swerve_config.yaml` |
| **defense_controller** | 防御摆锤角度控制 | `defense_controller.yaml` |
| **dribble_controller** | 摩擦轮转速控制 | `dribble.yaml` |
| **launch_controller** | 发射机构（摩擦轮+拨弹盘）控制 | `launch_config.yaml` |
| **ops9_controller** | OPS9 气动/电磁阀控制 | `template_ops9.yaml` |
| **led_controller** | 底盘 LED 灯效控制 | `led_controller_template.yaml` |
| **upperboard_controller** | 上层板数据交互 | `upperboard_template.yaml` |

## 关键技术

- **EtherCAT 实时通信**: 通过 `soem_interface_rsl` 实现，支持 1kHz 控制周期
- **S曲线轨迹规划**: 平滑加减速，避免机械冲击
- **双模式底盘**: 同一框架下支持全向轮（Omni）和舵轮（Swerve）两种底盘类型
- **插件化架构**: 每个控制器作为 ROS controller plugin 独立加载，耦合度低

## 依赖

- ROS (catkin build)
- `any_node`
- `soem_interface_rsl`
- `message_logger`

## 快速开始

```shell
# 构建
catkin build rc_ecat_controls

# 运行（参考 rc_ecat_master 下的启动脚本）
source devel/setup.bash
roslaunch rc_ecat_master <script>.launch
```

## 相关仓库

- [gdut_rc_embedded_fw](https://github.com/KetenBieber/gdut_rc_embedded_fw) — 机器人嵌入式固件（原 General_Framework）
- [easy_ecatslave_hw](https://github.com/KetenBieber/easy_ecatslave_hw) — EtherCAT 从站硬件固件
- [rc25_path](https://github.com/KetenBieber/rc25_path) — 路径规划与仿真
