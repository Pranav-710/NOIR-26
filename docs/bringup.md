# Rover bring-up and verification

This checklist documents a proposed verification procedure, not recorded test results. Keep wheels clear of the ground and use an independent motor power cutoff.

## Before powering motors

1. Check polarity, current limits, fuses and common signal ground.
2. Inspect device paths: the launch files assume /dev/gps, /dev/esp32_1 through /dev/esp32_5 and camera devices. Verify persistent device mappings instead of assuming enumeration order.
3. Start the necessary sensor drivers and agents; check nodes and topics.
4. Verify that joystick axes and signs match the intended rover motion.
5. Confirm command timeout and emergency-stop behavior at the firmware level; do not rely on a ROS node alone to stop motors.
6. Ensure manual and autonomous command publishers are mutually exclusive.

## Interfaces to inspect

| Topic | Message | Expected role |
| --- | --- | --- |
| /joy1, /joy2 | sensor_msgs/msg/Joy | Controller input |
| /fix | sensor_msgs/msg/NavSatFix | GPS |
| /imu_data | std_msgs/msg/Int32 | Heading input to RADO |
| /ldlidar_node/scan | sensor_msgs/msg/LaserScan | Range data |
| /cone_coordinates | std_msgs/msg/Float32MultiArray | Perception output |
| /cmd_vel1 | geometry_msgs/msg/Twist | Drive command |
| /cmd_vel2 | geometry_msgs/msg/Twist | Arm command |

Topic names and types are taken from the launch and navigation source; verify publisher compatibility on the running system.

```bash
ros2 node list
ros2 topic list -t
ros2 topic info /cmd_vel1 -v
ros2 topic echo /joy1 --once
ros2 topic hz /ldlidar_node/scan
ros2 topic echo /fix --once
ros2 topic echo /cone_coordinates --once
```

## Test record

Record date, commit, environment, hardware, test case, expected behavior, actual behavior and pass/fail for each run. Measure command latency, sensor rates, stop response and perception performance before making quantitative claims.
