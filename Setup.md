1. ### Install turtlebot_teleop
```
sudo apt install ros-kinetic-turtlebot-teleop
```

2. ### Install [rplidar ROS package](http://wiki.ros.org/rplidar)
* git clone package
* catkin build
* #### RPLidar_A2 - Persistent Naming
Should have been completed in setting up ros rplidar package
If not follow steps in "[Setup: Persistent Names](https://github.com/NathanaelGandhi/nclml_robot/wiki/Setup:-Persistent-Names)" 
```
/dev/rplidar
``` 

??. ### Install cartographer_ros
https://google-cartographer-ros.readthedocs.io/en/latest/compilation.html

??. ### Install hector_exploration_planner
clone and build hector_nav_msgs
clone and build hector_exploration_planner



## Running Codebase
### main.launch
Main launch file to run the robot
```
roslaunch nclml_robot nclml_main.launch  
```
Arguments launch specific functionality