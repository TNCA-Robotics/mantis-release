# Lite3-XH Mantis 机械臂软件安装与使用说明

| 项目 | 说明 |
| --- | --- |
| 产品型号 | Lite3-XH Mantis 机械臂 |
| 适用平台 | 云深处 Lite3（探索版 / 专业版 / 激光版）、NVIDIA Jetson Orin NX / Xavier NX（Ubuntu 20.04 ARM64） |
| 软件版本 | `tnca-mantis` `v1.2.0`，配套驱动板固件 `v1.2.0` |
| 文档用途 | 面向整机直接使用者，说明上位机软件安装、日常开机连接、浏览器控制及常见问题排查 |

本文档为 **Lite3-XH Mantis 机械臂的软件安装与日常使用说明**，适用于希望安装整机软件并通过浏览器直接操作机械臂的用户：

- 尚未完成硬件装机与接线，请先参阅对应机型的组装说明：[Lite3 探索版](Mantis机械臂组装说明（Lite3探索版）.md) / [Lite3 专业版](Mantis机械臂组装说明（Lite3专业版）.md) / [Lite3 激光版](Mantis机械臂组装说明（Lite3激光版）.md)；
- 如需编写自定义程序、接入 HTTP / ROS 2 / C++ 接口或定制固件，请参阅 [Mantis机械臂二次开发说明.md](Mantis机械臂二次开发说明.md) 或对应开源仓库（[mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)、[mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)、[mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)）。

> **安全提示**：**严禁在机器狗运动过程中驱动机械臂。** 机器狗执行起立、趴下、转向、行走或机身姿态调整前，必须先将机械臂收回至安全位置并确认停稳；仅在机器狗静止稳定时方可操作机械臂。使用前请确认 12V 电源线、控制线与相机数据线连接牢固，运动范围内无人员、障碍物和易损物品；运行期间请勿手扶或强行阻挡连杆，同一时间仅保留一个控制端操作，如发生异常运动立即松开按钮并随时准备物理断开 12V 供电。

> **关于固件与上位机软件边界**：安装或升级上位机 `.deb` 软件包（`tnca-mantis`）**不会修改机械臂驱动板（ESP32）上的固件**。如需升级或重新刷写驱动板固件，请前往 [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) 下载对应版本的离线固件包单独刷写。

---

## 1. 系统简介

Lite3-XH Mantis 机械臂上位机软件包（`tnca-mantis`）集成了机械臂控制、深度相机视觉和浏览器操作界面，独立安装在 `/opt/tnca-mantis` 目录中，不影响机器狗或主机原有的 ROS 环境。

完成首次安装并开启自启后，日常开机只需等待机械臂进入待机姿态，局域网内的电脑或平板直接打开浏览器即可查看彩色/深度画面、执行一键夹取或手动控制机械臂。

![机械臂 Web 控制界面全览](../assets/software/web-ui-overview.png)

---

## 2. 使用前检查

通电与操作前，请依次确认：

1. 机械臂底座、连杆、夹爪及预装的奥比中光深度相机均固定牢固，无松动。
2. 机械臂控制线已插紧驱动板上方 USB-C 接口与机器狗智能仓（或探索版外部算力主机）接口。
3. 腕部相机 USB 数据线已接入机器狗（或外部算力主机）USB 3.0 接口，镜头清洁无遮挡。
4. 机械臂电源线已牢固连接机器狗 12V 供电口与机械臂电源接口，且机械臂驱动板供电拨动开关已向右拨至 **`ON`** 位置。
5. 操作电脑具备 Wi-Fi / 局域网连接能力，并装有现代浏览器（推荐 Chrome / Edge）。

---

## 3. 首次软件安装（仅首次使用执行一次）

