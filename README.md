# NOIR-26 — Team Drishti

ROS 2 workspace for our rover at the International Rover Challenge 2026. The workspace includes manual drive and arm control, sensor integration, camera feeds and cone detection.

We used Ubuntu 22.04 and ROS 2 Humble.

## Packages

| Package | Contents |
| --- | --- |
| [cpp_pubsub](src/cpp_pubsub) | Joystick control and RADO navigation |
| [py_pubsub](src/py_pubsub) | Camera feeds, web interface and ESP32 reset scripts |
| [my_launch](src/my_launch) | Launch files for different tasks |
| [openvino_cone_detection](src/openvino_cone_detection) | Cone detection using a YOLOv8 OpenVINO model |

The joystick nodes send drive and arm commands over /cmd_vel1 and /cmd_vel2. The RADO node also takes GPS, IMU heading, LiDAR and cone detections as input. The micro-ROS agents connect the ESP32 boards to ROS 2.

## Setup

```bash
source /opt/ros/humble/setup.bash
git clone https://github.com/Pranav-710/NOIR-26.git
cd NOIR-26
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Install colcon and initialize rosdep first. Other dependencies include joy, geodesy, geographic_msgs, micro-ROS agent, OpenVINO, OpenCV, NumPy and Flask. The LiDAR and GPS drivers are linked below. Some dependencies and device paths need to be configured separately.

## Launching the tasks

Run each command in a separate sourced terminal.

### IDMO

```bash
ros2 launch my_launch joy2.launch.py
ros2 run cpp_pubsub 2ps4
ros2 launch my_launch idmo_launch.launch.py
```

### ABEX

```bash
ros2 launch my_launch joy2.launch.py
ros2 run cpp_pubsub ps4_abex
ros2 launch my_launch abex_launch.launch.py
```

The ABEX launch has an old workspace-relative path to the web application that needs to match the checkout.

### RADO — reconnaissance

```bash
ros2 launch my_launch joy2.launch.py
ros2 run cpp_pubsub 2ps4
ros2 launch my_launch rado_sensors.launch.py
ros2 launch my_launch rado_recon.launch.py
```

### RADO — autonomy

```bash
ros2 launch my_launch rado_sensors.launch.py
ros2 launch my_launch rado_auto.launch.py
```

The second launch starts the camera feed and cone detection. The navigation executable is separate: `ros2 run cpp_pubsub rado_final`. Review the sensor inputs before starting it. Do not run manual and autonomous drive publishers together.

The launch files were written for our rover's device mappings. Check them before running on another system. Keep motor power disconnected during initial ROS checks and use an independent power cutoff. See [bring-up notes](docs/bringup.md). Other ROS distributions have not been verified.

## Other repositories

- [ESP32 firmware](https://github.com/prakhar-29/Noir_Ino) — micro_ros_arduino for Humble
- [Robotic arm URDF and MoveIt](https://github.com/prakhar-29/Robotic_arm_Noir)
- [LD19 LiDAR driver](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2)
- [GPS driver](https://github.com/ros-drivers/nmea_navsat_driver/tree/ros2)

## Team

[Jival Dhingra](https://github.com/jivalz), [Prakhar Dwivedi](https://github.com/prakhar-29), [Pranav Singh](https://github.com/Pranav-710).

Built together as part of Team Drishti. Check the package licensing terms before reusing the code.
