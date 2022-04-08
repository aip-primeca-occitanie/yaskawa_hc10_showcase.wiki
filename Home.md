Welcome to the yaskawa_hc10_showcase wiki!

# About
### Internship
_Toward a collaborative demonstration platform for S.MART AIP-PRIMECA Occitanie_

Based on the [project of M2 students of the "Université Paul-Sabatier"](https://github.com/corentinberge/project_M2) and the [internship of Mrs Perez on the hc10 of Yaskawa](https://github.com/aip-primeca-occitanie/ROS-industriel/tree/ros_noetic/Ros%20Yaskawa) ([code here](https://github.com/aip-primeca-occitanie/ros_yaskawa_hc10))

### Tutors
Vincent Bonnet <vincent.bonnet@laas.fr>, Michel Taix <michel.taix@laas.fr>

### Description
Drilling is a very important part of the assembly of an aircraft as it involves ten of thousand holes for a single plane.
It is usually accomplished manually by an operator that uses a hand drill to drill a hole. Even if it is highly flexible, manual assembly suffers in terms of quality, repeatability, and speed. Moreover, musculo-squelettal disorders are observed for the operators that are performing such difficult tasks. Thus, aircraft manufacturers are nowadays trying to develop a collaborative approach between a human and a robot to improve task efficiency while keeping the skills and the flexibility brought by the operator. The spread of new collaborative robotics applications is highly linked to the improvement of human-robot physical interactions in unknown environments. For those, an efficient dynamics controller, force or torque controller, is of crucial importance [1]. Dynamics controllers are based on the dynamics model of the robot. To perform correctly, such controllers require an accurate estimate of Segments Inertial Parameters (SIP). SIP refers to the mass, the 3D center of mass (CoM) and the six elements of the inertia matrix of each segment of a mechanical structure.

In robotics, SIP are usually extracted from CAD data. However, CAD data do not take into account cabling, covers, glued components, or the several, sometimes daily, modifications of the end-effector of a multipurpose manipulator. Therefore during the last decades, several groups have developed methods to identify the dynamics of all kinds of robots [2]. Once the SIP are identified the new parameters can be used in a dynamics controller such as the computed-torque method and/or in simulation for planning an interaction task. In this context, we would like to work toward a collaborative demonstration platform for S.MART AIP-PRIMECA Occitanie.

Specifically, the steps of this project are:

- [x] To create the dynamics model and the simulation environment of the collaborative robot Yaskawa using Pinocchio library (https://github.com/stack-of-tasks/pinocchio)
- [ ] To implement in Python an identification pipeline to estimate the SIP of the robot and of its end-effector. To perform the experiments on the real robot.
- [ ] To implement in ROS a computed torque controller and an impedance controller [3] and to assess their performance for a simple drilling task.

```markdown
#TODO rework the steps of the projects accounting the new infos on what is possible or not.
```

# Setup & Installation

### [Pinocchio](https://github.com/stack-of-tasks/pinocchio)

### [ROS](http://wiki.ros.org/ROS/Tutorials)
> /!\ ROS::Noetic is used, in the future ROS2 will replace Noetic /!\

### [MoveIt](https://ros-planning.github.io/moveit_tutorials/)

### [Motoman](https://github.com/ros-industrial/motoman)
> /!\ not all the packages are necessary for our application /!\

### [Pilz](http://wiki.ros.org/pilz_robots/Tutorials)
> /!\ partially updated to take into account the latest version /!\

# Examples

## Pinocchio Simulation

## MoveIt

MoveIt is a _ROS package_ which allows us to control the robot trough a UI in Rviz.

[MoveIt Setup Assitant](http://docs.ros.org/en/kinetic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html) was used to create the launch, config and urdf files needed to work with the hc10.

### <a name="...in_simulation"></a>...in simulation

by typing the command:
```
roslaunch hc10_ros simulation_moveit_rviz.launch
```
you should obtain the following setup in Rviz.

![temp1](https://user-images.githubusercontent.com/16424263/162181106-49caacb4-a0e8-4b12-a979-ca922bf00b66.png)

- ![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) Start by choosing the start state and the goal to generate a trajectory.
- ![#ff7f00](https://via.placeholder.com/15/ff7f00/000000?text=+) Verify the options of the the trajectory
- ![#00ff00](https://via.placeholder.com/15/00ff00/000000?text=+) 'Plan' will compute a trajectory using the start, goal and options. This trajectory in __RANDOM__ at each planning (locally-optimal path planning), if you want a well defined trajectory look at [Pilz](https://ros-planning.github.io/moveit_tutorials/doc/pilz_industrial_motion_planner/pilz_industrial_motion_planner.html), an additional package of MoveIt.

### <a name="...with_rtc"></a>...with real-time control

type (adapt the parameters if necessary): 
```
roslaunch hc10_ros simulation_moveit_rviz.launch sim:=false robot_ip:=192.168.1.40 controller:=yrc1000
```
to launch a simulation in Rviz connected to the real robot. Refer to [Wiki/Examples/MoveIt/...in simulation](#...in_simulation) for additional informations on the UI.

## IO_relay

IO_relay is the node in [/motoman_driver](https://github.com/ros-industrial/motoman/blob/kinetic-devel/motoman_driver/src/io_relay.cpp) which do the read and write operations in the registers of the robot.

### ...via rosservice

to use the rosservice, the node of io_relay must be active. This node is activated when [launching MoveIt with real-time control](#...with_rtc), but it is also possible to directly launch the node with:
```
roslaunch motoman_driver io_relay.launch robot_ip:=192.168.1.40 use_bswap:=false
```
then the following services are able to be called:
```
rosservice call /read_group_io
rosservice call /read_mregister
rosservice call /read_single_io
rosservice call /write_group_io
rosservice call /write_mregister
rosservice call /write_single_io
```
> :information_source: _press __tab__ at the end of the rosservice to get a template of the expected message_ :wink:.

For more information about reading in the registers, please refer to [Annexe 5 of Mrs PEREZ's report](https://github.com/aip-primeca-occitanie/ROS-industriel/blob/ros_noetic/Ros%20Yaskawa/Rapport%20de%20stage%20-%20Mme.%20PEREZ%20-%20Github.pdf).

For example, to access the position of the joint_S of the robot, you need to call the two M-registers:
```
rosservice call /read_mregister "address: 1O" #Least Significant Bit (LSB)
rosservice call /read_mregister "address: 11" #Most Significant Bit (MSB)
```
since the messages are coded in hexadecimal, we then need to apply a conversion to read the value in decimal units:
```python
# the LSB ranges from 0 (#0000) to 16e4 (#FFFF)
# thus the MSB unit is in (16e4 + 1)
decimal = LSB + MSB*(16e4 + 1)
```
then apply a factor 1e-4 to get the angle in degree:
```python
degree = decimal*1e-4
```

### ...via io_relay_node

All the functions it uses are protected, thus either choose to modify the io_relay.cpp directly to add you own application in the class or create a subclass. For this showcase, I added public functions in the class to execute my applications.

```markdown
#TODO add a link to the modified io_relay.cpp and quickly explain the code if not commented
```

# Annexes

## Pinocchio

## Motoman

#### Documentation of the used messages to send instructions to the robot:
[M2092-MotoRos-EDS_v1.2.0.pdf](https://github.com/aip-primeca-occitanie/yaskawa_hc10_showcase/files/8449770/M2092-MotoRos-EDS_v1.2.0.pdf)

#### Documentation of the program system of Yaskawa
[FA_031_Programme_Système.pdf](https://yaskawa.sharefile.eu/share/view/s9fbc181dfde14a6da8f25337447c8a3f)
