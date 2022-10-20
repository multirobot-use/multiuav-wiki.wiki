[**HOME**](Home) » Launch files for experiments

If you have never done experiments in real life before, this section might be a saviour for you. However, we have not tested the whole hardware available, so we cannot focus in each detail, but this is a good point to start if you are numb and do not know where to begin.

## Camera
The camera is a very common sensor coupled to the drones as visual information is essential in almost any experiment. In this case, we use frequently the [Intel Realsense D435][realsense-d435] and the [Intel Realsense D455][realsense-d455] and launching the camera node in real life is not as simple as in simulation. You might have many problems if you do not do it correctly.

First, you have to give permissions to the camera, so that you can use it in ROS and read the data via USB, it is important to unplug/plug the USB once is installed. The file that we are talking about is [this one][permission-camera-file] and you have to copy it in the */etc/udev/rules.d* folder.

In addition, if you do not know in which port is the camera located, check the devices that appear on the */dev* folder by:

- Disconnect camera
- *ls /dev*
- Connect camera
- *ls /dev*
- Check the changes

Secondly, you have to install the [realsense-ros][realsense-github] package and try to launch a simple example shown in their GitHub.

**CAUTION**: Use the cable that is on the box of the camera. To make the camera work, you cannot use any USB cable, it has to be a high-speed one. Ask for the guys in the lab if you need any help with this.

Once you have accomplished this, now you can prepare your own launch file to execute the camera on ROS by using the example ones as a template. Nevertheless, we give you [here][realsense-launchfile] an example that may suit for you as well.

These steps were to prepare the launch file for the camera, but you may want in your GCS the camera views of each camera in real time. For that, we have also prepared a [launch file][camera-viewer-launchfile] to use it as a support.


## RTK antenna
If you need more accurate positioning, you will need an RTK antenna (transmitter) connected to your GCS (via USB) and an RTK antenna (receiver) connected to each drone, all of this with the sky clear: no ceilings nor anything that can interfere with getting the GPS positions. It is very important to say that the corrections last a while to get fine, so you will need to get the whole thing connected a good time before launching everything in case you need very accurate measurements of the position.

Now, we show you a [launch file][rtk-launchfile] from *grvc-utils* to get everything done and, we insist, this has to be launched with the RTK transmitter antenna connected to the GCS. The corrections are sent to a topic called */rtcm_stream*, so in MAVROS launch you need to specify the name of the topic of the corrections using the parameter *rtcm_topic*.

**NOTES**: it is very important to have the parameter *is_here_gps* set to *false*. In addition, make sure that the drones that have the RTK receiver antennas get the corrections.


## MAVROS
*MAVROS* is the one responsible for communicating the messages from UAL to the autopilot (*PX4/Ardupilot*) via *MAVLink*. To execute *MAVROS* in real experiments, you have to make several changes comparing to the simulated one.

[Here][mavros-sim-launchfile], we show you an example of *MAVROS* launch file for simulation and right [here][mavros-exp-launchfile] a launch file for real experiments.

Once you execute *MAVROS* in real life, make sure that the nodes exist and the topics are being published. Check out if, at least, the battery topic or the status topic is publishing anything. If this happens, you have connection with the autopilot. Right after, check if the GPS topic is publishing and, if this one does not work, there may be a problem with the autopilot configuration that is not retransmitting the topics.


## UAL
In case that you are using *UAL*, it happens the same as in *MAVROS*.

[Here][ual-sim-launchfile], we show you an example of the *UAL* launch file for simulation and right [here][ual-exp-launchfile] a launch file for real experiments.

There is an important detail in *UAL* and is the *home_pose* param. Once you run *UAL*, the drone (wherever is placed) will think it is in *home_pose* position from the start, so be careful with the position that you give to it. We highly recommend you to try to nail it as much as possible and take into account that this position does not need to be the same as the simulation one, you need to adapt the real experiment to the real environment.

The most important thing here is that, to verify that *UAL* is working, you need to be launching *MAVROS*. The most important thing about *UAL* system is to give the log of "*UAVx* is ready!". This will happen if UAL receives the GPS information from *MAVROS*.

