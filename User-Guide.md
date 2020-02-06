# Overview
This page provides an overview of the basic operation of the ROScopter, and its initial setup

# Getting Started

## Software In The Loop
To run the rosflight SIL simulation information with the full roscopter stack, clone this repo, and the [ROSflight repo](https://github.com/rosflight/rosflight.git) into catkin_ws/src, then connect a joystick or transmitter and run

`$ catkin_make`

`$ source devel/setup.bash`

`$ roslaunch roscopter copter_sil.launch`

## Running in Hardware
### ROSflight setup
Start by going through the [ROSflight user guide](https://docs.rosflight.org/user-guide/overview/) and setup your flight system.

### ROScopter parameters
**YAML File**

Create a YAML file for your flight system. See the [F450.yaml](https://github.com/byu-magicc/roscopter/blob/master/roscopter/params/F450.yaml) file as a reference. This is where you can adjust control gains, and create waypoints. The F450.yaml file is a good starting point. Make sure to save your YAML file in the `roscopter/params` folder

**Creating Waypoints**

Waypoints are set in reference to your initial LLA position (Latitude, Longitude, Altitude). In other words, the waypoint origin is the initial LLA position of the copter in use. The waypoint dataset is configured in a 2D array as follows:
`[[North, East, Altitude, Heading],`
 `[North_2, East_2, Altitude_2, Heading_2],`
  `.`
  `..`
 `[North_n, East_n, Altitude_n, Heading_n]]`
 
### Motion Capture Room Flight
