# Simplified Dynamics Model

You can run the Gazebo simulator with

`$ roslaunch roscopter_sim multirotor.launch`

This simulation does not simulate the firmware and does not require a joystick. It has the same API as the SIL stack, and can be useful for developing high-level algorithms, however it makes some simplifying assumptions in the dynamics which reduces the fidelity of the simulation.

# Software In The Loop

To run the rosflight SIL simulation information with the full roscopter stack, clone this repo, and the [ROSflight repo](https://github.com/rosflight/rosflight.git) into catkin_ws/src, then connect a joystick or transmitter and run

`$ catkin_make`

`$ source devel/setup.bash`

`$ roslaunch roscopter copter_sil.launch`

In a new terminal, callibrate the IMU

`$ rosservice call /calibrate_imu`