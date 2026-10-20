# 编译与烧录

> 目标：编译官方基线或自研飞控固件，并烧录到 STM32F407。台架操作请先拆桨。
> **控制律不在仓库里**：姿态/位置闭环在匿名 IMU 核固件中，本页只讲构建与烧录。
> 官方源码架构、AnoPTv8 与 IMU 交互、二次开发：见 [源码总览与架构](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/源码总览与架构) 与 [二次开发指南](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/二次开发指南)。

## 1. 前置环境

- Keil MDK-ARM
- STM32F4 设备支持包（DFP）
- J-Link 驱动与调试器
- 官方基线/例程所需的其他依赖

安装包、DFP 下载地址与驱动说明见
[官方资料/工具环境/开发环境配置说明.md](https://github.com/LONEFORME/lingxiao-drone/blob/main/官方资料/工具环境/开发环境配置说明.md)。
官方手册与例程在
[官方资料](https://github.com/LONEFORME/lingxiao-drone/tree/main/官方资料)。

## 2. 工程入口

| 用途 | 工程文件 |
| --- | --- |
| 官方纯净基线 | `官方资料/固件基线/ANO_LX_FC/ProjectSTM32F407/ANO_LX_STM32F407.uvprojx` |
| 自研飞控源码 | `自研系统/01_飞控源码/ProjectSTM32F407/ANO_LX_STM32F407.uvprojx` |

自研源码目录还包含 `FcSrc/`、`Mycode/`、`DriversBsp/`、`DriversMcu/`；改通信前先读
[DCP v1 协议](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/08_协议与规范/communication_protocol.md)。

## 3. 编译

1. 用 Keil 打开对应 `.uvprojx`。
2. 确认目标芯片为 STM32F407。
3. 编译工程，首次编译前确认 DFP 已安装。
4. 处理编译错误后重新构建，直到无错误。

编译产物（`.o`、`.axf`、`.d` 等）已在 `.gitignore` 中过滤，不要提交。

## 4. 烧录

1. 飞控断电，连接 J-Link / SWD。
2. 给飞控上电，确认调试器能识别芯片。
3. 在 Keil 中下载/烧录固件。
4. 复位后确认飞控正常启动。

具体的 Keil 下载配置、J-Link 接线与官方例程操作，以官方手册和
[开发环境配置说明](https://github.com/LONEFORME/lingxiao-drone/blob/main/官方资料/工具环境/开发环境配置说明.md) 为准。

## 5. 版本协同

- **IMU 固件必须 ≥ 119 版本**，119 以上使用新版控制帧。
- 飞控固件、IMU 固件、机载上位机必须版本协同；不匹配时常见表现是遥测收不到或控制帧无效。
- 烧录后先在地面确认飞控串口有遥测（默认 `/dev/ttyS6`，`460800`），再进入接线与实飞流程。

## 6. 验证

- [ ] Keil 构建无错误
- [ ] 烧录后飞控能正常启动
- [ ] 机载端能收到飞控遥测
- [ ] IMU 固件版本 ≥ 119，且与上位机匹配
- [ ] 投放舵机与串口链路正常（见 [[Hardware-and-Wiring]]）

---

上一篇：[[Quick-Start]] · **下一篇：[[Hardware-and-Wiring]]**
