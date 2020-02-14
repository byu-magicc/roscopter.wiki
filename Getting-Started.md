# Overview
This section describes how to install and configure ROScopter on your computer.

# Installation
Install the the latest version of [ROS](http://wiki.ros.org/ROS/Installation) on your computer. If you plan to run ROScopter in hardware, this would be the companion computer on your flight vehicle.

Clone this repo [(ROScopter)](https://github.com/byu-magicc/roscopter), the [ROSflight_plugins](https://github.com/byu-magicc/rosflight_plugins) repo, and the [ROSflight](https://github.com/rosflight/firmware/) repo into your catkin_ws/src. Build and source the catkin workspace by navigating to the workspace and running these commands.\
`$ catkin_make`\
`$ source devel/setup.bash`