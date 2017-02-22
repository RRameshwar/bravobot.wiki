This package displays various visualizations of the sensor input from Bravobot.

Runtime instructions:

1. Run `roscore`
2. Play a looping bag file: `rosbag play -l calibration.bag`
3. Run `rosrun warmup calibration_server`
4. Run `rosrun rqt_reconfigure rqt_reconfigure`
5. Run `rosrun warmup warmup_node`
6. Within the interface brought up by rqt_reconfigure, change the lower and upper limits to 180 and 360 respectively.

If you would like to view a depth v. hue graphical visualization of your sensor inputs, open the file Screenshot.jpg.