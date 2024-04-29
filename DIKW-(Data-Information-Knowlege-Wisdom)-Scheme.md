# Control
The turtlebot is controlled from the footpedals. The footpedals will be used to control the left and right sides of the turtlebot via tank turning. 

## Data
The footpedals output an adc voltage reading, which we use as sensor data.
* The adc voltage reading from the left pedal is at a given value
* The adc voltage reading from the right pedal is at a given value

## Information
We can determine the angle of the footpedal base on the adc reading. 
* The left pedal is at a given angle determined by the adc from the left pedal
* The right pedal is at a given angle determined by the adc from the right pedal

## Knowledge
When the angle of the footpedals is nonzero, we know that they have been pressed. 
* The left pedal is being pressed at a given magnitiude determined by the angle of the pedal
* The right pedal is beign pressed at a given magnitude determined by the angle of the pedal

## Wisdom
We know that the turtlebot must move when one of the pedals have been pressed.
* The left wheels of the turtlebot need to move at a speed determined by the magnitude of the press
* The right wheels of the turtlebot need to move at a speed determined by the magnitude of the press

# Localisation

## Data
We recieved point cloud data and IMU data from the turtlebot.
* The IMU accelerometer reading is at a given value
* There is a point on the pointcloud
* We values stored in memory with our position, direction and speed

## Information
We can gain information about our odometry and surroundings from the sensor data. 
* The turtlebot is accelerating at a given value
* There is an something at the location of the point on the point cloud
* Already collected infromation on our map
* Previous

## Knowledge
* The turtlebot 
* There is an object in front of the turtlebot
* The turtlebot is at a given location that we already know ((0, 0) at the start)
* The turtlebot is moving at a speed we already know (0 when at the start)
* The turtlebot is facing a given direction


## Wisdom
* If the turtlebot is accelerating, the speed of the turtlebot is changing
* Given our position on the map, the direcition of the turtlebot, and infromation we already know on our map, 