> 已完成软件安装并开启自启的设备，日常使用请直接跳至 [第 4 章 日常开机与网页控制](#4-日常开机与网页控制)。

### 3.1 步骤一：在电脑联网状态下下载安装包

在操作电脑联网状态下，前往 [mantis-release Releases](https://github.com/TNCA-Robotics/mantis-release/releases) 下载以下两个文件到本地同一文件夹（例如桌面或“下载”目录）：

- `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb`
- `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256`

> **联网提醒**：机器狗 Wi-Fi 本身不提供互联网接入。下一步若电脑**仅连接机器狗 Wi-Fi**（未按[附录 A](#附录-alite3-网络架构与多网络冲突处理)同时配置其他可上网网络），将无法打开普通网页、搜索或下载文件；请务必在当前联网状态下先将上面两个文件下载到本地，并提前打开或保存本说明页面。

### 3.2 步骤二：连接控制主机并传输安装包

#### 方式 A：云深处 Lite3 机器狗主机（专业版 / 激光版）

1. 启动 Lite3 机器狗，在电脑 Wi-Fi 设置中连接机器狗无线网络：

   | 项目 | 内容 |
   | --- | --- |
   | Wi-Fi 名称（SSID） | `YSC-JYML-xxxxxx-5G` |
   | 初始 Wi-Fi 密码 | `12345678` |

   SSID 中的 `xxxxxx` 为设备标识，不同机器狗显示字符可能不同。机器狗 Wi-Fi 本身不提供外网接入，连接后系统提示“无 Internet”属于正常现象；**仅连接该 Wi-Fi 时**电脑只能与机器狗本地通信，无法访问互联网。

   首次操作建议暂时断开电脑的有线网、手机热点与 VPN，避免多网络路由冲突。如需在连接机器狗的同时保留互联网访问，请参阅[附录 A：Lite3 网络架构与多网络冲突处理](#附录-alite3-网络架构与多网络冲突处理)。

   ![连接机器狗 Wi-Fi](../assets/software/wifi-lite3-connected.png)

2. 在 Windows 中打开“终端”或 PowerShell：
   - **Windows 10**：按快捷键 `Win+R`，输入 `powershell` 回车；
   - **Windows 11**：右键任务栏 Windows 图标，选择“终端”（见下图）。

   ![Windows 11 右键开始菜单](../assets/software/windows-open-terminal-1.png)

   ![选择终端打开命令行](../assets/software/windows-open-terminal-2.png)

3. **将终端切换到安装包所在目录**。以下以 `D:\Downloads` 为例，实际操作时请替换为电脑上保存两个安装包文件的文件夹路径：
   - 在 Windows 文件资源管理器中，打开存放刚下载的两个安装包文件的文件夹：

     ![查看下载的安装包文件](../assets/software/windows-folder-files.png)

   - 单击窗口顶部**地址栏的空白处**（或按快捷键 `Ctrl+L`），待完整路径高亮选中后按 `Ctrl+C` 复制：

     ![选中并复制文件夹路径](../assets/software/windows-copy-folder-path.png)

   - 回到刚打开的终端窗口，运行 `cd "<刚才复制的路径>"` 切换目录，再运行 `ls` 确认列表中能看到 `.deb` 与 `.sha256` 两个文件（以 `D:\Downloads` 为例）：

     ```powershell
     cd "D:\Downloads"
     ls
     ```

     ![终端切换目录并确认文件存在](../assets/software/windows-terminal-ls.png)

4. **在当前目录中**执行 `scp` 将两个文件传输到机械臂控制主机（Lite3 常见地址为 `192.168.1.103`，用户名为 `ysc`）：

   ```bash
   scp tnca-mantis_1.2.0-ubuntu20.04_arm64.deb tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256 ysc@192.168.1.103:~/
   ```

   - 首次连接询问是否信任主机时，输入 `yes` 回车；
   - 提示输入密码时，输入一个英文半角单引号 `'` 后回车（输入密码时屏幕不显示字符属正常现象）。

5. 文件传输完成后，在同一终端执行 SSH 登录控制主机：

   ```bash
   ssh ysc@192.168.1.103
   ```

   输入登录密码 `'` 后，命令行提示符变为 `ysc@`，即表示已登录控制主机。

   > 若 `scp` / `ssh` 超时或无法连接，先断开除机器狗 Wi-Fi 外的其他网络后重试（或参阅[附录 A](#附录-alite3-网络架构与多网络冲突处理)）。若 PowerShell 提示无法识别 `ssh`，请在 Windows“可选功能”中安装“OpenSSH 客户端”。

#### 方式 B：Lite3 探索版外部算力主机 / Jetson 主机

确保控制主机（Ubuntu 20.04 ARM64）与操作电脑处于同一局域网。可直接用 U 盘拷贝安装包到主机并在本机终端操作，或通过 `scp` 传输后再执行 `ssh <用户名>@<主机IP>` 登录（在主机终端运行 `hostname -I` 可查看局域网 IP）。

### 3.3 步骤三：校验、安装并设为开机自启

在已登录的**控制主机终端**中进入安装包所在目录（上一步 `scp` 默认传至 `~/`），先清空机械臂周围人员与障碍物再依次执行：

> **安全提示**：默认配置下，当 12V 电源已接通且服务启动时，无论是首次启动还是升级重装自动恢复服务，机械臂都会自动缓慢展开至待机准备姿态。执行前请确认机器狗静止稳定且周围无人员和障碍物。

1. 校验安装包完整性并安装：

   ```bash
   sha256sum -c tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256
   sudo apt install ./tnca-mantis_1.2.0-ubuntu20.04_arm64.deb
   ```

   执行 `sudo` 命令提示输入密码时，输入主机登录密码（Lite3 常见为单个英文半角单引号 `'`）。

   Lite3 和常见的 Jetson Ubuntu 20.04 系统可直接离线完成安装；如极简系统缺少个别 Ubuntu 基础库，在联网状态下 `apt` 会自动补齐。安装时会自动配置设备权限并写入出厂标配参数（`200 mm` 第三连杆、`gripper_a` 夹爪、`orbbec_astra_stereo_s_u3` 深度相机、自动识别硬件/软件视频编码）。

2. 启动机械臂控制服务并设为开机自启：

   ```bash
   sudo systemctl enable --now tnca-mantis.target
   ```

### 3.4 步骤四：安装验收

在控制主机终端执行以下只读检查命令（不触发机械臂额外运动）：

```bash
# 查看 6 项服务运行状态（均为 active 即正常）
sudo mantis-commission status

# 只读检查机械臂固件、反馈与深度相机状态
sudo mantis-commission check-hardware
```

确认输出中固件版本为 `1.2.0`、硬件反馈与深度相机状态均正常，即完成首次安装，可直接进入[第 4 章](#4-日常开机与网页控制)使用网页控制。

> **说明**：标准出厂整机无需额外配置，完成上方验收即可使用。仅在确认设备采用 `140 mm` 第三连杆、`legacy_gripper` 夹爪，或主机接入多台同型串口/相机导致识别冲突时，才需按[附录 B](#附录-b硬件配置与多同型设备绑定)手动修改配置；如不确定，请直接跳过，切勿自行修改，确有疑问时先联系技术支持确认。当前 `1.2.0` 标准安装包内置奥比中光（`orbbec_astra_stereo_s_u3`）相机驱动，Intel RealSense D405 支持将在后续版本更新。

---

## 4. 日常开机与网页控制

完成第 3 章首次安装后，日常开机与操作全程只需使用浏览器。

> **联动安全提示**：**严禁在机器狗运动过程中驱动机械臂。** 机器狗执行起立、趴下、转向、行走或机身姿态调整前，请先将机械臂收回至安全位置并确认停稳。

### 4.1 开机与机械臂姿态确认

1. 启动 Lite3 机器狗（或为机械臂与外部算力主机上电）。
2. 通电后，机械臂首先自动运动至**上电启动位置**（如下图所示）。此时驱动板已正常上电、系统服务正在初始化，请勿触碰机械臂或进入其运动范围。

   ![机械臂上电启动位置](../assets/software/arm-power-on-pose.jpg)

3. 等待系统初始化完成后，机械臂会自动缓慢展开至**待机准备姿态**（如下图所示），此时即可连接网页控制。

   ![机械臂待机准备姿态](../assets/software/arm-ready-pose.jpg)

### 4.2 打开浏览器控制界面

操作电脑连入机器狗 Wi-Fi（`YSC-JYML-xxxxxx-5G`）或与控制主机处于同一局域网后，打开浏览器访问：

```text
http://192.168.1.103:8080
```

- 非 Lite3 主机请将 `192.168.1.103` 替换为实际主机 IP（可在主机终端运行 `hostname -I` 查询）。
- 页面加载完成且视频画面流畅显示后，即可开始操作。

### 4.3 一键夹取

控制界面左侧为“一键夹取”功能区，支持**彩色**与**深度**两路实时视频即时切换。

> **深度相机有效工作距离**：当前 `1.2.0` 默认仅设置最远测距上限 **`250 cm`**，近距以深度相机自身物理盲区为准；结合机械臂工作空间与深度成像质量，**推荐使镜头与目标物体保持 `25 cm`～`60 cm` 的距离**。当目标进入相机近距盲区时，彩色画面虽清晰，但深度画面可能呈黑色，点选目标时弹窗将显示`实际坐标: 不可用`并报错 `INVALID_DEPTH`。

1. **检查彩色与深度画面**：
   - **彩色**：观察目标物体的颜色、轮廓和位置；
   - **深度**：确认目标表面呈连续有效的彩色区域（非黑色空洞）。

   ![彩色视频画面](../assets/software/web-ui-color-stream.png) ![深度视频画面](../assets/software/web-ui-depth-stream.png)

2. **点选目标位置**：
   - 将目标物体置于机械臂前方可达区域内，周围预留夹爪活动空间；
   - 在视频画面中点击目标**顶部中心位置**（避开边缘、阴影或反光点），页面会弹出靶标与坐标框，显示`像素位置`与`实际坐标`（单位 `cm`）；
   - 当选点通过可执行检查且仍有效、整机允许启动抓取时，右下角**`确认抓取`**按钮变为可点击状态；核对靶标位置与坐标数值无异常后再点击执行。

   > **弹窗报错或`确认抓取`灰色时的处理方法**
   > - **`INVALID_DEPTH`（`实际坐标: 不可用`）**：切到左侧“深度”画面查看目标区域。若呈黑色且离镜头过近、落入深度盲区，用右侧自由控制（见 [4.4 节](#44-自由控制)）将机械臂抬高（`Z+`）或后退（`X−`），拉开至推荐距离 `25 cm`～`60 cm` 且目标显示有效色彩后再点选；若距离合适仍呈黑色，多为透明、反光、纯黑表面或强逆光，可微调角度、改善照明或换点平整漫反射区域。
   > - **`OUTSIDE_WORKSPACE`**：目标超出机械臂可达范围，将目标移至机械臂前方工作区内再点选。
   > - **`STALE_FRAME`**：所选视频帧已过期，点击`关闭`后重新点选即可。

   ![点选目标位置与坐标弹窗](../assets/software/web-ui-target-selected.png)

3. **执行夹取**：
   - 确认目标无误且工作区清空后，点击右下角**`确认抓取`**按钮，机械臂自动按“张开夹爪 → 接近目标 → 闭合夹爪 → 回归待命准备姿态（`ready`）”完成抓取；
   - 执行期间页面会锁定右侧手动按钮，请勿触碰机械臂或进入其运动范围。

### 4.4 自由控制

控制界面右侧为“自由控制”功能区，所有控制按钮均采用**按住运动、松开即停**方式；指针移出按钮、切换浏览器标签页或窗口失焦时，页面会立即发送停止命令；网络断开或控制流超时后，系统也会按点动有效期自动停机。已提交的自动抓取任务按自身流程执行，不受页面断开影响。

- **末端位置控制**：以机械臂基座坐标系 `base_link` 为参考，方向固定不随操作人员站位变化：

  | 轴向 | 对应方向 |
  | --- | --- |
  | `X+` / `X−` | 前 / 后 |
  | `Y+` / `Y−` | 左 / 右 |
  | `Z+` / `Z−` | 上 / 下 |

- **关节角度控制**：`J1+`/`J1−`（基座旋转）、`J2+`/`J2−`（肩部俯仰）、`J3+`/`J3−`（肘部俯仰）。接近限位或奇异姿态时系统会自动减速或停止，松开按钮并向安全方向退出即可。
- **夹爪控制**：`夹抓开` / `夹抓关` 控制夹爪张开与闭合（标配 `Gripper-A` 行程为 `0.0`～`2.15` rad）。夹紧物体后及时松开按钮，避免长时间顶紧硬物。
- **运动速度调节**：右侧下方滑块范围为 `0%`～`100%`，页面打开默认 `100%`，设为 `0%` 时按钮不产生运动。首次调试、狭小空间操作或更换负载时，建议先降至 `10%`～`20%` 短按试方向，确认安全后再逐步调高。

![右侧自由控制区与速度调节滑块](../assets/software/web-ui-manual-control.png)

### 4.5 结束操作与关机

1. 确认所有抓取任务与手动控制均已停止，释放夹爪负载，将机械臂移至断电自然下垂也不会碰撞机身或相机的安全停放姿态。
2. 关闭浏览器控制页面。
3. 直接按机器狗或主机的正常关机流程关机断电即可（系统关机时会自动停止机械臂服务）。

---

## 5. 日常维护与故障排查

### 5.1 常用运维命令

登录控制主机终端后可使用以下命令查看状态、重启服务或跟踪日志：

```bash
# 查看全部 6 项服务状态
sudo mantis-commission status

# 只读检查机械臂固件与深度相机
sudo mantis-commission check-hardware

# 重启整套机械臂服务（需先确认机械臂静止）
sudo systemctl restart tnca-mantis.target

# 临时停止整套机械臂服务
sudo systemctl stop tnca-mantis.target

# 实时查看全部服务日志
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### 5.2 常见问题排查

| 现象或报错 | 排查方法 |
| --- | --- |
| SSH / `scp` 无法连接 `192.168.1.103` | 确认电脑已连上机器狗 Wi-Fi，暂时断开网线、热点与 VPN 后重试；如需保留其他网络连接，请参阅[附录 A](#附录-alite3-网络架构与多网络冲突处理) |
| 浏览器打不开 `http://<主机IP>:8080` | 1. 确认电脑与主机在同一局域网/机器狗 Wi-Fi，并排除多网络路由冲突（见附录 A）；<br>2. 在主机执行 `sudo mantis-commission status` 确认 `mantis-web` 为 `active`；<br>3. 在主机执行 `curl -s http://127.0.0.1:8080/api/v1/system/state` 检查本地服务是否正常响应 |
| 页面已打开，但一直`连接中...`或`视频连接失败` | 1. 点击视频区提示条重试重连，检查相机 USB 线是否插牢（运行 `sudo mantis-commission check-hardware` 核验）；<br>2. 若主机连有多张网卡/虚拟网卡，在 `/etc/tnca-mantis/services.yaml` 中将 `video_bind_address` 设为访问网页所用的局域网 IP 后执行 `sudo systemctl restart mantis-video-gateway.service` |
| 机械臂已插 USB 但报故障（常见 `HARDWARE_FAULT` / `firmware startup fault` / `startup=3` / `wait 12v` / `power lost`） | 1. 确认 **12V 电源线**已插紧，且驱动板顶部供电拨动开关已向右拨至 **`ON`**；<br>2. 排除 12V 供电、舵机总线或过流等故障并清空机械臂周围障碍物后，可在主机终端直接执行 `/opt/tnca-mantis/bin/mantisctl reboot`，注意不要加 `sudo`，或通过 HTTP `POST /api/v1/device/reboot` 触发控制器软重启自动恢复，也可将机器狗整机关机断电再重新开机；<br>3. 若外部算力主机为独立供电且软重启仍未恢复，先拔下控制线让驱动板彻底断电，开启机器狗 12V 供电后再插回控制线。<br>原因：驱动板上电等待 12V 超过 15 s、运行期 12V 断电或存在总线/舵机故障时会锁存故障，需排除实际问题后通过软重启或重新上电恢复 |
| 控制按钮灰显无响应或提示 `BUSY` | 检查`运动速度`是否大于 `0%`，关闭多余的浏览器控制页面，运行 `sudo mantis-commission check-hardware` 查看实时状态与故障 |
| 点选目标提示 `INVALID_DEPTH` / `OUTSIDE_WORKSPACE` / `STALE_FRAME` | 1. **`STALE_FRAME`**（帧过期）：关闭弹窗重新点选即可；<br>2. **`INVALID_DEPTH`**（无有效深度）：确认目标未进入相机近距盲区，推荐保持 `25 cm`～`60 cm` 且深度画面显示有效色彩，过近时先用自由控制抬高（`Z+`）或后退（`X−`）机械臂；同时避开边缘、阴影及透明/强反光/纯黑表面；<br>3. **`OUTSIDE_WORKSPACE`**（超出范围）：将目标移至机械臂前方可达工作区内再重新点选 |
| 夹取位置持续固定偏移 | 检查腕部相机支架、夹爪与底座是否松动移位；拆装过相机或夹爪后需重新核验手眼标定 |
| 升级或卸载 `.deb` 时被拦截中止 | 安装脚本会先检测机械臂是否空闲。请先通过当前控制页面或控制程序结束动作，确认机械臂停稳后，可运行 `sudo mantis-commission check-idle` 确认返回 `Gateway confirmed IDLE`，再重新运行 `apt` |

### 5.3 联系技术支持时导出诊断信息

现场排查无果、需要技术支持协助定位时，可按以下两步导出并取回诊断文件：

1. 在**控制主机终端**运行以下命令，生成 `~/mantis-diagnostics.txt`：

   ```bash
   {
     echo "=== DATE ==="; date -Is
     echo "=== PACKAGE ==="; dpkg-query -W -f='${Package} ${Version}\n' tnca-mantis 2>&1
     echo "=== STATUS ==="; sudo mantis-commission status 2>&1
     echo "=== HARDWARE ==="; sudo mantis-commission check-hardware 2>&1
     echo "=== SYSTEM STATE ==="; curl -s http://127.0.0.1:8080/api/v1/system/state; echo
     echo "=== JOURNAL ==="; journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -n 200 --no-pager 2>&1
   } > ~/mantis-diagnostics.txt
   ```

2. 在**操作电脑本地终端**执行以下命令，将诊断文件拉回电脑当前目录：

   ```bash
   scp ysc@192.168.1.103:~/mantis-diagnostics.txt .
   ```

将 `mantis-diagnostics.txt` 连同设备序列号（S/N）、载体机型、故障复现步骤及现场照片/截图一并发送给技术支持（发送前注意隐去个人密码等敏感信息）。

---

## 附录 A：Lite3 网络架构与多网络冲突处理

### A.1 机器狗网络架构

Lite3 机器狗内部使用两个 IPv4 网段：

| 设备或接口 | IP 地址 | 作用 |
| --- | --- | --- |
| 机器狗 Wi-Fi 网络 | `192.168.2.0/24` | 操作电脑连接机器狗时使用的网段 |
| 运动控制主机 `p2p0` | `192.168.2.1` | 与机器狗 Wi-Fi 网络通信 |
| 运动控制主机 `eth1` | `192.168.1.120` | 与机械臂控制主机所在网段通信 |
| 机械臂控制主机 | `192.168.1.103/24` | 运行机械臂控制软件和 Web 服务 |

运动控制主机同时连接两个网段并开启了网络转发。当电脑只连接机器狗 Wi-Fi 时，访问 `192.168.1.103` 的数据会先到达 `192.168.2.1`，再转发到机械臂控制主机：

```text
Windows 电脑
    │
    │ 机器狗 Wi-Fi：192.168.2.0/24
    ▼
运动控制主机
    ├─ p2p0：192.168.2.1
    └─ eth1：192.168.1.120
             │
             │ 机器狗内部网络：192.168.1.0/24
             ▼
机械臂控制主机：192.168.1.103
```

### A.2 为什么同时连接外部网络可能失败

Windows 会使用“路由表”决定数据应从哪个网络接口发出，可以将路由表理解为一张“前往不同 IP 地址时应该走哪条路”的清单。

如果 Windows 在连接机器狗 Wi-Fi 的同时，还连接了有线网络、手机热点、VPN 或其他可上网网络，系统可能将前往 `192.168.1.103` 的数据发往外部网络，而不是发往机器狗的 `192.168.2.1`。此时即使机器狗 Wi-Fi 显示“已连接”，SSH 和 Web 页面仍会无法访问。

如果暂时断开其他网络后恢复正常，基本即可确认是路由选择冲突。必须保留外部网络时，可按以下方案处理。

### A.3 方案一：在 Windows 中添加临时路由（推荐，完整支持网页与视频流）

该方案明确告诉 Windows：访问 `192.168.1.103` 时必须经由机器狗 Wi-Fi 与 `192.168.2.1` 转发，可同时正常使用 SSH、网页控制与 WebRTC 实时视频流（需要管理员权限）：

1. 右键单击 Windows 开始菜单，选择“终端（管理员）”或“Windows PowerShell（管理员）”。
2. 查看当前已连接的网络接口：

   ```powershell
   Get-NetAdapter | Where-Object Status -eq "Up"
   ```

3. 确认机器狗 Wi-Fi 对应的接口名称。下例使用 `Wi-Fi`，若电脑显示为 `WLAN` 或其他名称，请替换为实际名称。
4. 添加一条只针对 `192.168.1.103` 的临时路由：

   ```powershell
   New-NetRoute -DestinationPrefix "192.168.1.103/32" -InterfaceAlias "Wi-Fi" -NextHop "192.168.2.1" -RouteMetric 1 -PolicyStore ActiveStore
   ```

   如果提示该路由已存在，先执行本节末尾的删除命令再重新添加。

5. 验证 SSH 与 Web 端口连通性：

   ```powershell
   Test-NetConnection 192.168.1.103 -Port 22
   Test-NetConnection 192.168.1.103 -Port 8080
   ```

   输出中看到 `TcpTestSucceeded : True` 即表示端口可达。该临时路由在电脑重启后自动失效；如需立即删除：

   ```powershell
   Remove-NetRoute -DestinationPrefix "192.168.1.103/32" -InterfaceAlias "Wi-Fi" -NextHop "192.168.2.1" -Confirm:$false
   ```

### A.4 方案二：通过运动控制主机 SSH 中转（仅命令行运维）

若暂时没有管理员权限修改路由表，仅需登录机械臂控制主机安装 `.deb` 或查看日志，可先登录运动控制主机再继续跳转：

```bash
# 1. 登录运动控制主机
ssh ysc@192.168.2.1

# 2. 登录成功后继续跳转至机械臂控制主机（默认密码同样为 '）
ssh ysc@192.168.1.103
```

> 说明：实时视频通过 WebRTC UDP 传输，SSH TCP 端口转发无法转发视频流；如需在保留其他网络连接的同时观看相机画面并操作网页，请使用 **方案一（临时路由）**。

---

## 附录 B：硬件配置与多同型设备绑定

> **注意**：`mantis-commission configure` 会直接覆盖整机硬件与运行标识配置，参数错误将导致夹爪、运动学或相机异常。标准出厂整机安装 `.deb` 后默认配置即已生效，无需运行本节命令；仅在确认了解各项参数含义并符合以下条件时操作，如有不确定请勿执行，先联系技术支持确认。

适用场景：

1. **特定硬件配置**：采用 `140 mm` 第三连杆或 `legacy_gripper` 夹爪的机型。当前 `1.2.0` 标准安装包仅内置奥比中光 `orbbec_astra_stereo_s_u3` 相机插件，Intel RealSense D405 支持将在后续版本更新。
2. **多台同型设备识别冲突**：控制主机额外接入了多台同芯片 USB 串口设备或同型号奥比中光相机，导致 `sudo mantis-commission check-hardware` 提示设备不唯一。Lite3 自带的前部 D435 与腕部奥比中光分属不同型号，无需手动绑定。
3. **开机归位、碳管微调或多机部署**：需要关闭上电自动展开至 `ready` 姿态、调整第三连杆碳管插入量补偿、切换视频编码器，或在同一局域网部署多台机械臂时指定独立实例名与 `ROS_DOMAIN_ID`。

### 配置步骤

1. 先查看当前已生效的硬件配置与运行标识，再扫描串口路径与相机序列号（均只读）：

   ```bash
   sudo mantis-commission status
   cat /etc/tnca-mantis/hardware.yaml
   sudo mantis-commission discover
   ```

2. 对照下表核对**完整参数**后执行 `configure`。

   > **配置说明**：`mantis-commission configure` 会按传入参数更新 `/etc/tnca-mantis/hardware.yaml`。必填项为 `--link3`、`--gripper`、`--camera`；未传 `--link3-insertion-mm`、`--startup-ready-pose`、`--serial`、`--camera-serial`、`--encoder`、`--instance-id` 与 `--domain-id` 时会自动沿用当前已保存配置，仅在无旧配置时将 `--link3-insertion-mm` 与 `--startup-ready-pose` 分别设为默认 `0.0` 与 `enabled`，并保留已配置的 `ready_pose` 与 `stow_pose`；切换为 `legacy_gripper` 时若旧预设位开度大于 `1.5` 会自动钳位至 `1.5`。加 `--apply` 会在空闲检查通过后自动重启服务使配置生效；若服务均已停止，不加 `--apply` 也会直接写入配置文件。

   | 参数 | 可选值 | 说明 |
   | --- | --- | --- |
   | `--link3` | `200` / `140` | 必填；第三连杆名义长度（mm），标配为 `200` |
   | `--gripper` | `gripper_a` / `legacy_gripper` | 必填；夹爪型号，标配 Gripper-A 为 `gripper_a` |
   | `--camera` | `orbbec_astra_stereo_s_u3` | 必填；腕部深度相机型号，当前 `1.2.0` 安装包仅内置奥比中光插件，`realsense_d405` 将在后续版本支持 |
   | `--link3-insertion-mm` | 浮点数（mm），省略沿用现值，无旧配置默认 `0.0` | 可选；单机第三连杆碳管插入量补偿，有效长度 = `link3 - link3_insertion_mm` |
   | `--serial` | 串口路径（如 `/dev/serial/by-id/...`） | 可选；多串口冲突时填写，传入 `""` 恢复自动识别 |
   | `--camera-serial` | 相机序列号 | 可选；多台同型相机冲突时填写，传入 `""` 恢复自动识别 |
   | `--startup-ready-pose` | `enabled` / `disabled`，省略沿用现值，无旧配置默认 `enabled` | 可选；是否允许开机初始化后自动展开至 `ready` 姿态，狭小空间或顶部有遮挡时可设为 `disabled` |
   | `--encoder` | `x264` / `jetson` | 可选；视频 H.264 编码后端。首次安装时若系统同时具备 `/etc/nv_tegra_release` 与 `/dev/nvhost-msenc` 则默认选 `jetson`，否则选 `x264` |
   | `--instance-id` | 符合 `[a-z][a-z0-9_]{0,31}`（默认 `mantis`） | 可选；多台机械臂同网运行时指定独立实例前缀，请通过本命令统一修改，勿仅手改 `runtime.env` |
   | `--domain-id` | `0`–`232` 整数（默认 `42`） | 可选；多台机械臂同网运行或隔离网络时修改 `ROS_DOMAIN_ID` |

   ```bash
   sudo mantis-commission configure \
     --link3 <200|140> \
     --link3-insertion-mm <当前插入量，如 0.0> \
     --gripper <gripper_a|legacy_gripper> \
     --camera orbbec_astra_stereo_s_u3 \
     --startup-ready-pose <enabled|disabled> \
     [--serial "<串口路径>"] \
     [--camera-serial "<相机序列号>"] \
     [--encoder <x264|jetson>] \
     [--instance-id <实例名>] \
     [--domain-id <0-232>] \
     --apply
   ```

   例如，在标配整机（`link3_insertion_mm` 为 `0.0`）上关闭“开机自动展开至 `ready` 姿态”：

   ```bash
   sudo mantis-commission configure \
     --link3 200 --link3-insertion-mm 0.0 \
     --gripper gripper_a --camera orbbec_astra_stereo_s_u3 \
     --startup-ready-pose disabled --apply
   ```

   > 按步骤 1 读到的实际硬件与标定值替换尖括号内参数（中括号内为按需传入项）。拆装相机支架后，需同步核验手眼标定。

---

## 附录 C：网页、视频与点选抓取进阶配置

> **注意**：以下配置项均有合理的出厂默认值，正常开箱使用无需修改。仅在确实遇到端口冲突、Wi-Fi 视频卡顿、跨网段访问黑屏或需要微调点选抓取偏移时按需调整；修改前建议运行 `sudo mantis-commission check-idle` 确认机械臂处于空闲状态，如不确定请直接跳过或先联系技术支持确认。

### C.1 点选抓取 TCP 偏移与抓取速度微调

原厂网页的点选抓取默认读取 `/opt/tnca-mantis/ros/humble/share/mantis_control_gateway/config/grasp_profiles.yaml` 中的 `strategy` 参数：

| 配置项 | 出厂默认值 | 说明与调整建议 |
| --- | --- | --- |
| `strategy.grasp_point_offset_tcp` | `[0.0, 0.0, 0.0]` | 夹爪实际抓取点相对默认 TCP 原点的三维偏移（单位 `m`，在夹爪 TCP 坐标系下表达）；更换不同厚度指垫、适应特定外形物品或补偿轻微装配误差时可按厘米/毫米级微调（例如 `0.01` 表示 `1 cm`） |
| `strategy.pregrasp_offset` | `[0.0, 0.0, 0.0]` | 基坐标系下的预抓取接近点偏移（单位 `m`）；偏移长度大于 `0.1 mm` 时生效，机械臂先移动至“目标点 + 偏移”预抓取位，再前往目标点抓取，完成后默认回归 `ready` 预设位 |
| `strategy.speed_scale` | `0.6` | 点选抓取中臂部轨迹规划的速度比例（夹爪开合固定按 `0.8 rad/s` 执行）；调试偏移或需要更低速稳妥抓取时可适当调小（如 `0.3`–`0.4`） |

修改保存后执行以下命令生效：

```bash
sudo systemctl restart mantis-control-gateway.service
```

> **升级提醒**：`grasp_profiles.yaml` 当前位于 `/opt/tnca-mantis/` 软件包安装目录内，后续通过 `apt` 升级或重装 `tnca-mantis` `.deb` 包时会恢复出厂默认值。修改后请自行记录或备份调整后的数值，升级后按需重新填入。

### C.2 网页端口、视频画质、跨网段穿透与主机保护阈值

以下配置文件均位于 `/etc/tnca-mantis/` 目录，升级 `.deb` 包时会保留修改：

| 常见需求 | 配置文件 | 配置项 | 出厂默认值 | 说明与调整建议 | 生效命令 |
| --- | --- | --- | --- | --- | --- |
| 修改网页端口（`8080` 被占用） | `/etc/tnca-mantis/services.yaml` | `web_listen` | `"0.0.0.0:8080"` | 改为其他未占用端口（如 `"0.0.0.0:8088"`） | `sudo systemctl restart mantis-web.service` |
| 跨网段 / VPN 观看网页视频 | `/etc/tnca-mantis/services.yaml` | `web_ice_servers`<br>`video_bind_address`<br>`video_stun_server`<br>`video_turn_server` | `[]`<br>`""`<br>`""`<br>`""` | 分别为浏览器侧与设备侧配置 WebRTC 穿透地址；留空时面向同局域网自动枚举网卡 | 改 `web_ice_servers` 重启 `mantis-web.service`；改 `video_*` 重启 `mantis-video-gateway.service` |
| 调整视频码率（Wi-Fi 卡顿降码率） | `/etc/tnca-mantis/vision.yaml` | `encoder.bitrate` | `2000000` | H.264 目标码率（bit/s，默认约 `2 Mbps`）；无线带宽受限时可适当调低（如 `1000000`） | `sudo systemctl restart mantis-vision.service` |
| 切换深度图显示色彩 | `/etc/tnca-mantis/vision.yaml` | `encoder.pseudocolor` | `true` | `true` 为伪彩显示，`false` 为灰度显示 | `sudo systemctl restart mantis-vision.service` |
| 自定义开机待命位与安全收起位 | `/etc/tnca-mantis/hardware.yaml` | `ready_pose`<br>`stow_pose` | `[0.0, 0.0, 2.356, 0.0]`<br>`[0.0, -1.50, 3.07, 0.0]` | 4 关节弧度数组 `[J1, J2, J3, gripper]`，分别控制开机展开待命位、抓取默认回归位与行进安全收起位 | `sudo systemctl restart tnca-mantis.target` |
| 启用主机层温压流与跟随误差保护 | `/etc/tnca-mantis/hardwared.yaml` | `max_temperature_c`<br>`max_motor_current_a`<br>`min_supply_voltage_v`<br>`max_supply_voltage_v`<br>`max_tracking_error_rad` | `0`（关闭） | 主机层可选保护阈值（`0` 为关闭）；允许填写范围：温度 `0–150 °C`、电流 `0–20 A`、最低/最高电压 `0–60 V`（启用最高电压时须满足 `min <= max`）、跟随误差 `0–6.3 rad`，超界会导致配置无法加载 | `sudo systemctl restart tnca-mantis.target` |

> 涉及自定义前端反向代理（`web_public_origin`）、ROS 2 相机原始图像/点云开关（`adapter.debug_images`）及产品 gRPC 监听（`gateway_tcp_address`）等集成开发配置，请参阅 [Mantis机械臂二次开发说明.md](Mantis机械臂二次开发说明.md) 附录 B。

---

## 附录 D：开源仓库与扩展接口概览

除开箱即用的网页控制界面外，Lite3-XH Mantis 从上层接口到底层固件共开放了四个层级的接口，其中 `mantis-ros2`、`mantis-sdk` 与 `mantis-firmware` 均以 `AGPL-3.0-or-later` 协议开源，可按集成需求选用：

| 接口层级 | 对应入口 / 开源仓库 | 主要提供内容 | 典型使用场景 |
| --- | --- | --- | --- |
| **HTTP / WebSocket API** | 本机 `http://<主机IP>:8080/api/v1` | 状态查询（`/system/state`）、位姿/轨迹/抓取/夹爪任务提交与取消（`/tasks/*`）、像素三维定位（`/vision/locate-pixel`）、停止控制（`/stop`）及 `/ws` 实时状态流与点动控制 | Python / 移动端 / 第三方调度系统快速集成，无需部署 ROS |
| **ROS 2 控制栈** | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)<br>本机调试：`mantis-humble` | URDF/Xacro 机械臂模型、`ros2_control` 硬件接口、解析逆解（IK）插件、MoveIt 2 与 MoveIt Servo 配置；整机默认运行在 `ROS_DOMAIN_ID=42` | 接入 ROS 2 Humble / MoveIt 2、二次定制运动规划、传感器与末端模型 |
| **C++ SDK 与串口守护** | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | 串口守护进程 `mantis-hardwared`（`hardware.sock` IPC）、C++ 设备客户端库 `libmantis_device`、命令行诊断工具 `mantisctl` 与解析运动学库 `libmantis_kinematics` | 不依赖 ROS 的轻量级 C++ 集成、关节级直控与底层硬件监控 |
| **驱动板固件与串口协议** | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) | ESP32 底层控制固件、JSON-v1 串口/HTTP 协议规范（115200 8N1）与 Linux 离线刷写包 | 驱动板固件独立升级、串口协议直连调试与底层功能定制 |

- **本机随包附带资料**：在已安装 `tnca-mantis` 的主机上，`/opt/tnca-mantis/share/release/` 目录内直接提供组件清单（`components.txt`）、开源源码归档（`mantis-public-source-<版本号>.tar.xz`）及设备 IPC 与产品控制 gRPC 的 `.proto` 接口定义（`interfaces/`）。
- **免环境干扰查看 ROS 2 话题**：在终端中使用 `mantis-humble ros2 node list` 或 `mantis-humble ros2 topic list` 可直接查看内部 ROS 2 节点与话题，不修改宿主机 ROS 环境。
- 完整的接口字段说明、调用顺序与示例代码，请参阅 [Mantis机械臂二次开发说明.md](Mantis机械臂二次开发说明.md)。
