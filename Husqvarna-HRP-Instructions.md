# Run the HRP robot without wire

- Open the LID

- Enter the PIN (by default is 1111).

- Press "MENU" button once to bring the menu.

- Now, press and hold "7" and "9" simultaneously until a new item pops up in the menu...typically 2 seconds.

- Press "OK" to access the hidden menu.

- Navigate to "Special Settings" and press "OK"

- Press "OK" to select "Override loop detection"

- Press "OK" to confirm this setting.

- Press "BACK" multiple times until you are out of the menus.

- In the menu, press the "START" button.

- Close the LID (i.e. the STOP button needs to be in high position)

# How to use ROS with the HRP robot

- Unpack and build the delivered software on the target computer
- Make sure that the serialPort and i2cbus defined in the launch file (am_driver/launch/automower_hrp_tracking.launch) match those on your target computer.
- Launch target with roslaunch am_driver automower_hrp_tracking.launch
- Tell host that ros master is on target by exporting correct ROS_IP, ROS_HOSTNAME and ROS_MASTER_URI
- Launch keyboard control on host with rosrun am_control keyboard_teleop.py


- Connect the USB cable from the robot to the PC

- Activate the USB port communication using the next command:

`sudo chmod 666 /dev/ttyACM0`

- Run the next ROS program to activate the ROS Publishers and Subscribers to control the HPR robot:

`rosrun am_driver am_driver_node`

- For teleoperation with the keyboard run the next ROS program:

`rosrun am_control key_teleop.py`


# Published topics: 

* /odom                   - position of robot given encoder data 

* /loop                   - status of boundary loop sensors

* /sensor_status          - status of collision sensors 

* /wheel_encoder          - ticks read from the automower

# Subscribed topics:

* /cmd_vel            - speed to assign to mower (linear and angular)

* /cmd_mode           - mode of control for mower 
