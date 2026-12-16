# Lite3-XH Mantis Robotic Arm Software Installation and User Guide

| Item | Description |
| --- | --- |
| Product Model | Lite3-XH Mantis Robotic Arm |
| Supported Platforms | DEEP Robotics Lite3 (Explore / Pro / LiDAR), NVIDIA Jetson Orin NX / Xavier NX (Ubuntu 20.04 ARM64) |
| Software Version | `tnca-mantis` `v1.2.0` (paired with driver board firmware `v1.2.0`) |
| Scope | Host software installation, daily startup, browser-based control, and troubleshooting |

This guide covers host software installation and day-to-day browser control for the **Lite3-XH Mantis robotic arm**:

- If mechanical installation and wiring are not complete yet, start with the matching Assembly Guide: [Lite3 Explore](Mantis-Arm-Assembly-Guide-Lite3-Explore.md) / [Lite3 Pro](Mantis-Arm-Assembly-Guide-Lite3-Pro.md) / [Lite3 LiDAR](Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md).
- For custom application development, HTTP / ROS 2 / C++ integration, or firmware modification, see [Mantis-Arm-Developer-Guide.md](Mantis-Arm-Developer-Guide.md) and the open-source repositories ([mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware), [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk), [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)).

> **Safety Notice**: **Never drive the robotic arm while the quadruped robot is in motion.** Before any quadruped motion—including standing up, lying down, turning, walking, or body posture adjustment—retract the arm to a safe position and confirm it is completely stationary; operate the arm only when the quadruped is stationary and stable. Before use, verify that the 12V power, control, and camera cables are firmly seated and that people, obstacles, and fragile objects are clear of the workspace. Never grab or block the arm links during motion, keep only one browser control session open at a time, and release control buttons immediately—ready to disconnect 12V power—if any unexpected motion occurs.

> **Host Software vs. Driver Board Firmware**: Installing or upgrading the host `.deb` package (`tnca-mantis`) **does not touch firmware on the ESP32 driver board**. To update or re-flash driver board firmware, download the matching offline firmware bundle from [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) and flash it separately.

---

## 1. System Overview

The `tnca-mantis` host package installs arm control, depth-camera vision, and the web interface into a self-contained `/opt/tnca-mantis` directory, leaving the existing ROS environment on Lite3 or Jetson hosts untouched.

Once installed and enabled at boot, everyday operation requires only waiting for the arm to enter its standby pose and opening the web interface from any PC or tablet on the same network to view color/depth video, trigger one-click grasps, or jog the arm manually.

![Mantis Web Control Interface Overview](../assets/software/web-ui-overview.png)

---

## 2. Pre-Use Checks

Before powering on, verify the following:

1. The arm base, links, gripper, and wrist-mounted Orbbec depth camera are firmly secured with no loose hardware.
2. The arm control cable is seated in the upper USB-C port on the driver board and connected to the Lite3 smart bay (or external host computer on Lite3 Explore).
3. The wrist camera USB cable is plugged into a **USB 3.0** port on Lite3 (or the external host computer), and the lenses are clean and unobstructed.
4. The 12V power cable is firmly connected between the robot's 12V power output and the arm power jack, and the driver board power slide switch is slid right to **`ON`**.
5. The client PC has Wi-Fi or LAN connectivity and a modern browser (Chrome or Edge recommended).

---

## 3. First-Time Software Installation (One-Time Setup)

