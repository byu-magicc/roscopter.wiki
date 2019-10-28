# Overview
This page provides an overview of the basic operation of the ROScopter, and its initial setup

# Getting Started

## Software In The Loop
clone this repo into catkin_ws/src,

To run the rosflight SIL simulation information with the full roscopter stack, clone this repo, and the [ROSflight repo](https://github.com/rosflight/rosflight.git) into catkin_ws/src, then connect a joystick or transmitter and run

`$ catkin_make`

`$ source devel/setup.bash`

`$ roslaunch roscopter copter_sil.launch`