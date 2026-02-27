# HRC2_SP26
Jonathan Distler's Contributions towards the Human Robot Collaboration and Companionship Laboratory at Cornell University during the Spring 2026 semester. All work was done on the Stretch RE1 robot. The following outlines the process to create a map, navigate the map autonomously, and map relevant locations in the real-world to the map setup. 



## Teleoperated Mapping
Firstly, one has to run the following in terminal: 

```
ros2 launch stretch_nav2 offline_mapping.launch.py
```

There is no need to start the driver unlike prior tasks (e.g. ros2 launch stretch_core stretch_driver.launch.py)

Then, teleoperate the Stretch RE1 robot around the designated spaced, making sure to make a few passes of the space and making sure to return towards the launch point. 

## Saving the Map
To save the map, run the following:

First, source the current shell:

```
source /opt/ros/humble/setup.bash
source ~/ament_ws/install/setup.bash
```

Then, create a folder to save the map, in this case it was instantiated as "maps":

```
mkdir -p /home/hello-robot/stretch_user/maps
```

Then, run the following process to save the map, in this case it was saved as "lab_map":

```
ros2 run nav2_map_server map_saver_cli -f /home/hello-robot/stretch_user/maps/lab_map
```

## Autonomous Navigation with the Stretch Nav2-Stack
Run the following in terminal to open the RViz terminal and begin autonomous navigation, with "maps" being substituted with your alternatively named folder and "lab_map" being substituted with your alternatively named map: 

```
ros2 launch stretch_nav2 navigation.launch.py \
map:=/home/hello-robot/stretch_user/maps/lab_map.yaml
```

Now, a map should appear after a few seconds in the RViz terminal. Navigate to the upper toolbar to look for a "2D Pose Estimate" button. Click on the button and then click on the appropriate location of the RE1 robot's current location in regard to the map; this builds the map and navigation stack around the localized position. Then, navigate on the toolbar to the "Nav2 Goal". Click on the "Nav2 Goal" button and then click directly on the map at the point you would like the robot to navigate. 
