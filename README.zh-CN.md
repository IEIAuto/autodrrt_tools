# AutoDRRT 开发工具层（`autodrrt_tools`）

[English](README.md) | [简体中文](README.zh-CN.md)

面向 **AutoDRRT 4.0** 的开发、标定、数据标注、地图转换、板端部署巡检、性能测试绑核与 V2X 工具集合（按 `x86/` 与 `board/` 划分）。

## 目录结构

```text
autodrrt_tools/
├── x86/                                       # Orin / x86 主机侧开发、标定与数据工具
│   ├── auto_annotation/                       # 自动 3D / BEV 数据标注流水线
│   ├── camera_calibration/                    # 相机内参/外参标定工具
│   ├── direct_visual_lidar_calibration-main/  # 相机-激光雷达免靶标外参标定工具
│   ├── manual_annotation/                     # 手动点云标注工具（SUSTechPOINTS）
│   ├── map_format_conversion/                 # OpenDRIVE 转 Lanelet2 地图格式转换工具
│   └── multi_lidar_calibration/               # 多激光雷达联合外参标定工具
├── board/                                     # Orin 板端巡检、实时/性能测试与 V2X 工具
│   ├── easy_deploy/                           # Jetson/Orin 硬件状态巡检与 cyclictest 实时性测试
│   ├── process_bond/                          # 进程绑核与端到端延时分析脚本
│   └── Nodev2x/                               # V2X 车路协同 ROS 2 节点与消息桥接
└── .github/
    └── CODEOWNERS                             # * @IEIAuto/maintainers
```

> 说明：系统监控包（`node_state_monitor`、`autodrrt_system_monitor`）已迁至 [`IEIAuto/autodrrt_system`](https://github.com/IEIAuto/autodrrt_system)。

## 快速开始

- **板端 Jetson/Orin 硬件巡检与实时性测试**：
  ```bash
  cd board/easy_deploy
  chmod +x check_project/*.sh rt_test/*.sh
  ./check_project/start.sh
  ```
- **进程绑核与延时分析**：参见 `board/process_bond/process_bond.py` 与 `board/process_bond/anasys_test.py`。
- **标定 / 标注 / 地图转换（`x86/`）**：请查阅 `x86/` 下各工具子目录内的 `README.md`。

## 维护团队

由 `@IEIAuto/maintainers` 维护（见 [`.github/CODEOWNERS`](.github/CODEOWNERS)）。所有变更请通过功能分支与 Pull Request 提交。