**VERY IMPORTANT**:
- The positioning that you will be receiving from *MAVROS* is in latitude/longitude/altitude coordinates because it comes from the GPS. Normally, you will work with XYZ coordinates. To adapt it, you will need to **georeference** the origin that you plan to use in your experiments in real life and, for that, you can use [Google Maps][google-maps] as support to get the concrete coordinates (try to catch the whole decimals to make the origin point more accurate). In the callback of the positioning **inside your code**, you can use this [library][geo-xyz-transformation-library] and this [source code][geo-xyz-transformation-source] as example from *grvc-utils* to deal with the transformations, but you will need to give the latitude/longitude coordinates as reference in order to be able to do the transformations
- You may have some problems with the positioning along the experiment. We highly recommend you to **be echoing the position of each drone in every moment**
- Sometimes, it may happen that the *home_pose* does not apply correctly. In that case, you can use the service from *UAL* called *set_home* to correct it. You can invoke it by typing *rosservice call /ual/set_home "set_z: false/true"*
- You may have some issues when you try to move the drone with positioning mode. If this happens, you can resort to the [teleop keyboard][ual-teleop-keyboard] from *grvc-ual* to send any new reference of velocity/position because, sometimes, there are remnant references that make the drone fly to nowhere


## Multimaster
Launching multimaster is done in the same way as we have commented before in the section of [multiple roscores][multiple-roscores-wiki].

So, to sum up, [here][multimaster-launchfile] is an example of launch file of multimaster.


## Project itself
So, now, you have to execute your project itself that you should have tested before on simulation.

## Rosbag recorder
You will probably want a launch file to record those rosbags that you want. We highly recommend you to record it in the on-board PC, not in the GCS, as you may have more than enough computation for your task on the on-board PC and the data is coming out from that PC so, in case of connection loss, you will keep the whole data in theory.

We leave [here][rosbag-launchfile] an example of rosbag recorder with a launch file.

**NOTE**: to reproduce it once everything is recorded, we suggest you to use RViz first to check that everything is okay and, then, you can analyse the data using *Python* or *MATLAB*, although there are some other ways to get the data, these are the most common.


[realsense-d435]: https://www.intelrealsense.com/depth-camera-d435/
[realsense-d455]: https://www.intelrealsense.com/depth-camera-d455/
[realsense-github]: https://github.com/IntelRealSense/realsense-ros/
[realsense-launchfile]: https://github.com/multirobot-use/multirobot-wiki/blob/master/launch/realsense.launch
[camera-viewer-launchfile]: https://github.com/multirobot-use/multirobot-wiki/blob/master/launch/camera_experiment.launch
[rtk-launchfile]: https://github.com/grvcTeam/grvc-utils/blob/master/rtkbasestation/launch/rtkbase.launch
[mavros-exp-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/server.launch
[mavros-sim-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/simulation.launch
[ual-exp-launchfile]: https://github.com/multirobot-use/multirobot-wiki/blob/master/launch/ual_experiment.launch
[ual-sim-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/simulation.launch
[ual-teleop-keyboard]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_teleop/scripts/key_teleop.py
[multimaster-launchfile]: https://github.com/multirobot-use/multirobot-wiki/blob/master/launch/multimaster.launch
[rosbag-launchfile]: https://github.com/multirobot-use/multirobot-wiki/blob/master/launch/rosbag_recorder_experiment.launch
[permission-camera-file]: https://github.com/multirobot-use/multirobot-wiki/blob/master/others/99-realsense-libusb.rules
[multiple-roscores-wiki]: https://github.com/multirobot-use/multirobot-wiki/wiki/Communicating-machines-with-ROS#multiple-roscores
[google-maps]: https://www.google.es/maps/?hl=en
[geo-xyz-transformation-library]: https://github.com/grvcTeam/grvc-utils/blob/master/mission_lib/include/geographic_to_cartesian.h
[geo-xyz-transformation-source]: https://github.com/grvcTeam/grvc-utils/blob/master/mission_lib/src/geographic_to_cartesian.cpp