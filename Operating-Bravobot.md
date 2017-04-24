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
