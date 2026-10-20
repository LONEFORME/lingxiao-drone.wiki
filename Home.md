# 凌霄无人机操作手册

> 本 Wiki 是 [lingxiao-drone](https://github.com/LONEFORME/lingxiao-drone) 的**操作向文档**，依据仓库现有文档与代码整理，不是官方手册的替代品。
> 飞行前必须以匿名凌霄官方手册、飞控固件说明和现场安全规定为准。
>
> **安全**：实飞前必须完成 [[Pre-Flight-Checklist]]；仓库没有提供独立的硬件急停开关说明。
>
> 本 Wiki 由 AI 协助整理，最后核对：2026-10-20。许可证：[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)（仅限非商业用途）。

## 我想…

| 我想… | 去这里 |
| --- | --- |
| 把机载软件跑起来 | [[Quick-Start]] |
| 编译 / 烧录飞控固件 | [[Build-and-Flash]] |
| 查接线、串口、引脚 | [[Hardware-and-Wiring]] |
| 安装并使用遥测地面站 | [[Ground-Station]] |
| 起飞前逐项检查 | [[Pre-Flight-Checklist]] |
| 看任务一 / 任务二流程 | [[Flight-Procedures]] |
| 启动门禁、串口、设备报错 | [[Troubleshooting]] |
| 控制律、IMU 版本、许可证 | [[FAQ]] |
| 查官方平台手册、校准、源码解析 | [[Official-Docs]] |

## 首次使用推荐顺序

1. [[Quick-Start]] —— 依赖、udev、单元测试、机载启动
2. [[Build-and-Flash]] —— 飞控固件编译与烧录
3. [[Hardware-and-Wiring]] —— 接线、串口别名、供电与共地
4. [[Ground-Station]] —— 只读遥测地面站
5. [[Pre-Flight-Checklist]] —— 起飞前检查与自动启动门禁
6. [[Flight-Procedures]] —— 任务一 / 任务二流程
7. [[Troubleshooting]] —— 常见故障排查
8. [[FAQ]] —— 控制律、版本、定位方案、许可证

> 平台本身的接线、校准、解锁、保护、源码解析：[[Official-Docs]]（官方 Wiki 索引）。

## 系统一览

| 位置 | 硬件 | 职责 |
| --- | --- | --- |
| 空中 | STM32F407 凌霄飞控 | 采集遥控与传感器，向匿名 IMU 核发送 `0x41` 实时控制帧，输出 PWM |
| 空中 | RDK X5 / 树莓派 4B | 机载决策：任务状态机、T265 VIO、串口调度、抛投/降落控制 |
| 空中 | Intel RealSense T265 | 双目 VIO 局部定位 |
| 空中 | 嘉楠 K230（CyberCAM） | 下视同心圆/十字/AprilTag 靶标识别 |
| 空中 | 镭神 N10P（可选） | 机载雷达感知 |
| 地面 | 树莓派 4B + STM32F103 小车 | 8 路灰度循线、里程控速、移动靶平台 |
| 地面 | Windows PC / N100 | PySide6 只读遥测地面站 |

## 三条硬约束

1. **控制律不在这个仓库里。** 姿态/位置闭环在匿名 IMU 核固件中，固件不公开；飞控 MCU 通过 AnoPTv8 协议（自研代码中为 `0x41` 实时控制帧）与 IMU 交互，`FcSrc` 只是输入输出主程序。
2. **IMU 固件 119 版本以上使用新版控制帧**，上位机与飞控固件版本必须协同。
3. **飞控链路默认 `460800`**（代码 `auto_start.py` 与 `basic/README.md` 为准）；机载 K230、蓝牙透传为 `115200`；地面站 DL-20 链路为 `9600`。改串口前先读 [DCP v1 协议](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/08_协议与规范/communication_protocol.md)。

## 文档约定

- 路径按 2026-10 重构后的编号目录（`01_` ~ `11_`）；旧版 clone 去掉数字前缀。
- 官方 Wiki 讲 ANO_LX 平台本身；本 Wiki 讲 2026-D 自研系统。平台行为以官方为准，项目参数以代码/`config.json` 为准。
- **CH5/CH6 通道定义两者不同**：官方当前固件 CH6 模式、CH5 急停；本项目自研固件 CH5 模式/失控、**没有 CH5 急停**，代码中也无 CH6 引用；任务级急停在 **CH8 >1700（约 2000）**。内外八上锁是 disarm，不是专用急停。飞行前务必确认，见 [[Pre-Flight-Checklist]]。
- 文档与代码冲突时，**以代码、`config.json` 和实机测试为准**，并在仓库中订正文档。
- 飞控串口默认 `/dev/ttyS6`，可用 `DRONE_FC_PORT` 覆盖；部分系统镜像的 UART 编号可能不同。
- 这页只做操作向导，不替代官方手册和现场安全评估。

## 仓库入口

- [README](https://github.com/LONEFORME/lingxiao-drone/blob/main/README.md)
- [自研系统说明](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/README.md)
- [官方资料](https://github.com/LONEFORME/lingxiao-drone/tree/main/官方资料)
- [设计报告（脱敏）](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/10_文档/EDC-2026-D-Report.md)
- [答辩 FAQ](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/10_文档/competition_faq.md)
- [官方 Wiki](https://gitee.com/anotc/AnoLX/wikis/Home)

---

**开始阅读 → [[Quick-Start]]** · 官方平台文档 → [[Official-Docs]]
