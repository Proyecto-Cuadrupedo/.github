.github
# CHASKI · Open-source quadruped robot on ROS 2

CHASKI is an open-source quadruped robotics platform developed jointly by **RAS Uniandes** (IEEE Robotics and Automation Society student chapter), **SinfonIA** and **Robocol** at Universidad de los Andes, Bogotá, Colombia. Our goal is a legged robot that other student chapters, research groups and schools can build, simulate and modify without starting from scratch.

The project started with **Naranjelio**, a quadruped built as an undergraduate thesis, and now focuses on **SpotMicro**, an open-design 12-DOF quadruped.

## What's in the stack

| Layer | Repository | What it does |
|---|---|---|
| Robot model and simulation | [`spotmicro_description`](https://github.com/Proyecto-Cuadrupedo/spotmicro_description) | URDF/Xacro model, Gazebo Sim worlds, IMU and 2D LiDAR sensors, ros_gz bridge, SLAM launch with slam_toolbox |
| Locomotion | [`spotmicro_locomotion_ros2`](https://github.com/Proyecto-Cuadrupedo/spotmicro_locomotion_ros2) | ROS 2 port of the CHAMP controller: gait generation, inverse kinematics, state estimation, and a PD bridge from joint targets to Gazebo force commands |
| First prototype | [`Naranjelio_ws`](https://github.com/Proyecto-Cuadrupedo/Naranjelio_ws), [`naranjelio_description`](https://github.com/Proyecto-Cuadrupedo/naranjelio_description), [`naranjelio_simulation`](https://github.com/Proyecto-Cuadrupedo/naranjelio_simulation) | Model and simulation of Naranjelio, the project's original quadruped |

```mermaid
flowchart LR
    T["/cmd_vel · /body_pose"] --> C["CHAMP quadruped controller<br/>gait + inverse kinematics"]
    C --> B["spotmicro_champ_bridge<br/>PD force control"]
    B --> G["ros_gz_bridge"]
    G --> S["Gazebo Sim<br/>SpotMicro model"]
    S -- "/joint_states · /imu/data · /scan" --> C
    S -- "/scan" --> M["slam_toolbox<br/>mapping"]
```

**Tech:** ROS 2 Jazzy · Gazebo Sim (ros_gz) · URDF/Xacro · CHAMP · C++ and Python · slam_toolbox · RViz

## Quick start

```bash
mkdir -p ~/spotmicro_ws/src && cd ~/spotmicro_ws/src
git clone https://github.com/Proyecto-Cuadrupedo/spotmicro_description
git clone https://github.com/Proyecto-Cuadrupedo/spotmicro_locomotion_ros2
cd ~/spotmicro_ws && colcon build --symlink-install && source install/setup.bash

ros2 launch spotmicro_description sim.launch.py                     # terminal 1
ros2 launch spotmicro_locomotion_ros2 spotmicro_champ_control.launch.py  # terminal 2
ros2 run teleop_twist_keyboard teleop_twist_keyboard                 # terminal 3
```

## Status

- [x] SpotMicro model with ros2_control interfaces and Gazebo Sim worlds
- [x] Simulated IMU and 2D LiDAR, bridged to ROS 2
- [x] CHAMP locomotion pipeline driven by velocity commands
- [ ] Gait tuning for stable walking on the SpotMicro mass and geometry
- [ ] Deployment on the physical robot

## Team

Led by [Daniela Martínez Rincón](https://dani3laM.github.io) with members of RAS Uniandes, SinfonIA and Robocol. Interested in collaborating or replicating the platform? Open an issue or reach out.

---

*Built on [SpotMicro](https://github.com/mike4192/spotMicro) by mike4192 and the [CHAMP](https://github.com/chvmp/champ) quadruped controller.*
