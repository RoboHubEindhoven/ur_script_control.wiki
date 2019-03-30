# Welcome to the ur_script_control wiki!

This package explains how to install the URsim and how to use it with ros/python. 

The URsim is installed to be used with the **URscript** to controll the robot. This is a more stable approch to, for instance, Moveit. You need the simulator because ROS can not simulate the scripts you send to a normal UR robot. So you use the **offline simulator**. 

## Installation
To install this package do a git clone of this package.
``` 
git clone https://github.com/RoboHubEindhoven/ur_script_control.git 
```

**The install may take some time** because there is also a version of the simulator included. With this version it worked but if you want to test on the version you have on the robot then go to:https://www.universal-robots.com/download/?option=16594#section16593  
Unpack it in a folder you want. And run it from there. The rest is the same.

## Simulator
If you used the simulator from this package you can follow this next line:
``` 
roscd ur_script_control
./ursim-3.4.5-100/start-ursim.sh UR3 
```
New Terminal:
```
roslaunch ur_modern_driver ur3_bringup.launch robot_ip:=localhost
```
New Terminal:
```
rosrun rviz rviz # to check if everything worked. 
```
Now you should be able to see the UR3 in rviz. If he is not there dont forget to **add RobotModel** to your rviz displays. 

## Using URscript
Now you can save your own positions to the poses.yaml with : 
```
rosrun ur_script_control CopyPose.py
```
Or directly run some presaved positions with:
```
rosrun ur_script_control StateMachine.py
```

To use more codes for URscript see the included **URscript.pdf** in this package.

**Look into the code to see how it works and edit it to learn how it works.**
My advice is to **always save joint positions** instead of eef positions because this is much more reproducible. Controlling the robot with relative positions is more usefull if you compute positions from **camera images** or other calculations.  

## Problems?
Ask questions in the issues tab or if you are part of the RoboHub-Eindhoven you can ask them in slack