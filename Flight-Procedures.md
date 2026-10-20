# 飞行流程

> 本页描述仓库中**已实现的任务流程**，不是通用飞行教程。所有实飞都必须先通过 [[Pre-Flight-Checklist]]，并由具备相应经验的人现场负责。

## 0. 两个任务速览

| 维度 | 任务一 | 任务二 |
| --- | --- | --- |
| 核心目标 | 伴飞 + 抛投 | 移动平台动态降落 + 复飞 |
| 关键节点 | 起飞 → 截获 → 伴飞 → 抛投 → 返航 | 伴飞 → 阶梯下降 → 触地 → 停留 ≥5s → 复飞 → 返航 |
| 主要入口 | `task1_mission.py` / `task1_flight.py` | `task2_mission.py` / `task2_flight.py` |
| 参数来源 | `config.json` 的 `task1` 段 | `config.json` 的 `task2` 与视觉相关段 |

## 1. 启动握手

机载入口是 `competition_2026_d.auto_start`。它先完成共享硬件预检，然后等待地面小车发来的 `CAR_START`：

```text
上电
  -> 白色预检灯
  -> 投放舵机锁定检查
  -> 蓝牙链路启动
  -> Cyber Camera 双向通信预检
  -> 飞控遥测检查（3 秒）
  -> T265 拔插等待
  -> 周期广播 UAV_READY
  -> 等待小车 CAR_START（任务 1 / 任务 2）
  -> 红色起飞警示灯
  -> ACK 写入蓝牙串口
  -> 启动对应任务状态机
```

设计要点：

- 进程**独占**所有共享 UART，避免多个程序抢串口；
- T265 在收到有效 `CAR_START` 之前不会构造；
- 任一门禁失败都会拒绝启动，不会“带病起飞”；
- `CAR_START` 必须来自小车、任务模式为 1 或 2、会话号非 0。

## 2. 任务一：伴飞与抛投

状态机入口：`competition_2026_d/task1_mission.py`，飞行控制：`task1_flight.py`。

| 阶段 | 目标 |
| --- | --- |
| 起飞 | 从 H 点自主垂直起飞 |
| 截获 | 进入 B 点前的伴飞准备 |
| 伴飞 | 跟踪地面小车，保持相对位置 |
| 抛投 | 到达 D 点前释放载荷 |
| 返航 | 回到起飞点附近并降落 |

任务一的关键高度、速度、超时与增益都在
[`config.json`](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/02_机载上位机/competition_2026_d/config.json)
的 `task1` 段中，**以当前配置为准**。例如当前配置包含巡航高度 1.5 m、伴飞高度 1.0 m、抛投高度 0.65 m、末端高度 0.15 m——这些数值会随标定变化。

对抗赛规则要求任务在 90 秒内完成；仓库报告记录的实测平均用时约 85 秒（见 [设计报告](https://github.com/LONEFORME/lingxiao-drone/blob/main/自研系统/10_文档/EDC-2026-D-Report.md)）。

## 3. 任务二：移动平台动态降落与复飞

状态机入口：`task2_mission.py`，飞行控制：`task2_flight.py`。

| 阶段 | 目标 |
| --- | --- |
| 伴飞 | 在 B 点前建立对移动小车的跟踪 |
| 阶梯下降 | 根据视觉观测分段降低高度 |
| 触地确认 | 检测触地并保持稳定 |
| 停留 | 在移动平台上停留不少于 5 秒 |
| 复飞 | 从小车再次起飞 |
| 返航 | 回到安全区域并降落 |

任务二的视觉观测、降落门限与复飞参数在 `config.json` 的 `task2` / 视觉相关段中，以当前配置为准。

## 4. 手动启动与自启

```bash
cd 自研系统/02_机载上位机
python3 -m competition_2026_d.auto_start
```

或使用 systemd：

```bash
sudo systemctl start competition-2026-d-autostart.service
```

服务文件默认 `WorkingDirectory=/home/sunrise/Desktop/FJJ`，需要改成板端实际路径；`User=root` 也建议按串口权限调整。

## 5. 停止与异常

- 任务循环出现异常时，入口会调用 `_stop_mission_safely()`，再退出或重启服务；
- 蓝牙链路在起飞预检期间中断会触发“紧急停止任务”；
- **CH5/CH6 是安全关键差异**：官方当前 `0-FcSource` 中 CH5 是急停、CH6 是模式；本项目自研固件 CH5 是模式/失控通道，代码中无 CH6 引用。**本机没有 CH5 急停；任务级急停在 CH8 >1700（2000 典型值），`UserTask_OneKeyCmd()` 会 `FC_Lock()` 并清零 PWM。** 官方“3 次模式 3 返航”手势在自研固件中也不可达。详见 [[Official-Docs]]；
- **内外八上锁会停桨，但这是 disarm，不是专用急停**：需要手势且依赖 IMU 回报，飞行中触发等于停桨坠落；不要把它当成受控迫降手段；
- **仓库没有提供额外的硬件急停开关说明**。不要依赖 `Ctrl+C` 或 `systemctl stop` 作为飞行中的急停手段；飞行前必须确认飞控自身的手动接管、失控保护与现场处置流程；
- 发生异常后先保存日志，再复现分析。

## 6. 日志

- 飞行日志：`自研系统/02_机载上位机/competition_2026_d/logs/`
- 拉取与分析工具：`deploy/tools/pull_flight_log.sh`、`flight_log_analyzer.py`
- 地面站日志：地面站程序目录下的 `logs/`

复盘时至少记录：任务编号、配置哈希、起飞时间、异常阶段、串口/蓝牙告警、T265 是否掉线。

---

上一篇：[[Pre-Flight-Checklist]] · **下一篇：[[Troubleshooting]]**
