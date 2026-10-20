# 快速开始

> 目标：把机载软件跑起来，完成台架验证，不涉及实飞。首次实飞前必须读 [[Pre-Flight-Checklist]]。
> 平台级接线、校准、解锁、保护请对照 [[Official-Docs]]；本页只讲本项目的机载软件。
> 路径按 2026-10 编号目录；旧版 clone 去掉数字前缀。

## 0. 目录速览

| 目录 | 内容 |
| --- | --- |
| `官方资料/` | 官方手册、通信协议 V7、固件基线、Keil 工具链、例程 |
| `自研系统/01_飞控源码/` | STM32F407 飞控源码（Keil 工程） |
| `自研系统/02_机载上位机/` | RDK X5 / 树莓派任务状态机、T265、协议库 |
| `自研系统/07_地面站/` | PySide6 只读遥测地面站 |
| `自研系统/08_协议与规范/` | DCP v1 协议（改串口/蓝牙前必读） |
| `自研系统/09_部署与运维/` | T265 看门狗、自启/udev 入口 |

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

## 6. 地面站与飞控固件

- 地面站安装、串口与显示逻辑：[[Ground-Station]]
- 飞控固件编译与烧录：[[Build-and-Flash]]

## 7. 验证清单

- [ ] `ls -l /dev/radar /dev/bt_serial /dev/front_cam` 三个别名存在
- [ ] 飞控串口能收到遥测（默认 `/dev/ttyS6`，`460800`）
- [ ] `pytest shared/` 与 `pytest competition_2026_d/` 通过
- [ ] 地面站能收到小车转发的遥测帧
- [ ] 投放舵机处于锁定位置
- [ ] T265 在 USB 3.0 端口被识别

任何一项不通过，都不要进入实飞。继续看 [[Troubleshooting]]。

---

上一篇：[[Home]] · **下一篇：[[Build-and-Flash]]**
