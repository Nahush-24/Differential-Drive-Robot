# Differential Drive Robot (ROS 2 Jazzy)

A modular differential drive mobile robot simulation developed using **ROS 2 Jazzy**, **Gazebo Harmonic**, and **RViz2**. This project provides a complete robot description, simulation environment, and bringup package, serving as a foundation for autonomous mobile robotics.

---

## Features

* Differential drive mobile robot
* URDF/Xacro robot modeling
* Gazebo Harmonic simulation
* RViz2 visualization
* Robot State Publisher
* Joint State Publisher
* TF tree generation
* Differential drive controller
* `/cmd_vel` velocity control
* Modular ROS 2 package structure

---

## Project Structure

```
.
├── my_amr_description
│   ├── launch
│   ├── rviz
│   ├── urdf
│   ├── CMakeLists.txt
│   └── package.xml
│
├── my_amr_bringup
│   ├── config
│   ├── launch
│   ├── rviz
│   ├── worlds
│   ├── CMakeLists.txt
│   └── package.xml
```

---

## Prerequisites

* Ubuntu 24.04
* ROS 2 Jazzy
* Gazebo Harmonic
* colcon
* ros_gz

---

## Build

```bash
cd ~/amr_ws
colcon build
source install/setup.bash
```

---

## Launch the Robot

```bash
ros2 launch my_amr_bringup my_amr_gazebo.launch.xml
```

---

![image alt](https://github.com/Nahush-24/Differential-Drive-Robot/blob/a4626fe87ea3c9ab2b71c8cc41861d12f7ceb8a3/images/rviz.png)
![image alt](https://github.com/Nahush-24/Differential-Drive-Robot/blob/a4626fe87ea3c9ab2b71c8cc41861d12f7ceb8a3/images/gazebo.png)

## Packages

### my_amr_description

Contains:

* Robot URDF/Xacro files
* Robot geometry
* Gazebo plugins
* RViz configuration
* Display launch files

### my_amr_bringup

Contains:

* Gazebo launch files
* World files
* Bridge configuration
* Simulation bringup

---

## Future Improvements

* Wheel encoder odometry
* LiDAR integration
* Camera-based perception
* SLAM
* Nav2 autonomous navigation
* AMCL localization
* Raspberry Pi deployment
* Real hardware implementation

---

## Author

**Nahush Javanjale**

Robotics Engineering Student
