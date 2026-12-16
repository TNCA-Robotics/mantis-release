# Lite3-XH Mantis Robotic Arm Software Release

English | [中文](README.md)

Welcome to the official software release portal for the **TNCA Lite3-XH Mantis Robotic Arm**.

This repository is the official software release and resource portal for the Mantis robotic arm, providing host software package downloads, user manuals, quick-start guidance, routine maintenance commands, and links to the open-source repositories.

The host software package (`tnca-mantis`) integrates robotic arm control, depth-camera vision, and a browser-based control interface inside an isolated `/opt/tnca-mantis` directory. It does not modify existing ROS environments on the robot dog or host computer—once installed, the arm can be controlled directly from a web browser.

---

## Setup Guide & Downloads

For first-time unboxing and setup, follow the resources below in order:

| Step / Resource | Scope & Contents | Link |
| --- | --- | --- |
| **1. Assembly Guide** | Mechanical mounting and wiring by robot dog model | [Lite3 Explore](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Explore.md)<br>[Lite3 Pro](docs/en/Mantis-Arm-Assembly-Guide-Lite3-Pro.md)<br>[Lite3 LiDAR](docs/en/Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md) |
| **2. Host Software Package** | Download `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb` and `.sha256` checksum | [Releases](https://github.com/TNCA-Robotics/mantis-release/releases) |
| **3. Software Installation & User Guide** | Complete illustrated guide: package transfer, Lite3 Wi-Fi and SSH login, verification, one-click grasping, manual control, and troubleshooting | [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md) |
| **4. Developer Guide (Optional)** | Integration guide for HTTP/WebSocket, custom web frontends, ROS 2, C++ SDK, and serial protocols | [Mantis-Arm-Developer-Guide.md](docs/en/Mantis-Arm-Developer-Guide.md) |

> **Firmware Upgrade Notice**
>
> Installing or upgrading the host `.deb` package from this repository **does not modify the firmware on the robotic arm driver board**. To upgrade or re-flash the driver board firmware, download the matching offline firmware package from [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) and flash it separately according to its bundled instructions. Host software `v1.2.0` requires firmware **`v1.2.0`**.

---

## Supported Platforms & Factory Defaults

- **Supported OS**: Ubuntu 20.04 (ARM64)
- **Verified Hosts**: DEEP Robotics Lite3 host computer (Pro / LiDAR), NVIDIA Jetson Orin NX / Xavier NX
- **Current Package**: `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb`
- **Factory Default Settings** (applied automatically on first install):
  - Link 3 length: `200 mm` (optional: `140 mm`)
  - End-effector gripper: `gripper_a`
  - Wrist depth camera: Orbbec `Astra Stereo S U3` (`orbbec_astra_stereo_s_u3`)
  - Video encoder: Auto-detected; hardware encoding is selected by default on Jetson hosts where both `/etc/nv_tegra_release` and `/dev/nvhost-msenc` are present, and software encoding otherwise

---

## Routine Maintenance Commands (Installed Systems)

The commands below are for checking status, upgrading, or uninstalling on systems where `tnca-mantis` is already installed; for first-time setup, follow [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md) above.

### Status Checks and Service Control

```bash
# Check all 6 services (each should report active)
sudo mantis-commission status

# Run a read-only check of firmware, feedback, and camera status (does not move the arm)
sudo mantis-commission check-hardware

# Restart all robotic arm services
sudo systemctl restart tnca-mantis.target

# Stop all robotic arm services
sudo systemctl stop tnca-mantis.target

# Follow live logs
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### Upgrading or Reinstalling

Upgrading preserves existing configuration files under `/etc/tnca-mantis/` and restores previously running services afterward. If 12V power is connected and startup ready pose is enabled, the arm may slowly move into its standby pose when services restart; clear obstacles around the arm and confirm it is stationary and idle before proceeding:

```bash
# Upgrade to a newer version
sudo apt install ./tnca-mantis_<NEW_VERSION>_arm64.deb

# Reinstall the same version
sudo apt install --reinstall ./tnca-mantis_1.2.0-ubuntu20.04_arm64.deb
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

- **The arm is connected to the host but reports a fault (e.g., `HARDWARE_FAULT` / `firmware startup fault`) and cannot be controlled.**
  - Confirm that the **12V power cable** is firmly plugged in, the driver board power slide switch is slid right to **`ON`**, and no bus or servo fault persists; clear obstacles around the arm, then run `/opt/tnca-mantis/bin/mantisctl reboot` (or call `POST /api/v1/device/reboot`) for a controlled soft reboot, or **power off Lite3 completely and power it back on** to recover.
  - If using an independently powered external host computer, you can also unplug the USB control cable so the driver board powers down completely, turn on Lite3 12V power first, then reconnect the USB cable.
  - Cause: A 12V wait timeout (`wait 12v`), runtime 12V power loss (`power lost`), or a bus/servo fault latches a fault state until resolved and recovered via soft reboot or power cycle.
- **Upgrade or uninstall is blocked because the arm is busy.**
  - To avoid interrupting active motion, the package script checks that the arm is idle first. End active motion through the active control page or program, confirm the arm is stationary, verify `sudo mantis-commission check-idle` returns `Gateway confirmed IDLE`, and then run `apt`.
- **Multiple identical USB serial devices or cameras are connected and cause auto-discovery conflicts.**
  - The Lite3 front D435 and wrist Orbbec are different camera models and do not conflict. If additional serial bridges using the same chip or a second Orbbec camera cause ambiguity, verify the devices first and bind them per [Appendix B of the Software Installation and User Guide](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md#appendix-b-hardware-configuration-and-multi-device-binding).
- **The web page opens, but the camera video stream stays loading.**
  - On hosts with multiple active network interfaces (e.g., hotspot, Ethernet, virtual bridges), set `video_bind_address` in `/etc/tnca-mantis/services.yaml` to the LAN IP address used to access the web interface, then run `sudo systemctl restart mantis-video-gateway.service`.

For further troubleshooting—including multi-network routing conflicts, unreachable web pages, and exporting diagnostics—refer to [Mantis-Arm-Software-Installation-and-User-Guide.md](docs/en/Mantis-Arm-Software-Installation-and-User-Guide.md).

---

## Open-Source Repositories & Secondary Development

To integrate over programming APIs, customize the robot model, or modify low-level control, refer to [Mantis-Arm-Developer-Guide.md](docs/en/Mantis-Arm-Developer-Guide.md) and the following open-source repositories (`AGPL-3.0-or-later`):

- **[mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)**: ROS 2 arm model (URDF / Xacro), hardware interface, MoveIt 2, and Servo configurations
- **[mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)**: Linux serial daemon, C++ device library, and analytical kinematics library
- **[mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)**: ESP32 driver board firmware, communication protocol docs, and offline flashing tools

On a host with `tnca-mantis` installed, the matching open-source archive, interface definitions, and component manifest are also bundled under `/opt/tnca-mantis/share/release/`.

### Using the Built-in ROS 2 CLI (Optional)

To inspect internal ROS 2 nodes and topics without modifying the host system's ROS environment, prefix commands with `mantis-humble`:

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

---

## License

- Copyright (C) 2026 TNCA.
- Open-source core components bundled in this package (`mantis-firmware`, `mantis-sdk`, and `mantis-ros2`) are licensed under `AGPL-3.0-or-later`. Their corresponding source archive is installed at `/opt/tnca-mantis/share/release/mantis-public-source-<version>.tar.xz`, and third-party license notices are located under `/opt/tnca-mantis/share/licenses/`. All other TNCA proprietary application components have all rights reserved.
- Portions of the low-level hardware compatibility design and URDF meshes are adapted from Waveshare RoArm-M2 (`Copyright (C) 2025 Waveshare`, licensed under `GPL-3.0-or-later`).
