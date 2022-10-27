[**HOME**](Home) » Configuring the autopilot

The autopilot is a hardware component responsible for controlling the UAV motion. We also call autopilot the software running on this device. In our lab, we use typically PixHawk as piece of hardware and PX4 or Ardupilot as piece of software, as these are the most commonly used open-source autopilots. Then we use our library UAL to send high-level commands to the UAV and establish a common interface to operate the vehicle regardless of the autopilot used. If PX4 or Ardupilot are used, the backend implemented in UAL is the one that translates high-level commands to the MAVROS protocol. Our UAL layer is also able to implement SITL (Software In The Loop) simulations by running the actual PX4 software on Gazebo. 

Before flying a UAV, the autopilot needs to be configured. There are multiple flight parameters that need to be set up depending on the autopilot itself. Here, we summarize the main parameters to check for PX4 and Ardupilot. For a detailed guide about autopilot configuration, see XXXX.

TODO: Talk about tools for autopilot configuration: QGroundControl or MissionPlanner. Add links, say if they are open source, what is the main difference? Talk about configuration of the radio? 

## PX4
:construction: TBD

Example of table if necessary:
| **Name of parameter** | **Value** | **Additional information** |
| --------------------- | --------- | -------------------------- |
| TO | BE | DONE :construction: |
| TO | BE | DONE :construction: |
| TO | BE | DONE :construction: |
| TO | BE | DONE :construction: |

## Ardupilot
:construction: TBD

Configuring the serial communication with the onboard flight computer using **TELEM2** port:

| **Name of parameter** | **Value** | **Additional information** |
| --------------------- | --------- | -------------------------- |
| SERIAL2_PROTOCOL |     2     |         MAVLink2           |
| SERIAL2_BAUD | 921 | 921600 bauds |
| SR2_* | 10 | 10 Hz; to enable the data stream over the serial port |


&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Communicating machines with ROS**](Communicating-machines-with-ROS)