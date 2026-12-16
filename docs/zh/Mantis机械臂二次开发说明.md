# Lite3-XH Mantis 机械臂二次开发说明

| 项目 | 说明 |
| --- | --- |
| 产品型号 | Lite3-XH Mantis 机械臂 |
| 适用平台 | 云深处 Lite3（探索版 / 专业版 / 激光版）、NVIDIA Jetson Orin NX / Xavier NX（Ubuntu 20.04 ARM64） |
| 软件版本 | `tnca-mantis` `v1.2.0`，配套驱动板固件 `v1.2.0` |
| 文档用途 | 面向集成与二次开发者，说明整机编程接口、自定义前端接入、ROS 2 观测与相机数据获取，以及底层开源控制栈接管方式 |

本文档为 **Lite3-XH Mantis 机械臂的二次开发说明**，结构如下：

- **第 1–4 章**均在**保持出厂整机服务运行**的前提下接入，覆盖绝大多数应用集成（HTTP/WebSocket 控制、自定义前端视频与点选抓取、ROS 2 状态与相机数据订阅）；
- **第 5 章**面向需要复用 URDF 模型、接管 ROS 2 控制栈、脱离 ROS 直控关节、直连串口或独占相机的深度开发者，说明三个开源仓库的分工、资源交接方式与各层入口；
- **第 6 章与附录**汇总联调安全规范、分场景常见问题排查、可选产品 gRPC 接口、常用配置开关及协议版本信息。

尚未完成装机、网络连通或整机软件安装，请先参阅对应机型的组装说明（[Lite3 探索版](Mantis机械臂组装说明（Lite3探索版）.md) / [Lite3 专业版](Mantis机械臂组装说明（Lite3专业版）.md) / [Lite3 激光版](Mantis机械臂组装说明（Lite3激光版）.md)）与 [Mantis机械臂软件安装与使用说明.md](Mantis机械臂软件安装与使用说明.md)。

> **开发安全提示**：**严禁在机器狗运动过程中驱动机械臂。** 机器狗执行任何运动（包括起立、趴下、转向、行走或机身姿态调整）前，必须先将机械臂收回至安全位置并确认停稳；仅在机器狗静止稳定时方可操作机械臂。调试自定义控制程序前务必清空工作空间内的人员、障碍物与易损物品，首次运行新指令应从低速起步（位姿/点动将 `speed_scale` 设为 `0.2`–`0.3`，轨迹通过拉长 `time_from_start_ns` 控制节奏），并确保可随时通过对应控制入口执行软件停止或物理断开 12V 供电。

---

## 1. 快速选型与上手须知

### 1.1 开发路径选型与共存边界

Lite3-XH Mantis 提供以下开发接入方式，可按实际集成需求选用：

