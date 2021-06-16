**Note**: Here, the instructions on how to run the path planner in simulation are given. Notice that these instructions show the basic usage of the planner.  

First, Navigate to you catkin workspace and source it. Then, start the simulation in Gazebo and RViz, by running:
```
$ roslaunch smb_gazebo sim.launch
```
Once the simulation is started, start the local and global planners. If you want to use [OMPL-based](https://ompl.kavrakilab.org/) global planners, run:
```
$ roslaunch smb_navigation navigate2d_ompl.launch sim:=true
```
Otherwise, to use a standard global planner from `move_base`, run:
```
$ roslaunch smb_navigation navigate2d.launch sim:=true
```  

It is now time to give a goal to the planner. To send a global goal position there a set of different possibilities:
* Set a goal with the planning panel and press the button `Start Planning`;
* Use RViz direcly by using the button `2D Nav Goal` and setting the goal pose;
* Publish directly on the topic `/move_base_simple/goal`.  