Welcome to the Venus-Blue wiki!
# Project System Overview
The overview block diagram of the system is shown here. There is a combination of different 
```mermaid
flowchart LR
    A[Footpedal]:::green -->|OTG wired| B[Nucleo Board]:::blue
    B --> |UART| C[Raspberry Pi]:::blue
    C --> |MQTT| D[PC Dashboard]:::blue
    C --> |MQTT| E[Turtlebot]:::blue
    E --> |MQTT| D

subgraph Turtlebot
    EA[Raspberry Pi] ---|ROS| EB[LiDAR]
    EA ---|ROS| EC[Turtlebot movement]
end
```

# DIKW Pyramid Abstraction
- DIKW Pyramid Abstraction diagram

# System Integration
- Full sensor integration details for the entire system

# Wireless Network Communications
- Diagram of the wireless network communications with message protocol diagram

# Key Performance Indicators
- 5 KPIs sufficiently described in detail
