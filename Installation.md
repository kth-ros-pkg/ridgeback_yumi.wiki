# Important

Make sure that you have gone through the Installation tutorials of the [yumi](https://github.com/kth-ros-pkg/yumi) and [ridgeback](https://github.com/YoshuaNava/ridgeback) ROS packages before attempting to build this package.

IMPORTANT: for running this package you will need to add a few dependencies to YuMi, and you'll also need to check out the **branch optodaq_sensors**. For doing this, immediately after [cloning the YuMi dependencies](https://github.com/kth-ros-pkg/yumi/wiki/Installation#clone-the-yumi-ros-packages), you should run the commands:

```
git checkout origin/optodaq_sensors
cd $YUMI_WS/src
git clone https://github.com/kth-ros-pkg/optoforce.git
git clone https://github.com/kth-ros-pkg/optoforce_ros.git
git clone https://github.com/kth-ros-pkg/etherdaq_ros.git
git clone https://github.com/YoshuaNava/force_torque_tools.git
```

# Clone and build the ridgeback_yumi ROS package and other dependencies

```
cd $RIDGEBACK_WS/src
git clone https://github.com/YoshuaNava/ridgeback_yumi.git
cd $RIDGEBACK_WS/
catkin_make -DCMAKE_BUILD_TYPE=Release
```


# Checkout recent changes in the ridgeback_yumi package:

**Warning**: this will erase any changes you have made to the original ridgeback_yumi package. Hence, save any changes made to the repo before running the commands shown below.

```
cd $RIDGEBACK_WS
rm -rf build/ devel/
cd src/
rm -rf ridgeback_yumi
git clone https://github.com/YoshuaNava/ridgeback_yumi.git
cd $RIDGEBACK_WS
catkin_make -DCMAKE_BUILD_TYPE=Release
```