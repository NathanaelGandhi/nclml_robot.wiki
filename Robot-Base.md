## Robot Base
This project uses one iRobot Create® 2 Programmable Robot
* [ROS create_autonomy](http://wiki.ros.org/create_autonomy)
***
### To manually launch the Robot Base node
```
roslaunch nclml_robot robot_base.launch
```
***
#### Create_2 - Persistent Naming
Follow steps in "[Setup: Persistent Names](https://github.com/NathanaelGandhi/nclml_robot/wiki/Setup:-Persistent-Names)" 
```
SYMLINK+="create_2"
```
Change the device path for the robot inside the create driver yaml
```
rosed ca_driver default.yaml 
```
Modify
```
dev: "/dev/ttyUSB0"
```
to
```
dev: "/dev/create_2"
```