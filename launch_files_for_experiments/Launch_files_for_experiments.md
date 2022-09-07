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




[realsense-d435]: https://www.intelrealsense.com/depth-camera-d435/
[realsense-d455]: https://www.intelrealsense.com/depth-camera-d455/
[realsense-github]: https://github.com/IntelRealSense/realsense-ros/
[realsense-launchfile]: google.com
[camera-viewer-launchfile]: google.com