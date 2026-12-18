# ROS 2 Jazzy Nav2 Autonomous Mobile Robot

![Autonomous Nav2 Navigation Demo](demo.gif)

Earlier I built a mobile manipulator simulation focused on URDF/Xacro modeling and basic driving. This project focuses on the **Nav2** stack in **ROS 2 Jazzy** and **Gazebo Harmonic**: mapping an L-shaped arena with `slam_toolbox`, localizing with AMCL, and sending autonomous navigation goals in RViz2.

## What Is Inside
- `src/my_bot_description`: Differential-drive robot URDF with `base_footprint`, physics collisions/inertia, 2D `gpu_lidar`, and Gazebo plugins (`DiffDrive`, `Sensors`, `JointStatePublisher`).
- `src/robot_bringup`: Gazebo world (`l_arena.sdf`), `ros_gz_bridge` setup, saved occupancy grid (`maps/my_arena.yaml` and `maps/my_arena.pgm`), and tuned Nav2 config (`config/nav2_params.yaml`).

## Key Nav2 Setup Notes
- **Controller:** Switched `FollowPath` from `MPPIController` to `RegulatedPurePursuitController` for lower CPU load and steady path tracking on a laptop.
- **Costmaps and tolerances:** Lowered `inflation_radius` to `0.35` m so the robot fits cleanly past the inner obstacle box and around the 90-degree corner, increased `progress_checker.movement_time_allowance` to `25.0` s for in-place turns, and enabled A* in `NavfnPlanner`.
- **Velocity chain:** Ran with `use_composition:=False` so each server runs as its own process (`controller_server` -> `velocity_smoother` -> `collision_monitor` -> `/cmd_vel`).

## How to Run

### 1. Build
```bash
colcon build --packages-select my_bot_description robot_bringup
source install/setup.bash
```

### 2. Start Gazebo and the ROS-Gazebo Bridge
```bash
export GZ_IP=127.0.0.1
ros2 launch robot_bringup sim.launch.py
```

### 3. Start Nav2 and RViz2
```bash
ros2 launch nav2_bringup bringup_launch.py \
  use_sim_time:=true \
  autostart:=true \
  use_composition:=False \
  map:=\$(pwd)/src/robot_bringup/maps/my_arena.yaml \
  params_file:=\$(pwd)/src/robot_bringup/config/nav2_params.yaml
```
In another terminal:
```bash
ros2 launch nav2_bringup rviz_launch.py use_sim_time:=true
```
Set **2D Pose Estimate** in RViz2 so `/scan` lines up with `/map`, then send a **Nav2 Goal** inside open space.
