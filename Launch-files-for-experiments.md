[**HOME**](Home) » Launch files for experiments

In this section, we summarize the main things that should be launched for multi-UAV experiments with our system. Some parts will depend on the project itself but the section tries to set a starting point and give some hints for common issues.

## Camera
Cameras are very common sensors to run in UAV experiments. We use frequently Intel RGBD cameras, such as [Intel Realsense D435][realsense-d435] or [Intel Realsense D455][realsense-d455].

In order to launch the camera, you first have to give it permission, so that it can be used in ROS and access via USB. This is done with [this file][permission-camera-file], which has to be copied in the */etc/udev/rules.d* folder. It is important to unplug/plug the USB once installed.

Also, if you need to know in which port the camera is located, check the devices that appear on the */dev* folder with the following procedure:

- Disconnect the camera
- *ls /dev*
- Connect the camera
- *ls /dev*
- Check the changes

After the camera is accessible, you have to install the [realsense-ros][realsense-github] package and try to launch the simple example shown in their GitHub.

**CAUTION**: Use the cable that is in the camera box. To make the camera work, you cannot use any USB cable, it has to be a high-speed one. 

Once you have accomplished this, you can prepare your own launch file to execute the camera on ROS by using the examples above as templates. Nevertheless, we give you [here][realsense-launchfile] another launch example.

Finally, these steps were to prepare the launch file for the camera, but you may also want to visualize the camera views on your GCS in real time. For that, check this [launch file][camera-viewer-launchfile].


## RTK antenna
If you need highly accurate positioning for the UAVs, you may need an RTK GPS. For that, an RTK base station is connected to your GCS (via USB) to receive RTK corrections, and the RTK GPS on board each UAV will use these corrections for more accurate positioning. Once the RTK corrections are properly integrated, the status of the autopilot GPS will switch to *RTK_FLOAT* or *RTK_FIXED*. This may take a while, mainly the first time you locate the RTK base station. Make sure you place the station in the same position during the whole experiment, so that RTK integration does not need to be repeated, and make also sure that this is a place with good sky visibility. 

If you fly a single UAV in your experiment, you could send RTK corrections to the UAV via the telemetry link. See a [tutorial][ardupilot-rtk] to configure Ardupilot to do so. If you have multiple UAVs, you need to broadcast RTK corrections for all of them. You could run this [launch file][rtk-launchfile] from *grvc-utils* on the GCS to do that. With this ROS node, RTK corrections are read and publish on a ROS topic called */rtcm_stream*. In MAVROS launch file of each UAV, you need to specify the name of the topic with the RTK corrections using the parameter *rtcm_topic*.

**NOTE**: it is very important to have the parameter *is_here_gps* set to *false* in the *rtkbase.launch* given in grvc-utils. 


## MAVROS
MAVROS is the component responsible for communicating with the autopilot (PX4/Ardupilot) via MAVLink. To execute MAVROS in real experiments there are several differences with a simulated environment.

[Here][mavros-sim-launchfile], we show you an example of a MAVROS launch file for a simulation and right [here][mavros-exp-launchfile] a launch file for real experiments.

After executing MAVROS, make sure that the node exists and the topics are being published. Check out if, at least, the battery topic or the status topic is publishing anything. If this happens, you have connection with the autopilot. Right after, check if the GPS topic is publishing. If this one does not work, there may be a problem with the autopilot configuration, so that topics are not properly retransmitted.


## UAL
In case that you are using UAL, you will have to launch it on each UAV. [Here][ual-sim-launchfile], we show you an example of an UAL launch file for simulation and right [here][ual-exp-launchfile] a launch file for real experiments. We recommend you creating your own local copies of the launch files, as you will have to change parameters for your specific configuration. Check that UAL is corretly working, this happens when the message "*UAVx* is ready!" shows up. This will happen if UAL receives the GPS information from MAVROS. 

A relevant detail in UAL is the *home_pose* param. When UAL is launched, the UAV (wherever it is placed) will think that it starts in that *home_pose* position, so be careful with this parameter. Select a take-off position for each UAV that is easily measurable, mark in on the ground, and start UAVs always from that same position. Take into account that those positions do not need to be the same as in simulation.

