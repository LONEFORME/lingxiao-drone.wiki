# 快速开始

> 目标：把仓库跑起来，完成地面/台架验证，不涉及实飞。首次实飞前必须读 [[Pre-Flight-Checklist]] 和 [[Flight-Procedures]]。

## 0. 目录速览

| 目录 | 内容 |
| --- | --- |
| `官方资料/` | 官方手册、通信协议 V7、固件基线、Keil 工具链、例程 |
| `自研系统/01_飞控源码/` | STM32F407 飞控源码（Keil 工程） |
| `自研系统/02_机载上位机/` | RDK X5 / 树莓派任务状态机、T265、协议库 |
| `自研系统/03_机载雷达感知/` | 镭神 N10P 雷达感知 |
| `自研系统/04_边缘视觉_K230/` | K230 下视靶标识别 |
| `自研系统/06_地面小车/` | 树莓派网关 + STM32F103 底盘 |
| `自研系统/07_地面站/` | PyQt5 只读遥测地面站 |
| `自研系统/08_协议与规范/` | DCP v1 协议（改串口/蓝牙前必读） |
| `自研系统/09_部署与运维/` | T265 看门狗、自启/udev 入口 |

> 编号目录是 2026-10 重构后的结构；旧版 clone 没有数字前缀，按同名目录对应。

## 1. 克隆仓库

```bash
git clone https://github.com/LONEFORME/lingxiao-drone.git
cd lingxiao-drone
```

## 2. 机载端依赖（RDK X5 / 树莓派 4B）

```bash
cd 自研系统/02_机载上位机
python3 -m venv .venv
. .venv/bin/activate
python -m pip install pytest pyserial simple-pid numpy psutil opencv-python
```

## 3. 固定串口别名（udev）

```bash
sudo cp deploy/udev/99-drone-serial.rules /etc/udev/rules.d/
sudo cp deploy/udev/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

| 别名 | 设备 | 规则 |
| --- | --- | --- |
| `/dev/radar` | 镭神雷达（CH340 克隆） | `1a86:7523` |
| `/dev/bt_serial` | 蓝牙适配器（CP210x） | `10c4:ea60` |
| `/dev/front_cam` | 前置 USB 摄像头 | `0edc:2050` |

飞控串口**不在这组规则里**，默认 `/dev/ttyS6`，可用环境变量 `DRONE_FC_PORT` 覆盖。

## 4. 先跑单元测试

```bash
# 仍在 自研系统/02_机载上位机 目录
pytest shared/
pytest competition_2026_d/
```

测试通过只说明协议与状态机逻辑正常，不代表硬件链路已经连通。

## 5. 启动机载任务

手动启动（在 `自研系统/02_机载上位机` 目录）：

```bash
python3 -m competition_2026_d.auto_start
```

开机自启（按板端实际路径修改）：

```bash
sudo cp deploy/systemd/competition-2026-d-autostart.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable competition-2026-d-autostart.service
```

服务文件默认 `WorkingDirectory=/home/sunrise/Desktop/FJJ`、`User=root`，**这两个值必须按你的板端实际路径和权限修改**。串口权限建议用 `dialout` 组，不建议长期用 root 跑业务进程。

任务入口的完整门禁与流程见 [[Flight-Procedures]]。

## 6. 地面站（PC / N100）

Windows：

```powershell
cd "自研系统\07_地面站"
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe main.py
```

N100 / Ubuntu：

```bash
cd 自研系统/07_地面站
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python main.py
```

串口默认 `9600 8N1`，Windows 候选 `COM20`、Linux 候选 `ttyUSB0`，以实际枚举为准。详见 [[Ground-Station]]。

## 7. 飞控固件编译与烧录

| 用途 | 工程入口 |
| --- | --- |
| 官方纯净基线 | `官方资料/固件基线/ANO_LX_FC/ProjectSTM32F407/ANO_LX_STM32F407.uvprojx` |
| 自研飞控源码 | `自研系统/01_飞控源码/ProjectSTM32F407/ANO_LX_STM32F407.uvprojx` |

需要 Keil MDK、STM32F4 设备支持包与 J-Link 驱动；安装与下载地址见
[官方资料/工具环境/开发环境配置说明.md](https://github.com/LONEFORME/lingxiao-drone/blob/main/官方资料/工具环境/开发环境配置说明.md)。

> **IMU 固件必须 ≥ 119 版本**，否则新版控制帧不匹配。烧录前确认飞控固件与 IMU 固件版本协同。

## 8. 验证清单

- [ ] `ls -l /dev/radar /dev/bt_serial /dev/front_cam` 三个别名存在
- [ ] 飞控串口能收到遥测（默认 `/dev/ttyS6`，`460800`）
- [ ] `pytest shared/` 与 `pytest competition_2026_d/` 通过
- [ ] 地面站能收到小车转发的遥测帧
- [ ] 投放舵机处于锁定位置
- [ ] T265 在 USB 3.0 端口被识别

任何一项不通过，都不要进入实飞。继续看 [[Troubleshooting]]。
