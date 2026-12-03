# Lite3-XH Mantis 机械臂软件发布主页

[English](README_EN.md) | 中文

欢迎使用 **TNCA（天控智能）Lite3-XH Mantis 机械臂**。

这里是 Mantis 机械臂的官方软件发布与资源入口，提供上位机安装包下载、配套手册、快速上手步骤、常用运维命令以及开源开发仓库链接。

上位机软件包（`tnca-mantis`）已集成机械臂控制、深度相机视觉和浏览器控制界面，安装在独立的 `/opt/tnca-mantis` 目录中，不会影响机器狗或主机原有的 ROS 环境，安装后打开浏览器即可控制机械臂。

> **关于机械臂固件升级的说明**
>
> 安装或升级本仓库的上位机 `.deb` 安装包**不会修改机械臂驱动板上的固件**。
>
> 如需升级或重新刷写驱动板固件，请前往 [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) 下载对应版本的离线固件包，按说明单独刷写。当前 `v1.1.0` 上位机软件搭配 **`v1.1.0`** 版本固件使用。

---

## 下载与文档入口

### 软件包与代码仓库

| 资源 | 说明 | 入口 |
| --- | --- | --- |
| **上位机安装包** | 下载 `tnca-mantis_1.1.0-ubuntu20.04_arm64.deb` 及校验文件 | [Releases 下载页](https://github.com/TNCA-Robotics/mantis-release/releases) |
| **驱动板固件** | 获取驱动板固件源码、通信协议与离线刷写工具 | [TNCA-Robotics/mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) |
| **SDK 二次开发** | 底层串口驱动、C++ 接口与运动学库 | [TNCA-Robotics/mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) |
| **ROS 2 二次开发** | 机械臂模型（URDF/Xacro）、MoveIt 2 与 Servo 配置 | [TNCA-Robotics/mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) |

### 配套用户手册

| 文档 | 适用对象 / 内容 | 链接 |
| --- | --- | --- |
| **机械臂组装说明（Lite3 探索版）** | 适用于云深处 Lite3 探索版的硬件安装与接线 | [Mantis机械臂组装说明（Lite3探索版）.md](docs/zh/Mantis机械臂组装说明（Lite3探索版）.md) |
| **机械臂组装说明（Lite3 专业版）** | 适用于云深处 Lite3 专业版的硬件安装与接线 | [Mantis机械臂组装说明（Lite3专业版）.md](docs/zh/Mantis机械臂组装说明（Lite3专业版）.md) |
| **机械臂组装说明（Lite3 激光版）** | 适用于云深处 Lite3 激光版的硬件安装与接线 | [Mantis机械臂组装说明（Lite3激光版）.md](docs/zh/Mantis机械臂组装说明（Lite3激光版）.md) |
| **软件安装与使用说明** | 详细安装步骤、网页控制界面说明、排错与售后诊断指引 | [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md) |
| **二次开发说明** | SDK、ROS 2 与整机控制接口集成开发说明 | [Mantis机械臂二次开发说明.md](docs/zh/Mantis机械臂二次开发说明.md) |

---

## 适用平台与默认配置

- **支持系统**：Ubuntu 20.04（ARM64）
- **已验证主机**：云深处 Lite3 机器狗主机（专业版 / 激光版）、NVIDIA Jetson Orin NX / Xavier NX
- **当前安装包**：`tnca-mantis_1.1.0-ubuntu20.04_arm64.deb`
- **默认出厂标配**（首次安装自动生效，无需手动配置）：
  - 第三连杆：`200 mm`（可选 `140 mm`）
  - 末端夹爪：`gripper_a`
  - 腕部深度相机：奥比中光 `Astra Stereo S U3`（`orbbec_astra_stereo_s_u3`）
  - 视频编码：自动识别（Jetson 设备默认使用硬件编码，其余设备使用软件编码）

---

## 快速安装与使用

首次开箱请先按对应机型的《机械臂组装说明》（[Lite3 探索版](docs/zh/Mantis机械臂组装说明（Lite3探索版）.md) / [Lite3 专业版](docs/zh/Mantis机械臂组装说明（Lite3专业版）.md) / [Lite3 激光版](docs/zh/Mantis机械臂组装说明（Lite3激光版）.md)）完成硬件安装与接线，并确认机械臂周围留有足够的安全活动空间，再按以下步骤安装上位机软件。如果暂时没有接上硬件，也可以先装软件，接上设备后系统会自动识别。

### 第 1 步：下载并传输安装包

前往 [Releases 页面](https://github.com/TNCA-Robotics/mantis-release/releases) 下载 `tnca-mantis_1.1.0-ubuntu20.04_arm64.deb`（及可选 `.sha256` 校验文件）。若在个人电脑下载，可通过 U 盘或 `scp` 拷贝到机械臂上位机（如 Lite3 主机），SSH 登录后进入安装包所在目录。

如同时下载了 `.sha256` 文件，可以先做一次文件校验：

```bash
sha256sum -c tnca-mantis_1.1.0-ubuntu20.04_arm64.deb.sha256
```

### 第 2 步：安装软件

在安装包所在目录运行：

```bash
sudo apt install ./tnca-mantis_1.1.0-ubuntu20.04_arm64.deb
```

Lite3 和常见的 Jetson Ubuntu 20.04 系统一般可以直接离线完成安装；如果系统较精简、缺少个别 Ubuntu 基础库，在联网状态下 `apt` 会自动补齐。

安装过程中会自动配置设备权限、写入默认标配参数，不会改动机器狗原有的控制程序。

### 第 3 步：启动服务（并设为开机自启）

```bash
sudo systemctl enable --now tnca-mantis.target
```

> **安全提示**：默认配置下，服务启动且 12V 电源已接通时，机械臂会自动缓慢展开至待机姿态，执行前请确保机械臂周围无人员及障碍物。

### 第 4 步：打开网页控制界面

用同一局域网下的电脑或平板打开浏览器，访问：

```text
http://<主机IP>:8080
```

可在主机终端执行 `hostname -I` 查看当前局域网 IP。网页支持实时查看彩色/深度画面、点选目标位置进行三维定位和一键抓取、手动控制机械臂关节和夹爪，以及查看设备状态与故障提示。完整界面功能与操作说明见 [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md)。

---

## 确认安装是否成功

如果打开网页前想先在终端里确认服务和硬件是否正常，可以依次执行：

```bash
# 1. 查看服务运行状态（6 项服务均为 active 即正常）
sudo mantis-commission status

# 2. 只读检查机械臂与相机状态（不会让机械臂动作）
sudo mantis-commission check-hardware
```

如果 `check-hardware` 中固件版本显示为 `1.1.0`、硬件反馈和相机信息均正常，说明软件与硬件连接都已就绪。

---

## 修改硬件配置（仅非标配置需要）

若实际硬件不是默认标配（例如使用了 `140 mm` 第三连杆、换用了旧款夹爪 `legacy_gripper`，或者主机上接了多个 USB 串口/相机需要手动指定），可使用自带的 `mantis-commission` 工具进行调整。

### 1. 查看当前识别到的串口和相机

```bash
sudo mantis-commission discover
```

### 2. 重新配置并重启生效

`--link3`、`--gripper`、`--camera` 为必填参数，加上 `--apply` 会自动保存配置并重启服务：

```bash
sudo mantis-commission configure \
  --link3 200 \
  --gripper gripper_a \
  --camera orbbec_astra_stereo_s_u3 \
  --apply
```

常用参数说明：
- `--link3`：第三连杆长度，填 `200` 或 `140`（单位 mm）。
- `--gripper`：末端夹爪型号，填 `gripper_a` 或 `legacy_gripper`。
- `--camera`：腕部相机型号，默认为 `orbbec_astra_stereo_s_u3`。
- `--link3-insertion-mm`：单机碳管两端插入量总和（单位 mm，默认 `0.0`，无单独标定值无需填写）。
- `--serial <路径>`：主机接有多个串口时，指定机械臂串口路径（如 `/dev/serial/by-id/...`）；传 `""` 可恢复自动识别。
- `--camera-serial <序列号>`：主机接有多台相机时，指定相机序列号；传 `""` 可恢复自动识别。
- `--startup-ready-pose`：上电初始化后是否自动回到待机姿态，填 `enabled`（默认）或 `disabled`。
- `--encoder`：视频编码方式，填 `jetson` 或 `x264`（默认已自动识别，一般不用改）。

> 所有配置文件都保存在 `/etc/tnca-mantis/` 目录中（如修改网页端口、网络绑定地址或调试选项可编辑其中的 `services.yaml`、`vision.yaml`）。手动改完文件后，执行 `sudo systemctl restart tnca-mantis.target` 生效。

---

## 日常使用、升级与卸载

### 常用服务命令

```bash
# 重启整套机械臂服务
sudo systemctl restart tnca-mantis.target

# 停止整套机械臂服务
sudo systemctl stop tnca-mantis.target

# 实时查看运行日志（排查问题时很有用）
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### 升级或重装

升级时会自动保留 `/etc/tnca-mantis/` 中的配置，操作前请先确认机械臂处于静止空闲状态：

```bash
# 升级到新版本
sudo apt install ./tnca-mantis_<新版本号>_arm64.deb

# 同版本覆盖重装
sudo apt install --reinstall ./tnca-mantis_1.1.0-ubuntu20.04_arm64.deb
```

### 卸载

```bash
# 卸载软件（保留配置文件，方便以后重装）
sudo apt remove tnca-mantis

# 彻底卸载并清除配置文件
sudo apt purge tnca-mantis
```

---

## 常见问题

- **机械臂接上电脑但提示故障，无法控制？**
  - 请先检查机械臂的 **12V 电源线** 是否已接通。未通 12V 舵机电源时，驱动板会触发保护报错；仅补接 12V 电源不会使驱动板自动重启，接通 12V 后需重启驱动板（按驱动板复位键，或断开 USB 与 12V 后重新上电）即可自动恢复。
- **升级或卸载时提示机械臂正在运行而被阻止？**
  - 为防止运动过程中突然断控，安装脚本会先检查机械臂是否空闲。请等待当前动作结束，或先运行 `sudo systemctl stop tnca-mantis.target` 后再执行 `apt` 命令。
- **主机接了多个 USB 串口或相机，没有自动连上？**
  - 运行 `sudo mantis-commission discover` 查看对应设备路径和序列号，再通过 `mantis-commission configure ... --serial <串口路径> --camera-serial <相机序列号> --apply` 指定绑定即可。
- **网页能打开，但相机画面一直加载不出来？**
  - 如果主机同时连着多张网卡（例如热点 + 网线 + 虚拟网卡），可以在 `/etc/tnca-mantis/services.yaml` 中将 `video_bind_address` 改成访问网页所用的那张网卡 IP，然后执行 `sudo systemctl restart tnca-mantis.target`。
- **升级 `.deb` 后需要重刷机械臂固件吗？**
  - 同大版本内一般无需刷写；如果新版本有固件升级要求，请前往 [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) 下载对应版本的离线刷写包单独升级。

更多问题排查（包括网页无法访问的处理与技术支持诊断信息收集），请查阅 [Mantis机械臂软件安装与使用说明.md](docs/zh/Mantis机械臂软件安装与使用说明.md)。

---

## 开源仓库与二次开发

如需了解底层通信协议、使用 C++ / ROS 2 编写自定义控制程序，或修改机械臂模型，可参阅 [Mantis机械臂二次开发说明.md](docs/zh/Mantis机械臂二次开发说明.md) 及以下开源仓库（`AGPL-3.0-or-later`）：

- **[TNCA-Robotics/mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)**：驱动板固件、通信协议文档与离线刷写工具
- **[TNCA-Robotics/mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)**：Linux 串口驱动、C++ 控制库与运动学库
- **[TNCA-Robotics/mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)**：ROS 2 机械臂模型、硬件接口与 MoveIt 2 配置

安装整机 `.deb` 后，对应的开源源码归档、接口定义与组件清单也会一并存放在 `/opt/tnca-mantis/share/release/` 目录中。

### 使用内置 ROS 2 命令行（可选）

如果需要在不改动系统 ROS 环境的情况下查看机械臂内部的 ROS 2 节点和话题，可以直接在命令前加上 `mantis-humble`：

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

---

## License

- Copyright (C) 2026 TNCA.
- Open-source core components bundled in this package (`mantis-firmware`, `mantis-sdk`, and `mantis-ros2`) are licensed under `AGPL-3.0-or-later`. Their corresponding source archive is installed at `/opt/tnca-mantis/share/release/mantis-public-source-1.1.0.tar.xz`, and third-party license notices are located under `/opt/tnca-mantis/share/licenses/`. All other TNCA proprietary application components have all rights reserved.
- Portions of the low-level hardware compatibility design and URDF meshes are adapted from Waveshare RoArm-M2 (`Copyright (C) 2025 Waveshare`, licensed under `GPL-3.0-or-later`).
