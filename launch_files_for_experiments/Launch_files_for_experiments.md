If you have never done experiments in real life before, this section might be a saviour for you. However, we have not tested the whole hardware, so we can not focus in each detail, but this is a good point to start if you are numb and do not know where to begin.

## Camera
The camera is a very common sensor coupled to the drones as visual information is essential in almost any case. In this case, we use frequently the [Intel Realsense D435][realsense-d435] and the [Intel Realsense D455][realsense-d455] and launching the camera node in real life is not as simple as in simulation. You might be have many problems if you do not do it correctly.

First, you have to :construction: find file to give permissions to the camera, so that you can use it in ROS, important to restart once is installed. To know in which port is the camera located, check the devices that appear on the */dev* folder by:

- Disconnect camera
- *ls /dev*
- Connect camera
- *ls /dev*
- Check the changes

Secondly, you have to install the [realsense-ros][realsense-github] package and try to launch a simple example shown in their GitHub.

**CAUTION**: Use the cable that is on the box of the camera. To make the camera work, you can not use any USB cable, it has to be a high-speed one. Ask to the guys of the lab if you need any help with this.

Once you have accomplished this, now you can prepare your own launch file to execute the camera on ROS by using the example ones as a template. Nevertheless, we give you :construction: [here][realsense-launchfile] :construction: an example that may suit for you as well.

These steps were to prepare the launch file for the camera, but you may want in your GCS the camera views of each camera in real time. For that, we have also prepared a [launch file][camera-viewer-launchfile] to use it as support.


## RTK antenna
If you need more accurate positioning, you will need a RTK antenna (transmitter) connected to your GCS (via USB) and a RTK antenna (receiver) connected to each drone, all of this with the sky clear, no ceilings nor anything that can interfere in getting the GPS positions. It is very important to say that the corrections last a while to get fine, so you will need to get the whole thing connected a good time before launching everything in case you need very accurate measurements of the position.

Here, we have prepared a [launch file][rtk-launchfile] from *grvc-utils* to get everything done and, we insist, this has to be launched and the RTK transmitter antenna has to be connected to the GCS. The corrections are sent to a topic called */rtcm_stream*, so in :construction: MAVROS or UAL? :construction: you need to specify the name of the topic of the corrections using the parameter :construction: check.

**NOTES**: it is very important to have the parameter :construction: set to *false*. In addition, make sure that the drones that have the RTK receiver antennas receive the corrections.


## MAVROS
*MAVROS* is the one responsible of communicating the messages from UAL to the autopilot (*PX4*/*Ardupilot*) via *MAVLink*. To execute *MAVROS* in real experiments, you have to do several changes comparing to the simulation one.

[Here][mavros-sim-launchfile], we show you an example of *MAVROS* launch file for simulation and right [here][mavros-exp-launchfile] a launch file for real experiments.

Once you execute *MAVROS* in real life, make sure that the nodes exist and the topics are being published. Check out if, at least, the battery topic or the status topic are publishing anything. Then, check if the GPS one is publishing. If this one does not work, check others. If this still happen, there may be a problem with the autopilot configuration that is not retransmitting the topics.



[realsense-d435]: https://www.intelrealsense.com/depth-camera-d435/
[realsense-d455]: https://www.intelrealsense.com/depth-camera-d455/
[realsense-github]: https://github.com/IntelRealSense/realsense-ros/
[realsense-launchfile]: google.com
[camera-viewer-launchfile]: google.com
[rtk-launchfile]: google.com
[mavros-exp-launchfile]: google.com
[mavros-sim-launchfile]: google.com