In this section, we plan to cover the whole communications focused on the real-life environment.

## Previous steps
If you have followed the recommended steps to set everything up, you will have already prepared the network architecture (Ubiquiti antenna/router). Make sure that the whole systems are connected to the same network using static IP for this network and verify it by using ping and trying to connect to the systems via SSH.

**CAUTION**: if several devices are connected to the network, it may happen that the network is over its limits in terms of bandwidth (saturated), so the connection will not be as finest as desired and, in some cases, it may even don't work. As suggestion, we recommend you to install an app into your mobile phone to verify the network status in terms of density of traffic because you are able to change the channels of the network in case it is necessary.

## Communicating machines using ROS
We have verified the communications between machines, but not using the ROS framework and making this work might be challenging and you may get stuck several times until you finally understand the steps to do to make it work. As said in the previous section, if you have been following step-by-step this wiki, you may have already faced this problem, so this will not be a rough step for you.

In order to do the communication between different systems running ROS, there are two ways to do it: having a unique *roscore* or having multiple *roscore*.

### Unique roscore
This way to make the communication is focused on simple communications with robust networks that may not need any complexity to set everything up properly, let's say the improvised and quick way to do it.

It consists of having a unique *roscore* running, so one machine is running the whole system at first and then the others are running to this *roscore*, depending on it.

As mentioned before, the advantage here is that you do not have to run any additional package nor prepare anything except for the macros that we are going to show you right after.

As drawbacks:
- There is a complete dependency on robust connections
- It is a centralized architecture, so we insist that depends on robust connections and, in real life, connection losses happen again and again
- Slower communications between machines: every data has to pass first through the *roscore* (typically the GCS in these cases)

It may seem that this does not have any good thing, but if you plan to do a simple communication between two machines this may be a good solution. The problem is, if there is a connection loss, the system which is not running the *roscore* will be over.

Nevertheless, we show you down below how to make the setup, and it is as simple as adding to ~/.bashrc or ~/.zshrc:

PC1 (running roscore, having as IP: *PC1*):
export ROS_IP=*PC1*
export ROS_MASTER_URI=http://*PC1*:11311/ 

PC2 (not running roscore, having as IP: *PC2*):
export ROS_IP=*PC2*
export ROS_MASTER_URI=http://*PC1*:11311/

:construction: put picture better