[**HOME**](Home) » Communicating machines with ROS

In this section, we plan to cover the multi-robot communication using ROS (with different machines).

## Previous steps
If you have followed the recommended steps to set everything up, you should have already prepared the network architecture (using a router either connected to a Ubiquiti antenna or not). Make sure that the whole systems are connected to the same network using static IP for this network and verify it by using ping and trying to connect to the systems via SSH.

**CAUTION**: if several devices are connected to the network, it may happen that the network is over its limits in terms of bandwidth (saturated), so the connection will not be as fine as desired and, in some cases, it may even don't work. As a suggestion, we recommend you to install an app into your mobile phone to verify the network status in terms of traffic density because you are able to change the channels of the network in case it is necessary.


## Setting the ROS communications
Until now, we have verified the communications between machines, but not using the ROS framework. Dealing with this might be challenging and you may get stuck several times until you finally understand the steps to do to make it work.

In order to do the communication between different systems running ROS, there are two ways to do it: having a unique/single *roscore* or having multiple *roscore*.


### Single roscore
This way to make the communication is focused on simple communications with robust networks that may not need any complexity to set everything up properly, let's say the improvised and quickest way to do it.

It consists of having a unique *roscore* running, so one machine is launching the whole infrastructure of ROS and then the others are connected to this *roscore*.

As mentioned before, the advantage here is that you do not have to run any additional package nor prepare anything except for the macros that we are going to show you right after.

As drawbacks:
- There is a complete dependency on robust connections
- It is a centralized architecture, so we insist that depends on robust connections and, in real life, connection losses happen again and again
- Slower communications between machines: every data has to pass first through the *roscore* (typically the GCS in these cases)

It may seem that this does not have any good thing, but if you plan to make a simple communication between two machines this may be a good solution. The problem is, if there is a connection loss, the system which is not running the *roscore* will be over.

Nevertheless, we show you down below how to make the setup, and it is as simple as adding to *~/.bashrc* or *~/.zshrc*:

PC1 (running *roscore*, having as IP: *PC1*):

```
export ROS_IP="PC1"
export ROS_MASTER_URI="http://PC1:11311/" 
```

PC2 (not running *roscore*, having as IP: *PC2*):

```
export ROS_IP="PC2"
export ROS_MASTER_URI="http://PC1:11311/"
```

![](images/single_roscore.png)

To verify if the whole system is working, you can try to use either *rostopic list* or *rosnode list* in order to check if the systems can see the others and try to either publishing or listening to a topic from the other system.


### Multiple roscores
To communicate with the ROS master, the group uses [*multimaster*][website-multimaster], which is a package we have to install: *multimaster_fkie*. Its proposal is to have a master on each machine and the masters will communicate with each other.

Having multiple *roscores* lets you keep the multi robot system working even in case of failure of connection or whatever as each system is running its own *roscore* (decentralized architecture); each robot has its own logic computed by itself and, depending on the case, does not need anything to be computed in a remote system. This tool is *multimaster* and, comparing to the unique *roscore* method, this is a more complex one to deal with, but having very rewards regarding the robustness, the data flow rate and the efficiency, among others. As drawback, we can say that understanding and running this for the first time may be quite challenging, but not impossible.

This procedure is not as simple as the other explained in the previous section. To make this work, we need several steps to be done:

1. We have to remember that we have already put a static IP for each machine (for the SAME NETWORK) and, now, it is **essential** to make the other machines know with whom each machine is going to be connected. For that, we have to add the IPs of the whole formation in the file */etc/hosts* file (it is very important to open it with *sudo*).

![](images/etc_hosts.png)

2. We have to set the environmental variables up in *~/.bashrc* or *~/.zshrc* depending on the shell that you are using in each machine. We suggest you to use the same shell, no matter which of them, just to avoid future problems with the shell installation scripts and so. As it was said before, with *multimaster* each machine is independent and they have their own roscore, so the IP that will appear in each machine is their corresponding one (and we suggest you to put it explicitly):

PCn (running *roscore*, having as IP: *PCn*):

```
export ROS_IP="PCn"
export ROS_MASTER_URI="http://PCn:11311/" 
export ROS_HOSTNAME="PCn"
```

Here, we leave you a scheme to understand better what we are referring:

![](images/multiple_roscores.png)

3. We must set the network settings **in each machine** for IP forwarding and ignoring the broadcast, see the section 2.1 of [this link][multimaster-tutorial]. Take into account that these changes are temporary. If you reboot your PC, it will be undone.

As a last step, we have to prepare a launch file where we can configure the multicast and start the multimaster node itself. In addition, we suggest you to launch each multimaster with a namespace in order to avoid nodes with the same name that may interfere with the correct functioning of the system, even having node failures. In order to do so, just pust __ns:="*prefix*" at the end of the launch file. So, for launching:

PCn (considering you have sourced a variable called *UAV_ID* for distributed executions):

```
(terminal 1)  roscore
(terminal 2)  roslaunch your_package multimaster.launch __ns:=UAV$UAV_ID
```



Check out this [example][example-multimaster-execution] that we leave you here, including the shell file that executes the previous the environmental variables and set them up to the correct values to allow broadcast and the IP forwarding; and making reference to [MBZIRC2020][website-mbzirc] where the original launch file for multimaster was located.

In theory, the launch file should not be touched to make everything work. As it is in the file we showed should be enough to work.

You can try to do either *rosnode list* or *rostopic list* to verify if each machine sees the others' nodes, even try to publish on a topic with one machine and try to listen to it in another.

Once you have verified that this is working, you can try to launch your project *in simulation* running in the GCS for instance the Gazebo world (the simulation environment itself); and simulate the drones with each on-board machine. If you accomplish this, the communication stuff is ready for the real experiments as well.

As a debug tool of your project executed in a distributed way and for the communications, what you have done here is a good point. We suggest you to prepare the launch files that can execute the whole system with one click by using *tmuxinator* and shell files, so that you can almost recycle the whole thing for the experimental side. We leave you here an [example][example-distributed-execution] to execute the whole system in a distributed way. The files that you have to execute are the shell files that, remember you will need permissions to allow the execution. For that:

```
sudo chmod +x file_name.sh
```

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Launch files for experiments**](Launch-files-for-experiments)


[multimaster-tutorial]: http://wiki.ros.org/multimaster_fkie/Tutorials/Setup%20a%20ROS%20master%20synchronization
[website-multimaster]: http://wiki.ros.org/multimaster_fkie
[website-mbzirc]: https://github.com/grvcTeam/mbzirc2020
[example-multimaster-execution]: https://github.com/multirobot-use/multirobot-wiki/tree/main/communicating_machines_with_ros
[example-distributed-execution]: https://github.com/multirobot-use/multirobot-wiki/tree/main/communicating_machines_with_ros/distributed_execution