# Over WiFi:

* Connect to Olin-Robotics. The password is 'R0B0TS-RULE'
* Run `nmap 192.168.16.0/24`
* Look for an IP with only port 22 open. 
* Run `ssh odroid@(insert IP here)`
* If you want to open any visual windows on the odroid, run `ssh -Y root@(insert IP here)`
* The password is 'odroid'
* Type `ls ~/catkin_ws/src`.  If there is a `bravobot` repo there, it is our robot!

# Debugging

## Order matters!
1. Disconnect the USB hub from the Odroid before powering on
2. Power on Robot.  Turn on USB Hub and Odroid (they should still be disconnected)
3. Odroid takes a while to boot up.  We've noticed that boot up takes a while.  Once the low hum of the odroid stops, the fans stop spinning, that means that boot up has completed.
4. Plugin the USB Hub (which has the Wifi Dongle plugged in) into the Odroid now.
5. You should see a constant flashing of a blue light on the dongle. If you see that, you're good!  Follow the `nmap` and `ssh` procedures above.

# Running the Robot- Full Boot Procedure

1. Run `roscore`, then press CTRL-SHIFT-T.
2. Type `roslaunch robot.launch`
3. This will launch all sensors (IR, LIDAR, USB Camera), lights, and begin the initial calibration sequence.
4. Have your "visitor" stand still in front of the robot, and press the small silver button located by the camera. Bravobot's lights will turn purple. This indicates that Bravobot is now calibrating on the color of their legs.
5. The calibration procedure will take some time. While this is happening, type CTRL-T to open a new terminal window.
6. Now type `rosrun rviz rviz -d SensorFusion.cfg` into that terminal. This will open RViz (ROS Visualization), a 3D visualization software that we will use to track the robot's current perceived location and direction.
7. Check that your fixed frame dropdown (under ) is set to /map.
    ![rviz](https://github.com/RRameshwar/bravobot/blob/documentation/rviz.png)
8. Now click the "2D Nav Goal" tab in rviz.
9. This will bring up a map of the Academic Center 2nd floor that will start to populate with red LIDAR points as Bravobot collects more data about its surroundings.
10. Click approximately on Bravobot's location, then drag your mouse to point the arrow that appears in the direction of travel.
11. By this time, Bravobot should have finished the calibration procedure. Check to see if the lights have changed color- Blue and red indicate calibration is complete. Yellow indicates calibration failure- you will need to press the calibration button on the robot again.
12. Check that the EStop is not engaged.
13. The visitor can now begin walking, and Bravobot should follow them.

If volume is too low, increase volume by running `amixer set Master 50%` in a fresh terminal.