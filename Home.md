Welcome to the ARDroneController wiki!

The OptiTrack system is on 192.168.1.1. Need to manually set ip of own computer to an ip address in the range 192.168.1.(1-255). The software assumes that on the OptiTrack computer the tracked rigid body object (the ArDrone), is labeled "ardrone".

Execute
```
roslaunch ardrone_controller optitrack.launch
```
to launch up the ROS side of the system.