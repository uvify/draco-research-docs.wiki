robot_upstart package : http://wiki.ros.org/robot_upstart

$ sudo apt-get install ros-kinetic-robot-upstart

$ rospack profile

Create a file called something like 66-tty.rules in /etc/udev/rules.d. Add the line:
`KERNEL=="ttyUSB*",MODE="0666"`
restart.

$ rosrun robot_upstart install mavros/launch/px4.launch