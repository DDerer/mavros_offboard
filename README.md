# mavros_offboard

基于 MAVROS 的 PX4 无人机 OFFBOARD 控制包，支持任务状态机与 YOLO 视觉检测集成。

---

## 功能特性

- **OFFBOARD 模式控制**：通过 MAVROS 控制 PX4 飞控
- **任务状态机**：完整的 Robocup 任务流程
- **YOLO 集成**：调用 `ros2_yolos_cpp` 检测服务获取目标距离
- **安全机制**：检测到 STABILIZED 模式时自动停止控制

---

## 订阅话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/mavros/state` | `mavros_msgs/State` | 飞控状态 |
| `/mavros/local_position/pose` | `geometry_msgs/PoseStamped` | 当前位置 |

## 发布话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/mavros/setpoint_position/local` | `geometry_msgs/PoseStamped` | 目标位置 |

## 调用服务

| 服务 | 类型 | 说明 |
|------|------|------|
| `/mavros/cmd/arming` | `mavros_msgs/CommandBool` | 解锁 |
| `/mavros/set_mode` | `mavros_msgs/SetMode` | 切换飞行模式 |
| `/yolos_detector/detect` | `ros2_yolos_cpp/DetectImage` | 目标检测（获取距离） |

---

## 启动方式

### 基础 OFFBOARD 控制

```bash
ros2 launch mavros_offboard robocup_v1.launch.py
```

### 完整任务启动

需先启动 `ros2_yolos_cpp` 检测节点和 MAVROS：

```bash
# 1. 启动 MAVROS（根据实际 PX4 连接方式选择）

# USB 连接
ros2 launch mavros_offboard mavros.launch uri:=/dev/ttyUSB0:57600

# 或网络连接
ros2 launch mavros_offboard mavros.launch uri:=udp://:14540@192.168.1.1

# 2. 启动 YOLO 检测节点
ros2 launch ros2_yolos_cpp detector.launch.py

# 3. 启动任务控制
ros2 launch mavros_offboard robocup_v1.launch.py \
    param1:=0 \
    param2:=1 \
    param3:=1
```

---

## 任务状态机

`robocup_v1` 节点实现以下任务流程：

```
WAITING → STREAMING → ARMING → TAKEOFF → HOVERING1
    ↓
MOVE_TO_QRCODE → HOVERING2
    ↓
MOVE_TO_OBSTA → TURNING（绕障）
    ↓
MOVE_TO_POINT1 → MOVE_TO_POINT2 → DROP1 → PUT_1 → RISE1
    ↓
MOVE_TO_POINT3 → MOVE_TO_PICTURE1 → DROP2 → PUT_2 → RISE2
    ↓
MOVE_TO_PICTURE2 → DROP3 → PUT_3 → RISE3
    ↓
JUDGE1 → JUDGE2（坐标校准）
    ↓
MOVE_TO_DETECT → DETECT → WAITING_RESULT → ADJUST → PASSING_RING
    ↓
JUDGE3 → RETURN_HOME → HOVERING3 → LANDING → FINISHED
```

### 任务阶段说明

| 状态 | 说明 |
|------|------|
| `WAITING` | 等待连接 |
| `STREAMING` | 发送控制流预占位 |
| `ARMING` | 解锁并切换 OFFBOARD |
| `TAKEOFF` | 起飞到 1.4m |
| `HOVERING1/2/3` | 悬停等待 |
| `MOVE_TO_*` | 飞往各目标点 |
| `DROP*` | 下降至投放高度 0.7m |
| `PUT_*` | 投放物料（300g/150g） |
| `RISE*` | 上升回安全高度 1.4m |
| `JUDGE*` | 坐标校准 |
| `DETECT` | 调用 YOLO 检测服务 |
| `ADJUST` | 根据检测结果微调 |
| `PASSING_RING` | 穿环 |
| `RETURN_HOME` | 返航 |
| `LANDING` | 自动降落 |

---

## launch 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `param1` | int | 0 | 图片靶编号 1 |
| `param2` | int | 1 | 图片靶编号 2 |
| `param3` | int | 1 | 返航位置编号 |

---

## 安全机制

- 检测到飞控切换到 `STABILIZED` 模式时，自动停止所有控制
- 位置控制到达目标点判定误差为 0.1m
- 悬停超时后自动进入下一阶段

---

## 依赖

- ROS 2 Humble/Jazzy
- MAVROS (`apt install ros-${ROS_DISTRO}-mavros-*`)
- PX4 Firmware
- ros2_yolos_cpp