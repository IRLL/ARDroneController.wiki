Welcome to the ARDroneController wiki!

The OptiTrack system is on 192.168.1.1. The IP address to the ROS computer needs to be manually set within the range 192.168.1.(1-255). 

The software assumes that on the OptiTrack computer the tracked rigid body object (the ArDrone), is labeled "ardrone".

Execute
```
roslaunch ardrone_controller optitrack.launch
```
to launch up the ROS side of the system.

In `settings/optitrack_room.yaml` the boundaries for the quadrotor are specified.

The quadrotor's "zero orientation" is specified when the rigid body is first created within the OptiTrack software. It's very important that the quadrotor is facing the wall with the shelving when the rigid body is created, otherwise the safety controller's correctional actions will not work properly.