**VERY IMPORTANT**:
- Positioning information from MAVROS comes in geographic coordinates (latitude/longitude/altitude), as they are read from the GPS. You will usually work with XYZ coordinates. For this conversion, you need to **georeference** the origin of the coordinate system for your experiments. For that, you can use [Google Maps][google-maps] to get the specific GPS coordinates (try to catch the whole decimals to make the origin point more accurate). In the callback where the UAV position is received **inside your code**, you can use this [library][geo-xyz-transformation-library] and this [source code][geo-xyz-transformation-source] as example from *grvc-utils* to deal with coordinate conversion. You will need to give the latitude/longitude origin coordinates as reference in order to do the transformation.
- You may have some problems with UAV positioning along the experiment, due to GPS jumps. We highly recommend you **echoing the position of each UAV for monitoring**.
- Sometimes, it may happen that the *home_pose* parameter does not apply correctly. In that case, you can use the service from UAL called *set_home* to correct it. You can invoke it by typing *rosservice call /ual/set_home "set_z: false/true"*.
- If you experience issues when you try to move the UAV in positioning mode, you can resort to the [teleop keyboard][ual-teleop-keyboard] from *grvc-ual* to send any new reference of velocity/position because, sometimes, there are remnant references that make the UAV fly to nowhere.


## Multimaster

If you are going to use multiple masters, launch multimaster as it was explained in the section of [multiple ROS masters][multiple-ros-masters-wiki].

[Here][multimaster-launchfile] is an example of a launch file for multimaster.


## Project itself
Of course, you have to execute your own project, i.e., the specific software you want to test in the experiments. This should have been previously tested in simulation.

## Rosbag recorder
You will probably want a launch file to record rosbags during the experiment. We recommend you recording UAV data on the on-board computer instead of on the GCS, so that data are not downstreamed and rosbag are correctly stored even in case of a communication loss.

Check [here][rosbag-launchfile] an example of a rosbag recorder with a launch file. Make sure to select properly the topics so that you do not save a huge amount of data that will never be used. Special care should be taken with camera topics, to save the compressed images topics.

**NOTE**: to reproduce a rosbag after the experiment, we suggest you using RViz first to check that everything is fine and, then you can analyze the data using a Python or MATLAB script.


[realsense-d435]: https://www.intelrealsense.com/depth-camera-d435/
[realsense-d455]: https://www.intelrealsense.com/depth-camera-d455/
[realsense-github]: https://github.com/IntelRealSense/realsense-ros/
[realsense-launchfile]: https://github.com/multirobot-use/multiuav-wiki/blob/master/launch/realsense.launch
[camera-viewer-launchfile]: https://github.com/multirobot-use/multiuav-wiki/blob/master/launch/camera_experiment.launch
[ardupilot-rtk]: https://www.ardusimple.com/send-rtk-base-station-corrections-to-ardupilot-with-missionplanner-qgroundcontrol-and-mavproxy
[rtk-launchfile]: https://github.com/grvcTeam/grvc-utils/blob/master/rtkbasestation/launch/rtkbase.launch
[mavros-exp-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/server.launch
[mavros-sim-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/simulation.launch
[ual-exp-launchfile]: https://github.com/multirobot-use/multiuav-wiki/blob/master/launch/ual_experiment.launch
[ual-sim-launchfile]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_backend_mavros/launch/simulation.launch
[ual-teleop-keyboard]: https://github.com/grvcTeam/grvc-ual/blob/master/ual_teleop/scripts/key_teleop.py
[multimaster-launchfile]: https://github.com/multirobot-use/multiuav-wiki/blob/master/launch/multimaster.launch
[rosbag-launchfile]: https://github.com/multirobot-use/multiuav-wiki/blob/master/launch/rosbag_recorder_experiment.launch
[permission-camera-file]: https://github.com/multirobot-use/multiuav-wiki/blob/master/others/99-realsense-libusb.rules
[multiple-ros-masters-wiki]: https://github.com/multirobot-use/multiuav-wiki/wiki/Communicating-machines-with-ROS#multiple-ros-masters
[google-maps]: https://www.google.es/maps/?hl=en
[geo-xyz-transformation-library]: https://github.com/grvcTeam/grvc-utils/blob/master/mission_lib/include/geographic_to_cartesian.h
[geo-xyz-transformation-source]: https://github.com/grvcTeam/grvc-utils/blob/master/mission_lib/src/geographic_to_cartesian.cpp