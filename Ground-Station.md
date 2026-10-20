# 地面站

> 地面站是**只读遥测监控**：只监听 DL-20 串口，不向小车或无人机发送控制指令。
> 官方配套上位机是 **AnoAssistant**；本页讲的是本项目自研的 **PySide6** 只读遥测地面站。

## 1. 运行环境

- Windows 10/11，或 Ubuntu（N100）
- Python 3.10 / 3.11
- PySide6、pyserial、openpyxl（以 `requirements.txt` 为准）

正式运行文件：`main.py`、`dcp_protocol.py`、场地图、车辆/无人机图标、`requirements.txt`。程序按 `main.py` 所在目录读取资源，整个文件夹移动后仍可用。

## 2. 启动

Windows：

```powershell
cd "自研系统\07_地面站"
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe main.py
```

如果目录内提供了 `地面站.bat`，也可以直接双击；它会优先使用同目录的 `.venv`。

N100 / Ubuntu：

```bash
cd 自研系统/07_地面站
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python main.py
```

若 PySide6 报 `xcb` 插件缺库：

```bash
sudo apt update
sudo apt install -y libxcb-cursor0 libxkbcommon-x11-0 libxcb-xinerama0 libegl1
```

## 3. 串口

| 项 | 值 |
| --- | --- |
| 波特率 | `9600 8N1` |
| Windows 候选 | `COM20`（以实际枚举为准） |
| Linux 候选 | `ttyUSB0` |
| 自动连接 | 启动 2 秒后，若默认候选存在则自动只读连接 |

界面会优先列出 CH340/CH341/USB-Serial 设备。DL-20 显示为其他 COM 号时，直接选实际端口。

## 4. 显示逻辑

- 任务一：收到“伴飞”后，无人机图标吸附到小车；收到“抛投”后解除吸附，继续使用无人机实测坐标。
- 任务二：无人机到 C 点附近后等待小车，小车到达图标下方后共同移动；收到“从小车起飞”后恢复实测坐标，并保留 C-D 右侧 10 cm 边界与起飞锚点左下方返航区域。
- 小车轨迹按实测分段时间的绝对时间轴播放，界面短暂卡顿后会自动追帧。
- 关键事件以中文状态日志显示，并通过系统默认扬声器播报；Windows 建议把默认输出设为“扬声器 (Realtek(R) Audio)”。
- Windows 为可缩放窗口；N100 为全屏。

## 5. 赛规提醒

竞赛现场最终测试与评分通常要求**嵌入式板卡**作为地面站，不能只依赖普通 Windows/Mac 笔记本。本系统支持把地面站迁移到 N100 / 香橙派 / 树莓派 4B + HDMI 触摸屏；开发阶段可以先用 Windows 调试。

## 6. 日志

运行日志自动保存在程序目录下的 `logs/`。出现丢帧或显示异常时，先保存日志，再对照 [[Troubleshooting]] 排查串口与蓝牙链路。

---

上一篇：[[Hardware-and-Wiring]] · **下一篇：[[Pre-Flight-Checklist]]**
