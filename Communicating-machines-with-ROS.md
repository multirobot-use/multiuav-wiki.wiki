[**HOME**](Home) » Communicating machines with ROS

In this section, we cover multi-robot communication using ROS (with different machines).

## Previous steps
If you have followed the previous steps in the wiki, you should have already your network configured (using a router where all robots are connected). Make sure that all computers are connected to the same network using static IPs and verify that they can ping each other and they are accessible via SSH.

**CAUTION**: if multiple devices are connected to the same network, it may happen that bandwidth of the selected channel gets saturated. If you experience network issues, try to check different channels for wireless communication. We recommend you installing an app in your mobile phone to monitor traffic in the different wireless channels and to check out whether there are external devices using the same channel.


## Configuring ROS communication
Until now, we have configured communication between machines, but not using the ROS framework. In order to communicate multiple computers via ROS, there are additional steps. We are going to describe two options: having a single ROS master (*roscore*) or having multiple masters.


### Single ROS master

This method consists of running a single *roscore* node, which implements the ROS master. Thus, a single machine centralized ROS communication infrastructure and other machines need to connect to this *roscore*. 

The advantage is that you do not have to run any additional package except for the macros that we will show later. This is the simplest way to configure ROS communication.

As drawbacks:
- There is a high dependency on robust communication links.
- It is a centralized architecture, so in case of connection losses or failure of the master machine, the whole communication system may fail.
- Communication between machines could be slower, as every data has to pass first through the same *roscore* (typically on the GCS).

In order to configure a computer to access the ROS master on another one, you have to setup a couple of environment variables, adding them to *~/.bashrc* or *~/.zshrc*:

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

To verify if the whole system is working, you can try to use either *rostopic list* or *rosnode list* in order to check if the computers can see each other and try to either publish or listen to a topic from each other.


### Multiple ROS masters

An alternative configuration is using a ROS master on each machine in a distributed manner. Then the different master nodes should communicate between them. This can be done by means of [*multimaster*][website-multimaster], which installs the ROS package *multimaster_fkie* to allow multiple ROS masters.

Having multiple *roscore* lets you keep the multi-robot system working even in case of a connection failure, as each robot runs its own *roscore* (decentralized architecture). This would work as long as the robot does not need to exchange information with other robots. This multimaster method is more complex than a the single-master configuration, but the system is more robust in case of communication losses. 

The procedure to run multimaster is the following:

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
[example-multimaster-execution]: https://github.com/grvcTeam/multiuav_wiki/tree/main/communicating_machines_with_ros
[example-distributed-execution]: https://github.com/grvcTeam/multiuav_wiki/tree/main/communicating_machines_with_ros/distributed_execution