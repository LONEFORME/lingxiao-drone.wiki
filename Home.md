# 凌霄无人机操作手册

> 本 Wiki 是 [lingxiao-drone](https://github.com/LONEFORME/lingxiao-drone) 的**操作向文档**，依据仓库现有文档与代码整理，不是官方手册的替代品。
> 飞行前必须以匿名凌霄官方手册、飞控固件说明和现场安全规定为准。
>
> 本 Wiki 由 AI 协助整理，最后核对：2026-10-20。许可证：[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)（仅限非商业用途）。

## 这是什么

一套面向全国大学生电子设计竞赛（NUEDC）无人机赛道的空地协同系统。仓库同时收录：

- **官方资料**：匿名凌霄（ANO_LX）官方手册、通信协议 V7、固件基线、Keil 工具链；
- **自研系统**：2026 省赛 D 题的机载决策、飞控源码、K230 下视视觉、地面小车、PyQt5 地面站与 DCP v1 协议；
- **参考工程**：2022-HUST、2024-NUEDC-D、UAV-2023 等历年方案，仅作参考。

## 系统一览

| 位置 | 硬件 | 职责 |
| --- | --- | --- |
| 空中 | STM32F407 凌霄飞控 | 采集遥控与传感器，向匿名 IMU 核发送 `0x41` 实时控制帧，输出 PWM |
| 空中 | RDK X5 / 树莓派 4B | 机载决策：任务状态机、T265 VIO、串口调度、抛投/降落控制 |
| 空中 | Intel RealSense T265 | 双目 VIO 局部定位 |
| 空中 | 嘉楠 K230（CyberCAM） | 下视同心圆/十字/AprilTag 靶标识别 |
| 空中 | 镭神 N10P（可选） | 机载雷达感知 |
| 地面 | 树莓派 4B + STM32F103 小车 | 8 路灰度循线、里程控速、移动靶平台 |
| 地面 | Windows PC / N100 | PyQt5 只读遥测地面站 |

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| [[Quick-Start]] | 依赖安装、udev、systemd、地面站与 Keil 工程入口 |
| [[Hardware-and-Wiring]] | 板卡接线、串口别名、供电与共地 |
| [[Pre-Flight-Checklist]] | 起飞前检查与自动启动门禁 |
| [[Flight-Procedures]] | 任务一/任务二流程、启动握手与停止 |
| [[Ground-Station]] | PyQt5 地面站安装、串口与显示逻辑 |
| [[Troubleshooting]] | 启动门禁失败、串口、T265、K230 等排查 |
| [[FAQ]] | 控制律、IMU 固件、定位方案、许可证等 |

## 三条硬约束

1. **控制律不在这个仓库里。** 姿态/位置闭环在匿名 IMU 核固件中，固件不公开；`FcSrc` 只是输入输出主程序。
2. **IMU 固件 119 版本以上使用新版控制帧**，上位机与飞控固件版本必须协同。
3. **飞控链路默认 `460800`**（代码 `auto_start.py` 与 `basic/README.md` 为准）；机载 K230、蓝牙透传为 `115200`；地面站 DL-20 链路为 `9600`。改串口前先读 [DCP v1 协议](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/08_协议与规范/communication_protocol.md)。

## 仓库入口

- [README](https://github.com/LONEFORME/lingxiao-drone/blob/main/README.md)
- [自研系统说明](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/README.md)
- [官方资料](https://github.com/LONEFORME/lingxiao-drone/tree/main/官方资料)
- [设计报告（脱敏）](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/10_文档/EDC-2026-D-Report.md)
- [答辩 FAQ](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/10_文档/competition_faq.md)

> 目录编号（`01_` ~ `11_`）是 2026-10 重构后的结构；如果你 clone 的是旧版，路径中没有数字前缀，按同名目录对应即可。
