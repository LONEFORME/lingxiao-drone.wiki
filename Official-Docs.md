# 官方文档索引（ANO_LX）

> 官方 Wiki：[gitee.com/anotc/AnoLX/wikis/Home](https://gitee.com/anotc/AnoLX/wikis/Home)
> 官方 Wiki 是**平台级权威**，覆盖 ANO_LX 的硬件、校准、解锁、飞行模式、保护功能、调参和 `0-FcSource` 源码解析。本页只做索引与本项目差异提示，不复制官方全文。
> 官方页面最后同步：2026-09-20。

## 1. 按目标查

| 我想… | 官方页面 |
| --- | --- |
| 第一次接触凌霄 | [新手入门路线图](https://gitee.com/anotc/AnoLX/wikis/00-新手入门/新手入门路线图) · [名词速查表](https://gitee.com/anotc/AnoLX/wikis/00-新手入门/名词速查表) · [从零到首飞教程](https://gitee.com/anotc/AnoLX/wikis/00-新手入门/从零到首飞教程) · [新手常见问题 FAQ](https://gitee.com/anotc/AnoLX/wikis/00-新手入门/新手常见问题FAQ) |
| 查接线与引脚 | [硬件组成](https://gitee.com/anotc/AnoLX/wikis/02-硬件指南/硬件组成) · [接口定义](https://gitee.com/anotc/AnoLX/wikis/02-硬件指南/接口定义) |
| 安全注意事项 | [安全注意事项](https://gitee.com/anotc/AnoLX/wikis/03-快速上手/安全注意事项) |
| 校准与遥控器 | [传感器校准](https://gitee.com/anotc/AnoLX/wikis/03-快速上手/传感器校准) · [配件连接与遥控器配置](https://gitee.com/anotc/AnoLX/wikis/03-快速上手/配件连接与遥控器配置) |
| 解锁与飞行模式 | [解锁上锁与校准手势](https://gitee.com/anotc/AnoLX/wikis/04-飞行操作/解锁上锁与校准手势) · [飞行模式与切换](https://gitee.com/anotc/AnoLX/wikis/04-飞行操作/飞行模式与切换) |
| 保护与起降 | [保护功能](https://gitee.com/anotc/AnoLX/wikis/04-飞行操作/保护功能) · [一键起飞与降落](https://gitee.com/anotc/AnoLX/wikis/04-飞行操作/一键起飞与降落) |
| 灯光 / 坐标 / 调参 | [LED 灯光指示](https://gitee.com/anotc/AnoLX/wikis/05-参考/LED灯光指示) · [匿名坐标系](https://gitee.com/anotc/AnoLX/wikis/05-参考/匿名坐标系) · [单参数调参](https://gitee.com/anotc/AnoLX/wikis/05-参考/单参数调参) |
| 源码与二次开发 | [源码总览与架构](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/源码总览与架构) · [通信架构与 AnoPTv8](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/通信架构与AnoPTv8协议) · [与凌霄 IMU 的数据交互](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/与凌霄IMU的数据交互) · [二次开发指南](https://gitee.com/anotc/AnoLX/wikis/06-源码解析/二次开发指南) |

## 2. 官方新手三铁律

1. **不装桨调试**。
2. **确认 CH5 / 通道定义**：官方 `0-FcSource` 固件中 CH5 是紧急停机，飞行中必须保持最低档。
3. **先开遥控器再上电**；落地后先关飞机，再关遥控器。

## 3. 官方安全要点

- 重心在机架中心；有负载时，负载应在机架中心的垂直方向上。
- GPS / 指南针远离其他电子设备；接收机天线朝下、无遮挡；数传与接收天线尽量呈 90°，不要平行。
- 图传设备离主控尽量 >25 cm，避免天线干扰。
- 固件升级/调试时断开电调与电池，或移除全部桨叶。
- **更新源码/固件后清空参数、恢复默认 PID，并重新校准所有传感器。**
- 油门失控保护位置不要设在 50% 以上。
- 正常飞行中避免摇杆打到“内八/外八”，否则可能触发紧急上锁。
- 低电压保护触发后尽快降落，不要把它当娱乐。
- 使用多旋翼专用电调（一般不带 BEC）；旧式固定翼电调可能出现无规律抖动甚至炸机。
- 官方推荐低压阈值（单节）：**3.7 V 报警 / 3.6 V 返航 / 3.5 V 降落**；按你的电池和机型配置，不要照抄。

## 4. 与本项目的关键差异

| 事项 | 官方 `0-FcSource` | 本项目 |
| --- | --- | --- |
| 架构 | 双 MCU：凌霄 IMU 跑姿态/控制；飞控 MCU 采集传感器，经 **AnoPTv8** 与 IMU 交互 | 同一平台；自研飞控 MCU 仍是输入输出主程序，控制律在 IMU 核 |
| CH5 | **紧急停机**：`ESC_Output()` 在 `fail_safe == 0 && ch_5_aux1 > 1200` 时强制电调最低 | **模式/失控通道**：`RC_Data_Task()` 用 `ch_5_aux1`；`ESC_Output()` 没有 CH5 急停分支。**本机没有 CH5 急停** |
| 模式切换 | `RC_Data_Task()` 使用 **CH6**（`ch_6_aux2`） | 使用 **CH5**（`ch_5_aux1`）；自研代码中无 CH6 引用 |
| 定位/返航 | 可选 GPS；有 GPS 时失控返航，无 GPS 时自动降落 | 本项目用 **T265 VIO**；官方 GPS 返航逻辑不直接适用 |
| 地面站 | 匿名助手 AnoAssistant | 本项目 PySide6 只读遥测地面站（见 [[Ground-Station]]） |
| 空地链路 | 官方 Wiki 不涉及 | 本项目无人机 ↔ 小车/地面站用 **DCP v1**（蓝牙） |
| 飞控 ↔ IMU | AnoPTv8 | 同一链路；自研代码中体现为 `0x41` 实时控制帧 |

> **CH5/CH6 是安全关键差异。** 换固件、换遥控器、换机型后，必须重新确认通道映射、失控保护和紧急停机方式。仓库本身没有额外的硬件急停开关说明。

### 代码核对（2026-10-20）

直接对比了三份代码：官方当前 `0-FcSource`、仓库里的旧官方基线、本项目自研固件。

| 行为 | 官方当前 `0-FcSource` | 本地旧官方基线 | 本项目自研 |
| --- | --- | --- | --- |
| 模式通道 | `ch_6_aux2`（CH6） | `ch_5_aux1`（CH5） | `ch_5_aux1`（CH5） |
| CH5 急停 | **有**：`ESC_Output()` 中 `fail_safe==0 && ch_5_aux1 > 1200` 强制电调最低 | 无 | **无**：CH5 是模式/失控通道 |
| **任务级急停** | `User_Task.c` 为空函数；无 | **有**：`UserTask_OneKeyCmd()` 在 CH8 >1700 时 `FC_Lock()` + PWM 清零 | **有**：CH8 >1700（含 2000）或 `Attitude_Check()` 时 `FC_Lock()` + PWM 清零 |
| 模式 3 | CH6 高挡进入 | CH5 高挡进入 | 正常路径不进入；CH5 高挡为模式 2 + `pi_ctrl_mode=1`（程控） |
| 失控检测 | CH5 `1200–1400` / `1600–1800` | 同左 | 同左（`Drv_BSP.c`） |
| ESC 解锁 | `ESC_Output(1)` | `ESC_Output(1)` | `ESC_Output(fc_sta.unlock_sta)` |
| 3 次模式 3 返航手势 | 可达 | 可达 | **代码不可达**：仅失控分支调用 `LX_Change_Mode(3)` |

关键文件：

- 官方当前：`0-FcSource/FcSrc/ANO_LX.c` 的 `RC_Data_Task()` / `ESC_Output()`，`0-FcSource/DriversBsp/Drv_BSP.c`，`0-FcSource/FcSrc/User_Task.c`（空函数）
- 本地自研：`自研系统/01_飞控源码/FcSrc/ANO_LX.c`、`DriversBsp/Drv_BSP.c`、`FcSrc/User_Task.c`、`FcSrc/Ano_Scheduler.c`

**结论：**

- **本机没有 CH5 急停，但有 CH8 任务级急停。** `UserTask_OneKeyCmd()` 在 CH8（AUX4）>1700（2000 是典型值）或 `Attitude_Check()` 时调用 `FC_Lock()` 并把 PWM 清零；该函数由 `Ano_Scheduler.c` 调度。
- CH8 急停是**任务层软件急停**：依赖任务调度与 IMU 回报，不是独立硬件 Kill Switch。如需最高可靠性的硬急停，仍建议加独立 Kill Switch。
- 自研固件的正常 CH5 区间约为：`<1200` 模式 1、`1400–1600` 模式 2、`>1800` 模式 2 + 程控；`1200–1400` 和 `1600–1800` 会被 `Drv_BSP.c` 判为失控。边界值以代码为准，换遥控器后必须实测。
- 官方“3 次模式 3 返航”手势在自研固件里不可达，不要依赖。

> **关于“上锁/停桨”与“CH8 急停”**：自研 `User_Task.c` 的 `UserTask_OneKeyCmd()` 在 CH8 >1700（含 2000）时调 `FC_Lock()` 并清零 PWM，这是**任务级急停**；内外八上锁（`LX_FC_State.c`，保持 300ms）是 **disarm**。两者都能停桨，但都不是独立硬件 Kill Switch；CH8 急停还依赖任务调度与 IMU 回报。

> **可靠性差异**：CH8 分支是在任务层把 `pwm_to_esc.m1..m4` **清零一次**；但 `pwm_to_esc` 会被 IMU 的 `0x20` 帧每帧刷新（`ANO_DT_LX.c:164-173`）。因此持续停转依赖 `FC_Lock()` 成功、IMU 回报 `unlock_sta=0` 后 `ESC_Output()` 全量清零。官方 CH5 是在 `ESC_Output()` 每个周期强制覆盖 8 路，不依赖任务层或 IMU 帧。两者最终都是 1000 µs，但可靠性不同。

> **安全互锁缺口（2026-10-20 代码核对）**：CH8 急停分支在 `User_Task.c` 顶部，但**不会 `return`**；紧接着的任务启动条件仍然检查 `received_data.task_sta == 1`（`User_Task.c:129`），状态机会调用 `FC_Unlock()` 和 `OneKey_Takeoff()`（`User_Task.c:181-193`）。因此上位机在 CH8 急停期间发 `task_sta=1`，仍会走解锁/起飞流程——**CH8 急停不能阻止上位机起飞**。飞行前不要把它当防误起飞互锁。

## 5. 使用建议

- **平台级问题**（接线、校准、解锁、保护、通道、源码架构）先查官方 Wiki。
- **项目级问题**（任务状态机、DCP v1、T265、PySide6 地面站、启动门禁）查本 Wiki。
- 两者冲突时：**平台行为以官方为准，项目参数以代码/`config.json` 为准**。
- 官方页面明确标注了“本仓库固件差异”（如 CH5/CH6），遇到这类标注不要跳过。

---

上一篇：[[FAQ]] · **回到：[[Home]]**
