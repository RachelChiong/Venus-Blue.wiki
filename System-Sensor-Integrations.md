# Laser Distance Sensor

The TurtleBot3 Waffle Pi features an LDS-01 laser distance sensor that is used for robot localisation. The laser distance sensor can be integrated with the system using a USB adaptor that plugs into the USB2 ports of the raspberry pi onboard, or by direct serial communication over UART.

#### _Data Type_

The [ROS message type](https://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/LaserScan.html) of the laser distance sensor emits the following message:

```
# Single scan from a planar laser range-finder
#
# If you have another ranging device with different behavior (e.g. a sonar
# array), please find or create a different message, since applications
# will make fairly laser-specific assumptions about this data

Header header            # timestamp in the header is the acquisition time of 
                         # the first ray in the scan.
                         #
                         # in frame frame_id, angles are measured around 
                         # the positive Z axis (counterclockwise, if Z is up)
                         # with zero angle being forward along the x axis
                         
float32 angle_min        # start angle of the scan [rad]
float32 angle_max        # end angle of the scan [rad]
float32 angle_increment  # angular distance between measurements [rad]

float32 time_increment   # time between measurements [seconds] - if your scanner
                         # is moving, this will be used in interpolating position
                         # of 3d points
float32 scan_time        # time between scans [seconds]

float32 range_min        # minimum range value [m]
float32 range_max        # maximum range value [m]

float32[] ranges         # range data [m] (Note: values < range_min or > range_max should be discarded)
float32[] intensities    # intensity data [device-specific units].  If your
                         # device does not provide intensities, please leave
                         # the array empty.
```

Hence each message contains the ranges between the start and end angles at various increments.

The precision and accuracy of the measurements are:
- Distance range: $120\text{mm to }3500\text{mm}$
- Distance accuracy:
  - $120\text{mm to }499\text{mm}$: $\pm 15\text{mm}$
  - $500\text{mm to }3500\text{mm}$: $\pm 5\\%$
- Distance precision:
  - $120\text{mm to }499\text{mm}$: $\pm 10\text{mm}$
  - $500\text{mm to }3500\text{mm}$:  $\pm 3.5\\%$
- Scan rate: $300 \pm 10\text{ rpm}$
- Angular resolution: $\pm 1^\circ$
- Angular range: $360^\circ$

_Integration_
- The laser distance sensor is attached to the TurtleBot3 Waffle Pi using the USB2 adaptor. Data from the laser distance sensor is handled by the turtlebot3 waffle pi Data messages are used in onboard localisation that are fed through a Kalman filter to determine robot location. This is then emitted over MQTT, along with other localisation data, to be displayed on the dashboard.

<p align="center">
    <img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/hardware_setup/turtlebot3_waffle_pi_components.png" width="600">
    <img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/appendix_lds/lds_lines.png" width="200">
</p>

# Foot Pedal

The [foot pedal](https://www.saitek.com/manuals/pro_flight_rudder_pedals_en.pdf) sensor is used to control the velocity of each of side of the robot. Pressing the left pedal increases the velocity of the left wheels, and pressing the right pedal increases the velocity of the right wheels.

<p align="center">
    <img src="https://github.com/RachelChiong/Venus-Blue/assets/52615052/ea9ab651-e3f6-4d18-a11f-86b6e4a79de0" width="600">
</p>

_Data Type_
- The foot pedal produces the magnitude to which each pedal is pressed. The specific data type is yet to be determined.

_Integration_
- The foot pedal sensor is attached via USB to a [Nucleo-429ZI](https://os.mbed.com/platforms/ST-Nucleo-F429ZI/) that handles incoming packets and parameterises the magnitude of each pedal press between zero and one. These values are sent over serial to a local computer that emits them over MQTT to the robot and dashboard.
