## Network setup (IMPORTANT)

Before going through this section make sure that the network settings of both your PC and Ridgeback have been configured as described in the [Getting started](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started) section of our Clearpath Ridgeback wiki.


## YuMi EGM trajectory velocity control + Ridgeback
To launch the corresponding ROS nodes for ridgeback_yumi, run the following command:

```
roslaunch ridgeback_yumi_launch real_robots.launch
```


## Visualization in Rviz

Run the following command to visualize the robot in Rviz:

```
roslaunch ridgeback_yumi_viz view_robot.launch
```

## Topics published by the real robot

To visualize the topics being published by the real robot at the moment:

rostopic list