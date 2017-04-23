## Making a map
We used gmapping to create a map, and followed [paul's instructions](https://sites.google.com/site/comprobo15/projects/robot-localization) on how to create a map (section `Testing the Particle Filter`, about 1/4 of the way down.

As we are currently collecting maps, we actually have a launch file to help start gmapping.  Launch files currently located in `bravobot/warmup/launch`
* To start gmapping only, do `roslaunch warmup gmapping.launch`
* To start the robot in mapping mode, do `roslaunch warmup robotmapping.launch` which will start robot things + gmapping

In another ssh session, you can teleop the robot with `rosrun teleop_twist_keyboard teleop_twist_keyboard`.  Make sure to turn down the linear and angular velocity values using the `x` and `c` commands. We've found around 0.25 for both linear and angular are good values.

## Localization
amcl package, should listen to a map topic and our odometry and give us a position

When we create a map, we can use map_server to call the service static_map with the map we've collected.
"rosrun map_server map_server mymap.yaml"
On the AMCL side, we request the map from the static_map service. The service uses type nav_msgs/GetMap 