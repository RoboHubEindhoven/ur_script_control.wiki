# Welcome to the ur_script_control wiki!

This package explains how to install the URsim and how to use it with ros/python. 

The URsim is installed to be used with the **URscript** to controll the robot. This is a more stable approch to, for instance, Moveit. You need the simulator because ROS can not simulate the scripts you send to a normal UR robot. So you use the **offline simulator**. 

## Installation
To install this package do a git clone of this package.
``` 
git clone https://github.com/RoboHubEindhoven/ur_script_control.git 
```

When testing the software I used version 3.4.5 of the URsim with this version it worked but if you want to test on the version you have on the robot you can get an other version. 
Download the UR offline simulator from: [Here](https://www.universal-robots.com/download/?option=16594#section16593)  
Unpack it in a folder you prefer. And run it from there. 

## Simulator
If you used the simulator version that I used you can follow this next line (don't forget to specify the robot):
``` 
./ursim-3.4.5-100/start-ursim.sh UR3 
```
New Terminal:
```
roslaunch ur_modern_driver ur3_bringup.launch robot_ip:=localhost
```
To check if everything worked open a new Terminal:
```
rosrun rviz rviz 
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

**Look into the code to see and learn how it works.**
My advice is to **always save joint positions** instead of eef positions because this is much more reproducible. Controlling the robot with relative positions is more useful if you compute positions from **camera images** or other calculations.  

## Problems?
Ask questions in the issues tab or if you are part of the RoboHub-Eindhoven you can ask them in slack