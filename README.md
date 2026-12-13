# NOIR-26 | Team Drishti Rover Software

**International Rover Challenge 2026 · ROS 2 Humble · C++ · Python · micro-ROS · OpenVINO**

A team-developed ROS 2 workspace for rover teleoperation, sensor integration, camera streaming and autonomous navigation experiments. The repository contains competition-era software and hardware-specific launch configurations.

## System overview

```mermaid
flowchart LR
    J[Game controllers] --> T[ROS 2 teleoperation]
    G[GPS] --> N[RADO navigation node]
    I[IMU heading] --> N
    L[LiDAR scan] --> N
    C[Camera] --> P[OpenVINO cone detection]
    P --> N
    T --> V[Drive and arm command topics]
    N --> V
    V --> M[micro-ROS agents]
    M --> E[ESP32 firmware and actuators]
    C --> W[Web camera feeds]
```

The navigation executable is installed separately; the autonomous camera/perception launch does not itself start it. Manual and autonomous publishers must not command the rover simultaneously without arbitration.

## Workspace

| Package | Purpose |
| --- | --- |
| [cpp_pubsub](src/cpp_pubsub) | C++ joystick and RADO navigation nodes |
| [py_pubsub](src/py_pubsub) | Python camera feeds, web interface and ESP32 reset utilities |
| [my_launch](src/my_launch) | Task-specific orchestration |
| [openvino_cone_detection](src/openvino_cone_detection) | Camera-based cone detection with a bundled OpenVINO IR model |

## Build

Original environment: Ubuntu 22.04 / ROS 2 Humble. A clean build on another distribution has not been verified.

```bash
source /opt/ros/humble/setup.bash
git clone https://github.com/Pranav-710/NOIR-26.git
cd NOIR-26
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Install ROS 2 development tools and initialize rosdep before running these commands. External requirements include the LD19 LiDAR driver, NMEA GPS driver, micro-ROS agent, joystick package, OpenVINO, OpenCV, NumPy and Flask. Confirm Python runtime compatibility and device mappings; rosdep alone may not install all external drivers or Python dependencies.

## Task launch reference

Run commands in separate sourced terminals after reading the [bring-up checklist](docs/bringup.md). Keep the motor power disconnected until command topics, directions and emergency stopping have been verified.

| Task | Commands (in separate terminals) |
| --- | --- |
| IDMO | `ros2 launch my_launch joy2.launch.py`, `ros2 run cpp_pubsub 2ps4`, `ros2 launch my_launch idmo_launch.launch.py` |
| ABEX | `ros2 launch my_launch joy2.launch.py`, `ros2 run cpp_pubsub ps4_abex`, `ros2 launch my_launch abex_launch.launch.py` |
| RADO recon | `ros2 launch my_launch joy2.launch.py`, `ros2 run cpp_pubsub 2ps4`, `ros2 launch my_launch rado_sensors.launch.py`, `ros2 launch my_launch rado_recon.launch.py` |
| RADO autonomy | `ros2 launch my_launch rado_sensors.launch.py`, `ros2 launch my_launch rado_auto.launch.py`; review and explicitly start `ros2 run cpp_pubsub rado_final` only when ready |

The ABEX launch contains a historical workspace-relative path to the web application; adapt it to your checkout before running.

## Related repositories and drivers

- [ESP32 / micro-ROS firmware](https://github.com/prakhar-29/Noir_Ino) (use the Humble-compatible micro_ros_arduino library)
- [Robotic arm URDF and MoveIt configuration](https://github.com/prakhar-29/Robotic_arm_Noir)
- [LD19 driver](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2)
- [NMEA GPS driver](https://github.com/ros-drivers/nmea_navsat_driver/tree/ros2)

## Contributors

Team Drishti — [Jival Dhingra](https://github.com/jivalz), [Prakhar Dwivedi](https://github.com/prakhar-29), [Pranav Singh](https://github.com/Pranav-710).

This is collaborative competition software, not a claim of sole authorship. Package-level licensing metadata varies; verify applicable rights before redistribution.
