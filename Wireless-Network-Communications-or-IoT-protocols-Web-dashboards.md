## Nucleo to Raspberry Pi
Since the Nucleo board does not come with on-board Wi-Fi communications, it cannot directly communicate over MQTT. Instead, it forwards JSON packets containing the pedal sensor data to a Raspberry Pi which is physically connected via a serial USB cable. The serial connection uses a board rate of 115200 baud/sec. The Raspberry Pi then publishes the packets to the respective MQTT topic.

## MQTT
These MQTT messages will contain JSON data describing the sensor values used by the 

Hosted on csse4011-iot.zones.eait.uq.edu.au with topic xyz being used for pedal data 

## Dashboard
We have decided to use a custom web dashboard with a React-based web frontend and Flask-based backend server. This enables a large amount of flexibility in terms of the features and style of the dashboard whilst still providing access to well tested Python libraries for handling JSON and MQTT. 

## Protocol Diagram
