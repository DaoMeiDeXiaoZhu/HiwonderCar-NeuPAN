# HiwonderCar-NeuPAN · 幻尔小车室内导航

<p align="center">
  <a href="https://github.com/user-attachments/assets/dabe0751-7034-4145-9969-ccab9f4f0ee1"><img src="docs/neupan.webp" width="800" alt="幻尔 MentorPi 实车画面与 RViz 同屏展示，从激光建图到室内导航"></a>
</p>

<p align="center"><a href="https://github.com/user-attachments/assets/dabe0751-7034-4145-9969-ccab9f4f0ee1">观看原视频 · 2 分 45 秒 · 30 fps · 含声音</a></p>

在幻尔 MentorPi 麦轮小车上，用 ROS 2 Humble 和 `slam_toolbox` 建立室内地图，再让 NeuPAN 根据激光扫描和目标位置规划运动。演示将实车画面与 RViz 放在一起，方便对照小车转向、障碍物位置和地图变化。

## 从激光扫描到速度指令

| 环节 | 数据流 | 代码入口 |
|---|---|---|
| 雷达处理 | 接收 `/scan_raw`，处理无效距离值，默认以 10 Hz 发布 `/scan` | [过滤节点](nodes/lidar.py) · [参数](nodes/lidar.yaml) |
| 建图与定位 | 建图时保存栅格和位姿图，导航时载入位姿图并在已有地图中定位 | [建图启动文件](launch/slam_mapping.launch.py) · [地图目录](maps/laboratory_map/) |
| 坐标变换 | 将地图、里程计、底盘和雷达坐标系连接起来 | [TF 发布节点](nodes/tf_publisher.py) · [坐标系配置](config/frames.yaml) |
| 目标导航 | 在 RViz 设置目标，NeuPAN 输出的 `/neupan_cmd_vel` 被重映射到 `/cmd_vel` | [导航启动文件](launch/neupan_navigation.launch.py) · [RViz 配置](rviz/neupan_navigation.rviz) |

## 首次运行前

本仓库提供 MentorPi 的 ROS 2 启动文件、雷达处理、坐标变换、机器人模型和实验室地图。以下命令从仓库根目录执行。

1. **系统环境**　准备 ROS 2 Humble、`slam_toolbox`、RViz 2、Xacro、`teleop_twist_keyboard` 和底盘、雷达驱动。确认能收到 `/scan_raw` 和 `/odom`。
2. **机器人模型**　两个启动文件中的 `URDF_SRC_DIR` 都指向原开发机目录。请改为本机 [robot_urdf](robot_urdf/) 的绝对路径，启动时会读取 [mecanum.xacro](robot_urdf/urdf/mecanum.xacro)。
3. **导航依赖**　仓库记录了 `neupan/NeuPAN`（`579e7af`）和 `neupan/neupan_ros2`（`da63060`）两个 Git 提交，但没有提供 `.gitmodules`。克隆后需单独准备这两份源码，并核对规划器配置与 DUNE 权重路径。
4. **Python 环境**　将 [start.sh](start.sh) 中的 `conda.sh` 路径改为本机路径。脚本默认激活装有 PyTorch 和 NeuPAN 依赖的 `env_neupan_ros2`，随后用 colcon 编译 ROS 2 工作空间。

## 建图、保存与导航

### 1. 采集地图

将小车停在容易复现的位置，记下车头方向。在已加载 ROS 2 的系统终端中启动建图。

```bash
ros2 launch launch/slam_mapping.launch.py
```

用键盘遥控小车经过需要覆盖的区域。观察 RViz 中的墙面轮廓，返回已走过的位置时检查是否出现重影。

### 2. 保存地图

保持建图节点运行，在另一个已加载 ROS 2 的终端中执行以下命令。示例使用新名称，保留仓库自带的实验室地图。

```bash
bash save_map.sh lab_3f
```

检查 `maps/lab_3f/` 下的四个文件。栅格地图为 `my_map.pgm` 和 `my_map.yaml`，定位还需要 `my_map.posegraph` 和 `my_map.data`。确认保存成功后再关闭建图与键盘遥控。

### 3. 加载地图并设置目标

将 [config/frames.yaml](config/frames.yaml) 中的 `load_map` 改成刚保存的目录名，例如 `lab_3f`。默认值 `laboratory_map` 对应仓库自带地图。请使用与当前场地匹配的地图。

将小车放回建图起点并对齐车头，确认底盘急停可用，再启动导航。

```bash
bash start.sh
```

先确认 RViz 中的扫描点与地图墙面重合，再用 **2D Goal Pose** 在空旷处指定近距离目标和朝向。当前启动文件直接读取 `load_map`，机器人参数目录固定为 `config/robots/scout`。仅传入 `map_name:=…` 或 `robot_type:=…` 不会切换这两个路径。

## 定位异常时先检查什么

```text
map → odom → base_footprint → base_link → lidar_frame
```

建图时，项目将 `odom → base_footprint` 固定在原点。导航时，TF 节点改用 `/odom`，并将启动时的位置与朝向作为相对零点。这也是两次启动时需要对齐车头的原因。

| 现象 | 检查方法 |
|---|---|
| RViz 没有扫描点 | 分别运行 `ros2 topic hz /scan_raw` 和 `ros2 topic hz /scan`，检查雷达驱动、过滤节点和 QoS。 |
| 扫描点与墙面错位 | 用 `ros2 run tf2_ros tf2_echo base_link lidar_frame` 查看雷达外参，并核对起点与地图。 |
| 有地图但小车不动 | 检查 `/goal_pose`、`/cmd_vel` 和 NeuPAN 节点日志，确认规划器加载了正确的配置与权重。 |

更多排查记录见 [启动检查节点](nodes/check.py) 和 [真机部署问题总结](问题总结.md)。
