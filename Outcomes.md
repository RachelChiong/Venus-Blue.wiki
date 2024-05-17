# ROS System
In terms of the given setup for the ros system we were provided with the following messages from the turtlebot:
* `/battery_state` - turtlebot sends a `sensor_msgs/msg/BatteryState` message to indicate the charge level of the turtlebot battery
* `/cmd_vel` - turtlebot listes to this topic expecting a `geometry_msgs/msg/Twist` message. On recieving this message it changes it's linear speed and angular velocity acordingly. 
* `/imu` - turtlebot sends a `sensor_msgs/msg/Imu` message indicating the readings of its onboard IMU
* `/joint_states` - turtlebot sends a `sensor_msg/msg/JointState` message to indicate the position and velocity of each of the two wheels of the turtlebot. 
* `/odom` - turtlebot sends a `sensor_msg/msg/Odometry` message to indicate the odometry of the turtlebot
* `/scan`- turtlebot sends a `sensor_msg/msg/LaserScan` message with a pointcloud of data recieved from the LiDAR.
* `/tf` - turtlebot sends a `tf2/msg/TFMessage` to indicate information about the rotation (angular velocity) and translation (linear velocity) of the turtlebot. This transform message is a combination of data from the odometry, joint state and imu values. 

## Control

## Localisation and Maping
* The mapping is primarity done through RVIZ and the turtlebot cartorgrapher, which subscribes to several of the above topics to get information about the turtlebot. It uses the SLAM algorithm to create a map around the turtlebot using the location of the turtlebot itself. 

* The Localisation is done by fusing the sensor data 