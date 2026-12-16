# Lite3-XH Mantis Arm Developer Guide

| Item | Description |
| --- | --- |
| Product Model | Lite3-XH Mantis Robotic Arm |
| Supported Platforms | DEEP Robotics Lite3 (Explore / Pro / LiDAR), NVIDIA Jetson Orin NX / Xavier NX (Ubuntu 20.04 ARM64) |
| Software Version | `tnca-mantis` `v1.2.0` (matching driver board firmware `v1.2.0`) |
| Purpose | Reference for integration and application developers covering system programming APIs, custom web frontend integration, ROS 2 telemetry and camera access, and low-level open-source stack takeover |

This guide documents **application and low-level development for the Lite3-XH Mantis Robotic Arm**:

- **Chapters 1–4** operate while **keeping the factory system services running**, covering most application integrations: HTTP/WebSocket control, custom web frontends with live video and click-to-grasp, and ROS 2 state/camera subscriptions.
- **Chapter 5** targets developers who need to reuse URDF models, take over the ROS 2 control stack, control joints directly without ROS, open the serial port directly, or claim exclusive camera access. It explains the responsibilities, resource handoff, and entry points of the three open-source repositories.
- **Chapter 6 and the Appendices** cover integration safety rules, scenario-based troubleshooting, the optional product gRPC API, developer configuration switches, and protocol versions.

If hardware assembly, network setup, or `.deb` installation is not yet complete, refer first to the matching assembly guide ([Lite3 Explore](Mantis-Arm-Assembly-Guide-Lite3-Explore.md) / [Lite3 Pro](Mantis-Arm-Assembly-Guide-Lite3-Pro.md) / [Lite3 LiDAR](Mantis-Arm-Assembly-Guide-Lite3-LiDAR.md)) and [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md).

> **Development Safety Notice**: **Never drive the robotic arm while the quadruped robot is moving.** Before the quadruped performs any motion—including standing up, lying down, turning, walking, or adjusting body posture—retract the arm to a safe position and confirm it has come to a complete stop. Operate the arm only while the quadruped is stationary and stable. Clear personnel, obstacles, and fragile objects from the workspace before testing custom control code. Start new commands at low speed (`speed_scale` of `0.2`–`0.3` for pose or jog commands, or longer `time_from_start_ns` intervals for trajectories), and keep the relevant software stop path or physical 12V power cutoff immediately accessible.

---

## 1. Choosing an Integration Path and Key Conventions

### 1.1 Integration Paths and Coexistence Boundaries

Lite3-XH Mantis supports the following integration levels depending on project needs:

| Development Goal | Recommended Approach | Factory Services Status | Key Entry Point | Reference |
| --- | --- | --- | --- | --- |
| Read state and send pose, trajectory, or gripper commands from Python or any language | **HTTP / WebSocket API** | **Keep running** (coexists) | `http://<host-ip>:8080/api/v1` | [Chapter 2](#2-step-1-controlling-the-arm-via-http-and-websocket) |
| Embed live color/depth video and click-to-grasp in a custom web UI | **WebRTC + Pixel Localization API** | **Keep running** (coexists) | `/api/v1/video/*` + `/api/v1/vision/locate-pixel` | [Chapter 3](#3-advanced-live-video-and-click-to-grasp-in-a-custom-frontend) |
| Subscribe to joints, TF, camera RGB/depth/point cloud, or call read-only planning/localization in ROS 2 | **ROS 2 Topics & Services** | **Keep running** (coexists) | `ROS_DOMAIN_ID=42`, namespace `/mantis` | [Chapter 4](#4-advanced-subscribing-to-state-tf-and-camera-data-in-ros-2) |
| Preview models offline, export URDF for simulation, or mount the arm onto a custom robot URDF | **Open-Source `mantis_description` (URDF / Xacro)** | **Offline ready** (no services stopped) | `mantis-ros2/src/mantis_description` | [Section 5.3](#offline-urdf-and-xacro-reuse-mantis_description) |
| Send trajectory or Servo commands directly to ROS 2 controllers, or execute custom MoveIt 2 motion directly | **Take Over Open-Source `mantis-ros2`** | **Release product control first** (see Section 5.2) | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) | [Section 5.3](#taking-over-the-onboard-ros-2-control-stack) |
| Control joints in C++ without ROS or run offline analytic kinematics | **Open-Source `mantis-sdk`** | Read-only coexists; **release hardware write session for writes** (see Section 5.2) | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | [Section 5.4](#54-c-sdk-serial-daemon-and-analytic-kinematics-mantis-sdk) |
| Communicate directly over `/dev/ttyUSB*` or customize/flash ESP32 firmware | **Open-Source `mantis-firmware`** | **Release serial port first** (see Section 5.2) | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) | [Section 5.5](#55-esp32-driver-board-firmware-and-serial-protocol-mantis-firmware) |
| Claim exclusive access to the raw wrist camera via Orbbec / RealSense SDK | **Direct Camera SDK** | **Release camera first** (see Section 5.2) | Vendor SDK after releasing the USB camera | [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host) |
| Non-browser C++ / Python / Go RPC integration | **Product Control gRPC (Optional)** | **Keep running** (coexists) | `mantis.control.v1.ControlGateway` | [Appendix A](#appendix-a-product-control-grpc-interface-optional) |

### 1.2 Core Conventions and Parameters

1. **Default Addresses and Environment**:
   - The system web, HTTP, and WebSocket server listens on `0.0.0.0:8080` by default. On Lite3 Pro and LiDAR hosts, the default address is `192.168.1.103:8080`, and all API paths share the `/api/v1` prefix.
   - ROS 2 defaults to `ROS_DOMAIN_ID=42`, instance namespace `/mantis`, and `rmw_cyclonedds_cpp`. On the arm control host, running `mantis-humble <ros2 command>` accesses the bundled ROS 2 Humble runtime without altering existing host ROS settings.
2. **Mechanical Configuration, Kinematic Chain, and Coordinate Frames**:
   - Lite3-XH Mantis uses a **3-DOF arm + 1-DOF parallel gripper** layout. Four logical joints map to five physical bus servos, with shoulder joint `J2` driven by a paired dual-servo assembly. Link 3 is a carbon-fiber tube whose effective length is `link3 - link3_insertion_mm` (mm), with a factory standard nominal length of `200 mm`.
   - Kinematic chain and key frames (using the default `mantis_` instance prefix):

     ```text
     mantis_base_link (base frame: +X forward, +Y left, +Z up)
       └─ mantis_joint_1 (base yaw) ─▶ mantis_link_1
            └─ mantis_joint_2 (shoulder pitch, dual servo) ─▶ mantis_link_2
                 └─ mantis_joint_3 (elbow pitch) ─▶ mantis_link_3
                      └─ mantis_tool_0 (flange reference, analytic FK/IK target frame)
                           └─ mantis_gripper_a_base_link
                                ├─ mantis_gripper_joint (parallel gripper opening)
                                ├─ mantis_tcp (product grasp center, ~125.4 mm forward from flange base)
                                └─ mantis_camera_bracket_mount_link
                                     └─ mantis_camera_link ─▶ mantis_camera_{color,depth}_optical_frame
                                                              (optical frame: +X right, +Y down, +Z forward)
     ```

   - Default names and limits for the four logical joints (authoritative names are reported in `frames` from `GET /api/v1/system/state`):

     | Logical Joint Name | Function | Limits (rad) | Notes |
     | --- | --- | --- | --- |
     | `mantis_joint_1` | Base yaw | `[-π, π]` | Rotates around base `+Z` |
     | `mantis_joint_2` | Shoulder pitch | `[-π/2, π/2]` | Synchronized dual servos (IDs `12`/`13`) |
     | `mantis_joint_3` | Elbow pitch | `[-π/4, π]` | Drives the carbon-tube Link 3 |
     | `mantis_gripper_joint` | Gripper opening | `[0, 2.15]` (Gripper-A)<br>`[0, 1.5]` (`legacy_gripper`) | Closed at `0`; larger values open |

   - All positions are in **meters (m)**, angles and joint displacements in **radians (rad)**, and `speed_scale` in `(0, 1]`.
   - The arm has **3 degrees of freedom**. When calling `POST /tasks/pose`, `orientation` is optional: omitting it constrains only end-effector position, making it convenient for direct 3-DOF Cartesian positioning; when `orientation` is supplied, it must be a unit quaternion with a positive `orientation_tolerance_rad`, and should be obtained from a known reachable configuration (such as `/mantis/compute_fk` or the `mantis_tcp` TF). To command the three arm joints directly, use `POST /tasks/trajectory` or the preset pose endpoint (`POST /tasks/named-pose`). For full URDF/Xacro structure and simulation export, see [Section 5.3](#offline-urdf-and-xacro-reuse-mantis_description).
3. **Exclusive Control and State Machine**:
   - State reads support concurrent clients, whereas motion control enforces a **single active control activity**.
   - System state is reported jointly by `readiness` (`STARTING` / `READY` / `NOT_READY`) and `activity` (`IDLE` / `MANUAL` / `AUTO` / `MAINTENANCE`). While another client is jogging, running an automatic task, or holding a maintenance session, new motion requests return `BUSY`.
   - `IDLE` means no product-layer control activity is running; it does **not** mean the serial port or low-level hardware write session is free.
4. **Bundled Onboard Materials**:
   - On a host with `tnca-mantis` installed, `/opt/tnca-mantis/share/release/` provides the component manifest (`components.txt`), the three-repository public source archive (`mantis-public-source-<version>.tar.xz`), and `.proto` interface definitions (`interfaces/`).

---

## 2. Step 1: Controlling the Arm via HTTP and WebSocket

This chapter covers the most common integration workflow: **keeping factory services running** and reading state or dispatching motion tasks over HTTP and WebSocket without installing ROS.

### 2.1 Connection Lifecycle and Minimal Verification

Read-only routes (`GET /system/state`, `GET /capabilities`, `GET /control/status`, `GET /tasks/{id}`) can be called directly. **All control `POST` endpoints (task submission/cancellation, pixel localization, stop, maintenance sessions) and video session operations require the following connection sequence:**

1. Open a WebSocket connection to `ws://<host-ip>:8080/api/v1/ws`. **Non-browser clients must include an explicit `Origin: http://<host-ip>:8080` header during handshake** (see [Section 3.1](#31-same-origin-check-and-reverse-proxy-requirements)).
2. Read the initial `connection.ready` message from the server and store its `connection_id`.
3. Send **`X-Mantis-Connection: <connection_id>`** in the HTTP headers of subsequent control and video requests, and keep the WebSocket alive. The server sends protocol-level Ping frames roughly every `10 s` and closes the socket after `30 s` without a Pong, automatically cleaning up video sessions and jog streams owned by that connection.

> Browser-based custom frontends calling these control APIs must first configure a same-origin reverse proxy as described in [Section 3.1](#31-same-origin-check-and-reverse-proxy-requirements) to prevent CORS preflight rejection.

#### Step 1: Read-Only Connectivity Check

```bash
curl -s http://192.168.1.103:8080/api/v1/system/state | python3 -m json.tool
```

Confirm that `readiness` is `"READY"`, `activity` is `"IDLE"`, and `actual_joints.valid` is `true` before sending motion commands.

#### Step 2: Minimal Python Control Example (Gripper and Joint Trajectory)

The example below works on Python 3.8+ (including the default Python 3.8 on Ubuntu 20.04) with `websockets` and `requests` (`pip install websockets requests`). It continuously drains WebSocket pushes in the background to keep heartbeats responsive and runs synchronous HTTP calls off the event loop via `run_in_executor`. Confirm the workspace is clear before running:

```python
import asyncio
import json
import math
import time
import uuid
import requests
import websockets

HOST = "192.168.1.103:8080"
BASE_URL = f"http://{HOST}/api/v1"
WS_URL = f"ws://{HOST}/api/v1/ws"
ORIGIN = f"http://{HOST}"


def http_get(path: str) -> dict:
    resp = requests.get(f"{BASE_URL}{path}", timeout=5)
    resp.raise_for_status()
    return resp.json()


def http_post(path: str, headers: dict, payload: dict) -> dict:
    resp = requests.post(f"{BASE_URL}{path}", headers=headers, json=payload, timeout=5)
    resp.raise_for_status()
    return resp.json()


async def run_sync(fn, *args):
    return await asyncio.get_running_loop().run_in_executor(None, fn, *args)


async def wait_task(task_id: str, timeout_s: float = 35.0) -> dict:
    terminal = {"SUCCEEDED", "FAILED", "CANCELED", "TIMED_OUT", "RESULT_UNKNOWN"}
    deadline = time.monotonic() + timeout_s
    while time.monotonic() < deadline:
        task = await run_sync(http_get, f"/tasks/{task_id}")
        if task["status"] in terminal:
            return task
        await asyncio.sleep(0.2)
    raise TimeoutError(f"Timed out waiting for task {task_id}")


async def drain_ws(ws):
    # Drain server pushes and heartbeats so the socket buffer does not stall or time out
    try:
        async for _ in ws:
            pass
    except asyncio.CancelledError:
        pass


async def main():
    async with websockets.connect(WS_URL, origin=ORIGIN) as ws:
        # 1. Read connection.ready, store connection_id, and drain WS messages in the background
        ready = json.loads(await ws.recv())
        assert ready["type"] == "connection.ready", ready
        headers = {"X-Mantis-Connection": ready["connection_id"]}
        reader = asyncio.create_task(drain_ws(ws))
        try:
            # 2. Verify readiness, joint feedback freshness, and gripper capability
            state = await run_sync(http_get, "/system/state")
            if (
                state["readiness"] != "READY"
                or state["activity"] != "IDLE"
                or not state["actual_joints"]["valid"]
                or not state["capabilities"]["execute_gripper"]["available"]
            ):
                raise RuntimeError(f"Arm or gripper not ready: {state['readiness']} / {state['activity']}")

            # 3. Example A: Open gripper to 1.5 rad (accepted with HTTP 202)
            accepted = await run_sync(
                http_post,
                "/tasks/gripper",
                headers,
                {
                    "request_id": str(uuid.uuid4()),
                    "position_rad": 1.5,
                    "timeout_ms": 10000,
                },
            )
            grip_task = await wait_task(accepted["task_id"])
            print("Gripper result:", grip_task["status"])
            if grip_task["status"] != "SUCCEEDED":
                raise RuntimeError(f"Gripper task did not succeed, aborting next motion: {grip_task}")

            # 4. Example B: Re-verify IDLE and trajectory capability, then rotate base J1 slowly by a small angle
            state = await run_sync(http_get, "/system/state")
            if (
                state["readiness"] != "READY"
                or state["activity"] != "IDLE"
                or not state["actual_joints"]["valid"]
                or not state["capabilities"]["execute_trajectory"]["available"]
            ):
                raise RuntimeError(f"Trajectory capability not ready: {state['readiness']} / {state['activity']}")

            arm_joints = state["frames"]["joints"][:3]
            measured = {j["name"]: j["position"] for j in state["actual_joints"]["joints"]}
            q0 = [measured[name] for name in arm_joints]
            delta = 0.08 if q0[0] + 0.08 < math.pi - 0.1 else -0.08
            q1 = [q0[0] + delta, q0[1], q0[2]]

            accepted = await run_sync(
                http_post,
                "/tasks/trajectory",
                headers,
                {
                    "request_id": str(uuid.uuid4()),
                    "trajectory": {
                        "header": {"frame_id": state["frames"]["base"], "stamp": None},
                        "joint_names": arm_joints,
                        "points": [
                            {"positions": q0, "time_from_start_ns": "500000000"},
                            {"positions": q1, "time_from_start_ns": "2500000000"},
                        ],
                    },
                    "timeout_ms": 15000,
                    "path_tolerance": [],
                    "goal_tolerance": [],
                    "goal_time_tolerance_ms": 5000,
                },
            )
            traj_task = await wait_task(accepted["task_id"])
            print("Trajectory result:", traj_task["status"])
        finally:
            reader.cancel()


if __name__ == "__main__":
    asyncio.run(main())
```

> To plan an end-effector `tcp` Cartesian pose (`POST /tasks/pose`), omit `orientation` for position-only planning, or supply a reachable unit quaternion to constrain orientation as well; see [Section 2.3](#post-taskspose-end-effector-pose-task) for schema and reachability details.

### 2.2 Control HTTP Endpoints Overview

All routes share the base URL `http://<host-ip>:8080/api/v1`. Except where marked "Not required", requests must include the `X-Mantis-Connection` header and a JSON object body:

| Method & Path | Connection Header | Success Status | Description |
| --- | --- | --- | --- |
| `GET /control/status` | Not required | `200` | Query web-to-control backend connectivity, `boot_id`, and error status |
| `GET /system/state` | Not required | `200` | Fetch the full state snapshot: readiness, activity, measured joints, capabilities, faults, frames, vision, and hardware status |
| `GET /capabilities` | Not required | `200` | Returns `{boot_id, version, capabilities}` with 8 product control/localization capabilities (`jog`, `jog_gripper`, `execute_pose`, `execute_named_pose`, `execute_trajectory`, `execute_gripper`, `locate_pixel`, `execute_grasp`) plus 2 placeholder video entries; check `/video/status` for video availability |
| `POST /tasks/pose` | Required | `202` | Plan and execute an end-effector `tcp` position or pose task (`orientation` optional) |
| `POST /tasks/named-pose` | Required | `202` | Execute a configured named safe pose task (e.g., `ready`, `stow`) |
| `POST /tasks/trajectory` | Required | `202` | Execute a timed 3-joint arm trajectory task |
| `POST /tasks/gripper` | Required | `202` | Execute an absolute gripper position task (rad) |
| `POST /tasks/grasp` | Required | `202` | Execute a click-to-grasp task targeting a specific video frame pixel (see [Section 3.3](#33-click-to-locate-3d-localization-and-grasp-confirmation-flow)) |
| `GET /tasks/{id}` | Not required | `200` | Query a task's current step, progress, terminal status, and error details by `task_id` |
| `POST /tasks/{id}/cancel` | Required | `200` | Cancel the specified task and await stop confirmation; body requires `{"request_id": "..."}` |
| `POST /vision/locate-pixel` | Required | `200` | Perform same-frame 3D pixel localization and grasp reachability preview (see [Section 3.3](#33-click-to-locate-3d-localization-and-grasp-confirmation-flow)) |
| `POST /stop` | Required | `200` | Software-stop the active operation; HTTP supports `scope` values `"AUTO"`, `"MAINTENANCE"`, and `"GLOBAL"` |
| `POST /device/reboot` | Required | `200` | Trigger a controlled soft reboot of the arm controller while idle/stationary or fault-latched (firmware `T600`) |
| `POST /maintenance/begin` | Required | `200` | Acquire a product maintenance session while `IDLE` and stationary; returns `session_id` |
| `POST /maintenance/end` | Required | `200` | Release the active product maintenance session using its `session_id` |

### 2.3 Common Data Schemas and Rules

#### Asynchronous Tasks, Request Deduplication, and 64-Bit Integers

- **Two ID Types**: Clients generate `request_id` (1–128 bytes) for deduplicating identical retries after network interruptions. The gateway keeps recent deduplication records in memory and clears them on service restart. Upon acceptance, the server returns `HTTP 202` with a `task_id` used for polling and cancellation.
- **Terminal Task States**: `SUCCEEDED`, `FAILED`, `CANCELED`, `TIMED_OUT`, and `RESULT_UNKNOWN`. Accepted automatic tasks run independently; closing the WebSocket does **not** cancel an in-progress automatic task.
- **Timeout Limit**: The maximum allowed `timeout_ms` on task requests is `600000` (10 minutes).
- **64-Bit Integers and Timestamps**: In Web HTTP and WebSocket JSON, the server serializes all `uint64` fields (such as `version`, `seq`, `frame_sequence`, `time_from_start_ns`, and `age_ms`) as **decimal strings**. Clients should likewise send decimal strings; numeric JSON inputs must not exceed the JavaScript safe-integer limit (`9007199254740991`). Native gRPC uses the integer types defined in the `.proto` files directly. Timestamp fields (`header.stamp`, `jog.client_time`) accept **RFC 3339 strings** (e.g., `"2026-01-01T01:02:03.123456789Z"`) or `null`.

#### Core Response JSON Structures

**1. Typical `GET /api/v1/system/state` Response (key fields excerpt):**

```json
{
  "boot_id": "ctrl-boot-001",
  "version": "128",
  "updated_at": "2026-01-01T01:02:03.123456789Z",
  "instance_id": "mantis",
  "readiness": "READY",
  "activity": "IDLE",
  "stopping": false,
  "control_transition": false,
  "grasp_strategy_id": "point_grasp_v1",
  "preset_poses": ["ready", "stow"],
  "active_stream_id": "",
  "maintenance_session_id": "",
  "frames": {
    "base": "mantis_base_link",
    "tool": "mantis_tcp",
    "joints": ["mantis_joint_1", "mantis_joint_2", "mantis_joint_3", "mantis_gripper_joint"]
  },
  "jog_limits": {
    "linear_speed_m_s": 0.05,
    "joint_speed_rad_s": 0.35,
    "angular_speed_rad_s": 0.0
  },
  "actual_joints": {
    "valid": true,
    "age_ms": "12",
    "max_age_ms": 1000,
    "updated_at": "2026-01-01T01:02:03.111000000Z",
    "joints": [
      { "name": "mantis_joint_1", "position_valid": true, "position": 0.0, "velocity_valid": true, "velocity": 0.0 },
      { "name": "mantis_joint_2", "position_valid": true, "position": 0.0, "velocity_valid": true, "velocity": 0.0 },
      { "name": "mantis_joint_3", "position_valid": true, "position": 2.356, "velocity_valid": true, "velocity": 0.0 },
      { "name": "mantis_gripper_joint", "position_valid": true, "position": 0.0, "velocity_valid": true, "velocity": 0.0 }
    ]
  },
  "capabilities": {
    "execute_pose": { "supported": true, "available": true, "reason": "", "updated_at": "2026-01-01T01:02:03Z" },
    "execute_grasp": { "supported": true, "available": true, "reason": "", "updated_at": "2026-01-01T01:02:03Z" }
  },
  "hardware": {
    "connected": true,
    "model": "",
    "serial": "",
    "firmware": "",
    "protocol": "",
    "configuration_hash": "",
    "controller": "arm_trajectory_controller",
    "sample_number": "1024",
    "device_phase": 6,
    "device_mode": 1,
    "hold_confirmed": false,
    "firmware_startup": 2,
    "firmware_phase": "ready",
    "firmware_fault": "none",
    "firmware_fault_servo": 0,
    "power_ok": true,
    "voltage_v": 12.2,
    "reboot_supported": true
  },
  "vision": {
    "available": true,
    "boot_id": "vision-boot-001",
    "camera_model": "orbbec_astra_stereo_s_u3",
    "camera_serial": "AY23C1100H5",
    "calibration_hash": "a1b2c3d4",
    "handeye_valid": true
  },
  "faults": [],
  "active_task": null
}
```

> - Always verify `actual_joints.valid` as well as per-joint `position_valid` and `velocity_valid` before consuming joint readings; values reported while `valid` is `false` are not valid measured feedback.
> - `hardware.device_phase` and `hardware.device_mode` are **integer enums** defined in `hardware.proto`. Common `device_phase` values are `5 = READY`, `6 = CONTROLLED`, `7 = HOLD`, and `8 = FAULT`; common `device_mode` values are `1 = TRAJECTORY`, `2 = SERVO`, and `3 = MAINTENANCE`.
> - Use the top-level `readiness` field (`"READY"`, `"STARTING"`, or `"NOT_READY"`) to determine whether control operations are ready. Identity strings such as `hardware.model`, `firmware`, and `protocol` may be empty (`""`) during live runs; query the exact firmware version via `/opt/tnca-mantis/bin/mantisctl info`.
> - Each entry in `faults[]` includes `source`, `code`, `message`, `severity`, `latched`, `observed_at`, and `details`.

**2. Typical `GET /api/v1/capabilities` Response (excerpt):**

```json
{
  "boot_id": "ctrl-boot-001",
  "version": "128",
  "capabilities": {
    "execute_pose": { "supported": true, "available": true, "reason": "", "updated_at": "2026-01-01T01:02:03Z" },
    "execute_grasp": { "supported": true, "available": true, "reason": "", "updated_at": "2026-01-01T01:02:03Z" },
    "color_video": { "supported": false, "available": false, "reason": "Media status is provided by the video service", "updated_at": "2026-01-01T01:02:03Z" },
    "depth_video": { "supported": false, "available": false, "reason": "Media status is provided by the video service", "updated_at": "2026-01-01T01:02:03Z" }
  }
}
```

> Note: `color_video` and `depth_video` inside `/capabilities` and `/system/state.capabilities` are always `false` because media status is served by the video service. Check `GET /api/v1/video/status` (`.sources[]`) in [Section 3.2](#32-webrtc-dual-track-video-integration-color-and-depth) to verify video track availability.

**3. Task Submission (`202`), `GET /api/v1/tasks/{id}`, and `POST /api/v1/tasks/{id}/cancel` Response:**

```json
{
  "task_id": "task-8f3c2a",
  "version": "1",
  "kind": "POSE",
  "status": "ACCEPTED",
  "step": "VALIDATE_TARGET",
  "progress_valid": false,
  "progress": null,
  "updated_at": "2026-01-01T01:02:04.000000000Z",
  "error": null,
  "grasp_result": "GRASP_RESULT_UNSPECIFIED",
  "ros_goal_id": "",
  "request_id": "pose-001",
  "location": null
}
```

> A newly accepted task initially returns `status: "ACCEPTED"` and `step: "VALIDATE_TARGET"`, with `kind` set to `"POSE"`, `"TRAJECTORY"`, `"GRASP"`, `"GRIPPER"`, or `"NAMED_POSE"`. Subsequent `GET /api/v1/tasks/{id}` queries or idempotent replays report `RUNNING` and then a terminal status. When a response also carries an updated system snapshot, `"state": { ... }` is attached at the top level. `POST /api/v1/tasks/{id}/cancel` requires `{"request_id": "..."}` and returns the updated task object.

**4. Error Response Bodies (Control vs. Video Endpoints):**

```json
// Control error sample (source varies by origin, e.g. "gateway" or "mantis-web/control";
// request_id, details, and top-level task/state are optional)
{
  "error": {
    "code": "BUSY",
    "message": "another control activity is in progress",
    "source": "gateway",
    "request_id": "pose-001",
    "details": {}
  }
}

// Video error sample (contains code, message, and source only)
{
  "error": {
    "code": "CONNECTION_REQUIRED",
    "message": "establish a browser WebSocket connection first",
    "source": "mantis-web/video"
  }
}
```

> Branch error handling on `error.code` and treat `request_id`, `details`, and attached `task`/`state` objects as optional. Sending a plain HTTP `GET` without WebSocket Upgrade headers to `/api/v1/ws` returns a `400` plain-text body rather than JSON; always check HTTP status and `Content-Type` before parsing JSON.

#### `POST /tasks/pose` (End-Effector Pose Task)

```json
{
  "request_id": "pose-001",
  "target": {
    "header": { "frame_id": "mantis_base_link", "stamp": null },
    "position": { "x": 0.391, "y": -0.0007, "z": 0.2784 },
    "orientation": { "x": 0.5, "y": 0.5, "z": 0.5, "w": 0.5 }
  },
  "speed_scale": 0.3,
  "position_tolerance_m": 0.01,
  "orientation_tolerance_rad": 0.1,
  "timeout_ms": 30000
}
```

- `target` accepts both flat (`target.position` / `target.orientation`) and nested (`target.pose.position` / `target.pose.orientation`) layouts.
- **`orientation` is optional**: Omitting `orientation` or setting it to `null` performs **position-only planning**, in which case `orientation_tolerance_rad` may also be omitted (default `0`), suited for direct 3-DOF positioning by `(x, y, z)`. When `orientation` is provided, it must be a unit quaternion satisfying $|x^2 + y^2 + z^2 + w^2 - 1| \le 10^{-3}$ with `orientation_tolerance_rad > 0`.
- **3-DOF Orientation Reachability**: When `orientation` is explicitly supplied, both `position_tolerance_m` and `orientation_tolerance_rad` are enforced simultaneously on `mantis_tcp`. The sample coordinates and quaternion above correspond to forward kinematics at joint angles `[0, 0, π/2]` on the standard `200 mm` Link 3 configuration (`0.0` insertion, `gripper_a`). When constraining orientation, obtain paired positions and quaternions from `/mantis/compute_fk` or a single `mantis_base_link → mantis_tcp` TF lookup; otherwise simply omit `orientation`.

#### `POST /tasks/trajectory` (Joint Trajectory Task)

```json
{
  "request_id": "traj-001",
  "trajectory": {
    "header": { "frame_id": "mantis_base_link", "stamp": null },
    "joint_names": ["mantis_joint_1", "mantis_joint_2", "mantis_joint_3"],
    "points": [
      { "positions": [0.0, 0.0, 2.4], "time_from_start_ns": "1000000000" },
      { "positions": [0.2, 0.1, 2.2], "time_from_start_ns": "3000000000" }
    ]
  },
  "timeout_ms": 30000,
  "path_tolerance": [],
  "goal_tolerance": [],
  "goal_time_tolerance_ms": 5000
}
```

- `joint_names` must specify 3 distinct arm joints. `points` must contain between `2` and `4096` waypoints with strictly increasing `time_from_start_ns`; each waypoint may optionally provide `velocities` and `accelerations`.
- `path_tolerance` and `goal_tolerance` are optional arrays whose elements take the form `{"name": "mantis_joint_1", "position": 0.05, "velocity": 0.0, "acceleration": 0.0}`, with numeric fields defaulting to `0`.
- **Do not pass `speed_scale`**: Timing is controlled strictly by each waypoint's `time_from_start_ns`; passing `speed_scale` returns `UNSUPPORTED`.

#### `POST /tasks/gripper` (Gripper Position Task)

```json
{
  "request_id": "grip-001",
  "position_rad": 1.5,
  "timeout_ms": 10000
}
```

#### `POST /tasks/named-pose` (Preset Named Pose Task)

```json
{
  "request_id": "named-001",
  "pose_name": "stow",
  "speed_scale": 0.35,
  "timeout_ms": 30000
}
```

- `pose_name` must appear in the `preset_poses` list returned by `GET /api/v1/system/state`; defaults include `"ready"` and `"stow"`, whose joint angles are configured by `ready_pose` and `stow_pose` in `/etc/tnca-mantis/hardware.yaml`.
- Both `speed_scale` and `timeout_ms` are optional: `speed_scale` defaults to `0` (in which case the gateway executes at `0.35`), and `timeout_ms` defaults to `30000`.

#### `POST /device/reboot` (Controlled Soft Reboot)

```json
// Request body (reason is optional)
{
  "request_id": "reboot-001",
  "reason": "recover_after_power_restore"
}

// Response body (HTTP 200)
{
  "accepted": true,
  "firmware_json": "{\"restarting\":true,\"T\":600,\"ok\":true,\"code\":\"OK\"}",
  "state": { "readiness": "NOT_READY", "activity": "IDLE" },
  "error": null
}
```

- Remotely soft-reboots the arm driver board after resolving a 12V power interruption, power-wait timeout, or bus fault without power-cycling the entire robot. Accepted only when the system is `IDLE` or hardware-faulted; returns `409 BUSY` while a task, jog, or motion is active. After acceptance, the controller automatically homes and the backend re-handshakes to restore readiness—confirm the workspace around the arm is clear before calling.

#### `POST /stop` (Software Stop)

```json
// Request body (use "AUTO" for automatic tasks; use "MAINTENANCE" with maintenance_session_id for maintenance)
{
  "request_id": "stop-001",
  "scope": "AUTO",
  "reason": "operator_stop"
}

// Response body (HTTP 200)
{
  "stopped": true,
  "state": { "activity": "IDLE", "stopping": false },
  "error": null
}
```

- `POST /api/v1/stop` stops active control operations in software. HTTP accepts `scope` values `"AUTO"`, `"MAINTENANCE"`, and `"GLOBAL"`:
  - **Automatic tasks (`AUTO`)**: Send `scope: "AUTO"` or `"GLOBAL"`, or call `POST /tasks/{id}/cancel`.
  - **Maintenance sessions (`MAINTENANCE`)**: Send `scope: "MAINTENANCE"` with the matching `maintenance_session_id`, or send `scope: "GLOBAL"`.
  - **Normal manual jogging (`READY + MANUAL`)**: Stop on the originating WebSocket by sending `{"v": 1, "type": "stop", "scope": "MANUAL", ...}` with the matching `stream_id`. Calling HTTP `/stop` (including `"GLOBAL"`) or stopping from another connection during normal `READY + MANUAL` jogging returns **`409 BUSY`**. Cross-stream `GLOBAL` stop applies to manual jogging only while recovering or when `readiness != "READY"`.
- If stop or cancel confirmation times out after about `2 s`, deceleration may still be underway; keep polling `/system/state` or retry with the same `request_id`. For urgent mechanical collision hazards, disconnect 12V power physically.

#### `POST /maintenance/begin` and `POST /maintenance/end`

```json
// POST /api/v1/maintenance/begin
{ "request_id": "maint-begin-001", "reason": "calibration_check" }

// POST /api/v1/maintenance/end
{ "request_id": "maint-end-001", "session_id": "<session_id from begin>", "reason": "done" }
```

> Note: A product maintenance session blocks other high-level product tasks from taking control, but does **not** release the low-level `hardwared` exclusive write session. To take over hardware from the C++ SDK, follow [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host).

### 2.4 WebSocket Live State Stream and Jogging (`GET /api/v1/ws`)

The web service supports up to `64` concurrent WebSocket connections with a maximum text frame size of `16 KiB`. Every application JSON message includes `"v": 1`.

#### Message Types Overview

| Direction | `type` | Key Fields & Description |
| --- | --- | --- |
| Server → Client | `connection.ready` | Initial message providing `connection_id`, `web_boot_id`, and `heartbeat_ms` (`10000`) |
| Server → Client | `video.status` | Media gateway connectivity, per-track availability, frame age, and video sessions owned by this connection |
| Server → Client | `control.status` | Control backend connectivity, `boot_id`, and `error` |
| Server → Client | `system_state` | Envelope `{"v": 1, "type": "system_state", "state": {...}}` with the full state snapshot under **`.state`**; regular updates coalesce every ~`40 ms` while critical transitions push immediately; deduplicate on `state.boot_id` + `state.version` |
| Server → Client | `task` | Active task progress and terminal status push containing `boot_id` and `task` |
| Server → Client | `jog.ack` | Jog acknowledgment containing `stream_id`, `accepted_seq`, `accepted`, and `error` |
| Server → Client | `stop.result` | Manual jog stop result containing `stream_id`, `stopped`, `state`, and `error` |
| Server → Client | `error` | Structured error event |
| Client → Server | `subscribe` | Send `{"v": 1, "type": "subscribe", "full": true, "last_version": null}` to reset synchronization and request a full state snapshot |
| Client → Server | `jog` | Send continuous jog frames using either Cartesian linear `twist` or `joint_delta` (mutually exclusive) |
| Client → Server | `stop` | End an active manual jog stream on the current connection (`scope: "MANUAL"`) |

#### Jog Control Rules and Message Examples

- Refresh jog frames continuously while motion is held. The built-in frontend sends a frame every **`50 ms`** with `valid_for_ms: 500`; if updates stop, the arm decelerates and halts automatically once the validity window expires.
- `seq` must strictly increase within a given `stream_id`; send decimal strings such as `"1"` and `"2"`.
- Arm jogging and gripper jogging must use separate `stream_id` values and cannot be mixed in a single `joint_delta` message. Send a `MANUAL` stop to finish the active stream before switching targets.
- Default speed ceilings come from `system_state.jog_limits`: linear speed `0.05 m/s`, joint speed `0.35 rad/s`, and angular speed `0 rad/s` (3-DOF Cartesian jogging supports translation only).

Two independent jog session examples (Cartesian translation and joint displacement):

```json
// Option A: Cartesian translation jog (stream jog-twist-01; increment seq every 50 ms while held)
{
  "v": 1,
  "type": "jog",
  "request_id": "jog-twist-01-1",
  "stream_id": "jog-twist-01",
  "seq": "1",
  "valid_for_ms": 500,
  "frame_id": "mantis_base_link",
  "speed_scale": 0.5,
  "twist": {
    "linear": { "x": 0.05, "y": 0.0, "z": 0.0 },
    "angular": { "x": 0.0, "y": 0.0, "z": 0.0 }
  }
}

// End Option A: Send MANUAL stop to the same stream jog-twist-01
{
  "v": 1,
  "type": "stop",
  "request_id": "stop-twist-01",
  "scope": "MANUAL",
  "stream_id": "jog-twist-01",
  "reason": "RELEASED"
}

// Option B: Joint displacement jog (independent stream jog-joint-01; joint_delta specifies displacement in rad and duration in ms)
{
  "v": 1,
  "type": "jog",
  "request_id": "jog-joint-01-1",
  "stream_id": "jog-joint-01",
  "seq": "1",
  "valid_for_ms": 500,
  "frame_id": "mantis_base_link",
  "speed_scale": 0.5,
  "joint_delta": {
    "joint_names": ["mantis_joint_1"],
    "displacements": [0.0175],
    "duration_ms": 50
  }
}

// End Option B: Send MANUAL stop to the same stream jog-joint-01
{
  "v": 1,
  "type": "stop",
  "request_id": "stop-joint-01",
  "scope": "MANUAL",
  "stream_id": "jog-joint-01",
  "reason": "RELEASED"
}
```

> `jog` messages may optionally include `"client_time"` as an RFC 3339 timestamp string. Typical server push envelopes:

```json
// Initial connection handshake message: connection.ready
{ "v": 1, "type": "connection.ready", "connection_id": "conn-uuid", "web_boot_id": "web-boot-001", "heartbeat_ms": 10000 }

// Full state snapshot push: system_state (both snapshot and boot_id live inside .state)
{ "v": 1, "type": "system_state", "state": { "boot_id": "ctrl-boot-001", "readiness": "READY", "activity": "IDLE", "version": "128" } }

// Jog acknowledgment: jog.ack
{ "v": 1, "type": "jog.ack", "request_id": "jog-twist-01-1", "stream_id": "jog-twist-01", "seq": "1", "accepted_seq": "1", "accepted": true, "error": null }

// Manual jog stop confirmation: stop.result
{ "v": 1, "type": "stop.result", "request_id": "stop-twist-01", "stream_id": "jog-twist-01", "stopped": true, "error": null, "state": { "activity": "IDLE" } }
```

### 2.5 Common Error Codes and HTTP Status Codes

JSON error responses always contain `error.code`, `error.message`, and `error.source`, while `request_id` and `details` are optional. Video endpoints report `source: "mantis-web/video"`, whereas control errors report `"gateway"`, `"mantis-web/control"`, or another upstream source depending on where the error originated. Branch handling on `error.code`. Unlisted internal errors default to `502 Bad Gateway`, and a plain HTTP `GET` without WebSocket Upgrade headers to `/api/v1/ws` returns `400` plain text:

| `error.code` | HTTP Status | Scope & Typical Cause / Action |
| --- | --- | --- |
| `INVALID_ARGUMENT` | `400` | Control / Video: Missing required field, non-unit quaternion, invalid type/range, or integer overflow |
| `CONNECTION_REQUIRED` / `ORIGIN_REJECTED` | `403` | Control / Video / WS: Missing or expired `X-Mantis-Connection`, or WebSocket `Origin` failed same-origin validation |
| `NOT_FOUND` / `TASK_NOT_FOUND` | `404` | Video / Control: Unknown route, video session ID, or `task_id` (or resource does not belong to this connection) |
| `BUSY` / `REQUEST_CONFLICT` | `409` | Control / Video: Another client owns a task, jog, or maintenance session, connection limit reached, or video `request_id` parameter mismatch |
| `STALE_COMMAND` / `STALE_FRAME` / `CALIBRATION_MISMATCH` / `TASK_CONTEXT_LOST` | `409` | Control: Jog stream already ended, localization frame expired, calibration hash changed, or task context lost; re-sample or re-query state |
| `SESSION_EXPIRED` | `410` | Video: Video session invalidated by backend restart; create a new session with a new `request_id` |
| `OUTSIDE_WORKSPACE` / `INVALID_DEPTH` | `422` | Control: Target outside workspace, or invalid depth at clicked pixel (glare, too close, or occlusion) |
| `RESOURCE_EXHAUSTED` | `429` | Control: Control backend resource or quota limit reached; retry shortly |
| `UNSUPPORTED` | `501` | Control / Video: Unsupported parameter for the endpoint (such as `speed_scale` on trajectory tasks) |
| `NOT_READY` / `CONNECTION_LOST` / `HARDWARE_FAULT` / `TRANSFORM_UNAVAILABLE` | `503` | Control / Video: Backend channel disconnected, arm not ready, hardware fault, or missing TF transform; inspect `/control/status` and `/system/state` |
| `TIMEOUT` | `504` | Control / Video: Timed out waiting for a reply or stop confirmation; poll state or retry with the same `request_id` |

---

## 3. Advanced: Live Video and Click-to-Grasp in a Custom Frontend

This chapter covers integrating live camera video and click-to-grasp into a custom web UI. This integration **fully coexists** with the built-in web UI without stopping any factory services.

### 3.1 Same-Origin Check and Reverse Proxy Requirements

When a custom frontend runs on its own port—such as `http://localhost:5173` during development or `http://192.168.1.103:8088` in production—browser scripts **cannot call `http://192.168.1.103:8080/api/v1/...` or `ws://192.168.1.103:8080/api/v1/ws` directly**:

- **HTTP requests are blocked by the browser**: A different port (`8088` vs. `8080`) triggers cross-origin checks. Because the backend does not send permissive CORS headers, the browser blocks requests carrying `X-Mantis-Connection`.
- **WebSocket handshakes are rejected by the backend**: `/api/v1/ws` checks that the `Origin` header matches the `Host` address, returning `403 ORIGIN_REJECTED` on mismatch.

#### Recommended Setup: Serve Frontend and `/api/v1` on the Same Origin

Use **relative paths** in frontend code (such as `fetch('/api/v1/system/state')` and `/api/v1/ws` on the current host), and configure a dev server or Nginx reverse proxy to forward `/api/v1` to port `8080` on the arm host:

```text
Browser (accesses a single origin, e.g. http://192.168.1.103:8088)
  ├─ GET /                 ─▶ Custom frontend assets (HTML / JS / CSS)
  ├─ GET/POST /api/v1/...  ─▶ Proxied to http://192.168.1.103:8080/api/v1/...
  └─ WS /api/v1/ws         ─▶ Proxied to ws://192.168.1.103:8080/api/v1/ws
```

**Scenario A: Local Development (Vite `vite.config.js` Example)**

Keep `changeOrigin: false` (the default) so the browser's original `Host` with port (e.g., `localhost:5173`) and `Origin` (e.g., `http://localhost:5173`) reach the backend unchanged and pass the default same-origin check:

```javascript
export default {
  server: {
    proxy: {
      '/api/v1': {
        target: 'http://192.168.1.103:8080',
        ws: true,
        changeOrigin: false,
      },
    },
  },
}
```

> If a dev setup must enable `changeOrigin: true`, the forwarded `Host` becomes `192.168.1.103:8080`. In that case, set `web_public_origin` in `/etc/tnca-mantis/services.yaml` on the control host to the browser's exact origin (such as `"http://localhost:5173"`) and restart `mantis-web.service`.

**Scenario B: Production Deployment (Nginx Example)**

Preserve the external host and port via `proxy_set_header Host $http_host;` while allowing the browser's original `Origin` header to pass through:

```nginx
server {
    listen 8088;
    root /var/www/custom-mantis-ui;

    location /api/v1/ws {
        proxy_pass http://192.168.1.103:8080/api/v1/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;
    }

    location /api/v1/ {
        proxy_pass http://192.168.1.103:8080/api/v1/;
        proxy_set_header Host $http_host;
    }
}
```

#### Advanced Configuration

- **Expose only the custom frontend (block LAN access to the factory UI)**: Change `web_listen` in `/etc/tnca-mantis/services.yaml` to `"127.0.0.1:8080"` and run `sudo systemctl restart mantis-web.service` so port `8080` binds to loopback only. Then run the Nginx proxy above on the same host, pointing `proxy_pass` to `http://127.0.0.1:8080/api/v1/...`, keeping `proxy_set_header Host $http_host;`, and exposing only `/api/v1/` and `/api/v1/ws`.
- **About `web_public_origin`**: Setting `web_public_origin` in `/etc/tnca-mantis/services.yaml` locks WebSocket origin validation to a single exact origin including scheme and non-default port (such as `"http://192.168.1.103:8088"` or `"https://arm.example.com"`). Use it when an upstream proxy cannot preserve the external `Host` header or when restricting access to one hostname. It does not add HTTP CORS headers, so custom frontends still require the same-origin proxy setup.

### 3.2 WebRTC Dual-Track Video Integration (`color` and `depth`)

The system provides two low-latency H.264 video tracks: `color` and a pseudocolor/grayscale visualization stream `depth`.

> Note: The `depth` WebRTC track is a compressed visualization stream and does not carry raw metric depth values. For 3D pixel coordinates, call `/vision/locate-pixel` as shown in [Section 3.3](#33-click-to-locate-3d-localization-and-grasp-confirmation-flow). For per-pixel metric depth images or point clouds, see [Chapter 4](#4-advanced-subscribing-to-state-tf-and-camera-data-in-ros-2).

#### Video HTTP Endpoints Overview

| Method & Path | Connection Header | Success Status | Request Body / Notes |
| --- | --- | --- | --- |
| `GET /video/status` | Not required | `200` | Returns the full `video.status` object including media status, `gateway.session_count`, and per-track `sources[]`; with a connection header, `.sessions` lists only sessions owned by that connection |
| `GET /video/sessions` | Required | `200` | Returns the same `video.status` envelope as `/video/status`, with this connection's sessions under `.sessions`; returns `403` without the header |
| `POST /video/sessions` | Required | `201` | Creates a single-track session: `{"request_id": "...", "track": "color" \| "depth"}`; returns `session_id`, `offer` (SDP), `ice_servers`, and `frame_metadata` info |
| `GET /video/sessions/{id}` | Required | `200` | Queries status for a single session owned by this connection |
| `POST /video/sessions/{id}/answer` | Required | `204` | Submits the complete-ICE SDP Answer: `{"request_id": "...", "type": "answer", "sdp": "..."}` |
| `POST /video/sessions/{id}/keyframe` | Required | `204` | Requests an immediate H.264 keyframe: `{"request_id": "..."}` |
| `DELETE /video/sessions/{id}` | Required | `204` | Closes a session explicitly (`DELETE` also requires JSON body `{"request_id": "..."}`) |

Typical `POST /api/v1/video/sessions` (`201 Created`) response:

```json
{
  "session_id": "vs-9a1b2c",
  "track": "color",
  "gateway_boot_id": "vg-boot-001",
  "offer": { "type": "offer", "sdp": "v=0\r\n..." },
  "ice_servers": [],
  "frame_metadata": {
    "transport": "datachannel",
    "label": "frame-metadata",
    "version": 1,
    "clock_rate": 90000
  }
}
```

`GET /api/v1/video/status`, `GET /api/v1/video/sessions`, and WS `video.status` share the same top-level envelope (excerpt):

```json
{
  "v": 1,
  "type": "video.status",
  "web_boot_id": "web-boot-001",
  "browser_connected": true,
  "browser_connections": 1,
  "gateway": { "connected": true, "boot_id": "vg-boot-001", "error": "", "session_count": 2 },
  "media": { "connected": true, "error": "", "received_frames": "1200", "dropped_frames": "0", "keyframe_requests": "2" },
  "sources": [
    { "track": "color", "available": true, "vision_boot_id": "vision-boot-001", "calibration_hash": "a1b2c3d4", "frame_sequence": "1042", "frame_age_ns": "18000000", "profile_level_id": "42e01f" },
    { "track": "depth", "available": true, "vision_boot_id": "vision-boot-001", "calibration_hash": "a1b2c3d4", "frame_sequence": "1042", "frame_age_ns": "18000000", "profile_level_id": "42e01f" }
  ],
  "sessions": []
}
```

> Note: `gateway.session_count` reports the **global active session count** across the video gateway, whereas `.sessions` lists only sessions owned by the current `X-Mantis-Connection`. Always check `sources[]` here for track availability rather than `color_video` or `depth_video` in `/capabilities` or `/system/state.capabilities`.

#### Connection Notes and Capacity Limits

1. **One Session per Track, Complete ICE Answer**: Call `POST /video/sessions` separately for `color` and `depth`. Trickle ICE routes are not exposed; wait for `pc.iceGatheringState === 'complete'` before posting the Answer once.
2. **Default Session Limit**: The gateway allows up to **8 active single-track sessions** globally (equivalent to 4 pages viewing both color and depth simultaneously). Close `pc` and call `DELETE /video/sessions/{id}` on page exit, track switch, or negotiation failure. Closing the WebSocket also triggers automatic server-side cleanup for that connection.
3. **Cross-Subnet NAT Traversal**: Factory defaults target same-subnet LAN access by enumerating local interfaces automatically. Across NAT or routed subnets, configure browser-side `web_ice_servers` and device-side `video_bind_address`, `video_stun_server`, and `video_turn_server` in `/etc/tnca-mantis/services.yaml` (see Appendix C of [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md#appendix-c-advanced-web-video-and-click-to-grasp-settings)).

#### Minimal Browser Video Example (JavaScript)

Assuming the same-origin proxy from [Section 3.1](#31-same-origin-check-and-reverse-proxy-requirements) is active and `connectionId` has been obtained from `/api/v1/ws`, the helper below uses `crypto.getRandomValues` for plain-HTTP LAN compatibility and registers `ontrack` and `ondatachannel` before `setRemoteDescription` so the `frame-metadata` channel is always captured:

```javascript
function makeRequestId() {
  return Array.from(crypto.getRandomValues(new Uint8Array(16)), (b) => b.toString(16).padStart(2, '0')).join('')
}

function waitIceComplete(pc, timeoutMs = 8000) {
  return new Promise((resolve, reject) => {
    const check = () => {
      if (pc.iceGatheringState !== 'complete') return
      clearTimeout(timer)
      pc.removeEventListener('icegatheringstatechange', check)
      resolve()
    }
    const timer = setTimeout(() => {
      pc.removeEventListener('icegatheringstatechange', check)
      reject(new Error('ICE gathering timeout'))
    }, timeoutMs)
    pc.addEventListener('icegatheringstatechange', check)
    check()
  })
}

async function startVideo(track, videoEl, connectionId, { onSession, onFrameMeta } = {}) {
  const headers = { 'Content-Type': 'application/json', 'X-Mantis-Connection': connectionId }
  // 1. Create a single-track session and obtain session_id + SDP Offer
  const createRes = await fetch('/api/v1/video/sessions', {
    method: 'POST',
    headers,
    body: JSON.stringify({ request_id: makeRequestId(), track }),
  })
  const session = await createRes.json().catch(() => ({}))
  if (!createRes.ok || !session.session_id) {
    throw new Error(session.error?.message || `Failed to create video session (${createRes.status})`)
  }

  // 2. Enter cleanup guard immediately after receiving session_id so any failure releases server resources
  let pc = null
  try {
    if (session.offer?.type !== 'offer' || !session.offer?.sdp) {
      throw new Error('Video session missing a valid SDP Offer')
    }
    onSession?.(session.session_id, track)

    pc = new RTCPeerConnection({ bundlePolicy: 'max-bundle', iceServers: session.ice_servers || [] })
    pc.ontrack = ({ track: mediaTrack, streams }) => {
      if (mediaTrack.kind === 'video') {
        videoEl.srcObject = streams[0] || new MediaStream([mediaTrack])
        videoEl.play().catch(() => {})
      }
    }
    pc.ondatachannel = ({ channel }) => {
      if (channel.label !== 'frame-metadata') return
      channel.onmessage = ({ data }) => {
        try {
          const msg = JSON.parse(data)
          if (msg.v === 1 && msg.type === 'video.frame') onFrameMeta?.(msg)
        } catch {}
      }
    }

    // 3. Gather complete ICE candidates and submit the SDP Answer
    await pc.setRemoteDescription(session.offer)
    await pc.setLocalDescription(await pc.createAnswer())
    await waitIceComplete(pc)
    const answerRes = await fetch(`/api/v1/video/sessions/${encodeURIComponent(session.session_id)}/answer`, {
      method: 'POST',
      headers,
      body: JSON.stringify({
        request_id: makeRequestId(),
        type: pc.localDescription.type,
        sdp: pc.localDescription.sdp,
      }),
    })
    if (!answerRes.ok) {
      const err = await answerRes.json().catch(() => ({}))
      throw new Error(err.error?.message || `Failed to submit SDP Answer (${answerRes.status})`)
    }
    return { pc, sessionId: session.session_id }
  } catch (err) {
    pc?.close()
    fetch(`/api/v1/video/sessions/${encodeURIComponent(session.session_id)}`, {
      method: 'DELETE',
      headers,
      body: JSON.stringify({ request_id: makeRequestId() }),
    }).catch(() => {})
    throw err
  }
}
```

### 3.3 Click-to-Locate, 3D Localization, and Grasp Confirmation Flow

H.264 encoding and network transport introduce tens of milliseconds of latency. To guarantee that the arm localizes the exact frame visible on screen rather than an arbitrary latest frame, match the browser's currently rendered video frame to the backend's cached raw depth frame by **`rtp_timestamp`**:

1. **Receive Per-Frame Metadata (WebRTC DataChannel)**:
   - The server opens an unordered, zero-retransmit **`frame-metadata`** DataChannel on the WebRTC peer connection; per-frame metadata is not sent over `/api/v1/ws`.
   - In `pc.ondatachannel`, parse JSON messages on `frame-metadata`, and cache messages where `v === 1` and `type === 'video.frame'` keyed by `rtp_timestamp`:

```json
{
  "v": 1,
  "type": "video.frame",
  "session_id": "vs-9a1b2c",
  "track": "color",
  "vision_boot_id": "vision-boot-001",
  "frame_sequence": "1042",
  "calibration_hash": "a1b2c3d4",
  "rtp_timestamp": 123456789,
  "ssrc": 987654321,
  "width": 640,
  "height": 480,
  "pixel_frame": "mantis_camera_color_optical_frame",
  "captured_at": "2026-01-01T01:02:03.123456789Z",
  "capture_mono_ns": "987654321000",
  "capture_system_ns": "1767229323123456789",
  "pts_ns": "33333333"
}
```
2. **Match the Displayed Video Frame**:
   - Read `metadata.rtpTimestamp` from `<video>.requestVideoFrameCallback((_, metadata) => ...)` and look up the exact entry in the `frame-metadata` cache to obtain that frame's `vision_boot_id`, `frame_sequence`, and `calibration_hash`.
3. **Convert Click Coordinates to Pixel Indices**:
   - Map pointer coordinates from the rendered `<video>` box—accounting for aspect-ratio scaling and letterboxing—to integer **`640 × 480`** pixel coordinates `(u, v)`.

   The example below connects steps 1–3 to `startVideo` from [Section 3.2](#32-webrtc-dual-track-video-integration-color-and-depth). Each `<video>` track maintains isolated session state, frame cache, displayed frame timestamp, and click handler so color and depth tracks operate independently without interference, rejecting clicks when either display time or metadata arrival exceeds `1000 ms`:

```javascript
const MAX_AGE_MS = 1000

async function startClickableVideo(track, videoEl, connectionId, onPick) {
  const frameCache = new Map() // rtp_timestamp -> { frame, receivedAt }
  let activeSessionId = null
  let activeBootId = null
  let displayed = null         // { rtp, at }
  let stopped = false

  // 1. Collect frame-metadata for this track (registered before setRemoteDescription)
  const onFrameMeta = (msg) => {
    if (stopped || msg.session_id !== activeSessionId || msg.track !== track) return
    if (!msg.vision_boot_id || !Number.isInteger(msg.rtp_timestamp) || msg.width !== 640 || msg.height !== 480) return
    if (activeBootId && msg.vision_boot_id !== activeBootId) {
      frameCache.clear()
      displayed = null
    }
    activeBootId = msg.vision_boot_id
    frameCache.set(msg.rtp_timestamp, { frame: msg, receivedAt: performance.now() })
    while (frameCache.size > 120) frameCache.delete(frameCache.keys().next().value)
  }

  const { pc, sessionId } = await startVideo(track, videoEl, connectionId, {
    onSession: (id) => {
      activeSessionId = id
      activeBootId = null
      frameCache.clear()
      displayed = null
    },
    onFrameMeta,
  })

  // 2. Track the displayed frame's rtpTimestamp on this <video> (disable click-to-locate if unsupported)
  if (!videoEl.requestVideoFrameCallback) {
    console.warn('Browser lacks requestVideoFrameCallback; video playback works, but click-to-locate must be disabled')
    return { pc, sessionId, stop: () => { stopped = true; pc.close() } }
  }
  const trackDisplayed = (_, meta) => {
    if (stopped || activeSessionId !== sessionId) return
    displayed = Number.isInteger(meta.rtpTimestamp) && meta.width === 640 && meta.height === 480
      ? { rtp: meta.rtpTimestamp, at: performance.now() }
      : null
    videoEl.requestVideoFrameCallback(trackDisplayed)
  }
  videoEl.requestVideoFrameCallback(trackDisplayed)

  // 3. Handle clicks on this <video>, verifying both timestamps are within 1000 ms (object-fit: contain example)
  const handleClick = (ev) => {
    const entry = displayed && frameCache.get(displayed.rtp)
    const now = performance.now()
    if (!entry || now - displayed.at > MAX_AGE_MS || now - entry.receivedAt > MAX_AGE_MS) return
    const rect = videoEl.getBoundingClientRect()
    const scale = Math.min(rect.width / 640, rect.height / 480)
    const x = (ev.clientX - (rect.left + (rect.width - 640 * scale) / 2)) / scale
    const y = (ev.clientY - (rect.top + (rect.height - 480 * scale) / 2)) / scale
    if (x < 0 || x >= 640 || y < 0 || y >= 480) return
    const u = Math.min(639, Math.floor(x))
    const v = Math.min(479, Math.floor(y))
    const { frame } = entry
    // Pass matched frame metadata and pixel coordinates to caller for POST /api/v1/vision/locate-pixel
    onPick({
      vision_boot_id: frame.vision_boot_id,
      frame_sequence: frame.frame_sequence,
      calibration_hash: frame.calibration_hash,
      track: frame.track,
      u,
      v,
    })
  }
  videoEl.addEventListener('click', handleClick)

  return {
    pc,
    sessionId,
    stop: () => {
      stopped = true
      videoEl.removeEventListener('click', handleClick)
      pc.close()
    },
  }
}
```
4. **Call `POST /api/v1/vision/locate-pixel` to Preview Base-Frame Coordinates**:

```json
// Request body
{
  "request_id": "loc-001",
  "vision_boot_id": "<matched frame vision_boot_id>",
  "frame_sequence": "1042",
  "track": "color",
  "u": 320,
  "v": 240,
  "calibration_hash": "<matched frame calibration_hash>",
  "grasp_point_offset_tcp": { "x": 0.0, "y": 0.0, "z": 0.0 }
}
```

- `grasp_point_offset_tcp` is optional (meters, in the gripper TCP frame) for thicker fingertips or offset grasp targets. Omitting it applies the system default configured in Appendix C of [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md#appendix-c-advanced-web-video-and-click-to-grasp-settings); passing a zero vector explicitly selects the TCP origin.
- Typical `POST /api/v1/vision/locate-pixel` (`200 OK`) response:

```json
{
  "error": null,
  "vision_boot_id": "vision-boot-001",
  "frame_sequence": "1042",
  "track": "color",
  "point": {
    "header": {
      "frame_id": "mantis_base_link",
      "stamp": "2026-01-01T01:02:03.123456789Z"
    },
    "point": { "x": 0.312, "y": -0.045, "z": 0.085 }
  },
  "depth_m": 0.428,
  "valid_fraction": 1.0,
  "spread_m": 0.002,
  "quality": "VALID",
  "calibration_hash": "a1b2c3d4",
  "executable": true,
  "valid_for_ms": 59850,
  "reason": "Passed reachability and joint limit preview checks; use localization snapshot for planning within validity window"
}
```

- Field notes: `point.point` gives metric coordinates in `mantis_base_link`; `depth_m` is optical depth; `valid_fraction` and `spread_m` report 3×3 neighborhood validity and depth spread. In `1.2.0`, `executable: true` indicates that the target passed inverse-kinematics reachability and joint-limit preview checks, and does not verify collisions along the gripper opening/closing path. `valid_for_ms` is the **remaining lifetime from frame capture** (`60000 ms` minus elapsed milliseconds); drive UI countdowns directly from this returned value. `reason` carries the server's status explanation.

5. **Call `POST /api/v1/tasks/grasp` to Submit the Grasp Task**:

```json
{
  "request_id": "grasp-001",
  "vision_boot_id": "<same frame vision_boot_id>",
  "frame_sequence": "1042",
  "track": "color",
  "u": 320,
  "v": 240,
  "calibration_hash": "<same frame calibration_hash>",
  "grasp_point_offset_tcp": { "x": 0.0, "y": 0.0, "z": 0.0 },
  "pregrasp_offset": { "x": 0.0, "y": 0.0, "z": 0.0 },
  "return_mode": "ready",
  "strategy_id": "point_grasp_v1",
  "timeout_ms": 60000
}
```

- Read `strategy_id` from `system_state.grasp_strategy_id`. To reuse the cached localization snapshot from `locate-pixel`, keep `vision_boot_id`, `frame_sequence`, `track`, `u`, `v`, `calibration_hash`, and `grasp_point_offset_tcp` (including whether it is omitted) identical to the preview request; otherwise execution attempts fresh localization by frame sequence.
- `pregrasp_offset`, `return_mode`, and `return_joints` are optional per-request overrides:
  - `pregrasp_offset`: Pre-grasp offset in the base frame (in meters, norm ≤ `0.5 m`); omitting it keeps the `grasp_profiles.yaml` default, while passing a zero vector disables the pre-grasp stage.
  - `return_mode`: Post-grasp retreat strategy supporting three values: `"ready"` (default) returns to the `ready` preset in `hardware.yaml`; `"before_grasp"` returns to the effective commanded arm posture before the grasp; `"custom"` returns to the 3-joint radian array supplied in `return_joints`. Do not pass `return_joints` with `"ready"` or `"before_grasp"`, and provide 3 finite joint angles when using `"custom"`. When `return_mode` is omitted, providing 3-joint `return_joints` runs as `"custom"`, otherwise the arm defaults to returning to `ready`.
- Acceptance returns `HTTP 202` with `task_id`. Full multi-stage trajectory planning runs after submission, with progress reported via `/tasks/{id}` and WS `task` events.

#### Click-to-Grasp Notes

- **Three Validity Windows by Stage**:

  | Stage | Window | Expiration Behavior & Notes |
  | --- | --- | --- |
  | 1. Clicking on video in browser | **`1000 ms`** (up to 120 cached frames) | Prevents picking from stalled video; the built-in frontend checks both display time and metadata arrival age |
  | 2. Initial `POST /vision/locate-pixel` | **`60 frames` / `40 MiB` / `2000 ms`** (whichever occurs first) | Frames evicted from the backend raw-depth cache return `STALE_FRAME`; pick again on live video |
  | 3. `POST /tasks/grasp` after preview | **`valid_for_ms`** (up to **`60000 ms`**, max 64 cached snapshots) | Successful previews cache a localization snapshot and evict the oldest entry once 64 entries are reached; re-pick if a snapshot is evicted after the 2 s raw depth frame has expired or if `vision_boot_id` changes on restart |

- **About `grasp_result`**: When a grasp finishes with `status: "SUCCEEDED"` in the current release, `grasp_result` is `"UNCONFIRMED"`, meaning the motion sequence completed without force-sensor confirmation that an object is held securely.
- **Gripper and TF Preconditions**: Product click-to-locate and click-to-grasp are enabled for the standard `gripper_a` configuration; switching to `legacy_gripper` marks `locate_pixel` and `execute_grasp` unavailable. Base-frame projection looks up TF at the frame capture timestamp first and falls back to the latest TF if unavailable, so clicking while the arm is stationary is recommended.

---

## 4. Advanced: Subscribing to State, TF, and Camera Data in ROS 2

This chapter is for developers building custom ROS 2 nodes that read joint state and TF trees, invoke read-only planning or localization services, or subscribe directly to camera RGB, metric depth, and 3D point clouds. **No factory services need to be stopped**; every interface in this chapter coexists with Web control and WebRTC video streaming.

### 4.1 Environment Access and Naming Conventions

- **Onboard Quick Check**: Run read-only ROS 2 commands directly in a terminal on the arm control host without affecting existing host ROS settings:

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

- **External ROS 2 Nodes**: Configure an external ROS 2 Humble workstation (`rmw_cyclonedds_cpp` recommended) with the following environment variables to discover and subscribe to topics:

```bash
export ROS_DOMAIN_ID=42
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
ros2 topic echo --once /mantis/joint_state_broadcaster/joint_states
```

  > **Lite3 Dual-Subnet Note**: When a laptop connects to the Lite3 Wi-Fi (`192.168.2.0/24`), it resides on a different subnet from the arm control host (`192.168.1.103`), preventing default DDS multicast discovery across subnets. Run ROS 2 algorithm nodes **directly on the arm control host**, or connect the external workstation to the `192.168.1.0/24` LAN (cross-subnet discovery requires CycloneDDS unicast peer configuration).
- **Namespace and Prefix Convention**: The default instance ID is `mantis`. All application topics, services, and actions reside under **`/mantis/`**, and the arm's own links, joints, and planning groups use the **`mantis_`** prefix (such as `mantis_base_link`, `mantis_tcp`, `mantis_joint_1`–`3`, `mantis_gripper_joint`, `mantis_arm`, and `mantis_gripper`). The standalone URDF root link is fixed as `world`, and `/tf` and `/tf_static` remain global.

### 4.2 Default Read-Only Topics and Services

The following ROS 2 interfaces are available immediately after boot without any configuration edits:

| Category | Full Name | Message / Service Type | Description |
| --- | --- | --- | --- |
| Measured joint state | `/mantis/joint_state_broadcaster/joint_states` | `sensor_msgs/msg/JointState` | **Measured joint angles and velocities** (published under `/mantis/`; root `/joint_states` is not published) |
| Dynamic joint state | `/mantis/joint_state_broadcaster/dynamic_joint_states` | `control_msgs/msg/DynamicJointState` | Sample counter, timestamps, validity flags, device mode, fault codes, HOLD state, and effective commanded target `commanded_position` |
| Persistent hardware status & soft reboot | `/mantis/hardware_monitor/status`<br>`/mantis/hardware_monitor/reboot` | `diagnostic_msgs/msg/DiagnosticArray`<br>`std_srvs/srv/Trigger` | Publishes hardware connection, supply voltage, and firmware fault status at 5 Hz; the service triggers a controlled soft reboot while idle or fault-latched |
| Coordinate transforms | `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | Arm link transforms and static camera internal transforms (`camera_link` to color/depth optical frames) |
| Planning scene inspection | `/mantis/monitored_planning_scene`<br>`/mantis/get_planning_scene` | `moveit_msgs/msg/PlanningScene`<br>`moveit_msgs/srv/GetPlanningScene` | Inspect the current MoveIt planning scene and collision objects |
| Read-only kinematics & planning | `/mantis/compute_fk`<br>`/mantis/compute_ik`<br>`/mantis/plan_kinematic_path` | `moveit_msgs/srv/GetPositionFK`<br>`GetPositionIK`, `GetMotionPlan` | Coexists with factory services to evaluate FK/IK and motion plans without triggering motion |
| Vision diagnostics | `/mantis/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | ~`1 Hz` summary containing vision `boot_id`, latest observed frame sequence, `calibration_hash`, camera model, and serial |
| Optical-frame pixel localization | `/mantis/vision/locate_pixel` | `mantis_vision_ros_adapter/srv/LocatePixel` | Accepts `boot_id`, `frame_sequence`, `u`, `v`, and `calibration_hash`; returns 3D coordinates and depth quality |

> **Coordinate-Frame Difference**: The ROS service `/mantis/vision/locate_pixel` returns `point` in the **color camera optical frame** (`mantis_camera_color_optical_frame`, +X right / +Y down / +Z forward), whereas the HTTP and gRPC `locate-pixel` APIs transform the result into the **arm base frame** (`mantis_base_link`). Additionally, ROS `Image.header` does not carry the product `frame_sequence`, so diagnostic sequence numbers should not be paired arbitrarily with received images. Pure ROS perception pipelines should enable the raw depth and camera-info topics below and back-project directly.

#### `mantis_vision_ros_adapter/srv/LocatePixel` Definition

The installed `.srv` definition resides at `/opt/tnca-mantis/ros/humble/share/mantis_vision_ros_adapter/srv/LocatePixel.srv`:

```text
# Request (integer pixel coordinates on the raw 640x480 grid)
string<=127 boot_id
uint64 frame_sequence
uint32 u
uint32 v
string<=64 calibration_hash
---
# Response (point and quality fields are valid only when status == OK(0))
int32 status              # 0=OK, 1=INVALID_ARGUMENT, 2=NOT_READY, 3=STALE_FRAME,
                          # 4=INVALID_DEPTH, 5=CALIBRATION_MISMATCH, 6=UNSUPPORTED,
                          # 7=DEVICE_ERROR, 8=TIMEOUT, 9=BUSY, 10=INTERNAL_ERROR, 11=ABI_MISMATCH
string<=127 boot_id
uint64 frame_sequence
string<=64 calibration_hash
geometry_msgs/PointStamped point           # frame_id: mantis_camera_color_optical_frame (depth aligned to color); stamp: host system capture time
float64 depth_m
float64 valid_fraction
float64 spread_m
uint64 sample_mono_ns                      # host monotonic capture timestamp for the same frame
geometry_msgs/TransformStamped color_to_depth
```

### 4.3 Enabling Camera RGB, Aligned Metric Depth, and Point Cloud Topics

To conserve CPU and DDS bandwidth, ROS 2 publishing of raw images and point clouds is disabled by default (`adapter.debug_images: false`). Once enabled, **it still coexists with WebRTC live video and click-to-locate**, and each topic publishes on demand only when active subscribers exist.

#### Setup Steps

1. Edit `/etc/tnca-mantis/vision.yaml` and update the `adapter` section:

```yaml
adapter:
  enabled: true
  debug_images: true   # Authorize ROS 2 image, camera_info, and point-cloud publishing
  debug_max_fps: 10    # Publishing rate ceiling (range: 1..camera.fps; default camera is 30; 5-15 recommended)
```

2. Restart the vision service to apply changes (WebRTC video reconnects briefly; arm control stays connected):

```bash
sudo systemctl restart mantis-vision.service
```

3. Verify topic publication (observing roughly the configured rate confirms success):

```bash
mantis-humble ros2 topic hz /mantis/vision/color/image
```

#### Five Standard Camera Topics

| Full Topic Name | Message Type | QoS Profile | Data Format & Notes |
| --- | --- | --- | --- |
| `/mantis/vision/color/image` | `sensor_msgs/msg/Image` | `SensorDataQoS` (Best Effort, keep_last 1) | `640 × 480`, `rgb8` color image |
| `/mantis/vision/depth/image` | `sensor_msgs/msg/Image` | `SensorDataQoS` (Best Effort, keep_last 1) | `640 × 480` metric depth aligned to the color grid, `32FC1` in meters (raw invalid values `0`/`65535` mapped to `NaN`) |
| `/mantis/vision/camera_info` | `sensor_msgs/msg/CameraInfo` | `SensorDataQoS` (Best Effort, keep_last 1) | Color camera intrinsics (note: directly under `/mantis/vision/`, not under `color/`) |
| `/mantis/vision/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `SensorDataQoS` (Best Effort, keep_last 1) | Aligned depth intrinsics |
| `/mantis/vision/depth/points` | `sensor_msgs/msg/PointCloud2` | `QoS(1)` (Reliable, keep_last 1) | Unorganized colored point cloud (`height=1`, fields `x, y, z, rgb`), default pixel stride `2`, filtered internally to `0.05 m < z <= 3.0 m` |

> **Three Depth-Range Layers**: `/mantis/vision/depth/image` publishes raw aligned depth (mapping only invalid sensor values `0`/`65535` to `NaN`). `/mantis/vision/depth/points` retains points with `0.05 m < z <= 3.0 m`. Product click-to-locate (`/vision/locate-pixel`) additionally enforces `cache.min_depth_m` and `max_depth_m` from `/etc/tnca-mantis/vision.yaml` (defaulting to `0.0 m` and `2.5 m` in `1.2.0`, with near range bounded by the camera's physical blind zone) plus a 3×3 neighborhood quality check.

#### Minimal `rclpy` Subscriber Example (Image vs. Point Cloud QoS)

Images and `CameraInfo` publish with `Best Effort` QoS, so subscribers should use `qos_profile_sensor_data` or another compatible `Best Effort` / `Volatile` `QoSProfile`. Passing an integer depth such as `10` defaults to `Reliable` and receives no image frames due to QoS incompatibility:

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, qos_profile_sensor_data
from sensor_msgs.msg import Image, PointCloud2


class MantisVisionSub(Node):
    def __init__(self):
        super().__init__("mantis_vision_sub")
        # Images and CameraInfo: use Best Effort compatible QoS (such as qos_profile_sensor_data)
        self.create_subscription(Image, "/mantis/vision/color/image", self.on_color, qos_profile_sensor_data)
        self.create_subscription(Image, "/mantis/vision/depth/image", self.on_depth, qos_profile_sensor_data)
        # Point cloud: Reliable QoS(1)
        self.create_subscription(PointCloud2, "/mantis/vision/depth/points", self.on_points, QoSProfile(depth=1))

    def on_color(self, msg: Image):
        self.get_logger().info(f"RGB: {msg.width}x{msg.height} {msg.encoding}", throttle_duration_sec=2.0)

    def on_depth(self, msg: Image):
        self.get_logger().info(f"Depth: {msg.width}x{msg.height} {msg.encoding}", throttle_duration_sec=2.0)

    def on_points(self, msg: PointCloud2):
        self.get_logger().info(f"Points: {msg.width} pts", throttle_duration_sec=2.0)


def main():
    rclpy.init()
    node = MantisVisionSub()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == "__main__":
    main()
```

> **Runtime Parameter Tuning**: Whenever `debug_images: true` is active at startup, individual streams can be toggled or throttled below the startup `debug_max_fps` cap at runtime without restarting `mantis-vision.service`:
> ```bash
> mantis-humble ros2 param set /mantis/mantis_vision_ros_adapter publish_points true
> mantis-humble ros2 param set /mantis/mantis_vision_ros_adapter debug_max_fps 5
> ```
> Runtime boolean parameters are `publish_color`, `publish_depth`, `publish_camera_info`, and `publish_points`. Enabling them at runtime is rejected if `debug_images` was `false` at startup.

### 4.4 Adding Dynamic Collision Obstacles to MoveIt

To make the arm avoid table fixtures, payload attachments, or temporary obstacles while keeping factory control services active, call `/mantis/apply_planning_scene` (`moveit_msgs/srv/ApplyPlanningScene`) with `scene.is_diff: true` to add or remove collision objects incrementally.

The example below adds a `0.10 × 0.20 × 0.15 m` box at `(0.35, 0.20, 0.08)` m in `mantis_base_link`. `SolidPrimitive.type: 1` selects `BOX`. In ROS 2 Humble CLI YAML, `CollisionObject.operation` is a single-byte `byte` field that must be written as YAML binary `!!binary AA==` (`0x00 ADD`) or `!!binary AQ==` (`0x01 REMOVE`), wrapped in single quotes so interactive Bash does not expand `!!`:

```bash
mantis-humble ros2 service call /mantis/apply_planning_scene moveit_msgs/srv/ApplyPlanningScene '{
  scene: {
    is_diff: true,
    world: {
      collision_objects: [{
        id: desk_fixture,
        header: {frame_id: mantis_base_link},
        primitives: [{type: 1, dimensions: [0.10, 0.20, 0.15]}],
        primitive_poses: [{position: {x: 0.35, y: 0.20, z: 0.08}, orientation: {w: 1.0}}],
        operation: !!binary AA==
      }]
    }
  }
}'
```

Remove the obstacle after testing (`operation: !!binary AQ==` for `REMOVE`):

```bash
mantis-humble ros2 service call /mantis/apply_planning_scene moveit_msgs/srv/ApplyPlanningScene '{
  scene: {
    is_diff: true,
    world: {
      collision_objects: [{
        id: desk_fixture,
        header: {frame_id: mantis_base_link},
        operation: !!binary AQ==
      }]
    }
  }
}'
```

Verify addition or removal by querying object names via `get_planning_scene` (`components: 8` corresponds to `WORLD_OBJECT_NAMES`):

```bash
mantis-humble ros2 service call /mantis/get_planning_scene moveit_msgs/srv/GetPlanningScene "{components: {components: 8}}"
```

> Note: Planning-scene updates affect both the shared MoveIt planner and Servo collision slowdown. Verify that added obstacles do not intersect the arm's current posture, and remove temporary objects when finished.

---

## 5. Deep Development: Open-Source Stack Architecture and Hardware Takeover

This chapter outlines the responsibilities, dependencies, and selection paths for the three Lite3-XH Mantis open-source repositories ([mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2), [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk), and [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)), and explains how to release factory services before taking over low-level control or camera hardware. Full build steps and detailed API documentation are maintained in each repository; on a host with `tnca-mantis` installed, matching source archives and docs are also available in `/opt/tnca-mantis/share/release/mantis-public-source-<version>.tar.xz`.

### 5.1 Open-Source Repository Architecture: Roles, Dependencies, and Selection

From top to bottom, the three repositories form the complete low-level control stack for the arm itself, connected by fixed contracts and containing two standalone offline modules:

```text
[1] mantis-ros2 (Host · ROS 2 Humble)
    ├── Online control: ros2_control hardware interface, MoveIt 2 planning, MoveIt Servo real-time servoing
    └── Standalone offline: mantis_description (URDF / Xacro & meshes for preview and simulation)
         │
         │  Local UDS (Protobuf IPC) + libmantis_kinematics (C ABI)
         ▼
[2] mantis-sdk (Host · Linux, no ROS required)
    ├── Online device: mantis-hardwared serial daemon, C++ client library (mantis::device with mantis/protocol.hpp), mantisctl CLI
    └── Standalone offline: mantis::kinematics (analytic FK/IK C ABI / Rust)
         │
         │  Exclusive USB serial (115200 8N1 · JSON-v1)
         ▼
[3] mantis-firmware (Driver board · ESP32-WROOM-32)
    └── Hardware execution: 5 bus servos, power-on self-test & fault latching, torque/PID/SmartGrip, serial & optional board HTTP
```

> Scope note: These three repositories cover the **robotic arm body** (models, kinematics, control stack, and firmware). The wrist depth camera is held separately by the host vision service; to access the camera directly via a vendor SDK, release the camera as shown in [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host).

#### Repository Comparison and Selection Guide

| Aspect | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) |
| --- | --- | --- | --- |
| **Runtime Target** | Host (requires ROS 2 Humble) | Host (standard Linux, no ROS dependency) | Driver board (ESP32-WROOM-32 embedded) |
| **Core Responsibilities** | URDF / Xacro models, 50 Hz `ros2_control` stack, MoveIt 2 planning, MoveIt Servo real-time servoing | Exclusive serial daemon `mantis-hardwared` (state machine, multi-reader/single-writer sessions, host safety thresholds), C++ client library, `mantisctl` CLI, analytic kinematics, protocol codec | 5-servo bus driver, 4-logical-joint mapping, power-on self-test & fault latching, torque/PID/SmartGrip control, serial & optional board HTTP |
| **Upward Interfaces** | Standard ROS 2 topics, actions, services, and parameterized URDF | Local UDS (`hardware.sock`), C++ API (`mantis::Device`), C ABI / Rust kinematics (`mantis::kinematics`) | `115200 8N1` line-delimited JSON-v1 serial protocol (plus optional port `80` HTTP) |
| **Downward Dependencies** | Online control depends on `mantis-sdk` and ROS 2 Humble; `mantis_description` works offline | Online hardware control depends on `json-v1` `mantis-firmware`; `mantis::kinematics` works offline | None; directly drives the servo bus, onboard OLED, and power monitor |
| **Typical Use Cases** | Carrier URDF integration & simulation, custom MoveIt planning, direct trajectory or Servo takeover | ROS-free C++ joint control, local state monitoring & maintenance, offline FK/IK verification | Direct serial debugging, offline firmware flashing, custom gripper profiles, low-level protection tuning |

#### How the Three Repositories Work Together

1. **Hardware Configuration and Runtime Verification**: The deployed `/etc/tnca-mantis/hardware.yaml` accepts only product fields: `schema_version`, `link3`, `link3_insertion_mm`, `gripper`, `camera`, `startup_ready_pose_enabled`, and optional `ready_pose` and `stow_pose`. The `simulation` key belongs exclusively to standalone open-source simulation configs and is rejected in the deployed product file. At runtime, `mantis-hardwared` validates protocol version (`json-v1`), joint mapping (`mantis-urdf-v1`), and gripper profile against `mantis-firmware`, while the ROS hardware plugin verifies configuration and device state, entering a not-ready or fault state on mismatch.
2. **Shared Analytic Kinematics**: MoveIt's `mantis_kinematics_plugin` in `mantis-ros2` wraps `libmantis_kinematics` from `mantis-sdk`, keeping URDF geometry, MoveIt planning, and standalone C++/Rust FK/IK identical.
3. **Layered Exclusive Ownership**: Only one process may hold the USB serial port at a time (`mantis-hardwared` during normal operation). `mantis-hardwared` allows multiple concurrent local readers but only one write session at a time (held by the ROS control stack). Above ROS, the product control gateway arbitrates tasks. Consequently, **taking over a lower layer requires stopping more upper factory services**.

### 5.2 Releasing and Restoring Resources on the Control Host

Confirm the arm is stationary in a safe posture before stopping any service:

| Target Resource / Takeover Level | Command to Release Resources | Released Resources & Impact |
| --- | --- | --- |
| Offline URDF preview/export, offline kinematics, or read-only `mantisctl` queries | **No services need to stop** | Coexists with all factory services |
| Take over `mantis-ros2` controllers (reuse onboard ROS stack for trajectory, gripper, or Servo) | `sudo systemctl stop mantis-control-gateway.service` | Stops product task arbitration while keeping the ROS 2 control stack, serial daemon, and vision running; Web control shows disconnected |
| Take over `mantis-sdk` writes (C++ `mantis::Device::acquire()` or `mantisctl` maintenance commands) | `sudo systemctl stop mantis-control-gateway.service mantis-control-core.service` | Releases the `mantis-hardwared` write session while keeping `mantis-hardwared.service` connected to the serial port |
| Take over `mantis-firmware` serial (`/dev/ttyUSB*` direct access or firmware flashing), or launch a full custom stack | `sudo systemctl stop tnca-mantis.target` | Stops all factory services and releases the serial port (`flock` + `TIOCEXCL`) and camera |
| Direct wrist-camera capture via Orbbec / RealSense SDK or vendor ROS driver | `sudo systemctl stop mantis-vision.service` | Releases the exclusive USB camera lock; WebRTC video and click-to-locate lose their camera feed while stopped |

**Restore factory system services after debugging:**

```bash
sudo systemctl start tnca-mantis.target
```

> Note: Closing the browser tab, entering a product maintenance session, or switching the arm trajectory controller to `inactive` does **not** release `mantis-hardwared`'s write session. Likewise, closing the browser or stopping the video gateway does **not** release the USB camera.

### 5.3 ROS 2 Models and Control Stack (`mantis-ros2`)

Open-source repository: [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)

#### Packages Overview

`mantis-ros2` contains six ROS 2 Humble packages organized in three tiers:

- **Model layer**:
  - `mantis_description`: parameterized URDF/Xacro, visual/collision meshes, and standalone RViz preview.
- **Hardware & base control layer**:
  - `mantis_hardware_interface`: `ros2_control` plugin bridging `mantis-hardwared`, measured state broadcasting, and the persistent `mantis_hardware_monitor` hardware monitoring and soft-reboot node;
  - `mantis_bringup`: 50 Hz controller loading and `control.launch.py`.
- **Planning & real-time servoing layer**:
  - `mantis_kinematics_plugin`: MoveIt plugin wrapping `libmantis_kinematics`;
  - `mantis_moveit_config`: dynamic SRDF / OMPL configuration `moveit.launch.py`;
  - `mantis_servo`: MoveIt Servo 2.5 + Ruckig 50 Hz reference servoing `servo.launch.py` and keyboard teleop script.

#### Offline URDF and Xacro Reuse (`mantis_description`)

Model preview, carrier URDF integration, and static URDF export require **no hardware connection and no service shutdown**. Main entry points are `src/mantis_description/urdf/mantis.urdf.xacro` (standalone model) and `mantis_macro.xacro` (reusable `load_mantis` macro):

| Xacro Parameter | Default | Allowed Values & Notes |
| --- | --- | --- |
| `prefix` | `mantis_` | Prefix for the arm's own links and joints (standalone URDF root link is fixed as `world`; embedded models attach to the caller's `parent` link) |
| `link3` | `200` | Nominal Link 3 length in mm (`200` or `140`) |
| `link3_insertion_mm` | `0.0` | Per-unit carbon-tube insertion offset in mm; effective length, CoM, and `tool_0` offset derive from `link3 - link3_insertion_mm` |
| `gripper` | `gripper_a` | End-effector model: `gripper_a` (with parallel four-bar `mimic` joints) or `legacy_gripper` |
| `camera` | `orbbec_astra_stereo_s_u3` | Wrist camera model: `orbbec_astra_stereo_s_u3`, `realsense_d405`, or `none` (arm and gripper only) |
| `ros2_control` | `false` | Keep `false` for preview and simulation export; `control.launch.py` sets `true` for live hardware control |

Common offline workflows:

1. **Preview the model and joint limits in RViz**: Run on a full ROS 2 Humble workstation with `rviz2`, `joint_state_publisher_gui`, and `mantis_description` installed (the onboard `mantis-humble` runtime does not bundle RViz preview packages):

   ```bash
   # Use a separate ROS_DOMAIN_ID on the same LAN to avoid publishing conflicting /tf
   ROS_DOMAIN_ID=72 ros2 launch mantis_description display.launch.py \
     link3:=200 gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3
   ```

2. **Mount the arm onto a carrier robot URDF (e.g., quadruped body)**:

   ```xml
   <xacro:include filename="$(find mantis_description)/urdf/mantis_macro.xacro"/>

   <xacro:load_mantis
       parent="torso_arm_mount_link"
       prefix="mantis_"
       link3="200"
       link3_insertion_mm="0.0"
       gripper="gripper_a"
       camera="orbbec_astra_stereo_s_u3">
     <origin xyz="0.12 0.0 0.08" rpy="0 0 0"/>
   </xacro:load_mantis>
   ```

3. **Export a standalone static `.urdf` (for Gazebo, Isaac Sim, MuJoCo, Pinocchio, or external solvers)**:

   ```bash
   # On a full ROS 2 workstation:
   xacro "$(ros2 pkg prefix mantis_description)/share/mantis_description/urdf/mantis.urdf.xacro" \
     prefix:=mantis_ link3:=200 link3_insertion_mm:=0.0 \
     gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3 ros2_control:=false \
     > mantis.urdf

   # Or directly on a host with tnca-mantis installed:
   mantis-humble xacro /opt/tnca-mantis/ros/humble/share/mantis_description/urdf/mantis.urdf.xacro \
     prefix:=mantis_ link3:=200 link3_insertion_mm:=0.0 \
     gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3 ros2_control:=false \
     > mantis.urdf
   ```

   > When importing into non-ROS simulators, rewrite `package://mantis_description/meshes/...` URIs to local relative or absolute paths and copy the `meshes/` directory alongside `mantis.urdf`. Note also that `mantis-humble` loads `/etc/tnca-mantis/runtime.env` (`ROS_DOMAIN_ID=42` by default); to override the domain for a single command, run `mantis-humble env ROS_DOMAIN_ID=72 <command>`.

4. **Custom end effectors or camera brackets**: Attach custom grippers to `${prefix}tool_0` and redefine `${prefix}tcp`. On `gripper_a`, `${prefix}camera_bracket_mount_link` provides the wrist-camera mounting reference; changing the bracket geometry requires updating both hand-eye calibration and the URDF transform.

#### Taking Over the Onboard ROS 2 Control Stack

After stopping `mantis-control-gateway.service` per [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host), external ROS 2 nodes can command the running onboard control stack directly (all relative names below live under `/mantis/`):

| Category | Relative Name | Type & Usage Notes |
| --- | --- | --- |
| Arm trajectory execution | `arm_trajectory_controller/follow_joint_trajectory` | `control_msgs/action/FollowJointTrajectory`; must specify all 3 arm joints |
| Gripper command & speed limit | `gripper_controller/gripper_cmd`<br>`gripper_speed_limit` | `GripperCommand` (logical joint angle in rad); `Float64` clamped to `[0, 2]` rad/s |
| MoveIt planning & execution | `move_action`, `execute_trajectory` | `MoveGroup`, `ExecuteTrajectory`; planning groups `mantis_arm` and `mantis_gripper`; named targets `ready` (`[0, 0, 2.356]`), `stow` (`[0, -1.5, 3.07]`), `closed` (`0`), and `open` (`2.0`, or `1.5` for `legacy_gripper`) |
| Servo control & inputs | `servo_reference/enable`, `servo_reference/stop`<br>`servo_reference/delta_twist_cmds`<br>`servo_reference/delta_joint_cmds` | `SetBool` / `Trigger` (`stop` halts while keeping Servo active; `enable(false)` switches back to trajectory controller); `TwistStamped` takes linear velocity only (zero angular); `JointJog` uses **angular velocities `velocities` (rad/s)** ordered `J1, J2, J3` with **`displacements` left empty** (unlike Web `joint_delta`) |
| Servo reference outputs | `servo_reference/reference_tcp`, `servo_reference/reference`, `servo_reference/status` | Reference commands only; read measured joint state from `joint_state_broadcaster/joint_states` |
| Controller switching | `controller_manager/list_controllers`, `controller_manager/switch_controller` | `arm_trajectory_controller` and `arm_servo_controller` are mutually exclusive |

Quick verification commands after takeover:

```bash
# 1. Inspect the gripper action endpoints on the host (minimal onboard CLI omits ros2 action)
mantis-humble ros2 node info /mantis/gripper_controller

# 2. Enable and disable Servo mode on the host
mantis-humble ros2 service call /mantis/servo_reference/enable std_srvs/srv/SetBool "{data: true}"
mantis-humble ros2 service call /mantis/servo_reference/enable std_srvs/srv/SetBool "{data: false}"

# 3. On a full ROS 2 Humble workstation with ros2action installed, send a gripper goal directly:
# ros2 action send_goal /mantis/gripper_controller/gripper_cmd \
#   control_msgs/action/GripperCommand "{command: {position: 1.2, max_effort: 0.0}}"
```

> Note: When reusing the onboard stack, connect directly to the endpoints above and do not run default `moveit.launch.py` or `servo.launch.py` while `mantis-control-core.service` is active—both default to `start_control:=true`, which conflicts over the hardware write session. For standalone builds, hardware-free simulation (`fake_firmware.py`), keyboard teleop (`scripts/servo_keyboard_teleop.py`), and launch arguments, see [mantis-ros2 README](https://github.com/TNCA-Robotics/mantis-ros2/blob/main/README_EN.md).

### 5.4 C++ SDK, Serial Daemon, and Analytic Kinematics (`mantis-sdk`)

Open-source repository: [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)

#### Modules and Onboard Paths

`mantis-sdk` provides the serial daemon `mantis-hardwared` (UDS Protobuf IPC), the C++ device client library (CMake target `mantis::device`, which includes the `mantis::protocol` codec namespace), the `mantisctl` CLI, and the standalone offline analytic kinematics library (CMake target `mantis::kinematics`, C ABI v1 / Rust).

Three host-environment notes apply when `tnca-mantis` is installed:

- **Build headers**: The `tnca-mantis` `.deb` installs runtime binaries only, without C++ headers or CMake configs. Build external C++ projects against `mantis-sdk` source or `/opt/tnca-mantis/share/release/mantis-public-source-<version>.tar.xz`, linking `mantis::device` or standalone `mantis::kinematics`; for protocol encoding/decoding, include `<mantis/protocol.hpp>` and link `mantis::device`.
- **Socket & CLI paths**: `mantis-hardwared` listens on `/run/tnca-mantis/hardware.sock` with same-UID verification; connect using the same system user running the service (such as `ysc`). `mantisctl` resides at `/opt/tnca-mantis/bin/mantisctl` (or run `source /opt/tnca-mantis/setup.bash` to add it to `PATH`). The IPC schema resides at `/opt/tnca-mantis/share/release/interfaces/mantis-sdk/hardware.proto`.
- **Offline kinematics frame**: `mantis::kinematics` solves `base_link → tool_0`, which differs from `tcp` by the fixed gripper offset. When a unit uses a non-zero `link3_insertion_mm`, call the `*_with_insertion` functions.

#### Read-Only Coexistence and Write Takeover

- **Read-only & offline access**: Multiple local clients can subscribe to measured hardware state at up to `100 Hz` without stopping any services:

  ```bash
  /opt/tnca-mantis/bin/mantisctl status
  /opt/tnca-mantis/bin/mantisctl watch 10
  ```

- **Write takeover**: Stop `mantis-control-gateway.service` and `mantis-control-core.service` per [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host). Acquire an exclusive write session with `acquire()` in `TRAJECTORY`, `SERVO`, or `MAINTENANCE` mode (`TTL` `100–5000 ms`). `write()` is a non-blocking single-slot overwrite keeping only the latest target and does not renew the lease automatically. Production control loops must confirm valid initial feedback, renew periodically with `keep_alive()`, supply `deadline_mono_ns` from `mantis::monotonic_ns()`, and verify dispatch and arrival via `state().sent_sequence()`, `last_write_result()`, and measured joint feedback before calling `hold()` and `release()`. Basic call order (see `examples/control/mantis_ctrl_gripper.cpp` for a complete buildable loop):

  ```cpp
  #include <mantis/device.hpp>

  auto dev = mantis::Device::open();  // Connects to /run/tnca-mantis/hardware.sock by default
  dev.acquire("custom-client", mantis::ipc::TRAJECTORY, 1000);
  // Renew periodically, write [J1, J2, J3, gripper] (rad), and verify dispatch/arrival via state().sent_sequence() and joint feedback
  dev.keep_alive();
  dev.write({0.0, 0.0, 2.5, 0.5}, mantis::monotonic_ns() + 200'000'000ULL, 400, 20);
  // ... wait for command dispatch and target arrival ...
  dev.hold();
  dev.release();
  ```

- **`mantisctl` maintenance restrictions**: `stop`, `reset`, `torque`, `profile`, and `maintenance` all acquire a `MAINTENANCE` session and require releasing the existing write session first (they cannot preempt another owner). `maintenance 'JSON'` accepts only whitelisted maintenance commands and rejects direct firmware motion commands. `mantisctl reboot` invokes the controlled soft-reboot channel (firmware `T600`) directly and can be triggered while idle/stationary or fault-latched without acquiring a maintenance session.

> For build options, CMake `find_package(mantis)` integration, `hardwared.yaml` safety thresholds, `fake_firmware.py` simulation, and all 32 categorized examples, see [mantis-sdk README](https://github.com/TNCA-Robotics/mantis-sdk/blob/main/README_EN.md) and [examples/README_EN.md](https://github.com/TNCA-Robotics/mantis-sdk/blob/main/examples/README_EN.md).

### 5.5 ESP32 Driver Board Firmware and Serial Protocol (`mantis-firmware`)

Open-source repository: [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)

#### Direct Serial Access and Common Commands

Stop `tnca-mantis.target` per [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host) to release the serial port, then open the device at **`115200` baud, `8N1`**. Each command is a single-line JSON object terminated by `\n` or `\r\n` (≤ `768` bytes per frame, ≤ `6` nesting levels). Four core commands:

```json
// Query firmware version, protocol, limits, gripper profile, and startup status
{"T":606}

// Read high-rate compact measured joint feedback (returns T1051)
{"T":105}

// Move all 4 logical joints in radians (silent on serial success; returns JSON only on error)
{"T":102,"base":0.0,"shoulder":0.0,"elbow":2.356,"hand":0.5,"spd":600,"acc":20}

// Emergency stop and request hold at current position (clear stop state with {"T":999})
{"T":0}
```

Additional supported command groups (full schemas and responses are documented in [docs/PROTOCOL_EN.md](https://github.com/TNCA-Robotics/mantis-firmware/blob/main/docs/PROTOCOL_EN.md)):
- Diagnostics and motion: full diagnostics `T104`, single-axis, degree, and jog control `T101` / `T106` / `T121`–`T123`.
- Torque, PID, and servo maintenance: torque and PID tuning `T107` / `T108` / `T109` / `T112` / `T210` / `T503`, servo ID assignment `T501`, midpoint calibration `T502`, servo info read `T506`, and serial-only factory raw single-servo motion `T504`.
- Local tasks and system config: LittleFS mission storage `T200`–`T208` / `T220`–`T231` / `T601`–`T603`, mission delay `T111`, execution and stop `T241`–`T243`, gripper selection and host handshake `T607` / `T608`, plus optional board network and system commands `T401`–`T410` / `T600` / `T604` / `T605` (periodic fast telemetry configured via `T605` emits `T:1051` frames).

#### Direct Serial Notes

1. **Silent Success on High-Rate Motion**: `T101`, `T102`, `T106`, `T121`, `T122`, and `T123` emit **no response** on serial success and send JSON only on error. Valid `T1051` feedback frames omit `ok`/`code`. Async startup and fault events may interleave on the serial stream, so parsers should dispatch on `T` and `event`.
2. **5 Servos to 4 Logical Joints**: The shoulder uses dual oppositely mounted servos (physical IDs `12`/`13`). `spd=0` is a raw servo speed setting—**never** send `spd=0` to stop the arm (send `T0` instead).
3. **Power-On Self-Test and Host Handshake**: Before commanding motion, check `T606` and `T104` to confirm `startup=2`, boot mission completion, and `host_init_pending=false`. Sending `T608` clears only the RAM initialization flag and does not indicate arm arrival. Keep the driver board power toggle `ON` and apply 12V power before or together with the USB cable; if waiting for 12V exceeds 15 s at boot, 12V power drops during operation, or a bus/servo error causes self-test failure, the firmware latches `wait 12v`, `power lost`, or the corresponding `startup=3` fault until the hardware issue is resolved and recovered via `T600` soft reboot or power cycling.
4. **Optional Board Wi-Fi / HTTP (Port 80)**: Disabled at factory default; when enabled, `T409` enforces strict mutual exclusion with serial control. HTTP `POST /command` requires HTTP/1.1 with an explicit `Content-Length` header (chunked transfer is unsupported), and logical errors may still return HTTP `200`, so always inspect `ok` and `code` in the JSON payload.

#### Offline Firmware Updates

Installing or upgrading the host `tnca-mantis` package **does not modify driver board firmware**. To update firmware, download the matching Linux offline bundle from [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases), extract it, and run `./flash.sh` per the bundled guide. The interactive wizard handles stopping and restarting services automatically; after stopping `tnca-mantis.target`, non-interactive flags can also be used:

```bash
./flash.sh --check
./flash.sh --port /dev/ttyUSB0 --mode update
```

> For Arduino IDE build setup, onboard web-page customization, offline bundle packaging, and hardware acceptance checks, see [mantis-firmware README](https://github.com/TNCA-Robotics/mantis-firmware/blob/main/README_EN.md).

---

## 6. Debugging Safety Guidelines and Troubleshooting

### 6.1 Integration Safety and Operating Guidelines

#### Platform and Physical Safety

- **Never drive the robotic arm while the quadruped is moving**: Before the quadruped stands up, lies down, turns in place, walks, or adjusts posture, retract the arm to a safe position and confirm it has stopped completely. Issue no arm commands while the quadruped is moving, and resume only after the platform is stationary and stable.
- **Keep the workspace clear and stop paths ready**: Remove obstacles and fragile items within reach before running live tests. Keep the appropriate software stop path accessible—`POST /api/v1/stop` or `POST /tasks/{id}/cancel` for automatic tasks, and `MANUAL` stop on the owning WebSocket for jogging—and maintain immediate access to the physical 12V power cutoff.
- **Follow proper power-on sequencing**: Keep the driver board toggle switch `ON` and apply 12V servo power before or simultaneously with the USB data link. If missing 12V power, runtime power loss, or a bus/servo fault latches a fault state, resolve the underlying hardware issue, clear obstacles around the arm, and recover via `POST /api/v1/device/reboot`, `/mantis/hardware_monitor/reboot`, `mantisctl reboot`, or a full quadruped power cycle.

#### Software Debugging and Control Ownership

- **Start slowly with smooth transitions**: On initial live tests, keep `speed_scale` at `0.2`–`0.3` for pose and jog commands. For multi-waypoint trajectories, verify waypoint spacing and use conservative `time_from_start_ns` intervals to avoid abrupt jumps (trajectory requests do not accept `speed_scale`).
- **Check state and capability before dispatching**: Confirm `system_state.readiness == "READY"`, `actual_joints.valid == true`, and both `supported` and `available` are `true` for the target capability before submitting motion requests.
- **Avoid competing control writers**: While factory services run, send control commands exclusively through HTTP/WebSocket or gRPC rather than writing simultaneously to ROS controllers or serial. Before taking over lower layers, stop the required services per [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host); after testing, restore `tnca-mantis.target` and remove any temporary MoveIt collision obstacles.

### 6.2 Troubleshooting

#### HTTP, WebSocket, and Custom Frontend

| Symptom / Error Code | Likely Cause | Resolution |
| --- | --- | --- |
| `/api/v1/ws` returns `403 ORIGIN_REJECTED` | Missing `Origin` header or mismatch with `Host` | Configure the same-origin reverse proxy per [Section 3.1](#31-same-origin-check-and-reverse-proxy-requirements) preserving original `Host` and `Origin`; non-browser scripts must pass `Origin: http://<host-ip>:8080` |
| Control or video `POST` returns `403 CONNECTION_REQUIRED` | WebSocket not established or missing `X-Mantis-Connection` header | Connect `/api/v1/ws`, extract `connection.ready.connection_id`, include it in request headers, and keep the WebSocket alive |
| Control endpoint returns `409 BUSY` | Built-in web UI or another client holds a task, jog stream, or maintenance session | Wait for the active operation to finish; stop automatic tasks via `/tasks/{id}/cancel` or `POST /api/v1/stop`, close maintenance via `maintenance/end` or `MAINTENANCE` stop, and stop normal manual jogging from its owning WebSocket |
| `POST /tasks/trajectory` returns `501 UNSUPPORTED` | Request includes `speed_scale` | Remove `speed_scale` and adjust waypoint `time_from_start_ns` values instead |
| `POST /tasks/pose` returns `400 INVALID_ARGUMENT` or fails planning | Non-unit `orientation` quaternion, missing positive `orientation_tolerance_rad` when `orientation` is set, or target orientation unreachable for a 3-DOF arm | Omit `orientation` for position-only planning; when constraining orientation, obtain a reachable unit quaternion from `/mantis/compute_fk` or `mantis_tcp` TF with a positive `orientation_tolerance_rad`, or switch to `POST /tasks/trajectory` |
| `frame_sequence` / `seq` rejected with `INVALID_ARGUMENT` | Integer exceeds JavaScript safe-integer range or wrong type | Pass all `uint64` fields as decimal strings (e.g., `"1042"`) |
| Creating a video session returns `NOT_READY` or hits capacity | Camera source restarted with no encoded frame yet, or all 8 single-track sessions are occupied | Retry once `sources[]` shows available; each track consumes 1 session, so `DELETE` old sessions on navigation or reconnect |
| Click-to-locate fails or grasp confirmation expires | Invalid depth at clicked pixel (glare, too close, or occlusion), or cache window expired (1 s browser / 2 s initial locate / 60 s preview) | Pick a non-reflective point within working distance; re-run `locate-pixel` on live video after expiration or service restart |

#### ROS 2 and Camera Data

| Symptom / Error Code | Likely Cause | Resolution |
| --- | --- | --- |
| Subscribing to `/joint_states` yields no messages | Factory stack does not publish `/joint_states` in the root namespace | Subscribe to `/mantis/joint_state_broadcaster/joint_states` and verify `ROS_DOMAIN_ID=42` |
| `ros2 topic list` is empty over Lite3 Wi-Fi | Lite3 Wi-Fi (`192.168.2.0/24`) and arm host (`192.168.1.103`) are on separate subnets, blocking DDS multicast | Run ROS 2 nodes directly on the arm host, or join the `192.168.1.0/24` LAN (or configure CycloneDDS unicast peers) |
| No camera image or point-cloud data in ROS 2 | `adapter.debug_images` defaults to `false` in `vision.yaml`, or subscriber QoS mismatches | Enable `debug_images` per [Section 4.3](#43-enabling-camera-rgb-aligned-metric-depth-and-point-cloud-topics) and restart `mantis-vision.service`; use `SensorDataQoS` (Best Effort) for images/camera_info and Reliable for point clouds |

#### Low-Level Takeover and Hardware Configuration

| Symptom / Error Code | Likely Cause | Resolution |
| --- | --- | --- |
| C++ SDK `acquire()` fails or serial port reports busy | `mantis-control-core` still holds the write session, or `mantis-hardwared` still holds the serial port | Stop the required services per [Section 5.2](#52-releasing-and-restoring-resources-on-the-control-host) and confirm the current user UID matches the service user |
| Driver board remains at `startup: 3` or reports servo/voltage fault | Power toggle `OFF`, 12V wait timeout (`wait 12v`), runtime 12V power loss (`power lost`), or bus/servo error caused fault latch | Verify switch `ON`, restore 12V supply, and resolve any bus/servo fault; clear obstacles around the arm and soft-reboot via `POST /api/v1/device/reboot` or `mantisctl reboot`, or power-cycle the quadruped |
| Click-to-grasp unavailable after switching to `legacy_gripper` | Product click-to-grasp profiles are enabled for standard `gripper_a` only | Equip `gripper_a` for click-to-grasp; with `legacy_gripper`, use HTTP joint/pose endpoints or ROS 2 control |
| Intel RealSense D405 reports missing plugin | The `1.2.0` standard package bundles only the Orbbec camera plugin | Use the standard Orbbec camera out of the box; RealSense D405 support will be added in a future release |

---

## Appendix A: Product Control gRPC Interface (Optional)

Non-browser applications (C++, Python, Go, etc.) that prefer native gRPC over HTTP/JSON can connect directly to the product control gRPC service. It shares the same state machine, single-activity exclusivity, and error codes as the HTTP/WebSocket API in Chapter 2.

### A.1 Endpoints and Code Generation

- **Service Name**: `mantis.control.v1.ControlGateway`
- **Bundled `.proto` File**: `/opt/tnca-mantis/share/release/interfaces/mantis-ros2-app/mantis/control/v1/gateway.proto`
- **Default Endpoint**: Local Unix Domain Socket `unix:///run/tnca-mantis/control.sock` (directory mode `0700`, socket mode `0600`; connect as the same system user running the service, such as `ysc`).
- **Optional LAN TCP Listener**: For cross-host calls, set `gateway_tcp_address` (e.g., `"0.0.0.0:50051"`) in `/etc/tnca-mantis/services.yaml` and run `sudo systemctl restart mantis-control-gateway.service`. UDS and TCP listeners operate concurrently.

> **Security Warning**: The optional TCP listener uses plaintext insecure credentials with **no built-in TLS encryption or authentication**. Enable it only on physically isolated trusted networks or over a VPN/tunnel, and never expose it to public or untrusted networks.

Generating Python stubs requires `grpcio` and `grpcio-tools`, with `-I` pointing to the `interfaces/mantis-ros2-app` root:

```bash
python3 -m grpc_tools.protoc \
  -I /opt/tnca-mantis/share/release/interfaces/mantis-ros2-app \
  --python_out=. --grpc_python_out=. \
  mantis/control/v1/gateway.proto
```

### A.2 RPC Reference

All 17 RPCs live under the `mantis.control.v1.ControlGateway/` service prefix:

| Category | RPC Names | Call Type | Purpose |
| --- | --- | --- | --- |
| State & capabilities | `GetSystemState`, `ListCapabilities` | Unary | Read full state snapshot and capability availability |
| State stream | `WatchSystemState` | Server Stream | Stream state updates from `boot_id` and `last_version` (slow clients may skip intermediate versions) |
| Live jogging | `Jog` | Bidirectional Stream | Stream `JogCommand` updates and manual `StopRequest` on the same bidirectional stream |
| Software stop | `Stop` | Unary | Execute `AUTO`, `MAINTENANCE`, or `GLOBAL` stop; automatic tasks and maintenance sessions stop directly via `GLOBAL`, whereas normal `READY + MANUAL` jogging stops via its owning `Jog` stream (cross-stream `GLOBAL` stops manual jogging only while recovering or when not `READY`) |
| Task execution | `ExecutePose`, `ExecuteNamedPose`, `ExecuteTrajectory`, `ExecuteGripper`, `ExecuteGrasp` | Server Stream | Submit a task and stream progress through terminal state (closing the stream does not cancel an accepted task) |
| Task management | `GetTask`, `WatchTask`, `CancelTask` | Unary / Server Stream / Unary | Poll, resume watching, or cancel by `task_id` |
| Vision localization | `LocatePixel` | Unary | Same-frame 3D pixel localization returning `mantis_base_link` coordinates and reachability preview |
| Maintenance session | `BeginMaintenance`, `EndMaintenance` | Unary | Acquire and release a product maintenance session |
| Device reboot | `RebootDevice` | Unary | Trigger a controlled soft reboot of the arm controller while idle/stationary or fault-latched (firmware `T600`) |

> Note: A gRPC transport status of `OK` does not imply application success; always check `error.code` inside the response message.

---

## Appendix B: Developer Configuration Switches and Bundled Materials

### B.1 Integration Switches Under `/etc/tnca-mantis/`

Run `sudo mantis-commission check-idle` before editing configuration files to confirm the arm is idle. The table below focuses on integration and developer switches; for hardware configuration, startup ready pose, click-to-grasp TCP offsets (`grasp_profiles.yaml`), video bitrate, NAT traversal, and host safety thresholds, see Appendices B and C of [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md).

| Config File | Key(s) | Factory Default | Purpose & Notes | How to Apply |
| --- | --- | --- | --- | --- |
| `runtime.env` | `MANTIS_INSTANCE_ID`<br>`ROS_DOMAIN_ID` | `mantis`<br>`42` | Instance prefix matching `[a-z][a-z0-9_]{0,31}` and ROS 2 Domain ID (`0–232`) for multi-arm networks or isolated test stacks | First inspect current values with `sudo mantis-commission status` and `cat /etc/tnca-mantis/hardware.yaml`, then run `sudo mantis-commission configure` passing the required `--link3`, `--gripper`, and `--camera` along with `--instance-id`, `--domain-id`, and `--apply` (omitted insertion offset, startup ready-pose flag, and `ready_pose`/`stow_pose` preserve their existing values; do not edit `runtime.env` alone) |
| `services.yaml` | `web_listen`<br>`web_public_origin` | `"0.0.0.0:8080"`<br>`""` | Set `"127.0.0.1:8080"` with a reverse proxy to block LAN access to the factory UI; `web_public_origin` locks WebSocket origin checks to one custom origin (no HTTP CORS) | `sudo systemctl restart mantis-web.service` |
| `services.yaml` | `gateway_tcp_address` | `""` | Optional product gRPC TCP listen address (disabled by default; trusted LAN only) | `sudo systemctl restart mantis-control-gateway.service` |
| `services.yaml` | `ros_localhost_only` | `false` | Restrict ROS 2 DDS traffic to local loopback | `sudo systemctl restart tnca-mantis.target` |
| `vision.yaml` | `adapter.debug_images`<br>`adapter.debug_max_fps` | `false`<br>`5` | Enable ROS 2 raw RGB, aligned depth, camera_info, and point-cloud publishing and set its rate cap (`1` to `camera.fps`, default `30`) | `sudo systemctl restart mantis-vision.service` |

### B.2 Bundled Materials and Protocol Versions

- **Bundled release directory** (`/opt/tnca-mantis/share/release/`):
  - `components.txt`: Software component versions and license manifest.
  - `mantis-public-source-<version>.tar.xz`: Matching source archive and docs for `mantis-firmware`, `mantis-sdk`, and `mantis-ros2`.
  - `interfaces/`: Protobuf schemas for device IPC (`mantis-sdk/hardware.proto`) and product control gRPC (`mantis-ros2-app/mantis/control/v1/gateway.proto`).
- **Field Inspection and Configuration CLI (`mantis-commission`)**:
  - Read-only checks: `status`, `discover`, `check-idle`, `check-hardware`.
  - Hardware & identity configuration: `configure`. When services are already stopped, `configure` writes configuration files even without `--apply`; passing `--apply` verifies idle state and restarts services automatically. `--link3`, `--gripper`, and `--camera` are required; omitted `--link3-insertion-mm`, `--startup-ready-pose`, `ready_pose`, and `stow_pose` automatically preserve their existing settings.
- **Protocol and Interface Versions (`v1.2.0`)**:

| Interface / Component | Current Version / Identifier | Notes |
| --- | --- | --- |
| System Debian package | `tnca-mantis` `1.2.0-ubuntu20.04` (ARM64) | Ubuntu 20.04 / ROS 2 Humble / CycloneDDS |
| Driver board firmware & serial protocol | `1.2.0` / `json-v1` / `mantis-urdf-v1` | `hardwared` verifies Mantis `1.x`, `115200`, and required capabilities |
| Web HTTP / WS & product gRPC | `v1` (`/api/v1`, `mantis.control.v1`) | Web JSON serializes `uint64` as decimal strings with JS safe-integer limits on numeric input; native gRPC uses `.proto` integer types directly |
| Kinematics C ABI | `v1` (`mantis_kinematics_abi_version`) | Provides both standard and `_with_insertion` entry points |
