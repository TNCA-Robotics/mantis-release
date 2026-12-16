# Lite3-XH Mantis 机械臂软件发布主页

[English](README_EN.md) | 中文

欢迎使用 **TNCA（天控智能）Lite3-XH Mantis 机械臂**。

这里是 Mantis 机械臂的官方软件发布与资源入口，提供上位机安装包下载、配套手册、快速上手步骤、常用运维命令以及开源开发仓库链接。

上位机软件包（`tnca-mantis`）已集成机械臂控制、深度相机视觉和浏览器控制界面，安装在独立的 `/opt/tnca-mantis` 目录中，不会影响机器狗或主机原有的 ROS 环境，安装后打开浏览器即可控制机械臂。

---

## 使用指引与下载入口

首次开箱请按顺序查阅以下资源：

| 顺序 / 资源 | 适用对象与内容 | 入口 |
| --- | --- | --- |
| **1. 硬件组装说明** | 按机器狗型号完成机械安装与接线 | [Lite3 探索版](docs/zh/Mantis机械臂组装说明（Lite3探索版）.md)<br>[Lite3 专业版](docs/zh/Mantis机械臂组装说明（Lite3专业版）.md)<br>[Lite3 激光版](docs/zh/Mantis机械臂组装说明（Lite3激光版）.md) |
| **2. 上位机安装包** | 下载 `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb` 及 `.sha256` 校验文件 | [Releases 下载页](https://github.com/TNCA-Robotics/mantis-release/releases) |
| **3. 软件安装与使用说明** | 完整图文教程：安装包传输、Lite3 Wi-Fi 与 SSH 登录、安装验收、一键夹取、手动控制与故障排查 | [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md) |
| **4. 二次开发说明（可选）** | HTTP / WebSocket、自定义前端、ROS 2、C++ SDK 与串口协议集成开发说明 | [Mantis机械臂二次开发说明.md](docs/zh/Mantis机械臂二次开发说明.md) |

> **固件升级说明**
>
> 安装或升级本仓库的上位机 `.deb` 安装包**不会修改机械臂驱动板上的固件**。如需升级或重新刷写驱动板固件，请前往 [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) 下载对应版本的离线固件包，按包内说明单独刷写。当前 `v1.2.0` 上位机软件搭配 **`v1.2.0`** 版本固件使用。

---

## 适用平台与默认配置

- **支持系统**：Ubuntu 20.04（ARM64）
- **已验证主机**：云深处 Lite3 机器狗主机（专业版 / 激光版）、NVIDIA Jetson Orin NX / Xavier NX
- **当前安装包**：`tnca-mantis_1.2.0-ubuntu20.04_arm64.deb`
- **出厂标配参数**（首次安装自动生效）：
  - 第三连杆：`200 mm`（可选 `140 mm`）
  - 末端夹爪：`gripper_a`
  - 腕部深度相机：奥比中光 `Astra Stereo S U3`（`orbbec_astra_stereo_s_u3`）
  - 视频编码：自动识别；同时检测到 `/etc/nv_tegra_release` 与 `/dev/nvhost-msenc` 的 Jetson 设备默认使用硬件编码，其余情况使用软件编码

---

## 常用运维命令（已安装设备）

以下命令供已完成安装的设备做状态检查、升级或卸载使用；首次安装请按上方 [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md) 操作。

### 状态检查与服务控制

```bash
# 查看 6 项服务运行状态（均为 active 即正常）
sudo mantis-commission status

# 只读检查机械臂固件、反馈与相机状态（不会让机械臂动作）
sudo mantis-commission check-hardware

# 重启整套机械臂服务
sudo systemctl restart tnca-mantis.target

# 停止整套机械臂服务
sudo systemctl stop tnca-mantis.target

# 实时查看运行日志
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### 升级或重装

升级时会自动保留 `/etc/tnca-mantis/` 中的配置，完成后会恢复原先运行中的服务。若 12V 电源已接通且启用开机展开，服务恢复时机械臂可能缓慢移动至待机准备姿态，操作前请清空机械臂周围障碍物并确认机械臂停稳空闲：

```bash
# 升级到新版本
sudo apt install ./tnca-mantis_<新版本号>_arm64.deb

# 同版本覆盖重装
sudo apt install --reinstall ./tnca-mantis_1.2.0-ubuntu20.04_arm64.deb
```

### 卸载

```bash
# 卸载软件（保留配置文件，方便后续重装）
sudo apt remove tnca-mantis

# 彻底卸载并清除配置文件
sudo apt purge tnca-mantis
```

---

## 常见问题

- **机械臂接上主机但报故障（如 `HARDWARE_FAULT` / `firmware startup fault`），无法控制？**
  - 先确认 **12V 电源线**已插紧、驱动板顶部供电拨动开关已向右拨至 **`ON`**，并排除总线或舵机异常；确认机械臂周围无障碍物后，可执行 `/opt/tnca-mantis/bin/mantisctl reboot`（或调用 `POST /api/v1/device/reboot`）触发受控软重启，或**将机器狗整机关机断电后重新开机**恢复。
  - 若外部算力主机为独立供电，也可先拔下控制线让驱动板彻底断电，开启机器狗 12V 供电后再插回控制线。
  - 原因：驱动板上电等待 12V 超时（`wait 12v`）、运行期 12V 掉电（`power lost`）或存在总线/舵机故障时会锁存故障，需排除问题后通过受控软重启或重新上电恢复。
- **升级或卸载时提示机械臂正在运行而被阻止？**
  - 为防止运动过程中断控，安装脚本会先检查机械臂是否空闲。请先通过当前控制页面或控制程序结束动作，确认机械臂停稳后，可运行 `sudo mantis-commission check-idle` 确认返回 `Gateway confirmed IDLE`，再重新运行 `apt`。
- **主机额外接入多台同型 USB 串口或相机，导致自动识别冲突？**
  - Lite3 自带的前部 D435 与腕部奥比中光属于不同型号，不会冲突；确有多台同芯片串口或同型号奥比中光相机冲突时，请先核对设备再按 [软件安装与使用说明 · 附录 B](docs/zh/Mantis机械臂软件安装与使用说明.md#附录-b硬件配置与多同型设备绑定) 指定绑定。
- **网页能打开，但相机画面一直加载不出来？**
  - 若主机同时连着多张网卡（如热点、网线、虚拟网卡），可在 `/etc/tnca-mantis/services.yaml` 中将 `video_bind_address` 设为访问网页所用的局域网 IP，然后执行 `sudo systemctl restart mantis-video-gateway.service`。

更多问题排查（包括多网络路由冲突、网页无法访问与诊断信息导出），请参阅 [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md)。

---

## 开源仓库与二次开发

如需通过编程接口集成、修改机械臂模型或定制底层控制，请参阅 [Mantis机械臂二次开发说明.md](docs/zh/Mantis机械臂二次开发说明.md) 及以下开源仓库（`AGPL-3.0-or-later`）：

- **[mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)**：ROS 2 机械臂模型（URDF / Xacro）、硬件接口、MoveIt 2 与 Servo 配置
- **[mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)**：Linux 串口守护进程、C++ 控制库与解析运动学库
- **[mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)**：ESP32 驱动板固件、通信协议文档与离线刷写工具

在已安装 `tnca-mantis` 的主机上，对应版本的开源源码归档、接口定义与组件清单也随包存放在 `/opt/tnca-mantis/share/release/` 目录中。

### 使用内置 ROS 2 命令行（可选）

在不改动宿主机 ROS 环境的前提下查看机械臂内部的 ROS 2 节点与话题，可在命令前加上 `mantis-humble`：

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

---

## License

- Copyright (C) 2026 TNCA.
- Open-source core components bundled in this package (`mantis-firmware`, `mantis-sdk`, and `mantis-ros2`) are licensed under `AGPL-3.0-or-later`. Their corresponding source archive is installed at `/opt/tnca-mantis/share/release/mantis-public-source-<version>.tar.xz`, and third-party license notices are located under `/opt/tnca-mantis/share/licenses/`. All other TNCA proprietary application components have all rights reserved.
- Portions of the low-level hardware compatibility design and URDF meshes are adapted from Waveshare RoArm-M2 (`Copyright (C) 2025 Waveshare`, licensed under `GPL-3.0-or-later`).
