The gripper (2f Robotiq 85) used in the ur5 robot is controlled by means of an action client. For more information, please visit: [Ros actionlib](http://wiki.ros.org/actionlib_tutorials)

Beforehand, use source the workspace for each terminal window (source ~/robogym_ws/devel/setup.bash).
To control it:
1. Open a terminal window and launch the robot: `roslaunch ur_robot_server ur5Robotiq85_sim_robot_server.launch gui:=true`
2. Open a second terminal window and run the python script that sends the gripper control value: `rosrun robotiq_description gripper_action_control.py --value 0.4`. The value must be a float within the interval [0; 0.8], where 0 means the gripper is fully open and 0.8 represents the closed pose.

If when trying to execute the python script, the following error appears: <br>
_[rosrun] Found the following, but they're either not files,<br>
[rosrun] or not executable:_

Pleas change file's permission, by typing: `chmod +x gripper_action_control.py`