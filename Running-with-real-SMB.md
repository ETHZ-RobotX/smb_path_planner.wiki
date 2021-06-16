# Running on the real SMB 

Connect to the robot and start the state estimation and control pipeline. Once it is started, run the planner as done in simulation:
```
$ roslaunch smb_navigation navigate2d_ompl.launch
```

It is possible to:
- Tune the planner via the `rqt_reconfigure` tool (`$ rosrun rqt_reconfigure rqt_reconfigure`);
- Use all the features described in the page "[Running in simulation](https://github.com/VIS4ROB-lab/smb_path_planner/wiki/Running-in-simulation#advanced-usage)".