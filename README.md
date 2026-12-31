# AutoDRRT Tools (`autodrrt_tools`)

[English](README.md) | [简体中文](README.zh-CN.md)

Development, calibration, annotation, map conversion, deployment inspection, performance pinning, and V2X tooling for **AutoDRRT 4.0** (aligned with the `x86/` and `board/` split).

## Repository Layout

```text
autodrrt_tools/
├── x86/                                       # Orin / x86 host development, calibration & data tools
│   ├── auto_annotation/                       # Automated 3D/BEV data annotation pipeline
│   ├── camera_calibration/                    # Camera intrinsic/extrinsic calibration
│   ├── direct_visual_lidar_calibration-main/  # Direct camera-LiDAR extrinsic calibration
│   ├── manual_annotation/                     # Manual point-cloud annotation (SUSTechPOINTS)
│   ├── map_format_conversion/                 # OpenDRIVE to Lanelet2 map converter
│   └── multi_lidar_calibration/               # Multi-LiDAR extrinsic calibration
├── board/                                     # Orin on-board inspection, performance testing & V2X
│   ├── easy_deploy/                           # Jetson/Orin hardware check & cyclictest RT benchmark
│   ├── process_bond/                          # CPU core pinning & process latency analysis tools
│   └── Nodev2x/                               # V2X ROS 2 node and message bridge
└── .github/
    └── CODEOWNERS                             # * @IEIAuto/maintainers
```

> Note: System monitoring packages (`node_state_monitor`, `autodrrt_system_monitor`) have been moved to [`IEIAuto/autodrrt_system`](https://github.com/IEIAuto/autodrrt_system).

## Quick Start

- **On-board Jetson/Orin health check & RT benchmark**:
  ```bash
  cd board/easy_deploy
  chmod +x check_project/*.sh rt_test/*.sh
  ./check_project/start.sh
  ```
- **CPU pinning & process latency analysis**: See `board/process_bond/process_bond.py` and `board/process_bond/anasys_test.py`.
- **Calibration / Annotation / Map Conversion (`x86/`)**: Refer to each tool's internal `README.md` under `x86/`.

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
