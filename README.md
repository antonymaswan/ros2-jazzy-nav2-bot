# Autonomous Mobile Robot — ROS 2 Jazzy & Nav2

ROS 2 Jazzy | Gazebo Harmonic | Nav2 | SLAM Toolbox | AMCL

An autonomous differential-drive robot built in URDF and simulated in Gazebo Harmonic, performing occupancy mapping, Monte Carlo localization, and real-time obstacle avoidance.

![Navigation Demo](demo.gif)

## 1. Navigation Architecture

Add a Mermaid block in GitHub using `mermaid` fencing:
- **Sensors & Sim:** 2D GPU LiDAR and wheel odometry synced via `ros_gz_bridge`
- **Localization:** `slam_toolbox` for map generation and AMCL for particle-filter pose tracking
- **Planning & Control:** A* global planner feeding a Regulated Pure Pursuit path tracker, velocity smoother, and collision monitor before publishing `/cmd_vel`

## 2. Package Overview

* **Robot Model (`my_bot_description`):** Custom differential-drive chassis with inertial properties, collision geometry, planar laser scanner, and Gazebo physics plugins.
* **Simulation & Config (`robot_bringup`):** Custom L-shaped test world, topic bridge configuration, pre-built occupancy grid maps, and tuned Nav2 YAML parameters.

## 3. Control & Costmap Tuning

* **Path Tracker Choice:** Selected Regulated Pure Pursuit over MPPI to maintain smooth cornering while keeping CPU usage low on standard laptop hardware.
* **Tight-Space Clearance:** Set costmap inflation radius to `0.35 m` and extended progress checker time allowance to `25.0 s` so the robot clears narrow 90-degree turns without aborting.
* **Modular Execution:** Launched Nav2 servers as standalone processes (`use_composition:=False`) for transparent topic inspection across the velocity pipeline.

## 4. Launch Workflow

1. **Compile:** Build both packages with `colcon build` and source `install/setup.bash`.
2. **Start World:** Set `GZ_IP=127.0.0.1` and launch the Gazebo simulation and bridge script.
3. **Run Navigation:** Start `nav2_bringup` with `use_sim_time:=true` pointing to your saved map and parameter file, then open RViz2 to set the initial 2D pose and send navigation goals.

## 5. Engineering Roadmap

* **Dynamic Obstacles:** Introduce moving actors in Gazebo to benchmark local replanning and recovery behaviors.
* **Sensor Fusion:** Combine wheel odometry with a simulated IMU using `robot_localization` (EKF) to reduce drift during sharp rotations.
