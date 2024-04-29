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
When the angle of the footpedals change, we know that the
* The left pedal is being pressed at a given magnitiude
* The right pedal is beign pressed at a given magnitude 

## Wisdom
* The left wheels of the turtlebot need to change speed
* The right wheels of the turtlebot need change speed

# Localisation