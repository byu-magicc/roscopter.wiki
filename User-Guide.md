# Overview
This page provides an overview of the basic operation of the ROScopter, and its initial setup

# Getting Started

## Simplified Dynamics Model
Clone this repo [(ROScopter)](https://github.com/byu-magicc/roscopter), the [ROSflight_plugins](https://github.com/byu-magicc/rosflight_plugins) repo, and the [ROSflight](https://github.com/rosflight/firmware/) repo into catkin_ws/src, you can run the Gazebo simulator with

`$ catkin_make`\
`$ source devel/setup.bash`\
`$ roslaunch roscopter_sim multirotor.launch`\
This simulation does not simulate the firmware and does not require a joystick. It has the same API as the SIL stack, and can be useful for developing high-level algorithms, however it makes some simplifying assumptions in the dynamics which reduces the fidelity of the simulation.

## Software In The Loop
To run the rosflight SIL simulation information with the full roscopter stack, clone this repo, and the [ROSflight repo](https://github.com/rosflight/rosflight.git) into catkin_ws/src, then connect a joystick or transmitter and run

`$ catkin_make`

`$ source devel/setup.bash`

`$ roslaunch roscopter copter_sil.launch`

## Running in Hardware
### ROSflight setup
Start by going through the [ROSflight user guide](https://docs.rosflight.org/user-guide/overview/) and setup your flight system. Make sure to enable an [ RC override switch](https://docs.rosflight.org/user-guide/rc-configuration/) on your transmitter by configuring the `RC_ATT_OVRD_CHN` and `RC_THR_OVRD_CHN` [parameters](https://docs.rosflight.org/user-guide/parameter-configuration/) in ROSflight.

### ROScopter parameters
**YAML File**

Create a YAML file for your flight system. The YAML file is where you can adjust control gains, and create waypoints. See the [F450.yaml](https://github.com/byu-magicc/roscopter/blob/master/roscopter/params/F450.yaml) file as a reference. This is a good starting point for most quadcopters. Make sure to save your YAML file in the `roscopter/params` folder

**Creating Waypoints**

Waypoints are set in reference to your initial LLA position (Latitude, Longitude, Altitude). In other words, the waypoint origin is the initial LLA position of the copter in use. The dataset is configured in a 2D array, where each row defines a single waypoint as follows:

`[North, East, Altitude, Heading]`

 
### Motion Capture Room Flight
Open the the copter_mocap.launch file in the `roscopter/launch` folder.
Specify which port the rosflight_io node should connect to by adding the line below to the rosflight_io node block.

`<param name="port" value="PATH_TO_PORT"/>` 

`PATH_TO_PORT` is the port that your flight controller is connected to on the companion computer. See example below.

`<node name="rosflight_io" pkg="rosflight" type="rosflight_io" output="screen">`\
`<param name="udp" value="false"/>`\
`<param name="port" value="/dev/ttyACM0"/>`\
 `</node>`

Next, specify the YAML file rosparam should load corresponding to your flight vehicle. \
<rosparam command="load" file="$(find roscopter)/params/F450.yaml"/>

 <remap from="truth/pose" to="/vrpn_client_node/planck/pose"/> ---> topic in mocapmocap name_ned