# robot_localization
```
cd ~/catkin_ws/src
git clone https://github.com/cra-ros-pkg/robot_localization
cd robot_localization
git checkout indigo-devel
rosdep install robot_localization
cd ~/catkin_ws
catkin_make
# this didnt work on first try, and we had to try to install a lot of additional packages for each CMake error
cd ~/catkin_ws/src
git clone https://github.com/ros/geometry2
git clone https://github.com/ros/common_msgs
... still not working
```