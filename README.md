# jyh_robot_description
ROS Noetic 差速驱动小车 URDF 模型与 Gazebo 仿真

## 功能
- 完整差速小车 URDF（底盘、左右轮、万向轮）
- Gazebo 物理仿真支持（collision、inertial）
- 差速驱动插件，支持 /cmd_vel 控制与 /odom 里程计
- 键盘遥控控制小车运动

## 环境
- Ubuntu 20.04
- ROS Noetic
- Gazebo 11

## 安装依赖
```bash
sudo apt install ros-noetic-robot-state-publisher ros-noetic-gazebo-ros ros-noetic-teleop-twist-keyboard

cd ~/upros_sim
catkin_make
source devel/setup.bash
roslaunch jyh_robot_description gazebo.launch
