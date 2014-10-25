MoveIt! for the Meka robot
===
![Meka moveit](http://googledrive.com/host/0B6zWJ1Gzg1UTVkgtMWJaX1NCdVE/meka_moveit_small.png)

### m3ros_control
Installation instructions at https://github.com/ahoarau/m3ros_control, but it should be already on meka-mob, in ~/.
### Load the m3ros_control component 
```
source ~/m3ros_control/setup.bash
```
### Start the m3rt_server
```
m3rt_server_run
```
### Launch the joint position controllers
These controllers will create the FollowJointTrajectory action that MoveIt! uses to send trajectories to the robot.
```
roslaunch m3ros_control meka_controllers.launch
```
### MoveIt! Config
Now launch the MoveIt! core:
```
roslaunch meka_moveit meka_moveit.launch
```
And maybe rviz (you need to load the rviz config in meka_moveit/config/*.rviz):
```
roslaunch meka_moveit moveit_rviz.launch
```
