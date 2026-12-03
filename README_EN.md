# Lite3-XH Mantis Robotic Arm Software Release

English | [中文](README.md)

Welcome to the official software release portal for the **TNCA Lite3-XH Mantis Robotic Arm**.

This repository provides host software package downloads, user manuals, quick-start setup steps, routine operation commands, and links to the Mantis open-source repositories.

The host software package (`tnca-mantis`) integrates robotic arm control, depth camera vision, and a browser-based control interface inside an isolated `/opt/tnca-mantis` directory. It does not modify existing ROS environments on the robot dog or host computer—once installed, the arm can be controlled directly from a web browser.

> **Firmware Upgrade Notice**
>
> Installing or upgrading the host `.deb` package from this repository **does not modify the firmware on the robotic arm driver board**.
>
> To upgrade or re-flash the driver board firmware, download the matching offline firmware package from [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) and flash it separately according to its instructions. Host software `v1.1.0` requires firmware **`v1.1.0`**.

---

## Downloads & Documentation

### Software Packages & Repositories

| Resource | Description | Link |
| --- | --- | --- |
| **Host Software Package** | Download `tnca-mantis_1.1.0-ubuntu20.04_arm64.deb` and checksum files | [Releases](https://github.com/TNCA-Robotics/mantis-release/releases) |
| **Driver Board Firmware** | Firmware source code, communication protocol, and offline flashing tools | [TNCA-Robotics/mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) |
| **SDK Development** | Low-level serial driver, C++ API, and kinematics library | [TNCA-Robotics/mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) |
| **ROS 2 Development** | Robot model (URDF/Xacro), MoveIt 2, and Servo configurations | [TNCA-Robotics/mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) |

### User Manuals

| Manual | Scope / Contents | Link |
| --- | --- | --- |
| **Assembly Guide (Lite3 Explore)** | Hardware mounting and wiring for DEEP Robotics Lite3 Explore | [Mantis-Arm-Assembly-Guide-Lite3-Explore.md](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Explore.md) |
| **Assembly Guide (Lite3 Pro)** | Hardware mounting and wiring for DEEP Robotics Lite3 Pro | [Mantis-Arm-Assembly-Guide-Lite3-Pro.md](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Pro.md) |
| **Assembly Guide (Lite3 LiDAR)** | Hardware mounting and wiring for DEEP Robotics Lite3 LiDAR | [Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md](docs/en/Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md) |
| **Software Installation & User Guide** | Detailed setup, web interface walkthrough, troubleshooting, and support diagnostics | [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md) |
| **Developer Guide** | Integration guide for SDK, ROS 2, and system control interfaces | [Mantis-Arm-Developer-Guide.md](docs/en/Mantis-Arm-Developer-Guide.md) |

---

## Supported Platforms & Factory Defaults

- **Supported OS**: Ubuntu 20.04 (ARM64)
- **Verified Hosts**: DEEP Robotics Lite3 host computer (Pro / LiDAR), NVIDIA Jetson Orin NX / Xavier NX
- **Current Package**: `tnca-mantis_1.1.0-ubuntu20.04_arm64.deb`
- **Factory Default Hardware Configuration** (applied automatically on first install):
  - Link 3 length: `200 mm` (optional: `140 mm`)
  - End-effector gripper: `gripper_a`
  - Wrist depth camera: Orbbec `Astra Stereo S U3` (`orbbec_astra_stereo_s_u3`)
  - Video encoder: Auto-detected (hardware encoding on Jetson devices, software encoding otherwise)

---

## Quick Start

For first-time setup, complete mechanical assembly and wiring according to the matching Assembly Guide ([Lite3 Explore](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Explore.md) / [Lite3 Pro](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Pro.md) / [Lite3 LiDAR](docs/en/Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md)) and ensure sufficient safety clearance around the arm before installing the host software. Software can also be installed before hardware is attached; connected devices are detected automatically afterward.

### Step 1: Download and Transfer the Package

Download `tnca-mantis_1.1.0-ubuntu20.04_arm64.deb` (and the optional `.sha256` checksum file) from the [Releases](https://github.com/TNCA-Robotics/mantis-release/releases) page. If downloaded on a personal computer, transfer the file to the host computer (such as the Lite3 host) via USB drive or `scp`, log in over SSH, and navigate to the directory containing the package.

If the `.sha256` file was also downloaded, verify integrity first:

```bash
sha256sum -c tnca-mantis_1.1.0-ubuntu20.04_arm64.deb.sha256
```

### Step 2: Install the Software

Run the following command in the directory containing the `.deb` file:

```bash
sudo apt install ./tnca-mantis_1.1.0-ubuntu20.04_arm64.deb
```

On Lite3 and standard Jetson Ubuntu 20.04 images, installation completes directly offline. On minimal systems missing standard Ubuntu libraries, `apt` automatically fetches them when online.

Installation automatically configures device permissions and default hardware settings without altering existing robot dog control programs.

### Step 3: Start Services (and Enable on Boot)

```bash
sudo systemctl enable --now tnca-mantis.target
```

> **Safety Notice**: Under the default configuration, when services start with 12V power connected, the arm slowly moves to its standby pose automatically. Ensure people and obstacles are clear of the arm before running this command.

### Step 4: Open the Web Control Interface

From any computer or tablet on the same local network, open a browser and visit:

```text
http://<HOST_IP>:8080
```

Run `hostname -I` in the host terminal to find the current LAN IP address. The web interface provides live color/depth camera feeds, click-to-locate 3D positioning and one-click grasping, manual joint/Cartesian/gripper control, and real-time status and fault monitoring. For complete UI instructions, see [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md).

---

## Verifying Installation

To verify service and hardware health from the terminal before opening the web interface, run:

```bash
# 1. Check service status (all 6 services should show active)
sudo mantis-commission status

# 2. Run a read-only hardware and camera check (does not move the arm)
sudo mantis-commission check-hardware
```

When `check-hardware` reports firmware version `1.1.0` along with valid hardware feedback and camera status, both software and hardware connections are ready.

---

## Changing Hardware Configuration (Non-Standard Setups Only)

For hardware configurations other than the factory default (such as a `140 mm` Link 3, `legacy_gripper`, or explicit binding when multiple USB serial devices or cameras are connected), use the built-in `mantis-commission` tool.

### 1. List Detected Serial Devices and Cameras

```bash
sudo mantis-commission discover
```

### 2. Apply New Configuration

`--link3`, `--gripper`, and `--camera` are required. Passing `--apply` saves the configuration and restarts the services:

```bash
sudo mantis-commission configure \
  --link3 200 \
  --gripper gripper_a \
  --camera orbbec_astra_stereo_s_u3 \
  --apply
```

Common options:
- `--link3`: Link 3 nominal length, `200` or `140` (mm).
- `--gripper`: Gripper model, `gripper_a` or `legacy_gripper`.
- `--camera`: Wrist camera model (default: `orbbec_astra_stereo_s_u3`).
- `--link3-insertion-mm`: Per-unit total carbon-tube insertion depth at both ends in mm (default: `0.0`; leave unset unless a custom calibration value is provided).
- `--serial <PATH>`: Explicit serial device path (e.g., `/dev/serial/by-id/...`) when multiple serial devices are connected; pass `""` to restore auto-detection.
- `--camera-serial <SERIAL>`: Explicit camera serial number when multiple cameras are connected; pass `""` to restore auto-detection.
- `--startup-ready-pose`: Move to the ready pose automatically after power-on initialization, `enabled` (default) or `disabled`.
- `--encoder`: Video encoder backend, `jetson` or `x264` (auto-detected by default).

> All configuration files are stored under `/etc/tnca-mantis/` (for example, edit `services.yaml` or `vision.yaml` to change the web port, network bind address, or debug options). After manual edits, run `sudo systemctl restart tnca-mantis.target` to apply changes.

---

## Daily Operations, Upgrading, and Uninstalling

### Common Service Commands

```bash
# Restart all robotic arm services
sudo systemctl restart tnca-mantis.target

# Stop all robotic arm services
sudo systemctl stop tnca-mantis.target

# Follow live logs (helpful for troubleshooting)
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### Upgrading or Reinstalling

Upgrading preserves existing configuration files under `/etc/tnca-mantis/`. Ensure the robotic arm is idle before proceeding:

```bash
# Upgrade to a newer version
sudo apt install ./tnca-mantis_<NEW_VERSION>_arm64.deb

# Reinstall the same version
sudo apt install --reinstall ./tnca-mantis_1.1.0-ubuntu20.04_arm64.deb
```

### Uninstalling

```bash
# Remove software while keeping configuration files for future reinstalls
sudo apt remove tnca-mantis

# Completely remove software and delete configuration files
sudo apt purge tnca-mantis
```

---

## Troubleshooting

- **The arm is connected to the host but reports a fault and cannot be controlled.**
  - Check that the **12V power cable** is connected. Without 12V servo power, the driver board triggers a startup protection fault. Connecting 12V alone does not automatically reboot the driver board—after connecting 12V power, restart the driver board (press its reset button, or disconnect both USB and 12V before reconnecting) to recover automatically.
- **Upgrade or uninstall is blocked because the arm is busy.**
  - To avoid interrupting active motion, the package script verifies that the arm is idle first. Wait for the current motion to finish, or run `sudo systemctl stop tnca-mantis.target` before running `apt`.
- **Multiple USB serial devices or cameras are connected and the arm or camera does not connect automatically.**
  - Run `sudo mantis-commission discover` to inspect device paths and serial numbers, then bind them explicitly with `mantis-commission configure ... --serial <SERIAL_PATH> --camera-serial <CAMERA_SERIAL> --apply`.
- **The web page opens, but the camera video stream stays loading.**
  - On hosts with multiple active network interfaces (e.g., hotspot + Ethernet + virtual bridges), set `video_bind_address` in `/etc/tnca-mantis/services.yaml` to the IP address used to access the web interface, then run `sudo systemctl restart tnca-mantis.target`.
- **Does upgrading the `.deb` package require reflashing the driver board firmware?**
  - Generally no within the same major version. When a release requires a firmware update, download the matching offline flashing package from [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) and upgrade separately.

For further troubleshooting—including cases where the web control page cannot be reached and how to collect diagnostic information for technical support—refer to [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md).

---

## Open-Source Repositories & Secondary Development

To explore the low-level communication protocol, build custom C++ or ROS 2 control applications, or customize the robot model, refer to [Mantis-Arm-Developer-Guide.md](docs/en/Mantis-Arm-Developer-Guide.md) and the following open-source repositories (`AGPL-3.0-or-later`):

- **[TNCA-Robotics/mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)**: Driver board firmware, communication protocol docs, and offline flashing tools
- **[TNCA-Robotics/mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)**: Linux serial driver, C++ control library, and kinematics library
- **[TNCA-Robotics/mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)**: ROS 2 robot model, hardware interface, and MoveIt 2 configurations

After installing the `.deb` package, the corresponding open-source archive, interface definitions, and component manifest are also available under `/opt/tnca-mantis/share/release/`.

### Using the Built-in ROS 2 CLI (Optional)

To inspect internal ROS 2 nodes and topics without affecting the host system's ROS environment, prefix commands with `mantis-humble`:

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

---

## License

- Copyright (C) 2026 TNCA.
- Open-source core components bundled in this package (`mantis-firmware`, `mantis-sdk`, and `mantis-ros2`) are licensed under `AGPL-3.0-or-later`. Their corresponding source archive is installed at `/opt/tnca-mantis/share/release/mantis-public-source-1.1.0.tar.xz`, and third-party license notices are located under `/opt/tnca-mantis/share/licenses/`. All other TNCA proprietary application components have all rights reserved.
- Portions of the low-level hardware compatibility design and URDF meshes are adapted from Waveshare RoArm-M2 (`Copyright (C) 2025 Waveshare`, licensed under `GPL-3.0-or-later`).
