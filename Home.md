## Project Area Wiki Pages

* [Traffic Light Detection](https://github.com/team-fusionx/CarND-Capstone/wiki/Traffic-Light-Detection)
* [Waypoint Updater](https://github.com/team-fusionx/CarND-Capstone/wiki/Waypoint-Updater)
* [Waypoint Follower](https://github.com/team-fusionx/CarND-Capstone/wiki/Waypoint-Follower)
* [Twist Controller/Drive By Wire (DBW)](https://github.com/team-fusionx/CarND-Capstone/wiki/Twist-Controller-DBW)
* [Visualization Tools](https://github.com/team-fusionx/CarND-Capstone/wiki/Visualization-Tools)

## System Specifications

### "Carla" Lincoln MKZ
* wheelbase = 112.2 inches (from Dataspeed README.pdf)
* steering/tire angle ratio = 14.8 : 1 (from Dataspeed README.pdf)

### Compute Power

* 31.4 GiB Memory
* Intel Core i7-6700K CPU @ 4 GHz x 8
* TITAN X Graphics

### Dataspeed DBW Interface

[dbw_mkz_msgs](http://docs.ros.org/kinetic/api/dbw_mkz_msgs/html/index-msg.html)

#### Throttle Command:
* 50 Hz expected, 10 Hz timeout
* Throttle pedal position (%), 14 bit resolution

dbw_mkz_msgs/ThrottleCmd.msg
```
float32 pedal_cmd
uint8 pedal_cmd_type
uint8 CMD_NONE=0
uint8 CMD_PEDAL=1   # Unitless, range 0.15 to 0.80
uint8 CMD_PERCENT=2 # Percent of maximum throttle, range 0 to 1
```

#### Brake Command:
* 50 Hz expected, 10 Hz timeout
* Lookup table from vehicle braking torque (Nm) -> brake pedal position (%), 14 bit resolution

dbw_mkz_msgs/BrakeCmd.msg
```
float32 pedal_cmd
uint8 pedal_cmd_type
uint8 CMD_NONE=0
uint8 CMD_PEDAL=1   # Unitless, range 0.15 to 0.50
uint8 CMD_PERCENT=2 # Percent of maximum torque, range 0 to 1
uint8 CMD_TORQUE=3  # Nm, range 0 to 3250
float32 TORQUE_MAX=3412 # Nm, maximum torque
```

#### Steering Command:
* 50 Hz expected, 10 Hz timeout
* Steering wheel angle (deg), full range +/- 470 deg, 0.1 deg resolution
* Max angular rate 500 deg/s

dbw_mkz_msgs/SteeringCmd.msg
```
float32 steering_wheel_angle_cmd        # rad, range -8.2 to 8.2
float32 steering_wheel_angle_velocity   # rad/s, range 0 to 8.7, 0 = maximum
```

#### Dataspeed Links

* [Technical FAQ from Dataspeed](http://dataspeedinc.com/wp-content/uploads/2017/07/ADAS_FAQ.pdf)
* [DBW ADAS Kit with spec details](https://bitbucket.org/DataspeedInc/dbw_mkz_ros/downloads/ADAS_Kit_20180130.zip)
* [DBW MKZ ROS Repo README](https://bitbucket.org/DataspeedInc/dbw_mkz_ros/raw/ecfb61cbad05e06d5de0d6a971c63c955230a982/README.pdf)

### General Reference Links

* [ROS Documentation](http://wiki.ros.org)
* [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)
* [ROS Answers](https://answers.ros.org/questions/)
* [Ubuntu install of ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
* [Ubuntu 16.04.3 LTS (Xenial Xerus)](http://releases.ubuntu.com/16.04/)
* [Docker for Mac ver. 17.09.1-ce-mac42 (before file corruption issue in latest release)](https://docs.docker.com/docker-for-mac/release-notes/#docker-community-edition-17091-ce-mac42-2017-12-11-stable)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Bosch Traffic Light Dataset](https://hci.iwr.uni-heidelberg.de/node/6132)
* [Bosch Traffic Light Data Scripts](https://github.com/bosch-ros-pkg/bstld)