# Over WiFi:

* Connect to Olin-Robotics. The password is 'R0B0TS-RULE'
* Run `nmap 192.168.16.0/24`
* Look for an IP with only port 22 open. 
* Run `ssh odroid@(insert IP here)`
* If you want to open any visual windows on the odroid, run `ssh -Y root@(insert IP here)`
* The password is 'odroid'
* Type `ls ~/catkin_ws/src`.  If there is a `bravobot` repo there, it is our robot!