> If the software is already installed and set to start on boot, skip directly to [Section 4: Daily Startup and Web Control](#4-daily-startup-and-web-control).

### 3.1 Download the Installer

On a computer with internet access, download both files from [mantis-release Releases](https://github.com/TNCA-Robotics/mantis-release/releases) into the same folder (for example, Desktop or Downloads):

- `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb`
- `tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256`

> **Internet Access Notice**: The Lite3 Wi-Fi itself does not provide internet access. In the next step, if the PC is **connected only to the Lite3 Wi-Fi** (without simultaneously configuring another internet-capable network per [Appendix A](#appendix-a-lite3-network-architecture-and-multi-network-conflicts)), normal web pages, search, and downloads will be unavailable. Download both files locally while still online and keep this manual open or saved first.

### 3.2 Connect to the Host and Transfer Files

#### Option A: DEEP Robotics Lite3 Host (Pro / LiDAR)

1. Power on Lite3 and connect the client PC to the robot's Wi-Fi network:

   | Setting | Value |
   | --- | --- |
   | Wi-Fi Name (SSID) | `YSC-JYML-xxxxxx-5G` |
   | Default Password | `12345678` |

   `xxxxxx` is a unit-specific ID that varies per robot. The Lite3 Wi-Fi itself does not provide internet access, so Windows displaying *No Internet, secured* is expected; **when connected only to this Wi-Fi**, the PC communicates locally with the robot and cannot access the internet.

   For initial setup, temporarily disconnect wired Ethernet, mobile hotspots, and VPNs on the client PC to avoid routing conflicts. To keep internet access active at the same time, see [Appendix A: Lite3 Network Architecture and Multi-Network Conflicts](#appendix-a-lite3-network-architecture-and-multi-network-conflicts).

   ![Connected to Lite3 Wi-Fi Network](../assets/software/wifi-lite3-connected.png)

2. Open Terminal or PowerShell on Windows:
   - **Windows 10**: Press `Win+R`, type `powershell`, and press Enter.
   - **Windows 11**: Right-click the Start button on the taskbar and select **Terminal** (shown below).

   ![Right-Click Windows 11 Start Button](../assets/software/windows-open-terminal-1-en.png)

   ![Select Terminal from Menu](../assets/software/windows-open-terminal-2-en.png)

3. **Switch the terminal to the folder containing the downloaded files.** The example below uses `D:\Downloads`; replace it with the actual folder path where both installer files were saved:
   - Open File Explorer and navigate to the folder containing both downloaded installer files:

     ![Downloaded Installer Files in File Explorer](../assets/software/windows-folder-files.png)

   - Click the **empty area of the address bar** at the top of the window (or press `Ctrl+L`) to highlight the full path, then press `Ctrl+C` to copy it:

     ![Highlight and Copy Folder Path](../assets/software/windows-copy-folder-path.png)

   - Return to Terminal, run `cd "<copied-path>"` to switch into that folder, then run `ls` to confirm both the `.deb` and `.sha256` files appear (using `D:\Downloads` as an example):

     ```powershell
     cd "D:\Downloads"
     ls
     ```

     ![Switch Directory and Verify Files in Terminal](../assets/software/windows-terminal-ls.png)

4. **From that folder**, copy both files to the arm host via `scp` (standard Lite3 host IP: `192.168.1.103`, username: `ysc`):

   ```bash
   scp tnca-mantis_1.2.0-ubuntu20.04_arm64.deb tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256 ysc@192.168.1.103:~/
   ```

   - On first connection, type `yes` and press Enter to accept the host key fingerprint.
   - At the password prompt, enter a single straight apostrophe `'` and press Enter (typed password characters are hidden).

5. Once the copy finishes, log into the host over SSH from the same terminal:

   ```bash
   ssh ysc@192.168.1.103
   ```

   Enter `'` and press Enter. When the prompt changes to `ysc@`, the SSH session is ready.

   > If `scp` or `ssh` times out or fails to reach the host, disconnect all networks other than the Lite3 Wi-Fi and retry (or see [Appendix A](#appendix-a-lite3-network-architecture-and-multi-network-conflicts)). If PowerShell reports that `ssh` is not found, enable **OpenSSH Client** in Windows Optional Features.

#### Option B: Lite3 Explore External Host Computer / Jetson Host

Place the Ubuntu 20.04 ARM64 host and client PC on the same local network. Copy the installer onto the host via USB drive or `scp`, then open a local terminal or connect over `ssh <username>@<host-ip>` (run `hostname -I` on the host to find its LAN IP).

### 3.3 Verify, Install, and Enable Auto-Start

In the **SSH session on the host**, go to the directory containing the `.deb` file (`~/` by default after `scp`), clear people and obstacles around the arm, and run:

> **Safety Notice**: With default settings and 12V power connected, starting the services—whether on initial startup or when an upgrade/reinstall restores running services—slowly moves the arm into its standby pose. Confirm the quadruped is stationary and the workspace is clear before proceeding.

1. Verify the checksum and install the package:

   ```bash
   sha256sum -c tnca-mantis_1.2.0-ubuntu20.04_arm64.deb.sha256
   sudo apt install ./tnca-mantis_1.2.0-ubuntu20.04_arm64.deb
   ```

   When `sudo` asks for a password, enter the host login password (`'` by default on Lite3).

   On Lite3 and standard Jetson Ubuntu 20.04 images, installation completes offline. On stripped-down images missing base Ubuntu libraries, `apt` pulls them automatically when online. Installation automatically sets udev permissions and applies factory defaults (`200 mm` Link 3, `gripper_a`, `orbbec_astra_stereo_s_u3`, and auto-detected hardware/software video encoding).

2. Start all arm services and enable auto-start on boot:

   ```bash
   sudo systemctl enable --now tnca-mantis.target
   ```

### 3.4 Verify the Installation

Run these read-only checks in the host terminal (they do not move the arm):

```bash
# Check all 6 services (each should report active)
sudo mantis-commission status

# Read-only check of firmware version, hardware feedback, and depth camera
sudo mantis-commission check-hardware
```

Confirm that firmware version `1.2.0`, hardware feedback, and depth-camera status all report healthy. Initial setup is now complete—proceed directly to [Section 4: Daily Startup and Web Control](#4-daily-startup-and-web-control).

> **Note**: Standard factory units require no additional configuration and are ready to use after passing the checks above. Only follow [Appendix B](#appendix-b-hardware-configuration-and-multi-device-binding) to change hardware settings when confirmed to use a `140 mm` Link 3, `legacy_gripper`, or when multiple identical serial/camera devices on the host cause auto-discovery conflicts. If unsure, skip it and do not modify settings manually—contact technical support first if in doubt. The current `1.2.0` standard package bundles only the Orbbec (`orbbec_astra_stereo_s_u3`) camera driver; Intel RealSense D405 support will be updated in a future release.

---

## 4. Daily Startup and Web Control

After the one-time setup in Section 3, everyday operation takes place entirely in the browser.

> **Coordinated Safety Notice**: **Never drive the robotic arm while the quadruped robot is in motion.** Before standing up, lying down, turning, walking, or adjusting body posture, retract the arm to a safe position and confirm it is completely stationary.

### 4.1 Power-On and Pose Check

1. Power on Lite3 (or power on the arm and external host computer).
2. Immediately after power-on, the arm moves to its **power-on pose** (shown below) while the driver board boots and host services initialize. Keep hands and obstacles clear.

   ![Arm Power-On Startup Pose](../assets/software/arm-power-on-pose.jpg)

3. Once initialization completes, the arm slowly unfolds into its **standby pose** (shown below) and is ready for browser control.

   ![Arm Standby Ready Pose](../assets/software/arm-ready-pose.jpg)

### 4.2 Open the Web Control Interface

Connect the client PC to the Lite3 Wi-Fi (`YSC-JYML-xxxxxx-5G`) or the same LAN as the host, then open:

```text
http://192.168.1.103:8080
```

- On non-Lite3 hosts, replace `192.168.1.103` with the host's LAN IP (`hostname -I`).
- Wait for the live video stream to appear before commanding motion.

### 4.3 One-Click Grasping

The left panel handles one-click grasping and switches immediately between live **Color** (`彩色`) and **Depth** (`深度`) views.

> **Depth Camera Working Distance**: The current `1.2.0` default enforces only the maximum ranging limit of **`250 cm`**, while near range is bounded by the depth camera's physical blind zone. Considering the arm's reach and depth imaging quality, **keep the lens `25 cm`–`60 cm` from the target object**. When the target enters the near blind zone, the color feed still looks sharp, but the depth view may appear black and clicking the target shows `实际坐标: 不可用` (Unavailable) with an `INVALID_DEPTH` error.

1. **Check the Color and Depth Views**:
   - **Color** (`彩色`): Confirm target shape, color, and placement.
   - **Depth** (`深度`): Verify continuous colored depth data across the target surface with no black voids.

   ![Color Video Stream](../assets/software/web-ui-color-stream.png) ![Depth Video Stream](../assets/software/web-ui-depth-stream.png)

2. **Select the Grasp Target**:
   - Place the object within reachable range in front of the arm with enough clearance around it for the gripper fingers.
   - Click the **top center** of the object in the video frame (avoid edges, shadows, and bright reflections). A crosshair and popup appear showing pixel coordinates (`像素位置`) and 3D coordinates (`实际坐标`, in `cm`).
   - When the selected point passes reachability checks, remains valid, and the arm is ready to start a grasp, **Confirm Grasp** (`确认抓取`) at the bottom right becomes enabled; verify the crosshair and coordinates look reasonable before clicking.

   > **Handling Popup Errors or a Disabled *Confirm Grasp* Button**
   > - **`INVALID_DEPTH` (`实际坐标: 不可用`)**: Switch to the **Depth** (`深度`) view on the left. If the target appears black and is too close to the lens (inside the near blind zone), use the right-side manual controls (see [Section 4.4](#44-manual-control)) to lift (`Z+`) or retract (`X−`) the arm to the recommended `25 cm`–`60 cm` distance until colored depth appears over the target, then click again. If it stays black at valid range, the surface is likely transparent, glossy/reflective, matte pure black, or strongly backlit—adjust the viewing angle, improve diffuse lighting, or pick a flat, diffusely lit spot.
   > - **`OUTSIDE_WORKSPACE`**: The target is outside the arm's reachable envelope; move it closer into the front workspace and select again.
   > - **`STALE_FRAME`**: The selected video frame has expired; click **Close** (`关闭`) and select the target again.

   ![Target Selection Crosshair and Coordinate Popup](../assets/software/web-ui-target-selected.png)

3. **Run the Grasp**:
   - Confirm the target and workspace clearance, then click **Confirm Grasp** (`确认抓取`). The arm runs the sequence automatically: open gripper → approach → close gripper → return to the standby ready pose (`ready`).
   - Right-panel manual buttons stay locked during grasp execution; keep clear of the arm until motion finishes.

### 4.4 Manual Control

The right panel provides manual jogging. All motion buttons are **press-and-hold** (release to stop immediately). The page immediately sends a stop command if the cursor leaves a button, the browser tab switches, or the window loses focus; if the network drops or the jog stream times out, the controller automatically brakes once the jog validity window expires. Already accepted automatic grasp tasks run independently and are not canceled by a page disconnect.

- **End-Effector Position Control**: Referenced to the fixed `base_link` frame, independent of where the operator stands:

  | Axis | Motion |
  | --- | --- |
  | `X+` / `X−` | Forward / Backward |
  | `Y+` / `Y−` | Left / Right |
  | `Z+` / `Z−` | Up / Down |

- **Joint Control**: `J1+`/`J1−` (base yaw), `J2+`/`J2−` (shoulder pitch), `J3+`/`J3−` (elbow pitch). Near joint limits or singularities, motion automatically slows or stops; release the button and jog back toward a safe posture.
- **Gripper Control**: **Open Gripper** (`夹抓开`) and **Close Gripper** (`夹抓关`) control jaw opening (`0.0`–`2.15` rad on standard `Gripper-A`). Release the button once the object is gripped rather than stalling against rigid surfaces.
- **Speed Slider**: Scales speed from `0%` to `100%`; it defaults to `100%` on page load, and `0%` disables motion. When testing a new setup, working in tight quarters, or changing payloads, drop speed to `10%`–`20%` and tap briefly to confirm directions before speeding up.

![Right-Side Manual Control Panel and Speed Slider](../assets/software/web-ui-manual-control.png)

### 4.5 Parking and Shutdown

1. Make sure all grasp tasks and manual jogging have stopped, open the gripper to release any held object, and park the arm where it will not strike the chassis or camera when power is removed and the servos relax.
2. Close the browser control tab.
3. Shut down Lite3 or the host computer normally (shutdown stops arm services automatically).

---

## 5. Maintenance and Troubleshooting

### 5.1 Common Commands

Run these commands in the host terminal to check status, restart services, or watch logs:

```bash
# Check status of all 6 services
sudo mantis-commission status

# Read-only check of firmware and depth camera
sudo mantis-commission check-hardware

# Restart all arm services (make sure the arm is stationary first)
sudo systemctl restart tnca-mantis.target

# Temporarily stop all arm services
sudo systemctl stop tnca-mantis.target

# Stream live logs across all services
journalctl -u mantis-hardwared -u mantis-control-core -u mantis-control-gateway -u mantis-vision -u mantis-video-gateway -u mantis-web -f
```

### 5.2 Troubleshooting

| Symptom or Error | Resolution |
| --- | --- |
| SSH / `scp` cannot reach `192.168.1.103` | Confirm the PC is connected to the Lite3 Wi-Fi, disconnect Ethernet, hotspots, and VPNs temporarily, and retry. To keep another network active at the same time, see [Appendix A](#appendix-a-lite3-network-architecture-and-multi-network-conflicts). |
| Browser cannot open `http://<host-ip>:8080` | 1. Verify both devices are on the same LAN / Lite3 Wi-Fi with no routing conflicts (Appendix A);<br>2. Run `sudo mantis-commission status` on the host and check that `mantis-web` is `active`;<br>3. Run `curl -s http://127.0.0.1:8080/api/v1/system/state` on the host to verify the local web service responds. |
| Page opens, but video stays stuck on connecting or fails to load | 1. Click the video banner to reconnect and verify the camera USB plug (`sudo mantis-commission check-hardware`);<br>2. On hosts with multiple NICs or virtual interfaces, set `video_bind_address` in `/etc/tnca-mantis/services.yaml` to the LAN IP used to open the web page, then run `sudo systemctl restart mantis-video-gateway.service`. |
| Arm is connected via USB but reports a fault (e.g., `HARDWARE_FAULT` / `firmware startup fault` / `startup=3` / `wait 12v` / `power lost`) | 1. Confirm that the **12V power cable** is firmly plugged in and the driver board power slide switch is slid right to **`ON`**;<br>2. Resolve any 12V supply, servo bus, or overcurrent fault and clear obstacles around the arm, then run `/opt/tnca-mantis/bin/mantisctl reboot` directly as the service user without `sudo` in the host terminal or send HTTP `POST /api/v1/device/reboot` to trigger a controlled soft reboot and automatic recovery—or power off Lite3 completely and power it back on;<br>3. If using an independently powered external host computer and a soft reboot does not recover, unplug the USB control cable so the driver board powers down completely, turn on Lite3 12V power first, then reconnect the USB cable.<br>Cause: Waiting more than 15 s for 12V power at boot, losing 12V power during operation, or encountering a bus/servo fault latches a fault until the cause is resolved and the controller is soft-rebooted or power-cycled. |
| Control buttons are disabled or report `BUSY` | Confirm the speed slider is above `0%`, close any duplicate browser control tabs, and run `sudo mantis-commission check-hardware` to inspect live state and faults. |
| Target click reports `INVALID_DEPTH`, `OUTSIDE_WORKSPACE`, or `STALE_FRAME` | 1. **`STALE_FRAME`**: Close the popup and click again;<br>2. **`INVALID_DEPTH`**: Confirm the target is outside the camera's near blind zone (`25 cm`–`60 cm` recommended with valid color in the depth view)—lift (`Z+`) or retract (`X−`) if too close, and avoid edges, shadows, or transparent/glossy/pure-black surfaces;<br>3. **`OUTSIDE_WORKSPACE`**: Move the object into the reachable zone in front of the arm and select again. |
| Grasp position is consistently offset | Check the wrist camera mount, gripper, and arm base for looseness or shift; re-verify hand-eye calibration after any camera or gripper removal. |
| `.deb` upgrade or removal is blocked | The package script checks that the arm is idle first. End active motion through the active control page or program, confirm the arm is stationary, verify `sudo mantis-commission check-idle` returns `Gateway confirmed IDLE`, and then run `apt`. |

### 5.3 Collecting Diagnostics for Support

If local troubleshooting does not resolve the issue, capture and pull a diagnostic bundle in two steps:

1. Run the following in the **host terminal** to generate `~/mantis-diagnostics.txt`:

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

2. Run the following in the **local PC terminal** to download the file into the current folder:

   ```bash
   scp ysc@192.168.1.103:~/mantis-diagnostics.txt .
   ```

Send `mantis-diagnostics.txt` along with the unit serial number (S/N), robot variant, steps to reproduce, and any photos or screenshots to technical support (remove any personal passwords or sensitive details first).

---

## Appendix A: Lite3 Network Architecture and Multi-Network Conflicts

### A.1 Lite3 Internal Network Layout

Lite3 uses two internal IPv4 subnets:

| Device or Interface | IP Address | Role |
| --- | --- | --- |
| Lite3 Wi-Fi subnet | `192.168.2.0/24` | Subnet assigned to client PCs on the Lite3 Wi-Fi |
| Motion host `p2p0` | `192.168.2.1` | Connects to the Lite3 Wi-Fi subnet |
| Motion host `eth1` | `192.168.1.120` | Connects to the arm host subnet |
| Arm host computer | `192.168.1.103/24` | Runs the arm control stack and web server |

The motion host bridges both subnets with IP forwarding enabled. When the client PC is connected only to the Lite3 Wi-Fi, traffic to `192.168.1.103` routes through `192.168.2.1` to the arm host:

```text
Windows PC
    │
    │ Lite3 Wi-Fi: 192.168.2.0/24
    ▼
Motion Host
    ├─ p2p0: 192.168.2.1
    └─ eth1: 192.168.1.120
             │
             │ Internal Robot Network: 192.168.1.0/24
             ▼
Arm Host Computer: 192.168.1.103
```

### A.2 Why Simultaneous External Networks Can Break Connectivity

Windows relies on its routing table to choose which network adapter handles each destination IP.

When Windows is connected simultaneously to the Lite3 Wi-Fi and another internet-connected network (wired Ethernet, mobile hotspot, or VPN), traffic destined for `192.168.1.103` may be routed out the external adapter instead of `192.168.2.1`. Even though the Lite3 Wi-Fi still shows as connected, SSH and the web UI become unreachable.

If disconnecting other networks immediately restores access, a routing conflict is confirmed. When external connectivity must stay active, use one of the two workarounds below.

### A.3 Option 1: Add a Temporary Route on Windows (Recommended: Full Web UI & Video)

This explicitly sends `192.168.1.103` traffic through the Lite3 Wi-Fi adapter and `192.168.2.1`, keeping SSH, web control, and WebRTC live video working simultaneously (requires Administrator privileges):

1. Right-click the Windows Start button and select **Terminal (Admin)** or **Windows PowerShell (Admin)**.
2. List active network adapters:

   ```powershell
   Get-NetAdapter | Where-Object Status -eq "Up"
   ```

3. Note the adapter alias for the Lite3 Wi-Fi. The command below uses `Wi-Fi`; substitute `WLAN` or the actual alias shown if different.
4. Add a temporary host route for `192.168.1.103`:

   ```powershell
   New-NetRoute -DestinationPrefix "192.168.1.103/32" -InterfaceAlias "Wi-Fi" -NextHop "192.168.2.1" -RouteMetric 1 -PolicyStore ActiveStore
   ```

   If Windows reports that the route already exists, run the removal command at the end of this section first, then add it again.

5. Verify SSH and web port reachability:

   ```powershell
   Test-NetConnection 192.168.1.103 -Port 22
   Test-NetConnection 192.168.1.103 -Port 8080
   ```

   `TcpTestSucceeded : True` confirms reachability. The temporary route clears automatically after a reboot; to remove it right away:

   ```powershell
   Remove-NetRoute -DestinationPrefix "192.168.1.103/32" -InterfaceAlias "Wi-Fi" -NextHop "192.168.2.1" -Confirm:$false
   ```

### A.4 Option 2: SSH Jump Through the Motion Host (CLI Only)

If Administrator privileges are unavailable and only terminal access is needed to install `.deb` packages or read logs, SSH into the motion host first and hop to the arm host:

```bash
# 1. Log into the motion host
ssh ysc@192.168.2.1

# 2. Hop to the arm host (default password is also ')
ssh ysc@192.168.1.103
```

> **Note**: Live video streams use WebRTC over UDP, which SSH TCP port forwarding cannot carry. To view video and operate the web UI while staying connected to another network, use **Option 1 (Temporary Route)**.

---

## Appendix B: Hardware Configuration and Multi-Device Binding

> **Caution**: `mantis-commission configure` directly overwrites system-wide hardware and runtime identity settings; incorrect parameters will cause gripper, kinematics, or camera malfunctions. Default settings already take effect automatically after installing the `.deb` on standard factory units, so this section is not needed for standard setups. Proceed only when each parameter is clearly understood and one of the cases below applies; if unsure, do not run these commands and contact technical support first.

Applicable scenarios:

1. **Specific hardware configurations**: Units equipped with a `140 mm` Link 3 or `legacy_gripper`. The current `1.2.0` standard package bundles only the Orbbec `orbbec_astra_stereo_s_u3` camera plugin; Intel RealSense D405 support will be updated in a future release.
2. **Multiple identical devices causing auto-discovery conflicts**: Hosts with additional USB serial bridges using the same chip or a second Orbbec camera attached, causing `sudo mantis-commission check-hardware` to report ambiguous devices. The Lite3 front D435 and wrist Orbbec are different camera models and require no manual binding.
3. **Startup ready pose, Link 3 tuning, or multi-arm deployment**: Disabling automatic expansion to the `ready` pose on power-on, setting Link 3 carbon-tube insertion compensation, switching the video encoder backend, or assigning distinct instance names and `ROS_DOMAIN_ID` values when multiple arms operate on the same network.

### Configuration Steps

1. Read the active hardware settings and runtime identity first, then scan serial paths and camera serial numbers (all read-only):

   ```bash
   sudo mantis-commission status
   cat /etc/tnca-mantis/hardware.yaml
   sudo mantis-commission discover
   ```

2. Verify the **complete parameter set** against the table below before running `configure`.

   > **Note**: `mantis-commission configure` updates `/etc/tnca-mantis/hardware.yaml` from the flags passed on that run. `--link3`, `--gripper`, and `--camera` are required; omitting `--link3-insertion-mm`, `--startup-ready-pose`, `--serial`, `--camera-serial`, `--encoder`, `--instance-id`, or `--domain-id` preserves the currently saved settings (defaulting `--link3-insertion-mm` to `0.0` and `--startup-ready-pose` to `enabled` only when no prior config exists). Existing `ready_pose` and `stow_pose` entries are preserved as well, and switching to `legacy_gripper` automatically clamps any preserved gripper opening above `1.5` down to `1.5`. Passing `--apply` checks idle state and restarts services to apply changes; if all services are already stopped, running `configure` without `--apply` still writes the configuration files.

   | Parameter | Allowed Values | Description |
   | --- | --- | --- |
   | `--link3` | `200` / `140` | Required; nominal Link 3 length in mm (standard: `200`) |
   | `--gripper` | `gripper_a` / `legacy_gripper` | Required; gripper model (standard Gripper-A: `gripper_a`) |
   | `--camera` | `orbbec_astra_stereo_s_u3` | Required; wrist depth camera model. The current `1.2.0` package ships only the Orbbec plugin; `realsense_d405` will be supported in a future release |
   | `--link3-insertion-mm` | Float in mm (preserves current value if omitted; default `0.0`) | Optional; Link 3 carbon-tube insertion compensation (effective length = `link3 - link3_insertion_mm`) |
   | `--serial` | Serial path (e.g., `/dev/serial/by-id/...`) | Optional; set only on multi-serial conflicts, or pass `""` to restore auto-discovery |
   | `--camera-serial` | Camera serial number | Optional; set to resolve multi-camera conflicts, or pass `""` to restore auto-discovery |
   | `--startup-ready-pose` | `enabled` / `disabled` (preserves current value if omitted; default `enabled`) | Optional; whether the arm automatically moves to the `ready` pose after power-on initialization; set to `disabled` in confined spaces or when overhead clearance is restricted |
   | `--encoder` | `x264` / `jetson` | Optional; H.264 video encoder backend. Initial setup selects `jetson` automatically when both `/etc/nv_tegra_release` and `/dev/nvhost-msenc` exist; otherwise `x264` is used |
   | `--instance-id` | Matches `[a-z][a-z0-9_]{0,31}` (default `mantis`) | Optional; distinct instance prefix for multi-arm deployments on the same network; use this command instead of hand-editing `runtime.env` alone |
   | `--domain-id` | Integer `0`–`232` (default `42`) | Optional; custom `ROS_DOMAIN_ID` for multi-arm networks or isolated environments |

   ```bash
   sudo mantis-commission configure \
     --link3 <200|140> \
     --link3-insertion-mm <current-insertion-mm, e.g. 0.0> \
     --gripper <gripper_a|legacy_gripper> \
     --camera orbbec_astra_stereo_s_u3 \
     --startup-ready-pose <enabled|disabled> \
     [--serial "<serial-path>"] \
     [--camera-serial "<camera-serial>"] \
     [--encoder <x264|jetson>] \
     [--instance-id <instance-id>] \
     [--domain-id <0-232>] \
     --apply
   ```

   For example, to disable automatic expansion to the `ready` pose on power-on for a standard factory unit (with `link3_insertion_mm` equal to `0.0`):

   ```bash
   sudo mantis-commission configure \
     --link3 200 --link3-insertion-mm 0.0 \
     --gripper gripper_a --camera orbbec_astra_stereo_s_u3 \
     --startup-ready-pose disabled --apply
   ```

   > Replace angle-bracket values with the actual hardware and calibration values read in Step 1 (bracketed flags are optional). Re-verify hand-eye calibration after remounting the camera bracket.

---

## Appendix C: Advanced Web, Video, and Click-to-Grasp Settings

> **Caution**: All parameters below ship with validated factory defaults and require no changes for standard operation. Adjust them only when resolving port conflicts, limited Wi-Fi bandwidth, cross-subnet video streaming issues, or fine-tuning click-to-grasp offsets. Run `sudo mantis-commission check-idle` before editing settings; if unsure, skip this appendix or contact technical support first.

### C.1 Click-to-Grasp TCP Offset and Speed Tuning

Built-in web click-to-grasp reads default `strategy` parameters from `/opt/tnca-mantis/ros/humble/share/mantis_control_gateway/config/grasp_profiles.yaml`:

| Parameter | Factory Default | Description and Tuning Notes |
| --- | --- | --- |
| `strategy.grasp_point_offset_tcp` | `[0.0, 0.0, 0.0]` | 3D grasp point offset relative to the default TCP origin (meters, expressed in the gripper TCP frame); fine-tune in millimeter/centimeter increments (e.g., `0.01` = `1 cm`) when using thicker finger pads, targeting specific object shapes, or compensating minor assembly tolerances |
| `strategy.pregrasp_offset` | `[0.0, 0.0, 0.0]` | Pre-grasp approach offset in the base frame (meters); active when the offset length exceeds `0.1 mm`, moving first to `target + offset`, then to the target to grasp, and defaulting afterward to the `ready` preset pose |
| `strategy.speed_scale` | `0.6` | Speed scaling factor for arm trajectories during click-to-grasp (gripper opening and closing run at `0.8 rad/s`); reduce (e.g., `0.3`–`0.4`) when testing offsets or requiring slower arm motion |

After saving changes, restart the control gateway service to apply:

```bash
sudo systemctl restart mantis-control-gateway.service
```

> **Upgrade Notice**: `grasp_profiles.yaml` currently resides inside the `/opt/tnca-mantis/` package installation directory and is reset to factory defaults when upgrading or reinstalling `tnca-mantis` `.deb` via `apt`. Record or back up custom values and re-apply them after package upgrades if needed.

### C.2 Web Port, Video Quality, Cross-Subnet Streaming, and Host Safety Thresholds

The configuration files below reside under `/etc/tnca-mantis/` and are preserved across `.deb` upgrades:

| Use Case | Configuration File | Key(s) | Factory Default | Description and Adjustment | Service Restart |
| --- | --- | --- | --- | --- | --- |
| Change web port (`8080` conflict) | `/etc/tnca-mantis/services.yaml` | `web_listen` | `"0.0.0.0:8080"` | Set to another free port (e.g., `"0.0.0.0:8088"`) | `sudo systemctl restart mantis-web.service` |
| View live video across subnets / VPN | `/etc/tnca-mantis/services.yaml` | `web_ice_servers`<br>`video_bind_address`<br>`video_stun_server`<br>`video_turn_server` | `[]`<br>`""`<br>`""`<br>`""` | Configure browser-side and device-side WebRTC NAT traversal; empty values enumerate local interfaces automatically for LAN use | Restart `mantis-web.service` for `web_ice_servers`; restart `mantis-video-gateway.service` for `video_*` |
| Lower video bitrate (congested Wi-Fi) | `/etc/tnca-mantis/vision.yaml` | `encoder.bitrate` | `2000000` | H.264 target bitrate in bit/s (default ~`2 Mbps`); lower (e.g., `1000000`) on constrained Wi-Fi links | `sudo systemctl restart mantis-vision.service` |
| Switch depth display palette | `/etc/tnca-mantis/vision.yaml` | `encoder.pseudocolor` | `true` | `true` for pseudocolor, `false` for grayscale | `sudo systemctl restart mantis-vision.service` |
| Enable host-side temperature, current, voltage, or tracking-error limits | `/etc/tnca-mantis/hardwared.yaml` | `max_temperature_c`<br>`max_motor_current_a`<br>`min_supply_voltage_v`<br>`max_supply_voltage_v`<br>`max_tracking_error_rad` | `0` (disabled) | Optional host-layer thresholds (`0` disables each check); allowed ranges are `0–150 °C` (temperature), `0–20 A` (current), `0–60 V` (min/max supply voltage, with `min <= max` when max is non-zero), and `0–6.3 rad` (tracking error). Out-of-range values fail config load | `sudo systemctl restart tnca-mantis.target` |
| Customize startup ready pose and safe stow pose | `/etc/tnca-mantis/hardware.yaml` | `ready_pose`<br>`stow_pose` | `[0.0, 0.0, 2.356, 0.0]`<br>`[0.0, -1.50, 3.07, 0.0]` | 4-joint radian arrays `[J1, J2, J3, gripper]` controlling the power-on ready pose, default grasp return pose, and travel stow pose | `sudo systemctl restart tnca-mantis.target` |

> For developer-focused integration switches such as custom frontend reverse-proxy Origin (`web_public_origin`), ROS 2 raw camera/point-cloud publishing (`adapter.debug_images`), and product gRPC TCP listening (`gateway_tcp_address`), see Appendix B of [Mantis-Arm-Developer-Guide.md](Mantis-Arm-Developer-Guide.md).

---

## Appendix D: Open-Source Repositories and Integration Interfaces

Beyond the built-in web UI, Lite3-XH Mantis exposes four integration layers from high-level APIs down to firmware, with `mantis-ros2`, `mantis-sdk`, and `mantis-firmware` open-sourced under `AGPL-3.0-or-later`:

| Layer | Entry Point / Repository | Provided Capabilities | Typical Use Cases |
| --- | --- | --- | --- |
| **HTTP / WebSocket API** | Local `http://<host-ip>:8080/api/v1` | State queries (`/system/state`), pose/trajectory/grasp/gripper tasks and cancellation (`/tasks/*`), 3D pixel localization (`/vision/locate-pixel`), stop control (`/stop`), and `/ws` live telemetry & jogging | Quick Python, mobile, or fleet-controller integration without ROS |
| **ROS 2 Stack** | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)<br>Local CLI: `mantis-humble` | URDF/Xacro arm models, `ros2_control` hardware interface, analytic IK plugin, MoveIt 2 and MoveIt Servo configs (default runtime domain: `ROS_DOMAIN_ID=42`) | ROS 2 Humble / MoveIt 2 integration, custom motion planning, custom sensors or end effectors |
| **C++ SDK & Serial Daemon** | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | Serial daemon `mantis-hardwared` (`hardware.sock` IPC), C++ device client `libmantis_device`, CLI tool `mantisctl`, and analytic kinematics library `libmantis_kinematics` | Lightweight ROS-free C++ integration, direct joint control, and low-level hardware monitoring |
| **Driver Board Firmware & Protocol** | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) | ESP32 firmware, JSON-v1 serial/HTTP protocol spec (115200 8N1), and Linux offline flashing bundles | Standalone firmware updates, direct serial debugging, and low-level firmware customization |

- **Bundled release files on host**: On a host with `tnca-mantis` installed, `/opt/tnca-mantis/share/release/` provides the component manifest (`components.txt`), public source archive (`mantis-public-source-<version>.tar.xz`), and `.proto` interface definitions for device IPC and control gRPC (`interfaces/`).
- **Inspecting ROS 2 topics without altering the host environment**: Run `mantis-humble ros2 node list` or `mantis-humble ros2 topic list` directly from a terminal.
- Detailed schemas, call sequences, and code samples are documented in [Mantis-Arm-Developer-Guide.md](Mantis-Arm-Developer-Guide.md).
