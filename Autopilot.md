[**HOME**](Home) » Autopilot

The one responsible for making the drone move when we send commands is the autopilot. The ones used in the **GRVC** lab are *PX4* (*PixHawk*) and *Ardupilot*. The high level commands that you use are typically sent through *UAL* and this abstraction layer is prepared to send commands via *MAVROS*/*MAVLink* or any intermediate layer that is able to communicate with the autopilot, which is simulated when you run it in Gazebo with *SITL* (*Software In The Loop*). In real life, this autopilot exists physically, so you need to configure it properly so that the *UAL* commands may be communicated to the autopilot through *MAVROS*/*MAVLink*.

In this section, we plan to talk about the autopilot's configuration, from both *PX4* and *Ardupilot*. **Normally, this task is carried by the pilots, so find out if this is your business**.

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