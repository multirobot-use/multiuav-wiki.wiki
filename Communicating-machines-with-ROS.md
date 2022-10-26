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

1. If not already done, it is **essential** to make sure that the */etc/hosts* file is properly filled in on each machine with the IPs of all the computers in the team.

![](images/etc_hosts.png)

2. You also have to set a few environment variables in *~/.bashrc* or *~/.zshrc* (depending on the shell that you are using) in each machine. It is recommended using the same shell across machines, just to avoid future problems with the shell installation scripts. With *multimaster*, each machine runs its own ROS master, so the corresponding environment variable will point to itself:

PCn (running *roscore*, having as IP: *PCn*):

```
export ROS_IP="PCn"
export ROS_MASTER_URI="http://PCn:11311/" 
export ROS_HOSTNAME="PCn"
```

Here, we leave you a scheme to understand better what we are referring to:

![](images/multiple_roscores.png)

3. You must set the network settings **in each machine** for IP forwarding and broadcast ignoring, see the Section 2.1 of [this link][multimaster-tutorial]. Take into account that these changes are temporary. If you reboot your PC, they will be reverted.

4. You should prepare a launch file where you can configure the multicast and start the multimaster node itself. Moreover, we suggest you launching each multimaster within a namespace in order to avoid nodes with the same name that may interfere with the correct functioning of the system. In order to do so, just add __ns:="*prefix*" at the end of the launch command. Thus, for launching:

PCn (considering you have sourced a variable called *UAV_ID* for distributed execution):

```
(terminal 1)  roscore
(terminal 2)  roslaunch your_package multimaster.launch __ns:=UAV$UAV_ID
```


Check out this [example][example-multimaster-execution], including the shell file that sets up the correct values for the environment variables and allows broadcasting and IP forwarding. The original multimaster launch file is located in [MBZIRC2020][website-mbzirc].

After launching everything, you can use either *rosnode list* or *rostopic list* to verify if machines can see each other, or try to publish on a topic in one machine and listen to it in another.

Once you have verified that this is working, you can also try to launch your project *in simulation*, running in the GCS a Gazebo simulation and simulating the UAV side on board each UAV machine. If this works, communication should be ready for the real experiments as well.

Finally, we suggest you preparing the launch files to execute the whole system with one click by using *tmuxinator* and shell files. We leave you here an [example][example-distributed-execution] to execute the whole system in a distributed way. The files to be executed are the shell files. Remember that you will need execution permission for those files:

```
sudo chmod +x file_name.sh
```

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Launch files for experiments**](Launch-files-for-experiments)


[multimaster-tutorial]: http://wiki.ros.org/multimaster_fkie/Tutorials/Setup%20a%20ROS%20master%20synchronization
[website-multimaster]: http://wiki.ros.org/multimaster_fkie
[website-mbzirc]: https://github.com/grvcTeam/mbzirc2020
[example-multimaster-execution]: https://github.com/grvcTeam/multiuav_wiki/tree/main/communicating_machines_with_ros
[example-distributed-execution]: https://github.com/grvcTeam/multiuav_wiki/tree/main/communicating_machines_with_ros/distributed_execution