| 开发目标 | 推荐接入方式 | 整机服务状态 | 核心入口 | 参考章节 |
| --- | --- | --- | --- | --- |
| 用 Python / 任意语言读状态、发位姿/轨迹/夹爪指令 | **HTTP / WebSocket API** | **保持运行**（可共存） | `http://<主机IP>:8080/api/v1` | [第 2 章](#2-第一步用-http-与-websocket-控制机械臂) |
| 将实时彩色/深度画面与点选抓取集成到自有网页 | **WebRTC + 像素定位 API** | **保持运行**（可共存） | `/api/v1/video/*` + `/api/v1/vision/locate-pixel` | [第 3 章](#3-进阶自定义前端接入实时视频与点选抓取) |
| 在自有 ROS 2 节点中读取关节、TF、相机 RGB/深度/点云或调用只读规划/定位 | **ROS 2 话题与服务** | **保持运行**（可共存） | `ROS_DOMAIN_ID=42`，命名空间 `/mantis` | [第 4 章](#4-进阶在-ros-2-中订阅状态tf-与相机数据) |
| 离线预览模型、导出 URDF 用于仿真，或将机械臂挂载到自有机器人 URDF | **开源 `mantis_description`（URDF / Xacro）** | **离线可用（无需停服务）** | `mantis-ros2/src/mantis_description` | [第 5.3 节](#离线复用-urdf-与-xacro-模型mantis_description) |
| 自行向 ROS 2 控制器发送轨迹/Servo 命令，或直接执行自定义 MoveIt 2 运动 | **接管开源 `mantis-ros2`** | **需先释放产品控制权**（见 5.2 节） | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) | [第 5.3 节](#接管整机-ros-2-控制栈) |
| 脱离 ROS，用 C++ 直接控制关节或调用离线解析运动学 | **开源 `mantis-sdk`** | 仅读可共存；**写入需先释放硬件写会话**（见 5.2 节） | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | [第 5.4 节](#54-c-sdk串口守护与解析运动学mantis-sdk) |
| 直接打开 `/dev/ttyUSB*` 串口通信或定制/刷写 ESP32 固件 | **开源 `mantis-firmware`** | **需先释放串口**（见 5.2 节） | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) | [第 5.5 节](#55-esp32-驱动板固件与串口协议mantis-firmware) |
| 使用 Orbbec / RealSense SDK 独占原始相机硬件 | **直连相机 SDK** | **需先释放相机**（见 5.2 节） | 释放 USB 相机后直接调用厂商 SDK | [第 5.2 节](#52-在整机主机上释放与恢复资源) |
| 非浏览器 C++ / Python / Go 高性能 RPC 集成 | **产品控制 gRPC（可选）** | **保持运行**（可共存） | `mantis.control.v1.ControlGateway` | [附录 A](#附录-a产品控制-grpc-接口可选) |

### 1.2 基础约定与核心参数

1. **默认访问地址与环境**：
   - 整机 Web / HTTP / WebSocket 默认监听 `0.0.0.0:8080`，Lite3 专业版和激光版主机默认地址为 `192.168.1.103:8080`，所有接口前缀均为 `/api/v1`。
   - ROS 2 默认使用 `ROS_DOMAIN_ID=42`、实例命名空间 `/mantis`、RMW 为 `rmw_cyclonedds_cpp`。在机械臂控制主机终端执行 `mantis-humble <ros2 命令>` 可直接访问内置 ROS 2 Humble 环境，不干扰宿主机原有 ROS 配置。
2. **机械构型、运动链与坐标系**：
   - Lite3-XH Mantis 为 **3 自由度臂部 + 1 自由度平行夹爪**构型，4 个逻辑关节对应 5 只物理舵机，其中肩部 `J2` 为双舵机配对驱动。第三连杆为碳纤维管结构，有效杆长由 `link3 - link3_insertion_mm`（mm）确定，出厂标配为 `200 mm`。
   - 运动链与核心坐标系关系如下（默认带实例前缀 `mantis_`）：

     ```text
     mantis_base_link（基座系：X 向前 / Y 向左 / Z 向上）
       └─ mantis_joint_1（底座回转）─▶ mantis_link_1
            └─ mantis_joint_2（肩部俯仰，双舵机）─▶ mantis_link_2
                 └─ mantis_joint_3（肘部俯仰）─▶ mantis_link_3
                      └─ mantis_tool_0（臂端法兰参考，解析 FK/IK 目标系）
                           └─ mantis_gripper_a_base_link
                                ├─ mantis_gripper_joint（平行夹爪开合）
                                ├─ mantis_tcp（产品末端抓取中心，距法兰基座前向约 125.4 mm）
                                └─ mantis_camera_bracket_mount_link
                                     └─ mantis_camera_link ─▶ mantis_camera_{color,depth}_optical_frame
                                                              （光学系：X 向右 / Y 向下 / Z 向前）
     ```

   - 4 个逻辑关节默认名称与限位如下（实际名称以 `GET /api/v1/system/state` 的 `frames` 字段为准）：

     | 逻辑关节名 | 功能 | 关节限位（rad） | 说明 |
     | --- | --- | --- | --- |
     | `mantis_joint_1` | 底座水平回转 | `[-π, π]` | 绕基座 `+Z` 轴旋转 |
     | `mantis_joint_2` | 肩部俯仰 | `[-π/2, π/2]` | 物理双舵机（ID `12`/`13`）同步驱动 |
     | `mantis_joint_3` | 肘部俯仰 | `[-π/4, π]` | 驱动第三连杆碳管 |
     | `mantis_gripper_joint` | 夹爪开合 | `[0, 2.15]`（Gripper-A）<br>`[0, 1.5]`（`legacy_gripper`） | 零位闭合，增大为张开 |

   - 所有位置单位为**米（m）**，角度与关节位移单位为**弧度（rad）**，速度比例 `speed_scale` 范围为 `(0, 1]`。
   - 臂部为 **3 自由度**构型。调用位姿接口（`POST /tasks/pose`）时，`orientation` 为可选字段：省略时仅约束末端空间位置，适合 3 自由度臂直接定位；提供 `orientation` 时须为单位四元数并同时设置正值 `orientation_tolerance_rad`，建议从 `/mantis/compute_fk` 或 `mantis_tcp` 的 TF 等已知可达姿态获取目标方向；若只需直接指定三个臂关节角，也可使用关节轨迹接口（`POST /tasks/trajectory`）或预设姿态接口（`POST /tasks/named-pose`）。完整的 URDF / Xacro 模型结构与仿真导出方法详见 [第 5.3 节](#离线复用-urdf-与-xacro-模型mantis_description)。
3. **控制权互斥与状态机**：
   - 状态读取支持多客户端并发；运动控制采用**单活动互斥机制**。
   - 整机状态由 `readiness`（`STARTING` / `READY` / `NOT_READY`）和 `activity`（`IDLE` / `MANUAL` / `AUTO` / `MAINTENANCE`）共同表示。当其他客户端正在点动、执行自动任务或持有维护会话时，新运动请求会返回 `BUSY`。
   - `IDLE` 仅表示产品层当前无运动任务，**不代表底层串口或硬件写控制会话空闲**。
4. **整机随包开发资料**：
   - 在已安装 `tnca-mantis` 的主机上，`/opt/tnca-mantis/share/release/` 目录直接提供组件版本清单（`components.txt`）、三个开源仓库源码归档（`mantis-public-source-<版本号>.tar.xz`）以及 `.proto` 接口定义（`interfaces/`）。

---

## 2. 第一步：用 HTTP 与 WebSocket 控制机械臂

本章面向最常见的业务集成场景：**保持整机服务运行**，不安装 ROS，直接通过 HTTP 和 WebSocket 读取机械臂状态并下发控制任务。

### 2.1 连接生命周期与最小验证

除只读接口（`GET /system/state`、`GET /capabilities`、`GET /control/status`、`GET /tasks/{id}`）可直接调用外，**所有控制类 `POST` 接口（提交/取消任务、像素定位、停止、维护会话）与视频会话操作均须满足以下前提**：

1. 先建立一条 `ws://<主机IP>:8080/api/v1/ws` WebSocket 连接；**非浏览器客户端握手时须显式附带 `Origin: http://<主机IP>:8080` 请求头**（详见 [3.1 节](#31-同源校验与反向代理要求)）；
2. 读取服务端首条推送消息 `connection.ready`，记录其中的 `connection_id`；
3. 在后续控制/视频 HTTP 请求的 Header 中携带 **`X-Mantis-Connection: <connection_id>`**，并保持该 WebSocket 连接存活。服务端约每 `10 s` 发送协议级 Ping，`30 s` 未收到 Pong 将断开连接，并自动清理归属该连接的视频会话与点动流。

> 若在浏览器自有网页中调用本章控制接口，须先按 [3.1 节](#31-同源校验与反向代理要求) 配置同源反向代理，以免请求被浏览器的跨域预检拦截。

#### 第一步：无风险只读连通性测试

```bash
curl -s http://192.168.1.103:8080/api/v1/system/state | python3 -m json.tool
```

确认返回 JSON 中 `readiness` 为 `"READY"`、`activity` 为 `"IDLE"`、`actual_joints.valid` 为 `true`，即可开始发送控制指令。

#### 第二步：最小 Python 控制示例（建立连接并控制夹爪与关节轨迹）

以下示例兼容 Python 3.8+（含机载 Ubuntu 20.04 默认的 Python 3.8），依赖 `websockets` 与 `requests`（`pip install websockets requests`），在后台持续消费 WebSocket 推送以维持心跳，并通过 `run_in_executor` 将同步 HTTP 请求移出事件循环；运行前先确认机械臂工作空间清空：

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
    raise TimeoutError(f"等待任务 {task_id} 超时")


async def drain_ws(ws):
    # 持续接收服务端状态与心跳帧，避免连接因缓冲区阻塞或 Ping/Pong 超时断开
    try:
        async for _ in ws:
            pass
    except asyncio.CancelledError:
        pass


async def main():
    async with websockets.connect(WS_URL, origin=ORIGIN) as ws:
        # 1. 接收 connection.ready，取得 connection_id，并在后台持续消费 WS 消息
        ready = json.loads(await ws.recv())
        assert ready["type"] == "connection.ready", ready
        headers = {"X-Mantis-Connection": ready["connection_id"]}
        reader = asyncio.create_task(drain_ws(ws))
        try:
            # 2. 检查就绪度、关节状态反馈与夹爪能力
            state = await run_sync(http_get, "/system/state")
            if (
                state["readiness"] != "READY"
                or state["activity"] != "IDLE"
                or not state["actual_joints"]["valid"]
                or not state["capabilities"]["execute_gripper"]["available"]
            ):
                raise RuntimeError(f"机械臂或夹爪能力未就绪: {state['readiness']} / {state['activity']}")

            # 3. 示例 A：张开夹爪到 1.5 rad（提交成功返回 HTTP 202）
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
            print("夹爪结果:", grip_task["status"])
            if grip_task["status"] != "SUCCEEDED":
                raise RuntimeError(f"夹爪任务未成功，中止后续动作: {grip_task}")

            # 4. 示例 B：重新确认空闲与轨迹能力，基于当前实测关节角小幅低速转动底座 J1
            state = await run_sync(http_get, "/system/state")
            if (
                state["readiness"] != "READY"
                or state["activity"] != "IDLE"
                or not state["actual_joints"]["valid"]
                or not state["capabilities"]["execute_trajectory"]["available"]
            ):
                raise RuntimeError(f"轨迹能力未就绪: {state['readiness']} / {state['activity']}")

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
            print("轨迹结果:", traj_task["status"])
        finally:
            reader.cancel()


if __name__ == "__main__":
    asyncio.run(main())
```

> 如需直接规划末端 `tcp` 空间位姿（`POST /tasks/pose`），`orientation` 可省略以执行仅位置规划；若同时约束姿态，须提供可达的单位四元数，具体格式见 [2.3 节](#post-taskspose末端位姿任务)。

### 2.2 控制类 HTTP 接口总览

基础路径均为 `http://<主机IP>:8080/api/v1`。除标注“无需”外，其余均要求请求头携带 `X-Mantis-Connection` 且请求体为 JSON 对象：

| 方法与路径 | 连接头 | 成功状态码 | 用途说明 |
| --- | --- | --- | --- |
| `GET /control/status` | 无需 | `200` | 查询 Web 服务到控制后端的连接状态、`boot_id` 与错误信息 |
| `GET /system/state` | 无需 | `200` | 获取完整状态快照（就绪度、活动态、实测关节、各功能可用状态、故障、坐标系、视觉与硬件信息） |
| `GET /capabilities` | 无需 | `200` | 返回 `{boot_id, version, capabilities}`，含 8 项产品控制与定位能力（`jog`、`jog_gripper`、`execute_pose`、`execute_named_pose`、`execute_trajectory`、`execute_gripper`、`locate_pixel`、`execute_grasp`）及 2 项占位视频能力；视频可用性以 `/video/status` 为准 |
| `POST /tasks/pose` | 必需 | `202` | 规划并执行末端 `tcp` 空间位置或位姿任务，`orientation` 可选 |
| `POST /tasks/named-pose` | 必需 | `202` | 执行已配置的命名安全姿态任务，如 `ready`、`stow` |
| `POST /tasks/trajectory` | 必需 | `202` | 执行 3 臂关节带时序轨迹任务 |
| `POST /tasks/gripper` | 必需 | `202` | 执行绝对夹爪位置任务（rad） |
| `POST /tasks/grasp` | 必需 | `202` | 对指定视频帧像素执行抓取任务（详见 [3.3 节](#33-画面点选三维定位与确认抓取完整流程)） |
| `GET /tasks/{id}` | 无需 | `200` | 按 `task_id` 查询任务当前阶段、进度、结束状态与错误详情 |
| `POST /tasks/{id}/cancel` | 必需 | `200` | 取消指定任务并等待停止确认，请求体需含 `{"request_id": "..."}` |
| `POST /vision/locate-pixel` | 必需 | `200` | 同帧像素三维定位与抓取可执行性预览（详见 [3.3 节](#33-画面点选三维定位与确认抓取完整流程)） |
| `POST /stop` | 必需 | `200` | 软件停止当前活动，HTTP 支持 `scope` 为 `"AUTO"`、`"MAINTENANCE"` 或 `"GLOBAL"` |
| `POST /device/reboot` | 必需 | `200` | 在空闲静止或故障锁存态触发机械臂控制器受控软重启（固件 `T600`） |
| `POST /maintenance/begin` | 必需 | `200` | 在 `IDLE` 且停稳时申请产品维护会话，返回 `session_id` |
| `POST /maintenance/end` | 必需 | `200` | 结束产品维护会话，需传入对应的 `session_id` |

### 2.3 常用接口数据结构与规则

#### 异步任务、请求去重与大整数规则

- **两类 ID 区分**：`request_id` 由客户端生成（1–128 字节），用于网络重试时的同内容请求去重；网关仅在内存中保留近期记录，服务重启后清空。任务提交成功后服务端返回 `HTTP 202` 与 `task_id`，后续查询和取消均使用 `task_id`。
- **任务结束状态**：`SUCCEEDED`、`FAILED`、`CANCELED`、`TIMED_OUT`、`RESULT_UNKNOWN`。已提交的自动任务拥有独立生命周期，关闭 WebSocket 连接**不会**自动取消正在执行的自动任务。
- **超时上限**：任务请求中的 `timeout_ms` 上限为 `600000`（10 分钟）。
- **大整数与时间格式**：在 Web HTTP / WebSocket JSON 中，服务端将所有 `uint64` 字段（如 `version`、`seq`、`frame_sequence`、`time_from_start_ns`、`age_ms`）输出为**十进制字符串**；客户端输入也建议统一传十进制字符串，若传数字则不能超过 JavaScript 安全整数上限 `9007199254740991`。原生 gRPC 则按 `.proto` 中的整数类型直接传输。时间戳字段（如 `header.stamp`、`jog.client_time`）接受 **RFC 3339 字符串**（如 `"2026-01-01T01:02:03.123456789Z"`）或 `null`。

#### 核心响应体 JSON 结构

**1. `GET /api/v1/system/state` 典型响应（关键字段节选）：**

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

> - 读取关节角度前务必检查 `actual_joints.valid` 及每个关节的 `position_valid` / `velocity_valid`；当 `valid` 为 `false` 时，对应数值不可作为实测状态使用。
> - `hardware.device_phase` 与 `hardware.device_mode` 为**整数枚举**，定义见 `hardware.proto`：`device_phase` 常见值为 `5 = READY`、`6 = CONTROLLED`、`7 = HOLD`、`8 = FAULT`；`device_mode` 常见值为 `1 = TRAJECTORY`、`2 = SERVO`、`3 = MAINTENANCE`。
> - 判断整机是否可执行控制请读取顶层 `readiness`（`"READY"` / `"STARTING"` / `"NOT_READY"`）。`hardware.model`、`firmware`、`protocol` 在实机运行中可能为空字符串 `""`，查询确切固件版本可运行 `/opt/tnca-mantis/bin/mantisctl info`。
> - `faults[]` 中每条故障含 `source`、`code`、`message`、`severity`、`latched`、`observed_at`、`details`。

**2. `GET /api/v1/capabilities` 典型响应（节选）：**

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

> 注意：`/capabilities`（及 `/system/state.capabilities`）中的 `color_video` 与 `depth_video` 固定为 `false`，视频状态由独立媒体服务提供；判断视频是否可用请读取 [3.2 节](#32-webrtc-双路视频接入color-与-depth) 的 `GET /api/v1/video/status`（`.sources[]`）。

**3. 任务提交（`202`）、`GET /api/v1/tasks/{id}` 与 `POST /api/v1/tasks/{id}/cancel` 响应：**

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

> 新提交任务首次返回 `status: "ACCEPTED"`、`step: "VALIDATE_TARGET"`，其中 `kind` 取值为 `"POSE"`、`"TRAJECTORY"`、`"GRASP"`、`"GRIPPER"` 或 `"NAMED_POSE"`；随后通过 `GET /api/v1/tasks/{id}` 查询或重放时，`status` 会随进度变为 `RUNNING` 及各结束状态。若响应携带了最新整机状态，顶层会附加 `"state": { ... }`。`POST /api/v1/tasks/{id}/cancel` 需发送 `{"request_id": "..."}`，成功返回更新后的任务对象。

**4. 错误响应体结构（控制接口与视频接口差异）：**

```json
// 控制类接口错误样例（source 按产生位置可为 "gateway"、"mantis-web/control" 等；request_id、details 及顶层 task/state 均为可选字段）
{
  "error": {
    "code": "BUSY",
    "message": "another control activity is in progress",
    "source": "gateway",
    "request_id": "pose-001",
    "details": {}
  }
}

// 视频类接口错误样例（仅包含 code、message、source）
{
  "error": {
    "code": "CONNECTION_REQUIRED",
    "message": "establish a browser WebSocket connection first",
    "source": "mantis-web/video"
  }
}
```

> 客户端解析错误时应以 `error.code` 为判断依据，将 `request_id`、`details` 及附加的 `task`/`state` 设为可选字段；此外，以普通 HTTP GET（非 WebSocket Upgrade）访问 `/api/v1/ws` 会返回 `400` 纯文本而非 JSON，解析前请先检查 HTTP 状态码与 `Content-Type`。

#### `POST /tasks/pose`（末端位姿任务）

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

- `target` 同时兼容扁平结构（`target.position` / `target.orientation`）与嵌套结构（`target.pose.position` / `target.pose.orientation`）。
- **`orientation` 为可选字段**：省略 `orientation` 或设为 `null` 时，执行**仅位置规划**，此时 `orientation_tolerance_rad` 也可省略，默认 `0`，适合 3 自由度机械臂直接按空间坐标 `(x, y, z)` 定位；传入 `orientation` 时须满足单位四元数 $|x^2 + y^2 + z^2 + w^2 - 1| \le 10^{-3}$ 且 `orientation_tolerance_rad > 0`。
- **3 自由度姿态可达性**：当显式传入 `orientation` 时，接口会按 `position_tolerance_m` 与 `orientation_tolerance_rad` 同时约束位置与姿态。上方示例坐标与四元数对应标配 `200 mm` 第三连杆（零插入量、`gripper_a`）在关节角 `[0, 0, π/2]` 下的 `mantis_tcp` 正解；约束姿态时应从 `/mantis/compute_fk` 或同一次 `mantis_base_link → mantis_tcp` TF 成对读取位置和四元数，无需约束姿态时直接省略 `orientation` 即可。

#### `POST /tasks/trajectory`（关节轨迹任务）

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

- `joint_names` 必须为 3 个互不相同的臂部关节；`points` 数量须为 `2`–`4096` 个，且 `time_from_start_ns` 严格递增；每点可选提供 `velocities` 与 `accelerations`。
- `path_tolerance` 与 `goal_tolerance` 为可选数组，每个元素结构为 `{"name": "mantis_joint_1", "position": 0.05, "velocity": 0.0, "acceleration": 0.0}`（`position`/`velocity`/`acceleration` 可选，默认 `0`）。
- **禁止传入 `speed_scale`**：该接口完全由各轨迹点 `time_from_start_ns` 控制运行节奏，传入 `speed_scale` 会直接返回 `UNSUPPORTED`。

#### `POST /tasks/gripper`（夹爪位置任务）

```json
{
  "request_id": "grip-001",
  "position_rad": 1.5,
  "timeout_ms": 10000
}
```

#### `POST /tasks/named-pose`（预设命名姿态任务）

```json
{
  "request_id": "named-001",
  "pose_name": "stow",
  "speed_scale": 0.35,
  "timeout_ms": 30000
}
```

- `pose_name` 须位于 `GET /api/v1/system/state` 返回的 `preset_poses` 列表中；默认包含 `"ready"` 与 `"stow"`，具体关节角由 `/etc/tnca-mantis/hardware.yaml` 的 `ready_pose` 与 `stow_pose` 决定。
- `speed_scale` 与 `timeout_ms` 均为可选字段：`speed_scale` 默认 `0`，此时网关按 `0.35` 执行；`timeout_ms` 默认 `30000`。

#### `POST /device/reboot`（受控软重启控制器）

```json
// 请求体（reason 可选）
{
  "request_id": "reboot-001",
  "reason": "recover_after_power_restore"
}

// 响应体（HTTP 200）
{
  "accepted": true,
  "firmware_json": "{\"restarting\":true,\"T\":600,\"ok\":true,\"code\":\"OK\"}",
  "state": { "readiness": "NOT_READY", "activity": "IDLE" },
  "error": null
}
```

- 用于在排除 12V 供电中断、上电等待超时或总线故障后远程软重启机械臂驱动板，无需整机断电。仅在整机 `IDLE` 或硬件故障态受理，正在执行任务、点动或运动中时返回 `409 BUSY`。受理后控制器自动归位并由后端重新握手恢复就绪，调用前务必确认机械臂周围无障碍。

#### `POST /stop`（软件停止）

```json
// 请求体（停止自动任务用 "AUTO"；退出维护会话用 "MAINTENANCE" 并附带 maintenance_session_id）
{
  "request_id": "stop-001",
  "scope": "AUTO",
  "reason": "operator_stop"
}

// 响应体（HTTP 200）
{
  "stopped": true,
  "state": { "activity": "IDLE", "stopping": false },
  "error": null
}
```

- `POST /api/v1/stop` 用于软件停止当前活动，HTTP 支持的 `scope` 为 `"AUTO"`、`"MAINTENANCE"` 与 `"GLOBAL"`：
  - **自动任务（`AUTO`）**：传 `scope: "AUTO"` 或 `"GLOBAL"`（也可调用 `POST /tasks/{id}/cancel`）；
  - **维护会话（`MAINTENANCE`）**：传 `scope: "MAINTENANCE"` 并附带对应的 `maintenance_session_id`（或传 `scope: "GLOBAL"`）；
  - **正常手动点动（`READY + MANUAL`）**：由发起该点动的原 WebSocket 连接发送对应 `stream_id` 的 `{"v": 1, "type": "stop", "scope": "MANUAL", ...}`。正常点动期间经 HTTP 或其他连接调用 `/stop`（含 `"GLOBAL"`）会返回 **`409 BUSY`**；跨连接 `GLOBAL` 停止仅在系统处于恢复中或 `readiness != "READY"` 时生效。
- 若停止或取消确认在约 `2 s` 内超时，后台可能仍在减速制动，应继续查询 `/system/state` 或使用原 `request_id` 重试。遇紧急机械碰撞风险请直接物理断开 12V 供电。

#### `POST /maintenance/begin` 与 `POST /maintenance/end`

```json
// POST /api/v1/maintenance/begin
{ "request_id": "maint-begin-001", "reason": "calibration_check" }

// POST /api/v1/maintenance/end
{ "request_id": "maint-end-001", "session_id": "<begin返回的session_id>", "reason": "done" }
```

> 说明：产品维护会话仅在产品层阻止其他高层任务抢占，**不会**释放底层 `hardwared` 的独占写会话；如需用 C++ SDK 接管硬件，请参阅 [第 5.2 节](#52-在整机主机上释放与恢复资源)。

### 2.4 WebSocket 实时状态流与点动控制（`GET /api/v1/ws`）

单机 Web 服务最多允许 `64` 条并发 WebSocket 连接，单条文本消息上限 `16 KiB`。所有业务 JSON 消息均须包含 `"v": 1`。

#### 消息类型总览

| 方向 | `type` | 关键字段与说明 |
| --- | --- | --- |
| 服务端 → 客户端 | `connection.ready` | 首包返回 `connection_id`、`web_boot_id`、`heartbeat_ms`（`10000`） |
| 服务端 → 客户端 | `video.status` | 媒体服务连接状态、各轨道可用性、帧年龄及本连接名下的视频会话列表 |
| 服务端 → 客户端 | `control.status` | 控制后端连通状态、`boot_id`、`error` |
| 服务端 → 客户端 | `system_state` | 外层为 `{"v": 1, "type": "system_state", "state": {...}}`，完整状态快照位于 **`.state`** 下；常规更新约每 `40 ms` 合并推送，关键变化实时推送，按 `state.boot_id` + `state.version` 去重 |
| 服务端 → 客户端 | `task` | 活动任务进度与结束状态推送，含 `boot_id` 与 `task` 对象 |
| 服务端 → 客户端 | `jog.ack` | 点动确认消息，含 `stream_id`、`accepted_seq`、`accepted`、`error` |
| 服务端 → 客户端 | `stop.result` | 手动点动停止结果，含 `stream_id`、`stopped`、`state`、`error` |
| 服务端 → 客户端 | `error` | 结构化错误事件 |
| 客户端 → 服务端 | `subscribe` | 发送 `{"v": 1, "type": "subscribe", "full": true, "last_version": null}` 重置状态同步位置并触发完整快照重发 |
| 客户端 → 服务端 | `jog` | 发送连续点动指令，支持笛卡尔线速度 `twist` 或关节位移 `joint_delta`，二者互斥 |
| 客户端 → 服务端 | `stop` | 结束当前连接上的手动点动流（`scope: "MANUAL"`） |

#### 点动控制规则与消息示例

- 客户端在按住移动期间需持续刷新点动帧，原厂前端每 **`50 ms`** 发送一次且 `valid_for_ms: 500`；超时未续发时机械臂自动减速停止。
- 同一 `stream_id` 内的 `seq` 必须严格单调递增，建议采用字符串格式如 `"1"`、`"2"`。
- 臂部与夹爪点动必须使用各自独立的 `stream_id`，不可混在同一条 `joint_delta` 命令中；切换对象前应先发送 `MANUAL` 停止结束当前流。
- 默认速度上限以 `system_state.jog_limits` 为准：笛卡尔线速度 `0.05 m/s`、关节角速度 `0.35 rad/s`、角速度 `0 rad/s`（3-DOF 臂点动仅支持平移）。

以下列出笛卡尔点动与关节点动两组独立会话的起停示例：

```json
// 方式 A：笛卡尔平移点动（会话流 jog-twist-01；按住期间每 50 ms 递增 seq 续发）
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

// 方式 A 结束：向同一流 jog-twist-01 发送 MANUAL 停止
{
  "v": 1,
  "type": "stop",
  "request_id": "stop-twist-01",
  "scope": "MANUAL",
  "stream_id": "jog-twist-01",
  "reason": "RELEASED"
}

// 方式 B：关节位移点动（独立会话流 jog-joint-01；joint_delta 表达位移 rad 与持续时间 ms）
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

// 方式 B 结束：向同一流 jog-joint-01 发送 MANUAL 停止
{
  "v": 1,
  "type": "stop",
  "request_id": "stop-joint-01",
  "scope": "MANUAL",
  "stream_id": "jog-joint-01",
  "reason": "RELEASED"
}
```

> `jog` 消息可选附加 `"client_time"`（RFC 3339 时间戳字符串）。服务端典型推送回包如下：

```json
// 首次连接回包 connection.ready
{ "v": 1, "type": "connection.ready", "connection_id": "conn-uuid", "web_boot_id": "web-boot-001", "heartbeat_ms": 10000 }

// 完整状态快照推送 system_state（快照及 boot_id 均位于 .state 字段内）
{ "v": 1, "type": "system_state", "state": { "boot_id": "ctrl-boot-001", "readiness": "READY", "activity": "IDLE", "version": "128" } }

// 点动确认消息 jog.ack
{ "v": 1, "type": "jog.ack", "request_id": "jog-twist-01-1", "stream_id": "jog-twist-01", "seq": "1", "accepted_seq": "1", "accepted": true, "error": null }

// 手动点动停止确认 stop.result
{ "v": 1, "type": "stop.result", "request_id": "stop-twist-01", "stream_id": "jog-twist-01", "stopped": true, "error": null, "state": { "activity": "IDLE" } }
```

### 2.5 常见产品错误码与 HTTP 状态码

JSON 错误响应均包含 `error.code`、`error.message`、`error.source`，`request_id` 与 `details` 为可选字段。视频接口错误来源为 `mantis-web/video`，控制接口错误按产生位置可为 `gateway`、`mantis-web/control` 等，客户端应以 `error.code` 区分错误。未列出的内部错误默认回退为 `502 Bad Gateway`；以普通 HTTP GET（非 WebSocket Upgrade）访问 `/api/v1/ws` 会返回 `400` 纯文本：

| `error.code` | HTTP 状态码 | 所属来源与典型含义 / 处理建议 |
| --- | --- | --- |
| `INVALID_ARGUMENT` | `400` | 控制 / 视频：缺少必填字段、四元数非单位向量、类型/范围不合法或大整数超限 |
| `CONNECTION_REQUIRED` / `ORIGIN_REJECTED` | `403` | 控制 / 视频 / WS：缺失或失效的 `X-Mantis-Connection`，或 WS 握手 `Origin` 未通过同源校验 |
| `NOT_FOUND` / `TASK_NOT_FOUND` | `404` | 视频 / 控制：路径、视频会话 ID 或 `task_id` 不存在（或不属于当前连接） |
| `BUSY` / `REQUEST_CONFLICT` | `409` | 控制 / 视频：另一控制端正占用任务/点动/维护、已达连接上限，或视频同 `request_id` 参数冲突 |
| `STALE_COMMAND` / `STALE_FRAME` / `CALIBRATION_MISMATCH` / `TASK_CONTEXT_LOST` | `409` | 控制：点动流已结束、定位帧过期、标定哈希变化或任务上下文丢失，需重新采样/查询状态 |
| `SESSION_EXPIRED` | `410` | 视频：视频会话因后端重启失效，需用新 `request_id` 重新创建会话 |
| `OUTSIDE_WORKSPACE` / `INVALID_DEPTH` | `422` | 控制：目标点超出工作空间，或点击像素处深度无效（反光/过近/遮挡） |
| `RESOURCE_EXHAUSTED` | `429` | 控制：控制后端资源或请求额度耗尽，稍后重试 |
| `UNSUPPORTED` | `501` | 控制 / 视频：使用了当前接口不支持的参数（如轨迹传 `speed_scale`） |
| `NOT_READY` / `CONNECTION_LOST` / `HARDWARE_FAULT` / `TRANSFORM_UNAVAILABLE` | `503` | 控制 / 视频：后端通道断开、机械臂未就绪、硬件故障或缺少坐标系变换，检查 `/control/status` 与 `/system/state` |
| `TIMEOUT` | `504` | 控制 / 视频：等待响应或停止确认超时，查询状态或使用原 `request_id` 确认结果 |

---

## 3. 进阶：自定义前端接入实时视频与点选抓取

本章面向需要将实时画面和“点选抓取”集成到自有 Web 界面的开发者。该方式与原厂页面**完全共存**，无需停止任何整机服务。

### 3.1 同源校验与反向代理要求

如果自有前端页面运行在独立端口（例如本地开发 `http://localhost:5173`，或部署在 `http://192.168.1.103:8088`），在浏览器脚本里**不能直接请求 `http://192.168.1.103:8080/api/v1/...` 或 `ws://192.168.1.103:8080/api/v1/ws`**：

- **HTTP 接口会被浏览器拦截**：页面端口（如 `8088`）与机械臂后端端口（`8080`）不同，属于跨域请求；后端不返回通用跨域允许头（CORS），浏览器会直接拦截携带 `X-Mantis-Connection` 的请求。
- **WebSocket 会被后端拒绝**：`/api/v1/ws` 会检查请求来源（`Origin`）是否与访问地址（`Host`）一致，来源不一致将返回 `403 ORIGIN_REJECTED`。

#### 推荐做法：通过代理让前端页面与 `/api/v1` 同源

前端代码统一使用**相对路径**访问接口（例如 `fetch('/api/v1/system/state')`、连接当前地址的 `/api/v1/ws`），由开发服务器或 Nginx 将 `/api/v1` 转发给机械臂的 `8080` 端口：

```text
浏览器（只访问同一个地址，例如 http://192.168.1.103:8088）
  ├─ GET /                 ─▶ 自有前端页面（HTML / JS / CSS）
  ├─ GET/POST /api/v1/...  ─▶ 代理转发至 http://192.168.1.103:8080/api/v1/...
  └─ WS /api/v1/ws         ─▶ 代理转发至 ws://192.168.1.103:8080/api/v1/ws
```

**场景 A：本地开发调试（以 Vite `vite.config.js` 为例）**

保持 `changeOrigin: false`（默认值），将浏览器的原始 `Host`（含端口，如 `localhost:5173`）和 `Origin`（如 `http://localhost:5173`）原样转发给后端，即可通过默认的同源校验：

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

> 若开发环境需启用 `changeOrigin: true`，发往后端的 `Host` 会变为 `192.168.1.103:8080`；此时请在控制主机 `/etc/tnca-mantis/services.yaml` 中将 `web_public_origin` 设为浏览器实际访问的地址（如 `"http://localhost:5173"`）并重启 `mantis-web.service`。

**场景 B：正式部署（以 Nginx 为例）**

通过 `proxy_set_header Host $http_host;` 保留外部访问地址（含端口），浏览器原始 `Origin` 随请求原样转发给后端：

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

#### 进阶配置

- **仅对外暴露自有前端（屏蔽局域网访问原厂页面）**：将控制主机 `/etc/tnca-mantis/services.yaml` 中的 `web_listen` 改为 `"127.0.0.1:8080"` 并执行 `sudo systemctl restart mantis-web.service`，使 `8080` 端口仅监听本机回环；随后在本机部署上述 Nginx 反向代理，只需将 `proxy_pass` 改为 `http://127.0.0.1:8080/api/v1/...`，继续保留 `proxy_set_header Host $http_host;`，只对外转发 `/api/v1/` 与 `/api/v1/ws`。
- **关于 `web_public_origin`**：`/etc/tnca-mantis/services.yaml` 中的 `web_public_origin` 用于将 WebSocket 校验精确绑定到浏览器实际访问的单一完整 origin，需包含协议与非默认端口（如 `"http://192.168.1.103:8088"` 或 `"https://arm.example.com"`），适用于上游代理无法保留外部 `Host` 或需锁定单一域名的场景。该配置不会为 HTTP 接口添加 CORS 头，自有前端仍须通过上述同源代理访问。

### 3.2 WebRTC 双路视频接入（`color` 与 `depth`）

整机提供彩色（`color`）与伪彩/灰度深度展示（`depth`）两路低延迟 H.264 视频流。

> 注意：`depth` 视频轨是经过伪彩/灰度编码的观看流，不包含原始米制深度值。如需获取像素三维坐标，请配合 [3.3 节](#33-画面点选三维定位与确认抓取完整流程) 的 `/vision/locate-pixel`；如需逐像素米制深度图或点云，请参阅 [第 4 章](#4-进阶在-ros-2-中订阅状态tf-与相机数据)。

#### 视频类 HTTP 接口总览

| 方法与路径 | 连接头 | 成功状态码 | 请求体 / 说明 |
| --- | --- | --- | --- |
| `GET /video/status` | 无需 | `200` | 返回完整 `video.status` 对象，含媒体连通状态、`gateway.session_count` 及各轨 `sources[]`；带连接头时 `.sessions` 仅含本连接会话 |
| `GET /video/sessions` | 必需 | `200` | 返回与 `/video/status` 相同的状态对象，当前连接名下的会话列表在 `.sessions` 字段中；无连接头返回 `403` |
| `POST /video/sessions` | 必需 | `201` | 创建单轨会话：`{"request_id": "...", "track": "color" \| "depth"}`；返回 `session_id`、`offer`（SDP）、`ice_servers` 与 `frame_metadata` 说明 |
| `GET /video/sessions/{id}` | 必需 | `200` | 查询当前连接名下单个会话状态 |
| `POST /video/sessions/{id}/answer` | 必需 | `204` | 提交完整 ICE 收集后的 SDP Answer：`{"request_id": "...", "type": "answer", "sdp": "..."}` |
| `POST /video/sessions/{id}/keyframe` | 必需 | `204` | 请求强制插入关键帧：`{"request_id": "..."}` |
| `DELETE /video/sessions/{id}` | 必需 | `204` | 主动关闭会话（`DELETE` 同样需带 JSON 请求体 `{"request_id": "..."}`） |

`POST /api/v1/video/sessions`（`201 Created`）典型响应如下：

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

`GET /api/v1/video/status`、`GET /api/v1/video/sessions` 与 WS `video.status` 返回同一外层对象结构（节选）：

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

> 说明：`gateway.session_count` 是视频网关的**全局活动会话总数**，而顶层 `.sessions` 仅列出归属当前 `X-Mantis-Connection` 的会话。视频轨道是否可用必须读取这里的 `sources[]`，不可依赖 `/capabilities` 或 `/system/state.capabilities` 中的 `color_video` / `depth_video`。

#### 连接要点与容量限制

1. **按轨创建会话，等待完整 ICE 后提交 Answer**：每条视频轨（`color` 或 `depth`）单独调用一次 `POST /video/sessions`。接口不提供逐条 Trickle ICE 路由，浏览器创建 `Answer` 后须等待 `pc.iceGatheringState === 'complete'` 再一次性提交。
2. **默认容量**：系统默认最多同时维持 **8 个单轨视频会话**（相当于 4 个同时打开彩色+深度双路画面的页面）。页面关闭、切换轨道或协商失败时，应关闭 `pc` 并调用 `DELETE /video/sessions/{id}` 及时释放；WebSocket 断开时服务端也会自动清理该连接名下的会话。
3. **跨子网穿透**：默认配置面向同网段局域网（自动枚举本机网卡地址）。若前端与控制主机跨 NAT/复杂网段，可在 `/etc/tnca-mantis/services.yaml` 中分别配置浏览器侧 `web_ice_servers` 与设备侧 `video_bind_address` / `video_stun_server` / `video_turn_server`（见 [Mantis机械臂软件安装与使用说明.md](Mantis机械臂软件安装与使用说明.md#附录-c网页视频与点选抓取进阶配置) 附录 C）。

#### 最小浏览器视频接入示例（JavaScript）

假设前端已按 [3.1 节](#31-同源校验与反向代理要求) 配置同源代理，并通过 `/api/v1/ws` 取得了 `connectionId`。为兼容局域网 HTTP 环境，示例使用 `crypto.getRandomValues` 生成请求 ID，并在 `setRemoteDescription` 之前注册 `ontrack` 与 `ondatachannel` 以确保接收 `frame-metadata` 数据通道：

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
  // 1. 创建单轨视频会话，取得服务端会话 ID 与 SDP Offer
  const createRes = await fetch('/api/v1/video/sessions', {
    method: 'POST',
    headers,
    body: JSON.stringify({ request_id: makeRequestId(), track }),
  })
  const session = await createRes.json().catch(() => ({}))
  if (!createRes.ok || !session.session_id) {
    throw new Error(session.error?.message || `创建视频会话失败 (${createRes.status})`)
  }

  // 2. 取得 session_id 后即进入清理保护，任何步骤失败都会关闭连接并删除服务端会话
  let pc = null
  try {
    if (session.offer?.type !== 'offer' || !session.offer?.sdp) {
      throw new Error('视频会话缺少有效 SDP Offer')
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

    // 3. 收集完整 ICE 后提交 Answer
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
      throw new Error(err.error?.message || `提交 SDP Answer 失败 (${answerRes.status})`)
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

### 3.3 画面点选、三维定位与确认抓取完整流程

视频流经过 H.264 编码与网络传输存在几十毫秒延迟。为了保证“在画面上点哪里、机械臂就定位到哪里”，前端不能随便用最近收到的帧号去查三维坐标，而是需要通过 **`rtp_timestamp` 把浏览器此刻渲染出的视频帧与后端缓存的同一帧原始深度数据精确对应起来**，完整流程如下：

1. **接收逐帧元数据（WebRTC DataChannel）**：
   - 逐帧元数据由服务端在 WebRTC 连接上主动建立的 **`frame-metadata`** DataChannel（无序、零重传）发送，不通过 `/api/v1/ws` 推送。
   - 监听 `pc.ondatachannel`，当 `channel.label === 'frame-metadata'` 时解析 JSON 消息，当 `v === 1` 且 `type === 'video.frame'` 时，按 `rtp_timestamp` 缓存元数据：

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
2. **绑定当前显示帧**：
   - 使用 `<video>.requestVideoFrameCallback((_, metadata) => ...)` 获取浏览器当前实际渲染帧的 `metadata.rtpTimestamp`，与 `frame-metadata` 缓存按 `rtp_timestamp` 精确匹配，取得该帧的 `vision_boot_id`、`frame_sequence` 与 `calibration_hash`。
3. **像素坐标换算**：
   - 将点击的屏幕坐标按 `<video>` 实际渲染区域与裁剪/缩放比例换算到原始 **`640 × 480`** 整数像素坐标 `(u, v)`。

   以下精简代码展示了第 1–3 步如何与 [3.2 节](#32-webrtc-双路视频接入color-与-depth) 的 `startVideo` 衔接：每个 `<video>` 轨道各自维护独立的会话、帧缓存、显示帧与点击监听（彩色和深度两路同时开启互不干扰），并在点击时校验显示帧与元数据时间（均不超过 `1000 ms`）：

```javascript
const MAX_AGE_MS = 1000

async function startClickableVideo(track, videoEl, connectionId, onPick) {
  const frameCache = new Map() // rtp_timestamp -> { frame, receivedAt }
  let activeSessionId = null
  let activeBootId = null
  let displayed = null         // { rtp, at }
  let stopped = false

  // 1. 接收本路轨道的 frame-metadata（在 setRemoteDescription 前即已注册）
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

  // 2. 记录本 <video> 当前渲染帧的 rtpTimestamp（不支持该回调的浏览器应禁用点选）
  if (!videoEl.requestVideoFrameCallback) {
    console.warn('当前浏览器不支持 requestVideoFrameCallback，仅可观看视频，需禁用点选定位')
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

  // 3. 绑定本 <video> 点击事件，确认显示帧与元数据均在 1000 ms 内，并换算到 640×480 像素坐标（以 object-fit: contain 为例）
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
    // 将同帧字段与像素坐标传给调用方发起 POST /api/v1/vision/locate-pixel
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
4. **调用 `POST /api/v1/vision/locate-pixel` 预览基座坐标**：

```json
// 请求体
{
  "request_id": "loc-001",
  "vision_boot_id": "<匹配帧的vision_boot_id>",
  "frame_sequence": "1042",
  "track": "color",
  "u": 320,
  "v": 240,
  "calibration_hash": "<匹配帧的calibration_hash>",
  "grasp_point_offset_tcp": { "x": 0.0, "y": 0.0, "z": 0.0 }
}
```

- `grasp_point_offset_tcp` 为可选字段（单位米，TCP 坐标系下的抓取偏移），适合更换指尖或抓取偏心/高物体；不传则使用系统默认配置（见 [Mantis机械臂软件安装与使用说明.md](Mantis机械臂软件安装与使用说明.md#附录-c网页视频与点选抓取进阶配置) 附录 C），显式传零向量表示 TCP 原点。
- `POST /api/v1/vision/locate-pixel`（`200 OK`）典型响应如下：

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

- 字段说明：`point.point` 为 `mantis_base_link` 基座系米制坐标；`depth_m` 为光学深度；`valid_fraction` 与 `spread_m` 为 3×3 邻域深度有效比例与离散度；`executable` 表示目标点在 `1.2.0` 中通过了逆解可达性与关节限位预览检查，不包含夹爪开合路径的碰撞检查；`valid_for_ms` 为**自该帧采集起算的剩余有效期**，等于默认上限 `60000 ms` 减去已过毫秒数，前端倒计时应直接使用接口返回的 `valid_for_ms`；`reason` 给出服务端返回的状态说明。

5. **调用 `POST /api/v1/tasks/grasp` 提交抓取任务**：

```json
{
  "request_id": "grasp-001",
  "vision_boot_id": "<同一帧vision_boot_id>",
  "frame_sequence": "1042",
  "track": "color",
  "u": 320,
  "v": 240,
  "calibration_hash": "<同一帧calibration_hash>",
  "grasp_point_offset_tcp": { "x": 0.0, "y": 0.0, "z": 0.0 },
  "pregrasp_offset": { "x": 0.0, "y": 0.0, "z": 0.0 },
  "return_mode": "ready",
  "strategy_id": "point_grasp_v1",
  "timeout_ms": 60000
}
```

- `strategy_id` 应读取 `system_state.grasp_strategy_id`。为了直接复用上一步 `locate-pixel` 缓存的定位快照，请求中的 `vision_boot_id`、`frame_sequence`、`track`、`u`、`v`、`calibration_hash` 以及 `grasp_point_offset_tcp`（包括是否省略该字段）应与预览请求保持一致；否则执行时会重新按帧号定位。
- `pregrasp_offset`、`return_mode` 与 `return_joints` 均为可选覆盖参数：
  - `pregrasp_offset`：基坐标系下的本次预抓取偏移（单位 `m`），模长不超过 `0.5 m`；省略时沿用 `grasp_profiles.yaml` 默认值，显式传零向量则关闭预抓取段；
  - `return_mode`：抓取完成后的回归策略，支持三种取值：`"ready"` 为默认策略，回归 `hardware.yaml` 中的 `ready` 预设位；`"before_grasp"` 回归抓前有效指令臂姿；`"custom"` 回归请求中显式给出的 3 轴弧度数组 `return_joints`。选择 `"ready"` 或 `"before_grasp"` 时不可同时传 `return_joints`，选择 `"custom"` 时须提供 3 个有限关节角；省略 `return_mode` 时，若提供 3 轴 `return_joints` 则按 `"custom"` 执行，否则默认回归 `ready` 预设位。
- 提交成功后返回 `HTTP 202` 与 `task_id`，完整多段轨迹规划在提交后执行，通过 `/tasks/{id}` 或 WS `task` 事件跟踪进度。

#### 点选抓取注意事项

- **三重时效窗口（按操作阶段区分）**：

  | 操作阶段 | 有效窗口 | 超时现象与说明 |
  | --- | --- | --- |
  | 1. 浏览器点击画面 | **`1000 ms`**（最多缓存 120 条） | 防止点击到网络卡顿的旧画面；原厂前端会对显示帧与元数据分别校验年龄 |
  | 2. 首次调用 `POST /vision/locate-pixel` | **`60 帧` / `40 MiB` / `2000 ms`**（先到者生效） | 超过后端原始深度缓存窗口的帧会返回 `STALE_FRAME`，需在最新画面重新点选 |
  | 3. 预览成功后调用 `POST /tasks/grasp` | **`valid_for_ms`**（上限 **`60000 ms`**，最多缓存 64 份） | 预览成功后系统会单独缓存该定位快照，满 64 份时会淘汰最早的一项；若快照已被淘汰且原始 2 秒深度帧也已过期，或视觉重启导致 `vision_boot_id` 变化，需重新点选 |

- **抓取结果字段说明**：当前版本抓取流程执行完毕且任务状态为 `SUCCEEDED` 时，`grasp_result` 返回 `"UNCONFIRMED"`，表示动作流程已执行完成，不代表通过力传感确认已夹稳物体。
- **夹爪与坐标前提**：产品点选定位与抓取默认仅针对标配 `gripper_a` 启用；若硬件配置切换为 `legacy_gripper`，产品 `locate_pixel` / `execute_grasp` 能力将显示为不可用。此外，基座系坐标转换优先查询采集时刻 TF，若查不到会回退至最新 TF，因此机械臂大幅运动中点击画面不能保证严格时间同步，建议停稳后点选。

---

## 4. 进阶：在 ROS 2 中订阅状态、TF 与相机数据

本章面向希望在自有 ROS 2 算法节点中读取机械臂状态、TF 坐标树、调用只读规划/定位，或直接订阅相机 RGB、米制深度与三维点云的开发者。**全章操作均无需停止整机服务**，可与 Web 控制及 WebRTC 视频流同时运行。

### 4.1 环境接入与命名空间规范

- **机载快速验证**：在机械臂控制主机终端执行以下只读命令，不改动宿主机原有 ROS 环境：

```bash
mantis-humble ros2 node list
mantis-humble ros2 topic list
```

- **外部 ROS 2 节点接入**：外部开发机（ROS 2 Humble，推荐 `rmw_cyclonedds_cpp`）配置如下环境变量后即可发现并订阅话题：

```bash
export ROS_DOMAIN_ID=42
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
ros2 topic echo --once /mantis/joint_state_broadcaster/joint_states
```

  > **Lite3 双网段注意**：电脑连接机器狗 Wi-Fi（`192.168.2.0/24`）时，与机械臂控制主机（`192.168.1.103`）分属两个子网，DDS 默认组播无法跨子网自动发现。ROS 2 算法节点推荐**直接运行在机械臂控制主机本机**，或将外部主机接入同一 `192.168.1.0/24` 局域网（跨网段需配置 CycloneDDS 单播 peer）。
- **命名空间与前缀约定**：默认实例 ID 为 `mantis`，所有业务话题、服务与 Action 均位于 **`/mantis/`** 下；机械臂自身的连杆、关节与规划组均带 **`mantis_`** 前缀（如 `mantis_base_link`、`mantis_tcp`、`mantis_joint_1`–`3`、`mantis_gripper_joint`、`mantis_arm`、`mantis_gripper`）。独立 URDF 的根连杆固定为 `world`，`/tf` 与 `/tf_static` 保持全局。

### 4.2 默认常开的观测话题与只读服务

无需修改任何配置，整机启动后即可直接订阅或调用以下 ROS 2 接口：

| 类别 | 完整名称 | 消息 / 服务类型 | 说明 |
| --- | --- | --- | --- |
| 实测关节状态 | `/mantis/joint_state_broadcaster/joint_states` | `sensor_msgs/msg/JointState` | **实测关节角与速度**（整机在 `/mantis/` 命名空间下发布，不发布根命名空间 `/joint_states`） |
| 实测动态关节状态 | `/mantis/joint_state_broadcaster/dynamic_joint_states` | `control_msgs/msg/DynamicJointState` | 包含采样号、时间戳、有效位、设备模式、故障码、HOLD 状态与当前有效指令目标 `commanded_position` |
| 常驻硬件状态与软重启 | `/mantis/hardware_monitor/status`<br>`/mantis/hardware_monitor/reboot` | `diagnostic_msgs/msg/DiagnosticArray`<br>`std_srvs/srv/Trigger` | 5 Hz 发布硬件连接、供电电压与固件故障状态；后者可在空闲或故障态触发控制器软重启 |
| 坐标变换 | `/tf`、`/tf_static` | `tf2_msgs/msg/TFMessage` | 含机械臂各连杆 TF 与相机内部静态 TF（`camera_link` 至彩色/深度光学系） |
| 规划场景观测 | `/mantis/monitored_planning_scene`<br>`/mantis/get_planning_scene` | `moveit_msgs/msg/PlanningScene`<br>`moveit_msgs/srv/GetPlanningScene` | 读取当前 MoveIt 规划场景与碰撞体状态 |
| 只读运动学/规划 | `/mantis/compute_fk`<br>`/mantis/compute_ik`<br>`/mantis/plan_kinematic_path` | `moveit_msgs/srv/GetPositionFK`<br>`GetPositionIK`、`GetMotionPlan` | 与整机服务共存，可在线验算 FK/IK 与路径规划而不触发运动 |
| 视觉诊断 | `/mantis/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | 约 `1 Hz`，包含视觉 `boot_id`、最近观测帧号、`calibration_hash`、相机型号与序列号 |
| 光学系像素定位 | `/mantis/vision/locate_pixel` | `mantis_vision_ros_adapter/srv/LocatePixel` | 传入 `boot_id`、`frame_sequence`、`u`、`v`、`calibration_hash`，返回 3D 坐标与深度质量 |

> **关键坐标系差异提醒**：ROS 服务 `/mantis/vision/locate_pixel` 返回的 `point` 位于**相机彩色光学系**（`mantis_camera_color_optical_frame`，X 右 / Y 下 / Z 前），而 HTTP/gRPC 的 `locate-pixel` 返回的是已转换到**机械臂基座系**（`mantis_base_link`）下的坐标。此外，ROS `Image.header` 不携带产品 `frame_sequence`，不可将诊断里最近观测帧号直接与任意收到的图像拼接调用该服务；纯 ROS 感知算法推荐直接开启下文原始深度与内参话题自行反投影。

#### `mantis_vision_ros_adapter/srv/LocatePixel` 接口定义

机载 `.srv` 定义文件位于 `/opt/tnca-mantis/ros/humble/share/mantis_vision_ros_adapter/srv/LocatePixel.srv`，字段结构如下：

```text
# Request（像素为原始 640×480 网格整数）
string<=127 boot_id
uint64 frame_sequence
uint32 u
uint32 v
string<=64 calibration_hash
---
# Response（仅 status == OK(0) 时点与质量字段有效）
int32 status              # 0=OK, 1=INVALID_ARGUMENT, 2=NOT_READY, 3=STALE_FRAME,
                          # 4=INVALID_DEPTH, 5=CALIBRATION_MISMATCH, 6=UNSUPPORTED,
                          # 7=DEVICE_ERROR, 8=TIMEOUT, 9=BUSY, 10=INTERNAL_ERROR, 11=ABI_MISMATCH
string<=127 boot_id
uint64 frame_sequence
string<=64 calibration_hash
geometry_msgs/PointStamped point           # frame_id 为 mantis_camera_color_optical_frame（深度已对齐至彩色光学系），stamp 为主机系统采集时间
float64 depth_m
float64 valid_fraction
float64 spread_m
uint64 sample_mono_ns                      # 同帧主机单调采集时间
geometry_msgs/TransformStamped color_to_depth
```

### 4.3 开启相机 RGB、对齐米制深度与点云广播

为节省主机算力与 DDS 带宽，整机出厂默认关闭原始图像与点云的 ROS 2 广播（`adapter.debug_images: false`）。按需开启后，**仍可与 WebRTC 实时视频及点选定位同时运行**，且各路话题均按需发布——有订阅者时才发送，无订阅者时不占带宽。

#### 开启步骤

1. 编辑 `/etc/tnca-mantis/vision.yaml`，修改 `adapter` 段配置：

```yaml
adapter:
  enabled: true
  debug_images: true   # 开启 ROS 2 图像、内参与点云发布授权
  debug_max_fps: 10    # 发布帧率上限（范围 1 至 camera.fps，默认相机为 30，建议按需设为 5–15）
```

2. 重启视觉服务使配置生效（期间 WebRTC 视频会短暂重连，机械臂控制不断开）：

```bash
sudo systemctl restart mantis-vision.service
```

3. 验证话题已正常发布（看到约设定帧率的输出即成功）：

```bash
mantis-humble ros2 topic hz /mantis/vision/color/image
```

#### 开启后可用的 5 个标准相机话题

| 完整话题名 | 消息类型 | QoS 配置 | 数据格式与说明 |
| --- | --- | --- | --- |
| `/mantis/vision/color/image` | `sensor_msgs/msg/Image` | `SensorDataQoS`（Best Effort, keep_last 1） | `640 × 480`，`rgb8` 彩色图像 |
| `/mantis/vision/depth/image` | `sensor_msgs/msg/Image` | `SensorDataQoS`（Best Effort, keep_last 1） | 已对齐到彩色网格的 `640 × 480` 米制深度图，`32FC1`（单位 m，原始无效值 `0`/`65535` 转为 `NaN`） |
| `/mantis/vision/camera_info` | `sensor_msgs/msg/CameraInfo` | `SensorDataQoS`（Best Effort, keep_last 1） | 彩色相机内参（注意路径不在 `color/` 子目录下） |
| `/mantis/vision/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `SensorDataQoS`（Best Effort, keep_last 1） | 对齐后的深度内参 |
| `/mantis/vision/depth/points` | `sensor_msgs/msg/PointCloud2` | `QoS(1)`（Reliable, keep_last 1） | 彩色非组织点云（`height=1`，字段 `x, y, z, rgb`），默认像素采样步长 `2`，点云自身过滤 `z <= 0.05 m` 或 `z > 3.0 m` 的点 |

> **三类深度范围区分**：`/mantis/vision/depth/image` 输出原始对齐深度图，仅将传感器无效像素 `0` 和 `65535` 转为 `NaN`；`/mantis/vision/depth/points` 另行保留 `0.05 m < z <= 3.0 m` 的点；产品点选定位 `/vision/locate-pixel` 还受 `/etc/tnca-mantis/vision.yaml` 中 `cache.min_depth_m` 与 `max_depth_m` 以及 3×3 邻域质量检查约束，当前 `1.2.0` 实机默认范围为 `0.0 m` 至 `2.5 m`，近距以相机物理盲区为准。

#### 最小 `rclpy` 订阅示例（注意图像与点云的 QoS 差异）

图像与 `CameraInfo` 发布端为 `Best Effort`，订阅端推荐使用 `qos_profile_sensor_data`（或其他兼容的 `Best Effort` / `Volatile` QoS 配置）。若直接传入队列深度整数 `10`，默认的 `Reliable` 配置会因 QoS 不兼容收不到消息：

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, qos_profile_sensor_data
from sensor_msgs.msg import Image, PointCloud2


class MantisVisionSub(Node):
    def __init__(self):
        super().__init__("mantis_vision_sub")
        # 图像与 CameraInfo：使用与 Best Effort 兼容的 QoS（如 qos_profile_sensor_data）
        self.create_subscription(Image, "/mantis/vision/color/image", self.on_color, qos_profile_sensor_data)
        self.create_subscription(Image, "/mantis/vision/depth/image", self.on_depth, qos_profile_sensor_data)
        # 点云：使用 Reliable QoS(1)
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

> **运行时动态调节**：只要启动时已在 `vision.yaml` 中开启 `debug_images: true`，即可在运行期通过 ROS 2 参数动态开关单路输出或调低帧率上限（不可超过启动时的 `debug_max_fps`），无需再次重启视觉服务：
> ```bash
> mantis-humble ros2 param set /mantis/mantis_vision_ros_adapter publish_points true
> mantis-humble ros2 param set /mantis/mantis_vision_ros_adapter debug_max_fps 5
> ```
> 可动态调节的布尔参数包括：`publish_color`、`publish_depth`、`publish_camera_info`、`publish_points`。若启动时未设置 `debug_images: true`，运行时强制开启会被拒绝。

### 4.4 向 MoveIt 注入动态避障障碍物

如需在保持整机控制服务的同时让机械臂避开桌面夹具、机身附件或临时障碍物，可调用 `/mantis/apply_planning_scene`（`moveit_msgs/srv/ApplyPlanningScene`），以 `scene.is_diff: true` 增量添加或移除碰撞体。

以下示例在 `mantis_base_link` 基座系 `(0.35, 0.20, 0.08)` m 处添加一个 `0.10 × 0.20 × 0.15 m` 的长方体障碍物。其中 `SolidPrimitive.type: 1` 表示 `BOX`；`CollisionObject.operation` 在 ROS 2 Humble YAML 命令行中为单字节 `byte` 字段，需写成 YAML 二进制格式 `!!binary AA==`（`0x00 ADD`）或 `!!binary AQ==`（`0x01 REMOVE`），且外层使用单引号避免 Bash 展开 `!!`：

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

调试结束后移除该障碍物（`operation: !!binary AQ==` 表示 `REMOVE`）：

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

添加或移除后，可通过 `get_planning_scene` 按对象 ID 回读确认（`components: 8` 对应 `WORLD_OBJECT_NAMES`）：

```bash
mantis-humble ros2 service call /mantis/get_planning_scene moveit_msgs/srv/GetPlanningScene "{components: {components: 8}}"
```

> 提醒：写入规划场景会直接作用于共用的产品规划器与 Servo 避障降速逻辑；添加后应确认障碍物未与机械臂当前姿态重叠，调试结束及时移除。

---

## 5. 深度开发：开源底层栈架构与硬件接管

本章梳理 Lite3-XH Mantis 三个开源仓库（[mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)、[mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)、[mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)）的功能分工、依赖关系与选型路径，并说明如何释放整机服务以接管底层控制或相机硬件。各仓库的完整编译步骤与详细 API 说明维护在各自仓库中；在已安装 `tnca-mantis` 的主机上，也可直接从 `/opt/tnca-mantis/share/release/mantis-public-source-<版本号>.tar.xz` 找到对应版本的源码与文档。

### 5.1 开源仓库架构：职责、依赖与选型

三个开源仓库自上而下构成机械臂本体的完整底层控制栈，各层通过固定协议向下依赖，并包含两个可脱离硬件离线使用的独立模块：

```text
[1] mantis-ros2（上位机 · ROS 2 Humble）
    ├── 在线控制：ros2_control 硬件接口、MoveIt 2 规划、MoveIt Servo 实时伺服
    └── 独立离线：mantis_description（URDF / Xacro 与网格，可脱离硬件用于预览与仿真）
         │
         │  本地 UDS（Protobuf IPC）+ libmantis_kinematics（C ABI）
         ▼
[2] mantis-sdk（上位机 · Linux，不依赖 ROS）
    ├── 在线设备：mantis-hardwared 串口守护、C++ 客户端库（mantis::device，含 mantis/protocol.hpp）、mantisctl 工具
    └── 独立离线：mantis::kinematics（解析正逆解 C ABI / Rust）
         │
         │  独占 USB 串口（115200 8N1 · JSON-v1）
         ▼
[3] mantis-firmware（机械臂驱动板 · ESP32-WROOM-32）
    └── 硬件执行：5 颗总线舵机驱动、上电自检与故障锁存、力矩/PID/SmartGrip、串口与可选板载 HTTP
```

> 范围说明：上述三个开源仓库负责**机械臂本体**的模型、运动学、控制栈与固件；腕部深度相机由主机上的视觉服务独立持有，如需改用厂商 SDK 直连相机，按 [5.2 节](#52-在整机主机上释放与恢复资源) 释放相机即可。

#### 三个仓库的区别与选型对照

| 维度 | [mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2) | [mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk) | [mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware) |
| --- | --- | --- | --- |
| **运行位置与环境** | 上位机（依赖 ROS 2 Humble） | 上位机（标准 Linux，不依赖 ROS） | 驱动板（ESP32-WROOM-32 嵌入式环境） |
| **主要职责** | URDF / Xacro 模型、50 Hz `ros2_control` 控制栈、MoveIt 2 运动规划、MoveIt Servo 实时伺服 | 独占串口守护 `mantis-hardwared`（状态机、多读单写会话管理与温压流保护）、C++ 客户端库、`mantisctl` 工具、解析运动学与协议编解码 | 5 颗总线舵机驱动、4 逻辑关节映射、上电自检与故障锁存、力矩/PID/SmartGrip 夹持、串口与可选板载 HTTP 协议 |
| **向上提供的接口** | 标准 ROS 2 话题 / Action / Service 与参数化 URDF 模型 | 本地 UDS（`hardware.sock`）、C++ API（`mantis::Device`）、C ABI / Rust 运动学（`mantis::kinematics`） | `115200 8N1` 行分隔 JSON-v1 串口协议（及可选端口 `80` HTTP） |
| **向下依赖** | 运行控制栈时依赖 `mantis-sdk` 与 ROS 2 Humble；其中的 `mantis_description` 可完全离线使用 | 连接真机时依赖兼容 `json-v1` 的 `mantis-firmware`；其中的 `mantis::kinematics` 可完全离线使用 | 不依赖任何上位机软件，直接驱动舵机总线与板载 OLED / 电源监测 |
| **适用场景** | 载体 URDF 集成与仿真、自定义 MoveIt 规划、直接接管轨迹或 Servo 控制 | 脱离 ROS 用 C++ 直控关节、本机状态监控与维护、离线验算正逆解 | 串口直连调试、离线刷写固件、新增夹爪配置或修改底层保护策略 |

#### 三个仓库之间的配合关系

1. **硬件配置与运行期校验**：整机部署的 `/etc/tnca-mantis/hardware.yaml` 仅接受产品字段：`schema_version`、`link3`、`link3_insertion_mm`、`gripper`、`camera`、`startup_ready_pose_enabled`，以及可选的 `ready_pose`、`stow_pose`。`simulation` 字段仅用于脱离整机的开源仿真配置，写入产品配置会被配置读取器拒绝。运行期由 `mantis-hardwared` 向 `mantis-firmware` 校验协议版本（`json-v1`）、关节映射（`mantis-urdf-v1`）与夹爪型号，并由 ROS 硬件插件核对构型与设备状态，不一致时进入未就绪或故障态。
2. **解析运动学同源**：`mantis-ros2` 的 MoveIt 运动学插件（`mantis_kinematics_plugin`）直接封装 `mantis-sdk` 的 `libmantis_kinematics`，确保 URDF 模型、MoveIt 规划与独立 C++ / Rust 正逆解结果一致。
3. **控制权逐层独占**：USB 串口同一时刻仅允许一个进程独占（整机运行时由 `mantis-hardwared` 持有）；`mantis-hardwared` 允许多个本机客户端并发只读，但同一时刻仅允许一个写会话（整机运行时由 ROS 控制栈持有）；ROS 控制栈之上则由产品控制网关统一调度。因此**接管越底层的接口，需要停止的整机服务越多**。

### 5.2 在整机主机上释放与恢复资源

执行任何停服务操作前，请先确保机械臂已停稳在安全位置：

| 要接管的能力 | 需要执行的停服务命令 | 释放的资源与影响说明 |
| --- | --- | --- |
| 离线预览/导出 URDF、离线运动学验算，或 `mantisctl` 只读查询 | **无需停止任何服务** | 与整机服务完全共存 |
| 接管 `mantis-ros2` 控制器（复用整机 ROS 控制栈发轨迹/夹爪/Servo） | `sudo systemctl stop mantis-control-gateway.service` | 停止产品任务调度，保留 ROS 2 控制栈、串口守护与视觉；停止后 Web 控制将显示未连接 |
| 接管 `mantis-sdk` 写入（C++ `mantis::Device::acquire()` 或 `mantisctl` 维护命令） | `sudo systemctl stop mantis-control-gateway.service mantis-control-core.service` | 释放 `mantis-hardwared` 的独占写会话，保留 `mantis-hardwared.service` 持有串口 |
| 接管 `mantis-firmware` 串口（直连 `/dev/ttyUSB*` 或刷写固件），或自建全套开源控制栈 | `sudo systemctl stop tnca-mantis.target` | 停止全部整机服务，彻底释放串口（`flock` + `TIOCEXCL`）与相机 |
| 使用 Orbbec / RealSense SDK 或厂商 ROS 驱动直接采集腕部相机 | `sudo systemctl stop mantis-vision.service` | 释放 USB 深度相机独占锁；期间原厂 WebRTC 视频与点选定位失去数据源 |

**调试结束后恢复出厂整机服务**：

```bash
sudo systemctl start tnca-mantis.target
```

> 提醒：仅关闭浏览器网页、进入产品维护会话或将臂轨迹控制器切为 `inactive`，均**不会**释放 `mantis-hardwared` 的独占写会话；仅关闭网页或停止视频分发服务也**不会**释放 USB 相机。

### 5.3 ROS 2 模型与控制栈（`mantis-ros2`）

开源仓库：[mantis-ros2](https://github.com/TNCA-Robotics/mantis-ros2)

#### 仓内功能包分工

`mantis-ros2` 包含 6 个 ROS 2 Humble 功能包，按由底向上的职责分为三组：

- **模型层**：
  - `mantis_description`：参数化 URDF / Xacro、可视化与碰撞网格、独立 RViz 预览。
- **硬件与基础控制层**：
  - `mantis_hardware_interface`：对接 `mantis-hardwared` 的 `ros2_control` 硬件插件、实测状态广播，以及常驻 `mantis_hardware_monitor` 硬件监控与软重启节点；
  - `mantis_bringup`：50 Hz 控制器加载与启动入口 `control.launch.py`。
- **规划与实时伺服层**：
  - `mantis_kinematics_plugin`：封装 `libmantis_kinematics` 的 MoveIt 插件；
  - `mantis_moveit_config`：动态 SRDF / OMPL 规划配置 `moveit.launch.py`；
  - `mantis_servo`：MoveIt Servo 2.5 + Ruckig 50 Hz 参考伺服 `servo.launch.py` 与键盘遥操作脚本。

#### 离线复用 URDF 与 Xacro 模型（`mantis_description`）

以下模型预览、载体挂载与静态 URDF 导出均**无需连接设备或停止整机服务**。主入口为 `src/mantis_description/urdf/mantis.urdf.xacro`（独立模型）与 `mantis_macro.xacro`（可复用宏 `load_mantis`），核心参数如下：

| Xacro 参数 | 默认值 | 可选值与说明 |
| --- | --- | --- |
| `prefix` | `mantis_` | 机械臂自身连杆与关节名称前缀（独立 URDF 的根连杆固定为 `world`，嵌入其他 URDF 时沿用父连杆名） |
| `link3` | `200` | 第三连杆名义长度（mm），支持 `200` 或 `140` |
| `link3_insertion_mm` | `0.0` | 单机碳管插入量（mm），模型按 `link3 - link3_insertion_mm` 自动计算有效长度、质心与 `tool_0` 偏移 |
| `gripper` | `gripper_a` | 末端夹爪模型：`gripper_a`（含平行四连杆 `mimic` 关节）或 `legacy_gripper` |
| `camera` | `orbbec_astra_stereo_s_u3` | 腕部深度相机模型：`orbbec_astra_stereo_s_u3`、`realsense_d405` 或 `none`（仅显示臂与夹爪） |
| `ros2_control` | `false` | 独立预览或仿真导出时保持 `false`；接入真机控制栈时由 `control.launch.py` 置为 `true` |

常见离线用法：

1. **在 RViz 中离线预览模型与关节活动范围**：须在安装了 `rviz2`、`joint_state_publisher_gui` 与 `mantis_description` 的完整 ROS 2 Humble 开发机环境中执行；机载 `mantis-humble` 运行时未打包 RViz 预览组件：

   ```bash
   # 如与真机处于同一网段，请显式使用独立 ROS_DOMAIN_ID 避免发布同名 /tf
   ROS_DOMAIN_ID=72 ros2 launch mantis_description display.launch.py \
     link3:=200 gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3
   ```

2. **将机械臂挂载到自有机器人（如机器狗整机）URDF 中**：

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

3. **导出纯静态 `.urdf`（用于 Gazebo / Isaac Sim / MuJoCo / Pinocchio 等仿真或算法库）**：

   ```bash
   # 在完整 ROS 2 开发机环境中：
   xacro "$(ros2 pkg prefix mantis_description)/share/mantis_description/urdf/mantis.urdf.xacro" \
     prefix:=mantis_ link3:=200 link3_insertion_mm:=0.0 \
     gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3 ros2_control:=false \
     > mantis.urdf

   # 或直接在已安装 tnca-mantis 的控制主机上展开：
   mantis-humble xacro /opt/tnca-mantis/ros/humble/share/mantis_description/urdf/mantis.urdf.xacro \
     prefix:=mantis_ link3:=200 link3_insertion_mm:=0.0 \
     gripper:=gripper_a camera:=orbbec_astra_stereo_s_u3 ros2_control:=false \
     > mantis.urdf
   ```

   > 导出给非 ROS 仿真器使用时，需将 `mantis.urdf` 中的 `package://mantis_description/meshes/...` 替换为本地相对或绝对路径，并连同 `meshes/` 目录一起拷贝。另注：机载包装命令 `mantis-humble` 会先读取 `/etc/tnca-mantis/runtime.env`（默认 `ROS_DOMAIN_ID=42`），如需在单条命令中临时使用其他 Domain，可通过 `mantis-humble env ROS_DOMAIN_ID=72 <命令>` 覆盖。

4. **更换自研末端执行器或相机支架**：更换夹爪时以 `${prefix}tool_0` 为 `parent` 连杆并重新定义 `${prefix}tcp`；调整腕部相机支架时，Gripper-A 构型提供 `${prefix}camera_bracket_mount_link` 作为安装基准，改动安装位姿后需同步更新手眼标定与 URDF 偏移。

#### 接管整机 ROS 2 控制栈

按 [5.2 节](#52-在整机主机上释放与恢复资源) 停止 `mantis-control-gateway.service` 后，即可直接向正在运行的整机 ROS 2 控制栈下发指令（以下相对名称均位于 `/mantis/` 命名空间下）：

| 类别 | 相对名称 | 类型与使用要点 |
| --- | --- | --- |
| 臂轨迹执行 | `arm_trajectory_controller/follow_joint_trajectory` | `control_msgs/action/FollowJointTrajectory`；须包含 3 个臂部关节 |
| 夹爪执行与限速 | `gripper_controller/gripper_cmd`<br>`gripper_speed_limit` | `GripperCommand`（逻辑关节角 rad）；`Float64` 限幅 `[0, 2]` rad/s |
| MoveIt 规划执行 | `move_action`、`execute_trajectory` | `MoveGroup`、`ExecuteTrajectory`；规划组 `mantis_arm` / `mantis_gripper`，命名姿态 `ready`（`[0, 0, 2.356]`）、`stow`（`[0, -1.5, 3.07]`）、`closed`（`0`）、`open`（`2.0`，`legacy_gripper` 为 `1.5`） |
| Servo 启停与输入 | `servo_reference/enable`、`servo_reference/stop`<br>`servo_reference/delta_twist_cmds`<br>`servo_reference/delta_joint_cmds` | `SetBool` / `Trigger`（`stop` 仅制动并保留 Servo，`enable(false)` 切回轨迹控制器）；`TwistStamped` 仅传线速度（角速度为 0）；`JointJog` 按 `J1, J2, J3` 填**角速度 `velocities`（rad/s）** 且 **`displacements` 必须为空**（与 Web `joint_delta` 不同） |
| Servo 参考输出 | `servo_reference/reference_tcp`、`servo_reference/reference`、`servo_reference/status` | 前两者为**参考指令值**，实测关节状态仍须从 `joint_state_broadcaster/joint_states` 读取 |
| 控制器切换 | `controller_manager/list_controllers`、`controller_manager/switch_controller` | `arm_trajectory_controller` 与 `arm_servo_controller` 互斥激活 |

接管后快速验证命令：

```bash
# 1. 在机载主机只读核验夹爪 Action 端点与话题（机载精简 CLI 未内置 ros2 action 子命令）
mantis-humble ros2 node info /mantis/gripper_controller

# 2. 在机载主机启用 / 关闭 Servo 实时伺服模式
mantis-humble ros2 service call /mantis/servo_reference/enable std_srvs/srv/SetBool "{data: true}"
mantis-humble ros2 service call /mantis/servo_reference/enable std_srvs/srv/SetBool "{data: false}"

# 3. 在含 ros2action 的完整 ROS 2 Humble 开发机环境中，可直接通过 CLI 发送夹爪 Action 目标：
# ros2 action send_goal /mantis/gripper_controller/gripper_cmd \
#   control_msgs/action/GripperCommand "{command: {position: 1.2, max_effort: 0.0}}"
```

> 注意：复用整机控制栈时，外部节点直接连上述接口即可，不要在 `mantis-control-core.service` 运行期间直接启动默认的 `moveit.launch.py` 或 `servo.launch.py`；两者默认 `start_control:=true`，会引发硬件写会话冲突。如需独立编译、无硬件仿真（`fake_firmware.py`）、运行键盘遥操作（`scripts/servo_keyboard_teleop.py`）或查阅完整 Launch 参数，请参阅 [mantis-ros2 README](https://github.com/TNCA-Robotics/mantis-ros2/blob/main/README.md)。

### 5.4 C++ SDK、串口守护与解析运动学（`mantis-sdk`）

开源仓库：[mantis-sdk](https://github.com/TNCA-Robotics/mantis-sdk)

#### 仓内模块与机载路径

`mantis-sdk` 包含串口守护进程 `mantis-hardwared`（UDS Protobuf IPC）、C++ 设备客户端库（CMake 目标 `mantis::device`，内置 `mantis::protocol` 协议编解码命名空间）、命令行工具 `mantisctl`，以及可独立链接的离线解析运动学库（CMake 目标 `mantis::kinematics`，C ABI v1 / Rust）。

在已安装 `tnca-mantis` 的主机上需要注意三点：

- **构建环境**：机载 `tnca-mantis` 仅包含运行时文件，不含 C++ 头文件与 CMake 配置。外部 C++ 项目请基于 `mantis-sdk` 源码或 `/opt/tnca-mantis/share/release/mantis-public-source-<版本号>.tar.xz` 自行编译安装，按需链接 `mantis::device` 或独立的 `mantis::kinematics`；使用协议编解码时包含 `<mantis/protocol.hpp>` 并链接 `mantis::device`。
- **本机通信与工具路径**：串口守护默认监听 `/run/tnca-mantis/hardware.sock`，采用同 UID 校验，须使用运行服务的同一系统用户连接（如 `ysc`）。`mantisctl` 位于 `/opt/tnca-mantis/bin/mantisctl`，也可先执行 `source /opt/tnca-mantis/setup.bash` 加入 `PATH`。IPC 协议定义位于 `/opt/tnca-mantis/share/release/interfaces/mantis-sdk/hardware.proto`。
- **离线运动学注意项**：`mantis::kinematics` 求解的是 `base_link → tool_0`，与末端 `tcp` 之间存在夹具固定偏置。若设备配置了非零 `link3_insertion_mm`，务必调用 `*_with_insertion` 接口。

#### 只读共存与写入接管

- **只读与离线能力**：无需停服务，支持多客户端并发订阅实测状态（最高 `100 Hz`），可直接运行：

  ```bash
  /opt/tnca-mantis/bin/mantisctl status
  /opt/tnca-mantis/bin/mantisctl watch 10
  ```

- **写入接管**：须先按 [5.2 节](#52-在整机主机上释放与恢复资源) 停止 `mantis-control-gateway.service` 与 `mantis-control-core.service`。通过 `acquire()` 申请独占写会话，模式可选 `TRAJECTORY` / `SERVO` / `MAINTENANCE`，TTL 范围 `100–5000 ms`。`write()` 为非阻塞覆盖写入（仅保留最新一条目标），且不会自动续期；实际控制循环中须先确认初始反馈有效、按周期调用 `keep_alive()`，`deadline_mono_ns` 使用主机单调时钟 `mantis::monotonic_ns()`，并通过 `state().sent_sequence()`、`last_write_result()` 及关节状态反馈确认目标已发出并到位，再执行 `hold()` 与 `release()`。以下为基本调用顺序示意，完整可编译控制循环见仓库 `examples/control/mantis_ctrl_gripper.cpp`：

  ```cpp
  #include <mantis/device.hpp>

  auto dev = mantis::Device::open();  // 默认连接 /run/tnca-mantis/hardware.sock
  dev.acquire("custom-client", mantis::ipc::TRAJECTORY, 1000);
  // 控制循环中周期续期、下发 [J1, J2, J3, gripper]（rad），并结合 state().sent_sequence() 与关节反馈确认到位
  dev.keep_alive();
  dev.write({0.0, 0.0, 2.5, 0.5}, mantis::monotonic_ns() + 200'000'000ULL, 400, 20);
  // ... 等待目标发送并到达 ...
  dev.hold();
  dev.release();
  ```

- **`mantisctl` 维护命令限制**：`stop`、`reset`、`torque`、`profile`、`maintenance` 均会申请 `MAINTENANCE` 会话，须先释放硬件写会话（不能跨所有者抢停）；`maintenance 'JSON'` 仅支持白名单内的维护指令，不支持直接发固件运动命令。`mantisctl reboot` 则直接调用受控软重启通道（固件 `T600`），空闲静止或故障锁存态无需维护会话即可触发。

> 完整构建选项、CMake `find_package(mantis)` 集成、`hardwared.yaml` 保护阈值、`fake_firmware.py` 无硬件仿真以及 32 个分类示例，请参阅 [mantis-sdk README](https://github.com/TNCA-Robotics/mantis-sdk/blob/main/README.md) 与 [examples/README.md](https://github.com/TNCA-Robotics/mantis-sdk/blob/main/examples/README.md)。

### 5.5 ESP32 驱动板固件与串口协议（`mantis-firmware`）

开源仓库：[mantis-firmware](https://github.com/TNCA-Robotics/mantis-firmware)

#### 串口直连与常用报文

先按 [5.2 节](#52-在整机主机上释放与恢复资源) 执行 `sudo systemctl stop tnca-mantis.target` 释放串口，再以 **`115200` 波特率、`8N1`** 打开串口。每条指令为单行 JSON（以 `\n` 或 `\r\n` 结尾，单帧 ≤ `768` 字节，嵌套 ≤ `6` 层）。最常用的 4 条指令如下：

```json
// 查询固件版本、协议、限位、夹爪型号与上电状态
{"T":606}

// 读取高频精简实测关节状态（返回 T1051）
{"T":105}

// 四关节弧度目标运动（单位 rad；成功时串口静默，失败才返回错误 JSON）
{"T":102,"base":0.0,"shoulder":0.0,"elbow":2.356,"hand":0.5,"spd":600,"acc":20}

// 紧急停止并保持当前位置（解除停止状态发送 {"T":999}）
{"T":0}
```

此外，协议还提供以下常用指令类别，完整字段与返回值详见 [docs/PROTOCOL.md](https://github.com/TNCA-Robotics/mantis-firmware/blob/main/docs/PROTOCOL.md)：
- 诊断与运动：完整诊断 `T104`、单轴/角度/点动控制 `T101` / `T106` / `T121`–`T123`；
- 力矩、PID 与舵机维护：力矩与 PID 调整 `T107` / `T108` / `T109` / `T112` / `T210` / `T503`，舵机 ID 修改 `T501`、中位校准 `T502`、信息读取 `T506`，以及仅限串口调试的工厂单舵机原始运动 `T504`；
- 本地任务与系统配置：LittleFS 存储管理 `T200`–`T208` / `T220`–`T231` / `T601`–`T603`、任务内延时 `T111`、运行与停止 `T241`–`T243`，夹爪选型与主机握手 `T607` / `T608`，以及可选板载网络与系统配置 `T401`–`T410` / `T600` / `T604` / `T605`（其中 `T605` 周期快速状态返回 `T:1051` 帧）。

#### 直连串口注意事项

1. **高频运动成功静默**：`T101`/`T102`/`T106`/`T121`/`T122`/`T123` 在串口执行成功时**不回包**，仅失败时返回错误 JSON；`T1051` 成功帧不含 `ok`/`code` 字段；串口还会穿插异步启动与故障事件，客户端解析器须按 `T` / `event` 字段分发。
2. **5 舵机到 4 逻辑关节映射**：肩部为物理 ID `12`/`13` 反向并联双舵机；`spd=0` 为舵机原生速度参数，**切勿**将 `spd=0` 当作停止指令（停止请发 `T0`）。
3. **上电自检与主机握手**：接管运动前须通过 `T606` 与 `T104` 核对 `startup=2`、开机任务结束及 `host_init_pending=false`；发送 `T608` 仅清除 RAM 初始化标志，不代表机械臂已移动到位。上电时请保持驱动板拨动开关处于 `ON` 且 12V 供电早于或与 USB 控制线同时接通；若上电等待 12V 超过 15 s、运行期 12V 断电或总线/舵机异常导致自检失败，固件会分别锁存 `wait 12v`、`power lost` 或对应 `startup=3` 故障，排除硬件问题后可通过 `T600` 软重启或重新上电恢复。
4. **可选板载 Wi-Fi / HTTP（端口 80）**：出厂默认全部关闭，启用后通过 `T409` 与串口控制权严格互斥；HTTP `POST /command` 仅支持 HTTP/1.1 且须带明确 `Content-Length`（不支持 chunked），逻辑报错仍可能返回 HTTP 200，须解析 JSON 中的 `ok`/`code`。

#### 离线升级驱动板固件

安装或升级上位机软件包 `tnca-mantis` **不会更改驱动板固件**。如需升级固件，请从 [mantis-firmware Releases](https://github.com/TNCA-Robotics/mantis-firmware/releases) 下载对应版本的 Linux 离线升级包，解压后按包内 `使用说明.md` 运行 `./flash.sh`。交互向导会自动协助暂停与恢复服务；也可在停用 `tnca-mantis.target` 后以非交互参数执行：

```bash
./flash.sh --check
./flash.sh --port /dev/ttyUSB0 --mode update
```

> 完整固件构建环境（Arduino IDE）、板载调试页定制、离线包制作与硬件验收规范，请参阅 [mantis-firmware README](https://github.com/TNCA-Robotics/mantis-firmware/blob/main/README.md)。

---

## 6. 调试安全规范与常见问题

### 6.1 联调安全与操作规范

#### 机身与物理安全

- **严禁在机器狗运动过程中驱动机械臂**：机器狗执行起立、趴下、原地转向、行走或机身姿态调整前，必须先将机械臂收回至安全位置并确认完全停稳；机器狗运动期间不得下发任何机械臂指令，待其彻底静止稳定后再恢复操作。
- **清空工作空间并保持停机可控**：真机调试前清空机械臂工作范围内的障碍物与易损物品。始终保留可快速停止当前活动的控制入口：自动任务可通过 `POST /api/v1/stop` 或 `POST /tasks/{id}/cancel` 停止，手动点动由所属 WebSocket 发送 `MANUAL` 停止；同时确保 12V 供电可随时物理断开。
- **遵循正确的上电顺序**：确认驱动板供电拨动开关处于 `ON`，并建议确保 12V 舵机供电早于或与 USB 控制线同时接通；若因缺少 12V 供电、运行期断电或总线/舵机异常导致故障锁存，先排除实际问题并清空机械臂周围障碍物，再通过 `POST /api/v1/device/reboot`、`/mantis/hardware_monitor/reboot`、`mantisctl reboot` 软重启或整机断电重启恢复。

#### 程序联调与控制权规范

- **低速起步、平缓过渡**：新代码首次真机联调时，位姿/点动将 `speed_scale` 控制在 `0.2`–`0.3`；规划多点轨迹时核对相邻路点间距并拉长 `time_from_start_ns`，避免位姿大幅跳变（轨迹接口不接受 `speed_scale`）。
- **下发前校验状态与能力**：提交任务前先确认 `system_state.readiness == "READY"`、`actual_joints.valid == true`，以及对应能力项的 `supported` 和 `available` 均为 `true`。
- **避免双控制源并存**：保持整机服务运行时，统一经 HTTP / WebSocket 或 gRPC 发起控制，不要同时向底层 ROS 控制器或串口写入指令；接管底层栈或硬件前先按 [5.2 节](#52-在整机主机上释放与恢复资源) 停用对应服务，调试结束后及时恢复 `tnca-mantis.target` 并清理向 MoveIt 注入的临时障碍物。

### 6.2 常见问题排查

#### HTTP / WebSocket 与自定义前端

| 常见现象 / 错误码 | 常见原因 | 处理方法 |
| --- | --- | --- |
| 连接 `/api/v1/ws` 返回 `403 ORIGIN_REJECTED` | 请求缺失 `Origin` 或与 `Host` 不一致 | 自定义前端按 [3.1 节](#31-同源校验与反向代理要求) 配置同源反向代理（保留原始 `Host` 与 `Origin`）；非浏览器脚本在 WS 握手头显式加入 `Origin: http://<主机IP>:8080` |
| 调控制或视频 `POST` 返回 `403 CONNECTION_REQUIRED` | 未先建立 WS 或请求头缺失 `X-Mantis-Connection` | 先连接 `/api/v1/ws` 取得 `connection.ready.connection_id`，在请求头附带该值并保持 WS 在线 |
| 控制接口返回 `409 BUSY` | 原厂网页或其他客户端正占用点动、任务或维护会话 | 等待原活动结束；自动任务可通过 `/tasks/{id}/cancel` 或 `POST /api/v1/stop` 停止，维护会话通过 `maintenance/end` 或 `MAINTENANCE` 停止，正常手动点动须由原控制端在其所属 WS 上停止 |
| `POST /tasks/trajectory` 返回 `501 UNSUPPORTED` | 请求体传入了 `speed_scale` | 删除 `speed_scale`，通过各路点的 `time_from_start_ns` 控制运动速度 |
| `POST /tasks/pose` 返回 `400 INVALID_ARGUMENT` 或规划失败 | 传入了非单位四元数 `orientation`、带姿态时未提供正值 `orientation_tolerance_rad`，或目标姿态超出 3 自由度臂可达范围 | 仅需空间点位时直接省略 `orientation`；需约束姿态时从 `/mantis/compute_fk` 或 `mantis_tcp` TF 获取可达的单位四元数并设置正值 `orientation_tolerance_rad`，或改用 `POST /tasks/trajectory` |
| 传入 `frame_sequence` / `seq` 报 `INVALID_ARGUMENT` | 数值超出 JavaScript 安全整数范围或类型错误 | 全部 `uint64` 字段统一按十进制字符串传递（如 `"1042"`） |
| 创建视频会话报 `NOT_READY` 或超出上限 | 相机源刚重启尚无有效编码帧，或已占满默认 8 路轨道会话 | 等待源状态就绪后重试；每路画面占 1 个会话，页面切走或重连前及时 `DELETE` 旧会话 |
| 点选定位失败或确认抓取超时 | 点选点深度无效（反光/过近/遮挡），或超过缓存时效（点选 1 s / 首次定位 2 s / 预览抓取 60 s） | 避开反光或盲区重新点选；超窗或服务重启后基于新画面重新发起 `locate-pixel` |

#### ROS 2 与相机数据

| 常见现象 / 错误码 | 常见原因 | 处理方法 |
| --- | --- | --- |
| ROS 订阅 `/joint_states` 无数据 | 整机默认不在根命名空间发布 `/joint_states` | 改订 `/mantis/joint_state_broadcaster/joint_states`，并确认 `ROS_DOMAIN_ID=42` |
| 电脑连 Lite3 Wi-Fi 跑 `ros2 topic list` 为空 | 机器狗 Wi-Fi（`192.168.2.0/24`）与控制主机（`192.168.1.103`）跨子网，DDS 默认组播无法穿透 | 直接在控制主机本机运行节点，或将外部主机接入 `192.168.1.0/24` 网段（跨网段需配置 CycloneDDS 单播 peer） |
| ROS 订阅不到相机图像或点云 | `vision.yaml` 默认 `adapter.debug_images: false`，或订阅端 QoS 不匹配 | 按 [4.3 节](#43-开启相机-rgb对齐米制深度与点云广播) 开启 `debug_images` 并重启 `mantis-vision.service`；图像/内参用 `SensorDataQoS`（Best Effort），点云用 Reliable |

#### 底层接管与硬件配置

| 常见现象 / 错误码 | 常见原因 | 处理方法 |
| --- | --- | --- |
| C++ SDK `acquire()` 失败或串口打开报占用 | `mantis-control-core` 仍持有写会话，或 `mantis-hardwared` 仍独占串口 | 按 [5.2 节](#52-在整机主机上释放与恢复资源) 停止对应服务，并确认当前用户 UID 与服务用户一致 |
| 驱动板停留 `startup: 3` 或报舵机离线/电压异常 | 驱动板供电开关处于 `OFF`、等待 12V 超时（`wait 12v`）、运行期 12V 断电（`power lost`）或总线/舵机异常导致故障锁存 | 确认开关拨至 `ON`、12V 供电正常并排除舵机/总线故障后，清空障碍物并调用 `POST /api/v1/device/reboot`、`mantisctl reboot` 软重启，或将机器狗整机断电重启 |
| 切换 `legacy_gripper` 后产品点选抓取不可用 | 当前产品抓取配置仅针对标配 `gripper_a` 启用 | 产品一键抓取需配备 `gripper_a`；使用 `legacy_gripper` 时可通过 HTTP 关节/位姿接口或 ROS 底层控制 |
| 使用 Intel RealSense D405 提示插件缺失 | 当前 `1.2.0` 标准出厂包内置奥比中光（Orbbec）相机驱动，未预装 RealSense D405 插件 | 标配奥比中光相机开箱即用；RealSense D405 支持将在后续版本更新 |

---

## 附录 A：产品控制 gRPC 接口（可选）

非浏览器程序（C++ / Python / Go 等）如需跳过 HTTP / JSON，直接通过 gRPC 调用产品控制接口，可接入产品控制 gRPC 服务。该接口与第 2 章 HTTP / WebSocket 共享同一套状态机、单活动互斥规则及错误码。

### A.1 连接地址与代码生成

- **服务全名**：`mantis.control.v1.ControlGateway`
- **随包 `.proto` 文件**：`/opt/tnca-mantis/share/release/interfaces/mantis-ros2-app/mantis/control/v1/gateway.proto`
- **默认监听地址**：本机 Unix Domain Socket `unix:///run/tnca-mantis/control.sock`。目录权限为 `0700`、socket 为 `0600`，须使用与整机服务相同的系统用户访问（如 `ysc`）。
- **可选局域网 TCP 监听**：如需跨主机调用，在 `/etc/tnca-mantis/services.yaml` 中设置 `gateway_tcp_address`（如 `"0.0.0.0:50051"`）并执行 `sudo systemctl restart mantis-control-gateway.service`，UDS 与 TCP 可同时监听。

> **安全警示**：可选 TCP 端口使用明文连接（insecure credentials），**无内置 TLS 加密与身份鉴权**，仅可在物理隔离的受控内网或配合 VPN / 隧道启用，严禁直接暴露至公网或不可信网络。

以 Python 为例生成客户端代码，需先安装 `grpcio` 与 `grpcio-tools`，且 `-I` 需指向 `interfaces/mantis-ros2-app` 根目录：

```bash
python3 -m grpc_tools.protoc \
  -I /opt/tnca-mantis/share/release/interfaces/mantis-ros2-app \
  --python_out=. --grpc_python_out=. \
  mantis/control/v1/gateway.proto
```

### A.2 RPC 接口清单

共 17 个 RPC，完整名称均以 `mantis.control.v1.ControlGateway/` 为前缀：

| 类别 | RPC 名称 | 调用类型 | 用途 |
| --- | --- | --- | --- |
| 状态与能力 | `GetSystemState`、`ListCapabilities` | Unary | 获取完整状态快照与各功能可用状态 |
| 状态流 | `WatchSystemState` | Server Stream | 基于 `boot_id` 与 `last_version` 订阅状态更新（慢客户端允许跳过中间版本） |
| 实时点动 | `Jog` | Bidirectional Stream | 在同一双向流中持续发送 `JogCommand` 及手动 `StopRequest` |
| 软件停止 | `Stop` | Unary | 执行 `AUTO` / `MAINTENANCE` / `GLOBAL` 停止；自动任务与维护会话可直接调用 `GLOBAL` 停止，正常 `READY + MANUAL` 点动由所属 `Jog` 流停止，跨流 `GLOBAL` 停止手动点动仅在恢复中或非 `READY` 时生效 |
| 任务执行 | `ExecutePose`、`ExecuteNamedPose`、`ExecuteTrajectory`、`ExecuteGripper`、`ExecuteGrasp` | Server Stream | 提交任务并流式观察进度与结束状态（关闭观察流不取消已提交任务） |
| 任务管理 | `GetTask`、`WatchTask`、`CancelTask` | Unary / Server Stream / Unary | 按 `task_id` 查询、续看与取消 |
| 视觉定位 | `LocatePixel` | Unary | 同帧像素三维定位（返回 `mantis_base_link` 基座系坐标与可执行预览） |
| 维护会话 | `BeginMaintenance`、`EndMaintenance` | Unary | 申请与释放产品维护会话 |
| 设备重启 | `RebootDevice` | Unary | 在空闲静止或故障锁存态触发机械臂控制器受控软重启（固件 `T600`） |

> 调用提醒：gRPC 传输层返回 `OK` 不代表业务成功，客户端仍须检查响应体中的 `error.code` 字段。

---

## 附录 B：开发者常用配置开关与随包资料

### B.1 `/etc/tnca-mantis/` 开发集成常用开关

修改配置前建议先运行 `sudo mantis-commission check-idle` 确认机械臂处于空闲状态。下表聚焦应用集成与二次开发相关开关；涉及硬件构型、开机归位、夹爪 TCP 抓取偏移（`grasp_profiles.yaml`）、视频码率/跨网段穿透及主机层保护阈值等整机运行配置，请参阅 [Mantis机械臂软件安装与使用说明.md](Mantis机械臂软件安装与使用说明.md) 附录 B 与附录 C。

| 配置文件 | 关键配置项 | 出厂默认值 | 用途与说明 | 生效方式 |
| --- | --- | --- | --- | --- |
| `runtime.env` | `MANTIS_INSTANCE_ID`<br>`ROS_DOMAIN_ID` | `mantis`<br>`42` | 实例前缀（匹配 `[a-z][a-z0-9_]{0,31}`）与 ROS 2 Domain ID（`0–232`）；多台机械臂同网部署或隔离测试栈时修改 | 先用 `sudo mantis-commission status` 与 `cat /etc/tnca-mantis/hardware.yaml` 读取当前配置，再执行 `sudo mantis-commission configure` 传入必填 `--link3`、`--gripper`、`--camera` 并附带 `--instance-id`、`--domain-id` 与 `--apply`；未传的插入量、开机姿态开关及 `ready_pose`/`stow_pose` 会自动沿用现值，勿仅手改 `runtime.env` |
| `services.yaml` | `web_listen`<br>`web_public_origin` | `"0.0.0.0:8080"`<br>`""` | 改为 `"127.0.0.1:8080"` 配合反代可屏蔽外部直访原厂页面；`web_public_origin` 用于指定单一自定义 WS 允许 Origin（不含 HTTP CORS） | `sudo systemctl restart mantis-web.service` |
| `services.yaml` | `gateway_tcp_address` | `""` | 可选产品 gRPC TCP 监听地址（默认关闭，仅受控内网开启） | `sudo systemctl restart mantis-control-gateway.service` |
| `services.yaml` | `ros_localhost_only` | `false` | 是否将 ROS 2 DDS 限制在本机回环 | `sudo systemctl restart tnca-mantis.target` |
| `vision.yaml` | `adapter.debug_images`<br>`adapter.debug_max_fps` | `false`<br>`5` | 是否开启 ROS 2 相机原始 RGB/对齐深度/内参/点云话题发布及帧率上限（允许范围 `1` 至 `camera.fps`，默认相机为 `30`） | `sudo systemctl restart mantis-vision.service` |

### B.2 随包开发资料与接口版本

- **随包资料目录**（`/opt/tnca-mantis/share/release/`）：
  - `components.txt`：整机软件及组件版本与许可证清单；
  - `mantis-public-source-<版本号>.tar.xz`：与当前安装包对应的 `mantis-firmware`、`mantis-sdk`、`mantis-ros2` 开源源码与文档归档；
  - `interfaces/`：设备本机 IPC（`mantis-sdk/hardware.proto`）与产品控制 gRPC（`mantis-ros2-app/mantis/control/v1/gateway.proto`）接口定义文件。
- **现场状态与配置 CLI（`mantis-commission`）**：
  - 只读检查：`status`、`discover`、`check-idle`、`check-hardware`；
  - 硬件与运行标识配置：`configure`。服务已停止时不加 `--apply` 也会直接写入配置文件；加 `--apply` 会在空闲检查通过后自动重启整机服务。必填 `--link3`、`--gripper`、`--camera`，未传的 `--link3-insertion-mm`、`--startup-ready-pose` 及 `ready_pose`、`stow_pose` 会自动沿用现有配置。
- **协议与接口版本约定（`v1.2.0`）**：

| 接口 / 组件 | 当前版本 / 标识 | 说明 |
| --- | --- | --- |
| 整机软件包 | `tnca-mantis` `1.2.0-ubuntu20.04`（ARM64） | Ubuntu 20.04 / ROS 2 Humble / CycloneDDS |
| 驱动板固件与串口协议 | `1.2.0` / `json-v1` / `mantis-urdf-v1` | `hardwared` 校验 Mantis `1.x`、`115200` 及必要能力集 |
| Web HTTP / WS 与产品 gRPC | `v1`（`/api/v1`、`mantis.control.v1`） | Web JSON 中 `uint64` 输出为十进制字符串，数字输入受 JS 安全整数上限限制；原生 gRPC 按 `.proto` 整型字段交互 |
| 运动学 C ABI | `v1`（`mantis_kinematics_abi_version`） | 含标准与 `_with_insertion` 两套接口 |
